### 模板流程

![image](https://user-images.githubusercontent.com/31135695/61505082-31032880-aa10-11e9-8d60-85fe364b2932.png)

### 参数设置
**数据拆分(CSV)**：数据1比重:0.2 数据2比重:0.8

**K折交叉验证（KFold）**：nSplits:3

**网格搜索（GridSearchCV）**：Param Grid:{"n_estimators":[100,200,500,1000]}  记分函数:r2

### 字段选择
**特征字段**: CRIM,ZN,INDUS,CHAS,NOX,RM,AGE,DIS,RAD,TAX,PTRATIO,B,LSTAT

**标识字段**: MEDV

_参数设置与字段选择根据不同的数据集灵活设置_