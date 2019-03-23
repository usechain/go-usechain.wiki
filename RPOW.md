# RPOW

## 简介

当链上地址拥有真实身份后，也就意味着链上地址是稀有的。通过矿工签名构造前向相关的VRF（可验证随机函数），结合BFT移动检查点机制，保证了主链的高效性，同时赋予了交易的最终确认性，平均25s内即可完成交易的最终确认。类似于常见的POS算法，RPOW算法移除了算力竞争，避免资源浪费，降低了对节点性能的要求。由于一个真实身份只会对应一个挖矿地址，在保证交易性能的前提下，真正做到了“1 person 1 vote”的去中心化区块链系统。

## 算法概述

基于身份认证系统的基础之上， Usechain与其他公链系统最大的区别在于链上身份是稀有的，且在最理想的情况下，每一个真实有效的身份只会对应一个挖矿的主地址。参与挖矿的身份数量能否作为类似“权益”的凭据？通过链上身份的签名产生前向相关的伪随机数，挑选出矿工进行出块，通过身份支持进行主链的分叉裁剪。

### 基本算法思路
算法主要分为两大部分：VRF算法和移动检查点机制

#### VRF算法
r代表区块高度，Qr为第r个区块的特殊数据，计算公式为

![](https://raw.githubusercontent.com/wiki/usechain/go-usechain/formula1.jpg)

其中为r-1区块的矿工地址, 为r-1区块矿工用自己的私钥对进行签名产生的签名数据。

![](https://raw.githubusercontent.com/wiki/usechain/go-usechain/pic1.jpg)

* 伪随机数产生过程
当区块r-1被打包广播至全网时，所有的矿工计算得到当前区块的Qr值，假使所以的矿工都是在一个有序的集合中且具有连续各不相同的ID信息，总数为N。通过公式

![](https://raw.githubusercontent.com/wiki/usechain/go-usechain/formula2.jpg)

算出本轮获得出块权的矿工ID_Target, 由此ID的矿工进行本轮的出块。考虑此ID的矿工不在线或者网络延时导致的数据延迟，在等待nλ时间后，ID_nλ的矿工可以有权利出块。其中

![](https://raw.githubusercontent.com/wiki/usechain/go-usechain/formula3.jpg)

#### 移动检查点机制

