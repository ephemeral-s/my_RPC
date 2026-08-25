# my_RPC

一个基于 [muduo](https://github.com/chenshuo/muduo) 网络库和 [jsoncpp](https://github.com/open-source-parsers/jsoncpp) 实现的高性能 C++ RPC 框架，支持 **RPC 远程调用**、**服务注册与发现**、**主题发布/订阅** 三大核心能力。

## 功能特性

- **RPC 远程调用**：支持同步调用、异步调用（`std::future`）、回调三种调用模式
- **服务注册与发现**：内置注册中心，提供服务注册、服务发现、服务上线/下线通知
- **主题发布/订阅**：主题的创建、删除、订阅、取消订阅与消息发布
- **基于 muduo**：非阻塞多线程网络模型，事件驱动，高性能
- **JSON 消息协议**：基于 jsoncpp 的序列化与反序列化，服务参数自动校验
- **C++11**：全套代码使用 C++11 标准编写

## 技术栈 / 依赖

| 组件 | 用途 | 说明 |
| ---- | ---- | ---- |
| muduo | 网络库 | 预编译产物位于 `build/release-install-cpp11/`，源码见 `third/` |
| jsoncpp | JSON 序列化 | 系统库，通过 `-ljsoncpp` 链接 |
| make / g++ | 构建 | C++11 标准 |

## 目录结构

```
my_RPC
├── source/                     # 核心源码
│   ├── common/                 # 基础抽象与公共组件
│   │   ├── abstract.hpp        #   消息/协议/连接/服务器 抽象基类
│   │   ├── message.hpp         #   具体消息类型（请求/响应/服务/主题）
│   │   ├── dispatcher.hpp      #   消息分发器
│   │   ├── detail.hpp          #   日志宏、JSON 序列化、UUID
│   │   ├── fields.hpp          #   字段常量、消息类型/错误码枚举
│   │   └── net.hpp             #   基于 muduo 的网络层封装
│   ├── server/                 # 服务端
│   │   ├── rpc_server.hpp      #   RPC 服务器（支持服务注册）
│   │   ├── rpc_registry.hpp    #   注册中心（服务注册/发现/下线）
│   │   ├── rpc_router.hpp      #   RPC 路由（参数校验与分发）
│   │   └── rpc_topic.hpp       #   主题服务器
│   ├── client/                 # 客户端
│   │   ├── rpc_client.hpp      #   RPC 客户端门面
│   │   ├── rpc_caller.hpp      #   同步/异步/回调调用实现
│   │   ├── rpc_registry.hpp    #   注册/发现客户端
│   │   ├── rpc_topic.hpp       #   主题客户端
│   │   └── requestor.hpp       #   请求发起与响应匹配
│   └── test/                   # 测试用例
│       ├── test1/              #   基础 RPC 测试
│       ├── test2/              #   完整流程（注册中心 + RPC 服务 + 客户端）
│       └── test3/              #   主题发布/订阅测试
├── demo/                       # muduo / future / jsoncpp 学习 demo
├── third/                      # 第三方源码包（muduo 源码）
├── build/                      # 构建产物（muduo 头文件与静态库）
└── .gitignore
```

## 编译与运行

项目通过 makefile 构建，链接 `build/release-install-cpp11/` 下预编译的 muduo 静态库与 jsoncpp。

**前置条件**：muduo 已编译到 `build/release-install-cpp11/`，系统已安装 jsoncpp 开发库。

### 运行完整示例（test2）

以 `test2` 为例，需要依次启动三个进程：

```bash
# 1. 编译
cd source/test/test2 && make

# 2. 启动注册中心（端口 8080，提供服务注册与发现）
./reg_server

# 3. 启动 RPC 服务（对外端口 9090，启动时向注册中心注册方法 Add）
./rpc_server

# 4. 运行客户端（通过注册中心发现服务，执行同步/异步/回调三种调用）
./rpc_client
```

> 各测试目录均自带 makefile，使用 `make` 即可构建。

## 使用示例

### 服务端：注册一个 RPC 方法

```cpp
#include "../../common/detail.hpp"
#include "../../server/rpc_server.hpp"

void Add(const Json::Value &req, Json::Value &rsp) {
    int num1 = req["num1"].asInt();
    int num2 = req["num2"].asInt();
    rsp = num1 + num2;
}

int main()
{
    std::unique_ptr<myrpc::server::SDescribeFactory> desc_factory(new myrpc::server::SDescribeFactory());
    desc_factory->setMethodName("Add");
    desc_factory->setParamsDesc("num1", myrpc::server::VType::INTEGRAL);
    desc_factory->setParamsDesc("num2", myrpc::server::VType::INTEGRAL);
    desc_factory->setReturnType(myrpc::server::VType::INTEGRAL);
    desc_factory->setCallback(Add);

    // 对外地址 9090，开启服务注册，注册中心地址 8080
    myrpc::server::RpcServer server(myrpc::Address("127.0.0.1", 9090), true, myrpc::Address("127.0.0.1", 8080));
    server.registerMethod(desc_factory->build());
    server.start();
    return 0;
}
```

### 客户端：三种调用方式

```cpp
#include "../../common/detail.hpp"
#include "../../client/rpc_client.hpp"

void callback(const Json::Value &result) {
    ILOG("callback result: %d", result.asInt());
}

int main()
{
    myrpc::client::RpcClient client(true, "127.0.0.1", 8080);

    Json::Value params, result;
    params["num1"] = 11;
    params["num2"] = 22;

    // 1. 同步调用
    bool ret = client.call("Add", params, result);

    // 2. 异步调用（future 等待结果）
    myrpc::client::RpcCaller::JsonAsyncResponse res_future;
    params["num1"] = 33;
    params["num2"] = 44;
    ret = client.call("Add", params, res_future);
    result = res_future.get();

    // 3. 回调调用
    params["num1"] = 55;
    params["num2"] = 66;
    ret = client.call("Add", params, callback);

    std::this_thread::sleep_for(std::chrono::seconds(1));
    return 0;
}
```

### 主题发布/订阅

```cpp
// 订阅端
auto client = std::make_shared<myrpc::client::TopicClient>("127.0.0.1", 7070);
client->create("hello");
client->subscribe("hello", [](const std::string &key, const std::string &msg) {
    ILOG("收到主题 %s 的消息: %s", key.c_str(), msg.c_str());
});

// 发布端
auto client = std::make_shared<myrpc::client::TopicClient>("127.0.0.1", 7070);
client->create("hello");
client->publish("hello", "Hello World");
```

## 消息类型与协议

消息通过类型字段区分，共三类：

| 消息类型 | 说明 |
| -------- | ---- |
| RPC 请求/响应 | 远程方法调用的请求与结果返回 |
| 主题请求/响应 | 主题的创建/删除/订阅/取消订阅/发布 |
| 服务请求/响应 | 服务注册、服务发现、服务上线/下线通知 |

错误码定义在 `source/common/fields.hpp`，所有异常路径均返回标准错误码，可通过 `errReason()` 获取中文描述。

## 测试用例

| 目录 | 内容 |
| ---- | ---- |
| `test1` | 基础 RPC 通信测试 |
| `test2` | 完整流程：注册中心 + RPC 服务端 + 客户端（同步/异步/回调） |
| `test3` | 主题发布/订阅测试 |
