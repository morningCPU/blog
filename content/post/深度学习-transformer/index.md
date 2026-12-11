+++
author = "morningCPU"
title = "深度学习-transformer"
description = "transformer相关知识点"
date = 2026-12-03T12:06:26+08:00

readingtime = false

categories = ["深度学习"]
tags = ["深度学习"]

slug = "023"

series = []
aliases = []

draft = false
+++

# 深度学习-Transformer

## 1. 基础概念

(1) 标量、向量、矩阵、张量

(2) 张量的加法、点积、矩阵乘法

(3) Embedding

(4) Encoder-Decoder

(5) Seq2Seq

(6) Attention

(7) Softmax

(8) 线性变换

(9) 激活函数

(10) FNN

(11) 残差连接

(12) 归一化

## 2. 整体架构

整体是一个Encoder-Decoder架构

**(1) Embedding**
转换输入
将原本的Token经过Input Embedding转换成向量表示

**(2) Encoder**
对训练数据进行学习
为每个输入Token生成包含上下文信息的表示

**(3) Decoder**
读取Encoder输出，结合已生成的目标前缀，产生当前位置的隐藏表示

**(4) Linear**
映射到词表，为每个候选token打分

**(5) softmax**
转换为概率

**(6) 预测下一个**

### 2.1 Positional Encoding

为Token加入位置信息

因为Transformer对于输入不是按序列一个一个，所以每一个词的在整个句子中的位置信息丢失
所以需要单独对位置做编码，并直接加到对应Token的Embedding上
![1796461845050](assets/1796461845050.png)

![1796991966261](assets/1796991966261.png)

**实现方法**

**(1) 正弦和余弦**




### 2.2 Self-Attention

![1796462177552](assets/1796462177552.png)

![1796462207941](assets/1796462207941.png)

每个Token都以自己为Query对全序列进行查询
同一层各个位置的计算不需要等待前一个位置的结果，可以组织成矩阵乘法并行完成

### 2.3 Multi-Head Attention

从多个表示空间提取信息
用多组不同的参数对同一段输入进行映射，让多个注意力头分别从不同的表示空间提取信息，最后再将各个Head的结果拼接并融合

### 2.4 LayerNorm

归一化具体要哪个方向主要是看哪些数据之间具有可比较的共性

### 2.5 FNN

![1796462711691](assets/1796462711691.png)

### 2.6 Masked Self-Attention

增加因果掩码，让每个位置只能关注自己以及自己前面的位置

### 2.7 Cross-Attention

让Decoder 查询 Encoder

+ 训练是并行的，生成还是串行的

## 3. Attention

### 3.1 是什么

是一种计算序列中不同位置Token之间的匹配关系，再按照匹配程度读取并汇总信息，为每个Token生成新的上下文表示的方法

![1796563348765](assets/1796563348765.png)













