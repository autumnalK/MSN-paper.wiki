# Welcome to the MSN-paper wiki!

## 例：2021-2-14
### Automatically Detecting Bystanders in Photos to Reduce Privacy Risks
#### Rakibul Hasan, David Crandall, Mario Fritz, Apu Kapadia

* 论文主要内容：提出了一种用于识别区分照片中主体和旁观者身份的模型，用以补充现有的关于保护旁观者隐私的策略框架。
* Step 1：通过survey的形式获得数据集中识别的ground truth和人类推断的理由，并将理由和一些视觉的特征量化联系起来
* Step 2：测量与人类推理相关的视觉特征的预测能力并选择一个不相关的子集作为后续模型的特征
* Step 3：用不同的方法建立模型并以实验结果确定最终的模型
  1. 逻辑回归模型。直接使用图像作为特征 or 使用特征：照片中的人数，每个人的大小和位置
  2. 微调ResNet50。将最终层替换为具有sigmoid激活函数的全连接层。
  3. 使用特征代理训练：1) 直接使用代理特征训练 2) 用代理特征训的回归模型输出的特征的预测值训练
     - 使用ResNet50的倒数第二层作为人类相关特征的代理
     - 使用OpenPose的输出的置信度作为人体姿势相关特征的代理
     - 使用经过人脸检测模型 -> 面部表情识别模型得到的情绪的概率值作为情绪特征的代理
* Step 4：将Step 3最终确定的模型与人类推理相比较，并实验在其它数据集上以证明其可推广性


## 2021-3-15
### AdGraph: A Graph-Based Approach to Ad and Tracker Blocking
#### Umar Iqbal, Peter Snyder, Shitong Zhu, Benjamin Livshits, Zhiyun Qian, and Zubair Shafiq

* 论文主要内容：提出了一种基于图的机器学习方案用于WEB端的广告和追踪器阻塞，模型将HTML元素、网络层请求和js脚本信息结合起来进行图的构建
* 图的构建以HTML元素、网络层请求、js脚本作为节点，HTML解释器对脚本的解释和脚本发起HTTP请求的行为作为边。在发起网络资源请求之前完成图的构建和阻塞的工作。
* 机器学习部分采用了随机森林模型，10折交叉验证方法进行实验。提取了图的结构性（例：社群分布、节点的度数）和内容性（例：HTTP请求的URL长度）两部分的特征。
* 本文以跨层的上下文解决了WEB端对于广告和追踪器阻塞的准确性问题；以机器学习的方法解决了可扩展性的问题。

## 2021-3-22
### How Dataset Characteristics Affect the Robustness of Collaborative Recommendation Models
#### Yashar Deldjoo, Tommaso Di Noia, Eugenio Di Sciascio, Felice Antonio Merra

* 论文主要内容：研究分析了数据集特征对于协同过滤(CF)推荐系统鲁棒性的影响，具体来说是对先令攻击(shilling attack)有效性的影响。
* 创新性：别的研究集中于攻击策略，攻击需要掌握的知识，攻击的检测算法和预防策略，他们是第一个从数据集特征入手分析推荐性能的。
* 从URM(User Rating Matrix)出发，从结构、分布和基于值的三个角度提取了六个自变量特征，利用解释模型进行分析。
* 对三个数据集、三种推荐系统算法和六种攻击算法进行了实验，得出结构特征影响较大，基于值的特征（标准差）没有影响的结论。
* 可以学习的：他们对数据的分析比较solid，有非常数学的精确的置信系数等结果，而不是我们可能画个可视化图就得出结论了。

## 2021-3-29
### Humor Detection in Product Question Answering Systems
#### Yftah Ziser,Elad Kravi,David Carmel

* 论文主要内容：提出了一个在PQA系统中检测幽默问题的深度学习框架,利用了幽默问题的不协调性和主观性，证明了它们对幽默检测的贡献;此外，展示和分析了PQA平台中产品偏见的存在。本研究可以让卖家更好地理解用户对他们产品的参与度。
* 收集了PQA领域第一个幽默和非情绪化问题的数据集。
* 运用了线性分类器LR、NB，深度学习模型CNN、LSTM，加入了T-Rep和Q-Rep模块，并且加入了对幽默的两个特性：不协调性和主观性的判断模块，对比了优化前后的分类准确率。
* 针对数据集可能出现的偏见（bias），设置了两个数据集对比：有偏见的数据集中非幽默问题是从所有产品问题中随机选择的，无偏见的数据集中每个幽默问题随机选择一个同一产品的非幽默问题。通过优化选择的不同数据集分别得到有偏见的分类器和无偏见的分类器，前者在有偏见的数据集表现更好，后者在无偏见的分类器上表现更好。

## 2021-4-5
### Config2Spec: Mining Network Specifications from Network Configurations
#### Rüdiger Birkner，Dana Drachsler-Cohen，Laurent Vanbever，Martin Vechev，ETH Zürich，Technion

* 论文主要内容：提出了新的可自动生成网络说明的工具，主要利用数据面分析和控制面验证的方法精确快速地筛选可支持规则
* 设置预测器，用来判断每次运行时选用哪种方法来提升效率，通常首先采用数据面分析，后使用控制面验证
* 提出基于规则集合的环境选取方式，在数据面分析部分以更少的环境排除更多的规则
* 利用预先筛选和组合机制，在控制面分析部分大幅度提升效率
* 同时利用数据面分析和控制面验证两种方法保证了最终结果的准确性；基于拓扑学的一系列改进方法进一步提升运行速度

## 2021-4-12
### Tourgether: Exploring Tourists’ Real-time Sharing of Experiences as a Means of Encouraging Point-of-Interest Exploration
#### YUNG-JU CHANG, CHU-YUAN YANG, YING-HSUAN KUO, WEN-HAO CHENG, CHUN-LIANG YANG, FANG-YU LIN, I-HUI YEH, CHIH-KUAN HSIEH, CHING-YU HSIEH, YU-SHUEN WANG

* 论文主要内容：开发了Tourgether APP，旨在利用人们旅行过程中的实时分享来促进对景点的探索，并做了相关实验验证其有效性
* 分析总结现有旅行、社交APP的不足之处：热门景点总是被推荐到首页，导致热门景点总是被很多人参观，而小众景点没有被发现的机会；社交APP许多照片并不是实时的。
* 开发Tourgether APP，用户可以在旅行的同时实时地在上面打卡，也能够收到别人的打卡通知，让用户了解到附近的热门/好玩/新的景点。
* 做了两大组实验
  两大组实验地点均为台北淡水，提前从社交网站和旅游app上收集大大小小的旅游景点并设置标志到APP中。
  * 第一大组：分为两天进行，两天条件基本一致。人们使用Tourgether进行4小时的地区旅游。实验人员收集打卡和行程信息，以打卡计划之外的景点数量作为因变量作回归分析，结合景点的受欢迎 
    程度，有以下结论：
    1. 打卡越多的人会去更多的非计划景点；
    2. 打卡和查看打卡越多，去的景点里面，不在计划中的小众景点就越多，人们的参观就越多样化，而不仅仅是那些热门景点。这说明了实时分享能够吸引人们去小众景点。
  * 第二大组：同样分为两天进行。每天内又分为两个组：实验组和对照组。对照组的APP没有打卡、查看打卡功能。这次以“计划之外的打卡景点”作为因变量，不结合景点的受欢迎程度，得到了以下结论：
    1. 发现实验组的人会去更多“不在计划之中”的景点，包括数量上和比例上。
    2. 如果一个人本身就打算参观很多景点，那么实时分享带来的影响会更大。
    3. 本来就不怎么做旅行计划的人，有更高的可能性将打卡转化为真正的visit。
* 讨论了实验的局限性：样本小、旅行地点单一、旅客容易受到时间的限制而改变旅行的计划等；用户仅仅局限于【常使用社交媒体】的【步行旅行者】
* 论文中值得学习的地方：思路角度比较新颖，能够洞察当下应用软件的不足之处并提出解决方案。

## 2021-4-19
### DynamIPs: Analyzing address assignment practices in IPv4 and IPv6
#### Ramakrishna Padmanabhan，John P. Rula，Philipp Richter

* 论文主要内容：使用RIPE数据集和CDN数据集，对双栈模式下，设备ipv4和ipv6地址变化的时空特征进行了研究。
* 时间上，相比较于ipv4，ipv6地址显示出更加久的生命周期
  * 使用了带权重的累积分布图
* 空间上，ipv6的地址特征集中在地址前缀，多为64/56/48位
* 结论：传统的主机“名声”记录、地理位置查询、主动数据探测，在ipv6下均是可实行的，且更应该关注本文提到的ipv6的时空特性上。

## 2021-4-26
### Social Factors in Closed-Network Content Consumption
#### Parisa Kaghazgaran, Maarten Bos, Leonardo Neves and Neil Shah

* 论文主要内容:利用snapchat数据，研究了closed-network中的内容消费（content consumption）行为。
* closed-network 不同于open-network的意义：更能反映用户与亲密朋友的互动，但这方面研究很少。
* 提出并解答了三个问题：
  * RQ1 用户对不同发送者的内容消费行为是否有不同？
  * RQ2 这些行为是否能用社会学因素（social factors）来解释？
  * RQ3 我们能不能用这些social factors来预测未来的内容消费行为？
    * 用处：给用户展示好友的内容时候进行排序之类，提升用户体验。
* 研究分析结果：
  * 用户对好友的内容消费是高度偏斜的。
  * 用户的偏好和 engagement-based social factors（如过往的chat/snap/storie的频率/总量）是正相关的，但network-based factors（如成为好友的时间、共同好友的数量）关系不大。
  * 在预测任务中，同样是engagement-based social factors比较有用，network-based factors的作用几乎没有。

## 2021-05-04
### Modeling Extreme Events in Time Series Prediction
#### Daizong Ding, Mi Zhang, Xudong Pan, Min Yang, Xiangnan He
* 论文针对时序数据预测中的极端事件导致欠拟合或是过拟合的现象，提出了基于记忆网络的神经结构以及一种全新的损失函数，并且通过实验验证了模型各部分的有效性。
* 基于记忆的神经结构
  * 目的是为了记忆历史事件中发生过的极端事件
  * 在$t$时刻，得到最初时刻到t时刻每个时间窗口的GRU的嵌入以及每个时间窗口之后是否出现了极端事件（-1,0,1）
  * 基于每个时间窗口的嵌入计算一个注意力分数，与窗口之后是否出现极端事件相乘，得到极端事件指示器$u_t$
  * 将$u_t$与$t$时刻的GRU的输出相加得到模型最后的输出
* 极值损失 EVL
  * 通过真实数据分布的重尾分布，对数据的尾部进行建模
  * 将尾部的模型与极端事件指示器$u_t$结合得到EVL

## 2021-05-17
### Knowing your FATE: Friendship, Action and Temporal Explanations for User Engagement Prediction on Social Apps
#### Xianfeng Tang, Yozen Liu, Neil Shah, Xiaolin Shi, Prasenjit Mitra, Suhang Wang
* 论文主要研究了在社交应用的快速增长和普及背景下，如何更好地进行社交网络应用的可解释用户参与度预测。
  * 首先，基于对未来指标的预期，为各种业务场景提出了灵活可变的用户参与度定义。
  * 接下来，设计了一个端到端的神经框架“FATE”，它包含了三个影响用户参与度关键因素：友谊、用户行为和时间动态，以实现可解释的参与度预测。FATE使用基于张量的图形神经网络(GNN)、LSTM和混合注意机制，该机制优点：
    * 提供基于不同特征类别的学习权重的可解释的预测；
    * 降低网络复杂性；
    * 提高预测精度和训练、预测的性能。
* 在Snapchat的两个大规模数据集上进行了实验，其中FATE的性能优于最先进的方法，误差约为10%，运行时间减少约20%。
* 评估了来自FATE的解释，显示出很强的定量和定性性能。

## 2021-05-24
### Ghost Calls from Operational 4G Call Systems: IMS Vulnerability, Call DoS A!ack, and Countermeasure
#### Yu-Han Lu, Chi-Yu Li, Yao-Yu Li, Sandy Hsin-Yu Hsiao，Tian Xie, Guan-Hua Tu，Wei-Xun Chen
* 论文主要研究了4G通讯下手机受到攻击的可能性，提出了IMS系统的一些缺陷，并给出解决方案。
* 论文认为IMS系统目前有三大缺点：
  * 不具有app level的数据源验证机制；
  * 允许caller并行发送通话请求；
  * callee可能会卡在通话过程当中。
* 利用多台设备和编写的app，验证了这三个问题确实存在。
* 对现有设备进行了attack，发现attack成功概率达到99.0%；发现在attack的同时还能观测到victim的当前状态。
* 对设备是否能被attack进行预测，准确率在96%以上。

## 2021-5-31
### millions-of-tiny-databases
#### Marc Brooker, Tao Chen, Fan Ping

- 论文主要针对旧有的分布式数据库模型提出了一种新的模型，以求保持availability的同时，减小blast radius(损坏半径)。
- 该分布式系统将client、primary、replica等多个node置于同一个cell内，用key/value的方式组织管理不同的cell。实验显示，cell中node的数目和availability是一个权衡。
- 这样的设计模式使得blast radius得以减少，更加容易发现bug，减少过载问题。