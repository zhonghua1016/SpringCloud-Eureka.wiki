

# consul 常用命令
 
1. 启动命令 consul agent -server -bootstrap-expect 3 -data-dir /Users/macbook/Downloads/consuldata -node=s1 -bind=192.168.102.199 -ui-dir ./consul_ui/ -rejoin  -client 0.0.0.0
---
2. 服务注册json配置格式
（‘’‘）
{"service": {
    "name": "account",
    "tags": ["extract", "verify", "compare", "idcard"],
    "address": "10.201.102.198",
    "port": 8071,
    "check": {
        "name": "ping",
        "script": "curl -s localhost:9000",
        "interval": "3s"
        }
    }
}
（’‘’）
---



