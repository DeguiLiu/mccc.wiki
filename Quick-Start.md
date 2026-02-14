# 快速入门

本文档介绍 MCCC (Message-Centric Component Communication) 的安装集成和基本用法。
所有示例均为完整可编译代码。

---

## 安装

### FetchContent 集成 (推荐)

在项目的 `CMakeLists.txt` 中添加:

```cmake
cmake_minimum_required(VERSION 3.14)
project(my_project LANGUAGES CXX)

include(FetchContent)
FetchContent_Declare(
  mccc
  GIT_REPOSITORY https://github.com/DeguiLiu/mccc.git
  GIT_TAG        master
)
FetchContent_MakeAvailable(mccc)

add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE mccc)
```

`mccc` 是 header-only INTERFACE 库，无需编译库本身，链接时仅传递头文件搜索路径和 C++17 编译选项。

### 直接包含

将仓库中的 `include/mccc/` 目录复制到项目中，添加头文件搜索路径即可:

```cmake
target_include_directories(my_app PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/third_party)
target_compile_features(my_app PRIVATE cxx_std_17)
```

确保编译器启用 C++17 标准 (`-std=c++17`)。

---

## 最小示例

以下是最基本的发布-订阅模式:定义消息类型，创建总线，发布并消费消息。

```cpp
// minimal_demo.cpp
#include <mccc/mccc.hpp>

#include <atomic>
#include <chrono>
#include <cstdio>
#include <thread>
#include <variant>

// 1. 定义消息类型
struct SensorData {
  float temperature;
  float humidity;
};

struct MotorCmd {
  int32_t speed;
  uint8_t direction;
};

// 2. 定义 PayloadVariant (包含所有消息类型)
using MyPayload = std::variant<SensorData, MotorCmd>;

// 3. 类型别名
using MyBus = mccc::AsyncBus<MyPayload>;
using MyEnvelope = mccc::MessageEnvelope<MyPayload>;

int main() {
  // 4. 注册订阅回调
  MyBus::Instance().Subscribe<SensorData>([](const MyEnvelope& env) {
    const auto* data = std::get_if<SensorData>(&env.payload);
    if (data != nullptr) {
      std::printf("[Sensor] temp=%.1f humidity=%.1f (msg_id=%lu)\n",
                  data->temperature, data->humidity, env.header.msg_id);
    }
  });

  MyBus::Instance().Subscribe<MotorCmd>([](const MyEnvelope& env) {
    const auto* cmd = std::get_if<MotorCmd>(&env.payload);
    if (cmd != nullptr) {
      std::printf("[Motor] speed=%d direction=%u (msg_id=%lu)\n",
                  cmd->speed, cmd->direction, env.header.msg_id);
    }
  });

  // 5. 启动消费者线程 (单消费者)
  std::atomic<bool> stop{false};
  std::thread consumer([&stop]() {
    while (!stop.load(std::memory_order_acquire)) {
      uint32_t n = MyBus::Instance().ProcessBatch();
      if (n == 0U) {
        std::this_thread::sleep_for(std::chrono::microseconds(100));
      }
    }
    // 退出前排空队列
    while (MyBus::Instance().ProcessBatch() > 0U) {}
  });

  // 6. 发布消息
  MyBus::Instance().Publish(SensorData{25.5f, 60.0f}, /*sender_id=*/1U);
  MyBus::Instance().Publish(SensorData{26.0f, 58.5f}, /*sender_id=*/1U);
  MyBus::Instance().Publish(MotorCmd{1500, 1U}, /*sender_id=*/2U);

  // 7. 等待处理完成
  std::this_thread::sleep_for(std::chrono::milliseconds(100));

  // 8. 查看统计
  auto stats = MyBus::Instance().GetStatistics();
  std::printf("\nPublished: %lu  Processed: %lu  Dropped: %lu\n",
              stats.messages_published, stats.messages_processed,
              stats.messages_dropped);

  stop.store(true, std::memory_order_release);
  consumer.join();
  return 0;
}
```

**关键要点:**

- `AsyncBus` 使用 Meyers' Singleton (`Instance()`) 获取全局唯一实例
- `Subscribe<T>` 注册特定消息类型的回调
- `Publish` 将消息投递到无锁环形缓冲区
- `ProcessBatch` 在消费者线程中批量处理消息 (单消费者约束)
- 回调中使用 `std::get_if` 安全提取载荷，避免异常

---

## 多线程生产者-消费者

MCCC 的环形缓冲区支持 MPSC (多生产者-单消费者)，多个线程可并发调用 `Publish`，
消费侧由单个线程调用 `ProcessBatch`。

```cpp
// multithread_demo.cpp
#include <mccc/mccc.hpp>

#include <atomic>
#include <chrono>
#include <cinttypes>
#include <cstdio>
#include <thread>
#include <variant>

struct SensorData {
  uint32_t sensor_id;
  float value;
};

struct MotorCmd {
  int32_t speed;
};

using MyPayload = std::variant<SensorData, MotorCmd>;
using MyBus = mccc::AsyncBus<MyPayload>;
using MyEnvelope = mccc::MessageEnvelope<MyPayload>;

static constexpr uint32_t NUM_PRODUCERS = 4U;
static constexpr uint32_t MSGS_PER_PRODUCER = 10000U;

int main() {
  std::atomic<uint64_t> received_count{0U};

  // 订阅: 统计接收数量
  MyBus::Instance().Subscribe<SensorData>(
      [&received_count](const MyEnvelope& /*env*/) {
        received_count.fetch_add(1U, std::memory_order_relaxed);
      });

  // 消费者线程
  std::atomic<bool> stop{false};
  std::thread consumer([&stop]() {
    while (!stop.load(std::memory_order_acquire)) {
      uint32_t n = MyBus::Instance().ProcessBatch();
      if (n == 0U) {
        std::this_thread::sleep_for(std::chrono::microseconds(50));
      }
    }
    while (MyBus::Instance().ProcessBatch() > 0U) {}
  });

  // 4 个生产者线程并发发布
  auto t_start = std::chrono::steady_clock::now();

  std::thread producers[NUM_PRODUCERS];
  for (uint32_t p = 0U; p < NUM_PRODUCERS; ++p) {
    producers[p] = std::thread([p]() {
      for (uint32_t i = 0U; i < MSGS_PER_PRODUCER; ++i) {
        SensorData data{p, static_cast<float>(i) * 0.1f};
        MyBus::Instance().Publish(std::move(data), /*sender_id=*/p);
      }
    });
  }

  // 等待所有生产者完成
  for (auto& t : producers) {
    t.join();
  }

  // 等待消费者处理完毕
  std::this_thread::sleep_for(std::chrono::milliseconds(500));

  auto t_end = std::chrono::steady_clock::now();
  auto elapsed_us =
      std::chrono::duration_cast<std::chrono::microseconds>(t_end - t_start)
          .count();

  stop.store(true, std::memory_order_release);
  consumer.join();

  // 统计
  auto stats = MyBus::Instance().GetStatistics();
  uint64_t total_sent = NUM_PRODUCERS * MSGS_PER_PRODUCER;

  std::printf("Producers: %u x %u = %lu messages\n", NUM_PRODUCERS,
              MSGS_PER_PRODUCER, static_cast<unsigned long>(total_sent));
  std::printf("Published: %" PRIu64 "  Processed: %" PRIu64
              "  Dropped: %" PRIu64 "\n",
              stats.messages_published, stats.messages_processed,
              stats.messages_dropped);
  std::printf("Received callback count: %" PRIu64 "\n",
              received_count.load(std::memory_order_relaxed));
  std::printf("Elapsed: %ld us (%.2f M msg/s)\n", elapsed_us,
              static_cast<double>(stats.messages_published) /
                  static_cast<double>(elapsed_us));

  return 0;
}
```

**关键要点:**

- 多个线程可同时调用 `Publish`，内部通过 CAS 原子操作保证线程安全
- `ProcessBatch` 必须由单个线程调用 (单消费者约束)
- 生产者过快时，低优先级消息会被自动丢弃 (背压控制)

---

## 零开销分发 (ProcessBatchWith)

`ProcessBatch` 通过回调表分发消息，涉及 `shared_mutex` 读锁和间接函数调用。
对于延迟敏感场景，`ProcessBatchWith` 提供编译期分发路径，
绕过回调表和锁，使用 `std::visit` 直接将消息分发到 visitor 的对应 `operator()`。

```cpp
// zero_overhead_demo.cpp
#include <mccc/mccc.hpp>

#include <atomic>
#include <chrono>
#include <cstdio>
#include <thread>
#include <variant>

struct SensorData {
  float temperature;
};

struct MotorCmd {
  int32_t speed;
};

struct AlarmEvent {
  uint32_t code;
};

using MyPayload = std::variant<SensorData, MotorCmd, AlarmEvent>;
using MyBus = mccc::AsyncBus<MyPayload>;

int main() {
  // 构造 visitor: 为 PayloadVariant 中的每种类型提供一个 lambda
  auto visitor = mccc::make_overloaded(
      [](const SensorData& d) {
        std::printf("[Sensor] temp=%.1f\n", d.temperature);
      },
      [](const MotorCmd& c) {
        std::printf("[Motor] speed=%d\n", c.speed);
      },
      [](const AlarmEvent& a) {
        std::printf("[Alarm] code=%u\n", a.code);
      });

  // 发布消息
  MyBus::Instance().Publish(SensorData{25.0f}, 1U);
  MyBus::Instance().Publish(MotorCmd{3000}, 2U);
  MyBus::Instance().Publish(AlarmEvent{42U}, 3U);

  // 零开销分发: 无锁、无回调表查找、编译期 std::visit 分发
  uint32_t processed = MyBus::Instance().ProcessBatchWith(visitor);
  std::printf("\nProcessed %u messages via ProcessBatchWith\n", processed);

  return 0;
}
```

**`ProcessBatch` 与 `ProcessBatchWith` 对比:**

| 特性 | `ProcessBatch` | `ProcessBatchWith` |
|------|---------------|-------------------|
| 分发机制 | 运行期回调表 | 编译期 `std::visit` |
| 锁开销 | `shared_mutex` 读锁 | 无锁 |
| 订阅管理 | 动态 Subscribe/Unsubscribe | 静态，编译期确定 |
| 间接调用 | `FixedFunction` 类型擦除 | 可内联 |
| 适用场景 | 通用场景 | 延迟敏感热路径 |

**注意:** `ProcessBatchWith` 不使用回调表，因此通过 `Subscribe` 注册的回调不会被触发。
两种方式在同一总线上互斥使用。

---

## StaticComponent (CRTP)

`StaticComponent` 是基于 CRTP 的零开销组件基类，与 `ProcessBatchWith` 配合使用。
派生类定义 `Handle(const T&)` 方法，调用 `MakeVisitor()` 生成的 visitor 在编译期
自动路由到对应的 Handle 方法。未定义 Handle 的消息类型会被静默忽略 (编译期决策)。

```cpp
// static_component_demo.cpp
#include <mccc/mccc.hpp>
#include <mccc/static_component.hpp>

#include <atomic>
#include <chrono>
#include <cstdio>
#include <thread>
#include <variant>

struct SensorData {
  float temperature;
  float humidity;
};

struct MotorCmd {
  int32_t speed;
  uint8_t direction;
};

struct AlarmEvent {
  uint32_t code;
};

using MyPayload = std::variant<SensorData, MotorCmd, AlarmEvent>;
using MyBus = mccc::AsyncBus<MyPayload>;

// CRTP 派生: 仅实现需要处理的消息类型
class SensorMonitor : public mccc::StaticComponent<SensorMonitor, MyPayload> {
 public:
  // 处理 SensorData
  void Handle(const SensorData& d) noexcept {
    std::printf("[SensorMonitor] temp=%.1f humidity=%.1f\n",
                d.temperature, d.humidity);
    ++sensor_count_;
  }

  // 处理 AlarmEvent
  void Handle(const AlarmEvent& a) noexcept {
    std::printf("[SensorMonitor] ALARM code=%u\n", a.code);
    ++alarm_count_;
  }

  // 不定义 Handle(const MotorCmd&) -> MotorCmd 被静默忽略

  uint32_t sensor_count() const noexcept { return sensor_count_; }
  uint32_t alarm_count() const noexcept { return alarm_count_; }

 private:
  uint32_t sensor_count_{0U};
  uint32_t alarm_count_{0U};
};

class MotorController
    : public mccc::StaticComponent<MotorController, MyPayload> {
 public:
  // 仅处理 MotorCmd
  void Handle(const MotorCmd& c) noexcept {
    std::printf("[MotorController] speed=%d dir=%u\n", c.speed, c.direction);
    ++cmd_count_;
  }

  // SensorData 和 AlarmEvent 被忽略

  uint32_t cmd_count() const noexcept { return cmd_count_; }

 private:
  uint32_t cmd_count_{0U};
};

int main() {
  SensorMonitor sensor_monitor;
  MotorController motor_ctrl;

  // 发布消息
  MyBus::Instance().Publish(SensorData{25.5f, 60.0f}, 1U);
  MyBus::Instance().Publish(MotorCmd{1500, 1U}, 2U);
  MyBus::Instance().Publish(AlarmEvent{99U}, 3U);
  MyBus::Instance().Publish(SensorData{26.0f, 58.0f}, 1U);
  MyBus::Instance().Publish(MotorCmd{2000, 0U}, 2U);

  // 使用 SensorMonitor 的 visitor 处理
  auto sensor_visitor = sensor_monitor.MakeVisitor();
  uint32_t n1 = MyBus::Instance().ProcessBatchWith(sensor_visitor);
  std::printf("\nSensorMonitor processed %u messages\n", n1);
  std::printf("  sensor_count=%u  alarm_count=%u\n",
              sensor_monitor.sensor_count(), sensor_monitor.alarm_count());

  // 注意: 上面已经消费了队列中的消息，需要重新发布
  MyBus::Instance().Publish(MotorCmd{1800, 1U}, 2U);
  MyBus::Instance().Publish(SensorData{27.0f, 55.0f}, 1U);

  // 使用 MotorController 的 visitor 处理
  auto motor_visitor = motor_ctrl.MakeVisitor();
  uint32_t n2 = MyBus::Instance().ProcessBatchWith(motor_visitor);
  std::printf("\nMotorController processed %u messages\n", n2);
  std::printf("  cmd_count=%u\n", motor_ctrl.cmd_count());

  return 0;
}
```

**StaticComponent 与 Component 对比:**

| 特性 | `Component` | `StaticComponent` |
|------|-----------|------------------|
| 多态机制 | 虚析构函数 + `shared_ptr` | CRTP 编译期分发 |
| 生命周期 | `shared_from_this` + `weak_ptr` | 栈/静态分配 |
| 回调存储 | `FixedFunction` 类型擦除 | 直接函数调用 (可内联) |
| 订阅管理 | `Subscribe` / `Unsubscribe` | `Handle` 方法 (编译期) |
| 消费方式 | `ProcessBatch` | `ProcessBatchWith` |
| 适用场景 | 动态组件、运行期增删订阅 | 静态拓扑、编译期确定的处理链 |

---

## 下一步

- [架构概览](Architecture) -- 环形缓冲区、优先级背压控制、内存模型
- [API 参考](API-Reference) -- 完整的类与方法文档
- [性能调优](Performance-Tuning) -- 编译期配置 (`MCCC_QUEUE_DEPTH`, `MCCC_SINGLE_CORE` 等)
- [示例代码](https://github.com/DeguiLiu/mccc/tree/master/examples) -- 更多完整示例
