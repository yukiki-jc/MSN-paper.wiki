# Welcome to the paper reading notes!


## 2021-10-14
**Postmortem memory of public figures in news and social media**

_Robert West, Jure Leskovec, and Christopher Pottsc_
* 分析了跨度五年的新闻以及Twitter数据集，跟踪两千多个公众人物去世前后一年的mention frequency（去世时短期频率会飙升，然后急剧下降，回归到之前的水平）
* 提取几个特征，通过Kmeans聚类得到了四类不同的pattern，“blip,” “silence,” “rise,” and “decline”
* 通过回归分析得到更容易得到注意的人：死前很有名，年轻的，非自然死亡的
* 长期增长最多的是艺术家，最少的是政治领导；新闻比Twitter更关心年长的人的死亡

## 2021-10-21
**Accurate Multivariate Stock Movement Prediction via Data-Axis Transformer with Multi-Level Contexts**

_Jaemin Yoo, Yejun Soun, Yong-chan Park, and U Kang_
* 提出了用于股价预测的DTML模型，加入了对股票之间动态相关性的学习。
* DTML模型由“对于每只股票的价格使用的Time-axis attention”，“将每只股票价格分别与总体市场趋势进行Context aggregation”和“用transformer进行的Data-axis attention”三个模块组成，预测股票价格上涨或者下跌。
* 在6个数据集上进行实验：
  * 获得了高于其他模型的ACC和MCC；
  * 在模拟投资中获得了更高更稳定的收益；
  * 证实了其可以对于不同股票价格的相关性进行动态学习。

## 2021-10-28
**Exposure density and neighborhood disparities in COVID-19 infection risk**

_Boyeong Hong , Bartosz J. Bonczak , Arpit Gupta , Lorna E. Thorpe ,  Constantine E. Kontokosta_
* 收集了从2020年2月至2020年4月全纽约市个人移动设备定位信息，提出了exposure density——限定时间空间并划定空间类型的人口活动密度——用于分析“社交距离”政策在不同社区的影响程度。
* 分析发现曼哈顿地区和布鲁克林地区的人口活动在政策之后有减少，皇后区和斯塔顿岛人口活动增加，但集中于居民区。
* 将纽约市按社区划分进行分析，按特征划分为五个group：
  * group1和group2中人口迁移多，且居民普遍可以居家办公，exposure density下降最多，是最不容易感染新冠的group；
  * group4中居民人口迁移少，收入最低，普遍从事体力工作，是最易感染新冠的group；
  * group5的居民在政策颁布之后人口活动反而更加频繁，多数为中等收入、拥有房产的中老年人，是第二容易感染新冠的group.
* 拟合exposure density和确诊病例数、死亡率、新冠阳性检测率、致死率的关系，发现exposure density和前三者都有正相关关系。

## 2021-11-04
**Can The Crowd Identify Misinformation Objectively? The Effects of Judgment Scale and Assessor’s Background**

_Kevin Roitero, Michael Soprano, Shaoyang Fan, Damiano Spina, Stefano Mizzaro and Gianluca Demartini_

_ACM SIGIR 2020_

* 提出问题：
  * RQ1: 是否能够通过大众来给信息标注真实程度？这个效果是否与真实程度分级有关？
  * RQ2: 大众标注和专家标注的结果是否具有一致性？不同分级之间的标注结果是否具有一致性？
  * RQ3: 哪些网站是大众标注时的证据来源？
  * RQ4: 个人背景（政治、经济、年龄等）是否会对辨别能力产生影响？
* 设计实验：
  * 数据集： `Politifact` 和 `ABC` 两个关于政治言论的数据集，有专家标注每条言论的真实程度。
  * 从中均匀从每个标签（真实程度）中抽出20条言论，通过问卷的形式让每条言论被大众来标注真实程度；总共有三种问卷，其中的真实程度分级分别为3、6、100（分数越低，信息越虚假）。每一条言论要分别在3个分级中被10个不同的人标注。同时，标注者需给出支持自己答案的参考链接。
  * 同时，问卷中有关于个人背景和认知能力的调查问题。
* 结果分析：
  * 用每条言论的10个评分的平均分来作为该言论的得分；参与调查的人共有约 600 人，且有一定的背景多样性
  * RQ1 answer: 在PolitiFact中，如果把专家标注的言论（原来有6级）聚合为 01 23 45 三类，则大众评审的平均分有较高的精确度
  * RQ2 answer: 大众评审和专家评审之间有一定的一致性，但是大众评审对6级中，0级和1级的区分程度较差；大众评审之间，无论是同一分级内还是不同分级之间的评分一致性较差（也就是说，言论的得分分布并不集中）
  * RQ3 answer: Wikipedia 和 Youtube 是大众评审最常用的证据来源，并且他们倾向于点入搜索引擎返回的前 5 个链接
  * RQ4 answer: 认知测试得分更高、有自由观点的人、不希望在美国南边建立边境墙的人，有更好的辨别能力

## 2021-11-11
**INPREM: An Interpretable and Trustworthy Predictive Model for Healthcare**

_Xianli Zhang, Buyue Qian, Shilei Cao, Yang Li, Hang Chen, Yefeng Zheng, Ian Davidson_
* 提出了用于得到具有可解释性、置信度高的健康预测模型INPREM
  * 将患者的表现与输入（访问序列）做线性映射，再用softmax函数得出预测结果和各个症状对于预测结果的影响程度
  * 生成贝叶斯神经网络，以提供结果的不确定度，让结果更加具有鲁棒性
* 用MIMIC-III的临床数据库来测试诊断预测任务的表现，INPREM的准确度比所有基线模型都要好
* 用真实EHR数据集来评估INPREM的风险预测能力，它的AUROC表现比所有基线模型都要好

## 2021-11-20
**Gotta Catch’Em All: Using Honeypots to Catch Adversarial Attacks on Neural Networks**

_Shawn Shan, Emily Wenger, Bolun Wang, Bo Li, Haitao Zheng, Ben Y. Zhao_
* 对于对抗攻击，不同于一般的防御方法隐藏或者修补弱点，反其道而行之，提出了新颖的honeypot/trapdoor的思想，把攻击者引到一个故意添加的更明显的弱点上去。
* 具体方法：
  * 训练：对于要保护的标签yt，随机选择一些其他标签的图片数据，加上特定的一个小的扰动（trapdoor trigger），标签设置为yt一起进行训练
  * 可以多个标签同时保护，也可以对一个标签有多个trapdoor trigger来加强
  * 检测：攻击者生成的样本会和trapdoor trigger有很高的相似度（有证明），计算cos相似度大于阈值就识别为攻击进行报警
* 针对目前的各种攻击，在多个任务上进行了实验，证明在对模型分类准确度影响不大的情况下，可以有效检测出攻击
* 针对几种可能的adaptive attack方法，分析说明它们不能有效地攻击这个模型

## 2021-11-29
**A Difficulty-Aware Framework for Churn Prediction and Intervention in Games**

_Jiayu Li, Hongyu Lu, Chenyang Wang, Weizhi Ma, Min Zhang, Xiangyu Zhao, Wei Qi, Yiqun Liu1, Shaoping Ma_
* 提出了基于游戏难度（perceived difficulty）的关于弃游的预测和干预模型
* 由于每个用户对难度的标准不同提出了personalized perceived difficulty(PPD)，由于难度对用户体验会随时间发生变化提出了dynamic difficulty influence(DDI)
* 利用上述两个concept做出预测和干预模型，并应用到两个dataset中：
  * offline dataset为已知数据集，有两个月的历史纪录，用于预测训练，发现PPD和DDI对预测结果有很大影响，且DDI对于长期数据的预测结果影响更大
  * online dataset是实时数据集，用于intervention，测试发现模型对于降低用户弃游率和提高用户参与度有很大作用

## 2021-12-4
**Dynamic Social Media Monitoring for Fast-Evolving Online Discussions**

_Maya Srikanth, Anqi Liu, Nicholas Adams-Cohen, Jian Cao, R. Michael Alvarez, Anima Anandkumar_
* 设计并实现了一种新颖的动态关键词搜索方法，用于跟踪和监控快速发展的在线讨论。
  * 最终设计使用词嵌入模型来从预测时间序列模型中发现相关的关键词和指标，以帮助在关键词更新中做出决策。
  * 允许半自动和全自动数据收集。
  * 缩小了传统的静态关键词搜索方法与社交媒体中高度动态的数据源之间的差距。
* 该系统建立在现代数据收集、存储和可视化工具之上。
* 根据从#MeToo运动中收集的数据模拟了这个模型框架的应用，并分析了一个涵盖最近总统就职典礼的实际用例，结果显示了这个框架中依赖于频率和词嵌入信息的部分的有效性。
* 未来工作将集中在时间序列预测建模上，更严格地测试不同时间序列方法的有效性，包括传统的线性时间序列模型（如ARIMA）和深度学习预测模型（如LSTM）。

## 2021-12-11
**GAG: Global Attributed Graph Neural Network for Streaming Session-based Recommendation**

_Ruihong Qiu, Hongzhi Yin, Zi Huang, Tong Chen_
* 设计一个动态流更新的图神经网络模型(GAG)，用于推荐系统。
  * 将一段时间内（session）的用户点击 item（如某件商品） 构成一张图(Graph, G)，与用户个人信息（Global Attribute, GA）一起输入神经网络中，对下次推荐做预测。
* 使用基于Wasserstein的水库模型，按照Wasserstein距离大小（简单地讲就是每次预测和实际点击之间的距离），距离越大（hard session），被放入水库的概率越大。每次新（new session）的流到来时，从水库和新的sessions中选取一定数量的数据再次输入模型做参数更新。这就实现了动态更新，既能够捕捉以前的、未训练好的数据，也能够加入新的数据。
* 实验表明，本模型相比于以往的 SOTA 模型，能够达到更好的 `Recall@k` 和 `MRR@k` 指标，并且发现用户个人信息对于每个 item 的嵌入向量更新，对于结果有更大好处。
* 实验表明，水库模型中的 hard session 和 new session 都对模型的更新、后续的预测有效果，说明这个水库模型中的数据是 informative 的。

## 2021-12-18
**Towards Personalized and Semantic Retrieval: An End-to-End Solution for E-commerce Search via Embedding Learning**

_Han Zhang, Songlin Wang, Kang Zhang, Zhiling Tang, Yunjiang Jiang, Yun Xiao, Weipeng Yan, Wen-Yun Yang_
* 提出了 DPSR：深度个性化和语义检索，以解决领先的工业规模电子商务搜索引擎中的检索语义相关但与查询词不完全匹配的项目，以及针对同一搜索查询检索对不同用户更加个性化的项目。 
  * 开发了一种具有双塔架构的新型神经网络模型、查询塔的multi-head设计、基于注意力的损失函数、负采样方法、高效的训练算法和人工监督数据
* 进行了嵌入可视化、离线评估和在线 AB 测试，以表明该检索系统可以帮助找到语义相关的项目并显着改善用户的在线搜索体验，结果表明：
  * DPSR可以在消除歧义、语意匹配（包括纠错），比所有基线模型在准确度上的评分都要好
  * 加入用户个性化信息（用户性别、购买力、浏览记录等），在检索准确率上有明显进步
  * DPSR的离线索引构建和在线最近邻搜索的效率极高，大幅度降低了延迟，提高了吞吐量

## 2022-01-24
**Modeling Dwell Time Engagement on Visual Multimedia**

_Hemank Lamba, Neil Shah_
* 背景：近年来，以图像和图像形式的多媒体内容有巨大的增长。停留时间(dwell time)可以用来表示观众对内容的engagement，用于推荐系统，但存在购买虚假观看次数的情况。
* 根据观众的停留时间建模多媒体内容的engagement，分为行为建模和异常检测两个部分
  * 个体建模：提出了一个简洁、可解释的参数模型，对循环/非循环的媒体内容、观众这三种engagement的分布进行建模。
  * 聚合建模：利用 Copula 来保存多变量依赖结构并模拟参数的联合分布。
  * 证明提出的聚合模型可用于发现异常engagement行为。实验表明，能够针对模拟攻击实现稳健的异常检测，并能检测真实数据上的异常engagement行为，可以对应到虚假参与或者极端攻击性内容。

## 2022-02-08
**Diamond-Miner: Comprehensive Discovery of the Internet’s Topology Diamonds**

_Kevin Vermeulen, Justin P. Rohrer, Robert Beverly, Olivier Fourmaux Timur Friedman_
* 目前技术由于高负载和时间问题，很难在因特网规模下给出准确完整的负载平衡路径，常用的single path traceroute和multipath traceroute都存在不足
* 提出了Diamond-Miner方法，可以在Internet规模下画出完整可靠的拓扑结构，应用在IPv4网络中获得的连接数量比其他已有Internet map多出64%
* 采取round based algorithm, 同时处理所有的节点状态:
  * Input: 前一round得到的拓扑
  * Output: 每个TTL所需要的额外的packet数量
* 评估结果发现D-Miner相比传统multipath方法可以大幅度节约时间，并且能有效确保准确率和完整度

## 2022-02-13
**Oblique: Accelerating Page Loads Using Symbolic Execution**

_Ronny Ko, James Mickens, Blake Loring, Ravi Netravali_
* 页面加载时间决定了用户的上网体验，并且这一时间主要由网络传输延迟决定
* 目前大部分网络流量来自移动用户，这些网络流量有大部分仍然是 3G/4G，并且 5G 也会有时候有较高延迟；并且90%以上的应用层协议是HTTPS，在加速加载的同时需要考虑安全问题
* 现有的 RDR 方法可能会泄露用户信息；现有的 Vroom 方法难以外包给第三方，因为需要分析大量的数据，同样存在泄露信息的隐患。
* 提出了Oblique加速器，通过离线的、符号化的页面加载，提前解析出所需要的url，来加速用户方的页面加载。
* Oblique加速器首先具体化且符号化地加载页面，遍历尽可能多的用户参数，根据参数生成constraint tree，其中的非叶节点就是每个用户参数（，边为这些参数满足的条件，叶子节点为所需要的url。这棵树会由内容提供商嵌入html中，传输给用户。用户在解析html前，用户只需要用自己的参数从这棵树的根走到叶节点即可得到他所需要prefetch的url，进行prefetch。
* 通过SpeedUp Index和Prefetch Hit Rate评估三种加速器，发现Oblique相比RDR有更好的加速效果，以及更高的prefetch hit rate


## 2022-02-20
**Congestion Detection in Lossless Networks**

_Yiran Zhang, Yifan Liu, Qingkai Meng, Fengyuan Ren_
* 无损网络依靠逐跳流量控制来保证在正常操作下零数据包丢失。但是，逐跳拥塞控制会产生一些副作用，包括线路拥塞、不公平甚至死锁。因此，需要端到端拥塞控制
* 现有的拥塞检测方法中，交换机无法区分由拥塞和暂停引起的队列累积。因此，未拥塞的端口可能会被错误地视为拥塞的端口
* 根据仿真和实验表明，在交换机ON-OFF的发送模式下，一个端口是否发送拥塞是不确定的。因此本文提出了三元状态定义：非拥塞(0)，拥塞(1)，不确定(/)，一旦ON发送模式转化为ON-OFF发送模式，进入未确定状态。进而提出TCD(Ternary Congestion Detection)的检测方法，从而交换机可以识别出某个流是产生拥塞的原因，或不确定(不确定其为产生拥塞的原因或拥塞的受害者):
  * 实验设置了一个受害者场景，证明TCD可以准确地检测拥塞和不确定状态，从而使受害流受益
  * 将TCD与拥塞控制办法结合:拥塞的流量应该大幅降低其速率，因为它们是拥塞的真正原因; 仅通过未确定端口的流量（即未确定流量）应进行温和的速率调整。首先在受害者流场景中使用TCD评估DCQCN，DCQCN加TCD比DCQCN获得更好的平均FCT；后在现实负载中，带有TCD的DCQCN也实现了更好的FCT slowdown
  * 案例研究表明，现有的拥塞控制算法通过与TCD相结合可以获得更好的性能，证实了准确的拥塞检测对于拥塞控制具有重要意义

## 2022-03-06
**Identifying Coordinated Accounts on Social Media through Hidden Influence and Group Behaviours**

_Karishma Sharma, zhou Zhang, Emilio Ferrara, Yan Liu_
* 提出一种技术，可以直接根据用户在社交媒体上的活动推断出他们的集体行为进而检测协作账户
* 这种方法独立于语言、元数据或平台特定特征，因此可以跨平台和语言或虚假信息活动起源的国家/地区进行推广。 
* 该模型的上述特征也可以很容易地融入到其他模型中。
* 通过对俄罗斯干扰和COVID-19数据集的分析，调查了已识别的协调账户的行为，发现协调账户之间的影响更高，并且随着时间的推移，协调账户彼此之间的影响下降得更快。

## 2022-03-14
**Adaptive Transfer Learning on Graph Neural Networks**

_Xueting Han, Zhenhuan Huang, Bang An, Jing Bai_
* 提出了一个新的用于GNN迁移学习的范式，可以在调参阶段自适应地选择辅助任务，并将其与目标任务相结合，最终达到提高graph表现的结果：
  * 设计Generic Auxiliary Loss Transfer Learning Framework，将预训练时辅助任务的损失值也算入到调参操作当中，解决了GNN自监督学习中预处理和调参阶段得到的结果差异较大的问题
  * 设计Adaptive Auxiliary Loss Weighting using Task Similarity，用任务损失梯度的余弦相似度作为评判辅助任务和目标任务相关性的依据，利用元学习，训练出了weighting model用于给任务设置参数
* 在从头学习和预训练两种模式下分别用大量数据进行了实验，证明提出的AUX-TS在两种模式下均可行
* 通过一系列分析证明了AUX-TS比其他baseline对于GNN而言更有效

## 2022-03-22
**Prism: Proxies without the Pain**

_Yutaro Hayakawa, LINE Corporation; Michio Honda, University of Edinburgh; Douglas Santry, Apple Inc.; Lars Eggert, NetApp_
* 提出了一个新的后端存储服务器的架构，解决了传统存储服务器架构的前端服务器的CPU和带宽瓶颈问题：
  * 传统的存储服务器架构是由一个服务器担任前端，所有数据经过该前端转发给用户，这使得前端服务器的负载较大，既需要对数据进行加密（CPU），又需要占用带宽。本文则利用前端仅处理用户请求，随后将TCP连接迁移到对应的后端服务器上，让后端服务器直接与用户交互，有效利用后端的CPU及带宽。
  * 本文利用Linux的新特性以及TCP Handoff协议，设计了2-phase TCP Handoff，解决了原有的迁移协议中的问题。具体来说，需要先对交换机进行阻塞，防止任何数据转发；等待TCP迁移完毕后，重新让交换机开始转发。
  * 同时还利用可编程的交换机，设计了运行在服务器上的软件栈，来实现Prism的功能。
* 实验：搭建了传统的前端服务器架构与Prism做对比，结果显示Prism的CPU总利用率和总带宽远高于传统架构，前端服务器不再是瓶颈，后端服务器的CPU和带宽得到充分利用。

## 2022-03-27
**The echo chamber effect on social media**

_Matteo Cinelli, Gianmarco De Francisci Morales, Alessandro Galeazzi, Walter Quattrociocchi, Michele Starninib_
* 探讨不同社交平台上信息的极化程度以及“回声室”形成与否
  * 根据用户发布/赞的内容的得分平均得到一个用户对于某个话题的倾向程度；通过直接（如关注，点赞）或间接（如在同一个内容下评论）的社交关系构建拓扑图表示社交网络上的关系结构
  * 通过计算某个用户的倾向和邻居节点的平均倾向，可以得到社交平台上相似观点人群的剧集程度
  * 利用经典流行病传播模型SIR，可以探究种子节点（最初传播者）对于被传播的人群是否有影响，即是否有回声室效应
* 结论：不同内容曝光算法会导致不同社交媒体上内容消费的差异，不同平台在网络结构中的同质模式和向志趣相投的用户传播信息的偏差方面存在显着差异

## 2022-04-03
**Global evidence of expressed sentiment alterations during the COVID-19 pandemic**

_Jianghao Wang, Yichun Fan, Juan Palacios, Yuchen Chai, Nicolas Guetta-Jeanrenaud, Nick Obradovich, Chenghu Zhou & Siqi Zheng_
* 测量COVID-19疫情和相关政策干预对人们情绪的影响
  * 数据集：使用 100 多个国家/地区的 6.54 亿个带位置标记的推文（Twitter和Weibo），覆盖 74% 的世界人口
  * 用多语言BERT模型 + 逻辑回归分类器来计算情绪指数，设计了两个指标：情绪下降和恢复半衰期。
  * 另外两个分析方法：断点回归设计（regression discontinuity design，RDD），合成控制方法（Synthetic Control Method，SCM）
* 结论：
  * 疫情在全球都导致情绪出现急剧下降，随后出现不对称、缓慢的复苏，国家之间差异很大。
  * 探讨了各国情绪变化与疫情严重程度、治理、文化之间的关系：确诊病例越多的国家情绪下降幅度越大，治理效率指数高的国家恢复更快，文化松散的国家情绪下降更多。
  * 研究了封锁的影响，运用SCM方法，平均而言，封锁政策之后会出现一个小的积极情绪变化。

## 2022-04-10
**FedFast: Going Beyond Average for Faster Training of Federated Recommender Systems**

_Khalil Muhammad, Qinqin Wang, Diarmuid O‘Reilly-Morgan, Elias Tragos, Barry Smyth,Neil Hurley, James Geraci, Aonghus Lawlor_
* 提出FedFast，一种使用深度神经网络和联邦学习进行准确分布式推荐的方法
  * ActvSAMP：新的采样策略，先将用户分组再从每组中均匀采样
  * ActvAGG：新的聚合策略，更新分组并用每组的代表更新同组的用户的嵌入向量
* 通过利用用户meta data的相似性，显著提高了训练联邦推荐模型所需的收敛速度
* 使用四个真实世界的数据集针对标准的集中式和联邦学习基线评估FedFast
  * FedFast在收敛速度和准确性方面优于联邦学习基线
  * 能够获得与集中训练模型相似的推荐性能，并且在大多数情况下与BPR相当。

## 2022-04-17
**Evaluation of individual and ensemble probabilistic forecasts of COVID-19 mortality in the United States**

_US COVID-19 Forecast Hub_
* 团队收集了90+新冠预测模型以及他们的预测数据，并且选取其中的28个构建了集合模型
* 本篇paper聚焦于死亡人数预测，设置一个基本模型COVIDhub-baseline, 测试了集合模型和其他独立模型的表现：
  * 每个模型在不同时间段内的表现不同，集合模型的在全时段内的表现均在前50%
  * 通过对每周预测结果观察，集合模型除却1 week horizon中有3周低于baseline，其余周数均优于baseline和独立模型的预测均值
  * 在不同的疫情浪潮中，集合模型的表现有好有坏
  * 基于不同地区的预测结果分析中，只有集合模型在所有地区的表现都优于baseline
  * horizon时期越长，模型表现越差
* 总体上集合模型表现优异，但是仍存在部分问题，团队认为未来预测中还是需要使用多模型研究


## 2022-04-24
**Performance-Adaptive Sampling Strategy Towards Fast and Accurate Graph Neural Networks**

_Minji Yoon, Théophile Gervet, Baoxu Shi, Sufeng Niu, Qi He, Jaewon Yang_
* 由于现实世界图网络比较庞大，无法对每个节点的所有邻居节点都计算隐藏层向量
* 提出PASS：一种可学习的图卷积网络采样方法。
  * 以往的采样策略主要是针对采样出来的邻居节点的方差来做学习，未考虑实际任务的准确率。
  * 相比于以往的采样策略，这个策略的参数更新是利用任务的Performance，像一般的监督学习那样对参数来做梯度下降。这就可以使得采样策略直接与模型的学习情况相挂钩。
* 文章给出了这种算法计算梯度的数学公式及证明，并且直观上分析了某个邻居的采样概率会增大的原因。
* 使用七个公开的数据集和两个领英提供的数据集，以若干个以往论文中的采样器作为baselines，评估了PASS的有效性、鲁棒性及复杂度。
  * 在所有数据集上，准确率均超过了所有其他的采样器
  * 在添加噪音的情况下，PASS的准确率没有明显下降，而其他采样器的准确率明显下降
  * 与不做采样的注意力机制GAT相比，PASS的耗时大大小于GAT

## 2022-05-01
**TIPRDC: Task-Independent Privacy-Respecting Data Crowdsourcing Framework for Deep Learning with Anonymized Intermediate Representations**

_Ang Li, Yixiao Duan, Huanrui Yang, Yiran Chen, Jianlei Yang_
* 深度学习的成功很大一部分来源于庞大的训练数据集，而近年大众来对隐私的关注和顾虑阻碍了数据集的生成和使用
* 作者意在提出一种可以在本地运行的特征提取器，将原始数据提取成中间表示，既让攻击者无法还原出原本数据，又尽可能的保留原始数据的信息
* 提出TIPRDC
  * PAT算法模拟隐私攻击者和防御者之间的博弈，从而优化特征提取器 强迫它必须隐藏隐私u
  * 用MAXMI来最大化信息不丢失，采用了Jensen Shannon的办法来度量互信息的下界
  * lamda的值表示对隐私的保护程度，发现0.9是较好的权衡保护隐私和保留信息的lamda值
* 在图像数据集CelebA，LFW和文本数据集DIAL上实验
  * 相比于基线方法，在保护隐私的同时，TIPRDC在分类学习的准确率也很高
  * TIPRDC也有高的可移植性，在一个数据集上训练，对另个数据集也同样有效


## 2022-05-08
**One Billion Apples’ Secret Sauce: Recipe for the Apple Wireless Direct Link Ad hoc Protocol**　<br>
_Milan Stute, David Kreitschmann, Matthias Hollick_
* 通过逆向工程找到AWDL的实现原理。
* 进行实验测试AWDL各流程的性能，包括Master election, sync performance和channel activity。
* 基于实验，分析AWDL实现的各项性能指标，指出其在安全性上的不足。
* 发布面向AWDL的Wireshark dissector。

## 2022-07-03
**Blind Backdoors in Deep Learning Models**　<br>
_Eugene Bagdasaryan, Vitaly Shmatikov_
* 现有的后门攻击大多集中在训练数据集和模型篡改上，本文提出了一种基于代码注入的攻击，攻击者不需要事先知道模型的参数或者数据集的具体内容。而现实中很多用户都是直接使用开源库的代码，并不会检查代码，因此这种攻击很有可能成功。
* 具体而言，在模型的训练代码中，攻击者注入这样一段代码：如果Loss小于一个阈值，就将本次循环的x和y做篡改，例如，输入的图片x中加入一个特殊的像素模式（称为trigger），并且将y改成一个特殊的标签。计算篡改后的Loss，与原来的Loss做一个加权平均，再去做反向传播，这样就既在原来的主任务上做了训练，也在攻击者的后门任务上做了训练。在这种情况下，训练好的模型就有了识别特殊trigger的能力。这个trigger也可以是数据本身的特征，比如文本中一个特殊的词组。
* 作者成功地利用了代码注入、篡改数据和标签的灵活性，通过在Loss中加入evasion项，躲避了现有的Input Perturbation和Model Anomalies的后门攻击防御措施。
* 提出了防御这种代码注入攻击的方法：代码发布者发布原始模型的计算图，用户在做训练时检查计算图是否跟发布者的计算图一致。如果不一致，说明代码被篡改过。这样就能够检测到后门。

## 2022-07-10
**EarFisher: Detecting Wireless Eavesdroppers by Stimulating and Sensing Memory EMR** <br>
_Cheng Shen, Jun Huang_
* 窃听一直是无线通信的威胁，在public场景中攻击者很容易破解加密密钥而获得隐私信息。现有的检测无线窃听者的方法一般是通过射频泄漏，但这种泄漏非常微弱，且无论是合法接收者还是窃听者，在接收信号包的过程中都会产生泄漏，这种方法无法区分二者。
* 在接收信号过程中，合法接收者只会接收目的地址是该设备地址的包，而窃听者会接收所有包；又因为在包写入内存的过程中会产生电磁辐射EMR，因此给EarFisher启发——抛出诱饵，若存在设备接收信号高于正常值，判定为窃听者
* EarFisher System：第一个可以在较长距离检测窃听者，而且将其与合法接收者区分开的系统
  * 由仿真器和探测器组成，仿真器会发送使用虚拟接收地址伪造的诱饵数据包来刺激窃听者，在窃听者写入memory时发出电磁辐射EMR，探测器通过检测EMR的激增，来检测窃听者
  * 每个设备的EMR图谱不同，可以通过子时钟的频率和间隔区分不同设备
  * 检测需要较大的FFT窗口来排除噪声，为防止干扰正常流量和提醒窃听者，EarFisher将大块诱饵包分成小块，伪装成正常的网络流量，实际上是一个个简短的刺激
  * 实验中，实现了很高的召回率，且不会产生误报；为提高性能，可以优化EarFisher的节点部署来扩大监测范围，减少盲点

## 2022-07-17
**Randomized Last-Level Caches Are Still Vulnerable to Cache Side-Channel Attacks! But We Can Fix It** <br>
_Wei Song, Boya Li_
* The concept of cache side-channel attacks and its threats
* Reintroduce two state-of-the-art way against cache side-channel attacks: cache randomization and skewed cache
* Reveal that the state-of-the-art method is still vulnerable to carefully planned attacks, where attackers gains a high possibility of breaching the system through repeated trials.
* Amend the above method by: 1. perform more frequent randomization and apply certain tricks to compensate for the lost performance 2. drop the "clear" instruction sets which might benefit the attackers 3. improve the existing evaluating criteria.
* Furthermore, the researchers proposed a schema using normal caches rather than skewed caches while achieving the same performance and safety standards.


## 2022-07-24
**FLOP: Federated Learning on Medical Datasets using Partial Networks** <br>
_Qian Yang, Jianyi Zhan, Weituo Hao, Gregory P. Spell, Lawrence Carin_
* 研究在联邦学习框架中共享部分模型(FLOP)对医疗数据集的影响； 
* 将 FLOP 算法应用于不同的模型架构(3 层 CNN、VGG11、CovidNet、ResNet50、MobileNet-v2、ResNetXt)，并利用基准数据(Fashion-MNIST、CIFAR-10)和真实的世界医学数据（COVIDx、Kvasir）进行大量实验； 
* 得出结论：FLOP 允许拥有小型本地数据集的客户（如医院）之间进行协作，训​​练获得比BASEILINE FedAvg更好的机器学习模型，同时保护隐私。


## 2022-07-31
**Ekya: Continuous Learning of Video Analytics Models on Edge Compute Servers** <br>
_Romil Bhardwaj, Zhengxu Xia, Ganesh Ananthanarayanan, Junchen Jiang, Yuanchao Shu, Nikolaos Karianakis, Kevin Hsieh, Paramvir Bahl, Ion Stoica_
* video analytics利用边缘服务器处理视频数据，但压缩模型容易导致数据漂移，利用continuous learning（retraining）可以解决数据漂移但是会消耗资源从而导致预测工作的准确度下降。可以通过调整超参的方式实现资源的合理利用。
* 文章提出了一个新的调度方法，可以更加高效的完成retraining的工作，同时尽量保证预测工作的准确度。
  * fair scheduler：给每个job分配同等的资源，在此基础上每次都选择能获得更高accuracy的参数，会导致retraining job剥夺prediction job的资源过多，预测效果不是最佳
  * smarter scheduler：按照效率分配资源，优先给占CPU时间短、acc高的任务分配资源，可以获得更高效率，得到更好的预测结果
  * thief scheduler & Micro-profiling：最终结构。micro-profiling根据数据库里存储的历史超参和准确度信息进行一个简短评估，thief scheduler初始化为fair scheduler，根据micro-profiling的评估结果选取超参，再在各任务间调整资源分配，直到达到最佳效果
* evaluation证明ekya的表现比不同配置的fair scheduler都要好，并在不同数据集上都表现良好


## 2022-08-07
**Make Lead Bias in Your Favor: Zero-shot Abstractive News Summarization** <br>
_Chenguang Zhu, Ziyi Yang, Robert Gmyr, Michael Zeng, Xuedong Huang_
* Lead Bias指的是，新闻的前几句话包含了较多的重要信息。以往用于生成文章总结的模型，往往会关注到这几句话，而对正文关注比较少。一旦文章前几句话包含了较多无用信息，或者是语序变化，都会使得这些模型效果变差。另外，现有模型大多是有监督训练，然而有专家写好的总结（ground truth）的新闻数量比较少，难以训练泛化能力强的模型。
* 作者提出，将Lead Bias作为summary的label，而不需要专家提前写好summary；在大量数据上进行预训练，随后可以在下游任务上做zero-shot prediction，不需要下游数据集上做fine-tuning。
  * BART和T5作为基础模型。将文章切分成前三句话（Lead-3）和剩余部分（Rest）。预训练任务是：输入Rest，预测文章的Lead-3.预训练结束后，模型就有了提取正文信息的能力。
  * 随后直接在下游任务上评估模型。zero-shot：输入整篇文章，输出文章的summary，不需要fine-tuning、不需要提前知道下游任务数据。结果显示，在zero-shot的模型中，本文的模型效果最好。在一些数据集上，本文的模型超过了 Unsupervised Model。然而与Supervised Model仍有一定差距。
  * 统计了预训练的模型生成的文本与Lead-3之间的重合程度，发现预训练模型的重合程度，比未预训练模型的重合程度更低，即预训练并不会使得文本更加关注Lead-3。
  * 让专家对不同模型生成的summary的可读性和相关性评分，结果显示，预训练模型生成的summary比未经过预训练的模型可读性更高，比Lead-3的相关性更高，即预训练模型生成的summary比Lead-3更好地总结了文章。

## 2022-08-14
**Throttling Twitter: an emerging censorship technique in Russia** <br>
_Diwen Xue, Reethika Ramesh, Valdik S S, Leonid Evdokimov, Andrey Viktorov, Arham Jain, Eric Wustrow, Simone Basso, Roya Ensafi_
* 以往的审查机制主要是通过禁止访问一些内容（比如网站），俄罗斯对推特使用限速来让用户主动的不使用推特
* 文章主要是揭露俄罗斯是如何实现这种限速的：
  * 吞吐量被控制在130-150kbps之间，一旦超过某一速率，就开始在任意方向（上传/下载）丢包，导致对话中的gap，其时长可以达到5个RTT以上
  * 触发器是Client Hello中的SNI字段，如果包含了敏感的推特相关域，就会触发限速
  * 不对称性：只能在俄罗斯境内触发，所以作者找了俄罗斯当地的积极分子合作
  * throttle解析包来获取域名，而不是简单的字符串匹配
  * 使用基于RTT的技术，可以知道是在哪一跳被限流；发现限流装置（throttle）离用户很近，并且与blocker是分开部署的，表明俄罗斯从以前分散的、由 ISP 控制的审查模式转变为更加集中的模式，赋予当局单方面施加限制的巨大权力
* 从用户和服务器端的角度，提出避开限流的方法：
  * client：拆分或预先触发 Client Hello，或使用加密代理
  * server：网站对SNI加密

## 2022-08-21
**A Nationwide Census on WiFi Security Threats:Prevalence, Riskiness, and the Economics** <br>
_Di Gao, Hao Lin, Zhenhua Li, Feng Qian, Qi Alfred Chen, Zhiyun Qian, Wei Liu, Liangyi Gong, Yunhao Liu_
* Collaborate with WiFiManager and developed WiSC (Wifi security checker)
* WiSC detects 1)ARP spoofing by checking the existence of double MAC in the ARP cache table 2)DHCP spoofing by cross checking with the last-secure-connection record 3) TCP/DNS attacks by sending out phishing packets with unreachable ip address or non-exist domain names
* In the nationwide measurement, WiFi attacks have been detected on at least 3.92% of all the 19M APs, among which TCP, DNS, ARP and DHCP attacks accounts for 57%, 17% ,16%, 12% respectively.
* Reveals the ad-injection economy system where attackers, hired by ad companies, inject ads on compromised Wifi networks and rely on third-party legitimate web analytic service providers to account for their performance and thus get paid.

## 2022-08-28
**Expert-augmented machine learning** <br>
_Efstathios D. Gennatasa, Jerome H. Friedmanb, Lyle H. Ungarc, Romain Pirracchio_
* 提出了专家评价和机器学习相结合的可用于医学辅助诊断的模型，可以在训练完之后在不同数据集上都能得到较好的结果
* 用RuleFit找到126条和死亡概率相关的rule，由专家评判这些rule和死亡的相关联性，将专家评价与经验评价的差值放入模型中继续学习，提高预测准确性
* 发现了医疗机器学习中存在的干扰因子：在实验中机器可以发现rule与干扰因子的相关性并将其计算在模型中，而专家评判不一定能发现干扰因子存在
* 作者认为其中存在trade-off：选取更少的专家与机器意见相近的rule能使模型表现更好，但当rule太少的时候，performance反而会下降


## 2022-09-04
**Global monitoring of the impact of the COVID-19 pandemic through online surveys sampled from the Facebook user base** <br>
_Christina M.Astley, Gaurav Tulib, Kimberly A.Mc Cordb, Emily L.Cohnb, Benjamin Raderb, Tanner J.Varrelmanb, Samantha L.Chiuf， Xiaoyi Dengf, Kathleen Stewartg, Tamer H.Faragh, Kristina M.Barkumeh, Sarah LaRoccah, Katherine A.Morrish, Frauke Kreuterf, John S.Brownstein_
* 研究的数据来源基于马里兰大学全球 COVID 趋势和影响调查 (UMD-CTIS)，它是最大的远程全球健康监测系统，包括了截至2020年12月来自所有114个国家/地区的约3000万份回复，其调查权重可根据参与回复的人数和各地的人口统计数据进行调整。
* 使用几种比较经典的机器学习模型，输入特征是自我报告的年龄-性别类别和受调查参与者的症状，实现使用全球监测数据预测个体 COVID-19 阳性检测结果的症状的目标，并且得到了有意义的特征重要性分析结果。
* 建立全球模型预测当地 COVID-19 病例趋势，对疾病症状监测信号和人类社会感知检测信号进行基准测试，证明了在 UMD-CTIS 抽样或政府数据不足的地区的潜在效用。
* 尽管随机采样、响应缺失、覆盖范围和测量误差对工作存在一定限制，但 UMD-CTIS 有可能提升现有的 COVID-19 监测系统以及其他尚未确定的新全球健康威胁。

## 2022-09-12
**The Abuser Inside Apps: Finding the Culprit Committing Mobile Ad Fraud** <br>
_Joongyum Kim, Jung-hwan Park, Sooel Son_
* 每年有9%-20%的广告资金会因为广告欺骗（ad fraud）流失。本文作者提出了首个能够检测用户交互与广告欺骗流量之间的关系的动态检测框架FraudDetective。
* 作者改造了安卓的底层框架AOSP，使其能够在软件运行时记录下栈轨迹（stack trace），并且能够整合不同线程之间的函数调用关系。
* 此时，若产生了广告流量，FraudDetective会检查引发该流量的栈记录：
  * 若栈记录中有click相关的函数，但是这一函数并不来自安卓系统，则判定为第一类广告欺骗，即外部代码（第三方库或者是软件的代码）伪造了用户点击click。
  * 若栈记录中没有click相关的函数，但是仍然产生了广告流量，则判定为第二、第三广告欺骗。若栈记录中含有请求弹出其他应用程序的函数，则被判定为第三类广告欺骗。
* 这一检测方法能够定位到具体的代码位置，从而判断恶意代码来自什么模块。另外，能够检测多种用户的行为与广告流量之间的关系。
* 实验部分，作者爬取了48k+个应用软件，分别对它们做了检测。其中有66个应用软件存在第二类广告欺骗，8个应用软件存在第三类广告欺骗，并且绝大多数广告欺骗的代码来自于第三方库。
* 与之前的相关工作进行了对比，本文提出的框架检测的应用软件最少，但是发现有广告欺骗的软件数最多。

## 2022-09-18
**Generating Compositional Color Representations from Text** <br>
_Paridhi Maheshwari, Nihal Jain, Praneetha Vaddamanu, Dhananjay Raut, Shraiysh Vaishay, Vishwa Vinay_
* 颜色在图像检索非常重要性，用户的搜索中经常有颜色作为内在的要求。同时，属性-对象二元组在搜索中非常常见，可以携带许多信息，其中属性和对象的组合以及语境是提高检索效果的难点
* 数据集来自Google的公开数据集，其挑选了属性-对象的二元组，并去掉了无关颜色的二元组（如电场）
* 利用LAB空间来均匀地表示颜色，并利用VGG-16 network来学习图像的attention map，从每个像素生成一个图像的颜色组合
* 利用GAN模型提出了他们的模型：
  * Generator用于从文本生成预测的颜色组合，Discriminator从真实的图像中生成颜色组合，二者互相促进以达到更好的生成效果
  * 分别存在距离、分类、错误匹配的loss，用于改善模型效果
* 实验部分，选取了另一个对抗学习模型，其结构与本模型的Generator相似，但利用对应图像类别进行训练。作者提出的模型及其各种变体在可见样本的数据集上均优于极限模型，但在不可见样本的数据集（0样本测试）上低于基线模型
* 在下游任务中，利用颜色的信息可以显著提高搜索效果，证明该模型可以有效的捕捉颜色意图。

## 2022-10-01
**Understanding 5G Performance for Real-world Services: a Content Provider’s Perspective** <br>
_Xinjie Yuan, Mingzhou Wu, Zhi Wang, Yifei Zhu, Ming Ma, Junjian Guo, Zhi-Li Zhang, Wenwu Zhu_
* 利用现有的测量方法，测试了SA 5G在内容供应商content provider(CP)层面的表现
* 收集快手用户数据集，包括用户每个时间片(10s)内的设备型号、ISP、电池电量等
* 端到端网络实验：
  * Broadcasters to Servers过程中，SA 5G可以降低延迟，表现比4G和NSA 5G好。各运营商下的延迟表现不同
  * Servers to Viewers过程中，SA 5G提供更快的下载速度，并且有更低的重加载比例，体现出更好的带宽和稳定性
  * Broadcaster-to-Viewer过程中，SA 5G在多处提供了更低的延迟
* 无线连接网络实验：
  * 当同一类型网络用户增加，SA 5G相比于4G的下载速度下降比率更大，说明SA 5G对于access density更加敏感
  * SA 5G对于水平切换有更大的容忍度，可以将水平切换导致的重加载降低至最小
  * SA 5G不一定比4G更耗电，更高的无线带宽不一定比较低的更耗电
* 核心网络实验：
  * SA 5G中，用户平均5-6跳可以到达网关，比4G更快
  * 网关到服务器的距离越短，RTT越短
* 提出新的重加载策略，利用动态水位更大程度发挥5G优势

## 2022-10-07
**Fed2: Feature-Aligned Federated Learning** <br>
_Fuxun Yu, Weishan Zhang, Zhuwei Qin, Zirui Xu, Di Wang, Chenchen Liu, Zhi Tian, Xiang Chen_
* 联邦学习通过聚合本地节点的协作训练结果，从分散的数据中学习到全局结果，但通过FedAvg进行的常规基于坐标的模型平均会忽略每个参数编码的随机性，可能会遭受结构特征错位的困扰。
* 作者提出了一个功能对齐的联合学习框架 Fed 2，通过建立一个跨模型的结构-功能对齐框架来解决这个问题。
* Fed 2由两个主要设计组成:
  * 首先，作者设计了一种面向特征的模型结构自适应方法，以确保在不同的神经网络结构中进行显式特征分配。将结构适应方法应用于协作模型，可以在非常早期的训练阶段初始化具有相似特征信息的可匹配结构。
  * 联合学习过程中，作者提出了一种特征配对平均方案，以确保对齐的特征分布，并在IID或非IID场景下保持没有特征融合冲突。
* 最终，Fed 2可以有效地提高在广泛的同质和异构设置下的联合学习收敛性能，具有出色的收敛速度、精度和计算、通信效率。
* 实验部分，作者在CIFAR10和cifar100上使用图像分类任务来评估他们的模型。对于本地数据分布，同时考虑IID和非IID场景。比较了包括FedAvg, FedMA和FedProx在内的最新 (SOTA) 成果，证明了他们框架的训练效率和收敛优势。

## 2022-10-16
**Evaluating Human-AI Hybrid Conversational Systems with Chatbot Message Suggestions** <br>
_Zihan Gao, Jiepu Jiang_
* 本文主要研究复杂的Q&A系统中，AI Chatbot提供的suggestion起到的作用，以及为什么能够起到这个做用。
* 设计了一个Q&A系统，对话中需要参与者回答最后一个问题。系统使用了4个不同的 ChatBot AI 模型提供 suggestions，其中三个为基于检索的模型，一个为基于生成的模型。四个之中两个是高质量模型，能够生成较为准确的回答（均为检索模型），另外两个是低质量模型。
* 另外，系统中还有两个变量：是否提前将suggestion放到回答框中；提供的suggestions的个数1/3/5。
* 数据集采用 Wizard of Wikipedia，包含 90 个对话。基于以上变量，为每个Chatbot设计了问答测试，baseline为纯人类作答（无suggestion）。作者将这些问答测试发布在Amazon Turk上众包作答，随后发布任务众包评价，为每个作答得到一系列的quality评分。
* Efficiency研究：通过对比作答时间，发现有Chatbot的测试平均回答时间更低，并且高质量Chatbot的回答时间更低；另外，作者研究了击键次数与回答长度的比值，发现有Chatbot的这个比值低于1的更多，说明人们倾向于点击Suggestion来作答。
* Quality研究：通过统计高质量、低质量Chatbot以及baseline的作答quality，发现低质量Chatbot的作答quality会比纯人类作答更低。通过回归分析发现，suggestion的质量会正向显著地影响作答质量。
* 其他因素：通过回归分析发现，Preset会提高作答质量，且降低作答时间；Suggestion的个数没有一致地影响作答质量，会因为Preset与否而改变效果。
* 结论：Chatbot能提高作答效率，但提供Chatbot时，需要注意chatbot的质量，否则效果会适得其反。Preset以及提高suggestions数量可能会提升作答质量。

## 2022-10-23
**Mistify: Automating DNN Model Porting  for On-Device Inference at the Edge** <br>
_Peizhen Guo, Bo Hu, Wenjun Hu_
* DNN模型在边缘设备上应用广泛，然而将预训练模型移植到不同的边缘设备上需要消耗大量资源，包括人力和算力
* 提出了Mistify，一个自动的DNN模型移植系统
  * 基于常用的Adaptation算法，引入了Adaptation Executor，将适应过程分为四个步骤——减少人力
  * 采用Collective Adaptation，在确定适应目标之后，将目标按照不严格->严格的要求排序形成树，子节点可以从父节点开始适应，而不用从原始模型开始适应——减少重复工作，从而减少时间
  * 对于运行时产生的动态问题，提出两种path：foreground path指在adaptation中生成多个branch，根据目标选择相近的branch；background path指当出现新的目标时，将其插入原来的树中——二者均可在运行中根据目标变化快速适应，减少运行时间
* Performance：
  * 在超过100个适应目标时，在不同的模型上，使用Mistify可以实现10-70的加速比
  * 与纯人工/半人工相比，使用Mistify大大减少了代码修改量（只需要修改一个文件），并且一直时间也从线性变为常数级别

## 2022-11-21
**FedBalancer: Data and Pace Control for Efficient Federated Learning on Heterogeneous Clients** <br>
_Jaemin Shin, Daejeon, Yuanchun Li, Yunxin Liu, Sung-Ju Lee_
* 由于联邦学习设备的异质性，不同设备训练时间会有较大差异；由于数据的异质性，并非所有数据都对学习有效，且训练一段时间后，大多数数据的loss已经降到了较低值。因此需要对训练的ddl以及数据的采样采取一定的措施以解决上述的问题。
* 提出了FedBalancer, 可以根据loss threshold选择数据，并且提出了DDL-E, 来衡量一个ddl的训练效率（单位时间内完成训练的客户端个数），从而选择最佳的ddl。
  * 每个客户端将本地的最小loss和最大loss上传至服务器，服务器选出全局最小loss和全局最大loss，并且以此调整threshold，发送给客户端，客户端根据threshold选择loss更大的数据进行训练，这就避免了训练无效数据。
  * 通过历史训练时间，估计新一轮客户端的所需训练时间，从而可以选取最佳的DDL-E的时间戳，以此作为训练的ddl。
* Performance：
  * 在CV和NLP的benchmark数据集上做了实验，并且与过往的联邦学习方法进行对比，发现FedBalancer在time-to-accuracy和最终的accuracy上都更优，达到了最高4.48x的加速比以及5%的训练准确率。

## 2022-11-27
**TinyNet: a Lightweight, Modular, and Unified Network Architecture for the Internet of Things** <br>
_Wei Dong, Jiamei Lv, Gonglong Chen, Yihui Wang, Huikang Li, Yi Gao, Dinesh Bharadia_
* 物联网增长迅速，但许多不同种的无线设备由于协议栈不同，无法直接互通，且大多数不支持ip，无法直接联网
* 设计了TinyNet，解决如下挑战：
  * 引入ip，让IoT设备可以与网络互通
  * 在数据链路层和网络层引入了L2.5，统一多种无线电技术，向网络层提供统一接口
  * 使用模块化、轻量级的设计，使得新协议能够较好的适配该结构
* 实验表明，在实现上述功能的前提下，代码量和内存占用量均有显著降低，并且占空比仅轻微增加

## 2023-01-20
**AccelTCP: Accelerating Network Applications with Stateful TCP Offloading** <br>
_YoungGyoun Moon and SeungEon Lee, KAIST; Muhammad Asim Jamshed, Intel Labs; KyoungSoo Park, KAIST_
* 随着技术发展，网络带宽的增长和 CPU 的处理能力的提升速率不同，带宽增长的很快，而 CPU 的处理能力增长较慢；有一些优化技术能够减少 CPU 的使用，然而这些技术会天然的被限制，因为 TCP 本身的设计就比较复杂，只要在主机上进行处理，就会有一定的计算开销。
* 现实生活中存在许多生命周期短的 TCP 连接，创建连接后仅进行少量的数据传输，这就使得建立连接的开销占比比较大；对于 L7 Proxy，需要同时跟客户端和服务端建立连接，并且经过多次拷贝传输数据，开销较大。
* 提出了 AccelTCP，将建立连接和关闭连接以及连接嫁接的功能放到了网卡上，大大减轻了 CPU 的负担。
* 建立连接：网卡收到建立连接包后，回复 SYN Cookie 给对端，等待对端的响应 Cookie + 1；验证响应后，将相应的 TCP 设置参数通过以太网的包头发送给 host，状态传递给主机，建立连接成功。
* 关闭连接：主机发出最后一段数据并且关闭连接，将状态信息重新传给网卡。网卡收到消息后缓存最后一段数据，对其进行拥塞控制、可靠传输等管理，在收到最后一个 ACK FIN 后，清除该连接的状态，关闭连接。
* 连接嫁接：代理服务器跟客户端和服务端建立好连接后，主机发出嫁接请求，网卡随后接管两条连接的状态，将数据在网卡进行转发，而不需要传至主机。
* 实验：
  * AccelTCP 与 mTCP、mTCP（持续连接）进行对比，AccelTCP 每秒处理网络请求的次数接近 mTCP（持续连接），是 mTCP 的 2-4 倍，说明已经大大减小了建立连接所占用的开销。
  * 在真实场景的 Redis 应用中，使用 Facebook 的 USR Workload 进行测试（短连接负载），AccelTCP 是 mTCP 的 2.2 倍；在 HAProxy 应用中（代理服务器转发负载测试），处理速度是 mTCP 的 11.8 倍。

* 提出COEP：
  * Inference Module (IM)：利用BART微调而成，可以知晓事件主体的心理状态/意图/感情等等
  * Generation Module (GM)：也是利用BART微调，学习事件依序推进的内在联系
  * IM产生一个prompt帮助GM生成后续事件
  * 微调通过数据集制作的知识图谱进行
* 实验：
  * FEG：比当前用于下文预测的模型表现的都好，更接近golden story
  * story telling：在基本所有评估metrics上表现的都很好，生成的故事更有多样性
  * case study：选取了一些个例，检测了COEP模型生成prompt的有效性；并对表现不好的案例进行分析，存在开放式结尾而与数据集中后续故事不相符的情况；说明了人工检验的必要性
* 未来希望能迁移到更高端的模型 (e.g. GPT-3)；模块化处理使得应用拓展十分方便，不需要完整训练模型，只需要训练IM和GM两个模块，可以迁移到文章总结、对话生成等任务

## 2023-01-27
**What Makes the Story Forward? Inferring Commonsense Explanations as Prompts for Future Event Generation** <br>
_Li Lin, Yixin Cao, Lifu Huang, Shu'Ang Li, Xuming Hu, Lijie Wen, and Jianmin Wang_
* 当前对于未来事件生成 (Future Event Generation, FEG)和讲故事 (story telling)的任务，预训练的语言模型已经能够生成连贯的句子，但对于上下事件的内在逻辑联系还不够强烈，生成的结果比较笼统/不相关
* 提出COEP：
  * Inference Module (IM)：利用BART微调而成，可以知晓事件主体的心理状态/意图/感情等等
  * Generation Module (GM)：也是利用BART微调，学习事件依序推进的内在联系
  * IM产生一个prompt帮助GM生成后续事件
  * 微调通过数据集制作的知识图谱进行
* 实验：
  * FEG：比当前用于下文预测的模型表现的都好，更接近golden story
  * story telling：在基本所有评估metrics上表现的都很好，生成的故事更有多样性
  * case study：选取了一些个例，检测了COEP模型生成prompt的有效性；并对表现不好的案例进行分析，存在开放式结尾而与数据集中后续故事不相符的情况；说明了人工检验的必要性
* 未来希望能迁移到更高端的模型 (e.g. GPT-3)；模块化处理使得应用拓展十分方便，不需要完整训练模型，只需要训练IM和GM两个模块，可以迁移到文章总结、对话生成等任务

## 2023-02-10

**Packet Order Matters! Improving Application Performance by Deliberately Delaying Packets** <br>
*Hamid Ghasemirahni, Tom Barbette, Georgios P. Katsikas, and Alireza Farshin, KTH Royal Institute of Technology; Amir Roozbeh, KTH Royal Institute of Technology and Ericsson Research; Massimo Girondi, Marco Chiesa, Gerald Q. Maguire Jr., and Dejan Kostić, KTH Royal Institute of Technology*

* 当今网络应用在高数据速率下实现低延迟，很大程度上取决于传入流量如何与系统的缓存交互。传入的数据包如果具有高时间和空间局部性则会对与缓存交互带来很大的好处。文章尝试分析包顺序对网络应用的影响程度；分析对现实网络包数据重排序的可能性；提出了Reframer对包进行重排序并验证其性能。

  * 包顺序的重要性：提出了 *空间局部性指数（SLF）* ，定义为同一流中连续到达某个网络设备的平均数据包数。根据不同SLF生成测试数据流，收集相应指标（延迟、带宽、处理每个包需要的CPU周期数、L1级Cache未命中率）。随着SLF的增加，相应指标都有明显的提升。证明了包顺序对网络应用性能的巨大影响。
  
  * 现实场景下对包进行重排序的可能性：以研究人员所在的大学校园网络包数据作为真实数据，分析了同一流包的Spatial distance和Temporal distance，证明只要延迟一定时间，在时间和空间方面考虑都有很大可能对现实的包进行重排序。

  * Reframer的设计、实现和评估：提出了包分类、缓冲的软件Reframer，主要数据结构为一个Hash表和一个双向链表。能够对来自不同流的数据包缓冲、重排序，并根据不同的调度策略发出。实验证明将Reframer部署在专门的服务器/DUT服务器上都能带来明显的性能提升，并且Reframer的带宽和性能提升效果随着并行运行它的核心数的增加而线性提升，具有良好的可扩展性。

* 未来的工作可以针对heavy hitter设计单独的判断和优化办法。

## 2023-03-05

**An Empirical Study on How People Perceive AI-generated Music** <br>
*Hyeshin Chu, et al., UNIST*

* 社交平台需要大量的有吸引力的内容，包括视频和音乐；但是商业音乐可能会有一些版权限制，可能并不能完全随便使用。近几年出现了AI生成音乐的模型，所以让一般人能够更容易地作曲。然而之前的研究比较少关注人们对于生成音乐的主观感受，以及什么因素是最影响人们的对一个音乐的整体评价的。另外，过往研究主要关注一些客观的评价指标，比如图灵测试；比较少关注主观的评价（如旋律性、丰富性等），对这些主观指标暂时没有一个统一的定义，也没有比较不同模型生成的音乐的区别。

* 模型选取：本文首先对已有模型按照 Voice Texture Task Architecture 四个标准进行分类，并且对两种 task （conditional 和 unconditional）各选取了 3 个 single-voice、polyphony 的 SOAT 模型进行后续研究。随后利用 MAESTRO 对模型进行训练。  

* 指标选取：本文总结了过往研究中的主观评价指标，共 39 种，首先被分为 14 类，随后进一步总结为 9 类。如，创造力、自然程度、旋律性等。

* User Study：在网络上招募志愿者，每个志愿者需要完成三个部分的问卷：1. 背景调查，包括性别年龄教育程度以及对音乐的了解程度；2.听总共 9 首 AI 生成的歌曲，随后为这些歌曲按照上面的 9 种指标进行打分；3. 提供关于上述评价指标的意见，并且反馈哪个评价指标是最重要、最不重要。

* 结果分析：
  * 在 6 个模型中，同一个模型生成的三首歌曲得到的分数没有显著性差异。
  * 其中 3 个模型的平均 creativity 得分都较低
  * Compound Words Transformer 在 Melodiousness 上有最高的得分，Music Transformer 在 Richness 上有最高的得分；Transformer GANs 在 Coherence 上有最高的得分，Theme Transformer 在 Structureness 上有最高的得分。

* 经验总结：大众最关注的指标是 Melodiousness，其次是 Naturalness；评价 AI 生成的音乐需要明确的评价指标；人们需要对 AI 生成的音乐有一定的控制能力，如情感、节奏等；人们希望能够通过 catchiness、familiarity 以及 replayability 对音乐进行评价。

## 2023-03-12
**Modeling Context-aware Features for Cognitive Diagnosis in Student Learning** <br>
_Yuqiang Zhou, Qi Liu,∗, Jinze Wu, Fei Wang, Zhenya Huang, Wei Tong, Hui Xiong, Enhong Chen, Jianhui Ma_
* 教育环境（educational context）对于学生的认知水平有很大影响，教育环境在传统的教育学领域经常被讨论，但没有人将其融入认知诊断的研究中
* 主要挑战：教育环境多，难以量化；相同教育环境对不同学生的影响也不同——个性化的（同一节辅导课对好学/旷课学生的影响不同）；不同教育环境因素之间有关联（家庭富裕可能更有可能给孩子提供更多辅导课）
* 问题定义：给定学生的（教育环境）（过往练习）两个数据，预测学生（表现情况），以说明该方法可以知晓学生的认知水平
* 设计了一个二阶段的ECD（educational context-aware cognitive diagnosis）框架：
  * 教育环境建模阶段：用一个多层attention网络，其中，将学生个人特质embed，计算不同context的影响程度，考虑不同context之间的联系等等，最终可以得到context对各个学生对影响
  * 诊断优化：将刚刚得到的context的影响，与学生的（过往练习）记录结合，运用已有的认知诊断方法，推断学生表现
* 实验：
  * 数据集：PISA（73个国家15岁小孩的教育环境、表现……各种数据，赞誉很高的一个数据集），选取了亚洲、欧洲、美国三个地区的数据，去掉了context记录小于20条的数据
  * 两种baseline：单纯用认知诊断方法，不考虑context；用不同模型提取context信息，与他们的模型对比
  * 结果：他们的方法对于所有baseline都是最好的；消融实验证明他们每一层的attention都是有用的；他们得到的对不同地区学生水平的评分与PISA的结果是一致的

## 2023-03-26

**Nationwide Deployment and Operation of a Virtual Arrival Detection System in the Wild** <br>
*Yi Ding1,2 , Yu Yang3 , Wenchao Jiang4 , Yunhuai Liu5 , Tian He1,2 , Desheng Zhang3* <br>
*1 Alibaba Group, 2 University of Minnesota, 3 Rutgers University, 4 Singapore University of Technology and Design, 5 Peking University*

* 外卖业务在全世界范围内都有蓬勃发展并具有了很大份额。现有外卖流程中，从外卖员接单到完成交付的物理流程存在较大改善空间。其中，能否获得准确的外卖员到店时间是非常关键的一个指标，平台能够根据准确的到店时间优化订单分配算法，提升用户体验、订单分配效率和外卖员工作效率。文章试图提出一个能在全国范围内应用的、具有良好可靠性、可扩展性和低成本的虚拟信标系统（VALID）来获得相对准确的外卖员到店时间。

  * 目前存在的问题：平台完全依靠外卖员人为提交到店时间，外卖员为推卸超时责任往往会提前提交到店记录，造成目前的到店时间误差率很高。
  
  * 现有技术手段中，蓝牙（BLE）在可靠性和可扩展性之间取得了较好平衡，且随着越来越多的商家依靠手机接单，通过手机蓝牙广播信标信号成为可能。
  
  * 上海市的物理信标实验：证明了专门的物理信标系统在可扩展性和维护性方面有较大问题，寿命不长。

  * 非对称的虚拟信标系统设计：与物理信标系统逻辑相同，便于比较性能；同时从激励角度更利于更多商家参与到项目中。

* 对VALID系统的评估指标：

  * 可靠性：虚拟信标系统有和物理信标系统相匹配的采集准确率（均超过80%），但有长尾现象（原因是不同组合的手机发送-接受对会影响准确率，其中IOS设备作为发送端的准确率极低）。
  
  * 可用性：VALID系统上线至论文撰写时，为平台商户节省了790万美元超时赔偿费。可用性与一个地区的供求比率和商家所在楼层数有正相关。
  
  * 能耗：VALID系统的引入对商家和外卖员手机的能耗均无影响。

  * 隐私风险：设计了一个模拟攻击场景，在1天1次频率的动态ID生成情况下，根据商户广播的ID重识别商户的概率<0.03%。

* 人与系统协同：VALID系统对改善外卖员汇报行为的影响微乎其微，但外卖员的正确反馈对改善VALID系统误判情况有显著作用。

* 三个收获：
  * 基于软件的系统在扩展性上比基于物理的系统表现更好。
  * 野外环境下的系统可靠性受很多因素影响，需要混合的解决方案。
  * 人与系统之间的协同作用是不对称的。

* 未来工作：VALID+，让外卖员手机也成为广播终端，从而利用外卖员相遇等机会监测物理流程中的更多环节。

## 2023-03-31
**What Makes Your Data Unavailable To Deep Learning?** <br>
_Da Yu, Huishuai Zhang, Wei Chen, Jian Yin, Tie-Yan Liu_
* 研究了clean-label availability attacks的工作原理。
* 将现有可用性攻击模型生成的干扰用t-SNE降维，作图发现干扰都线性可分；进一步用线性模型做分类任务，证明生成的干扰确实具有线性可分性。
* 进行实验证明线性可分干扰可以实现可用性攻击：
  * 提出了算法生成线性可分干扰，添加到数据集后观察到test accuracy有明显下降。
  * 进行复杂度分析，发现提出的方法较原有攻击模型快非常多。
  * 进一步实验，证明提出的方法在不同情况 (certain classes, different percentage, different dataset and model) 下都能实现可用性攻击。
* 提出了一种想法/假设：可用性攻击和捷径学习本质相同，模型将扰动提供的少量信息作为捷径进行学习；所以得出了DNN对于捷径学习比原以为的更脆弱的结论。

## 2023-04-22
**Learning Multiple Stock Trading Patterns with Temporal Routing Adaptor and Optimal Transport** <br>
_Hengxu Lin, Dong Zhou, Weiqing Liu, Jiang Bian_
* 股市存在多种买股策略，例如根据公司运营状况、根据该股历史表现等，不同时期流行的不同的买股策略会影响股价。默认使用一种买股策略来进行预测是不合理的
* 提出了TRA：由一组预测器predictors和一个路由器router组成：
  * 不同预测器对应于不同的主流买股策略
  * 路由器根据backbone model给出的latent representation以及历史预测器的表现两种信息，选择当前最适合的预测器进行股价预测
  * 只改变backbone model（ALSTM或transformer）的最后一层，防止引入过多参数带来过拟合，同时确保表现不会下降（K=1就是原来的backbone model）
  * 引入了optimal transport来使得分配给不同预测器的信息更均衡，防止出现所有samples都交给一个预测器处理的情况
* 实验：
  * 选用了A股的历史信息（CSI800）作为数据集
  * 他们的模型（ALSTM+TRA 和 trans + TRA）相比于所有基线模型，表现的都要好
  * 查看了用单一预测器预测股价的情况，验证了router选择预测器的合理性和有效性

## 2023-05-07

**Knowledge-enhanced Black-box Attacks for Recommendations** <br>
*Jingfan Chen, Wenqi Fan, Guanghui Zhu, Xiangyu Zhao, Chunfeng Yuan, Qing Li, and Yihua Huang.* <br>
*In Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '22). Association for Computing Machinery, New York, NY, USA, 108–117. https://doi.org/10.1145/3534678.3539359*

* 研究背景：最近的研究表明，基于深度神经网络的推荐系统容易受到对抗性攻击，攻击者可以将精心制作的虚假用户配置文件（即虚假用户与之交互的一组项目）注入目标推荐系统以实现恶意目的，例如提升或降级一组目标项目。黑盒设置下进行对抗性攻击更为实用，攻击者无法轻易访问目标系统的体系结构/参数和训练数据。然而，由于目标系统的资源有限，在黑盒设置下生成高质量的虚假用户配置文件相当具有挑战性。为了应对这一挑战，这项工作通过利用项目的知识图谱引入了一种从可公开访问的数据获得丰富的辅助知识来增强虚假用户配置文件的生成的策略。本文提出了一种知识图增强的黑盒攻击框架（KGAttack），通过深度强化学习技术有效地学习攻击策略，其中知识图被无缝集成到分层策略网络中，以生成用于执行对抗性黑盒攻击的虚假用户配置文件。对各种真实世界数据集的综合实验证明了所提出的攻击框架在黑盒设置下的有效性。
  
* 系统架构：
  * KG：知识图谱（Knowledge Graph），用于增强虚假用户配置文件的生成。
  * Knowledge-enhanced state representation learning：将知识图谱信息转化为神经网路能够利用的信息形式，并通过深度学习学习应该选择的部分数据。
  * Knowledge-enhanced candidates selection：根据知识图谱提供的信息，在知识图谱中以锚定项目寻找相关实体，作为虚假用户配置文件的候选项目返回。
  * Hierarchical policy networks：两层的网络架构，第一层是根据知识图谱增强的信息选择锚定项目，第二层是从返回的候选项目中选出真正被加入到虚假用户配置文件的项目。
  * Injection attack and queries：将生成好的虚假用户配置文件（达到设置的长度）通过虚假用户的行为注入到被攻击的推荐系统中，并且通过安插在被攻击系统中的间谍用户查询推荐排名来获得本次攻击的奖励函数。

* 数据集：
  * MovieLens-1M (ML-1M)：包含用户交互信息的电影相关推荐数据。
  * Book-Crossing：包含用户和书籍的交互信息的书籍相关推荐数据。
  * Last.FM：包含用户和歌曲的交互信息的歌曲相关推荐数据。

* 实验：
  * BaseLine设置：
    * 传统攻击方法：随机选择、根据目标选择、引入知识增强的目标选择等。
    * 基于强化学习（RL）的攻击方法：PoisonRec（之前的相关工作），引入知识增强的PoisonRec
    * KGAttack及其变体
  * 消融实验：证明了系统架构中各个部分都是有效果的。
  * 逃逸实验：证明了KGAttack在逃逸实验中的表现优于其他baseline。
  * 毒性注入实验：证明了KGAttack在毒性注入实验中的表现优于其他baseline。

* 总结：提出了基于知识图谱的知识增强型表征学习架构，并用于生成虚假用户配置文件以攻击目标推荐系统。效果优于目前的所有Baseline。