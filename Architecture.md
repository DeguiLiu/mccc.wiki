# 架构设计

## 整体架构

MCCC (Message-Centric Component Communication) 是一个基于 **Lock-free MPSC Ring Buffer** 的高性能消息总线，专为安全关键嵌入式系统设计。核心数据流为：多个生产者通过 CAS 原子操作竞争槽位写入消息，经优先级准入控制过滤后进入固定容量的环形缓冲区，由单个消费者批量处理并分发到订阅回调。

```
多生产者 (Lock-free CAS)
    |
    v
准入控制 (HIGH 99% / MEDIUM 80% / LOW 60%)
    |
    v
Ring Buffer (128K slots, Envelope 内嵌, Cache-line 对齐)
    |
    v
单消费者 (Batch 1024, 批量更新 consumer_pos_ + stats)
    |
    v
回调分发 (shared_mutex 读锁 / BARE_METAL 无锁 / ProcessBatchWith 编译期分发)
```

架构关键约束：

- **零堆分配热路径**：MessageEnvelope 直接内嵌在 RingBufferNode 中，回调使用 FixedFunction (SBO 内联存储)，订阅表使用 FixedVector
- **单消费者假设**：consumer_pos_ 仅由 ProcessBatch 线程更新，使用 relaxed ordering，无 CAS 开销
- **编译期可裁剪**：通过宏控制队列深度、缓存行对齐、单生产者/单核模式，适配从 Cortex-M MCU 到 x86 服务器的全平台

---

## Lock-free Ring Buffer 原理

Ring Buffer 是 MCCC 的核心数据结构。每个槽位包含一个原子序列号 `sequence` 和一个内嵌的 `MessageEnvelope`，通过序列号协议实现生产者与消费者的无锁同步。

### 槽位结构

```cpp
struct MCCC_ALIGN_CACHELINE RingBufferNode {
    std::atomic<uint32_t> sequence{0U};          // 序列号，用于同步
    MessageEnvelope<PayloadVariant> envelope;     // 消息载荷，直接内嵌
};
```

初始化时，所有槽位的 `sequence` 被设为其索引值：`ring_buffer_[i].sequence = i`。

### 序列号协议

**生产者写入流程** (MPSC 模式)：

1. `load prod_pos` (relaxed) -- 读取当前生产者游标
2. 计算槽位索引：`node = ring_buffer_[prod_pos & BUFFER_MASK]`
3. `load node.sequence` (acquire) -- 读取槽位序列号
4. 检查 `seq == prod_pos`：若相等，说明槽位空闲可写入；若不等，说明槽位被占用或已满，丢弃消息
5. `CAS prod_pos -> prod_pos + 1` (acq_rel) -- 原子竞争槽位所有权
6. 写入 envelope（header + payload move）
7. `store node.sequence = prod_pos + 1` (release) -- 标记槽位为"已写入，可消费"

**消费者读取流程**：

1. `load cons_pos` (relaxed) -- 读取当前消费者游标
2. 计算槽位索引：`node = ring_buffer_[cons_pos & BUFFER_MASK]`
3. `load node.sequence` (acquire) -- 读取槽位序列号
4. 检查 `seq == cons_pos + 1`：若相等，说明生产者已写入完毕，可安全读取
5. 读取 envelope，分发到回调
6. `store node.sequence = cons_pos + BUFFER_SIZE` (release) -- 标记槽位为"空闲"，可被下一轮生产者使用
7. `cons_pos++`

### 关键设计要点

| 设计 | 说明 |
|------|------|
| **Sequence 同步** | 每个槽位独立的序列号替代全局锁，生产者写入后 `seq = pos + 1`，消费者回收后 `seq = pos + SIZE` |
| **CAS 原子竞争** | MPSC 模式下多个生产者通过 `compare_exchange_weak` 竞争 `producer_pos_`，失败者重试或丢弃 |
| **Envelope 内嵌** | `MessageEnvelope<PayloadVariant>` 是值类型，直接嵌入 RingBufferNode，无 shared_ptr/堆分配 |
| **Cache-line 对齐** | `MCCC_ALIGN_CACHELINE` (默认 64B) 防止 producer_pos_ / consumer_pos_ / ring_buffer_ 之间的 false sharing |
| **BUFFER_MASK 取模** | 队列深度强制为 2 的幂，`pos & BUFFER_MASK` 替代 `pos % SIZE`，零除法开销 |
| **SPSC Wait-Free** | `MCCC_SINGLE_PRODUCER=1` 时跳过 CAS 循环，直接 store，wait-free 保证 |

### SPSC 与 MPSC 模式对比

```cpp
// MPSC 模式 (默认): CAS 循环竞争
do {
    prod_pos = producer_pos_.load(std::memory_order_relaxed);
    node = &ring_buffer_[prod_pos & BUFFER_MASK];
    uint32_t seq = node->sequence.load(MCCC_MO_ACQUIRE);
    if (seq != prod_pos) return false;  // 槽位不可用
} while (!producer_pos_.compare_exchange_weak(
    prod_pos, prod_pos + 1U, MCCC_MO_ACQ_REL, std::memory_order_relaxed));

// SPSC 模式 (MCCC_SINGLE_PRODUCER=1): wait-free，无 CAS
prod_pos = producer_pos_.load(std::memory_order_relaxed);
node = &ring_buffer_[prod_pos & BUFFER_MASK];
uint32_t seq = node->sequence.load(MCCC_MO_ACQUIRE);
if (seq != prod_pos) return false;
producer_pos_.store(prod_pos + 1U, std::memory_order_relaxed);
```

---

## 优先级准入控制

MCCC 采用**容量预留策略**实现优先级准入控制。当队列负载上升时，低优先级消息被优先丢弃，为高优先级消息预留通道容量。

### 准入阈值

| 队列占用 | LOW | MEDIUM | HIGH |
|----------|:---:|:------:|:----:|
| 0% - 60% | Accept | Accept | Accept |
| 60% - 80% | **Drop** | Accept | Accept |
| 80% - 99% | **Drop** | **Drop** | Accept |
| 99% - 100% | **Drop** | **Drop** | **Drop** |

对应常量定义：

```cpp
static constexpr uint32_t LOW_PRIORITY_THRESHOLD    = (MAX_QUEUE_DEPTH * 60U) / 100U;   // 78643
static constexpr uint32_t MEDIUM_PRIORITY_THRESHOLD = (MAX_QUEUE_DEPTH * 80U) / 100U;   // 104857
static constexpr uint32_t HIGH_PRIORITY_THRESHOLD   = (MAX_QUEUE_DEPTH * 99U) / 100U;   // 129761
```

### 两级检查机制

为减少跨核原子读取开销，准入检查使用**缓存索引 + 精确回退**两级策略：

```
1. 读 cached_consumer_pos_ (relaxed，本核缓存) -> 估算队列深度
2. IF 估算深度 < 阈值 -> 直接放行 (快速路径)
3. IF 估算深度 >= 阈值:
   a. 读 consumer_pos_ (acquire，跨核真实值) -> 计算精确深度
   b. 更新 cached_consumer_pos_
   c. 记录 admission_recheck_count 和 stale_cache_depth_delta 统计
   d. IF 精确深度 >= 阈值 -> 丢弃消息，更新丢弃统计
   e. IF 精确深度 < 阈值 -> 放行 (缓存过期，实际有空间)
```

### 设计原理

- HIGH 消息预留 99% 容量，几乎不可能丢失（仅在队列完全满时丢弃）
- MEDIUM 消息预留 80% 容量，极限负载才丢失
- LOW 消息仅使用 60% 容量，负载上升时优先被丢弃
- BARE_METAL 模式完全跳过准入检查，直接入队

---

## 核心组件

### 1. AsyncBus\<PayloadVariant\>

单例消息总线，整个系统的中枢。用户通过 `std::variant` 定义载荷类型，模板实例化总线。

```cpp
struct SensorData { float temp; };
struct MotorCmd   { int speed; };
using MyPayload = std::variant<SensorData, MotorCmd>;
using MyBus = mccc::AsyncBus<MyPayload>;

// 单例访问
MyBus& bus = MyBus::Instance();
```

核心 API：

| 方法 | 说明 |
|------|------|
| `Publish(payload, sender_id)` | 默认 MEDIUM 优先级发布 |
| `PublishWithPriority(payload, sender_id, priority)` | 指定优先级发布 |
| `PublishFast(payload, sender_id, timestamp_us)` | 预计算时间戳发布 |
| `Subscribe<T>(callback)` | 编译期类型索引订阅，返回 SubscriptionHandle |
| `Unsubscribe(handle)` | 取消订阅 |
| `ProcessBatch()` | 批量消费，最多 1024 条 |
| `ProcessBatchWith(visitor)` | 编译期分发消费，绕过回调表 |
| `GetStatistics()` | 获取统计快照 |
| `GetBackpressureLevel()` | 获取背压等级 |
| `SetPerformanceMode(mode)` | 切换性能模式 (FULL_FEATURED / BARE_METAL / NO_STATS) |

### 2. Ring Buffer Node

缓存行对齐的槽位结构，`MessageEnvelope<PayloadVariant>` 直接内嵌：

```cpp
struct MCCC_ALIGN_CACHELINE RingBufferNode {
    std::atomic<uint32_t> sequence{0U};
    MessageEnvelope<PayloadVariant> envelope;
};
```

- 默认 128K 个槽位 (`MCCC_QUEUE_DEPTH=131072`)
- 队列深度必须为 2 的幂 (static_assert 检查)
- `MCCC_SINGLE_CORE=1` 时关闭缓存行对齐

### 3. MessageEnvelope\<PayloadVariant\>

消息信封，包含 Header 和用户定义的 variant 载荷：

```cpp
template <typename PayloadVariant>
struct MessageEnvelope {
    MessageHeader header;       // msg_id, timestamp_us, sender_id, priority
    PayloadVariant payload;     // std::variant 值语义
};

struct MessageHeader {
    uint64_t msg_id;            // 全局递增 ID
    uint64_t timestamp_us;      // 微秒时间戳
    uint32_t sender_id;         // 发送者标识
    MessagePriority priority;   // HIGH / MEDIUM / LOW
};
```

### 4. 零堆分配容器

**FixedString\<N\>** -- 栈上固定容量字符串，替代 `std::string`：
- 编译期字面量构造 (`static_assert` 检查溢出)
- 显式截断构造 (`TruncateToCapacity_t` 标签)
- 内存布局：`char buf_[N+1] + uint32_t size_`

**FixedVector\<T, N\>** -- 栈上固定容量向量，替代 `std::vector`：
- `push_back` / `emplace_back` 返回 bool (无异常)
- `erase_unordered` O(1) swap-with-last 删除
- 内存布局：`alignas(T) uint8_t storage_[sizeof(T)*N] + uint32_t size_`

**FixedFunction\<Sig, Cap\>** -- SBO 类型擦除 callable，替代 `std::function`：
- 默认 48 字节内联存储，超容量编译期报错 (`static_assert`)
- Ops 函数指针表 (destroy/move/invoke) 替代虚基类
- 回调表使用 `FixedFunction<void(const EnvelopeType&), 64U>`
- Move-only，不可拷贝

| 特性 | `std::function` | `FixedFunction<Sig, 48>` |
|------|:---:|:---:|
| 堆分配 | 可能 (callable > SBO) | 永不 |
| 超容量行为 | 运行时 malloc | 编译期报错 |
| 异常路径 | bad_function_call | 无 |
| 虚函数表 | 有 | 函数指针 Ops 表 |

### 5. Component\<PayloadVariant\>

运行时动态订阅的组件基类，使用 `weak_ptr` 防止悬空回调：

```cpp
template <typename PayloadVariant>
class Component : public std::enable_shared_from_this<Component<PayloadVariant>> {
protected:
    // weak_ptr 安全订阅：组件销毁后回调自动跳过
    template<typename T, typename Func>
    void SubscribeSafe(Func&& callback);

    // 简单订阅：无 self 指针
    template<typename T, typename Func>
    void SubscribeSimple(Func&& callback);
private:
    FixedVector<SubscriptionHandle, MCCC_MAX_SUBSCRIPTIONS_PER_COMPONENT> handles_;
};
```

析构时自动 Unsubscribe 所有已注册的 handle。回调内部使用 `std::get_if` (无异常) 替代 `std::get`。

### 6. StaticComponent\<Derived, PayloadVariant\>

CRTP 编译期静态分发组件，配合 `ProcessBatchWith` 使用：

```cpp
class MySensor : public StaticComponent<MySensor, MyPayload> {
 public:
  void Handle(const SensorData& d) noexcept { /* ... */ }
  void Handle(const MotorCmd& c) noexcept { /* ... */ }
  // 未定义 Handle 的类型在编译期静默忽略 (SFINAE HasHandler 检测)
};

MySensor sensor;
auto visitor = sensor.MakeVisitor();
bus.ProcessBatchWith(visitor);  // 全路径可内联
```

| 特性 | Component | StaticComponent |
|------|:---------:|:---------------:|
| 虚析构函数 | 有 | 无 |
| shared_ptr / weak_ptr | 有 | 无 |
| 运行时订阅/退订 | 有 | 无 |
| Handler 可内联 | 否 | 是 |
| shared_mutex 开销 | 有 (读锁) | 无 |
| 适用场景 | 动态订阅 | 编译期确定的处理 |

### 7. DataToken

零拷贝数据令牌，使用函数指针 + 上下文 (context) 替代虚基类 + unique_ptr：

```cpp
using ReleaseCallback = void (*)(void* context, uint32_t index) noexcept;

class DataToken {
    const uint8_t* ptr_;           // 数据指针
    uint32_t len_;                 // 数据长度
    uint64_t timestamp_us_;        // 时间戳
    ReleaseCallback release_fn_;   // 函数指针释放回调 (零堆分配)
    void* release_ctx_;            // 指向 DMABufferPool
    uint32_t buffer_index_;        // 池中索引
};
```

- 析构时调用 `release_fn_(release_ctx_, buffer_index_)` 归还缓冲区
- Move-only，不可拷贝
- 函数指针替代虚函数表，零间接调用开销

---

## 性能优化

### 1. Lock-free CAS / SPSC Wait-Free

MPSC 模式下，多个生产者通过 `compare_exchange_weak` 循环竞争 `producer_pos_`。SPSC 模式 (`MCCC_SINGLE_PRODUCER=1`) 跳过 CAS，直接 `store`，保证 wait-free (有界延迟)。

### 2. 索引缓存 (减少跨核原子读取)

生产者侧维护 `cached_consumer_pos_`，使用 relaxed ordering 读取本核缓存值估算队列深度。仅当估算深度超过阈值时，才跨核 acquire 读取真实 `consumer_pos_`。统计数据 `admission_recheck_count` 和 `stale_cache_depth_delta` 可用于监控缓存命中率和过期程度。

### 3. 批处理 (延迟更新共享状态)

`ProcessBatch` 在循环内不更新 `consumer_pos_` 和统计计数器，循环结束后一次性 store/fetch_add：

```cpp
uint32_t ProcessBatch() noexcept {
    uint32_t cons_pos = consumer_pos_.load(std::memory_order_relaxed);
    for (uint32_t i = 0U; i < BATCH_PROCESS_SIZE; ++i) {
        if (!ProcessOneInBatch(cons_pos, bare_metal)) break;
        ++cons_pos; ++processed;
    }
    // 循环结束后一次性更新，减少原子操作次数
    consumer_pos_.store(cons_pos, std::memory_order_relaxed);
    stats_.messages_processed.fetch_add(processed, std::memory_order_relaxed);
}
```

### 4. Signal Fence (单核 MCU 优化)

`MCCC_SINGLE_CORE=1` 时，所有 acquire/release 语义降级为 relaxed，配合 `atomic_signal_fence` 仅约束编译器重排序，不产生硬件内存屏障 (DMB/MFENCE) 开销。适用于 Cortex-M0/M3/M4/M7 等单核 MCU。

```cpp
#if MCCC_SINGLE_CORE
#define MCCC_MO_ACQUIRE  std::memory_order_relaxed
#define MCCC_MO_RELEASE  std::memory_order_relaxed
inline void AcquireFence() { std::atomic_signal_fence(std::memory_order_acquire); }
inline void ReleaseFence() { std::atomic_signal_fence(std::memory_order_release); }
#endif
```

启用需同时定义 `MCCC_I_KNOW_SINGLE_CORE_IS_UNSAFE=1` 确认了解风险。

### 5. BARE_METAL 无锁分发

`PerformanceMode::BARE_METAL` 模式下，回调表视为初始化后不可变，跳过 `shared_mutex` 读锁：

```cpp
if (bare_metal) {
    DispatchMessageBareMetal(node.envelope);  // 无锁，直接遍历回调表
} else {
    DispatchMessage(node.envelope);           // shared_lock 读锁保护
}
```

同时跳过准入控制和统计计数，仅保留核心 CAS 入队 + 回调分发。

### 6. ProcessBatchWith 编译期分发

`ProcessBatchWith<Visitor>` 绕过 `callback_table_` 和 `shared_mutex`，使用 `std::visit` 将消息直接分发到用户提供的 visitor。配合 StaticComponent 的 `MakeVisitor()` 使用，实现全路径可内联，消除所有间接调用开销。

```cpp
// 传统路径: ProcessBatch -> shared_lock -> 遍历 callback_table_ -> FixedFunction 间接调用
// 零开销路径: ProcessBatchWith -> std::visit -> 编译期分发，全路径可内联
auto visitor = mccc::make_overloaded(
    [](const SensorData& d) { process(d); },
    [](const MotorCmd& c) { execute(c); }
);
bus.ProcessBatchWith(visitor);
```

---

## 线程安全设计

| 成员 | 类型 | 同步机制 | 说明 |
|------|------|---------|------|
| `ring_buffer_[]` | `array<RingBufferNode, SIZE>` | 每槽位 `atomic<uint32_t> sequence` | 序列号协议实现无锁同步 |
| `producer_pos_` | `atomic<uint32_t>` | CAS (MPSC) / relaxed store (SPSC) | 多生产者 CAS 竞争，单生产者 wait-free |
| `consumer_pos_` | `atomic<uint32_t>` | relaxed load/store | 单消费者独占，ProcessBatch 批量更新 |
| `cached_consumer_pos_` | `atomic<uint32_t>` | relaxed load/store | 生产者侧缓存，减少跨核 acquire 读取 |
| `next_msg_id_` | `atomic<uint64_t>` | `fetch_add` relaxed | 全局递增消息 ID |
| `callback_table_[]` | `array<CallbackSlot, MAX>` | `std::shared_mutex` | Subscribe/Unsubscribe 写锁，Dispatch 读锁 |
| `callback_mutex_` | `std::shared_mutex` | N/A | 保护 callback_table_；BARE_METAL 模式跳过 |
| `stats_` | `BusStatistics` | 各字段独立 `atomic` relaxed | 统计计数器，批量 fetch_add |
| `error_callback_` | `atomic<ErrorCallback>` | release/acquire | 原子设置/调用，无需额外锁 |
| `performance_mode_` | `atomic<PerformanceMode>` | relaxed | 读多写少，运行时切换 |
| `next_callback_id_` | `size_t` | `callback_mutex_` 写锁保护 | 仅在 Subscribe 时递增 |

### 线程模型约束

- **生产者**：多个线程可并发调用 `Publish` / `PublishWithPriority` / `PublishFast`
- **消费者**：单个线程调用 `ProcessBatch` / `ProcessBatchWith`（不可多线程并发消费）
- **订阅/退订**：任意线程可调用 `Subscribe` / `Unsubscribe`，通过 `shared_mutex` 写锁与消费者的读锁互斥
- **Unsubscribe 安全**：旧回调的 FixedFunction 在锁外析构，避免锁内 use-after-free

---

## 编译期配置矩阵

| 宏 | 默认值 | 说明 |
|----|--------|------|
| `MCCC_QUEUE_DEPTH` | 131072 (128K) | 队列深度，必须为 2 的幂 |
| `MCCC_CACHELINE_SIZE` | 64 | 缓存行大小 (字节) |
| `MCCC_SINGLE_PRODUCER` | 0 | 1 = SPSC wait-free (跳过 CAS) |
| `MCCC_SINGLE_CORE` | 0 | 1 = 关闭缓存行对齐 + relaxed + signal_fence |
| `MCCC_I_KNOW_SINGLE_CORE_IS_UNSAFE` | 未定义 | 启用 SINGLE_CORE 的安全确认 |
| `MCCC_MAX_MESSAGE_TYPES` | 8 | variant 中最大消息类型数 |
| `MCCC_MAX_CALLBACKS_PER_TYPE` | 16 | 每种类型最大回调数 |
| `MCCC_MAX_SUBSCRIPTIONS_PER_COMPONENT` | 16 | 每个 Component 最大订阅数 |

---

## 文件结构

```
include/mccc/
    mccc.hpp               -- 核心: AsyncBus, Ring Buffer, FixedString, FixedVector, FixedFunction
    component.hpp          -- Component<PayloadVariant> 动态订阅组件基类
    static_component.hpp   -- StaticComponent<Derived, PayloadVariant> CRTP 零开销组件

extras/
    data_token.hpp         -- DataToken 零拷贝令牌
    buffer_pool.hpp        -- DMABufferPool lock-free 缓冲池
    state_machine.hpp      -- HSM 层次状态机
    bench_utils.hpp        -- 基准测试工具
    log_macro.hpp          -- 编译期日志宏
```
