# TCP Reactor Server

基于 C++11 的 Linux TCP 网络库，采用主从 Reactor 和 One Thread One Loop 模型。仓库包含一个 TCP Echo 示例和一个处理 HTTP/1.0、HTTP/1.1 基础请求的服务器，两者复用同一网络层。

## 架构

```mermaid
flowchart LR
    Client[客户端] --> Acceptor[Acceptor / 主 EventLoop]
    Acceptor -->|轮询分配新连接| Pool[LoopThreadPool]
    Pool --> Worker[工作线程 / EventLoop]
    Worker --> Poller[Poller / epoll]
    Poller --> Channel[Channel / 就绪回调]
    Channel --> Connection[Connection / 读写缓冲区]
    Connection --> App[HTTP 路由或 TCP Echo]
```

- **事件分发**　主循环监听并接收新连接，`LoopThreadPool` 将连接轮询分配给工作循环。每条连接的 I/O 回调和状态变更在所属 `EventLoop` 串行执行。跨线程任务通过带互斥锁的队列投递，由 `eventfd` 唤醒目标循环。
- **连接生命周期**　`TcpServer` 持有活动连接的共享引用。关闭时，`Connection` 将释放任务排入事件循环，在当前批次 I/O 回调结束后执行。发送缓冲区中的剩余数据处理完成后可以关闭连接。
- **空闲连接回收**　`timerfd` 每秒推动时间轮，连接活跃时将定时任务引用追加到新的槽位。轮转时释放旧槽位中的引用，最后一个引用释放时执行超时回调。批量处理的开销取决于当前槽位的任务数。
- **HTTP 处理**　`Buffer` 通过读写游标管理数据，优先复用已读空间。`HttpContext` 按请求行、请求头和 `Content-Length` 正文增量解析。HTTP 示例支持显式 `Connection: keep-alive`、按方法与路径匹配路由，以及从 `wwwroot` 读取静态文件。

## 构建及运行

构建环境为 Linux、支持 C++11 的 `g++` 和 GNU Make。网络层使用 `epoll`、`eventfd` 和 `timerfd`。

### HTTP 示例

在仓库根目录构建，然后从 `source/http` 启动。静态资源根目录通过相对路径 `./wwwroot/` 查找。

```bash
make -C source/http
cd source/http
./main
```

HTTP 示例监听 `8085` 端口，启动 3 个工作线程。另开终端访问首页、查询路由和正文回显。

```bash
curl -i http://127.0.0.1:8085/
curl -i 'http://127.0.0.1:8085/hello?topic=reactor'
curl -i --data 'message=hello' http://127.0.0.1:8085/login
```

预期首页返回 HTML，`GET /hello` 和 `POST /login` 返回回显的请求内容。运行参数和示例路由见 [`source/http/main.cc`](source/http/main.cc)。

### TCP Echo 示例

从仓库根目录构建并运行。

```bash
make -C source/echo
./source/echo/main
```

Echo 监听 `8500` 端口，回传收到的数据后关闭连接。另开终端，通过 `nc` 发送一行文本并观察回显。

```bash
printf 'hello reactor\n' | nc 127.0.0.1 8500
```

## 源码导航

| 路径 | 内容 |
| --- | --- |
| [`source/server.hpp`](source/server.hpp) | `TcpServer`、`EventLoop`、`Poller`、`Connection`、`TimerWheel` 和 `Buffer` |
| [`source/http/`](source/http/) | HTTP 解析、路由、静态文件和演示入口 |
| [`source/echo/`](source/echo/) | TCP Echo 服务和演示入口 |
| [`test/`](test/) | 本地连接、请求分段和空闲连接验证客户端 |
| [`example/`](example/) | `eventfd`、`timerfd`、时间轮等组件示例 |
