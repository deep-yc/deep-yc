# deep-yc

计算机科学与技术 · 2028 届本科

终极目标是成为一名电力能源工业软件研发工程师!

## 能源与工业软件

### [power-collector](https://github.com/deep-yc/power-collector) · 电力设备采集与储能监控

通过 Modbus TCP 采集测点，用 Redis 保存最新值、TDengine 存储历史数据，并通过质量码和告警状态机区分读数异常与通信中断。

- **采集效率**　同一组 504 个模拟测点，批量读取将单轮请求从 504 次减至 7 次。
- **储能仿真**　在单站模型中模拟峰谷充放电，验证超温时拒绝下发，以及设备已应答但回读值不符时的异常处理。

[查看监控界面](https://github.com/deep-yc/power-collector/blob/HEAD/docs/dashboard.png) · [观看 EMS 仿真演示](https://github.com/deep-yc/power-collector/blob/HEAD/docs/ems-demo.gif)

### [device-onboard-agent](https://github.com/deep-yc/device-onboard-agent) · Modbus 点表生成与校验

将设备读数整理成可复核的候选点表，供采集平台导入。对照 6 组模拟设备的 82 个已知测点，47 个点的功能码、地址、类型和字节序全部匹配。倍率仍需依据设备手册确认。

两个项目目前以软件仿真为主。下一步计划接入真实仪表，对照厂商点表验证读数，并记录设备断连和恢复时的数据质量变化。

## 开源贡献

| 项目 | 提交内容 |
| --- | --- |
| [ScyllaDB Java Driver #1553](https://github.com/scylladb/java-driver/pull/1553) | **已合并** · 为 HostShardPair 补齐 equals 和 hashCode，让内容相同的对象按值比较。 |
| [Apache Shiro #3008](https://github.com/apache/shiro/pull/3008) | 提交 RememberMe 类白名单配置修复，解决文档示例会误拦截 Shiro 内部类的问题。 |
| [OpenEMS #4196](https://github.com/OpenEMS/openems/pull/4196) | 提交 MQTT 5 连接时避免重复恢复订阅的修改。 |
| [OpenEMS #4203](https://github.com/OpenEMS/openems/pull/4203) | 提交调度周期内控制器抛出异常时的失败状态上报改进。 |
| [Apache IoTDB #19738](https://github.com/apache/iotdb/pull/19738) | 提交修复，处理等待线程被中断后 SessionPool 可能持续空转的问题。 |

[查看全部外部 Pull Requests 及最新状态](https://github.com/pulls?q=is%3Apr+author%3Adeep-yc+-user%3Adeep-yc)

## Java 与 AI 应用

- [InterviewAgent](https://github.com/deep-yc/interview-agent-public) · 用 Spring AI Alibaba 串联岗位分析、多轮模拟面试和复习计划，结合向量检索、BM25 与重排序选择题目。
- [Spring AI Issue Triage](https://github.com/deep-yc/spring-ai-issue-triage) · 基于 3,027 条 GitHub Issue 评估问题分类、模块归属和相似问题检索。
