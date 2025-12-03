# 第一章 AI 的工作原理



> **本章概要**
>
> - 大语言模型（LLM）处理输入并生成输出的方式；
> - 驱动 LLM 的 transformer 架构；
> - 机器学习的不同类型；
> - LLM 及其他 AI 模型从数据中学习的原理；
> - 卷积神经网络（CNN）利用 AI 处理不同媒体时的方式方法；
> - 不同类型数据间的融合方法（例如文生图）。



本章为全书的第一个重点，大致包含三方面内容：

- 从宏观层面介绍了 `ChatGPT` 等 `LLM` 大语言模型的工作原理；
- 机器学习简介；
- AI 在多模态领域的应用。



## 1.1 AI vs 机器学习

二者不是同一个概念：

- 人工智能是一门研究领域，致力于开发能以类人方式（a way similar to humans）执行任务的计算机程序；
- 机器学习只是实现该目标的途径之一，也可能不作此用途。机器学习只是碰巧在过去至少 20 年间作为 AI 领域的首选方法论罢了。



## 1.2 LLM 的设计初衷

主要用于执行一项特殊任务：根据输入的语句（即提示词）推测下一个单词。

从技术角度讲，LLM 属于自回归模型（autoregressive），即基于先前内容生成单个后续内容片段。



自动补全任务看似简单，实则要求很高：

- 需要一定的算术运算能力：`2 + 5 的值是多少？`
- 需要一定的翻译能力：`雨伞用法语怎么说？`
- ……



`LLM` 是通过机器学习创建的，当中涉及对海量数据的计算机分析。这些海量数据可视为整个互联网公网数据的快照。LLM 具有静态性，体现在无法交流时效性很高的内容，除非定期更新训练数据。

人类与 LLM 的交互通常需要一个被称为 LLM 封装器（LLM wrapper）的中间软件（intermediary piece of software），用于处理人类请求并代管底层模型。该封装器利用多种技巧对原始的字词预测功能进行封装升级，最终以聊天方式生成完整回复，并且也能提供像当前日期这样的实时信息。最典型的封装器就是 `ChatGPT`，它是 `OpenAI` 公司开发的面向用户的一款应用，负责管理用户与底层 LLM 的交互（GPT-4、GPT-4o 等）。



## 1.3 文本生成的基本原理

核心：给 LLM 反复投喂已经生成的内容。例如从 `The Eiffel` 最终生成 `The Eiffel Tower is in Paris` 的过程如下：

![](assets/1.1.png)

人们在设计 LLM 时，会在看到的提示词后追加一系列特殊的 **代码词（code word）**，例如用于标识文本结束的 `<|end of text|>`。一旦解析到该代码词，LLM 就不再追加新生成的内容，也不再生成新的文本了。

如果直接问 `ChatGPT` 的提示词只有 `The Eiffel`，实测结果并不是直接在它的后面补全剩余内容，而更像是在和真人对话一样觉察出当前问话的异常：

![](assets/1.2.png)

这里 LLM 底层处理的提示词应该类似 `The Eiffel<|end of prompt|>`。想要体验直接的补全效果，可以调用 `ChatGPT` 提供的 `API` 接口（启用补全模式）：

![](assets/1.3.png)

这里有个细节：得到的补全内容是以一个空格符开头的，即 `<Space>Tower`，而不是揣测我的提示词问句是否完整。



## 1.4 实效型回复的关键：系统提示词

根据文中思路在 `DeepSeek` 验证当前日期的回复情况，发现即便不开启联网查询和深度模式，`DeepSeek` 依然能正确返回今天的日期：

![](assets/1.4.png)

这是因为 LLM 提前植入了一段 **系统提示词（*system prompt*）**，为我给出的提示词提供了适当的语境。虽然 `DeepSeek` 和 `ChatGPT` 都没有披露系统提示词的具体内容，不过大致相当于：

![](assets/1.5.png)

如果在系统提示词的自定义界面刻意留空，`ChatGPT` 就无法正确返回当前日期了：

![](assets/1.6.png)

一旦补录一个日期作为当前日期，就能返回该日期了：

![](assets/1.7.png)



## 1.5 外部函数机制

以询问最新天气情况为例，`OpenAI` 为开发者专门搭建了一个用于定义外部函数列表的框架，供 LLM 后期推荐调用。示例写法如下：

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_current_weather",
            "description": "Get the current weather",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "The city and state, e.g. San Francisco, CA",
                    },
                    "format": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "The temperature unit to use. Infer this from the users location.",
                    },
                },
                "required": ["location", "format"],
            },
        }
    }
]
```

这其实是外部函数调用的元数据，并不包括具体的业务逻辑。具体使用时需要结合 `OpenAI` 的专用 `SDK` 接口（如 `Python SDK`）：

```python
ChatCompletionMessage(
    content=None,
    role='assistant',
    tool_calls=[
    ChatCompletionMessageToolCall(
        id='call_Dn2RJJSxzDm49vlVTehseJ0k',
        function=Function(
            arguments='{"location":"London, United Kindgdom", "format":"celsius"}',
            name='get_current_weather'
        ),
        type='function')
    ]
)
```



## 1.6 RAG 技术

该技术的一个典型应用场景，是要求 LLM 处理训练数据以外的文档信息，例如分析最新的网页内容。有了 `RAG` 对检索功能的增强，LLM 封装器就能先到数据库中检索相关文档、提取相应关键词、匹配该关键词对应的文档（检索阶段）；随后，LLM 封装器再将这些检索到的文档插入当前的提示词中。通过附加相关联的补充内容，增强了文本生成对特定话题的检索能力。

当前 `RAG` 技术常用于特定组织内部的聊天机器人开发，从而营造出一种假想：LLM 具备了实时访问最新互联网信息的能力。

另外，得益于 `RAG` 对检索能力的增强，回复内容也能添加参考文献等信息，以便追溯信息源。

`RAG` 面临的两个挑战：

- 根据提示词检索相关文档的 `RAG` 专用检索策略的研发；
- 提示词由于追加了检索到的文档内容导致提示词极为冗长。



## 1.7 token 词元的概念





