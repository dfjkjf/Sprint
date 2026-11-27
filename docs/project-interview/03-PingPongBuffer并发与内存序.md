---
sort: 3
---

# P0-03：PingPongBuffer、并发与内存序

> 用途：准备“无锁队列、双缓冲、release/acquire、缓存行、假共享、慢读者、数据竞争、TSAN”等问题。
>
> 资料性质：项目源码分析，不是个人开发成果。文中指出的是**需要压力测试/TSAN 验证的并发边界**，不是已经实机复现的 bug。
>
> 阅读说明：代码块为突出重点的摘录，省略日志或参数时用 `...` 表示；完整语义以链接源码为准。

## 1. 一分钟结论

`PingPongBuffer<T>` 的目标是：**单写多读、只关心最新状态、允许丢中间版本**。

它用两个槽：

- 写端写非活跃槽；
- 用 `active_index` 的 release store 发布；
- 读端用 acquire load 获取活跃槽；
- 用 `seq` 判断是否有新数据；
- 槽和控制字段按 64 字节对齐，减少 false sharing。

但“双缓冲”不自动等于“任意慢读者都安全”。当前实现没有读者占用保护，连续两次 publish 可能覆盖读者正在访问的槽。这是本资料最重要的审查点。

推荐面试表达：

> 这个缓冲适合最新值语义，核心同步点是 active_index 的 release/acquire。seq 用来去重和判断更新，但 seq 与 idx 是两次原子读，不保证严格对应同一次写入。另外，双槽没有 reader 租约保护；如果读者复制或回调跨越两次 publish，写者可能复用读者正在读的槽。因此我会把适用范围限定为读者足够快或写者频率受控，并补 TSAN、慢读者和大对象测试，而不是直接宣称通用的无锁快照容器。

---

## 2. 源码摘录 A：写端发布

代码摘录：写端发布

```cpp
template <typename U>
void WriteImpl(U &&v)
{
  static_assert(std::is_copy_assignable_v<T> || std::is_move_assignable_v<T>,
                "T must support copy or move assignment");

  const uint32_t current =
      ctrl_.active_index.load(std::memory_order_relaxed);
  const uint32_t next = 1u - current;

  slots_[next].data = static_cast<U &&>(v);
  ctrl_.active_index.store(next, std::memory_order_release);
  ctrl_.seq.fetch_add(1u, std::memory_order_release);
}
```

同步关系：

```text
写者：写 slots_[next].data
  → active_index.store(next, release)
读者：active_index.load(acquire)
  → 读 slots_[idx].data
```

在正常切换语义下，release/acquire 保证读者看到该次发布的数据写入。

`seq.fetch_add(..., release)` 用于更新序号；`Sequence()`/`TryReadNewer()` 用 acquire 读取。

---

## 3. 源码摘录 B：三种读接口

代码摘录：读接口与拷贝

```cpp
uint64_t Sequence() const
{
  return ctrl_.seq.load(std::memory_order_acquire);
}

T Load() const
{
  const uint32_t idx =
      ctrl_.active_index.load(std::memory_order_acquire);
  return slots_[idx].data;
}

std::pair<T, uint64_t> LoadWithSeq() const
{
  const uint64_t s = ctrl_.seq.load(std::memory_order_acquire);
  const uint32_t idx =
      ctrl_.active_index.load(std::memory_order_acquire);
  return {slots_[idx].data, s};
}

template <typename F>
bool TryReadNewer(uint64_t &last_seq, F &&f) const
{
  const uint64_t s = ctrl_.seq.load(std::memory_order_acquire);
  if (s == last_seq) return false;

  const uint32_t idx =
      ctrl_.active_index.load(std::memory_order_acquire);
  f(slots_[idx].data);
  last_seq = s;
  return true;
}
```

接口区别：

| 接口 | 是否拷贝 | seq 语义 | 风险 |
|---|---|---|---|
| `Load()` | 返回副本 | 无 seq | 大对象复制期间可能被覆盖 |
| `LoadWithSeq()` | 返回副本 | seq 与 data 不保证同一次发布 | 同上 + 版本错配 |
| `Read()` | 回调内引用 | 无 seq | 回调期间槽可能被覆盖 |
| `TryReadNewer()` | 回调内引用 | 判断是否有更新 | 同上 + seq/idx 非原子快照 |

---

## 4. 源码摘录 C：缓存行布局

代码摘录：缓存行布局

```cpp
struct alignas(64) Slot
{
  T data{};
};

struct alignas(64) Control
{
  std::atomic<uint32_t> active_index{0};
  std::atomic<uint64_t> seq{0};
};

Slot slots_[2]{};
Control ctrl_{};
```

目的：

- 两个数据槽起始地址按缓存行对齐；
- 控制字段与数据槽隔离；
- 写者更新控制字段时，不至于让读者正在使用的数据缓存行失效。

边界：

- `alignas(64)` 只保证起始对齐；
- 如果 `T > 64B`，一个槽会跨多个缓存行；
- 它减少 false sharing，但不能证明性能，需要 perf/cache 测量；
- 过度对齐会增加内存占用，小对象场景要权衡。

---

## 5. 内存序面试题

### Q1：为什么写 data 后用 release，读 idx 用 acquire？

> release store 之前的数据写入，对 acquire load 读到该 store 的线程可见。这里 active_index 就是“新快照已准备好”的发布标志。

### Q2：为什么写端读 current 用 relaxed？

> 当前实现假设单写者，active_index 的当前值只有写者修改。写者不需要从其他线程同步额外数据，只需要计算另一个槽，因此 relaxed 足够。

### Q3：能不能把 release/acquire 全改成 relaxed？

> 不能。relaxed 只保证原子性和修改顺序，不建立跨线程的数据可见性同步。data 与 active_index 的发布关系会丢失。

### Q4：seq 与 idx 为什么不是同一版本？

> 它们是两个独立原子对象，读者分两次 load。两次 load 之间写者可能发布多次，因此可能读到旧 seq + 新 data，或新 seq + 当前 data。源码注释也明确说不保证严格对应。

### Q5：`TryReadNewer` 会不会漏掉“有新数据”？

> 它用 seq 判断并在成功回调后更新 last_seq。即使两次读之间 idx 回到原槽，seq 仍然变化，所以不会把这次变化误判为“无更新”。但它不保证 data 与 s 属于同一次 publish。

### Q6：无锁等于无等待吗？

> 不等于。无锁只表示某些线程失败时不会阻塞其他线程；单个线程仍可能重试或等待。当前实现甚至没有完整给出 lock-free/wait-free 进度保证，不能把“没有 mutex”直接等同于 lock-free 证明。

---

## 6. 最重要的审查点：慢读者可能被覆盖

当前代码没有“读者正在使用某个槽”的标记。可构造以下时序：

```text
初始 active_index = 0

1. 读者 load idx = 0
2. 读者开始复制/回调，读取 slots_[0]

3. 写者写 slots_[1]，active_index = 1
4. 写者再次读 active_index = 1
5. 写者写 slots_[0]                 ← 覆盖读者正在读的槽
6. 读者仍在读 slots_[0]
```

如果 `T` 是非平凡的较大对象，第 5 步与第 6 步可能构成数据竞争；读者也可能观察到撕裂/混合状态。

对接口的影响：

- `Load()`：返回副本的拷贝构造/赋值可能跨越 publish；
- `LoadWithSeq()`：同样；
- `Read()`：回调持有 `const T&`，回调期间槽可能被复用；
- `TryReadNewer()`：回调期间同样。

**严谨表述**：

> 这是从当前所有权协议推导出的潜在竞争窗口，是否在实际调度、对象大小和编译优化下复现，需要 TSAN 和压力测试。不能仅凭阅读代码就声称已经发生线上事故。

---

## 7. 当前测试能证明什么

测试代码：SPSC smoke test

现有用例：

1. `SequenceIncrements`：seq 递增；
2. `ReadProvidesLatestWithoutCopy`：基础读取；
3. `TryReadNewerWorks`：基础更新检测；
4. `SpscSmokeTest`：5000 次发布，reader 每 50μs 检查一次。

SPSC 最后只断言：

```cpp
EXPECT_GE(last_seen, 1);
EXPECT_LE(last_seen, 5000);
EXPECT_GT(buf.Sequence(), 0u);
```

这只能说明基本功能可用，不能证明：

- 多读者安全；
- 慢读者安全；
- 大对象复制安全；
- 高频连续 publish 安全；
- seq 回绕；
- 无数据竞争；
- 性能优于 mutex/SPSC ring。

### 7.1 数据边界

5000 次发布、reader 每 50μs 检查一次只是测试参数，不是吞吐或延迟结果；现有测试没有 benchmark，也没有 TSAN 结果。

---

## 8. 如果让你重新设计，怎么选

### 方案 A：保留双缓冲，增加读者租约

读者先标记正在使用某个槽，写者避免覆盖该槽。

- 优点：保留最新值语义和两个槽；
- 缺点：协议更复杂，写者可能需要等待/重试，失去完全无锁；
- 难点：读者如何安全地声明和释放租约，避免 ABA。

### 方案 B：seqlock

写者用奇偶序号标记“写中”，读者读前后 seq，不一致则重试。

- 优点：固定大小、无动态分配，适合小对象快照；
- 缺点：读者可能反复重试，C++ 中同时读写普通对象需要仔细处理内存模型，不能随意套用；
- 不适合长时间回调。

### 方案 C：有界 SPSC ring

只有一个生产者、一个消费者，写者不能覆盖未读槽。

- 优点：语义清晰，容易做正式的无锁证明和 TSAN 验证；
- 缺点：不是“只保留最新值”，需要处理满队列策略和容量。

### 方案 D：mutex / shared_mutex

- 优点：正确性最容易讲清楚；
- 缺点：阻塞、优先级反转和尾延迟；
- 适合非硬实时或竞争频率低的场景。

### 方案 E：不可变快照

例如原子 `shared_ptr<const T>` 或版本化对象。

- 优点：读者持有快照期间不会被覆盖；
- 缺点：分配/引用计数/旧对象回收成本。

**面试重点不是背方案，而是先说清楚需求**：单写还是多写、单读还是多读、能否丢数据、是否必须最新、对象多大、读者能否阻塞、实时 deadline 多严。

---

## 9. 高频面试问答

### Q1：为什么用双缓冲而不是单缓冲？

> 单缓冲下，写者更新时读者会直接读到半新半旧的数据。双缓冲让写者先写备用槽，再切换活跃槽，正常路径上读者读的是已发布完整的槽。

### Q2：双缓冲为什么能丢中间版本？

> 只有两个槽，写者反复切换时，读者没来得及消费的旧版本会被新版本替代。这正适合“只关心最新控制状态”的场景。

### Q3：为什么不直接 FIFO？

> FIFO 保留所有更新，慢消费者会积压，延迟越来越高。最新值语义下，处理旧命令可能没有意义，双缓冲主动丢中间版本，减少排队延迟。

### Q4：`active_index` 和 `seq` 为什么要分开？

> active_index 负责定位数据，seq 负责判断版本是否变化。分开写可以减少读端负担，但引入了两次原子读不一致的问题。

### Q5：false sharing 是什么？

> 两个线程写不同变量，但变量落在同一缓存行，导致缓存行在核间反复失效。对齐和 padding 用于降低这种伪共享，但不能替代实测。

### Q6：这个容器是 wait-free 吗？

> 不是。没有读者保护时甚至有正确性边界；即使只看进度，也没有给出统一的最坏操作步数证明。

### Q7：TSAN 能证明无锁算法正确吗？

> TSAN 能发现数据竞争和部分同步错误，但不能证明所有逻辑不变量、进度性和实时性。还需要模型测试、压力测试、故障注入和代码审查。

### Q8：如何写有效压力测试？

> 使用大对象、多读者、读者主动 sleep/长时间拷贝、生产者高速连续 publish、随机停顿，并在数据中放版本号和校验字段；分别跑普通构建和 TSAN。

### Q9：seq 回绕怎么办？

> uint64_t 回绕极慢，但协议仍应定义回绕语义；更关键的是 writer 与 reader 的序号必须同一空间，并考虑重启、重置和多生产者情况。

### Q10：HAL 里为什么仍然可以用它？

> HAL 的读者是串行 RT 线程，命令处理通常有明确节律，且只消费最新值。但如果 RT 线程被阻塞或上游频率异常，仍要验证槽覆盖边界，不能把“当前场景可用”推广成通用保证。

---

## 10. 建议补充的测试矩阵

| 维度 | 建议用例 |
|---|---|
| 对象大小 | 8B、64B、1KB、64KB |
| 读者数量 | 1、2、8 |
| 读者速度 | 快读、每 10μs/1ms/10ms 停顿 |
| 写者速度 | 固定频率、突发 10000 次 |
| 数据校验 | 版本号、魔数、payload 全量校验 |
| 工具 | GTest、TSAN、压力测试、perf |
| 生命周期 | 构造、重置、停止、重启 |
| 序号 | 连续、跳跃、接近回绕的模拟 |

---

## 11. 面试红线

- 不说“双缓冲天然线程安全”。
- 不说“atomic 用了就没有数据竞争”。
- 不说“无锁就是 wait-free”。
- 不把潜在竞争说成已复现 bug。
- 可以主动讲源码注释与形式化保证之间的差距，这比背概念更像工程能力。
