# Runing in Docker

Pull docker image, run this command:
```shell
docker pull usechain/used-go
```

Start a node with:
```shell
docker run -it -p 40404:40404 usechain/used-go
```

To start a node that runs the JSON-RPC interface on port 8848, run:
```shell
docker run -it -p 8848:8848 -p 40404:40404 usechain/used-go --rpc --rpcaddr "0.0.0.0"
```

**WARNING: This opens your container to external calls. "0.0.0.0" should not be used when exposed to public networks**

To use the interactive JavaScript console, run:
```shell
docker run -it -p 40404:40404 usechain/used-go console
```

To start a node that run with moonet network, run:
```shell
docker run -it -p 40404:40404 usechain/used-go --moonet
```

# Using Data Volumes
To persist downloaded blockchain data between container starts, use Docker data volumes. Replace /path/on/host with the location you want to store the data in.
```shell
docker run -it -p 40404:40404 -v /path/on/host:/root/.usechain usechain/used-go
```