# Usechain 地址管理

## 地址

Usechain 中，账户地址分为一次性地址、主地址、子地址。

一次性地址是指用户第一次申请验证地址而产生的中间地址，一次性地址发送交易同时带着用户的身份证书到身份验证合约中进行验证。每个用户只能产生一个一次性地址。一次性地址除了做验证交易，无法进行其他交易，也无法接收虚拟货币。

主地址是指以一次性地址作为父地址而产生的从地址，每个一次性地址仅能产生一个主地址，也意味着每个用户只能拥有一个主地址。主地址可以用于参与挖矿、社区投票等功能。

子地址是指以主地址或者子地址为父地址而产生的从地址，子地址的产生没有限制，任何非一次性地址可以产生无数个子地址。

### 地址文件

每个地址对应公钥和私钥，每个 Usechain 由公钥做 Hash 运算，取公钥 Hash 的后 20 字节，每对公私钥都被加密存储到 Keystore 中。存储地址文件在节点数据存储目录的 keystore 子目录中。

### 创建地址

安装 used 客户端后，可按照如下方式生成地址。

```javascript
$ used account new

Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase: 
Repeat passphrase: 
Address: {5cb3fe4272240e8a0d99fcabf7d4eda213ae0230}
```

##### Console 命令行工具

```javascript
> used --networkid=2 console 2>>usechain.log
```

```javascript
> personal.newAccount()
Passphrase: 
Repeat passphrase: 
"0x9dd3ce8a01c4ec57f7df8afb9052ffa777d609b1"
```

##### 查询账户

```javascript
> eth.accounts
["0xad4ab8ec514f94655c8c350f2c0791c6371b4161", "0xb8f720b0cb6175eb34fc430aa0ccb2c62ae4c052", "0x9dd3ce8a01c4ec57f7df8afb9052ffa777d609b1"]
```

---