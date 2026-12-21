# Keywords

* [上下文学习 In-Context Learning ](https://github.com/ztaoing/AI_Steps/blob/main/keywords/1-%E4%B8%8A%E4%B8%8B%E6%96%87%E5%AD%A6%E4%B9%A0%EF%BC%88In-Context%20Learning%2C%20ICL%EF%BC%89.ipynb)
  - [隐式贝叶斯推断]()
* [贝叶斯](https://github.com/ztaoing/AI_Steps/blob/main/keywords/2.0-%E8%B4%9D%E5%8F%B6%E6%96%AF.ipynb)
  - [先验 prior](https://github.com/ztaoing/AI_Steps/blob/main/keywords/0-%E5%85%88%E9%AA%8C%EF%BC%88Prior%EF%BC%89.ipynb)
  - [证据Evidence](https://github.com/ztaoing/AI_Steps/blob/main/keywords/2.2-%E8%AF%81%E6%8D%AE%EF%BC%88Evidence%EF%BC%89.ipynb)
  - [贝叶斯条件化](https://github.com/ztaoing/AI_Steps/blob/main/keywords/2.1-%E8%B4%9D%E5%8F%B6%E6%96%AF%E6%9D%A1%E4%BB%B6%E5%8C%96.ipynb)
* [JEPA]()
# 目录
- [Transformer](#Transformer)
- [context](#context)
- [KVCache](#KVCache)
- [稀疏](#稀疏)
- [大模型-自我认知](#大模型-自我认知)
- [agent](#agent)
- [算力受限](#算力受限)
- [机制可解释性](#机制可解释性)
- [贝叶斯方法](#贝叶斯方法)
- [JEPA](#JEPA)


# Transformer
## Loop Transformer
* [TODO《What Makes Looped Transformers Perform Better Than Non-Recursive Ones》 (arXiv 2510.10089)]()
  - 核心贡献： 这篇论文从损失景观几何（Loss Landscape Geometry）的视角，理论推导了循环架构优于标准架构的内在机制714。
  - 关键发现： 研究发现循环注意力机制（Looped-Attn）在损失景观中会诱导出一种向“V型谷（River-V-Valley）”倾斜的归纳偏置。这种几何特性使得模型在训练时能更好地沿着“河流”进行“跨谷跳跃（valley hopping）”，从而比标准模型（倾向于U型谷）更容易收敛，也更能学习到复杂的推理模式

## context
* [TODO-you don`t need long context]()
* [Learning without training: The implicit dynamics of in-context learning（arXiv:2507.16003）]()

  它直接回答了一个核心争议：
  - 大模型在推理时不更新参数，为什么能“学会”新任务？ 论文给出的答案是：
      - Transformer 块（自注意力层 + MLP）在数学上等价于对 MLP 层执行了一次隐式的低秩权重更新（Low-rank Weight Update）。
        - 基于注意力机制的层，隐式梯度更新会平滑衰减并收敛为0
        - RNN的隐式更新无法收敛，表现出高度不稳定
      
  In-Context Learning 本质上是隐式梯度更新
* [An Explanation of In-context Learning as Implicit Bayesian Inference]()
  - 揭示大语言模型（LLM）上下文学习（In-Context Learning, ICL）底层机制的奠基性工作。它从隐式贝叶斯推断（Implicit Bayesian Inference）的视角，解开了“模型为何能在不更新任何权重的情况下，仅凭几个示例就学会新任务”的谜团
  - [隐马尔可夫模型（HMM）](https://github.com/ztaoing/AI_Steps/blob/main/context/1-An%20Explanation%20of%20In-context%20Learning%20as%20Implicit%20%20Bayesian%20Inference/0.1-%E9%9A%90%E9%A9%AC%E5%B0%94%E5%8F%AF%E5%A4%AB%E6%A8%A1%E5%9E%8B%EF%BC%88HMM%EF%BC%89.ipynb)
  
* [TODO-A Circuit for In-Context Learning]()


# KVCache
* [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression》（把 KV Cache 压缩推到极限）]()

# 稀疏
* [TODO-Weight-sparse transformers have interpretable circuits]()
  - 与其在稠密模型中艰难地拆解纠缠的神经元，不如在训练阶段就强制模型变得“稀疏”，让可解释的电路自然涌现

  
# 大模型-自我认知
* [TODO-Emergent Introspective Awareness in Large Language Models]()



# agent
* [TODO-Building effective agent automations]()

# 算力受限
## minimax 在算力受限的情况下扩展模型智能
* [TODO-Scaling Model Intelligence under Compute Constraints](https://github.com/MiniMax-AI/MiniMax-M4/tree/main)

# 机制可解释性
* [TODO-ACDC:Towards Automated Circuit Discovery for Mechanistic Interpretability]()
* [TODO-Weight-sparse transformers have interpretable circuits]()

# 贝叶斯方法

  - 贝叶斯统计推断：
    - 后验分布估计、可信区间（Credible Interval）、贝叶斯因子（Bayes Factor）
  - 计算近似方法：
    - MCMC 采样、变分推断（VI）、拉普拉斯近似
  - 贝叶斯优化：
    - 用于超参数搜索，以高斯过程建模目标函数，在昂贵评估场景下高效寻优
  - 贝叶斯神经网络（BNN）：
    - 对网络权重建模为分布而非点估计，提升鲁棒性与可解释性
  - 朴素贝叶斯分类器：
    - 基于特征条件独立假设的经典算法，广泛用于文本分类与垃圾邮件过滤
  - 共轭先验：
    - 选择与似然形式匹配的先验（如 Beta-Binomial、Dirichlet-Multinomial），使后验有解析解


# JEPA
