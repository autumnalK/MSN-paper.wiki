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