# UseChain Mainnet 用户操作手册

### 源码安装

1）Install git

​	CentOS:

```
	$ sudo yum install git
```

​	Ubuntu：

```
	$ apt-get install git
```

​	Mac:

```
	 $ brew install git
```

​	Windows: Download [git](https://git-scm.com/download) and double-click


2）Install golang
	Install latest distribution of Go if you don't have it already.
	Download [golang](https://golang.org/dl/).

	Microsoft Windows	

```
		Download version: 
				go1.12.1.windows-amd64.msi
		Set environment variables of golang：
				c:\Users\xxx> mkdir {GOPATH}
				c:\Users\xxx> set "GOPATH={GOPATH}"
				c:\Users\xxx> set "Path={GOPATH}\bin;%Path%"
```

​	Apple macOS

```
		Download version: 
				go1.12.1.darwin-amd64.tar.gz
		Decompression:
				tar -C /usr/local -xzf go1.12.1.darwin-amd64.tar.gz
		Set environment variables of golang：
				//编辑~/.bash_profile文件
				localhost:~ zxy$ vim ~/.bash_profile
				//在~/.bash_profile文件中添加以下2条命令
				export GOROOT=/usr/local/go
				export PATH=$PATH:$GOROOT/bin
				//使配置生效
				localhost:~ zxy$ sorce ~/.bash_profile
```

​	Linux

```
		Download version: 
				sudo tar -C /usr/local -xzf go1.12.1.linux-amd64.tar.gz
			Set environment variables of golang：
				//编辑~/.bashrc文件
				$ vim ~/.bashrc
				//在~/.bashrc文件中添加以下4条命令
				export GOROOT=/usr/local/go
				export GOBIN=$GOROOT/bin
				export PATH=$PATH:$GOBIN
				export GOPATH=/home/node/go
				//使配置生效
				$ sorce ~/.bashrc
```

3）Download the source from github

```
	$ git clone https://github.com/usechain/go-usechain.git
```

4）Compile the source code

```
	$ cd go-usechain
	$ make used
```

5）Run the program

```
	$ ./build/bin/used console
```

### 身份认证

#### 1.用户首先通过命令行入个人信息

```
./build/bin/used verify
```

按照提示顺序输入身份信息，目前证件类型仅支持身份证

信息填写可参考身份[字段设置](https://note.youdao.com/ynoteshare1/index.html?id=49f9b99b3092f083542b6664944f71b6&type=note#/)

#### 2.提交认证信息到 CA 服务器

个人信息文件将会存储在 ~/.usechain/ 目录下，需要手动将其覆盖该目录下的 userData.json

```
./build/bin/used verify --info=userData.json --photo="1.jpg;2.jpg"
```

目前用户信息文件需命名为userData.json，photo是认证的照片，向服务端申请证书，返回idKey

#### 3.用户下载证书

```
./build/bin/used verify --query=idKey(idkey为第二部返回的idkey字段，idkey长度以及样式示例：f4621755c9aeb9b763c3f015cc5bf52f)
```

#### 4.建立新账户，解锁新账户

```
personal.newAccount("password")
personal.unlock(use.account[0], "password", 0)
```

#### 5.注册身份

```
use.sendCreditRegisterTransaction({from:use.accounts[0],to:"0xfffffffffffffffffffffffffffffffff0000001",gas:3000000, gasPrice:10000000000})
```

其中 0xfffffffffffffffffffffffffffffffff0000001 为身份认证合约地址，use.accounts[0]为用户需要认证的地址

用户的证书和userData需放到家目录的.usechain下。

#### 6.查看是否认证成功

```
use.getCertifications(use.accounts[0])
```

若返回值为1，则身份认证通过；返回值为0，代表身份认证尚未完成或者认证失败

### 注册矿工

需要注意注册成为矿工必须是主地址且认证审核通过

#### 1.查看主地址是否验证通过

```
use.getCertifications(use.coinbase)
```

#### 2.矿工注册交易

矿工注册交易，必须缴纳50USE作为矿工押金

```
use.minerRegister({from:use.accounts[0]})
```

或者

```
use.sendTransaction({from:use.accounts[0],to:"0xfffffffffffffffffffffffffffffffff0000002",value:web3.toHui(50, "use"),data:"0x819f163a", gas:2000000, gasPrice:20000000000})
```

#### 3.查看是否注册矿工成功

```
use.isMiner(use.accounts[0])
```

若返回值为1，则矿工注册通过；返回值为0，代表注册尚未完成或者注册失败

#### 4.矿工开启挖矿

```
miner.start()
```

#### 5.取消成为矿工交易

```
use.minerUnRegister({from:use.accounts[0]})
```

### 发送普通交易

```
use.sendTransaction({from:use.accounts[0],to:"address",value:15000000000000000000})
```