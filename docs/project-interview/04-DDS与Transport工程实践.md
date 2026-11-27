---
sort: 4
---

# P0-04：DDS 与 jiqiren_transport 工程实践

> 用途：准备“CycloneDDS C API、QoS、发现、Participant 生命周期、WaitSet、类型约束、可观测性、尾延迟、Domain 配置治理”等问题。
>
> 资料性质：项目学习摘录，不是个人开发业绩；未构建、未运行 benchmark。可以把项目机制与你的 Fast DDS 经验做对照，但不能把项目实现说成你的工作。
>
> 阅读说明：代码块为突出重点的摘录，省略日志或参数时用 `...` 表示；完整语义以链接源码为准。

## 1. 一分钟结论

`jiqiren_transport` 的价值在于把 DDS 工程问题落到了具体代码：

1. **控制面直连 CycloneDDS C API**，减少 rclcpp executor 层次；
2. **按 domain 池化 Participant**，weak_ptr 缓存 + shared_ptr 生命周期；
3. **Reader/Writer 直接建在 Participant 上**，减少实体层；
4. **编译期消息 trait**，不兼容类型在创建阶段直接报错；
5. **WaitSet 事件驱动接收**，数据到达后抽干 Reader 队列；
6. **默认关闭 metrics**，viewer 按需开启；
7. **Header + seq-gap + 对数直方图**，支持延迟、丢帧和 P50/P95/P99；
8. **Domain 200 统一常量**，治理历史上 0/200 混用导致的静默失联。

推荐面试表达：

> 我会把这个 transport 拆成资源层、类型层、QoS 层、收发层和观测层。资源层按 domain 池化 participant；类型层用 IDL 生成类型和 trait 提前拒绝不兼容消息；QoS 层把 reliable/history/durability 做成预设和覆盖；接收层用 WaitSet 驱动；观测层通过 Header 时间戳和 seq 计算端到端延迟与丢帧。同时我会主动讲 metrics 门控、直方图快照和 Header 注入条件这些边界。

---

## 2. 文档原话

来源：transport 可观测性文档

> “默认不计量（热路径近零开销），viewer 驱动按需开关——不观测时不付计数/时钟成本。”

> “DDS 控制路径走裸 libddsc，不经 rcl/rmw，ros2_tracing 在这里是盲的。”

来源：transport 可观测性文档（指标字段）

> “各阶段时间不是某一侧单独测到的，而是两端各自打时间戳、再拼起来。”

> “‘DDS 传输层’这段延迟是减法推出来的，不是直接测的。”

> “跨机 DDS 必须时钟同步（NTP / PTP）。”

来源：transport README（覆盖范围）

> “transport 不统一全栈通信。感知数据、录像、可视化桥接等 ROS2-native 路径走原生 rclcpp，不经本层——这是有意取舍。”

---

## 3. 架构分层与当前入口

| 层 | 职责 | 关键代码 |
|---|---|---|
| Config | domain、QoS、模式 | `ChannelConfig` / `DdsOptions` |
| Factory | 创建统一 Pub/Sub 接口 | `dds_factory.h` |
| Adapter | 桥接 libddsc 与统一接口、接 metrics | `dds_channel_adapter.h` |
| Backend | Participant 池化和生命周期 | `dds_backend.h` |
| Metrics | 热路径计数、后台快照 | `PubMeter` / `SubMeter` |

当前 README 推荐直接使用后端工厂：

```cpp
#include "jiqiren/transport/backend/dds_factory.h"

auto sub = jiqiren::transport::dds::MakeSubscriber<SensorData>(
    {"sensor/imu"}, [](const SensorData& d) { Process(d); }, cfg.dds);
auto pub = jiqiren::transport::dds::MakePublisher<SensorData>(
    {"sensor/imu"}, cfg.dds);
```

来源：transport README（类型约束）

**注意文档时效**：`architecture.md` 仍以 `Channel` 门面为主要视角，README 已写“直连后端工厂头，不经中间门面”。面试时以当前 README 和工厂代码为准。

---

## 4. 源码摘录 A：编译期消息约束

代码摘录：DDS 工厂入口

```cpp
template <class Msg>
std::unique_ptr<Publisher<Msg>> MakePublisher(
    TopicName topic, const DdsOptions &opts)
{
  if constexpr (IsDdsMessageV<Msg>) {
    return std::make_unique<DdsChannelPublisher<Msg>>(
        std::move(topic), opts);
  }

  throw std::runtime_error(
      std::string("dds::MakePublisher: Msg [") + typeid(Msg).name() +
      "] is not a jiqiren_msgs_dds idlc-generated type "
      "(IsDdsMessageV=false); ensure it is in jiqiren_msgs_dds/idl");
}
```

设计点：

- DDS typed 消息必须是 `jiqiren_msgs_dds` 的 IDL 生成 C 结构体；
- `std::string` 经 `RawMessage` 载体是例外；
- `if constexpr` 在编译期选择实现；
- 不兼容消息在创建时抛异常，错误信息带类型名；
- 统一 `Publisher<Msg>` 接口不代表任意消息都能跨后端复用。

面试延伸：

> 统一接口解决的是调用形态，不解决 wire 类型和序列化语义。LCM 需要 encode/decode，DDS 需要 IDL 类型和 descriptor，ROS2 需要 rosidl 消息。类型约束必须显式存在，否则问题会推迟到运行期序列化或发现阶段。

---

## 5. 源码摘录 B：Participant 按 domain 池化

代码摘录：Participant 池化

```cpp
static std::shared_ptr<DdsBackend> GetOrCreate(uint32_t domain_id)
{
  std::lock_guard<std::mutex> lock(instance_mutex_);

  auto it = instances_.find(domain_id);
  if (it != instances_.end()) {
    if (auto existing = it->second.lock()) {
      return existing;
    }
    instances_.erase(it);
  }

  auto backend = std::shared_ptr<DdsBackend>(new DdsBackend(domain_id));
  if (!backend->ok()) {
    return nullptr;
  }

  instances_[domain_id] = backend;
  return backend;
}

~DdsBackend()
{
  if (participant_ > 0) {
    dds_delete(participant_);
  }
}
```

设计点：

- 同一个 domain 共用一个 Participant；
- 缓存是 `weak_ptr`，不会永久持有 Participant；
- Adapter 用 `shared_ptr` 延长生命周期；
- 最后一个引用释放后删除 Participant；
- `GetOrCreate` 用 mutex 保护实例表，只发生在创建阶段，不在每条消息热路径。

生命周期要求：

> Subscriber 的接收线程必须先停止并 join，Reader 才能删除；Reader/Writer 必须先销毁，Participant 才能安全删除。

---

## 6. 源码摘录 C：QoS 预设

代码摘录：QoS 预设

| Profile | Reliability | History | Durability |
|---|---|---|---|
| `default` | Reliable | KeepLast(10) | Volatile |
| `reliable` | Reliable | KeepLast(10) | TransientLocal |
| `sensor_data` | BestEffort | KeepLast(1) | Volatile |

```cpp
if (profile == "sensor_data") {
  dds_qset_reliability(qos, DDS_RELIABILITY_BEST_EFFORT, DDS_INFINITY);
  dds_qset_history(qos, DDS_HISTORY_KEEP_LAST, 1);
  dds_qset_durability(qos, DDS_DURABILITY_VOLATILE);
} else if (profile == "reliable") {
  dds_qset_reliability(qos, DDS_RELIABILITY_RELIABLE, DDS_INFINITY);
  dds_qset_history(qos, DDS_HISTORY_KEEP_LAST, 10);
  dds_qset_durability(qos, DDS_DURABILITY_TRANSIENT_LOCAL);
} else {
  dds_qset_reliability(qos, DDS_RELIABILITY_RELIABLE, DDS_INFINITY);
  dds_qset_history(qos, DDS_HISTORY_KEEP_LAST, 10);
  dds_qset_durability(qos, DDS_DURABILITY_VOLATILE);
}
```

必须讲清的边界：

- **Reliable 不等于无阻塞**：慢 Reader 可能导致重传、缓存增长或写阻塞；
- **BestEffort 不等于一定丢**：只是不保证送达，适合可丢的最新值；
- **KeepLast(1)** 强调最新值，不等于端到端只处理一条；
- **TransientLocal 不是持久化**：writer 退出后历史通常不能永久保留；
- **RxO**：最终 Reader/Writer QoS 必须兼容，否则不匹配。

---

## 7. 源码摘录 D：Publish 热路径与 Header 注入

代码摘录：Publish 热路径

```cpp
if constexpr (kIsRawDdsCarrier<Msg>) {
  auto *sample = Trait::Alloc(msg);
  rc = dds_write(writer_, sample);
  Trait::Free(sample);
} else if (metrics::g_metrics_enabled.load(
               std::memory_order_relaxed)) {
  if constexpr (HasDdsHeaderV<Msg>) {
    Msg tmp = msg;
    if (tmp.header.time_pub == 0) {
      tmp.header.seq =
          seq_.fetch_add(1, std::memory_order_relaxed);
      tmp.header.time_pub =
          static_cast<std::uint64_t>(
              base_utils::time::SystemNanos());
      if (tmp.header.time_meas == 0) {
        tmp.header.time_meas = tmp.header.time_pub;
      }
    }
    rc = dds_write(writer_, &tmp);
    pub_meter_.OnPublish(...);
  } else {
    rc = dds_write(writer_, &msg);
    pub_meter_.OnPublish(...);
  }
} else {
  rc = dds_write(writer_, &msg);
}
```

优点：

- 观测关闭时直接写原消息，少一次 Header 注入和计时；
- typed C 结构体无需 wrapper；
- 栈上浅拷贝，不增加堆分配。

审查点：

1. `seq` 和 `time_pub` 的注入绑定在 `time_pub == 0`；
2. 调用方只填 `time_pub` 却不填 `seq`，seq 不会自动补；
3. metrics 开关改变 Header 行为；
4. 性能对比必须统一 metrics 开关和 Header 填充方式；
5. `dds_write` 失败时每条 ERROR 日志也可能影响高频路径。

---

## 8. 源码摘录 E：WaitSet 接收与 loan 归还

代码摘录：metrics 开关与 take 批量

```cpp
waitset_ = dds_create_waitset(backend_->participant());
if (waitset_ > 0) {
  dds_set_status_mask(reader_, DDS_DATA_AVAILABLE_STATUS);
  dds_waitset_attach(waitset_, reader_,
                     static_cast<dds_attach_t>(reader_));
}
running_.store(true);
recv_thread_ = std::thread(&DdsChannelSubscriber::ReceiveLoop, this);
```

接收循环：

```cpp
if (waitset_ > 0) {
  dds_attach_t triggered[1];
  dds_waitset_wait(waitset_, triggered, 1, kWaitTimeoutNs);
}
if (!running_.load()) break;
DrainQueue();
```

批量模式：

- metrics 开：每次 `dds_take` 1 条；
- metrics 关：每次批量 take 8 条；
- 每条有效样本分发回调；
- 回调完成后 `dds_return_loan`。

设计价值：

- 数据到达才唤醒，避免固定轮询引入 latency floor；
- 抽干队列提高吞吐；
- 直接借用 DDS loan 样本，回调期间不额外复制 typed 消息。

边界：

- 每个 Subscriber 一个接收线程，线程数随订阅数增长；
- 慢回调会阻塞该订阅者后续消息；
- 不能在回调中销毁本 Subscriber，否则析构会 join 自身；
- metrics 开关改变 take 批量，吞吐对比口径不同。

---

## 9. 源码摘录 F：析构顺序

代码摘录：析构顺序

```cpp
running_.store(false);
if (waitset_ > 0) {
  dds_waitset_set_trigger(waitset_, true);
}
if (recv_thread_.joinable()) {
  recv_thread_.join();
}
metrics::MetricsRegistry::Instance().UnregisterSubMeter(sub_meter_.get());
if (waitset_ > 0) dds_delete(waitset_);
if (reader_ > 0) dds_delete(reader_);
if (topic_handle_ > 0) dds_delete(topic_handle_);
```

这是很好的生命周期面试题：

1. 先置 `running_=false`；
2. 触发 WaitSet，唤醒阻塞线程；
3. join，保证不再 `dds_take`；
4. 注销 meter，避免 flush 线程访问已销毁对象；
5. 删除 WaitSet、Reader、Topic；
6. 最后释放 backend，可能触发 Participant 删除。

---

## 10. 可观测性：从时间戳到尾分位数

### 10.1 端到端延迟公式

```text
latency_ns = 订阅侧 SystemNanos() - header.time_pub
DDS 中间段 ≈ latency_ns - write_ns
```

注意：

- `write_ns` 是发布侧直接计时；
- `callback_ns` 是订阅侧直接计时；
- 中间段包含排队、网络、发现、Reader 队列和接收唤醒调度；
- 它是减法推算，不是直接测量；
- 跨机必须 NTP/PTP，否则时钟偏移会污染结果，甚至出现负值。

### 10.2 固定对数直方图

代码摘录：直方图桶

```cpp
inline constexpr std::uint64_t kLatencyBucketUpperNs[] = {
    1'000, 2'000, 4'000, 8'000,
    16'000, 32'000, 64'000, 128'000,
    256'000, 512'000, 1'000'000,
    2'000'000, 4'000'000, 8'000'000,
    16'000'000, 32'000'000, 64'000'000,
    128'000'000, UINT64_MAX,
};
```

优点：

- 固定约 20 个桶；
- 覆盖 1μs 到 128ms；
- 无动态分配；
- 分位数从桶估算，返回桶上界；
- 比保存每个样本更省内存。

代价：

- 分位数有桶粒度误差；
- 尾桶 `UINT64_MAX` 不能提供精确上界；
- 高频线性扫桶有固定比较成本。

### 10.3 seq-gap 丢帧

代码摘录：seq-gap

```cpp
if (prev_seq_.has_value() && *seq > *prev_seq_ + 1) {
  const std::uint64_t gap = *seq - *prev_seq_ - 1;
  drop_count_.fetch_add(gap, std::memory_order_relaxed);
  drop_total_.fetch_add(gap, std::memory_order_relaxed);
}
prev_seq_ = *seq;
```

适用前提：

- 同一消息流 seq 单调递增；
- 多 publisher 时 seq 可能不连续，不能直接当作丢帧；
- 乱序、重启、回绕要单独定义；
- ROS2 MultiThreadedExecutor 下状态追踪是 best-effort。

### 10.4 SnapshotAndReset 的并发窗口

代码摘录：SnapshotAndReset

当前流程：

1. exchange 普通窗口计数；
2. 多次 load 直方图桶并计算 total；
3. 计算 P50/P95/P99；
4. store 清零所有桶。

潜在窗口：

- total 与分位数读取之间到达新样本，可能使 total 与桶读数不一致；
- 新样本在分位数统计后、清零前到达，可能随桶一起被清零；
- `latency_ns_sum` 与直方图不属于同一个原子快照。

这适合作为“并发快照”面试题。改进方向可以讨论双缓冲直方图、每桶 exchange、版本号快照或短暂停写，但都要权衡热路径成本。

### 10.5 数据口径补充

- `20-40ns` 是文档写的性能契约：每消息热路径 ≤3 个 relaxed atomic + 1 次 steady_clock，不是 benchmark 结果。
- “近零开销”是定性描述：gate 关闭时只多一次 atomic load；没有绝对耗时。
- 文档定义 P50/P95/P99，但没有给出具体测试结果；直方图覆盖 1μs~128ms，分位数取桶上界，有粒度误差。
- 1s flush、建议 100~500ms 刷新周期是配置建议，不是延迟数据。
- 目前没有 P99、CPU、内存占用的原始测量输出；面试不能说“我测到 20-40ns”。

---

## 11. Domain 200：配置治理案例

代码摘录：Domain 常量

```cpp
inline constexpr uint32_t kDdsDomainId = 200;
```

注释记录历史问题：

- task_manager 默认 domain 0；
- gateway 默认 domain 200；
- 必须靠 YAML 显式配置才能通信；
- 不同包默认值不一致会导致静默失联；
- 后来统一引用常量，不让各包写裸值。

面试讲法：

> 这类问题不是 DDS 协议本身难，而是配置来源不统一。发现阶段“没匹配上”可能没有任何业务异常，只是 topic 不通。治理方式是建立单一事实源、启动日志打印有效 domain/QoS、增加发现自检和端到端心跳，而不是只靠人记配置。

---

## 12. CycloneDDS + iceoryx 配置

配置摘录：CycloneDDS XML

```xml
<PubSubMessageExchange type="iox"
                       library="psmx_iox"
                       priority="0"
                       config="SERVICE_NAME=CycloneDDS-iox-psmx;LOG_LEVEL=warn;KEYED_TOPICS=true" />
```

文档注释：

- 同 SoC 走 iceoryx；
- 跨 SoC 回退 UDP 多播；
- 仅支持 iceoryx classic；
- 使用前必须启动 `iox-roudi`。

不能混淆：

- `kShm` 只是 transport 枚举，没有 adapter；
- ROS2 loaned-message 是另一条共享内存路径；
- CycloneDDS PSMX 配置存在，不等于所有消息都自动零拷贝。

---

## 13. 高频面试问答

### Q1：为什么控制面直连 libddsc？

> 可以减少 rclcpp executor 的线程模型和调度层次，让等待、回调和生命周期更可控。但代价是要自己管理实体、QoS、接收线程、错误和 loan 归还。

### Q2：Participant 为什么按 domain 池化？

> 同 domain 的实体需要共享发现和传输资源。池化减少 Participant 数量，简化匹配；weak_ptr 缓存避免永久占用，shared_ptr 保证使用期间资源存活。

### Q3：Reader/Writer 为什么直接建在 Participant 上？

> libddsc 支持这种创建方式，可以减少 DDS Publisher/Subscriber 中间实体和对应的生命周期层级。逻辑抽象仍由统一接口提供。

### Q4：Reliable 一定会带来尾延迟吗？

> 不一定，但慢订阅者、网络抖动或队列压力下，可靠重传和背压可能增加 write 延迟。需要观察 write_ns、Reader 队列、丢包和 P99，不能只看平均吞吐。

### Q5：BestEffort 适合什么？

> 高频、可丢、最新值语义的数据，例如传感器流。控制命令是否可用要看安全语义和上层冗余，不能一律用 BestEffort。

### Q6：TransientLocal 和 Persistent 有什么区别？

> TransientLocal 由 writer 在本地保留历史，主要服务晚加入 Reader；writer 退出后通常不保证恢复。Persistent 才涉及持久存储语义。

### Q7：QoS 不匹配为什么很难查？

> 业务代码可能编译运行都正常，但实体就是不匹配。需要打印最终 QoS、检查 RxO、domain、topic、类型名和发现状态。

### Q8：WaitSet 相比轮询好在哪里？

> 数据到达才唤醒，减少空转和固定轮询造成的 latency floor。但仍需处理 trigger、超时、队列抽干和慢回调。

### Q9：为什么不能回调里销毁 Subscriber？

> 接收线程执行回调，析构会 join 当前线程，可能触发 std::terminate。销毁应通过事件投递到其他线程。

### Q10：`dds_return_loan` 为什么重要？

> Reader take 返回的样本可能来自内部缓存。回调完成后必须归还，否则样本无法回收，可能造成缓存压力或内存增长。回调里也不能跨生命周期保存裸指针。

### Q11：为什么默认关闭 metrics？

> 时间戳、计数、直方图和批量策略都有成本。默认关可以保持热路径简单，viewer 需要时再开启。但开启后性能口径会变化，要单独测量。

### Q12：P99 比平均值重要在哪里？

> 平均值会被大量正常样本稀释，尾延迟才影响 deadline、控制稳定性和用户体验。机器人控制面尤其要看 P99/P99.9 和超时比例。

### Q13：跨机延迟怎么测才可信？

> 使用 NTP/PTP 同步墙上时钟，明确时间戳位置，记录时钟偏移和同步质量；同机优先用 steady/monotonic 时钟测局部耗时。

### Q14：从 Fast DDS 经验迁移到 CycloneDDS，哪些能复用？

> 可复用的是 Participant、DataWriter/DataReader、QoS RxO、发现、History/ResourceLimits、可靠重传、deadline/latency 分析、抓包和压力测试方法。不能直接复用具体 API、配置项和默认行为，必须查版本差异。

### Q15：这个项目目前缺哪些 DDS 验证？

> 现有 roundtrip 只覆盖 std::string 单条和三条顺序。还缺 QoS 不匹配、大消息、慢订阅者背压、BestEffort 丢包、晚加入、TransientLocal、发现恢复、析构压力和 iceoryx 真零拷贝验证。

---

## 14. 文档与代码差异

| 主题 | 文档口径 | 当前事实/安全说法 |
|---|---|---|
| 后端切换 | 改 mode 一行 | 还需消息类型兼容；README 已推荐工厂直连 |
| Channel 门面 | 架构文档以 Channel 为中心 | 当前工厂头是明确入口，旧评估有历史时效 |
| kShm | 枚举存在 | 无 adapter，不能说已实现通用 SHM 后端 |
| ROS2 Header | 文档曾笼统说自动补 | ROS2 pub 不自动注入，依赖发送方 |
| 可观测性 | 字段表偏 avg | 当前已有 P50/P95/P99、callback_max、latency_max |
| 性能保证 | 文档有近零/20-40ns 等描述 | 属于设计契约，不是你的实测 |
| iceoryx | XML 配置存在 | 仍需 RouDi、兼容版本和实际样本路径验证 |

---

## 15. 可自己做的实验

1. **QoS 兼容实验**：Reader/Writer 分别使用兼容和不兼容的 reliability/durability，记录匹配结果。
2. **背压实验**：Reliable + KeepLast，消费者降速，观察 `dds_write`、P99、缓存和恢复。
3. **BestEffort 实验**：提高发送频率或限制消费者，记录 seq-gap 和到达分布。
4. **WaitSet 实验**：对比轮询与事件驱动的 idle CPU、唤醒延迟和 P99。
5. **晚加入实验**：对比 Volatile 与 TransientLocal 的历史接收行为。
6. **metrics A/B**：保持消息和 QoS 一致，只切换 metrics，比较 write/take 批量与尾延迟。
7. **生命周期实验**：反复创建/销毁 Subscriber，验证无 hang、无 use-after-free、无线程泄漏。

每个实验都记录：DDS 版本、网络/同机、消息大小、QoS、样本数、P50/P95/P99、CPU、丢帧和时钟同步状态。

---

## 16. 面试红线

- 不把 CycloneDDS 项目说成个人开发。
- 不把“直连 libddsc”说成自动更快，必须有 A/B 数据。
- 不把 TransientLocal 说成持久化。
- 不把 Reliable 说成无阻塞、无丢包。
- 不把 `kShm` 枚举说成已实现。
- 不把 metrics 文档中的纳秒开销说成你的实测。
- 可以重点讲类型约束、QoS 取舍、资源生命周期、观测盲区和验证方案。
