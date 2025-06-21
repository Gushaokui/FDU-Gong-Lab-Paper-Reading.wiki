# Agent

`Wang X, Wei J, Schuurmans D, et al. Self-Consistency Improves Chain of Thought Reasoning in Language Models. ICLR'22`[slides](https://iclr.cc/media/iclr-2023/Slides/11718.pdf)
该论文提出使用"自我一致性"方法来替换链式思维提示中使用的贪心方法。在思维链步骤中，采样多种结果并保持多数一致的结果作为最终结果。

# Multi-Agent Framework

`Du, Yilun, et al. "Improving factuality and reasoning in language models through multiagent debate." ICML'23`
该工作提出通过多个LLM实例在多轮中提出观点并辩论各自的响应和推理过程，以达成共同的最终答案，从而提高语言模型的事实准确性和推理能力。

`Liang, Tian, et al. "Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate." EMNLP'24`
该工作(MAD)引入正反方辩论者和裁判，反方将不断地纠正和反驳正方，正方会为此修改答案。最后，裁判(第三方)会根据共识和预设辩论轮数终止辩论。

`Chen, Justin, Swarnadeep Saha, and Mohit Bansal. "ReConcile: Round-Table Conference Improves Reasoning via Consensus among Diverse LLMs." ACL'24`
该工作设计新的讨论机制，引入多个不同家族的LLM Agent讨论，提供`置信度'和`理由'，提高整体推理能力。

`Wang, Qineng, et al. "Rethinking the Bounds of LLM Reasoning: Are Multi-Agent Discussions the Key?." ACL'24`
该工作结合分治思想，引入小组讨论。每个小组内的大模型共享推理过程，在迭代讨论后，各小组投票，以生成最终结果。

# Application of Multi-Agent Framework

`Abbasiantaeb, Zahra, et al. "Let the llms talk: Simulating human-to-human conversational qa via zero-shot llm-to-llm interactions." Proceedings of the 17th ACM International Conference on Web Search and Data Mining. 2024.`
本文提出了一个零样本的LLM-to-LLM模拟框架，用于模拟人类之间的对话式问答交互，解决传统对话式问答（CQA）系统中人工标注数据耗时、不一致且难以规模化的问题。




