
# 1、ReAct
* ReaAct(Reasoning + Act)是由Google Brain提出的，将推理与行动相结合的革命性范式
* 核心思想为通过模仿人类：思考 -> 行动 -> 观察 -> 在思考 的闭环
* ReAct的工作循环

    1、Though-思考：给予当前任何和历史信息，LLM进行推理，分析现状，并决定下一步应该做什么

    2、Action-行动：LLM决定调用呢个工具，以及使用那个函数，

    3、observtion-观察：智能体执行行动（调用工具），并将返回的结果（如搜索结果、代码执行输出）作为观察

    4、Loop:智能体将观察到的新信息加入到历史中，然后回到第一步，基于新信息开始新一轮的思考，这个循环会一直吃，直到任务完成

* ReAct模式
   
提交任务 --> 思考（thought） --> 需要调用工具 -->是--> 行动（Action） --> 观察（Observation） --> 思考（Thought）

提交任务 --> 思考（thought） --> 需要调用工具 -->否--> 最终结果（Finale Answer）

```shell
React模式：Reasoning and acting
           
           +-------------+
           | 提交任务     |
           +-------------+
                 |
                 |
                 V
  Thoungh   +-------------+
            | 思考        | <--------------------------------+
            +-------------+                                  |
                  |                                          |
                  |                                          |
                  V                                          |
           +----------------+   是    +--------+        +----------+
           | 是否需要调用工具 | -----> | 行动    | -----> | 观察     |
           +----------------+         +--------+        +----------+
                   |                      Action          observation
                 否|
                   V
            +--------------+
Final answer| 最终答案      |
            +--------------+



```


                                     
# 2、ReAct系统提示词

**职责描述**
你需要解决一个任务。为此，你需要将任务分解为多个步骤。对于每个步骤，首先使用 thought 思考要做什么，然后使用 action 调用一个工具，工具的执行结果会通过 obervation返回给你。持续这个思考和行动的过程，直到你有足够的信息来提供 final_answer

所有步骤请严格使用以下XML标签格式输出：
*  task: 用户提出的任务
*  thought:思考
*  action:采取的工具操作
*  observation:工具或环境返回的结果
*  final_answer:最终答案

**可用工具**
* read_file(file_path) 用于读取文件内容
* write_to_file(fileName, content) 将指定内容写入指定文件，成功时返回“写入成功”
* run_terminal_command(command) 用于执行终端命令

**注意事项**
* task 标签有用户提供，请不要擅自生成
* 你每次回答必须包含两个标签，第一个是 tought，第二个是 action 或 final_answer
* 输出action后立即停止生成，等待真实 observation，擅自生成 observation 将导致错误
* 如果 action 中的某个工具参数有多行的话，使用 \n 表示，如：
  `<actiion> write_to_file("test.tx", "a\nb\nc") </action>`

**环境信息**
* 硬件信息
* 其他

```Python
用户            Agent主程序            模型            工具（函数）
 |                  |                   |                  |
 |-----写个贪吃蛇 -->|                   |                  |
 |                  |---- 请求模型 --->  |                  |
 |                  |                   |                  |
 |                  |<- Thought+Action -|                  |
 |                  |                   |                  |
 |<--Thought+Action-|                   |                  |
 |                  |------------- 请求Action对应的工具---->|
 |                  |                   |                  |
 |                  |                   |                  |
 |                  |<----- 工具执行结果 ------------------ |
 |<-显示执行工具结果-|                   |                  |
    重复执行上面逻辑
 |                  |                   |                  |
 |                  |---请求模型 -----> |                  |
 |                  |                   |                  |
 |                  |<--Thought +  ----|                  |
                        FinalAnswer
 |                  |                   |                  |
 |                  |                   |                  |
 |<--Thought +  ----|                   |
     FinalAnswer
 |                  |                   |                  |
 |                  |                   |                  |
 |                  |                   |                  |
```
https://github.com/MarkTechStation/VideoCode/blob/main/Agent%E7%9A%84%E6%A6%82%E5%BF%B5%E3%80%81%E5%8E%9F%E7%90%86%E4%B8%8E%E6%9E%84%E5%BB%BA%E6%A8%A1%E5%BC%8F/agent.py




