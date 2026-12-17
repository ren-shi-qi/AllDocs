# UB 可靠性模块源码走读 · 一次 8 MiB WRITE 如何发出、完成与换路

## 1. 模块结构与 BONDP 的位置

**BONDP 和可靠性模块都负责把逻辑传输落到物理路径上。** 两者的选路位置不同。使用 BONDP 时，TENT 把 WR 交给虚拟 Jetty，URMA 的 BONDP provider 再选物理端口。使用 `reliable_dev` 时，TENT 的 UB 设备运行时先选物理路径、借发送 Jetty，再向该物理 Jetty 投递 WR。池化发送绕过 BONDP。

```mermaid
flowchart TB
    A["TENT · TransferEngine → UbTransport"] --> W["ub::Device → UbWorkers<br/>任务切片、排队、查段"]
    W --> B["非池化 RM · 选中 bonding 设备<br/>postLegacy"]
    W --> R["池化 RM · reliable_dev<br/>routeTransfer / resolveRoute"]
    B --> V["虚拟 Jetty + 虚拟 target<br/>RealUrmaAdapter → URMA"]
    V --> BP["BONDP provider<br/>调度端口、转换 WR、还原完成"]
    R --> S["PathRouter 选物理路径<br/>PooledPlane 提交本次尝试"]
    S --> C["PooledReliability<br/>检查路径、登记尝试、裁决完成"]
    C -->|"tryLease / claimPost"| L["JettyLaneService<br/>发送池、JFC 额度、任务并发上限"]
    C -->|"拿到租约后回调 post"| P["PooledPlane::post<br/>物理 Jetty + 物理 target"]
    P --> U["RealUrmaAdapter::postOne → URMA"]
    BP --> HW["物理 provider → 设备发送队列"]
    U --> HW
    classDef bond fill:#eaf2ff,stroke:#5279ad,color:#193858
    classDef rel fill:#e4f6ee,stroke:#398166,color:#144834
    class B,V,BP bond
    class R,S,C,L,P,U rel
```

图按职责并列。BONDP 注册了 URMA 的操作表，`reliable_dev` 是 TENT 暴露的逻辑设备名，二者没有上下游依赖。本文以 Mooncake `fe13faad` 为准，provider 示例使用 [FindUrma.cmake 固定的 UMDK 版本](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-common/FindUrma.cmake) `8cdca734`。后文的文件链接均指向仓库源码，UMDK 文件名相对其 `src/urma/` 目录。

**时序图读法**　全文固定八条竖线，从左到右依次为调用方、TENT 引擎、UB 运行时、PooledPlane、共享核心、资源管理、URMA、对端。空竖线表示该角色在本图没有动作。竖线按职责划分，同一竖线上的事件可能发生在不同线程。

- **UB 运行时**包括 `UbTransport`、`Device`、`UbWorkers` 和探测调度、健康判断。独立 WR 示例中，这条线代表独立 `Device`。
- **共享核心**包括 `PathRouter` 和 `PooledReliability`。**资源管理**包括端点、段、配额、Jetty 池、排空控制器和探测资源提供者。
- **URMA**包括适配器、provider 和本地硬件队列。**对端**既可表示处理引导 RPC 的服务，也可表示被单边 WRITE 写入的远端内存。

### 1.1 从哪里分支

| 看哪一层 | BONDP 路径 | 可靠性模块路径 |
| --- | --- | --- |
| 安装时 | 本文对照组为 `trans_mode=rm`、`jetty_pool/enable=false`，且实际选中了 bonding 设备。非池化 RM 也可使用物理设备 | `trans_mode=rm`、`jetty_pool/enable=true`，通过安装校验后为 `kRmPooled`，只选物理设备，`virtualDeviceName()` 返回 `reliable_dev` |
| 每片选路 | TENT 解析虚拟 endpoint，物理端口留给 BONDP 决定 | TENT 以物理端口对构造候选，调用共享的 `PathRouter` |
| 每片投递 | `postLegacy → adapter_->post → postDetailed → postNative`，传虚拟 Jetty | `processPendingPooled → PooledPlane → PooledReliability → PooledPlane::post → postOne → postNative`，传租出的物理 Jetty |
| 完成 | `bondp_poll_jfc` 处理物理完成，返回虚拟 CR。TENT 走 `gate::onRealCr` | 直接轮询物理 JFC。TENT 走 `PooledPlane::handleCompletion → core_.progress` |

在 [processPending](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2775) 里设两个断点就能分清分支。先看 `route.metadata->ready_paths`，它决定是否先查就绪路径表。再看 [pooledPoolFor(endpoint)](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2881)，它决定走池化投递还是 [postLegacy](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2891)。**池化冷启动也会进 `resolveRoute`。** 从函数名推断模式容易看错。

BONDP 侧可以沿 `lib/urma/bond/bondp_provider_ops.c` 的操作表读到 `bondp_datapath.c`。发送链是 `bondp_post_jetty_send_wr_sched → bondp_post_send_wr → bondp_post_send_wr_no_store / bondp_post_send_wr_list_and_store → schedule_send_wr → 转换并组织物理 WR → comp_post_send → urma_post_jetty_send_wr(物理 Jetty)`。这里的物理调度已经发生在 TENT 的原生调用之后。

**同一条 WR 的物理路径在哪里选定**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    T->>W: 提交 UB 请求
    alt 非池化 RM，选中 bonding 设备
        W->>L: 取虚拟端点和 Jetty
        W->>U: postLegacy 投递虚拟 WR
        U->>U: BONDP 选端口并转换 WR
        U->>X: 物理 WRITE
    else 池化 RM，使用 reliable_dev
        W->>C: PathRouter 选择物理路径
        C-->>W: 返回已预留的候选下标
        W->>P: 提交物理路径
        P->>C: submit
        C->>L: 租用物理 Jetty
        C->>P: 回调 post
        P->>U: postOne 投递物理 WR
        U->>X: 物理 WRITE
    end
```

### 1.2 可靠性模块内部由谁做什么

| 组件 | 输入与职责 | 交给下一层的结果 |
| --- | --- | --- |
| [UbTransport / TentUbHost](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub_transport.cpp#L15) | 接 TENT 请求、段表、内存位置、引导 RPC 和进度通知 | 设备 batch 和 `Request` 列表 |
| [tent::ub::Device](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L411) / [UbWorkers](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L104) | 建物理 Context、JFC、池、endpoint 缓存和工作线程，拆分任务，收集路径事实 | 一片数据、所选 endpoint、段引用和配额 |
| [PathRouter](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/path_router.cpp#L42) / [UbPathRegistry](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/path_registry.cpp#L567) | 前者按实时信息排序并回调预留，后者保存路径版本、路径与共享目标的在途量 | 候选下标、`UbPostPath` 和可核验的 `UbPathVersion` |
| [PooledPlane](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L85) | 实现 `PooledHost`，把 TENT 的一次尝试映射到共享核心，回调中构造 WR | `BusinessRecord` 把业务切片、核心令牌和硬件完成连起来 |
| [PooledReliability](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/pooled_host_api.cpp#L71) | 核验路径代次，调用租约接口，登记尝试，汇合受理结果、CQE 和排空证明 | 一次性 `Settlement`，分别说明执行结果与租约处置 |
| [JettyLaneService](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/jetty_lane_service.cpp#L43) / [SendJettyPool](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L277) | 控制任务并发、独占发送 Jetty、预留共享 JFC 的完成额度，检查投递资格 | `LeaseWithCredit` 及其代次、成员身份 |
| [RealUrmaAdapter](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L1454) | 在中立的 `WorkRequest / Completion` 与原生 URMA 结构间转换 | 原生 post 受理证据和 poll 完成记录 |
| [ProbeLinkManager](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L1673) / [JettyDrainController](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/jetty_drain_controller.cpp#L254) | 前者判断路径能否接新业务，后者证明旧 Jetty 是否已停止访问内存 | 路径健康状态和旧尝试的排空证明，分别消费 |

源码中有两个 `Device`。TENT 走上表的 `mooncake::tent::ub::Device`。另一入口 [mooncake::ub_reliability::Device](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L304) 供宿主显式提交原生格式的 WR，自管队列和轮询。两者复用 `ub-reliability-core/` 中的算法，各自持有状态。[构建关系](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/CMakeLists.txt#L5) 也体现了这一点。开启 `USE_UB_RELIABILITY` 时 TENT 链接 `ub_reliability_portable`，关闭时由 `tent_ub_portable` 编译同一份核心源码。运行时是否池化由 [resolveUbRuntimeMode](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/params.h#L1633) 决定。

## 2. 正常发送 · 先固定这一个 8M 包

取一次从本机向远端内存写入 **8 MiB（8,388,608 字节）** 的业务请求。这里的“包”指调用方的一次 WRITE。WR 是提交给设备的工作请求，SGE 描述一段地址和长度，Jetty 是通信端点，JFC 是完成队列。设备在队列中写入完成项（CQE），provider 解析后向软件返回完成记录（CR）。后面能从代码算出 WR 数量，线上报文数还取决于设备和协议分段。

假设两端已安装池化 RM、注册内存，发送端已打开远端段。取直接提交、无 staging、单请求、两条可用物理路径 A 和 B。人为设定有效 `slice_size=1 MiB`，任务并发上限 `K=4`，其他资源充足。地址、令牌、路径和完成顺序均为推演值。下面的 C++ 片段省略初始化和错误处理，`local`、`remote_addr` 来自真实注册区间。

```cpp
using namespace mooncake::tent;
Request r{};
r.opcode = Request::WRITE;
r.source = local;                  // 示例 0x10000000
r.target_id = peer;                // 示例 42，发送端持有的远端段句柄
r.target_offset = remote_addr;     // 示例 0x80000000，UB 用它作为远端地址
r.length = 8ULL * 1024 * 1024;
r.transport_hint = UB;
auto batch = engine.allocateBatch(1);
auto submitted = engine.submitTransfer(batch, std::vector<Request>{r});
```

[Request 定义](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/common/types.h#L155) 中的 `target_id` 用来查段，`target_offset` 在这条 UB 路径上直接参与远端地址运算。设备安装时会用非零的 `max_read_size`、`max_write_size` [收紧切片上限](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L846)。[参数默认值](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/params.h#L226) 为 64 KiB，按该值会产生 **128 片**。本例用 1 MiB 便于逐片看完，K 的[默认值](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/params.h#L283) 为 4。

### 2.1 全调用链一览

先看一次成功 WRITE 跨过哪些线程，再沿缩进查具体函数。每行右侧说明该步的作用。下文用 S3 表示第三片，C17 是它首次投递的核心令牌，D103 是同一次投递写入原生 WR 的完成令牌。这里假设 endpoint 已就绪，首次握手见第 4.2 节。

**一笔请求，八次投递，一次任务完成**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    H->>T: submitTransfer
    T->>W: 提交 8 MiB WRITE
    W->>W: 切成 8 片并入队
    T-->>H: 返回提交状态
    loop 每片独立推进，最多同时持有 4 个任务许可
        W->>C: 选路并预留配额
        W->>P: 提交选好的路径和切片
        P->>C: 提交本次尝试
        C->>L: 租用并确认 Jetty
        C->>C: 登记尝试和租约
        C->>P: 回调 post
        P->>U: 投递 1 条 WR
        U->>X: 写入对应地址区间
        W->>U: 轮询 JFC
        U-->>W: 返回完成记录
        W->>P: 按令牌分发完成
        P->>C: 汇合受理与完成证据
        C-->>P: 返回结算结果
        P->>W: 释放资源，交付切片
    end
    W-->>T: 第 8 个切片终结，通知进度
    H->>T: 查询公开任务
    T-->>H: COMPLETED，8 MiB
```

**① 调用线程 · 建立任务并交给发送队列**

```text
TransferEngine::allocateBatch                      // 申请可容纳一个公开任务的批次
  TransferEngineImpl::allocateBatch                // 建立引擎侧批次记录
TransferEngine::submitTransfer                     // 提交一条 8 MiB WRITE
  TransferEngineImpl::submitTransfer               // 协调任务准备和提交
    prepareSubmit                                  // 生成公开任务和实际请求的映射
      mergeRequests                                // 单请求原样通过
      resolveTransport → getTransportType          // 选定 UB 传输
    commitPreparedSubmit                           // 登记 TaskInfo 并按传输类型分组
      UbTransport::allocateSubBatch                // 分配 UB 子批次外壳
        Device::allocateSubBatch                   // 为设备任务列表预留空间
      attachProgressNotifier                       // 把进度通知关联到原 batch
      UbTransport::submitTransferTasks             // 解开子批次，转交请求和回调
        Device::submitTransferTasks                // 校验地址和长度，计算片数
          UbTask::create → addSlice × 8 → seal     // 创建任务并固定八片的地址范围
          UbWorkers::submitBatch                   // 校验整批任务和排队容量
            UbSlice::markQueued → queues_[priority]  // 标记已排队，按优先级交给发送线程
```

**② posting 线程 · 每次取一片，选路并投递**

```text
UbWorkers::postingLoop → popPending                // 从就绪队列取出一片
  processPending                                   // 检查取消标志和截止时间
    buildRoute → localLocationOf                   // 查远端区间和本地内存位置
    routeTransfer → ReadyPaths::find               // 查当前可用的候选路径表
      PathRouter::select → route                   // 从候选中挑一条可预留的路径
        inspect → betterPathScore                  // 采样健康和负载，比较路径优先级
        tryReserve → QuotaManager::tryAcquire      // 预留该片的字节数和 WR 配额
    UbBufferManager::findLocal → importRemote      // 取得所选 Context 上的两端内存段
    UbEndpoint::tryAcquireOutstanding              // 登记端点在途量
    UbSlice::beginAttempt                          // 为本片生成带路径的尝试编号
    processPendingPooled                           // 进入池化 RM 分支
      PooledPlane::submitPooled                    // 封装切片、路径和资源回调
        publishEligible → core_.observePath        // 向核心报告路径可用及端点代次
        PooledReliability::submit                  // 核验路径并协调这次投递
          JettyLaneService::tryLease               // 申请一份独占发送租约
            UbTask::tryAcquireAttemptSlot          // 占用任务的一个并发许可
            SendJettyPool::tryLease → reserveLane  // 寻找空闲且有完成额度的成员
              JfcCreditLedger::tryReserve          // 为该 WR 预留一个 JFC 额度
          JettyLaneService::claimPost              // 确认这份租约仍可投递
            evaluateJettyLaneClaim                 // 比较租用前后的路径故障代次
              SendJettyPool::tryClaimPost          // 在池锁内复核成员和代次
          attempts_.try_emplace                    // 登记核心令牌 C17，保留租约
          PooledPlane::post                        // 核心回调宿主，准备实际投递
            UbWorkers::makeRecord                  // 分配完成令牌 D103 并关联 S3
            UbPathRegistry::tryCharge              // 给路径和共享目标计入在途量
            UbSlice::tryCommitPost                 // 确认本次尝试仍有效，标为已提交
            UbWorkers::makeWorkRequest             // 填写操作、地址、长度和段句柄
            records_.emplace                       // 先发布 D103，便于早到的 CQE 回查
            UbEndpoint::rmTarget                   // 取得导入的远端目标 Jetty
            RealUrmaAdapter::postOne → postNative  // 把单片翻译成一条原生 WRITE
              urma_post_jetty_send_wr              // 向物理 Jetty 提交 WR
            classifyPostAcceptance                 // 根据返回值和 bad_wr 判断受理情况
        PooledPlane::finalizeRecord                // 在 post 返回后尝试结算
          PooledReliability::progress → tryFinalize  // 若完成尚未到达，继续保留资源
```

**③ polling 线程 · 回查完成记录，归还资源，累计字节**

```text
UbWorkers::pollingLoop → pollBusinessSlot          // 轮询本线程负责的业务 JFC
  UbJfc::poll → pollWithDeferred                   // 优先取出暂存的完成记录
    RealUrmaAdapter::poll → urma_poll_jfc          // 从物理完成队列读取 CR
      convertCompletion                            // 提取状态、字节数和 D103
  UbWorkers::dispatchCompletion → findRecord       // 按 D103 找回 S3 的业务记录
    PooledPlane::handleCompletion                  // 转到对应的核心尝试 C17
      onHandlerEnter → makeWrFacts                 // 保护处理现场，校验状态和长度
      onCompletion → onHandlerExit                 // 记入完成证据，退出保护区
      finalizeRecord → core_.progress              // 汇合 post 和 CQE 两侧的证据
        tryFinalize                                // 证据齐全时生成唯一结算结果
      PooledPlane::applySettlement                 // 把核心结果转换成业务处置
        UbWorkers::onSettle                        // 记录本次尝试的逻辑结果
        releaseOwnerResources                      // 归还配额、Jetty、JFC 额度和许可
        recordSuccessEvidence                      // 更新路径成功记录和带宽估计
        eraseRecord → deliverSettlement            // 移除 D103，再交付本次结果
          UbSlice::resolveAttempt                  // 核对尝试编号，确认 S3 成功
            notifyTaskTerminal                     // 把 S3 的终态交给所属任务
              UbTask::onSliceTerminal              // 按片号去重，累加 1 MiB
                maybeFinalizeLocked                // 检查八片是否都已结束
              terminal_callback_ → notify_progress  // 最后一片触发任务终态通知
```

**④ 查询线程 · 读到公开任务终态并释放批次**

```text
TransferEngine::getTransferStatus                  // 按 batch 和公开任务号查询
  TransferEngineImpl::getTransferStatus            // 找到负责实际传输的任务
    pollTaskStatus                                 // 按传输类型和子任务号查询
      UbTransport::getTransferStatus               // 取出 UB 设备批次
        Device::getTransferStatus                  // 定位对应的 UbTask
          UbTask::transferStatus                   // 读取聚合状态和累计字节
    updateTaskStatusAfterPoll                      // 更新引擎侧任务状态
    public_length → maybeFireSubmitHooks           // 成功时回填公开长度，检查通知条件
TransferEngine::freeBatch                          // 申请释放批次
  TransferEngineImpl::freeBatch                    // 检查终态与剩余引用，决定回收时机
    UbTransport::freeSubBatch → Device::freeSubBatch  // 释放 UB 任务列表和子批次
```

### 2.2 八片的地址、在途量与完成口径

[Device::submitTransferTasks](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L2608) 先查 batch 容量、空指针、空区间和地址溢出，再按 `ceil(length / slice_size)` 检查 `max_slices_per_task`。下面是[切片循环](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L2685)的等价简写。

```cpp
for (size_t off = 0; off < r.length; ) {
    UbSliceSpec spec;
    spec.length = std::min(slice_size, r.length - off);
    spec.local_address = static_cast<char*>(r.source) + off;
    spec.remote_address = r.target_offset + off;
    spec.request_offset = off;
    spec.max_retries = params.max_retries;
    task->addSlice(spec);
    off += spec.length;
}
task->seal();
```

| 片名（slice_id） | 相对偏移 | 本地起址 | 远端起址 | 长度 |
| --- | ---: | --- | --- | ---: |
| S1 | 0 MiB | `0x10000000` | `0x80000000` | 1 MiB |
| S2 | 1 MiB | `0x10100000` | `0x80100000` | 1 MiB |
| **S3** | **2 MiB** | **`0x10200000`** | **`0x80200000`** | **1 MiB** |
| S4 | 3 MiB | `0x10300000` | `0x80300000` | 1 MiB |
| S5 | 4 MiB | `0x10400000` | `0x80400000` | 1 MiB |
| S6 | 5 MiB | `0x10500000` | `0x80500000` | 1 MiB |
| S7 | 6 MiB | `0x10600000` | `0x80600000` | 1 MiB |
| S8 | 7 MiB | `0x10700000` | `0x80700000` | 1 MiB |

[UbTask::addSlice](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/slice.h#L817) 从 1 分配片号。S3 覆盖远端半开区间 `[0x80200000, 0x80300000)`。八片合起来恰好覆盖 `[0x80000000, 0x80800000)`，每片引用原缓冲区的一段。**成功且无重试时，1 个公开任务对应 1 个 UbTask、8 个 slice、8 次单 WR 投递和 8 条业务完成记录。** K 限制同时持有任务许可的尝试数，八片无需分成两轮同步等待。

## 3. 提交线程 · 从 batch 到八个 PendingSlice

**发包前已经准备了什么。** [UbTransport::install](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub_transport.cpp#L85) 将 TENT 的控制服务包装成 `TentUbHost`，交给 `Device::install → Impl::install`。设备打开物理 Context，建立本地 target 和导入 target 的注册表、发送池与共享 JFC，挂接异步排空控制器，再创建路径注册表和冷启动调度器。[安装代码](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L1031) 将端点查询、退役和就绪通知等回调[传给 UbWorkers](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L1489)。因此后面看到的 `cached_endpoint_resolver_`、`endpoint_retirer_` 都有具体实现。

两端分别注册各自的内存。[registerLocalMemory](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L1082) 经 `UbTransport::addMemoryBuffer → Device::addMemoryBuffer → UbBufferManager::addBuffers → addBufferInternal` 在对应 Context 调用 [registerLocalSegment → urma_register_seg](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L1735)。[缓冲区元数据](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/buffers.cpp#L256) 让另一端能按物理设备找到可导入的段描述。发送端通过 `openSegment` 获得段句柄 42。下文的引导 RPC 交换端点描述，8 MiB 数据走 WRITE。

**提交线程如何把八片交给工作线程**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    H->>T: allocateBatch(1)
    T-->>H: 返回 batch
    H->>T: submitTransfer
    T->>T: prepareSubmit 选 UB
    T->>W: allocateSubBatch
    T->>T: 挂接进度回调
    T->>W: submitTransferTasks
    W->>W: create → addSlice × 8 → seal
    W->>W: submitBatch 按优先级入队
    Note over T,W: 入队后 posting 线程即可取片
    W->>W: 加入 task_list，开启通知
    W-->>T: notify_progress
    T-->>H: 提交返回，另查完成状态
```

1. **建立公开任务。** [submitTransfer](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transfer_engine.cpp#L147) 进入 [TransferEngineImpl::submitTransfer](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L3086)。[prepareSubmit](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L2318) 对单请求免去合并排序，`resolveTransport → getTransportType` 选中 UB。本例空 batch 的公开 `task_id=0`。
2. **建立设备子任务。** [commitPreparedSubmit](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L2450) 记录 `TaskInfo`，按 transport 分组，首次使用时分配 `UbSubBatch` 并挂接 `notify_progress`。本例 `type=UB, sub_task_id=0`。若启用运行时队列且满足入队条件，入口改经 [enqueuePreparedSubmit → refillDispatchWindow → dispatchQueuedOwner](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L2926)，同样在 `transport->submitTransferTasks` 汇合。
3. **发布切片。** [UbTransport::submitTransferTasks](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub_transport.cpp#L136) 解开 `UbSubBatch`，传入 `Device::Batch`。设备按第 2 节建好一个已 seal 的任务，池化时把设备掩码设成 `~0ULL`，让设备内部选物理路径。[UbWorkers::submitBatch](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L580) 先校验整批任务，再按 `queued + parked + need` 校验队列预算。通过后逐片 `markQueued()`，将 `{task, slice, device_mask, priority, target_id, opcode}` 和提交时间放进 `queues_[priority]`。
4. **允许查询。** [submitBatch 返回后](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L2707)，设备把任务加入 `batch.task_list`，再置 `progress_armed=true`，主动通知一次。这样即使工作线程抢先完成，查询方也能找到任务。此时 `submitted.ok()` 只说明提交调用成功，数据完成看 `TransferStatus.s`。

## 4. posting 线程 · 跟着 S3 找到物理路径 A

[postingLoop](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L952) 在 `popPending` 取出 S3 后调用 [processPending](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2721)。它先查取消标志和请求截止时间，采样各等待队列的版本，然后开始查路。下面假定 S3 第一次真正投递时选中 A。

### 4.1 地址怎样变成候选路径

[buildRoute](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1640) 调用 `withCachedSegment(42, ...)` 固定远端段快照，`findBuffer(0x80200000, 1048576)` 校验整片落在已注册区间。首次访问通过 `decodeBufferMetadata` 解析 UB 属性，得到远端设备和段描述，后续切片可以复用同一快照和 buffer 的解析结果。`localLocationOf` 给出本地内存位置，供拓扑排序使用。

[routeTransfer](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/reliable_path_selection.cpp#L24) 先查 `ReadyPaths::find`。查找条件包含内存位置、设备掩码、对端、endpoint 和健康代次等。就绪表缓存的是**可供评估的一组边**，每次仍要重新读负载和可用性。下面先走首次访问，再回到热路径。

### 4.2 首次访问要经过哪次 RPC

[resolveRoute](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1884) 从 `orderedLocalDevices / orderedRemoteDevices` 及允许的邻接关系生成端口对，检查探测健康信息，再由 [PathRouter::planResolution](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/path_router.cpp#L113) 安排解析顺序和握手上限。池化 RM 的 posting 线程只查 endpoint 缓存。若还有别的就绪候选，可以先用它们。当没有就绪候选且正在握手时，S3 暂挂到 `kPathUnavailable`，不占发送 Jetty。

**冷启动 · 只让控制线程等待握手**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    W->>L: lookupCachedEndpoint
    L-->>W: 未命中
    W->>W: 调度冷启动，暂挂 S3
    Note over W,L: 以下握手在控制执行器上进行
    W->>L: getOrCreate → prepare
    L-->>W: 本端 BootstrapDescV2
    W->>T: TentUbHost::bootstrap
    T->>X: BootstrapUb RPC
    X->>X: 身份校验，bindRm
    X-->>T: 回传 RM target 描述
    T-->>W: 返回对端描述
    W->>L: 校验身份，bindRm
    L->>U: 首次导入目标 Jetty
    U-->>L: 物理 target 句柄
    W->>W: noteColdPathReady，唤醒等待者
```

```text
posting 线程
  resolveRoute → cached_endpoint_resolver_ → Device::Impl::lookupCachedEndpoint
  缓存未命中 → AsyncColdResolveScheduler::request ⇢ 控制执行器
  没有现成候选 → deferPending(kPathUnavailable)

本端控制执行器
  AsyncColdResolveScheduler::run → Device::Impl::resolveEndpoint → resolveEndpointLeader
    EndpointStore::getOrCreate → 新建时 UbEndpoint::prepare
    UbEndpoint::makeBootstrapDescV2
    TentUbHost::bootstrap → ControlClient::bootstrapUb → RPC BootstrapUb ⇢

对端 RPC
  ControlService::onBootstrapUb → Device::Impl::onBootstrap → onBootstrapRm
    anchorPeerIdentityFromSegment → EndpointStore::getOrCreate
    UbEndpoint::bindRm → makeBootstrapDescV2 ⇢ 回传目标描述

本端收到响应
  校验对端身份 → UbEndpoint::bindRm → recordReadyEndpoint
  就绪回调 → UbWorkers::noteColdPathReady ⇢ reflowDeferred → 再次取片
```

可以从 [调度器](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/cold_resolve_scheduler.cpp#L67)、[本端握手](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L1956)、[RPC 客户端](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/control_plane.cpp#L191)、[RPC 服务端](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/control_plane.cpp#L713) 跟到 [对端 RM 处理](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L2294)。双方在 [bindRm](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/endpoint.cpp#L501) 中核验对端信息。池化 target 首次导入走 `UbImportedTargetRegistry::acquire → ContextTargetImportBroker::importTarget → RealUrmaAdapter::importRemoteTarget → urma_import_jetty`，后续可复用引用。[导入注册表](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/target_registry.cpp#L453) · [原生导入](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L2093)

至此拿到了“发给哪个远端 Jetty”的答案。发送数据所需的远端内存句柄由后面的 `importRemote` 单独取得。

### 4.3 同样两条路径，为什么 S3 选 A

解析器为具备完整目标信息的 endpoint [发布路径版本](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2318)。`UbPathVersion` 携带池键、对端实例、远端端口与 profile、拓扑和目标代次。可缓存的边写回就绪表。冷路径在 [resolveRoute](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2473)、热路径在 [routeTransfer](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/reliable_path_selection.cpp#L107) 调用相同的 [PathRouter::select → route](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/path_router.cpp#L42)。

先排除不可达、已过期、不健康、池不可租或配额不足的候选。可选路径按 [betterPathScore](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/include/ub_reliability/core/path_score.h#L32) 逐项比较，遇到第一处差异即可决定顺序。假设两条路径都通过筛选。

| 路径 | 本地端口 → 远端设备 | 拓扑排名 | 归一化在途负载 | 结论 |
| --- | --- | ---: | ---: | --- |
| A | 0 → 2 | 0 | 0.25 | 同拓扑排名下压力更低，先预留 |
| B | 1 → 3 | 0 | 0.50 | 本轮备选 |

前两项相同时继续比较归一化 WR 负载、路径在途 WR 和字节、共享 target 压力、带宽样本、重试轮转顺序以及设备 ID。选中 A 后回调 [QuotaManager::tryAcquire](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/quota.cpp#L84) 预留 1 MiB 和一笔 WR 的额度。如果被并发线程抢先占用，路由器重新采样其余候选并尝试 B。

**热路径 · 先评分，再用预留结果确认选择**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    W->>L: 查就绪表和端点版本
    L-->>W: 候选 A、B
    W->>C: PathRouter::select
    C->>W: inspect 回调
    W->>L: 读路径负载、配额和池容量
    L-->>W: 当前资源快照
    W-->>C: 返回两条路径的 PathFacts
    C->>C: betterPathScore 首选 A
    C->>W: tryReserve(A)
    W->>L: tryAcquire(A, 1 MiB)
    alt 预留成功
        L-->>W: 已扣减 A 的配额
        W-->>C: true
        C-->>W: 返回 A 的下标
    else 配额被其他线程抢占
        L-->>W: A 的配额不足
        W-->>C: false
        C->>W: 重采样其余候选，尝试 B
        W->>L: tryAcquire(B, 1 MiB)
        L-->>W: B 的预留结果
        W-->>C: 返回是否预留成功
        C-->>W: 预留成功则选 B，否则暂缓
    end
```

### 4.4 查段并建立尝试

[processPending 后半段](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2816) 依次拿到下面四样东西。

| 调用 | S3 的结果 |
| --- | --- |
| [findLocal](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/buffers.cpp#L514) | 在本地端口 0 查到覆盖 `0x10200000` 起 1 MiB 的注册段 |
| [importRemote](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/buffers.cpp#L571) | 选择远端设备 2 的段描述，在本地端口 0 的 Context 查导入缓存。缺失时调用 `importRemoteSegment → urma_import_seg` |
| `endpoint->tryAcquireOutstanding(1048576)` | 在已预留路径配额之外，登记 endpoint 的在途量 |
| [slice->beginAttempt(path)](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/slice.h#L269) | `kQueued → kPosting`，得到 `UbAttemptToken{3, 1, A}`。假设 `A={local_topology_id=0, remote_segment_id=42, remote_device_id=2, endpoint_generation=7}` |

此时还没有向设备提交 WR。配额、endpoint 在途量、切片尝试都已落实，下一步才领取发送资源。

## 5. 从 S3 的尝试到一条原生 WRITE

### 5.1 谁调用谁，谁持有什么

[processPendingPooled](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L3006) 调用 [PooledPlane::submitPooled](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L85)。它把前面的路径、端点、段、配额和切片尝试放进 `Attempt`，用 `JettyLaneState` 保存取还资源的回调。[pathIdFor](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_host_api.cpp#L10) 把本地端口、远端段和远端设备混合成稳定的 `PathId`，endpoint 代次 7 另外传入，便于区分同一物理路径上的新旧端点。

**S3 第一次尝试 · 先拿租约，再回调投递**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    W->>P: submitPooled(S3, A)
    P->>C: observePath(A, 代次 7)
    P->>C: submit
    C->>L: tryLease
    L->>W: 申请任务许可
    W-->>L: 占用 1 个 K 槽
    L->>L: 选 Jetty，预留 JFC 额度
    L-->>C: 返回租约
    C->>C: 复查路径代次
    C->>L: claimPost
    L-->>C: 允许投递
    C->>C: 登记 C17
    C->>P: post(C17)
    P->>W: makeRecord，取得 D103
    P->>L: tryCharge，登记在途量
    P->>P: 确认提交，发布记录
    P->>U: postOne，令牌 D103
    U-->>P: kAccepted
    P-->>C: 返回受理证据
    C-->>P: kSubmitted，C17
    P->>C: progress(17)
    C-->>P: 尚缺 CQE，保留租约
```

核心收到的 [submit 参数](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L232) 只有一个选好的 `Candidate`。路径筛选在上一步完成。[PooledReliability::submit](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/pooled_host_api.cpp#L71) 按以下顺序执行。

1. 在核心锁内查 `eligible`，记下 `evidence_epoch`。释放锁后调用 [JettyLaneService::tryLease](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/jetty_lane_service.cpp#L43)。先通过 `tryAcquireAttemptSlot` 占 S3 所属任务的一个 K 槽，再记录探测故障代次。
2. [SendJettyPool::tryLease](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L318) 从池的空闲成员中挑选 Jetty，同时用 `JfcCreditLedger::tryReserve` 预留该成员所用 JFC 的一个完成额度。四个 K 槽用完时，第五片可经 `deferAttempt → deferPending(kTaskPermit)` 暂挂。释放槽位后经 [reflowDeferred](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L976) 重新入队，重试预算保持不变。
3. 再查核心路径代次，随后 [claimPost](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/jetty_lane_service.cpp#L101) 对比探测故障代次，并经 [tryClaimPost](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L1481) 在池锁内核验成员、lane 代次、错误代次和停止状态。核心在登记令牌前再次确认路径有效。即使借用期间经历了一次故障又恢复，旧租约也要重新核验。
4. 核心把这次尝试写入 `attempts_`，释放核心锁后回调宿主 `post`。这里的宿主就是 `PooledPlane`。核心返回的 `kSubmitted` 表示已登记并调用了 post，是否被硬件受理由单独的 `PostAcceptance` 表达。

**K 槽用完时 · S5 等 S3 归还许可**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    Note over W,L: S1 至 S4 已占满 4 个 K 槽
    W->>P: 尝试提交 S5
    P->>C: submit
    C->>L: tryLease
    L->>W: tryAcquireAttemptSlot
    W-->>L: 许可已用完
    L-->>C: 未取得租约
    C-->>P: kUnavailable
    P->>L: 释放端点在途量和配额
    P->>W: deferAttempt，暂挂 S5
    Note over W,U: S5 尚未 post，无需等待硬件完成
    P->>W: S3 结算，释放一个许可
    W->>W: reflowDeferred 使 S5 重新入队
    W->>P: 重新选路后提交 S5
```

### 5.2 一片数据为什么有几个编号

| 示例标识 | 生成处 | 用途 |
| --- | --- | --- |
| `(batch, task_id=0) → (UB, sub_task_id=0)` | TENT 提交时 | 对外查询同一笔 8 MiB 请求 |
| `UbAttemptToken{3,1,A}` | `UbSlice::beginAttempt` | 只允许 S3 的当前尝试改变 S3 状态。池的 `AttemptKey` 还带 task 身份 |
| `host_attempt_id` | `PooledPlane::submitPooled` | 将宿主这次提交与核心返回的结算关联 |
| C17 即 `record->pooled_core_token=17` | 核心 `attempts_` | `onCompletion(17,...)`、`progress(17,...)` 和 `onFence(17)` 的索引 |
| D103 即 `record->core.token=103` | [UbWorkers::makeRecord](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2670) 调 `nextCompletionToken` | 写入 `work.token` 和原生 `wr.user_ctx`，供 poll 线程查 `records_[103]` |

C、D 是本文为方便跟踪加的前缀。**在 TENT 池化路径中，CQE 带回 D103，再由业务记录找到 C17。** 即使两套计数器偶尔给出相同整数，也不能互换。

### 5.3 先登记，再敲门铃

[PooledPlane::post](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L348) 把租约、JFC credit、K 槽、段引用和 C17 交给 `BusinessRecord`。有有效路径版本时，`tryCharge(version, 1048576, 1, ...)` 再次校验版本并给路径和共享目标计入在途量。[tryCommitPost](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/slice.h#L330) 认领当前尝试，S3 变成 `kPosted`。这里仍在软件侧。

[makeWorkRequest](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2601) 填充地址、长度、段和 D103。进入 `CoreHandlerScope` 后，[先把记录发布到 records_](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L421)，并登记 lane 引用。接着从租约取本地发送 Jetty，以 `worker_index % max(1, endpoint->jettyCount())` 为槽位参数，调用 [rmTarget](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/endpoint.cpp#L1060) 取远端 target。两者分别指定从哪里发和发给谁。

[RealUrmaAdapter::postOne](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L2552) 将单条请求作为长度为 1 的 span 交给 [postNative](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L2349)，校验段与 Jetty 属于同一个 Context、地址没有越界，再把 S3 翻成下面的原生字段。代码按实际值简写。

```cpp
urma_sge_t src{}, dst{};
src.addr = 0x10200000;  src.len = 1048576;  src.tseg = local->native();
dst.addr = 0x80200000;  dst.len = 1048576;  dst.tseg = remote->native();
urma_jfs_wr_t wr{};
wr.opcode = URMA_OPC_WRITE;
wr.flag.bs.complete_enable = 1;
wr.tjetty = request_target;
wr.user_ctx = 103;
wr.rw.src.sge = &src;  wr.rw.src.num_sge = 1;
wr.rw.dst.sge = &dst;  wr.rw.dst.num_sge = 1;
wr.next = nullptr;
urma_jfs_wr_t* bad_wr = nullptr;
// 实现还会先在 JFC 上 retainSegment，保护在途的本地段和远端段。
int rc = urma_post_jetty_send_wr(real_jetty->native(), &wr, &bad_wr);
```

[原生赋值和调用](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L2472) 中，READ 会交换源和目的 SGE。WRITE 的远端目标已经通过 RM 引导导入，本次数据传输无需对端应用为 S3 另投一条 RECV。

### 5.4 从 liburma 到物理队列

下面以 UMDK 的 UDMA provider 为例。实际加载的 provider 由 Jetty 所属设备决定。可按以下文件和函数在固定版本中定位。

```text
lib/urma/core/urma_dp_api.c:360    urma_post_jetty_send_wr
  get_ops_by_urma_jetty → dp_ops->post_jetty_send_wr
hw/udma/udma_u_ops.c:107           操作表绑定到 udma_u_post_jetty_send_wr
hw/udma/udma_u_jetty.c:473         udma_u_post_jetty_send_wr
hw/udma/udma_u_jfs.c:1070            udma_u_post_sq_wr
                                       udma_u_post_one_wr
                                         udma_check_sge_num_and_opcode
                                         udma_set_sqe → udma_parse_jfs_wr
                                           URMA_OPC_WRITE → udma_fill_write_sqe
                                       UDMA_TO_DEVICE_BARRIER
                                       udma_write_dsqe / udma_write_multi_bb_dsqe / udma_update_sq_db
```

`udma_u_post_one_wr` 在发送队列写入描述符，按占用的基本块把 `wr->user_ctx` 存到 `sq->wrid[]`，推进生产者索引 `pi`。正常启用门铃时，provider 在内存屏障后按条件选择直接写描述符或更新 SQ doorbell，通知设备执行。这里可以解释 D103 如何保留，也说明一个 WR 占多少队列块和网络上发多少报文是不同问题。

正常返回 `URMA_SUCCESS`，本次 `posted_count=1`，[classifyPostAcceptance](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/provider_adapter.h#L429) 给出 `kAccepted`。post 返回后 `submitPooled` 主动执行一次 `finalizeRecord`。若此时尚未见到 CQE，核心保留 C17 和租约，posting 线程可继续取其他切片。

**原生边界 · CPU 收到 post 返回和设备完成 WRITE 是两个事件**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    P->>U: postOne，提交 S3
    U->>U: 校验 SGE，保留两端段引用
    U->>U: 写 SQ，保存 wrid = 103
    U->>U: 内存屏障后通知设备
    par CPU 侧记录受理结果
        U-->>P: kAccepted
        P-->>C: 记录 post 返回
    and 设备执行单边写
        U->>X: 写入 0x80200000 起的 1 MiB
        U->>U: 在 JFC 产生完成项
    end
```

## 6. polling 线程 · 一个 CQE 怎样变成 8 MiB 完成

### 6.1 用 D103 找到 C17

1. [pollingLoop](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1021) 轮询分给本线程的业务 JFC。[pollBusinessSlot](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1343) 每次最多取 64 条，经过 [UbJfc::poll](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/jfc.cpp#L10) 和 [pollWithDeferred](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/provider_adapter.h#L769)。先取暂存的完成，若没有再走 [RealUrmaAdapter::poll](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L2684)。
2. `lib/urma/core/urma_dp_api.c:250` 的 `urma_poll_jfc` 调用 `dp_ops->poll_jfc`。UDMA 对应 `hw/udma/udma_u_jfc.c` 的 `udma_u_poll_jfc → udma_u_poll_one → get_next_cqe → udma_u_parse_cqe_for_jfc → udma_u_parse_cqe_for_send`。发送完成从队列的 `wrid[]` 还原 `cr.user_ctx=103`。
3. [convertCompletion](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L1427) 将普通 CR 转成 `Completion{token=103, category=SUCCESS, ...}`。适配器按 token 释放 JFC 侧的段引用，业务记录仍持有段。[dispatchCompletion](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1419) 区分实体事件、探测完成和业务完成，`findRecord(103)` 找到 S3 的 `BusinessRecord`，取出 `pooled_core_token=17`。
4. [handleCompletion](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L510) 进入 handler 保护区。[makeWrFacts](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L3275) 通过 `normalizeCompletionLength` 核对成功长度。若 provider 合约允许零表示未上报，按这次请求的 `kSuccessImpliesFullLength` 处理。非零长度必须匹配 S3 的 1 MiB。随后 `core_.onCompletion(17, true, completed_length)` 记录证据，退出 handler，再试结算。

**完成回查 · 硬件带回 D103，核心识别 C17**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    W->>U: pollBusinessSlot → poll
    U->>U: 从 wrid 还原 user_ctx
    U-->>W: SUCCESS，D103
    W->>W: findRecord(103)
    W->>P: handleCompletion
    P->>C: onHandlerEnter(17)
    P->>W: makeWrFacts
    W->>U: normalizeCompletionLength
    U-->>W: 长度符合合约
    W-->>P: S3 成功
    P->>C: onCompletion(17)
    P->>C: onHandlerExit(17)
    P->>C: progress(17)
    C-->>P: 若证据齐全，返回 Settlement
```

### 6.2 post 和 poll 谁先返回都能结算

[finalizeRecord](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L644) 在 post 回来和 CQE 处理完这两处都会调用。它先查业务记录的 `handler_refs`，再进入核心的 [progress → tryFinalize](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/pooled_host_api.cpp#L258)。

| 到达次序 | 第一次尝试结算 | 最后由谁推进 |
| --- | --- | --- |
| post 先返回 | 已受理，完成数为 0，保留记录 | poll 线程补齐 CQE 后结算 |
| CQE 抢先到达 | 业务记录已经入表，可写入完成事实。post 还未返回或 handler 仍活跃，暂不交付 | post 退出保护区、核心记下受理结果后再次结算 |

正常案例的证据为 `post_returned && handlers == 0 && acceptance == kAccepted && completions == 1`，且成功、长度有效、没有故障、池仍开放。核心给出 `execution=kSucceeded` 和 `lease_disposition=kReturn`，移除 C17。[applySettlement](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L685) 还用 `pooled_settled.exchange(true)` 防止宿主重复处理。此处看到的是 S3 的一次成功。

**竞态 · 最后补齐证据的一方推进结算**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    alt post 先返回
        U-->>P: 已受理
        P-->>C: post 返回
        P->>C: progress，尚缺 CQE
        U-->>W: poll 取得 D103
        W->>P: 分发 CQE
        P->>C: 记录完成并再次 progress
    else CQE 先到
        U-->>W: poll 取得 D103
        W->>P: 分发 CQE
        P->>C: 先记录完成
        Note over P,C: post 仍在执行，暂不释放
        U-->>P: 已受理
        P-->>C: post 返回
        P->>C: 再次 progress
    end
    C-->>P: 仅一次返回结算结果
```

### 6.3 先释放资源，再交付 S3

`applySettlement` 设定逻辑结果 `kCompleted`，调用 `onSettle` 记录结果。随后 [releaseOwnerResources](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L3917) 按代码顺序执行。

```text
endpoint->releaseOutstanding(1048576)
  → quota_->release(reservation)
  → pool->returnOnce(lease, true)
  → creditLedger()->release(jfc_index, credit_token)
  → task->releaseAttemptSlot()
  → 清除 path_charge，扣回路径和共享 target 的在途量
  → bumpLocked(kTaskPermit / kQuota / kPoolIdle)，唤醒相关等待者
```

`recordSuccessEvidence` 更新探测侧业务成功证据和带宽统计。清掉段及 endpoint 引用、`eraseRecord(103)` 后，[deliverSettlement](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L4036) 才调用 `resolveAttempt({3,1,A}, COMPLETED, 1048576, false)`。S3 变成 `kCompleted`，经 `notifyTaskTerminal` 交给 [UbTask::onSliceTerminal](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/slice.h#L954)。它用 `resolved_slice_ids_` 去重，累加完成字节和成功片数，再由 `maybeFinalizeLocked` 判断任务是否结束。

**任务收尾 · S3 先完成，S6 最后完成**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    C-->>P: S3 成功，租约可归还
    P->>W: releaseOwnerResources
    W->>L: 归还成员、配额和 JFC 额度
    W->>W: 释放 K 槽，唤醒等待者
    P->>W: 清理 D103，交付 S3
    W->>W: 累计 1 MiB，可补发 S5
    Note over W,U: 其余切片沿同一流程独立推进
    W->>W: S6 终结，八片全部成功
    W-->>T: 通知 batch 可查询
    H->>T: getTransferStatus
    T->>W: 查询子任务 0
    W-->>T: COMPLETED
    T-->>H: 8,388,608 字节
    H->>T: freeBatch
    T->>W: 满足条件后释放子批次
```

下面是一种合法时序。右侧列的是 UbTask 的累计字节，省略了短暂持有许可但尚未 post 的时刻。

| 事件 | 此后在途 | 已完成片数 | 任务状态与累计字节 |
| --- | --- | ---: | --- |
| 先发 S1、S2、S3、S4 | S1、S2、S3、S4 | 0 | PENDING，0 |
| S3 先完成，补发 S5 | S1、S2、S4、S5 | 1 | PENDING，1 MiB |
| S1、S4、S2 依次完成，分别补发 S6、S7、S8 | S5、S6、S7、S8 | 4 | PENDING，4 MiB |
| S8、S5、S7 完成 | S6 | 7 | PENDING，7 MiB |
| S6 最后完成 | 无 | 8 | **COMPLETED，8,388,608 字节** |

乱序完成不会改变写入位置，地址在切片时就已确定。最后一片触发任务终态回调，经 [notify_progress → notifyBatchMaybeReady](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L2440) 提醒引擎。调用方用下面的代码查询，示例沿用第 2 节的成功前提。

```cpp
TransferStatus st{PENDING, 0};
do {
    auto rc = engine.getTransferStatus(batch, 0, st);
    if (!rc.ok()) break;  // 查询出错时另行处理，不能据此复用在途内存
} while (st.s == PENDING);
if (st.s == COMPLETED) {
    // st.transferred_bytes == 8388608
    engine.freeBatch(batch);
}
```

[引擎查询](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L3710) 用 `sub_task_id` 经 [pollTaskStatus](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L3434) 读 [Device::getTransferStatus](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L2724)，成功后按公开任务的 `public_length` 回填字节数。[freeBatch](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L1222) 在满足终态、引用等条件时调用 `UbTransport::freeSubBatch → Device::freeSubBatch`，否则可延后回收。单边 WRITE 到这里已完成传输，对端应用何时消费数据由上层协议约定。

### 6.4 独立 Device 如何发送同一笔数据

若宿主直接调用 `mooncake::ub_reliability::Device`，输入已经是由逻辑 target 和逻辑段构成的 WR。[独立设备](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L277) 逐条消费 WR 链，**没有 TENT 的 1 MiB 切片循环**。例如在设备允许 8 MiB 单次 WRITE 的前提下，交给它一个 8 MiB WR 就按一条处理。若宿主自行切成八条，就调用八次内部 `submit`。该入口的正常调用链如下。

```text
Device::postJettySendWr → Impl::chain → Impl::submit
  在当前 active rail 上 Impl::prepare → mapSgl，替换物理 target、段和地址
  engine.submit → Impl::tryLease → claimPost → post
    pending[token] + sends 队列 → tx.user_ctx = token → urma_post_jetty_send_wr
  engine.progress
宿主调用 Device::pollJfc → Impl::progress → urma_poll_jfc
  Impl::complete → engine.onCompletion
  Impl::settle → engine.progress → releaseUnused
  恢复宿主的 user_ctx，按发送方向的 FIFO 顺序交付
```

[这条链](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L146) 直接把核心 token 写入物理 WR，保存宿主 cookie 后在 [settle](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L352) 恢复。TENT 则多了一层 D103 到 C17 的映射。下节回到 TENT 的八片示例。

**独立 WR 入口 · 宿主显式投递和轮询**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    H->>W: postJettySendWr，携带宿主 cookie
    W->>W: prepare → mapSgl
    W->>C: engine.submit
    C->>W: tryLease → claimPost → post
    W->>U: 用核心 token 作为 user_ctx
    U-->>W: 已受理
    W-->>H: 返回投递状态
    U->>X: 执行 WRITE
    H->>W: pollJfc
    W->>U: 轮询物理 JFC
    U-->>W: 带核心 token 的 CR
    W->>C: onCompletion → progress
    C-->>W: 完成本次结算
    W-->>H: 恢复 cookie，按序交付
```

## 7. 路径故障 · 如果 S3 在 A 上出问题

保留前面的请求、地址和 K。假设路径 A 和 B 都已就绪，并显式开启 `transports/ub/probe/enabled=true`，探测图中包含 A。池化和探测是[独立开关](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/params.h#L839)。分析时要分别判断**旧 WR 是否已执行、资源能否释放、A 能否再接新业务**。同一个错误可能在不同时间给出这三个答案。

### 7.1 可重试的错误 CQE · 只重发 S3

假设 S3 的第一次 post 已受理，随后收到 `URMA_CR_REM_OPERATION_ERR`。这是一个能进入远端路径错误分支的具体例子，只凭这条业务 CQE 还不能确认物理链路已经断开。

```text
D103 → convertCompletion(REMOTE_PATH_ERROR) → dispatchCompletion
  PooledPlane::handleCompletion → makeWrFacts(kRemotePathError)
    core_.reportFault(C17) → core_.onCompletion(C17, false, ...)
    finalizeRecord → tryFinalize → kFailed / kRetire
  applySettlement
    gate::logicalRetryable(kFailed) → true
    reportFaultOnce → UbWorkers::onFault
      ProbeLinkManager::onBusinessPathError(kPathFault) ⇢ 独立探测
      RailMonitor::recordError → endpoint_retirer_ → EndpointStore::retire
    releaseOwnerResources → pool->retireFaulted，释放旧额度
    eraseRecord(D103) → deliverSettlement → resolveAttempt(FAILED, 0, true)
      kRetryScheduled → enqueueRetry(S3) ⇢ postingLoop → processPending → 重新选路
```

**局部重试 · 旧尝试先收尾，S3 再走 B**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    U-->>W: D103 返回远端路径错误
    W->>P: handleCompletion
    P->>C: reportFault 和 onCompletion
    C-->>P: 结算为失败，退役租约
    P->>W: 上报故障，启动路径验证
    W->>L: 退役旧端点和故障成员
    W->>W: 释放旧额度，移除 D103
    W->>W: S3 重试计数加一，重新排队
    W->>C: 重新评估候选
    C-->>W: 本轮 B 预留成功
    W->>P: 提交 S3 的第二次尝试
    P->>C: 申请新租约和令牌
    C->>P: 回调 post
    P->>U: 以 D110 向 B 投递
    U->>X: 写入 S3 的原地址区间
    U-->>W: 轮询得到 D110 成功记录
```

[错误映射](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/urma_adapter.cpp#L1402)、[重试判定](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/completion_record.cpp#L145) 和 [onFault](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L3500) 是三个不同的断点。已受理且只有一条终态错误 CQE，核心可判本次执行失败。出错的池成员进入退役流程，后续硬件清理和补充成员由池处理。旧记录的资源释放后才允许重试。

[resolveAttempt](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/slice.h#L354) 检查当前尝试是否匹配、是否取消、是否还有预算。满足条件时 `retry_count` 加一，状态变成 `kRetryPending`，此时不向任务累计字节。[enqueueRetry](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1536) 再次 `markQueued`。假定此时 A 的旧 endpoint 已退役，B 可用且胜出，S3 的字段按下表变化。

| 字段 | 第一次 | 第二次 |
| --- | --- | --- |
| 切片与区间 | S3，偏移 2 MiB，长度 1 MiB | 完全相同 |
| 尝试 | `{3,1,A}` | `{3,2,B}`，假定中途没有暂挂 |
| 物理资源 | 端口 0 的段、发送 Jetty，设备 2 的 target | 重新查端口 1 的段、借发送 Jetty，取得设备 3 的 target |
| 核心令牌 / CQE 令牌 | C17 / D103 | 新令牌，例如 C24 / D110 |
| 对任务贡献 | 0 字节，S3 仍未终结 | 成功后计 1 MiB，S3 只终结一次 |

若其余七片都一次成功，这次共投递 **9 条业务 WR，完成 8 个逻辑切片，公开结果仍为 8 MiB**。探测 WR 另计。重试会重新评分，B 是该时刻的选择，代码没有固定的 A 到 B 切换表。若只有暂时不可用的路径，[deferPending](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1582) 按资源变化或定时器重新评估，等待本身不消耗重试预算。配置了请求截止时间时，排队或暂挂阶段过期由 `expirePending` 以 TIMEOUT 结束。

### 7.2 一直没有 CQE · 先证明旧 Jetty 已排空

改动同一个例子。S3 返回 `kAccepted` 后，直到截止时间仍无终态 CQE。[makeRecord](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L2704) 取 `posted_ns + slice_timeout_ms` 与生效的非零请求绝对截止时间两者中较早者。本例 `deadline_ns=0`，按默认 `slice_timeout_ms=5000` 计算。这个时间从该尝试创建记录时起算。

```text
pollingLoop → UbWorkers::scanTimeouts
  PooledPlane::markTimeout → core_.reportFault → core_.requestFence
  JettyLaneService::requestFence → SendJettyPool::beginAsyncRetire
    JettyDrainController::beginDrain ⇢ 控制执行器 runPump → tick → advanceOne
      doModify → modifyJettyError
      等待 poll 线程 dispatchCompletion → onEntityEvent 收到 FLUSH_ERR_DONE
      doFlush → flushJettyOnce → 非空时 settleDrainedWr → handleCompletion
      重复 flush，直到软件 SQ 为空
      doFinish → finishDrain
      publishFenceProof → UbWorkers::onPooledFenceProven
        PooledPlane::onFenceProven → core_.onFence → finalizeRecord → applySettlement
      doConvergence → markDeleteReady
```

**无 CQE · 旧尝试必须先取得排空证明**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    W->>P: scanTimeouts → markTimeout
    P->>C: reportFault → requestFence
    C->>L: requestFence
    L->>L: beginAsyncRetire，关闭投递
    L->>U: modifyJettyError
    U-->>W: poll 读到 FLUSH_ERR_DONE
    W->>L: onEntityEvent
    loop 直到软件发送队列为空
        L->>U: flushJettyOnce
        U-->>L: 返回排出的记录或空列表
    end
    L->>U: finishDrain
    U-->>L: 成功
    L->>W: publishFenceProof
    W->>P: 校验代次后转交证明
    P->>C: onFence → progress
    C-->>P: 执行结果未知，退役租约
    P->>W: S3 超时，不重放 WRITE
```

[超时扫描](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L3656) 跳过仍有 handler 在使用的记录。[markTimeout](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/pooled_plane.cpp#L597) 记下超时并请求排空，poll 线程继续服务其他完成。[beginAsyncRetire](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L1012) 按旧租约的身份关闭成员投递资格。[排空控制器](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/jetty_drain_controller.cpp#L254) 等待硬件标记、软件队列已空和 `finishDrain` 成功。回调 [onPooledFenceProven](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L3752) 用 Context 实例、lane 代次和退役 epoch 匹配旧记录，防止把别的 Jetty 或别的代次的证明记到 S3 上。

**排空证明只回答旧 DMA 是否还会访问内存。** 如果一直没有完成记录，核心在获得证明后返回 `kUnknown / kRetire`，TENT 对已标记超时的 S3 交付 `TIMEOUT`。缺少证明且没有可信终态 CQE 时，资源仍由旧尝试持有。超时标记之后到来的单条成功 CQE 可以终结已受理 WR 的硬件责任，`applySettlement` 仍保留超时结果。

[logicalRetryable](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/completion_record.cpp#L111) 对超时 WRITE 要求 `kNotExecuted && post_retryable && retry_timeout_write`。本例无法证明远端没写过，默认打开该开关也不会重发 S3。若七片已经成功且只有 S3 超时，UbTask 最终为 **TIMEOUT，内部累计 7 MiB**。这 7 MiB 只表示确认成功的片，远端 S3 区间仍可能已被写入，整笔 WRITE 没有自动回滚。READ 在旧资源安全释放后可按预算重试。

### 7.3 路径 A 怎样从待验证走到隔离和恢复

业务报错与独立探测异步进行。第 7.1 节在错误结算时上报路径证据，第 7.2 节的扫描先安排排空，待 `applySettlement → reportFaultOnce → onFault(kTimeout)` 才上报业务超时。后者不会仅因一次本地截止时间到达就退役整个 endpoint。

```mermaid
flowchart TD
    A["业务错误或业务超时结算"] --> V["onBusinessPathErrorResolved<br/>标记待验证，推进 fault_epoch"]
    V --> S["ProbeScheduler 发独立探测 WRITE"]
    S --> Q{"当前代次的探测结果"}
    Q -->|"成功"| G{"节点、端口和 profile 都放行？"}
    Q -->|"原生 CR 4 或 9，或探测超时"| I["kIsolated · 从新业务候选中排除"]
    Q -->|"其他错误 CR"| N["结束本次验证，保留原健康状态"]
    I -->|"退避后再次探测"| S
    G -->|"是"| H["kHealthy · 可以再次参与选路"]
    G -->|"否"| R["kRecovering · 暂不接业务"]
    R -->|"按间隔验证"| S
```

**独立探测 · 业务错误触发验证，恢复后才重新选路**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    P->>W: reportFaultOnce → onFault
    W->>W: 标记待验证，推进 fault_epoch
    W->>W: pendingActions → beginPost
    W->>U: 用探测 Jetty 发送 WRITE
    U->>X: 访问专用探测区
    U-->>W: 探测 CQE，原生 CR 9
    W->>W: 隔离 A，更新 routing_epoch
    W->>L: 申请更换探测 Jetty
    L-->>W: 返回新一代句柄和排空证明
    Note over W,L: 此时 A 仍处于隔离状态
    W->>U: 到期后用新句柄再次探测
    U->>X: 访问专用探测区
    U-->>W: 探测成功
    W->>W: 外部门禁通过，发布 kHealthy
    W->>C: 后续切片可再次把 A 列为候选
```

1. [onBusinessPathErrorResolved](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L1673) 找到当前路径版本，首次进入待验证时置 `business_verification_pending=true`，增加 `fault_epoch`，调用 `mergeOrCreateCampaignLocked`。此时路径健康枚举可以仍是 `kHealthy`。正在借用资源的旧尝试若发现故障代次变化，[claimPost](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/jetty_lane_service.h#L81) 会拒绝，核心经 `releaseUnused → abandonAttempt` 归还未使用的资源。
2. [ProbeScheduler::run](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_scheduler.cpp#L102) 调 `pendingActions → postOne → beginPost`，随后 [UrmaProbePoster::post](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_poster_urma.cpp#L74) 用探测 Jetty 和专用探测区构造 WRITE，经 `postDetailed → urma_post_jetty_send_wr` 投递，`onPostResult` 记录受理。它写的是探测区，S3 的数据不会借此重发。
3. 独立 JFC 由 `probePollingLoop → pollProbeSlot` 轮询，共享 JFC 可由业务 poller 取回。两者经 `dispatchCompletion → onProbeCompletion → settleCompletionLocked → applyLocked` 汇合。按[当前探测完成分支](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L1085)，错误 CR 中只有原生 4（本地访问错误）和 9（ACK 超时）会进入路径故障处理，其他错误 CR 不据此改变健康状态。当前有效探测一直无 CQE 时，[ProbeLinkManager::scanTimeouts](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L2367) 也能隔离路径。
4. [setHealthLocked](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L314) 推进 `routing_epoch_`，旧就绪表不能继续按旧健康版本命中。[businessPathUsable](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L1804) 对已建模路径要求外部门禁通过，且健康状态为 `kHealthy` 或 `kEligibleUnverified`。隔离后探测成功先进入 `kRecovering`，外部门禁通过即可在同一轮发布 `kHealthy`。此后 A 能重新参加评分，已发往 B 的 WR 仍在 B 上完成。

未开启 probe 或探测图没有覆盖 A 时，不能推断上述隔离与恢复一定发生。选路仍会检查端点、Context、邻接、路径版本和可用资源。

### 7.4 业务 Jetty 和探测 Jetty 失败后会重建吗？

**池化业务发送 Jetty 由后台按缺口补建，探测 Jetty 由维护线程按端口换代。** 两者独立推进。S3 能否重试取决于旧 WR 的结算结果，A 能否再接业务取决于路径健康。下面讨论 TENT 的池化 RM 和内置探测资源提供者，假设运行时没有停止。

| 观察点 | 业务发送 Jetty | 探测 Jetty |
| --- | --- | --- |
| 谁持有 | `SendJettyPool` 中的一个成员 | `StandaloneProbeResourceProvider` 某本地端口的探测资源 |
| 失败后替换什么 | 原成员永久退出服务，按同一 `PoolKey` 补充新成员 | 替换本地探测 Jetty 和探测源页，正常换代沿用现有 JFC 和供对端写入的探测区 |
| 怎样识别新对象 | 新的 `lane_generation`，不要求沿用原 Jetty ID | `jetty_generation` 和 `source_generation` 从 g 变为 g+1 |
| 谁可以继续工作 | 其他健康成员仍可承接投递，S3 无需等原成员补齐 | 旧句柄失效期间该端口不能用它探测。替换成功后可以继续验证路径 |

#### 7.4.1 业务发送 Jetty · 旧成员退役和新成员补建可以并行

**容量允许时先补位，旧成员按自己的排空进度回收**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    P->>W: 结算错误 CQE
    W->>L: retireFaulted
    L->>L: 关闭旧成员投递，减少 in_use
    par 旧成员清理
        L->>U: 发起 ERROR 和排空
        U-->>W: 轮询得到排空标记
        W->>L: 转交标记
        L->>U: 清空软件队列并 finishDrain
        L->>L: 证明成立且引用收敛，进入删除队列
        L->>U: resetJetty → deleteJettyWithOutcome
        U-->>L: 确认销毁后释放旧预算
    and 后台检查池缺口
        L->>L: refillOne 检查容量与预算
        alt 允许创建
            L->>U: createJetty
            U-->>L: 新 Jetty
            L->>L: 分配新代次，发布到空闲栈
            L-->>W: notifyAvailable，唤醒等池的切片
        else 无预算或达到持有上限
            L->>L: 延后到下一次补建检查
        end
    end
```

- **先退出服务。** 终态错误由 [releaseOwnerResources](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L3937) 调 [retireFaulted](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L871)。无 CQE 超时先走 [beginAsyncRetire](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L1068)，结算时只消费原租约，避免重复发起排空。明确零受理且无矛盾证据的干净拒绝，通常走 `returnOnce` 归还成员。仅仅暂时借不到 Jetty 也不会触发退役。
- **清理旧成员。** 通过第 7.2 节的排空和引用收敛后，[markDrainDeleteReady → enqueueRetirementLocked](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L1159) 把成员交给 `JettyRetireWorker`。后台经 [destroyRetired → resetAndDeleteMember → finishDelete](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L1260) 清理。无法证明安全销毁时保留资源或隔离，旧成员不会回到空闲栈。
- **独立补建。** 安装时 [initialize](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L130) 预填并注册池。[JettyRefillCoordinator::loop](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/jetty_refill_coordinator.cpp#L89) 调 [refillOne](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L233)，当 `idle.size() + in_use < desired_serving` 且允许创建时，经 [createAndPublish](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L531) 申请设备预算、选择 JFC、创建新 Jetty 并发布。创建失败会退避，成功后通知等待者。

例如目标服务数为 4，原来有 3 个空闲成员、1 个在用成员。该在用成员出错退役后，服务数降至 3，但旧对象尚占设备预算。若 [额外容量](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/send_jetty_pool.cpp#L215) 和设备预算允许，旧对象还在排空就能补回第 4 个成员。若 `business_refill_extra_size=0` 且已达到持有上限，须等旧对象销毁腾出空间。普通租用只会把一个成员从空闲改为在用，服务数保持不变。

这里补的是**本地发送 Jetty**。远端 target 由 [UbEndpoint::bindRm](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/endpoint.cpp#L645) 管理。若错误同时使 endpoint 退役，后续选路按第 4.2 节重新解析，必要时重新握手和导入 target。一次业务成员退役不要求对端同步创建一个 Jetty。

#### 7.4.2 探测 Jetty · 哪些失败会触发换代

先看 [ProbeLinkManager::applyLocked](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L1094) 和 [scanTimeouts](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L2367)。以下为正常探测模式，排除已过期的完成证据和 `test_periodic_all` 自测模式。

| 触发事件 | 处理 |
| --- | --- |
| 业务错误要求验证，或探测 post 因容量不足被拒绝 | 业务错误先触发验证。可重试的探测拒绝按上限退避重试，这两件事本身都不要求重建探测 Jetty |
| 探测返回原生 CR 9（ACK 超时），或已投递探测到期仍无 CQE | 隔离当前路径，调用 `laneRetireLocked` 申请替换该端口的探测 Jetty |
| 探测持续返回原生 CR 4（本地访问错误） | [连续失败计数为 1 时退役](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L1183)。按默认配置，每逢 3 的倍数申请重新导入远端探测区，每逢 8 的倍数再次申请退役，避免每次失败都重建 |
| 其他原生错误 CR | 当前完成分支直接返回，单凭这条 CR 不改变路径健康或探测资源 |

两个阈值分别由 [area_reimport_threshold 和 lane_retire_escalation_threshold](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/probe_types.h#L378) 控制。设为 0 可关闭相应的周期动作。重新导入远端探测区修复的是内存映射，更换本地 Jetty 还能清掉其缓存的远端 target。

**以旧代 g 为例，新句柄必须带上旧代排空证明**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    W->>W: laneRetireLocked，旧句柄失效
    W->>L: emitEffects → retireProbeLane(g)
    L->>L: maintenanceLoop → processRetire
    L->>L: 匹配端口、Jetty ID 和代次 g
    L->>U: quiesceJetty(g)
    alt 排空成功且新资源创建成功
        L->>U: 在原 JFC 上创建新 Jetty
        L->>U: 注册新探测源页
        L->>W: kProbeHandleReplaced，携带旧代排空证明
        W->>W: 核验通过，安装 g+1，保留路径健康状态
        W-->>L: 接受新句柄
        L->>U: 清理旧代 Jetty
        L-->>W: 通知本地发布版本变化
        W->>U: 按调度时间继续探测
    else 排空或资源准备失败
        Note over W,L: 管理器仍未收到新代句柄
        W->>L: 到期仍未替换，重新上报退役
    end
```

1. [laneRetireLocked](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L1951) 将本端口 `handle_valid` 清为 false，标记等待替换。同一失效句柄的重复错误不会重复退役。[emitEffects](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L292) 在锁外调用 [retireProbeLane](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_provider_standalone.cpp#L1461) 入队。
2. [maintenanceLoop → processRetire](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_provider_standalone.cpp#L1528) 校验端口、Jetty ID、旧代次和回调。随后 [rebuildPortLocked](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_provider_standalone.cpp#L1722) 关闭旧代投递，先 `quiesceJetty`，再创建新 Jetty 和注册新源页。普通换代不轮换对端写入的本地探测区。
3. [emitHandleReplacedLocked](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_provider_standalone.cpp#L1933) 发布 `kProbeHandleReplaced`。管理器在 [onPoolAvailabilityChange → applyEventLocked](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L2130) 核验 `previous_generation=g` 与 `previous_drained=true`，更新句柄并保留原健康状态。发布后清理旧 Jetty，无法证明销毁时保留旧源页。若启用了 [对端协调器](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/device.cpp#L1457)，本地发布变更会唤醒它刷新对端信息。
4. 若创建或发布失败，新资源按需回滚。达到保留代次上限时提供者可[延后重试](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_provider_standalone.cpp#L1672)。长时间收不到新句柄时，[pendingActions](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/probe_link_manager.cpp#L479) 也会重新上报退役。**句柄换代成功只恢复探测能力。** 被隔离的 A 还需按第 7.3 节通过独立探测和外部门禁。

排查时把三类证据分开看。业务池对照 `UB pool retire` 与 `UB pool member created` 的 `lane_gen`（创建日志需开启相应详细级别），探测端口查 `UB probe lane rebuild completed` 的新旧 generation，路径恢复查 `UB probe path state` 是否进入健康状态。相关用例见 [零额外容量时等待旧成员销毁](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_pooled_core_test.cpp#L914)、[探测换代事件](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_probe_rebuild_test.cpp#L229)、[持续 CR 4 的升级处理](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_probe_plm_test.cpp#L970) 和 [无排空证明时拒绝替换](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_probe_plm_test.cpp#L1313)。

#### 7.4.3 独立 Device · 宿主显式重建路径

第 6.4 节的独立 WR 接口由宿主调用 [Device::rebuildPath](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L485)。以 [testRebuild](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tests/device_test.cpp#L290) 中有在途 WR 时轮询出错为例，宿主需要先取得排空证明，收完旧操作的结果，再[解除旧 target 的导入](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/resources.cpp#L180)。设备中仍有 target、发送或接收记录时，重建返回 `EBUSY`。目标 lane 未置 `draining` 时返回 `EINVAL`。

**独立接口 · 从轮询出错到重建后首次投递**

```mermaid
%%{init: {"sequence":{"width":112,"actorMargin":24,"mirrorActors":false,"messageMargin":24,"diagramMarginX":12}}}%%
sequenceDiagram
    participant H as 调用方
    participant T as TENT 引擎
    participant W as UB 运行时
    participant P as PooledPlane
    participant C as 共享核心
    participant L as 资源管理
    participant U as URMA
    participant X as 对端
    H->>W: pollJfc
    W->>U: 轮询在途 WR
    U-->>W: 返回错误
    W->>W: fault，进入 kDraining
    H->>W: rebuildPath(1)
    W-->>H: EBUSY，仍有旧操作
    H->>W: 取得排空证明后继续 pollJfc
    W-->>H: 交付旧结果，路径进入 kRetired
    H->>W: unimportJetty，解除旧绑定
    H->>W: rebuildPath(1)
    W->>L: 释放旧 lane 资源，重新创建
    L->>U: 创建新一代 Jetty
    alt 创建失败
        W-->>H: EIO，宿主可稍后重试
    else 创建成功
        W-->>H: 代次加一，进入 kAwaitingPeer
        H->>X: 协商新一代路径和目标信息
        X-->>H: 返回目标描述和新的对端 epoch
        H->>W: importJetty → activate
        W->>C: observePath 发布新一代路径
        W-->>H: 激活成功
        H->>W: 使用新 target 投递 WR
    end
```

创建成功只到 `kAwaitingPeer`。若尚未[重新导入 target](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/resources.cpp#L159)，[activate](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L527) 会返回 `ENOTCONN`。激活还要校验对端 epoch 和当前候选路径。新代投递之后，即使旧令牌的完成迟到，也不能结算新 WR。

### 7.5 对照现场结果判断能否重试

| 现场证据 | 当前尝试如何收尾 | 下一步 |
| --- | --- | --- |
| 还未 post，K 用完或临时无可租成员 | 释放已取得的资源，暂挂 | 等待资源后重新选路，`retry_count` 不变 |
| 单 WR 返回失败，`bad_wr` 明确指向该 WR，且无相反 CQE | `kNotAccepted → kNotExecuted`，TENT 走 `kReject`，向切片交付 FAILED | 仅在 post 错误可重试且预算允许时重排 |
| 已受理，收到一条远端路径错误 CQE | 失败，出错成员退役 | 按第 7.1 节重新选路 |
| 已受理，收到 ACK 超时 CQE | 有终态证据，逻辑结果 TIMEOUT | 按超时策略判断，WRITE 不能据此证明未执行 |
| 投递失败但 `bad_wr` 缺失或不可信 | `kUnknown`，保留责任。TENT 的 [kWaitForDeadline](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability-core/pooled_host_api.cpp#L222) 在没有其他故障证据时暂缓请求排空 | 等待有效证明，不能凭返回码直接重发 |
| 已受理但一直无 CQE | 标记超时，异步退役，等待可信终态或排空证明 | 按第 7.2 节处理。超时 WRITE 执行结果不明时不自动重放 |

上述重试是 **UB 内部的切片重试**，默认每片 `max_retries=8`。任务要等所有片终结，多个错误按 [terminalSeverity](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/include/tent/transport/ub/slice.h#L939) 聚合。更外层的 [updateTaskStatusAfterPoll](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp#L3521) 只在任务状态为 `FAILED`、策略允许且仍有预算等条件下才尝试 `resubmitTransferTask`，范围是引擎任务。单独的 `TIMEOUT` 不进入该分支。

独立 WR 入口的故障边界也不同。[Impl::submit](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L212) 只在普通单边流量、没有绑定有序连接、无其他在途操作等条件下自动换路。对已经尝试投递的 WR，还要求明确未受理且属于指定设备错误。受理不明时由 [pollJfc 驱动排空](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L387)，依赖 `Options::drained` 提供证明。有序消息切换需要排空收发队列，双方交换 [proposedPath](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L519)，再用更新的对端 epoch 调用 `activate`。

### 7.6 用同一笔 8 MiB WRITE 核对结果

在本次走读中，基于 [UbRmPoolTest 的自回环夹具](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_native_data_path_test.cpp#L3237) 做了三次临时验证。入口是 `UbTransport::submitTransferTasks`，使用 `FakeUrmaAdapter`、单设备、1 MiB 切片、4 个池成员，允许重试 1 次，切片超时缩短为 1 秒。故障只注入本地偏移为 2 MiB 的第一次尝试。下表为实际断言结果。

| 注入条件 | `rmPostCalls()` | UB 任务状态 | `transferred_bytes` | 缓冲区比对 |
| --- | ---: | --- | ---: | --- |
| 无故障 | 8 | COMPLETED | 8,388,608 | 完全相同 |
| S3 首次返回 `REMOTE_PATH_ERROR` | 9 | COMPLETED | 8,388,608 | 完全相同 |
| S3 已受理，暂扣其完成记录至超时 | 8 | TIMEOUT | 7,340,032 | 不同 |

这三次验证覆盖切片、重试次数和超时后的字节汇总。单设备回环没有开启探测，A 切换到 B 的过程按源码推演。探测与恢复由独立的模拟用例覆盖，未做双机物理断链实验。

仓库中的相关用例可作为断点入口，包括[单次尝试只投一条 WR](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_native_data_path_test.cpp#L3582)、[零受理回滚](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_native_data_path_test.cpp#L3689)、[错误 CQE 与 WRITE 超时](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_native_data_path_test.cpp#L4057)、[业务错误触发验证](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_probe_plm_test.cpp#L242)、[探测隔离和恢复门禁](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/tests/ub_probe_plm_test.cpp#L457)、[故障后恢复仍使旧 claim 失效](https://github.com/HangCong126/Mooncake/blob/fe13faadeea7e3ec2e862a2b54cbfa8f7711f481/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tests/pooled_host_api_test.cpp#L354)。
