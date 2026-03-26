# 1、Agent学习
https://github.com/shareAI-lab/learn-claude-code/blob/main/README-zh.md


Harness ：马具；
Harness 是agent在特定领域工作所需要的一切
Harness  = Tools + Knowledge + Observation + Action Interfaces + permissions
* Tools: 文件读写、Shell、网络、数据库、浏览器
* Knowledge：产品文档、领域资料、API 规范、风格指南
* Observation：git diff、错误日志、浏览器状态、传感器数据
* Action：CLI命令、API调用、UI交互
* Permissions：沙箱隔离、审批流程、信任边界

模型做决策，Harness执行，模型做推理，Harness提供上下文，模式是驾驶者，Harness是载具

编程agent的harness是它的IDE、终端和文件系统。农业agent的harness是传感器阵列、灌溉控制和气象数据。酒店agent的harness是预定系统、客户沟通渠道和设施管理API。Agent的智能决策者永远是模型，harness因领域而变化，agent跨领域泛华

## Harness工程师到底在做什么？
1. 实现工具：给agent一双手。文件读写、shell执行、API调用、浏览器控制、数据库查询，每个工具都是agent在环境中可以采取的一个行动，设计它们时需要原子化、可组合，描述清晰
2. 策划知识：给agent领域专长。产品文档、架构决策记录、风格指南、合规要求。按需加载，不要前置塞入。agent应该知道有什么可用，然后自己按需拉取
3. 管理上下文：给agent干净的记忆。子agent隔离防止噪声泄露。上下文压缩防止历史淹没，任务系统让目标持久化到单次对话之外
4. 控制权限：给agent边界。沙箱化文件访问。对破坏性操作要求审批。在agent和外部系统之间实施信任边界。这是安全工程与harness工程的交汇点
5. 收任务过程数据：agent在你的harness中执行的每一条行动序列都是训练信号。真实部署中感知== 推理 -- 行动轨迹是微调下一代agent的原材料，你的harness不仅服务于agent它还可以帮助进化agent 


Claude Code 是由 [Anthropic](https://www.anthropic.com/news/claude-code-security) 开发的一款代理型（agentic）命令行工具，旨在让开发者直接在终端中通过自然语言与代码库进行深度交互。它不仅能生成代码，还能理解项目结构、执行终端命令、运行测试、修复 Bug 并自动执行复杂的开发流程

```shell
claude code = 1个 agent loop
              + 工具（bash、read、write、edit、glob、grep、browser....）
              + 按需加载skill
              + 上下文压缩
              + 子agent派生
              + 带依赖图的任务系统
              + 异步邮箱的团队协调
              + worktree 隔离的并行执行
              + 权限治理
```

每一个人类从事复杂、多步骤、需要判断力的工作的领域，都是agent可以运作的领域
···shell
庄园管理 agent  = 模型 + 物业传感器 + 维护工具 + 租户通信
农业 agent      = 模型 + 土壤/气象数据 + 灌溉控制 + 作物知识
酒店运营 agent  = 模型 + 预订系统 + 客户渠道 + 设施 API
医学研究 agent  = 模型 + 文献检索 + 实验仪器 + 协议文档
制造业 agent    = 模型 + 产线传感器 + 质量控制 + 物流系统
教育 agent      = 模型 + 课程知识 + 学生进度 + 评估工具
···

``` shell
the agent pattern

  user ----> message[] ----> LLM ---->response
                                        ||
                                      stop_reason == "tools_user"
                                        /                \
                                     yes                 no
                                      |                   |
                             execute tools             return text
                             append results
                             loop back  ----> message[]

这是个最小循环，每个AI AGENT都需这个循环
模型决定何时调用工具、何时停止
代码知识执行模型的要求
```

## 1.1、The Agent Loop 智能体循环

问题：
LLM能推理代码，但碰不到真实世界-- 不能读文件，跑测试、看错误。没有循环每次工具调用你都手动把结果粘贴回去，你自己就是那个循环

解决方案：
```shell

  User Prompt  ----> LLM ----> Tool Execute
                      ^          |
                      |          |
                      +----------+
                      loop until stop reason != "tool_use"

1个退出条件控制整个流程，循环持续运行，直到模型不再调用工具
```

















                           