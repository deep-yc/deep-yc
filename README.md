### deep-yc

Java 后端 / AI Agent 工程。关注多 Agent 编排、RAG 检索质量，以及「能跑起来、有测试、有数据」的工程实践。

---

#### 代表项目

**🧑‍💼 [InterviewAgent](https://github.com/deep-yc/interview-agent-public)** — AI 模拟面试系统
Java 21 · Spring Boot 3.4 · Spring AI Alibaba · React · Milvus
7 个 Agent 串成 JD 分析 → 简历匹配 → 出题 → 多轮面试 → 评估 → 复习计划；向量 + BM25 双路召回 + cross-encoder 重排；
179 个后端单测 + Testcontainers 集成测试 + 12 个前端用例，CI 全绿。

**🏭 [device-onboard-agent](https://github.com/deep-yc/device-onboard-agent)** — 盲探式工业设备点表生成
只给一个 `IP:port`，自动识别设备类型、功能码、寄存器排布与数据类型，输出可复核的点表草案。

---

#### 开源贡献

| 项目 | 内容 |
|---|---|
| [scylladb/java-driver](https://github.com/scylladb/java-driver/pull/1553) | `TabletMap.HostShardPair` 缺失 `equals`/`hashCode`，导致 `Tablet` 值语义失效（PR #1553，已 review 通过） |
| [scylladb/java-driver](https://github.com/scylladb/java-driver/pull/1570) | 修复 `ConcurrencyLimitingRequestThrottler` 的丢失唤醒：完成与入队竞态会让队列永久搁浅（PR #1570） |
| [dromara/Sa-Token](https://github.com/dromara/Sa-Token/issues/1004) | `vagueMatch` 每次鉴权分配 m×n 布尔矩阵，改为双指针 O(1) 空间；附 14,641 例穷举差分与基准（issue #1004 / PR #1014） |
| [alibaba/spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba/issues/5153) | 定位 Windows 下并行工作流 checkpoint 无法持久化的根因，issue 已被维护者修复合并（#5187） |

---

#### 技术栈

`Java 17/21` · `Spring Boot` · `Spring AI` · `LangChain4j` · `PostgreSQL` `MySQL` `Redis` · `Milvus` · `Docker` · `React` `TypeScript`

<sub>用 AI 写代码不稀奇，能说清楚每个决定为什么这么做才有价值。</sub>
