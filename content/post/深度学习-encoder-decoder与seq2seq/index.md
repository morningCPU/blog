+++
author = "morningCPU"
title = "深度学习-Encoder-Decoder与Seq2Seq"
description = "Encoder-Decoder与Seq2Seq"
date = 2026-12-02T21:43:25+08:00

readingtime = false

categories = ["深度学习"]
tags = ["深度学习"]

slug = "021"

series = []
aliases = []

draft = false
+++

# 深度学习-Encoder-Decoder与Seq2Seq

## 1. RNN的问题

能够解决Seq2One的任务，但是不能解决Seq2Seq的任务

> 不如对于机器翻译这个任务
> 序列的长度和顺序等都可能发生变化

模型需要让输入序列与输出序列拥有彼此独立的长度和时间轴

![1796219630273](assets/1796219630273.png)

## 2. Seq2Seq工作流程

1. 编码：读取全部输入Token,得到最终上下文c
2. 初始化：用c初始化解码器状态s0
3. 起步：接收`<BOS>`,预测第一个目标Token
4. 接力：预测结果作为下一步输入
5. 自回归：不断重复，持续向后生成
6. 停止：输出`<EOS>`或达到上限

![1796220799793](assets/1796220799793.png)

**对于解码器的训练**
Teacher Forcing
模型训练不能用自身的预测结果作为输入，不然一旦预测错了，会让错误越来越大
每一次的输入直接使用正确的答案就好

**输入顺序反转**
缩短依赖路径

![1796221120214](assets/1796221120214.png)

![1796263073983](assets/1796263073983.png)

**问题**
1.训练无法并行
2.整个输入还是压缩进了一个固定长度的向量

