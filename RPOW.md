# RPOW

## 挖矿

当链上地址拥有真实身份后，也就意味着链上地址是稀有的。通过矿工签名构造前向相关的VRF（可验证随机函数），结合BFT移动检查点机制，保证了主链的高效性，同时赋予了交易的最终确认性，平均25s内即可完成交易的最终确认。类似于常见的POS算法，RPOW算法移除了算力竞争，避免资源浪费，降低了对节点性能的要求。由于一个真实身份只会对应一个挖矿地址，在保证交易性能的前提下，真正做到了“1 person 1 vote”的去中心化区块链系统。

## RPOW简介

RPOW共识算法是基于POW算法进行的优化，目前实现的基本结构是对区块头部分信息用矿工的私钥进行签名截取，得到特殊字段MinerTag，MinerTag与矿工的coinbase地址二进制字符串匹配个数达到一定阈值后，获得难度降低。
矿工参与挖矿，必须进行注册。为了测试方便和用户使用，**如果是链上无注册矿工时，任何人都可以参与挖矿**。且目前没有要求挖矿地址必须是主地址。

## RPOW 挖矿

### 账户解锁

使用所给密码解锁 Keystore 中的账户。

解锁的格式如下，密码和解锁时间是可选的。

|  Client  | Method                                                       |
| :------: | :----------------------------------------------------------- |
| Console  | personal.unlockAccount(address, passphrase, duration)        |
| JSON-RPC | {"method": "personal_unlockAccount", "params": [address, passphrase, duration]} |

##### Example

```javascript
> personal.unlockAccount(use.coinbase, passphrase, 500)
true
```



#### 矿工注册

测试网中，不需要进行矿工注册，任何人都可以参与挖矿。

如果需要注册矿工，则向矿工注册合约发起注册申请，矿工发送一笔注册交易。

|  Client  | Method                                                       |
| :------: | :----------------------------------------------------------- |
| Console  | use.minerRegister({from: address})                           |
| JSON-RPC | {"method": "use_minerRegister", "params": [{from: address}]} |

##### Example

```javascript
> use.minerRegister({from: address})
```



#### 开启挖矿

主网中挖矿需要注册矿工 身份，测试网中不需要注册就能挖矿。

开启 CPU 挖矿，可以选择填入开启挖矿的线程数。

| Client   | Method                                        |
| -------- | --------------------------------------------- |
| Console  | miner.start(threads number)                   |
| JSON-PRC | {"method": "miner_start", "params": [number]} |

##### Example

```javascript
> miner.start(2)
```



#### 停止挖矿

停止 CPU 挖矿。

| Client   | Method                                 |
| -------- | -------------------------------------- |
| Console  | miner.stop()                           |
| JSON-PRC | {"method": "miner_stop", "params": []} |

##### Example

```javascript
> miner.stop()
true
```



#### 矿工注销 

与矿工注册相对应，如果需要注销矿工操作，需要向矿工注册合约发起注销申请，同样是发送一笔交易。

| Client   | Method                                                       |
| -------- | ------------------------------------------------------------ |
| Console  | use.minerUnRegister({from: address})                         |
| JSON-PRC | {"method": "use_minerUnRegister", "params": [{from: address}]} |

##### Example

``` javascript
> use.minerUnRegister({from: address})
```
---
