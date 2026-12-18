# UB 可靠性模块接入 YLT 与 SPDK 的设计方案

[PR #12](https://github.com/yyyuanhao426-hash/Mooncake/pull/12) · [TENT 设备设计](https://github.com/ren-shi-qi/AnaysisDoc/blob/bf473d794e93ce6664cecf6319576f8192bc15c5/designDoc/tent-ub-reliability-current-and-target.md) · [读写代码走读](https://github.com/ren-shi-qi/AnaysisDoc/blob/bf473d794e93ce6664cecf6319576f8192bc15c5/designDoc/tent-ub-read-write-code-walkthrough.md) · [模块化方案](https://github.com/ren-shi-qi/AnaysisDoc/blob/bf473d794e93ce6664cecf6319576f8192bc15c5/link-level-reliability-modularization/README.md)

[请求如何提交](#1-从-tent-读写看-ylt-和-spdk-如何提交请求) · [当前架构](#2-当前架构) · [各类 WR 现状](#3-各类-wr-现状) · [公共模块改造](#4-公共模块改造) · [YLT 接入](#5-ylt-接入) · [SPDK 接入](#6-spdk-接入) · [接入顺序](#7-接入顺序) · [TENT 接口对照](#8-tent-接入可靠性模块的接口对照) · [工作量估算](#9-适配工作量估算)

## 1. 从 TENT 读写看 YLT 和 SPDK 如何提交请求

**握手时知道对端 Jetty，仍然可以池化本端的发送 Jetty。** TENT 的可靠性设备就这样做。能否把这个办法用于 YLT 和 SPDK，取决于换一条本地发送队列后，对端能否正确接收、上层能否认出完成、故障时能否安全地退役旧队列。

### 1.1 先看一次投递需要哪两个句柄

把三条通路都跟到最后一次原生发送调用。下面用简化的变量名标出两个选择。

```cpp
wr.tjetty = remote_target;
urma_post_jetty_send_wr(local_jetty, &wr, &bad_wr);
```

- `local_jetty` 决定从本端哪条发送队列提交 WR。本端创建它，投递时作为函数的第一个参数传入。
- `remote_target` 决定发往对端哪个 Jetty。对端在握手时公布 EID、Jetty ID 等信息，本端用这些信息导入目标句柄，填入 `wr.tjetty`。握手传递的是描述信息，句柄只在本端有效。

这里的“选好”有两个时间点。建连时确定可用的端点，提交时从中挑出本次要用的资源。本文以 RM 为主。SPDK 的[目标导入代码](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L648-L675)只在 RC 模式下额外调用 `urma_bind_jetty`。RM 下使用相同下标配对是当前 SPDK 的实现选择，不能由此推断所有 RM 操作都必须永久使用固定的一对 Jetty。

| 调用方 | 建连时准备什么 | 一条 WR 到来时谁做最后选择 |
| --- | --- | --- |
| TENT 可靠性通路 | 为每条路径导入对端固定 Jetty，封装成逻辑目标 | Reliable Device 为独立读写选路径，再从该路径借本地发送成员 |
| YLT socket | 保存一个本地 Jetty 和一个导入的远端目标，准备接收队列 | `post_send` 直接取 socket 保存的两个句柄 |
| SPDK qpair | 双方交换 Jetty 列表，建立本地数组与远端目标数组 | URMA 传输层轮转出下标 `i`，取 `jettys[i]` 和 `target_jettys[i]`。TCP 命令与响应不经过此调用 |

### 1.2 TENT 已经选了对端，为什么还能借发送 Jetty

假设一次 WRITE 的两个独立切片写到远端不同偏移。TENT 已经选定逻辑端点，[`submitOne`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L502-L517) 给两条 WR 填入同一个逻辑目标 `j.target`。这个句柄背后是[握手时按路径导入的多个目标](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L395-L437)。

假设两条 WR 都选中了物理口 A。对端在这条路径公布的固定 Jetty 为 R0，本端发送池有 A1 和 A2。两条 WR 可以分别从 A1、A2 发送，目标都是 R0。对端按照 WR 携带的远端段和地址访问各自的内存范围，无须为这两次普通 WRITE 分别预投 RECV。即使第二条先完成，TENT 也能按 token 找回相应切片。

```mermaid
flowchart LR
    subgraph L["本端 · 物理口 A"]
        W1["切片 1 · token 1"] --> A1["池成员 A1"]
        W2["切片 2 · token 2"] --> A2["池成员 A2"]
        A0["固定 Jetty A0<br/>公布给对端"]
    end
    subgraph R["对端 · 同一路径"]
        R0["固定 Jetty R0"]
        M1["远端内存 · 偏移 0"]
        M2["远端内存 · 偏移 4096"]
        R0 --> M1
        R0 --> M2
    end
    A1 -->|WRITE 1| R0
    A2 -->|WRITE 2| R0
    A0 -.握手时公布 ID.-> H["对端导入的 A0 目标句柄"]
```

[`jettyIds`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/resources.cpp#L186-L195) 只对外公布每条路径的槽位 0。[`tryLease`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L100-L127) 在开启池化时从槽位 1 到 N 中独占一个空闲成员。若 A1 故障，取得排空证明后可以单独替换它。对端保存的 A0 仍然有效。这里借还的是**本地发送资源**。是否跨物理口换路，是另一个决定。

### 1.3 YLT 的一次 RPC 为什么不同

YLT 的 [`async_write`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_io.hpp#L180-L248) 名字里也有 write，但它把字节放入发送缓冲区，调用的是 [`post_send`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L327-L360)，底层操作码为 `URMA_OPC_SEND`。发送方在 WR 中描述本地数据和远端目标，无须填写对端的接收地址。接收端提前把缓冲区投到 JFR（接收队列），每条 SEND 到达时消耗一条可用的 RECV。

以客户端向服务端发送一次请求为例。双方[创建本地 Jetty 并关联 JFR](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L241-L287)，再通过 [TCP 握手](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L1159-L1191)交换端点信息。服务端[导入客户端目标并准备接收](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L833-L864)，客户端也导入服务端目标。此后一次 RPC 可以直接使用 socket 持有的资源，不必每次重新协商。

```mermaid
sequenceDiagram
    participant C as 客户端 socket
    participant J as 客户端 Jetty C
    participant S as 服务端 Jetty S 与 JFR
    participant R as 服务端 socket
    C->>R: TCP 握手，公布 C 的端点信息
    R->>S: 预投接收缓冲区 B0、B1
    R-->>C: 返回 S 的端点信息
    C->>C: 导入 S，保存为 remote_jetty
    C->>J: SEND 前 4 KiB，目标 S
    C->>J: SEND 后 2 KiB，目标 S
    J->>S: 第一段占用一个已投递的接收缓冲区
    J->>S: 第二段占用下一个接收缓冲区
    S-->>R: 按接收完成交付两段数据
    R->>S: 补投接收缓冲区
```

图中假设一次写入 6 KiB、每个发送缓冲区 4 KiB，发送窗口允许两条在途 WR。把两段分别交给两个独立池成员时，需要解决三个具体问题。

1. **对端如何还原顺序。** 若后 2 KiB 先到，接收端可能先取到尾段。只在发送端按 FIFO 回调，无法改变远端已经收到的字节顺序。要么在同一有序流内固定发送队列，要么提供可验证的跨队列保序机制，或让接收协议支持序号和重排。
2. **本端如何找回缓冲区。** 当前 SEND 的 `user_ctx` 固定为 1，RECV 为 0。[完成处理](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L382-L445)按方向弹出队首。第二条物理完成先到时，直接交给这个 FIFO 可能提前归还第一条还在使用的缓冲区。适配器需要用独立 token 匹配物理完成，再按连接顺序交付。
3. **换路后谁来接收。** 增加本端发送成员不会增加对端的接收额度。若只换本地成员并继续发往 S，需要共享并遵守 S 的接收额度。若还要切到备用目标 S2，必须先确认 S2 的接收队列已准备好。

这里还有一个反向依赖。客户端把 C 的 ID 公布给了服务端，服务端发送 RPC 响应时会把 C 当作目标。若客户端把 C 当作普通池成员退役，服务端保存的目标就可能失效。可以保留 C 作为稳定目标，另外分配发送资源，但仍需满足上面三项约束。

因此，YLT 可以继续复用缓冲区，也可以在连接之间分配和回收发送资源。首轮建议让同一个有序流持续使用一条发送队列，避免把相邻 SEND 随机分散到不同成员。

### 1.4 SPDK 已有多个 Jetty，为什么还要区分池化

以一次 NVMe WRITE 为例。应用向 initiator 的 qpair 提交命令，**真正搬运数据的 URMA WR 由 target 发起**。

1. **建连。** [initiator](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L589-L675) 和 [target](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L782-L855) 交换各自的 EID 和 Jetty ID 列表。假设每端两个 Jetty，target 本地有 T0、T1，并已导入 initiator 的 I0、I1。
2. **提交命令。** initiator 分配 CID，在[命令描述](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L835-L937)中带上源内存段、地址和长度。默认经 TCP 发送命令，此时不需要挑选发送 Jetty。
3. **搬运数据。** target 收到命令，调用 [`nvmf_urma_post_data`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L1792-L1834) 发起 URMA READ，从 initiator 拉取数据。[轮转函数](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L506-L511) 用 `next_jetty++ % jetty_count` 取得下标。若本次为 1，就从 T1 向 I1 提交 READ。数据拉取成功后才执行后端写入。
4. **返回结果。** 后端写完，target 返回该 CID 的响应。若启用了 URMA capsule，命令和响应还会分别走 [SEND](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L778-L810) 和[预投接收队列](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L655-L673)，需要另行管理消息顺序和接收额度。

把两种投递并排看，就能看到选择发生在哪里。以下省略错误处理和内存段设置。

```cpp
// YLT 每次从同一个 socket 取出这对句柄。
wr.tjetty = remote_jetty_.get();
urma_post_jetty_send_wr(jetty_.get(), &wr, &bad_wr);

// SPDK target 每次投递时，从已建好的数组中轮转选择一对。
uint32_t i = nvmf_urma_next_jetty(uqpair);
wr.tjetty = uqpair->target_jettys[i];
urma_post_jetty_send_wr(uqpair->jettys[i], &wr, &bad_wr);
```

**SPDK 的数据 READ/WRITE 可以作为发送池的首个接入点。** 当前代码已经复用和轮转 Jetty，但轮转下标只回答“这次用哪一对”。它没有在这一步独占空闲成员、按链路健康筛选或在故障后用排空证据控制归还。更重要的是，T1 也可能是对端握手时记住的目标。直接销毁并重建 T1，可能使对端保存的目标失效。

要沿用 TENT 的做法，可以保留给对端公布的目标，另设只供本地数据 WR 借用的发送成员。若希望从另一物理口发起 READ，还要保证本地 iobuf 和远端源内存在该路径都有有效的注册与导入映射。**同一端口上能换 Jetty，不等于已经具备跨端口容错能力。**

| 业务 | 可复用的资源 | 直接使用逐 WR 独占发送池的条件 |
| --- | --- | --- |
| TENT 独立 READ/WRITE | 本地发送成员 | 已按路径映射目标和内存段，完成可按 token 匹配 |
| YLT SEND、SPDK URMA capsule | 连接长期持有的队列、缓冲区、接收资源 | 先保证消息顺序、接收额度和完成归属。SPDK 还需处理 inline 帧的寿命 |
| SPDK 数据 READ/WRITE | 本地数据发送成员 | 分离对外目标和内部成员，验证内存可达性，完成必须回到对应 qpair、CID 和命令阶段 |
| RECV | 接收缓冲区和 JFR 容量 | 属于接收侧预投递，不向发送池借 Jetty。同一缓冲区不能同时交给两条路径接收 |

## 2. 当前架构

**逻辑连接确定后，仍然要选物理路径。** YLT 用 socket 标识 RPC 连接，SPDK 用队列对（qpair）管理 NVMe 命令。在原生 URMA 通路里，宿主还会拿到具体的本地 Jetty 和远端目标。若要把物理故障隐藏在逻辑设备内，宿主需要交出这部分选择权，同时告诉设备哪些请求必须保序、接收资源放在哪里、哪些内存可以从备用口访问。

下图的实线均表示现有调用。三条通路共用 URMA 接口，当前只有 TENT 的可靠性分支进入 Reliable Device。YLT 和 SPDK 仍直接投递原生 WR。

```mermaid
flowchart TB
    T["TENT · UbWorkers<br/>切片与逻辑端点"]
    Y["YLT · urma_socket<br/>消息与协程"]
    S["SPDK · NVMe / NVMf<br/>命令与 qpair"]
    T --> N["原生 UrmaAdapter<br/>BONDP 或物理口"]
    subgraph R["UB 可靠性模块"]
        A["TENT 适配器"]
        D["Reliable Device · RM<br/>逻辑句柄、物理队列、完成分发"]
        C["Core<br/>候选排序、投递资格、尝试结算"]
        A --> D
        D <--> C
    end
    T --> A
    H["独立 C++ 调用方"] --> D
    N --> U["liburma · 物理链路"]
    D --> U
    Y --> YJ["socket 的 Jetty / JFR"] --> U
    S --> SJ["qpair 的 Jetty 集合"] --> U
    S --> TCP["TCP · 握手及可选命令和响应"]
    style R fill:#eaf8f1,stroke:#177458,stroke-width:2px
```

| 入口 | 宿主现在选了什么 | 还缺少什么 |
| --- | --- | --- |
| [TENT 可靠性入口](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/install.cpp#L72-L139) | TENT 选择逻辑设备与端点，向适配器提交 READ 或 WRITE | 已有逐 WR 选路。本方案保留 TENT 的切片、调度和重试逻辑 |
| [YLT socket](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L298-L360) | 一个本地 Jetty、导入的远端 Jetty 和预投递的 JFR 接收队列 | 备用端口绑定、接收资源迁移和双方切换确认 |
| [SPDK initiator](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L778-L810) 与 [target](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L1792-L1835) | 在 qpair 的 Jetty 数组中选下标，按同一下标取得远端目标 | 同一设备上的多个 Jetty 不能证明存在多个独立物理口。跨口还要匹配两端的内存段和完成归属 |

**建议的接入粒度**是 YLT 按 socket 选择主备路径，SPDK 保留 qpair 内的命令语义，先让 target 侧的数据搬运逐 WR 选路。两者共用路径健康、队列额度、完成证据和排空机制。第 3 节按操作码梳理现有实现，第 4 至 7 节给出改造建议。

## 3. 各类 WR 现状

### 3.1 哪些请求会重新选路

[`Device::Impl::submit`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L293-L365) 先判定顺序要求，再决定是否调用 `chooseReadWritePath`。下表描述**独立 Device 接口**。TENT 的 [`Adapter::post`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L465-L486) 只接受 READ 和 WRITE。

| WR 或标志 | 当前路径选择 | 实际使用的资源与限制 |
| --- | --- | --- |
| 普通 READ、WRITE | 设备尚未进入有序模式时，每条 WR 重选路径 | 开池时独占一个发送成员。关池时使用选中路径的固定 Jetty，按 SQ 深度和 JFC 额度限流 |
| 带 `fence`、`comp_order` 或 `place_order` 的 READ、WRITE | 等待动态选路的在途 WR 结算，再使用 `active` | 固定 Jetty，保留标志。后续普通读写也会固定在活动路径 |
| WRITE_IMM | 使用 `active` | 按读写方式映射内存段，按有序操作投递。不能把它等同于普通 WRITE |
| SEND、SEND_IMM、SEND_INVALIDATE | 使用 `active` 上的目标句柄 | 固定 Jetty。SEND_INVALIDATE 还要映射对应的远端段。无发送池借还 |
| `postJfrWr`、`postJettyRecvWr` | 在当前活动路径上预投递一次 | 分别进入该路径的 JFR 或固定 Jetty。预投递时尚无本次消息的发送方，不能按单条消息独立选远端 |
| 原子操作、未支持的 opcode 或驱动扩展 | 未提供相应数据通路 | [`prepare`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L48-L97) 拒绝不支持的操作和 `has_drv_ext` 等标志。非空 SGE 还需通过逻辑内存段校验 |

固定路径也经过选择。[设备创建](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/resources.cpp#L140-L184)时选出初始路径。投递时复核本地口和已知对端的可用性。当前路径不可用时返回 `ENETDOWN`，不在这次有序提交中尝试下一条路径。旧读写尚未结算时返回 `EAGAIN`，此前动态选路改变了活动路径而对端尚未确认时返回 `ENOTCONN`。

### 3.2 混合业务为什么会失去动态选路

```cpp
const bool routed = !ordered && !needs_order;
// 本次提交被设备接管后
ordered |= needs_order;
```

`ordered`、`active` 和 `needs_peer_confirmation` 属于整个 Device。[`activate`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L668-L705) 也会将 `ordered` 设为真。当前没有在有序 WR 完成后恢复动态选路的逻辑。

假设把 SPDK 的接收队列和数据搬运直接接到同一 Device。qpair 建立后先预投递一条 RECV，`ordered` 就会保持为真。随后提交的普通 READ 即使存在两条健康物理路径，也会使用固定 Jetty。反过来，若普通读写已切换过活动路径，补投 RECV 又可能需要先取得对端确认。如果在第一条有序 WR 完成时直接清零 `ordered`，仍在排队的消息、已公布的接收额度和对端持有的旧绑定都可能依赖原路径。

[`pollJfc`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L560-L597) 也读取 `ordered`。独立接口默认分别按发送和接收 FIFO 交付，TENT 在无序模式按 token 交付就绪读写。若共享一个设备级发送 FIFO，早先一条未完成的 SEND 还会挡住已经完成的其他读写。只改选路条件无法解决这个阻塞。

### 3.3 故障处理已经覆盖到哪里

| 情况 | 现有行为 |
| --- | --- |
| 动态选路的 WR 明确未被接纳，且为链路类错误 | 本次提交可以尝试其他候选，每条路径至多一次。队列压力只产生背压 |
| 动态选路的业务出现需核验的故障 | 启用探测后，按本地口与对端合并核验。池成员可以独立退役，补建成功不代表链路恢复 |
| 固定路径上的 WR 进入 [`failAttempt`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/probe.cpp#L80-L102) | 调用 `fault(index)` 后返回，按本地路径处理，跳过对端探测分支。一次 SEND 失败可能影响该 Device 上同一物理口的其他对端 |
| 有序连接需要换路 | [`proposedPath / activate`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/include/ub_reliability/device.h#L104-L124) 提供候选与确认接口。宿主负责排空、对端协商和接收重投。当前没有 YLT 或 SPDK 的迁移协议 |

现有[探针判定](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/probe.cpp#L24-L46)使用独立的一字节 WRITE。健康路径不发周期探针，只有业务 Jetty 发生需要核验的故障时才启动探测。只有与当前探针匹配的有效 CQE 返回 **4 或 9** 才隔离对应路径，后续有效成功才能解除隔离。业务 CQE、软件超时、排空标记和迟到探针都不能替代这个判据。本地设备或共享 JFC 故障另行处置。

## 4. 公共模块改造

### 4.1 把有序状态放到对应的连接

建议让每次提交携带逻辑连接、操作类别和允许使用的路径集合。**上层限定合法范围，Reliable Device 在范围内选物理路径，Core 复核资格并跟踪本次尝试。** 选路、发送池和探测分别决策。关闭发送池仍可使用路径核验和主备切换。

```mermaid
flowchart TB
    Y["YLT 适配器<br/>socket、消息顺序、接收额度"]
    S["SPDK 适配器<br/>qpair、CID、传输阶段"]
    T["TENT 适配器<br/>逻辑端点与切片 token"]
    subgraph R["UB 可靠性模块 · 建议结构"]
        D["Reliable Device<br/>连接与目标句柄、内存映射、完成分发"]
        O["连接绑定<br/>主备路径、代次、接收队列"]
        W["独立单边读写<br/>逐 WR 候选及发送额度"]
        C["Core<br/>候选评分、投递资格、尝试与结算"]
        F["物理资源<br/>固定 Jetty、可选发送池、JFR / JFC"]
        P["故障核验<br/>本地口与对端分别记录"]
        D --> O
        D --> W
        O <--> C
        W <--> C
        O --> F
        W --> F
        F -.业务失败.-> P
        P -.更新可用性.-> C
    end
    Y --> D
    S --> D
    T --> D
    F --> A["物理口 A"]
    F --> B["物理口 B"]
    style R fill:#eaf8f1,stroke:#177458,stroke-width:2px
```

| 需要改变的状态 | 归属及规则 |
| --- | --- |
| 当前路径、切换代次、对端确认 | 按 socket 或 qpair 内的有序流保存。读写轮转游标独立维护，单边读写不得改写消息接收路径 |
| 在途计数、顺序屏障 | 按实际依赖范围等待。独立消息流互不阻塞。有跨流依赖时，适配器在前置操作完成后再提交后继操作。无法证明独立时保守地保持顺序 |
| 候选路径与内存 | 取两端已协商的绑定、本地可用口、对端健康状态、匹配的段权限与额度的交集。不能借用另一个 Context 的 Jetty 或段句柄 |
| 物理队列与故障范围 | 初期每个有序连接独占相应的发送和接收资源，物理 Context 可共享。共享 JFR 时须能区分每条接收记录的所有者，禁止为切换一个连接将其他连接的 JFR 置为 ERROR |
| 完成与资源寿命 | 发送和接收 FIFO 按连接隔离，独立读写可按 token 交付。内部 token 关联连接代次、逻辑请求和物理尝试。迟到完成只清理所属代次。业务回调至多一次，DMA 安全之后才能回收物理资源 |

建议保持现有单连接入口作为默认值，增加可指定连接的提交与完成接口。收发入队时记录连接句柄，尤其要让 RECV 在没有远端目标句柄时仍能定位所属接收队列。调整 [`tryLease`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L99-L168)、[`submit`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L293-L365) 和 [`pollJfc`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L560-L597) 时共同使用这份绑定。对外保留原始 `user_ctx`，在向宿主交付时同时给出连接代次、完成方向、原生状态和已知的物理路径。

[`proposedPath / activate`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L668-L705) 当前检查整个设备的收发队列，且只接受本地重新计算出的首选路径。两端负载不同，首选项可能不一致。建议按连接交换可用路径集合，由约定的一端从交集中提出唯一的路径对，另一端复核可用性和代次。双方无需得出相同的负载排名。若候选在确认前失效，拒绝旧提议并重新协商。

过渡期可用独立 Device 实例隔离消息与数据，前提是双方使用独立的队列和注册引用，并统一核算共享设备额度。长期由同一 Device 承载多个独立连接。

### 4.2 故障后分开处理三个决定

1. **能否继续用这条队列。** 业务 Jetty 出错时先停止向受影响的队列投递。若能定位到具体对端，允许 SEND 触发与 READ/WRITE 相同的独立核验。RECV 错误缺少可信的对端信息时，只处理该接收队列或连接，不据此隔离所有对端。
2. **能否换路。** 逐 WR 路径可给新请求重新选路。有序连接由模块给出候选，宿主负责把切换提议送达对端。双方停止旧代次、验证新绑定、补足接收额度并确认后才开放新发送。探测成功只恢复候选资格，不自动切回主路。
3. **能否重放原请求。** [原生投递结果](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L173-L207)区分明确未接纳、已接纳和接纳状态未知。仅明确未接纳且顺序约束允许时，才可以在传输层改投。结果未知时持续保留引用，直至真实终态或可靠排空证明到达。排空能证明旧 DMA 不再访问缓冲区，无法证明对端没执行 RPC 或 NVMe 命令。

## 5. YLT 接入

### 5.1 现有 socket 在哪里绑定物理资源

Mooncake 在 [FindYLT.cmake](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-common/FindYLT.cmake#L28-L35) 选择带 URMA 的 yalantinglibs。实际改造位置在该依赖的 `include/ylt/coro_io/urma/`。上层 RPC 编解码、协程接口和请求调度继续由 YLT 负责。

[`urma_socket_shared_state_t`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L193-L288) 在一个设备 Context 上建立 JFC、JFR 和 Jetty。握手导入一个远端 Jetty，接收端提前填满 JFR。发送使用 `URMA_OPC_SEND`。当前发送的 `user_ctx` 固定为 1，接收为 0，[完成处理](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L382-L445)按方向从 FIFO 取出回调或缓冲区。因此，不能把多条物理队列的 CQE 按到达顺序直接交给这个 FIFO。

### 5.2 YLT 需要改什么

| 代码位置 | 建议改动 |
| --- | --- |
| [设备选择与 socket 创建](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L977-L1038) | 将指定单设备扩展为允许的物理端口集合。为每个 socket 建立逻辑连接，连接间按健康和负载选择主路，连接内的 SEND 保持有序，第一阶段不借用无序发送池 |
| [`urma_socket_info`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L737-L760)、[`accept`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L833-L866)、[`import_peer`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L1052-L1191) | 握手交换协议能力、连接 ID、代次、各路径的 EID、Jetty、访问参数和可选探测段。协商双方都能使用的主备绑定，不能假定两侧枚举顺序相同 |
| [`urma_buffer.hpp`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_buffer.hpp#L155-L185) | 缓冲区池为候选 Context 建立注册映射，保留逻辑段和偏移。备用口缺少注册时排除它。零拷贝接收视图释放前，保留原缓冲区与注册引用 |
| [`post_send / post_recv / fill_recv_queue`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L298-L360) | 分别接入 `postJettySendWr` 和 `postJfrWr`。每个接收缓冲区同一时刻只投递一次，备用队列如需预热须用独立缓冲区。收到有效完成后再补回接收额度 |
| [`poll_once / event_loop`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L449-L617) 与 [`urma_io.hpp`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_io.hpp#L188-L256) | 由 socket 所属执行器单点推进设备，恢复逻辑完成后按方向和顺序唤醒回调。探针、排空和备用路径也要得到轮询。先用现有定时轮询入口，事件模式需覆盖所有物理 JFC 的唤醒 |
| [`fail_pending / close / release_resources`](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L637-L685) | 分离通知调用方失败与归还缓冲区。冻结新发送，取消未接纳请求，已接纳请求保留到结算。旧代次的接收完成不能唤醒新连接的协程 |

正常收发时，发送侧按 socket 的顺序提交，队列忙则等待可写通知。接收侧从已投递的缓冲区取回数据，按原有规则补收并唤醒协程。YLT 仍使用零长度接收表示对端关闭。独立探针写入专用探测区，探针 CQE 和旧队列的排空记录不得进入消息 FIFO。

### 5.3 一次 SEND 故障如何切换

首轮采用断连重建。一个 socket 失败时，保留旧连接的错误与排空状态，向 RPC 层报告失败。新连接重新选择物理路径并重新握手。选择新路径时可以参考旧路径的故障记录，新的远端 Jetty 和探测段必须重新校验，不能把旧代次的成功探针当成新连接的就绪证明。

下图展示进一步支持连接内切换所需的协议。当前 YLT [握手完成后关闭 TCP socket](https://github.com/HaoyuWang2001/yalantinglibs/blob/43948ffbcad7b75bba0bd5b12f7b940edaa66cf8/include/ylt/coro_io/urma/urma_socket.hpp#L1222-L1226)。要做连接内主备迁移，建议启用连接内迁移时保留这条 TCP 控制连接，用它交换代次和接收就绪信息。现有握手按固定结构读取，建议用独立监听入口或双方显式配置选择扩展协议，避免向旧端直接追加字段。

```mermaid
sequenceDiagram
    participant A as 本端 YLT
    participant D as 本端 Reliable Device
    participant B as 对端 YLT 与设备
    A->>D: 在连接第 n 代提交 SEND
    D-->>A: 业务失败，暂停这条连接的新发送
    D->>D: 核验原路径，保留未决缓冲区
    alt 旧消息交付结果明确且双方有可用备路
        D-->>A: 提议备用路径 B
        A->>B: 控制连接提议第 n+1 代及路径 B
        B->>B: 停止旧代次，排空并核对绑定
        A->>D: 排空旧代次，切换本地绑定并补投接收
        B-->>A: 备用接收队列就绪，确认代次与额度
        A->>B: 确认本端接收也已就绪
        A->>D: 解除发送限制，放行后续消息
    else 旧消息结果未知或协商失败
        A->>B: 控制连接可用时通知终止旧会话
        A->>A: 断连并报告受影响的 RPC，禁止盲目重发
        D->>D: 继续排空，取得证据后释放旧资源
    end
```

接收切换必须有独立的**准备阶段**。停止旧代次时禁止继续补收，等待旧 RECV 完成或取得 JFR 排空证明，再释放或重用其缓冲区。现有 `activate` 要求收发队列为空，直接在原 Device 预投备用 RECV 会让它返回 `EBUSY`。可在旧代次排空后先完成本地绑定切换，保持发送关闭，随后补投新 RECV，双方确认接收就绪后才恢复 SEND。若采用独立备用连接，可以提前准备其接收队列。两端同时发起切换时，由握手约定的一端决定新代次，重复或过期确认不得再次切换。

本地 SEND 完成只说明本次发送的传输结果。若连接在 RPC 响应返回前中断，调用方仍可能不知道服务端是否已执行。没有请求去重或幂等保证时，YLT 应向调用方报告这一结果。

## 6. SPDK 接入

### 6.1 先分清命令方向和物理投递方向

Mooncake Store 的 [`SpdkInitiator`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-store/src/nof/spdk_initiator.cpp#L728-L760) 提交 NVMe 命令。该层拿不到原生 WR 的接纳证据，也不拥有 target 的物理队列。建议把接入点放在 SPDK 的 `lib/nvme` 与 `lib/nvmf`，保留 Store 的读写接口。

**数据 WR 由 target 发起。** initiator 发布可访问的内存，target 根据命令方向拉取或推送。命令与响应报文称为 capsule，[默认使用 TCP](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma_common.c#L163-L178)，也可使用 URMA SEND/RECV。下图用默认 TCP capsule 展示首轮建议接入的两条数据路径。

```mermaid
sequenceDiagram
    participant I as Initiator · qpair
    participant T as Target · poll group
    participant D as Reliable Device
    participant B as 存储后端
    I->>T: NVMe WRITE，CID 与源缓冲区描述
    T->>D: PULLING，提交 URMA READ
    D->>I: 从选中路径读取主机数据
    D-->>T: 拉取成功，返回逻辑完成
    T->>B: 执行后端写入
    B-->>T: 写入结果
    T-->>I: 返回该 CID 的 NVMe 响应
    I->>T: NVMe READ，CID 与目标缓冲区描述
    T->>B: 执行后端读取
    B-->>T: 数据就绪
    T->>D: PUSHING，提交 URMA WRITE
    D->>I: 经选中路径写回主机内存
    D-->>T: 推送成功，返回逻辑完成
    T-->>I: 返回该 CID 的 NVMe 响应
```

| 命令 | target 的数据 WR | 成功所需的先后关系 |
| --- | --- | --- |
| NVMe WRITE | [URMA READ 拉取](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L1853-L1876) | 拉取成功后才可调用 `spdk_nvmf_request_exec` 执行后端写。拉取失败不得写入不完整数据 |
| NVMe READ | [URMA WRITE 推送](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L2499-L2521) | 后端读成功后推送。确认数据写入对端且满足可见性约束后才能返回成功响应 |
| 无数据命令 | 无 payload WR | 保持原有命令与响应状态机。仅接入 payload 时不覆盖 capsule 故障 |

### 6.2 两端都要改的部分

| 位置 | 当前约束 | 适配动作 |
| --- | --- | --- |
| [`nvme_urma_internal.h`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma_internal.h#L27-L86) | 当前传输协议版本为 4。端点描述带一个 EID 和多个 Jetty ID，数据描述只带一个 `seg` | 定义扩展版本，协商路径 ID、本地与远端 EID、目标 Jetty、访问权限、探测段、内存段代次和上限。旧版本继续走原协议 |
| [initiator 握手](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L589-L676) 与 [target 握手](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L782-L869) | 建连时交换单个端点描述并导入目标 | 两端校验协议、RM 模式、路径对应关系和队列容量。先完成各端口目标导入，再允许向 qpair 提交命令。多路径协商失败时明确拒绝或按双方约定重新建立原生连接 |
| [`nvme_urma_common.c`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma_common.c#L835-L891) | Context、内存注册和完成队列与设备相关 | 建立每条路径到物理 Context 的映射，按 Context 管理注册、引用和预算。可靠性设备独占自己的 JFC，SPDK 轮询线程调用设备接口推进它，避免两个消费者同时取走同一条 CQE |
| `lib/nvme/Makefile`、`lib/nvmf/Makefile` | SPDK 传输代码为 C，Device 为 C++ | 提供窄 C 接口和不透明句柄，覆盖创建、导入、投递、轮询、排空与关闭。返回原生错误、已接纳前缀及逻辑完成，异常在 C++ 边界转换。链接独立设备库和 C++ 运行库，不引入 TENT |

**握手后还要保留控制消息的收发能力。** 在现有 TCP 解析器中显式区分区域发布、确认、撤销与命令报文，按 qpair 代次拒绝过期消息。老版本无法识别新增消息，扩展模式只在双方约定的版本上启用。

**建议优先解决段描述的大小和有效期。** 对长寿命注册区，在控制通路上交换 `region_id + generation + 每条路径的段描述`，收到导入确认后，命令只携带区域标识、偏移和长度。临时注册区也要先发布或协商受限的描述格式。引用未清零时不得撤销映射。这样不会让每个 capsule 的大小随端口数增长。

当前 [`registerSegment`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/resources.cpp#L268-L286) 要求本地各路径的注册范围同址等长，[`importSegment`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/resources.cpp#L297-L310) 要求为每条路径提供同长度的段。首轮建议只使用两端均完成注册的路径集合。对于 GPU 内存、不同内存域或部分路径不可访问的情况，不能把一份 `tseg` 复制到其他 Context。若要允许每个请求只使用部分路径，公共模块还要支持按段记录可达路径并在选路前求交集。

### 6.3 Initiator 需要改什么

1. **提交命令。** [`nvme_urma_qpair_submit_request`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L835-L938) 继续分配 CID、管理队列深度和 outstanding 请求。把单 Context 的注册查询扩展到协商路径集合，为 WRITE 发布可读区域，为 READ 发布可写区域。所有注册引用与 qpair 代次、CID 关联。
2. **等待 NVMe 响应。** [完成轮询](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L1348-L1449)保留现有 qpair 归属。命令 SEND 的本地完成只结算发送资源，不能释放仍可能被远端访问的数据区，也不能提前向调用方报告成功。
3. **超时和断连。** [abort](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L1548-L1575) 与 [disconnect](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L1684-L1787) 需加入各物理路径的排空与内存撤销流程。本地队列排空无法单独证明远端已停止 DMA。取得对端静默确认或提供方等价的访问撤销证明前，隔离旧缓冲区，禁止按旧 CID 匹配新请求。

### 6.4 Target 需要改什么

1. **数据投递。** 在 [`nvmf_urma_post_data`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L1675-L1835) 构造逻辑 READ/WRITE，继续用 `ureq` 保存 `PULLING` 或 `PUSHING`。适配器将本地 iobuf 和远端区域映射为逻辑句柄，由设备选择同一路径上的本地段、远端段和目标 Jetty。保留 `ureq->cqe` 与物理尝试 token 的对应关系。
2. **背压。** 当前调用方会把数据投递失败转成命令错误。接入后应单独处理未接纳的 `EAGAIN`，把请求留在所属 poll group 的等待队列，收到额度后再投，受命令截止时间限制。已接纳或接纳状态未知的 WR 禁止重新排队投递。
3. **完成分发。** [`nvmf_urma_poll_group_poll`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L2258-L2336) 推进业务、探测和排空。跨线程完成通过 `spdk_thread_send_msg` 回到 qpair 所属线程，沿用 [`nvmf_urma_handle_completion_inner`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L2097-L2189) 的阶段转换。一个逻辑 WR 最多触发一次执行或响应。
4. **退出。** 在 [`qpair_flush / quiesce_receives / drain_finish`](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L2557-L2676) 中停止准入、取消尚未投递的请求，等待业务与探针结算、跨线程回调归还引用，再释放导入缓存、iobuf 和 qpair。关闭期间到达的完成只做清理，不重新执行后端 I/O。

### 6.5 两个直接替换接口会遇到的问题

**NUMA 亲和扩展。** [target 的亲和投递](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L1811-L1832) 在满足条件时设置 `has_drv_ext` 并携带芯片信息，当前 Device 对这类 WR 返回 `ENOTSUP`。首轮在安装时明确限制支持的配置。后续若要保留亲和能力，需按实际物理口重建扩展 WR，并验证扩展数据在投递期间有效。不得静默清除标志。

**inline capsule。** [命令 SEND](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvme/nvme_urma.c#L778-L810) 和 [响应 SEND](https://github.com/yyyuanhao426-hash/spdk/blob/e12b7cb213a9c1a2a22b99ab4732c8c11f95032c/lib/nvmf/urma.c#L1604-L1630) 使用 inline SGE，未填写注册段。当前 [`mapSgl`](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L17-L44) 要求非空 SGE 有已注册的逻辑句柄，直接替换 post 会失败。建议第一阶段保留 TCP capsule。接入 URMA capsule 时，先将帧复制到适配器持有的注册缓冲区，或扩展 Device 使其在返回前持有 inline 数据副本并验证长度。排队期间不能保存指向栈上帧的指针。

URMA capsule 使用单独的有序连接，按 qpair 管理命令和响应的接收额度。预投递 RECV 不得锁住 payload 的选路。若命令可能已执行而响应丢失，交由 SPDK 的错误处理和控制器恢复流程决定结果，可靠性模块不得重放整条 NVMe 命令。

## 7. 接入顺序

| 阶段 | 交付范围 | 明确边界 |
| --- | --- | --- |
| 公共模块 | 隔离有序连接状态与逐 WR 选路，拆分队列故障、对端路径核验与本地口故障，明确完成和排空所有权 | TENT 既有 READ/WRITE 流程及开关保持不变。YLT、SPDK 由各自传输配置生成设备选项 |
| YLT 首轮 | 双端扩展握手、固定主路、业务失败核验、备用路径选择和断连重建 | 新连接可避开已确认的故障路径。旧 RPC 由 YLT 结算，不承诺无感迁移 |
| SPDK 首轮 | 保留 TCP capsule，扩展两端路径与段描述，接入 target 的 RM READ/WRITE 及完成分发 | 容错范围是数据搬运。TCP 断连、控制器故障和跨 qpair 重试仍由 SPDK 管理 |
| 有序连接迁移 | YLT 增加双端代次确认与接收就绪协议。SPDK 补齐 inline 和接收队列支持后接入 URMA capsule | 仅在顺序、接收额度、旧代次排空和对端执行状态可确认时延续会话 |

**回退规则。** 建连前可以选择原生模式。业务已经投递后，切换实现须先停止准入、排空旧物理队列、处理未决业务并重新握手。不能在单次 post 返回错误后直接调用另一套接口重发。

**现有验证范围。** [设备层模拟用例](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tests/device_test.cpp#L115-L170)覆盖重复 cookie 的 SEND FIFO、零长度发送、立即数、接收和段引用。[换路与排空用例](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tests/device_test.cpp#L198-L342)覆盖路径提议、过期确认及排空，[探测用例](https://github.com/HangCong126/Mooncake/blob/df9c0dac0958e185195000fdae18a2092d10d5f2/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tests/device_test.cpp#L425-L530)覆盖探针状态与恢复。它们验证的是独立设备接口，不能据此认定 YLT 双端或 SPDK initiator 与 target 已经完成联调。

## 8. TENT 接入可靠性模块的接口对照

以 [PR #12 的 `ff504c3c`](https://github.com/HangCong126/Mooncake/commit/ff504c3c3d2f7984071f5c813bdf34df39edb369) 为准。下表按一次 TENT 读写的调用顺序，列出已接入的主要接口。

**TENT 调用 `UrmaAdapter`，可靠性模块中的 [`Adapter`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L234-L245) 实现这个接口，再调用 `Device`。** `Device::Impl` 负责与 Core 交互。以一次写为例，向下是 `UbWorkers → Adapter::post → Device::postJettySendWr`，完成返回时由 `UbJfc` 调用 `Adapter::poll`，适配器从 `Device::pollJfc` 取回完成，按原 token 交还 TENT。

TENT 只提交单边读写。`postJfrWr`、`postJettyRecvWr`、`proposedPath` 和 `activate` 属于[独立设备接口](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/include/ub_reliability/device.h#L138-L170)，下表没有把它们列为 TENT 已调用的接口。YLT 和 SPDK 可以参考表中右侧的调用关系，自行对接 socket 或 qpair。

| 阶段 | 调用方 | 接收调用的实现与接口 | 实现内部调用的可靠性接口 | 传入内容与返回结果 |
| --- | --- | --- | --- | --- |
| 选择并安装设备 | [`UbTransport::Impl`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub_transport.cpp#L143-L159) | [`ReliabilityBinding::install`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/install.cpp#L73-L101) | `planInstallation`、[`makeTentAdapter`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/install.cpp#L183-L194) | 根据开关、拓扑和发现快照选择物理 RM 端口，组装 `Rail`、`Options` 和邻接关系，向 TENT 发布逻辑设备 |
| 创建逻辑 Context | [`UbContext`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/context.cpp#L45-L72) | [`Adapter::openContext`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L342-L368) | `Device::create(rails, options, &rollback)` | 创建底层物理资源，返回持有 Device 的逻辑 Context。创建失败时保留必要的回滚句柄 |
| 创建完成队列与端点 | `UbContext`、[`UbEndpoint`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/endpoint.cpp#L212-L230) | [`Adapter::createJfc`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L382-L390)、[`createJetty`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L491-L505) | 适配器本地创建逻辑对象 | 建立逻辑 Jetty 与 JFC 的归属关系。新建一个逻辑 Jetty 无须重新创建整套物理发送池 |
| 注册本地内存 | [TENT 缓冲区管理](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/buffers.cpp#L296-L309) | [`Adapter::registerLocalSegment`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L399-L428) | `Device::registerSegment`、`exportSegments(handle)` | 按物理路径注册本地地址范围，返回逻辑段句柄及可向对端发布的段描述符 |
| 发起或刷新握手 | [`UbTransport::Impl`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub_transport.cpp#L554-L579) | [`PeerControl::start / request / stop`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/peer_control.h#L96-L140) | 调用 TENT 提供的握手和端点撤销回调 | 合并同一端点的握手请求，刷新元数据。元数据刷新不会发送链路探针 |
| 发布本端 Jetty | [`UbEndpoint`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/endpoint.cpp#L356-L373) | [`Adapter::exportJettyContext`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L506-L519) | `Device::exportJettys()`、`exportSegments(nullptr)` | 导出各路径的固定 Jetty 描述符。启用原生探测时额外导出探测段，交给 TENT 握手传输 |
| 绑定对端 Jetty | [`UbEndpoint`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/endpoint.cpp#L310-L325) | [`Adapter::bindJetty`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L520-L554) | `Device::importJetty(peers, lanes)` | 解码远端描述，按合法邻接匹配本地路径，得到后续 WR 使用的逻辑目标 |
| 导入远端内存 | [TENT 缓冲区管理](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/buffers.cpp#L611-L628) | [`Adapter::importRemoteSegment`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L429-L467) | `Device::importSegment(remote, lanes)` | 将远端段与可访问它的本地路径对应起来，返回逻辑远端段句柄 |
| 提交 READ / WRITE | [`UbWorkers`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/workers.cpp#L1364-L1384) | [`Adapter::post → submitOne`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L580-L651) | `Device::postJettySendWr(&wr, &bad, w.physical_ranks)` | 将已切好的 `WorkRequest` 转成一条逻辑 WR，保留地址、长度、token 和物理路径优先级。`posted_count` 表示适配器已接管的请求数 |
| 选路、借用和物理投递 | `Device::Impl` 与 Core | [`Device::Impl` 实现 `PooledHost`、`PooledLanePool`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/internal.h#L151-L210) | [`PathRouter::select`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L285-L318)、[`PooledReliability::submit`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/src/device.cpp#L385-L402) | Device 调用 Core 选路并登记尝试。Core 回调 `tryLease`、`claimPost`、`post`，失败时按需调用 `releaseUnused` 或 `requestFence`。这些回调由设备实现 |
| 轮询和分发完成 | [`UbJfc`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/jfc.cpp#L10-L23) | [`Adapter::poll → progress`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L683-L719) | `Device::pollJfc(count, records, unknown)` | 按 `user_ctx` 找回原 token 和逻辑 Jetty，把状态、长度及执行结果是否未知写回所属 JFC。探针完成由设备内部消费 |
| 排空单个逻辑 Jetty | [`UbEndpoint`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/endpoint.cpp#L476-L495) | [`Adapter::quiesceJetty`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L720-L748) | `progress → Device::pollJfc` | 停止该 Jetty 的新提交，推进在途请求，只取走属于它的完成。超时仍保留目标和内存引用 |
| 解除绑定与释放内存 | `UbEndpoint`、TENT 缓冲区管理 | [`unbindJetty / resetJetty / deleteJetty`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L555-L576)、[`unregisterLocalSegment / unimportRemoteSegment`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L469-L490) | `Device::unimportJetty`、`releaseSegment` | 解除远端目标绑定，释放本地注册段和远端导入段。仍有引用时返回忙，保留资源供后续重试 |
| 关闭设备 | `UbContext`、`UbTransport::Impl` | [`Adapter::deleteJfc / closeContext`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/adapter.cpp#L369-L398)、[`ReliabilityBinding::release`](https://github.com/HangCong126/Mooncake/blob/ff504c3c3d2f7984071f5c813bdf34df39edb369/mooncake-transfer-engine/tent/src/transport/ub/ub-reliability/tent/install.cpp#L202-L214) | `Device::close()` | 清理逻辑队列，确认设备关闭成功，再由原生适配器关闭物理 Context 并退出 |

## 9. 适配工作量估算

**建议先按 33–51 人天安排首轮接入。** YLT 支持故障核验和断连重建，SPDK 保留 TCP capsule，让 target 的数据 READ/WRITE 使用可靠性设备。若还要求 YLT 在连接内切换、SPDK 的 URMA capsule 也能迁移，预计再投入 **22–34 人天**，两阶段合计 **55–85 人天**。

### 9.1 估算范围

估算以第 8 节的接口为起点，复用已有的物理选路、发送池、原生探针和排空机制。TENT 只计回归验证。YLT 计入客户端和服务端，SPDK 计入 initiator 和 target，公共模块只计一次。

按熟悉 C/C++ 和 URMA 的工程师估算。假设已有两台可联调的主机，每端至少两个可用物理口，能够注入链路故障。两端可协同升级，使用 RM 和各候选路径均可注册的主机内存。开发包含接口设计、实现和评审，验证包含自动化用例、双端真机联调、问题修复与回归。这是按工作项拆分的工程估算，尚无两套宿主的实测工时。

### 9.2 首轮接入

| 工作项 | 改动与验收边界 | 开发（人天） | 验证（人天） | 小计（人天） |
| --- | --- | ---: | ---: | ---: |
| 公共模块 | 隔离有序连接和独立读写的投递与完成状态，区分队列故障与对端核验。验证预投 RECV 后其他读写仍可多路径选路，回归 TENT | 4–6 | 2–3 | 6–9 |
| YLT 建连与内存 | 扩展双方握手，建立主备端口、目标和缓冲区映射，校验版本不匹配与建连回滚 | 3–4 | 1–2 | 4–6 |
| YLT 收发与重建 | 接入 SEND、RECV、补收和协程回调。验证故障后新连接避开故障路径，旧 RPC 只结算一次，缓冲区安全归还 | 3–5 | 2–3 | 5–8 |
| SPDK C 接口与构建 | 封装设备句柄、投递、轮询和关闭。两个 C 传输模块可独立链接，能区分未接纳与结果未知 | 2–3 | 1–2 | 3–5 |
| SPDK 双端握手与内存 | 扩展路径和区域描述，打通 initiator 注册、target 导入与撤销。验证切换后访问正确区域且旧代次失效 | 4–6 | 2–3 | 6–9 |
| SPDK 数据投递与完成 | 接入 target 拉取和推送、额度等待及 poll group 分发。验证拉取失败不执行后端写，推送未完成不返回成功 | 4–6 | 2–3 | 6–9 |
| SPDK 异常退出 | 处理 abort、断连、在途 DMA 和跨线程回调。验证迟到完成不匹配新 CID，排空前不释放内存 | 2–3 | 1–2 | 3–5 |
| **首轮合计** | **公共模块 6–9，YLT 9–14，SPDK 18–28** | **22–33** | **11–18** | **33–51** |

若只做一个宿主，并按同一套公共能力交付，YLT 约 **15–23 人天**，SPDK 约 **24–37 人天**。已有公共模块后，新增另一个宿主只计该宿主的工作量。

### 9.3 有序连接迁移的追加投入

首轮允许旧会话失败，由宿主结算后重建。若要求原会话继续使用，双方还要确认旧代次已经停止、新接收队列已经就绪，并对执行结果未知的请求保留退出路径。

| 追加工作项 | 主要改动 | 开发（人天） | 验证（人天） | 小计（人天） |
| --- | --- | ---: | ---: | ---: |
| 公共切换协议 | 按连接提出和确认候选，隔离新旧代次，验证双方同时切换、确认丢失和候选再次失效 | 4–6 | 2–3 | 6–9 |
| YLT 连接内切换 | 保留控制连接，协调旧 RECV 排空、新队列补收和恢复发送。验证分段消息保序与协程单次唤醒 | 4–6 | 3–5 | 7–11 |
| SPDK URMA capsule | 管理 inline 帧寿命、命令与响应接收额度、qpair 切换和数据阶段依赖，验证切换时无重复执行或重复完成 | 6–9 | 3–5 | 9–14 |
| **追加合计** | **两套宿主共用切换协议** | **14–21** | **8–13** | **22–34** |

### 9.4 排期与主要不确定性

按两名工程师全职投入、每人每周 5 个工作日估算，**首轮约 4–6 周，两阶段累计约 7–10 周**。先共同确定连接代次、完成归属和排空接口，再并行推进两个宿主。建议一人负责公共模块与 YLT，另一人负责 SPDK 两端。区间已考虑接口衔接和双端联调，未计设备排队或外部依赖修复的等待时间。

最值得先验证的是 **YLT 能否安全收回旧 RECV**，以及 **SPDK 断连后能否证明远端 DMA 已停止**。前者决定连接能否原地切换，后者决定缓冲区何时能重新使用。若现有 provider 无法给出必要证据，应保留断连重建和资源隔离，并单独估算底层改造。

上述范围不含 GPU 内存跨口映射、NUMA 驱动扩展、多版本混合滚动升级、跨控制器容灾和性能专项调优。若要求执行结果未知的 RPC 或 NVMe 命令也能自动重放，还需上层提供去重或幂等协议，不能从链路切换成功推导出重放安全。
