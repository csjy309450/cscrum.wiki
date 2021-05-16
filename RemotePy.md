RemotePy
==

> A tool for running python shell on remote server
>
> 远程调用python脚本的服务端程序

[TOC]

## 1 系统设计

1. 通讯模块
3. 命令执行模块

## 2 模块设计

### 2.1 通讯模块

通讯模块主要分为 **cmd请求输入服务** 和 **cmd执行结果输出流服务** 两个子模块，其中cmd请求输入服务用于接收用户的请求。

> 通信协议：

```java
-----------------------------------------
GET /scservice/subscribe #订阅脚本服务请求
req:
None.

res:
{
  "session_key": "xxxx",
  "ip": "192.168.0.1",
  "port": ""
}
-----------------------------------------
POST /scservice/input #执行命令请求
req:
{
  "session_key": "xxxx",
  "input": "print(\"hello world!\\n\")"
}

res:
{
  "status": 0
}
```

> 通讯时序：

![1621152027842](images/1621152027842.png)

> 流程说明：

1. InputServer接收到客户端的/scservice/subscribe请求，启动CmdRunner线程用于执行python脚本，并告知客户端输出流服务器ip和端口；
2. 当接收到客户端/scservice/input请求时，解析出命令并投递到输入消息队列中等待CmdRunner执行；
3. CmdRunner线程从输入消息队列取出一条脚本并执行，将执行结果存放到输出消息队列；
4. OutputServer从输出消息队列取数据，通过TCP推送到客户端。

> InputService流程图：

![1621153246171](images/1621153246171.png)

![1621153018326](images/1621153018326.png)

> OutputStreamService流程图：

![1621153217720](images/1621153217720.png)

### 2.2 命令执行模块

用户发送subscribe请求后，就启动脚本执行线程，并重定向该线程的输出到特定输出缓冲区

1. 输出重定向模块
2. python cmd交互模块
3. shell交互模块

需要设计shell交互模块用于和os shell交互，封装常用的命令

> python脚本执行流程：

![1621153264111](images/1621153264111.png)