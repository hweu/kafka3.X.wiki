# kafka入门
## 安装与启动
### 官网下载：https://kafka.apache.org/downloads
### 修改config/server.properties
* broker.id=0  唯一标识
* log.dirs=E:\kafka\kafka-logs  存储数据
* zookeeper.connect=localhost:2181/kafka  
* 启动zookeeper
* 打开cmd，进入kafka安装目录，执行：
* .\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
* 启动kafka
* 再打开一个cmd，进入kafka安装目录，执行：
* .\bin\windows\kafka-server-start.bat .\config\server.properties  
