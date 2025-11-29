# 《The AI Pocket Book》Learning Notes



## 1. Profiles

![The AI Pocket Book](assets/cover.png)

|    **Title**    | **The AI Pocket Book** [ISBN: 9781633435759] |
| :-------------: | :------------------------------------------: |
|   **Author**    |            **Emmanuel Maggiori**             |
| **Publication** |              **Packt, 2025.6**               |
|    **Pages**    |                   **202**                    |

> **Introduction**
>
> **Everything you need to know about AI to survive—and thrive—as an engineer.
> 工程师必备的 AI 生存指南——助你立足并茁壮成长。**
>
> If you’re worried about your tech career going obsolete in a world of super-powered AI, never fear. *The AI Pocket Book* crams everything engineers need to know about AI into one short volume you can fit into your pocket. You’ll build a better understanding of AI (and its limitations), learn how to use it more effectively, and future-proof your job against its advancement.
> 若你担忧自己在超级人工智能时代的技术职业会过时，请不必忧虑。《人工智能袖珍手册》将工程师所需掌握的 AI 知识浓缩成一本可放入口袋的短篇读物。你将更深入地理解人工智能（及其局限性），学会更高效地运用它，并让自己的职业在技术进步中保持前瞻性。
>
> In *The AI Pocket Book* you’ll find no-nonsense advice on:
> 在《人工智能小手册》中，您将获得实用的建议：
>
> 
>
> - Deciphering AI jargon (there’s lots of it!)
>   解读人工智能术语（种类繁多！）
> - Where AI fits within your field of engineering
>   人工智能在您所从事的工程领域中的应用场景
> - Why AI hallucinates—and what to do about it
>   人工智能为何产生幻觉——以及如何应对
> - What to do when AI comes for your job
>   当人工智能来抢你的饭碗时该怎么办
> - The dark side of AI—copyright, snake oil, and replacing humans
>   人工智能的阴暗面——版权问题、虚假宣传与取代人类
> - Balancing skepticism with unrealistic expectations
>   在怀疑态度与不切实际的期望之间取得平衡
>
> *The AI Pocket Book* gives you **Emmanuel Maggiori’s** unvarnished and opinionated take on where AI can be useful, and where it still kind of sucks. Whatever your tech field, this short-and-sweet guide delivers the facts and techniques you’ll need in the workplace of the present.
> 《人工智能袖珍指南》由伊曼纽尔·马焦里执笔，以犀利直白的笔触剖析人工智能的实用场景与局限。无论身处何种技术领域，这本简明扼要的指南都将为你提供当下职场所需的核心知识与实用技巧。
>
> **about the technology 关于该技术**
>
> You don’t have to know everything about AI to get a big payoff! Whether you’re looking to boost your coding speed, generate ideas for your next project, or just get a helping hand with your next Medium article, there’s an AI-powered tool ready to assist. This fit-in-your pocket guide tells you everything you need to surf the AI wave instead of drowning in it.
> 你不必精通人工智能就能收获丰厚回报！无论是想提升编程速度、为新项目构思创意，还是为 Medium 文章寻求助力，总有一款 AI 工具能助你一臂之力。这本随身指南将告诉你如何驾驭 AI 浪潮，而非被其淹没。
>
> **about the book 关于本书**
>
> *The AI Pocket Book* takes a peek inside the AI black box and gives you just enough on key topics like transformers, hallucinations, and the modern ecosystem of AI models and tools. You’ll get handy techniques to select AI tools, learn when putting AI first is the smart move, and pick up some excellent tips for managing the inevitable, potentially expensive, screw ups.
> 《人工智能袖珍手册》带您窥探人工智能的黑匣子，为您精准解析关键议题：从 transformer 模型、幻觉现象到当代 AI 模型与工具的生态系统。您将掌握实用技巧：如何甄选 AI 工具，何时将 AI 置于首位才是明智之举，以及应对不可避免且可能代价高昂的失误时的一些绝佳建议。



## 2. Outlines

Status available：:heavy_check_mark: (Completed) | :hourglass_flowing_sand: (Working) | :no_entry: (Not Started) | :orange_book: (Finish reading)

| No.  |          Status          |                        Chapter Title                         |
| :--: | :----------------------: | :----------------------------------------------------------: |
| Ch01 | :hourglass_flowing_sand: |            [How AI works](./Ch01_How_AI_works.md)            |
| Ch02 |        :no_entry:        |          [Hallucinations](./Ch02_Hallucinations.md)          |
| Ch03 |        :no_entry:        | [Selecting and evaluating AI tools](./Ch03_Selecting_and_evaluating_AI_tools.md) |
| Ch04 |        :no_entry:        | [When to use (and not to use) AI](./Ch04_When_to_use_AI_and_when_not.md) |
| Ch05 |        :no_entry:        | [How AI will affect jobs and how to stay ahead](./Ch05_How_AI_will_affect_jobs_and_how_to_stay_ahead.md) |
| Ch06 |        :no_entry:        |          [The fine print](./Ch06_The_fine_print.md)          |



Powershell script for generating markdown files in batch:

```powershell
# Create 6 empty markdown files named Ch##.md:
for($i=1; $i -le 6; $i=$i+1){ New-Item -Name "Ch$('{0:d2}' -f $i).md"; }
```

 
