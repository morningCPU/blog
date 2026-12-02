+++
author = "morningCPU"
title = "深度学习-归一化"
description = "归一化知识点"
date = 2026-11-28T21:15:09+08:00

readingtime = false

categories = ["深度学习"]
tags = ["深度学习"]

slug = "013"

series = []
aliases = []

draft = false
+++

## 深度学习-归一化

## 1. 作用

一个合理的初始化知识让第一层的训练合理，但是模型后的话，权重在更新，激活分布也在漂移，不能够保证下面的训练也是稳定的

## 2. 实现

归一化的作用就是把数据的均值拉回0，标准差拉回1

![1795872670306](assets/1795872670306.png)

要注意，这个公式在统计学里面其实是叫标准化
统计学里面的归一化其实是把数值的区间 $min-max$ 放到 0-1
但是深度学习里面的归一化(Normalization)就是统计学里面的标准化了(论文都这么说) 

## 3. 批归一化

BN Batch Normalization

![1795873387864](assets/1795873387864.png)

对一批数据求均值和方差用于Normalization

![1795873495171](assets/1795873495171.png)

**那在推理的时候只有一条数据啊，这怎么算均值和方差**

在训练的过程中同时会计算一个全局均值和全局方差
$$
\mu_{\text{running}}
=(1-m)\mu_{\text{running}}+m\mu_{\text{batch}}\\
\sigma^2_{\text{running}}
=(1-m)\sigma^2_{\text{running}}
+m\sigma^2_{\text{batch}}
$$
和momentum优点相同，m时超参数，一般的取值是0.1
下标为batch就是当前batch计算的

**注意BN要放在激活函数之前**

并且这里要注意一个问题，线性层的偏置因为在BN这里会减去均值
$\hat z = \frac{z-\mu}{\sqrt{\sigma^2+\epsilon}}
=\frac{(Wx+b)-\big(\mathbb{E}[Wx]+b\big)}{\sqrt{\sigma^2+\epsilon}}
=\frac{Wx - \mathbb{E}[Wx]}{\sqrt{\sigma^2+\epsilon}}$

可以看到这个b消失了
但是原本的这个偏置可以用BN的 $\beta$ 替代
所以在使用BN的情况下线性层的偏置就没有必要了

## 4. 层归一化

LayerNorm LN

![1795875875298](assets/1795875875298.png)

对于序列化数据来说，没有什么特征不特征的，自然就不能有特征统计量了，所以就同一样本内部跨所有特征维度做归一化

## 5. GroupNorm

把通道分成若干组，每组内一起计算(就是里面所有的数放一起算)

## 6. RMSNorm

$$
y_i=\frac{x_i}
{\sqrt{\frac{1}{d}\sum_{j=1}^{d}x_j^2+\epsilon}}
\gamma_i
$$

LN的简化，去掉了减去均值这个步骤，并且除以的是均方根
效果和LN相当甚至更好

