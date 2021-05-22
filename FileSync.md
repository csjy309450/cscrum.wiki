FileSync
==

> A tool for synchronizing code to remote server.
>
> 远程调用python脚本的服务端程序

[TOC]

## 1 系统架构

1. FileSync服务端
3. FileSync客户端

**名词解释：**

| 缩写 | 说明                            |
| ---- | ------------------------------- |
| SDID | Sync Directory ID，代表同步目录 |

## 2 模块设计

### 2.1 FileSync服务端

通讯模块主要分为 **cmd请求输入服务** 和 **cmd执行结果输出流服务** 两个子模块，其中cmd请求输入服务用于接收用户的请求。

**通信协议：**

```java
-----------------------------------------
POST /filesync/createSyncDirctory #新建同步目录
req:
{
  "org_path": xxx #源主机目录路径
}

res:
{
  "status": 0 #0-成功, 1-无效报文, 2-目录已存在, 3-服务器错误
  "SDID": xxx, #产生新的同步目录ID
}
-----------------------------------------
POST /filesync/destorySyncDirctory #删除同步目录
req:
{
  "SDID": xxx #同步目录ID
}

res:
{
  "status": 0 #0-成功, 1-无效报文, 2-不存在, 3-服务器错误
}
-----------------------------------------
GET /filesync/getAllSyncDirctory #查询同步会话
req:
None

res:
{
  "status": 0 #0-成功, 1-服务器错误
  "dirs": [
    {
    "orig_path": "aaa",
    "SDID": "056cbfd8-7773-11eb-bae0-3c46d899fc43",
    "create_time": "2021-02-25 22:09:06",
    "update_time": "2021-02-25 22:09:06",
    "host": "127.0.0.1:8444"
    }
  ]
}
-----------------------------------------
POST /filesync/getSyncDirectoryMeta #获取指定同步会话的详细信息
req:
{
  "SDID": xxx #同步目录ID
}

res:
>good
{
    "status": 0
    "orig_path": "aaa",
    "SDID": "056cbfd8-7773-11eb-bae0-3c46d899fc43",
    "create_time": "2021-02-25 22:09:06",
    "update_time": "2021-02-25 22:09:06",
    "host": "127.0.0.1:8444",
    "dir_info": []
}

>bad
{"status": 2} #0-成功, 1-无效报文, 2-不存在
-----------------------------------------
POST /filesync/updateFile #文件操作
req:
Content-Type: multipart; boundary=--AAA
Content-Length: xxx

----AAA
Content-Length: xxx

{
  filepath: a/b/ca/sss.txt,
  SDID: xxxx,
  fop: 0, #0-rewrite, 1-append, 2-delete, 3-mkdir
  fstate: 0 #0-finished, 1-unfinished
}
----AAA
Content-Length: xxx

<这里是1.txt文件的内容>
----AAA--

res:
{
  "status": 0 #0-成功，1-失败
}
```

**流程说明：**

1. 获取同步服务器上的所有同步目录；
2. 客户端根据具体需要，选择已有同步目录，或创建新同步目录；
3. 读取指定SDID的详细metainfo，由客户端决定同步那些文件到远端服务器。

**同步业务流程：**

![1621521668118](images/1621521668118.png)

**createSyncDirctory流程：**

![1621521683731](images/1621521683731.png)

**destorySyncDirctory流程：**

![1621521695753](images/1621521695753.png)

**openSyncDirectory流程：**

![1621521706352](images/1621521706352.png)

**closeSyncDirectory流程：**

![1621521823021](images/1621521823021.png)

**uploadFile流程：**

![1621521758032](images/1621521758032.png)

### 2.2 FileSync客户端



## 3 问题&规划&修改记录

### 3.1 问题

### 3.2 规划

### 3.3 修改记录

> [20210520]
>
> 1. 完成 filesync_server 端开发

> [20210522]
>
> 1. 完成filesync_client 端开发