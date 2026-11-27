---
sort: 2
---

# P0-02：Linux 实时性与 HAL SPI 链路

> 用途：准备“Linux 实时线程、优先级反转、绑核、事件驱动、SPI 控制链路、延迟分解、故障安全”等问题。
>
> 资料性质：项目学习摘录，不是个人开发业绩；未构建、未实机验证。文档中的 1kHz、优先级 95、820μs 等描述不能直接当作你的实测结论。
>
> 阅读说明：代码块为突出重点的摘录，省略日志或参数时用 `...` 表示；完整语义以链接源码为准。

## 1. 一分钟结论

这个项目适合讲一条完整的实时链路：

```text
LCM 命令回调（普通线程）
  → 坐标变换
  → PingPongBuffer 发布最新命令
  → CAS 合并唤醒
  → RtThreadExecutor（SCHED_FIFO + 绑核）
  → 取最新命令
  → SPI 全双工 Exchange
  → 解析状态并逆变换
  → LCM 发布状态
```

但面试时必须说清楚：

- **代码当前是事件驱动**：有命令才触发 SPI，不是固定 1ms 轮询。
- **配置了实时线程不等于硬实时**：`std::function`、mutex、条件变量、动态分配和日志仍可能带来阻塞或抖动。
- **实时性要靠测量证明**：`cyclictest`、`perf sched`、ftrace、P99、WCET 比“我设了 SCHED_FIFO”更有说服力。
- **故障安全不是一句 try-catch**：项目区分多源锁存、连续失败阈值、业务状态机和恢复滞回。

---

## 2. 文档原话与源码事实的差异

> “HAL 的核心实时线程以 1kHz（1ms 周期）运行，使用 Linux SCHED_FIFO 实时调度。”

> “HAL不做绑核是因为本身资源消耗极少，绑核之后，资源是极大的浪费。”

源码事实：SPI 插件头文件

> “事件驱动：每次上游指令触发一次 SPI 交换后立即发送状态。”

> “数据流（单帧完整链路，事件驱动，无定时轮询）。”

源码事实：调度配置

- 默认调度字符串是 `SCHED_FIFO:80`；
- 支持 `FIFO/SCHED_FIFO`、`RR/SCHED_RR`；
- 无效配置会退化为 `SCHED_OTHER:0`。

源码事实：绑核与失败降级

- 默认绑到 CPU 6；
- 可由 `thread_cfg_.cpus` 覆盖；
- 实时配置失败只告警，继续 best-effort 运行。

**面试安全说法**：

> 文档描述的是目标控制周期和早期架构，当前 SPI 实现是命令事件驱动，没有固定 1ms 定时轮询；同时代码确实配置了绑核，默认 CPU 6、SCHED_FIFO:80。因此我会以当前代码为准，把文档差异作为配置治理和文档同步问题来讲。

---

## 3. 源码摘录 A：实时线程配置

代码摘录：RtThreadConfig

```cpp
struct RtThreadConfig
{
  std::string name;
  int cpu_core{-1};
  std::vector<int> cpu_cores;
  std::string sched_str;
};

explicit RtThreadExecutor(RtThreadConfig config)
  : config_(std::move(config)), stopping_(false), config_ok_(true)
{
  auto promise = std::make_shared<std::promise<void>>();
  config_ready_ = promise->get_future();
  thread_ = std::thread([this, promise] {
    ApplyConfig();
    promise->set_value();
    Run();
  });
}
```

配置应用：

```cpp
if (!config_.name.empty()) {
  auto r = ThreadUtils::SetCurrentThreadName(config_.name);
  if (!r.IsOk()) RecordError(r.Error());
}

if (!config_.cpu_cores.empty()) {
  auto r = ThreadUtils::SetCurrentThreadAffinity(config_.cpu_cores);
  if (!r.IsOk()) RecordError(r.Error());
} else if (config_.cpu_core >= 0) {
  auto r = ThreadUtils::SetCurrentThreadAffinity(config_.cpu_core);
  if (!r.IsOk()) RecordError(r.Error());
}

if (!config_.sched_str.empty()) {
  auto r = ThreadUtils::SetCurrentThreadSchedPolicy(config_.sched_str);
  if (!r.IsOk()) RecordError(r.Error());
}
```

要点：

- 配置必须在线程内应用，因为调度策略和亲和性属于线程属性。
- 配置失败通过 `ConfigOk()`/`ConfigError()` 暴露。
- SPI 插件选择失败后继续运行，这在可用性和实时保证之间做了明确取舍。

---

## 4. 源码摘录 B：这个“实时执行器”并不硬实时

代码摘录：Post 入队

```cpp
void Post(std::function<void()> task) override
{
  {
    std::lock_guard<std::mutex> lock(mutex_);
    if (stopping_) return;
    queue_.push(std::move(task));
  }
  cv_.notify_one();
}
```

任务循环：

```cpp
while (true) {
  std::function<void()> task;
  {
    std::unique_lock<std::mutex> lock(mutex_);
    cv_.wait(lock, [this] { return stopping_ || !queue_.empty(); });
    if (stopping_ && queue_.empty()) break;
    task = std::move(queue_.front());
    queue_.pop();
  }

  try {
    task();
  }
  catch (const std::exception &e) {
    LOG_ERROR(...);
  }
}
```

可审查点：

- `std::function` 可能涉及类型擦除和动态分配；
- `std::queue` 无界，压力下可能增长；
- mutex 可能阻塞，普通 mutex 还存在优先级反转风险；
- `condition_variable` 唤醒和调度本身有抖动；
- 异常路径中的日志、I/O 不应出现在硬实时任务中。

因此更准确的定义是：

> 这是一个“支持实时调度配置的单线程任务执行器”，不是经过 WCET 证明的硬实时执行器。

---

## 5. 源码摘录 C：HAL 的线程边界与事件驱动链路

代码摘录：HAL 事件驱动数据流

```text
LCM 网络收到 joint_cmd
  ↓
订阅回调 → OnCommand()
  ↓ 坐标变换（控制器坐标 → 硬件坐标）
  ↓ cmd_buffer_.Publish() 写入 PingPongBuffer
  ↓ rt_executor_->Post() 唤醒 RT 线程
─── 非实时 / 实时线程边界 ───
RtThreadExecutor RT 线程 → DrainCommands()
  ↓ cmd_buffer_.TryReadNewer() 读最新指令
  ↓ ProcessCommand()
  ↓ FillMasterCommand()
  ↓ master.spi_master->Exchange()
  ↓ 解析接收帧 → joint_state
  ↓ 坐标逆变换
  ↓ aggregate_state_
  ↓ state_pub_->Publish()
LCM 网络发出 joint_state
```

设计含义：

- 回调线程只做变换、发布最新值、唤醒；
- SPI 和状态发送集中在 RT 线程；
- 中间命令可以丢，控制面只消费最新值；
- 事件驱动降低空转，但上游停止发命令时也不会自动发现“命令丢失”。

---

## 6. 源码摘录 D：CAS 合并唤醒

代码摘录：CAS 合并唤醒

```cpp
if (spi_safety_.IsOutputLocked()) {
  LOG_WARN_T(1000, "Drop command due to safety lockout ...");
  return;
}

const std::size_t slot =
    send_time_cache_head_.fetch_add(1, std::memory_order_relaxed) %
    kSendTimeCacheSize;

send_time_cache_[slot].send_ns.store(now_ns, std::memory_order_relaxed);
send_time_cache_[slot].seq.store(
    transformed_cmd.header.seq, std::memory_order_release);

cmd_buffer_.Publish(std::move(transformed_cmd));

bool expected = false;
if (command_task_pending_.compare_exchange_strong(
        expected, true, std::memory_order_acq_rel)) {
  rt_executor_->Post([this] { DrainCommands(); });
}
```

解释：

- `command_task_pending_` 从 `false → true` 成功的线程负责 Post；
- 其他命令只更新最新缓冲，不重复 Post；
- RT 线程一次 Drain 可以处理最新值；
- 安全锁存时在入口直接丢命令。

---

## 7. 源码摘录 E：清 pending 前的二次检查

代码摘录：清 pending 前的二次检查

```cpp
if (!handled) {
  command_task_pending_.store(false, std::memory_order_release);
  const uint64_t before_raced_seq = last_command_seq_;
  if (!cmd_buffer_.TryReadNewer(
          last_command_seq_,
          [&](const auto &latest_cmd) {
            handled = true;
            ProcessCommand(latest_cmd);
          })) {
    return;
  }
}
```

为什么需要二次检查？

```text
RT: 读到无新命令
RT: pending = false
PRODUCER: Publish 新命令，看到 pending=false，Post 新任务   ← 正常
```

但如果不检查就返回，另一种时序可能出现：

```text
PRODUCER: Publish 新命令
RT: 读到无新命令
RT: pending = false
PRODUCER: 看到 pending=true，不 Post
RT: 直接返回                                       ← 命令无人处理
```

二次检查缩小了这个竞态窗口。面试时不要只说“用了 atomic”，要能画出竞争时序。

---

## 8. 源码摘录 F：用 reply_seq 关联真实往返

代码摘录：发送时间缓存

```cpp
// 当前 ProcessCommand 处理的 cmd.header.seq 未必等于本帧 Exchange
// 收回的 reply_seq（SPI 多周期滞后），不能用 cmd.header.seq 查表。
static constexpr std::size_t kSendTimeCacheSize = 10;

struct SendTimeCacheSlot
{
  std::atomic<int64_t> seq{0};
  std::atomic<int64_t> send_ns{0};
};
```

查表：

```cpp
for (std::size_t i = 0; i < kSendTimeCacheSize; ++i) {
  if (send_time_cache_[i].seq.load(std::memory_order_acquire) == reply_seq) {
    return send_time_cache_[i].send_ns.load(std::memory_order_relaxed);
  }
}
return 0;
```

内存序解释：

- 写端先 relaxed 写 `send_ns`，再 release 写 `seq`；
- 读端 acquire 读到匹配 `seq`，保证对应 `send_ns` 已可见；
- cache miss 就跳过该帧统计，不阻断 SPI。

这比“用当前命令时间减一下”更准确，因为下位机回复的可能是前几轮命令。

---

## 9. 源码摘录 G：延迟分解

代码摘录：四段延迟

```cpp
const int64_t round_trip_us = (t_send_done - t_cmd_send) / 1000;
const int64_t dispatch_lag_us = (t_dispatch - t_cmd_send) / 1000;
const int64_t spi_us = (t_spi_done - t_dispatch) / 1000;
const int64_t send_us = (t_send_done - t_spi_done) / 1000;
```

```text
t_cmd_send        t_dispatch          t_spi_done        t_send_done
   │                  │                   │                 │
   └─ dispatch_lag ───┴─ SPI ──────────────┴─ LCM send ──────┘
   └──────────────── round_trip ────────────────────────────┘
```

诊断价值：

- dispatch lag 高：RT 线程没及时运行，可能是优先级、绑核、争用或唤醒；
- SPI 高：驱动、ioctl、总线或 codec 处理；
- send 高：序列化、LCM/transport、锁竞争；
- round-trip 高但各段都正常：检查时间关联、cache miss、时钟和统计口径。

当前限制：

- 每 500 帧只输出 avg/min/max，没有 P95/P99；
- 发送时间缓存只有 10 帧；
- cache miss 时每帧 `LOG_ERROR`，在 RT 路径上可能制造额外抖动；
- 源码注释中的“约 820μs”不是你的个人实测。

### 9.1 数据口径补充

| 数据 | 口径 |
|---|---|
| dispatch 180μs / SPI 610μs / send 30μs / total 820μs | HAL 运维文档自称在 preempt_rt、SCHED_FIFO:95、30MHz SPI、800B 帧、双 master 串行条件下实测；不是你的复现结果 |
| 12 / 430 / 35 / 477μs | 文档中的示例日志，不代表固定性能 |
| ≈427μs | 800B × 2 / 30MHz × 8 的理论下限，不含驱动、调度和协议开销 |
| 400 / 900 / 100 / 1300μs | 告警阈值，不是正常值；1300 约等于 820 的 1.5 倍 |
| 500 帧 ≈ 1s @500Hz | 统计窗口；不要拿单次 max 当 P99 |

口径冲突：

- 文档写 `SCHED_FIFO:95`，当前源码默认 `80`；
- 文档写“不绑核”，当前 SPI 默认绑 CPU 6；
- 文档写 1kHz，当前代码是事件驱动，不是固定周期轮询。

面试只说：“项目文档在特定条件下给出约 820μs 的参考值，我没有复现实验。”不要说“我测出 820μs”。

---

## 10. 源码摘录 H：连续 SPI 失败与 FATAL 锁存

代码摘录：连续失败与 FATAL

```cpp
++master.exchange_failure_count;
++master.consecutive_exchange_failure_count;

for (auto &joint_state : master.last_state.joints) {
  joint_state.status_word = 0;
  joint_state.err_code = -1;
}

constexpr int kExchangeFailThreshold = 5;
if (master.consecutive_exchange_failure_count >=
    kExchangeFailThreshold) {
  TriggerInternalFault(safety_, fault_reporter_,
                       "SPI_BUS_CONSECUTIVE_FAILURE", 0);
}
```

设计点：

- 偶发失败保留上一帧数值，但显式标记错误，避免被当作正常新状态；
- 连续 5 次失败才升级为严重故障；
- 成功一次会清零连续失败计数；
- 事件驱动没有周期节拍，因此不检测“长时间没有命令”，只检测 Exchange 失败。

---

## 11. 源码摘录 I：多源安全锁存

代码摘录：多源安全锁存

```cpp
enum Source : uint8_t
{
  kInternal = 1 << 0,
  kExternal = 1 << 1,
  kFastCommand = 1 << 2,
};

void Lockout(uint8_t source)
{
  source_mask_.fetch_or(source, std::memory_order_relaxed);
}

void Recover(uint8_t source)
{
  source_mask_.fetch_and(
      static_cast<uint8_t>(~source), std::memory_order_relaxed);
}
```

关键语义：

- 任一故障源锁定就保持锁存；
- 一个源恢复不能清除其他源；
- 只有所有源都恢复才解锁；
- 通用状态与具体保护动作解耦：抱闸、断电、停发由插件决定。

业务状态机：

- `Normal`：一般透传，但阻止安全模组绕过标准流程直接标零；
- `Exception`：白名单安全模组强制失能；
- `Zeroing`：安全模组进入预定标零序列；
- `IsOutputLocked()`：通用锁存、Exception、Zeroing 任一为真都锁输出。

恢复滞回：

- 系统 Fatal/Error 同时锁 `kExternal | kFastCommand`；
- 连续健康帧达到阈值才恢复；
- 故障期间不重复刷 ERROR，恢复过程有节流日志。

---

## 12. 高频面试问答

### Q1：SCHED_FIFO 能保证实时吗？

> 不能单独保证。它提高调度优先级，但仍受内核配置、驱动、锁、页错误、CPU 亲和性、IRQ/线程化和最坏执行时间影响。需要 cyclictest/perf/ftrace 与业务 WCET 共同验证。

### Q2：SCHED_FIFO 和 SCHED_RR 有什么区别？

> FIFO 在同等优先级下持续运行直到阻塞或主动让出；RR 按时间片轮转。实时任务通常更关注确定性和优先级预算，而不是吞吐。

### Q3：为什么绑核？

> 减少迁移、提高 cache 亲和性、隔离关键线程与噪声任务。但绑核过死会降低弹性、浪费大小核资源，必须结合 CPU 拓扑和实测。

### Q4：优先级反转是什么？

> 高优先级任务等待低优先级任务持有的锁，而中优先级任务持续抢占低优先级任务，导致高优先级任务被间接阻塞。普通 mutex 没有优先级继承；实时路径应尽量避免锁，或使用合适协议并验证内核支持。

### Q5：`mlockall` 解决了什么？

> 减少运行期缺页。它不能消除所有分配和延迟。hal_driver 使用 `MCL_CURRENT | MCL_FUTURE`；camera 只使用 `MCL_CURRENT`，注释说明 MCL_FUTURE 可能触发热路径新分配和 RLIMIT_MEMLOCK 问题。两种策略要结合分配模式讨论。

### Q6：为什么事件驱动而不是 1kHz 轮询？

> 事件驱动能减少空转、在命令到达时及时处理。代价是上游停发时没有节拍，无法自然检测命令超时；需要额外 watchdog 或链路监测。

### Q7：PingPongBuffer 在这里为什么合理？

> 控制命令通常只关心最新值，中间帧可以丢。双缓冲避免把每条命令排队，降低延迟。但读者必须足够快，且慢读者竞争边界需要单独验证。

### Q8：CAS pending 标志解决什么？

> 合并唤醒。多条命令在 RT 忙碌期间到达时，只 Post 一个 Drain 任务，由它消费最新命令，避免任务队列膨胀。

### Q9：为什么不能只用当前 cmd.seq 算延迟？

> SPI 回复可能滞后多个周期，回复帧携带的 reply_seq 才对应实际被下位机处理的命令。必须用 reply_seq 查发送时间缓存。

### Q10：avg/min/max 为什么不够？

> 平均值掩盖尾部，max 又容易被极端值主导。实时系统更关心 P95/P99/P99.9、超 deadline 比例、连续超时和 WCET。

### Q11：连续 5 次失败的阈值怎么定？

> 要结合总线周期、故障检测时延、安全风险和误报成本。它不是通用常数，应通过故障注入和需求分析确定，并区分偶发错误与持续断链。

### Q12：多源锁存比单个 bool 好在哪里？

> 不同故障源独立恢复，可避免一个模块的恢复误清其他模块仍在发生的故障。位掩码 + atomic 让 RT 线程和故障回调共享状态。

---

## 13. 实时性验证清单

### 系统级

- 内核是否启用 PREEMPT_RT；
- `SCHED_FIFO` 权限、`RLIMIT_RTPRIO`、`RLIMIT_MEMLOCK`；
- CPU 拓扑、大小核、隔离核、IRQ 亲和性；
- 温控、降频、其他进程和容器争用。

### 调度级

- `cyclictest`：比较配置前后延迟分布；
- `perf sched`：看运行/等待/迁移；
- ftrace：看 irq、softirq、驱动和锁事件；
- `chrt`、`taskset` 核对线程最终状态。

### 业务级

- dispatch lag、SPI、send 分段；
- P50/P95/P99/P99.9 和 deadline miss；
- WCET 与执行频率；
- cache miss、丢帧、连续失败次数；
- 冷启动、热稳态、压力负载三种场景。

---

## 14. 文档与代码差异表

| 项目 | 文档描述 | 当前源码 |
|---|---|---|
| 调度方式 | 1kHz / 1ms 周期 | 命令事件驱动，无定时轮询 |
| 绑核 | 明确说不绑核 | 默认绑 CPU 6，可配置 |
| 默认优先级 | 图中写 95 | 默认 `SCHED_FIFO:80` |
| 实时配置失败 | 未强调 | 告警后继续 best-effort |
| 延迟统计 | 偏概念 | reply_seq 关联 + 四段计时 |
| 分位数 | 不明确 | 当前 HAL 只有 avg/min/max |
| 安全 | 概念描述 | 多源锁存 + 业务状态机 + 恢复滞回 |

---

## 15. 面试红线

- 不说“我的系统是硬实时”，除非有完整证据。
- 不把 1kHz、95 优先级、820μs 写成个人配置或实测。
- 不把“事件驱动”说成“天然能发现命令丢失”。
- 不把 `ConfigOk()` 失败后继续运行说成“实时保障完善”。
- 可以重点讲：线程边界、pending 竞态、reply_seq 关联、延迟分段、多源安全和验证方案。
