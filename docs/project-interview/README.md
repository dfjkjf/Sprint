---
sort: 3
---

# P0 面试资料导航

> 目标：把 Shenzhen 机器人项目中最值得讲的 P0 内容，压缩成可复习、可追问、可做实验的面试材料。
>
> 边界：这些是**项目学习资料**，不是个人项目业绩。未构建、未实机运行、未做 benchmark。文档中的性能数字不能写进个人简历，除非你自己完成可复现实验。
>
> 阅读说明：代码块为突出重点的摘录，省略日志或参数时用 `...` 表示；完整语义以链接源码为准。

## 1. 四份专题 + 一份导航

| 文件 | 适合回答什么问题 | 建议先记什么 |
|---|---|---|
| [01-iceoryx与相机零拷贝](01-iceoryx与相机零拷贝.md) | 零拷贝、loaned message、共享内存、DMA、慢订阅者 | 固定消息、借用/发布、失败丢帧、MIPI/CompressedImage 边界 |
| [02-Linux实时性与SPI链路](02-Linux实时性与SPI链路.md) | SCHED_FIFO、绑核、事件驱动、SPI、延迟、安全锁存 | 事件驱动、pending 竞态、reply_seq、分段延迟、多源锁存 |
| [03-PingPongBuffer并发与内存序](03-PingPongBuffer并发与内存序.md) | 双缓冲、atomic、内存序、false sharing、数据竞争 | release/acquire、seq/idx 不一致、慢读者覆盖、测试缺口 |
| [04-DDS与Transport工程实践](04-DDS与Transport工程实践.md) | CycloneDDS、QoS、Participant、WaitSet、metrics、Domain | 类型约束、QoS 取舍、生命周期、时间戳、P99、配置治理 |

每份资料都包含：

- 文档原话；
- 核心源码摘录；
- 数据流或所有权图；
- 高频面试问答；
- 代码审查点；
- 可自己做的实验；
- 不能宣称的业绩边界。

---

## 2. 如果只剩 60 分钟

### 0–15 分钟：零拷贝

读 `01` 的第 1、4、5、6、7、8、9、11 节。

必须能说出：

> RawImage 固定数组支持 loaned-message；RK 主路径 RGA DMA 直写共享 chunk；MIPI 当前仍 memcpy；CompressedImage 是变长消息，走序列化。chunk 池满时丢帧，不做大帧深拷贝回退。

### 15–30 分钟：实时链路

读 `02` 的第 1、2、5、6、7、8、9、11 节。

必须能说出：

> 当前 SPI 是事件驱动，不是固定 1ms 轮询。回调线程发布最新命令，CAS 合并唤醒，RT 线程处理 SPI；延迟要用 reply_seq 关联发送时间。配置了 SCHED_FIFO 不等于硬实时。

### 30–40 分钟：并发

读 `03` 的第 1、2、3、5、6、7 节。

必须能说出：

> active_index 的 release/acquire 发布数据；seq 用于判断更新，但 seq 与 idx 不是原子快照；双槽没有读者租约保护，慢读者跨越两次 publish 时可能被覆盖。

### 40–60 分钟：DDS

读 `04` 的第 1、4、5、6、8、9、10、11 节。

必须能说出：

> Participant 按 domain 池化；消息类型必须满足 IDL trait；QoS 要讲 Reliable/BestEffort、KeepLast、TransientLocal；WaitSet 接收后要归还 loan；metrics 默认关，跨机延迟要时钟同步，网络段是减法推算。

---

## 3. 如果只剩 15 分钟：背这 15 句话

1. 零拷贝要分路径、分边界说，不能只看函数名。
2. RawImage 的固定数组是 loaned-message 真零拷贝的重要前提。
3. `borrow_loaned_message` 失败时，项目选择丢帧而不是深拷贝回退。
4. Begin/Finish 两阶段同时解决 DMA 直写和失败释放。
5. RK RGA 主路径没有 CPU 像素 memcpy，但仍有 DMA 搬运。
6. MIPI 当前仍有 CPU memcpy，CompressedImage 仍有 CDR 序列化。
7. 当前 SPI 是命令事件驱动，不是文档里的固定 1kHz 轮询。
8. SCHED_FIFO + 绑核只是实时配置，硬实时需要 cyclictest/perf/ftrace 和 WCET。
9. CAS pending 标志用于合并唤醒，清 pending 前要二次检查。
10. 真往返必须用 `reply_seq` 查发送时间，不能用当前 cmd.seq 硬减。
11. PingPongBuffer 的 release/acquire 建立数据发布可见性。
12. seq 与 idx 是两次原子读，不保证严格同版本。
13. 双槽不等于慢读者安全，没有读者租约就可能被覆盖。
14. DDS QoS 的核心是 Reliable/BestEffort、History、Durability 和 RxO。
15. `latency - write` 只是中间段推算，不是直接测量；跨机必须同步时钟。

---

## 4. 面试口述模板

### 30 秒介绍零拷贝

> 我看的是一个 RK3588/Jetson 相机项目。它把 RawImage 定义为固定大小消息，通过 ROS2 loaned-message 借用 iceoryx chunk；发布端用 Begin/Finish 两阶段接口，让 RGA DMA 直接写共享内存。chunk 池耗尽时选择丢帧，避免大帧深拷贝拖垮采集。MIPI 当前仍有 memcpy，CompressedImage 因变长消息继续走序列化，所以我会明确区分共享内存零拷贝和端到端零拷贝。

### 30 秒介绍实时链路

> HAL 的 SPI 链路是命令事件驱动：LCM 回调做坐标变换，发布最新命令到 PingPongBuffer，用 CAS 合并 RT 线程唤醒；RT 线程取最新命令、SPI Exchange、解析状态并发布。延迟统计用 reply_seq 关联真实发送时刻，拆成 dispatch、SPI、send 和 round-trip。实时配置失败会退化为 best-effort，所以还需要调度和尾延迟验证。

### 30 秒介绍并发审查

> PingPongBuffer 用 active_index 的 release/acquire 发布快照，seq 判断更新，槽按缓存行对齐。 seq 与 idx 分两次读，不保证严格同版本；更重要的是双槽没有读者占用保护，慢读者跨越两次 publish 时可能被覆盖。因此它的适用范围应明确为读者足够快或写者受控，并补 TSAN 和大对象压力测试。

### 30 秒介绍 DDS

> transport 直连 CycloneDDS C API，Participant 按 domain 池化，Reader/Writer 直接建在 participant 上。消息类型由 IDL trait 在创建阶段校验。接收用 WaitSet 事件驱动，回调后归还 loan。metrics 默认关闭，开启后用 Header 时间戳和 seq 算延迟与丢帧，并有 P50/P95/P99；跨机要同步时钟，中间段延迟是减法推算。

---

## 5. 高频追问速查

| 面试官追问 | 去哪份资料 |
|---|---|
| 为什么固定数组才能零拷贝？ | 01 第 4、9 节 |
| chunk 池满怎么办？为什么不能回退？ | 01 第 5、6、10 节 |
| dma-buf fd 和 CUDA pointer 的区别？ | 01 第 10 节 |
| SCHED_FIFO 为什么不是硬实时？ | 02 第 3、4、12 节 |
| 事件驱动如何避免丢唤醒？ | 02 第 6、7 节 |
| 为什么用 reply_seq？ | 02 第 8、9 节 |
| 多源锁存如何避免误解锁？ | 02 第 11 节 |
| release/acquire 为什么必要？ | 03 第 2、5 节 |
| 双缓冲有什么竞争窗口？ | 03 第 6 节 |
| 现有测试为什么不够？ | 03 第 7、10 节 |
| Reliable 为什么会阻塞？ | 04 第 6、13 节 |
| 为什么不能回调里销毁 Subscriber？ | 04 第 8、9、13 节 |
| P99 怎么算？并发快照有什么问题？ | 04 第 10、13 节 |
| Domain 0/200 静默失联怎么治理？ | 04 第 11 节 |

---

## 6. 项目文档与源码差异清单

这份清单建议面试前再看一遍，避免被文档旧口径带偏：

1. **1kHz vs 事件驱动**
   - `05 - 硬件抽象与实时性.md` 写固定 1kHz；
   - SPI 源码写事件驱动、无定时轮询。
2. **不绑核 vs 默认绑 CPU 6**
   - 文档说 HAL 不绑核；
   - 当前 SPI 代码默认绑 CPU 6。
3. **优先级 95 vs 默认 80**
   - 文档图示写 95；
   - 当前默认调度字符串是 `SCHED_FIFO:80`。
4. **改 mode 一行 vs 类型约束**
   - 统一接口存在；
   - 消息仍必须满足对应后端 trait，task_codec 绑定 DDS。
5. **kShm 已枚举 vs 未实现**
   - 只有枚举，没有 Channel adapter；
   - ROS2 loaned-message/iceoryx 是另一条路径。
6. **端到端零拷贝 vs 分路径**
   - RK RGA 直写；
   - MIPI 有 memcpy；
   - CompressedImage 有序列化；
   - Jetson interop 失败可能回退 CPU。
7. **观测文档落后于代码**
   - 文档字段表偏平均；
   - 当前 SubMeter 已有 P50/P95/P99 和最大值字段。
8. **文档性能数字**
   - 820μs、<1ms、CPU 占用等属于项目注释或设计预估；
   - 不是你的实测，不可写进个人简历。

---

## 7. 个人实验优先级

时间有限时，只做一个最有价值的实验：

### 首选：零拷贝 A/B

- RawImage loaned-message；
- RawImage 普通发布；
- CompressedImage；
- 固定消息大小、频率、QoS、metrics 开关；
- 记录 P50/P95/P99、CPU、丢帧。

### 次选：PingPongBuffer 压力测试

- 大对象 + 多读者；
- 读者主动停顿；
- 生产者高速连续 publish；
- 数据带版本号和校验字段；
- 普通构建 + TSAN。

### 第三选：DDS 背压

- Reliable + KeepLast；
- 消费者降速；
- 观察 `dds_write`、P99、seq-gap、Reader 缓存；
- 与 BestEffort 对照。

没有实验数据时，简历写“研究/复现/待验证”，不要写“优化提升 X%”。

---

## 8. 性能数据口径速查

> 以下均来自项目文档或代码注释，不是你本人实测。引用时统一加“项目文档记载/设计目标”。

| 数据 | 出处口径 | 使用边界 |
|---|---|---|
| App → 电机 <50ms | 架构目标，未给测试条件 | 不能当实测 |
| dispatch/SPI/send/total 180/610/30/820μs | HAL 运维文档自称在 preempt_rt、SCHED_FIFO:95、30MHz SPI、800B 帧下实测；当前源码默认 80、事件驱动 | 只能说“项目参考值” |
| USB ~2.1ms / MIPI <1ms | 相机设计对比；MIPI USERPTR 仍是 TODO，当前是 MMAP + `memcpy` | 不能说当前已实现 |
| CPU 30%→<2%、编码 20ms→5ms | 通用 MPP/x264 对比 | 不能当个人优化 |
| 流水线 CPU <5%、多消费者 <6%、旧方案 <10% | 不同口径的设计预算 | 不能混用 |
| 验收 CPU<10%、E2E<5ms、WebRTC<200ms、双向<50ms | 上线检查清单 | 尚未验证 |
| metrics ~20-40ns | 性能契约，不是 benchmark | 不能当实测 |
| 0.1ms / <10μs / 1~10ms | SDK 接入设计估算 | 不能当实测 |
| system_monitor 影响 <1% | 设计目标 | 不能当实测 |
| P50/P95/P99 | 已有指标能力，没有具体结果 | 不能编数字 |

最容易被追问的三组：

- `820μs` 是 `LCM 指令到达 → 状态发出`，不是 `App → 电机` 的 `<50ms`；
- 相机 CPU 的 `<5%`、`<6%`、`<10%` 是三个不同口径，不能合成一个成绩；
- transport 的 `20-40ns` 是每消息热路径契约，不是你的 benchmark。

---

## 9. 最终红线

- 项目代码不是个人开发成果。
- 设计目标不是当前实现。
- 文档性能不是个人实测。
- atomic 不等于无数据竞争。
- 双缓冲不等于任意慢读者安全。
- SCHED_FIFO 不等于硬实时。
- Reliable 不等于无阻塞。
- TransientLocal 不等于持久化。
- 共享内存零拷贝不等于端到端零拷贝。
- 减法推算不等于直接测量。
