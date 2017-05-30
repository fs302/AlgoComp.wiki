
## 赛题建模

### 题目描述

基于广告转化数据训练转化率预估模型(pCVR，Predicted Conversion Rate)，在广告排序中引入pCVR因子优化广告投放效果，提升ROI。

以移动App广告为研究对象，预测App广告点击后被激活的概率：

pCVR=P(conversion=1 | Ad,User,Context)

即给定广告、用户和上下文情况下广告被点击后发生激活的概率。

### 训练数据

数据收集周期：2周内随机抽样（维度：App和用户）

每一条训练样本即为一条广告点击日志(点击时间用clickTime表示)，样本label取值0或1，其中0表示点击后没有发生转化，1表示点击后有发生转化，如果label为1，还会提供转化回流时间(conversionTime，定义详见“FAQ”)。

数据字段：账户ID、推广计划ID、广告ID、素材ID、APPID、APP分类、App平台、用户信息、上下文信息

| File | 备注 | 基本信息 |
| --- | --- | --- |
| user.csv | 用户维表 | 2,805,119行 |
| user_installedapps.csv | 用户已安装的APP | 84,039,010行 |
| user_app_actions.csv | 用户App安装流水文件 | 6,003,472行 |
| app_categories.csv | App特征文件 | 217,042行 |
| ad.csv | 广告特征文件 | 6,583行 |
| position.csv | 广告位特征文件 | 7,646行 |

广告主 - 广告 - 广告位 - 用户

![relation](http://7lrwig.com1.z0.glb.clouddn.com/FullSizeRender%202.jpg)

广告主投放APP广告，以特定的素材在特定的位置展示后，用户产生了点击，最终有没有转化。

### 测试数据

从训练数据时段随后1天(即第31天)的广告日志中按照与训练数据同样的采样方式抽取得到

输入字段：instanceID，-1，clickTime，creativeID，userID，positionID，connectionType，telecomsOperator

-1 代表待预测

### 评估方式

通过Logarithmic Loss评估(越小越好)，公式如下：

![logarithmic](http://7lrwig.com1.z0.glb.clouddn.com/logerror.jpg)


其中，N是测试样本总数，yi是二值变量，取值0或1，表示第i个样本的label，pi为模型预测第i个样本 label为1的概率。

## 数据处理

![dataFlow](http://7lrwig.com1.z0.glb.clouddn.com/DataFlow.jpg)

## 数据分析

https://github.com/fs302/AlgoComp/wiki/DataAnalysis

## 特征

https://github.com/fs302/AlgoComp/wiki/FeatureEngineering

## 模型尝试

* LR
* GBDT+LR