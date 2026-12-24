# message-queue

用 C++ 实现的消息队列学习项目，参考 RabbitMQ 的交换机、队列和绑定机制。生产者把消息发给交换机，服务端按路由键将消息投递到匹配的队列，消费者处理后通过 `basicAck` 确认。

网络通信使用 Muduo，消息和请求使用 Protocol Buffers 编码。服务端用 SQLite 保存交换机、队列和绑定信息，持久化消息按队列写入文件。

## 项目结构

| 目录 | 主要内容 |
| --- | --- |
| `mqserver/` | 服务端入口 `mq_server.cc`，连接和信道管理，交换机、队列、绑定、路由及消息存储 |
| `mqclient/` | 客户端连接和信道接口，发布示例 `publish_client.cc` 与消费示例 `consume_client.cc` |
| `mqcommon/` | 消息定义 `mq_msg.proto`、请求与响应定义 `mq_proto.proto`、日志、线程池和工具类 |
| `mqtest/` | 路由、队列、交换机、消息和连接等模块的测试 |
| `mqdemo/` | Protobuf、SQLite、Muduo、GoogleTest 等独立练习 |
| `mqthird/` | Muduo 源码压缩包、头文件和静态库，以及 Protobuf 源码压缩包 |

## 编译

以下步骤适用于 Ubuntu 22.04 或 24.04 的 x86-64 环境。每个代码块从项目根目录执行。如果已经在服务器上准备好项目，执行 `cd ~/code/message-queue` 即可。首次获取代码时先克隆仓库。

```bash
git clone https://github.com/xcxc061008/message-queue.git
cd message-queue
```

### 1. 安装依赖

```bash
sudo apt update
sudo apt install -y build-essential python3 libboost-dev protobuf-compiler \
  libprotobuf-dev libsqlite3-dev libgtest-dev zlib1g-dev
```

### 2. 编译 Muduo

原有静态库可能与本机编译器的 C++ ABI 或默认 PIE 链接方式不兼容。首次构建时，用仓库中的源码重新生成两个静态库。以下命令先备份原库，再替换 `mqthird/lib/` 下对应的文件。

```bash
mkdir -p build/original-libs
cp -n mqthird/lib/libmuduo_{base,net}.a build/original-libs/
mkdir -p build/muduo
python3 -m zipfile -e mqthird/muduo-master.zip build/muduo
(
  cd build/muduo
  g++ -std=c++11 -DNDEBUG -pthread -I muduo-master -c muduo-master/muduo/base/*.cc
  ar rcs libmuduo_base.a *.o
  mkdir -p net
  cd net
  g++ -std=c++11 -DNDEBUG -pthread -I ../muduo-master -c \
    ../muduo-master/muduo/net/[A-Z]*.cc ../muduo-master/muduo/net/poller/*.cc
  ar rcs ../libmuduo_net.a *.o
)
cp build/muduo/libmuduo_{base,net}.a mqthird/lib/
```

### 3. 生成协议代码并编译程序

仓库中的 `.pb.h` 和 `.pb.cc` 由旧版 Protobuf 生成。使用本机的 `protoc` 重新生成，使代码与已安装的头文件和库匹配。修改 `.proto` 文件后也要重新执行这一步。

```bash
protoc -I mqcommon --cpp_out=mqcommon mqcommon/mq_msg.proto mqcommon/mq_proto.proto

make -C mqserver
make -C mqclient
```

编译得到 `mqserver/mqserver`、`mqclient/consume_client` 和 `mqclient/publish_client`。重新编译会更新已纳入 Git 的静态库和协议生成文件，提交前可用 `git status --short` 查看变化。

## 运行收发示例

在同一台机器上打开三个终端，分别进入项目根目录。客户端连接地址固定为 `127.0.0.1:8085`。服务端监听所有 IPv4 网卡的 TCP 8085 端口，本机演示无需开放公网端口。

**终端 1 启动服务端**

```bash
cd mqserver
./mqserver
```

保持服务端运行。数据目录相对于启动目录，按上述方式启动时，元数据保存在 `mqserver/data/meta.db`，队列消息保存在同目录的 `.mqd` 文件中。

**终端 2 订阅 queue2**

```bash
cd mqclient
./consume_client queue2
```

**终端 3 发布消息**

```bash
cd mqclient
./publish_client
```

两个客户端都会声明主题交换机 `exchange1`，并绑定两个队列。发布端每次发送 12 条消息，按当前绑定规则，`queue2` 能收到其中 11 条。

| 路由键 | 消息内容 | 投递结果 |
| --- | --- | --- |
| `news.music.pop` | `Hello World-0` 到 `Hello World-9` | 匹配 `queue2` 的 `news.music.#` |
| `news.music.sport` | `Hello Bite` | 匹配 `queue2` 的 `news.music.#` |
| `news.sport` | `Hello chileme?` | 两个队列均不匹配 |

`queue1` 的绑定键是 `queue1`，因此用它运行示例时会一直等待。首次运行时，终端 2 应显示类似下面的内容。

```text
consumer1消费了消息：Hello World-0
...
consumer1消费了消息：Hello World-9
consumer1消费了消息：Hello Bite
```

消费者会持续等待新消息。结束演示时，在终端 2 和终端 1 分别按 `Ctrl+C`。

## 运行路由测试

以下命令只编译路由测试，检查路由键、绑定键和三种交换机的匹配规则。Ubuntu 24.04 的 GoogleTest 需要 C++14，命令通过管道临时调整测试编译参数。

```bash
sed 's/-std=c++11/-std=c++14/' mqtest/makefile | make -C mqtest -f - mq_routetest
./mqtest/mq_routetest
```

查看输出中的 `[  PASSED  ] 3 tests.` 确认结果。

## 常见问题

- **客户端一直等待连接**：先确认服务端正在运行，用 `ss -ltn | grep ':8085'` 检查监听端口。
- **提示 Protobuf 版本不兼容**：重新执行第 3 步，并确认 `protoc` 与 `libprotobuf-dev` 来自同一套安装。
- **链接出现 `R_X86_64_32S` 或 `undefined reference to muduo::net::TcpServer`**：按第 2 步重新构建 Muduo，再编译服务端和客户端。
- **发布端退出时出现 Muduo 断言**：调试版 Muduo 可能在销毁 TCP 连接或信道时触发断言。先查看消费端是否已收到消息，避免重复发送。第 2 步用 `-DNDEBUG` 关闭了 Muduo 的调试断言，连接退出时的清理问题仍需排查。
