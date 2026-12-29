---
title: Prompt Engineering Guide
date: 2020-01-01
tag:
- annotation
- src/webpage
---

# Prompt Engineering Guide


Created: [[2025-02-12]] 

> 当像上面那样提示时，这也被称为零样本提示，即你直接提示模型给出一个回答，而没有提供任何关于你希望它完成的任务的示例或示范。一些大型语言模型具备进行零样本提示的能力，但这取决于手头任务的复杂性和知识，以及模型被训练以在其上表现良好的任务。



[See in context](https://hyp.is/Rc2g2uk3Ee--2XcyTP0OcQ/www.promptingguide.ai/zh/introduction/basics) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/basics)



Created: [[2025-02-12]] 

> 一种流行且有效的提示技术被称为少样本提示，其中你提供示例（即示范）



[See in context](https://hyp.is/ZzrBxuk3Ee-_oPvN0f3ulg/www.promptingguide.ai/zh/introduction/basics) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/basics)



Created: [[2025-02-12]] 

> 提示词可以包含以下任意要素：
指令：想要模型执行的特定任务或指令。
上下文：包含外部信息或额外的上下文信息，引导语言模型更好地响应。
输入数据：用户输入的内容或问题。
输出指示：指定输出的类型或格式。



[See in context](https://hyp.is/du7alOk3Ee-plx9jrg8EiQ/www.promptingguide.ai/zh/introduction/elements) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/elements)



Created: [[2025-02-12]] 

> 你可以从简单的提示词开始，并逐渐添加更多元素和上下文（因为你想要更好的结果）。因此，在这个过程中不断迭代你的提示词是至关重要的。



[See in context](https://hyp.is/huZFBOk3Ee-2qx8_2UFyQg/www.promptingguide.ai/zh/introduction/tips) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/tips)



Created: [[2025-02-12]] 

> 不存在什么特定的词元（tokens）或关键词（tokens）能确定带来更好的结果。更重要的是要有一个具有良好格式和描述性的提示词。事实上，在提示中提供示例对于获得特定格式的期望输出非常有效。



[See in context](https://hyp.is/wMtK7uk3Ee-gwvPJOujePg/www.promptingguide.ai/zh/introduction/tips) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/tips)



Created: [[2025-02-12]] 

> 给定上述关于详细描述和改进格式的建议，很容易陷入陷阱：想要在提示上过于聪明，从而可能创造出不明确的描述。通常来说，具体和直接会更好。这里的类比非常类似于有效沟通——越直接，信息传达得越有效。



[See in context](https://hyp.is/3CMSruk3Ee-VaqOQsNAypA/www.promptingguide.ai/zh/introduction/tips) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/tips)



Created: [[2025-02-12]] 

> 解释提示工程的概念。保持解释简短，只有几句话，不要过于描述。
从上面的提示中不清楚要使用多少句子以及什么风格。尽管你可能仍会从上述提示中得到较好的响应，但更好的提示应当是非常具体、简洁并且切中要点的。例如：
使用 2-3 句话向高中学生解释提示工程的概念。



[See in context](https://hyp.is/5RtEWOk3Ee-EuoPnojK_vQ/www.promptingguide.ai/zh/introduction/tips) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/tips)



Created: [[2025-02-12]] 

> 设计提示时的另一个常见技巧是避免说不要做什么，而应该说要做什么。这样（说要做什么）更加的具体，并且聚焦于（有利于模型生成良好回复的）细节上。



[See in context](https://hyp.is/8Ibbwuk3Ee-KTusZosOmtg/www.promptingguide.ai/zh/introduction/tips) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/tips)



Created: [[2025-02-12]] 

> 自然语言生成中的一个标准任务是文本摘要。文本摘要可以涵盖许多不同的风格和领域。事实上，语言模型最有前景的应用之一就是将文章和概念概括成简洁易读的摘要。



[See in context](https://hyp.is/EMrhJuk4Ee-WGSP5hhAj1Q/www.promptingguide.ai/zh/introduction/examples) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/examples)



Created: [[2025-02-12]] 

> "A:" 是一种在问答中使用的显式提示格式，你在这里使用它是为了告诉模型接下来你期望有一个答案。



[See in context](https://hyp.is/GEcSMOk4Ee-A3U81BDAXRA/www.promptingguide.ai/zh/introduction/examples) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/examples)



Created: [[2025-02-12]] 

> 虽然语言模型是被训练用于执行自然语言生成及相关任务，但它同样非常擅长执行分类和一系列其他自然语言处理（NLP）任务。



[See in context](https://hyp.is/JuJ1Huk4Ee-ufN_1z915sg/www.promptingguide.ai/zh/introduction/examples) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/examples)



Created: [[2025-02-12]] 

> 模型完全忽略了虚构的nutral标签。相反，模型输出了Neutral，因为它对这个标签有一定的偏好。但假设你真正想要的是nutral。你怎么解决这个问题？



[See in context](https://hyp.is/ixrBduk4Ee-Mi2PBx6CzTg/www.promptingguide.ai/zh/introduction/examples) at [Prompt Engineering Guide](https://www.promptingguide.ai/zh/introduction/examples)



