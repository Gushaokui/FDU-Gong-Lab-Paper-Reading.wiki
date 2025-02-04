## 2025.01.02
Yiming Zhu, Zhizhuo Yin, Gareth Tyson, Ehsan-Ul Haq, Lik-Hang Lee, and Pan Hui. 2024. APT-Pipe: A Prompt-Tuning Tool for Social Data Annotation using ChatGPT. In Proceedings of the ACM Web Conference 2024 (WWW '24).

汇报人： 郭佳萍

主要内容：

文章研究了如何借助大语言模型提高对social computing文本数据的标注效率。其中重点关注Prompt-Tuning部分，试图通过提高提示词质量达到更好的标注效果。作者提出了APT-pipe，一个提示词自动调优管道，目标是实现针对任一给定数据集能自动找到最合适的提示词。

APT-pipe由3个步骤构成：
- 步骤1：初始化提示词，将原始数据格式化为自定义的prompt格式。
- 步骤2：使用Few-shot方法优化prompt。Few-shot prompt和zero-shot prompt二者的区别在于few-shot会在prompt中注入一小部分与待分类文本内容相似样例（包含分类结果），而zero-shot不含样例。作者使用OpenAI的text-embedding-ada-002模型完成text embedding，再计算cosine similarity评估文本相似性。
- 步骤3：在prompt中加入其他NLP指标的组合（如sentiment、emotion、topic和 toxic)，为了减少指标组合的搜索空间，文章先针对每一个指标训练一个XGBoost分类器，即输入为原始文本、已保留指标、待测试指标、人工标签及步骤2中GPT得到的标签，用来预测ChatGPT生成的标签是否与原始的人类注释标签相同。然后所有分类器得到的F1-score排序，首先取排名最高的指标加入prompt，在另一部分测试集上测试大模型识别结果，若F1-score有提升，保留该指标，重复XGBoost分类器训练及指标选取部分，直到F1-score不再增长。

实验：作者在文本分类、立场检测、AI写作识别三个任务的12个公开数据集上完成了实验，F1-score平均提高了7.01%。其中在AI写作识别任务上表现最好。

问题讨论：
- 为什么添加NLP metric作为prompt的一部分可以提高大模型识别准确性
- 用到的数据集都来源于社交网络吗
- NLP metric如何度量

takeaways：
学习了两种prompt-tuning方法，prompt工程的几种模板可作为后续参考；
sentiment-使用预训练模型XLM-T；
emotion-使用Emotion English DistilRoBERTa-base模型
topic-针对每个文本所在数据集训练一个BERTopic模型，根据该模型推断其topic；
toxic-使用Google Perspective API；

## 2025.01.08
Qijie Bai, Changli Nie, Haiwei Zhang, Dongming Zhao, and Xiaojie Yuan. HGWaveNet: A Hyperbolic Graph Neural Network for Temporal Link Prediction. WWW'23

汇报人：殷勇杰

主要内容:

本文提出了一种名为 **HGWaveNet** 的双曲图神经网络模型，专注于解决动态图中的 **时序链路预测** 问题。时序链路预测的目标是预测未来节点间的连接关系，对社交网络、交通系统等动态演化的实际场景具有重要意义。  

传统方法多基于欧几里得空间，但现实中的图数据（如社交网络）通常具有 **幂律分布** 和 **隐含的层次结构**，这与欧几里得空间的均匀扩展特性不匹配。相比之下，双曲空间（如 Poincaré ball 模型）因其 **指数扩展能力**，能更高效地表示层次化数据。HGWaveNet 的核心创新在于结合双曲几何的优势，设计了两个关键模块：  
- **双曲扩散图卷积（HDGC）**：通过扩散过程聚合多跳邻居的信息，解决了传统图卷积网络（GCN）仅能处理直接邻居的局限性。具体来说，HDGC 通过计算扩散过程的稳态分布，高效捕捉长路径中的拓扑信息。  
- **双曲扩张因果卷积（HDCC）**：利用扩张卷积扩大感受野，同时保证时序因果性（仅依赖历史数据），避免了注意力机制可能忽略的因果顺序问题。  

此外，模型还整合了双曲门控循环单元（HGRU）、双曲时间一致性约束（HTC）和费米-狄拉克解码器（Fermi-Dirac decoder），进一步优化时空特征的融合与预测性能。  

实验部分在 **6 个真实数据集**（如 Enron、DBLP、MovieLens）上验证了 HGWaveNet 的优越性。结果显示，相比现有最优方法（如 HTGN），HGWaveNet 在 AUC 和 AP 指标上最高提升 **6.67%**，尤其在大规模图上表现显著。消融实验表明，移除 HDGC 或 HDCC 会导致性能大幅下降，验证了模块的必要性。  

问题讨论:
  
- **欧几里得空间与双曲空间的适配性**  
   - 现有方法基于欧几里得空间，但现实图的幂律分布与层次结构更契合双曲空间的指数扩展特性。实验证明，双曲模型（如 HGWaveNet）在大规模图上表现更优，而欧几里得模型随图规模增大会出现表示能力下降。  

- **现有双曲模型的局限性**  
   - HTGN 等模型虽引入双曲几何，但仍存在缺陷：  
     - **消息传播范围有限**：传统 GCN 仅聚合直接邻居，难以捕捉长路径信息。  
     - **忽略时序因果性**：注意力机制可能破坏历史状态的因果顺序，影响演化过程建模。  

Takeaway:

- **双曲几何的优势**：双曲空间（如 Poincaré ball）因其指数扩展特性，天然适合建模具有层次结构和幂律分布的图数据，尤其在大规模图中表现更稳定。  

- **模型设计的创新性**  
   - **HDGC** 通过扩散过程解决了传统 GCN 的局部性限制，实现了高效的多跳邻居信息聚合。  
   - **HDCC** 结合扩张卷积与因果性约束，在扩大时序感受野的同时避免信息泄露，优于注意力机制。   
- 可扩展至异构图、多模态图等复杂场景，探索双曲图神经网络在更多下游任务（如推荐系统、交通预测）中的应用。  
- 进一步优化双曲空间与神经网络的结合，减少因切空间近似（tangent space approximation）导致的几何失真。