---
name: java-mutation-testing
description: Use when improving Java tests with JUnit, JaCoCo, or PIT in Maven or Gradle builds, especially when a branch is missed, a mutant survives, or a clean run collects an unexpected number of tests.
---

# Java 分支与变异测试

## 先确认运行测到了什么

在实际模块用仓库的构建入口运行基线，核对构建使用的 JDK、JUnit 测试发现、选择器、收集数、失败、跳过和超时。多模块项目确认测试和目标类来自预期模块。运行覆盖率及 PIT 时沿用项目配置，核对各自实际插桩或变异到的类、测试集合及报告来源。

## 从业务行为推导用例

将需求写成前态、输入、可观察输出和副作用。比较操作符变化优先检查边界等值。例如规则为「数量达到 5 时打折」，用 4、5、6 验证具体金额；5 用来区分大于等于和严格大于。复合条件为每个可独立变化的条件构造差异用例，覆盖优先规则和状态转移，并从需求推导预期。

## 解释报告并补测

| 观察 | 核验与动作 |
| --- | --- |
| JaCoCo 有未覆盖分支 | 根据真实条件构造可达路径。源码一行可能映射到多个字节码分支。 |
| PIT 为 NO_COVERAGE | 查目标是否由测试执行及 PIT 实际发现了哪些测试。 |
| PIT 为 SURVIVED | 找能让原实现与变异实现产生不同可观察结果的输入和断言。 |
| PIT 为 TIMED_OUT 或运行错误 | 单独记录，核对变异行为、夹具隔离与工具诊断。 |
| 疑似等价或不可达 | 给出支持的输入范围、路径约束或无可观察差异的证明，证据不足时保留待核。 |

用区分性测试复跑相关报告。给出执行命令、模块、收集数、覆盖的分子分母和 PIT 原始状态。比较数字前确认目标范围、排除项及工具分母一致。
