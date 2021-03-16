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