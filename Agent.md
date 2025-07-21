# 多智能体模拟器平台开发

`Park J S, O'Brien J, Cai C J, et al. "Generative agents: Interactive simulacra of human behavior." UIST'23.`[[Paper]](https://dl.acm.org/doi/pdf/10.1145/3586183.3606763)
斯坦福小镇，通过大型语言模型来模拟人类行为，创造出在交互应用中具有可信度的人类行为模拟，会记忆、存储、检索、传播，接收其他智能体的信号改变当下决策

`Wang X, Wei J, Schuurmans D, et al. Self-Consistency Improves Chain of Thought Reasoning in Language Models. ICLR'22`[[Slides]](https://iclr.cc/media/iclr-2023/Slides/11718.pdf) [[Paper]](https://openreview.net/pdf?id=1PL1NIMMrw)
该论文提出使用"自我一致性"方法来替换链式思维提示中使用的贪心方法。在思维链步骤中，采样多种结果并保持多数一致的结果作为最终结果。

# 有限个大模型多智能体角色扮演

## 生成相应领域的数据集

`Qiu, Huachuan, and Zhenzhong Lan. "Interactive agents: Simulating counselor-client psychological counseling via role-playing llm-to-llm interactions."arXiv'24.`[[Paper]](https://arxiv.org/pdf/2408.15787)
利用两个大型语言模型（LLMs）通过角色扮演，模拟心理咨询师与客户之间的互动，基于行业标准的评估结果，生成的SimPsyDial数据集在目标、任务和情感联系方面的得分均高于真实咨询对话数据集RealPsyDial

`Abbasiantaeb, Zahra, et al. "Let the llms talk: Simulating human-to-human conversational qa via zero-shot llm-to-llm interactions." WSDM'24.`[[Paper]](https://dl.acm.org/doi/pdf/10.1145/3616855.3635856)
针对信息检索场景，对人类对话预料需求较高，也可以通过LLM智能体角色扮演构建交互语料数据集。

## 开展智能场景实验

`Fang, Jingchao, et al. "On LLM Wizards: Identifying Large Language Models' Behaviors for Wizard of Oz Experiments." IVA'24.` [[Paper]](https://dl.acm.org/doi/pdf/10.1145/3652988.3673967)
在人机交互领域，使用LLM扮演的“Wizard”（称为WoLs）与同样由LLM扮演的“参与者”（称为Simulacrums）进行对话，降低研究成本，提升研究效果。

# 对 LLM 智能体的性能测量/智能体的治理

`Frisch, Ivar, and Mario Giulianelli. "LLM agents in interaction: Measuring personality consistency and linguistic alignment in interacting populations of large language models." arXiv'24.` [[Paper]](https://aclanthology.org/2024.personalize-1.9.pdf)
用GPT3.5创建“创造性”、“分析性”的两个智能体，利用BFI测试来评估智能体在互动过程中是否能够保持其被设定的人格特质，利用LIWC分析它们在语言使用上是否与对话伙伴保持一致。

`Borah, Angana, and Rada Mihalcea. "Towards Implicit Bias Detection and Mitigation in Multi-Agent LLM Interactions." Findings of EMNLP'24.`[[Paper]](https://aclanthology.org/2024.personalize-1.9.pdf)
测量LLMs在模拟社会交互时是否会产生和加剧隐性偏见，设计了一个多轮对话框架，在111个社会场景中测量了gpt-35-turbo、gpt-4和mistral-7b-instruct三种模型，让LLMs扮演不同角色，进行任务分配和讨论，针对典型的社会刻板印象设计评估指标，检测和分析偏见的产生和变化。

# 通过 LLM 交互提升大模型的学习能力

`Du, Yilun, et al. "Improving factuality and reasoning in language models through multiagent debate." ICML'23` [[Paper]](https://arxiv.org/pdf/2305.14325)
该工作提出通过多个LLM实例在多轮中提出观点并辩论各自的响应和推理过程，以达成共同的最终答案，从而提高语言模型的事实准确性和推理能力。

`Liang, Tian, et al. "Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate." EMNLP'24` [[Paper]](https://aclanthology.org/2024.emnlp-main.992.pdf)
该工作(MAD)引入正反方辩论者和裁判，反方将不断地纠正和反驳正方，正方会为此修改答案。最后，裁判(第三方)会根据共识和预设辩论轮数终止辩论。

`Chen, Justin, Swarnadeep Saha, and Mohit Bansal. "ReConcile: Round-Table Conference Improves Reasoning via Consensus among Diverse LLMs." ACL'24` [[Paper]](https://aclanthology.org/2024.acl-long.381.pdf)
idea来源于society of minds，少数服从多数，针对给出的提示词，采用加权置信投票方法，使得多智能体通过多轮交互达成一致，提升各自的回答准确性。

`Wang, Qineng, et al. "Rethinking the Bounds of LLM Reasoning: Are Multi-Agent Discussions the Key?." ACL'24` [[Paper]](https://aclanthology.org/2024.acl-long.331.pdf)
为了避免某一智能体prompt过强、使得多智能体讨论的结果有限，该工作采用分组讨论的形式，得到最终决策。分组讨论更接近于人类群体的讨论过程。




