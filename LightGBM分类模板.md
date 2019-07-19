### 项目id：3907

![image](https://user-images.githubusercontent.com/31135695/61503858-d23bb000-aa0b-11e9-829e-3f3c87ab9faf.png)

### 参数设置
**数据拆分(CSV)**：数据1比重:0.2 数据2比重:0.8

**K折交叉验证（KFold）**：nSplits:3

**网格搜索（GridSearchCV）**：Param Grid:{"n_estimators":[100,200,500,1000]}  记分函数:accuracy

### 字段选择
**特征字段**: radius_mean,texture_mean,perimeter_mean,area,smoothness_mean,compactness_mean,concavity_mean,concave_points_mean,symmetry_mean,fractal_dimension_mean,radius_se,texture_se,perimeter_se,area_se,smoothness_se,compactness_se,concavity_se,concave_points_se,symmetry_se,fractal_dimension_se,radius_worst,texture_worst,perimeter_worst,area_worst,smoothness_worst,compactness_worst,concavity_worst,concave_points_worst,symmetry_worst,fractal_dimension_worst

**标识字段**: cancer

_参数设置与字段选择根据不同的数据集灵活设置_