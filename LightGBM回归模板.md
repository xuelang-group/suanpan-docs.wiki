### LightGBM原理

LightGBM是一个用于梯度增强机器学习的开源框架。默认情况下，LightGBM将训练一个梯度增强决策树(GBDT)，但它也支持随机森林、DART回归树和基于梯度的单边抽样(Goss)。
该框架速度快，专为分布式训练设计。它支持大规模的数据集和GPU上的训练。在许多情况下，LightGBM被发现比XGBoost更精确、更快，尽管这与需要解决的问题有关。
LightGBM和XGBoost都得到了广泛的应用，并提供了高度优化的、可伸缩的和快速的梯度增强机(GBMs)实现。

### Gradient Boosting原理

在考虑集成学习时，主要有两种方法:bagging和boosting。bagging包括对许多独立模型的训练，并通过某种形式的聚合(平均、投票等)将它们的预测组合起来。bagging的一个例子是随机森林。
boosting按顺序训练模型，其中每个模型都从前一个模型的错误中学习。从一个弱基模型开始，对模型进行迭代训练，每个模型都加入到前一个模型的预测中，从而产生一个较强的整体预测。
### 模板流程

![image](https://user-images.githubusercontent.com/31135695/61505082-31032880-aa10-11e9-8d60-85fe364b2932.png)

### 参数设置
**数据拆分(CSV)**：数据1比重:0.2 数据2比重:0.8

![image](https://user-images.githubusercontent.com/31135695/61769468-f38e0900-ae1c-11e9-8ad5-f1cef61e6cc5.png)

**K折交叉验证（KFold）**：nSplits:3

![image](https://user-images.githubusercontent.com/31135695/61769515-1cae9980-ae1d-11e9-9f3a-22ad3c2e7721.png)

**网格搜索（GridSearchCV）**：Param Grid:{"n_estimators":[100,200,500,1000]}  记分函数:r2

![image](https://user-images.githubusercontent.com/31135695/61769538-3223c380-ae1d-11e9-9dd5-2d20e7331418.png)

### 字段选择
**特征字段**: CRIM,ZN,INDUS,CHAS,NOX,RM,AGE,DIS,RAD,TAX,PTRATIO,B,LSTAT

**标识字段**: MEDV

![image](https://user-images.githubusercontent.com/31135695/61769642-84fd7b00-ae1d-11e9-9153-0863c44a83f6.png)

_参数设置与字段选择根据不同的数据集灵活设置_