# CPPServer

基于 muduo 思路逐步实现的 Linux 多线程网络服务器：从基础 Reactor 出发，依次加入主从 Reactor、线程池、定时器、异步日志，并最终在此之上实现简易 HTTP 与 WebSocket 服务器。

## 特性

- 基于 epoll 的 Reactor 事件循环：`EventLoop`、`Channel`、`Acceptor`、`Connection`、`Buffer`
- 主从 Reactor 模型：MainReactor 负责 accept，SubReactor 负责已建立连接的读写事件
- 线程池处理业务计算，支持跨线程投递任务
- 定时器与异步日志
- HTTP / WebSocket 模块，可分别作为 HTTP 服务器和 WebSocket 服务器使用

## 编译与运行

环境要求：Linux、g++ / make、C++17。链接 `pthread`、`rt`、`dl`。

```bash
cd code/server_v21
make
./server        # 监听 9999 端口
./server 4      # 可选：指定工作线程数
make clean
```

测试 HTTP（当前 HTTP 回调为 echo，会原样返回请求内容）：

```bash
curl http://127.0.0.1:9999/
```

WebSocket 可使用 `code/server_v21/src/websocket/test.html` 测试，使用前需把页面脚本中的 `ws://...` 地址改为 `ws://127.0.0.1:9999`。

## 目录结构

- `code/server_v1` ~ `code/server_v21`：每个迭代版本的可编译源码
- `code/17_log1`、`code/18_log2`：异步日志阶段的独立版本
- `docs/`：每篇迭代讲解文档，配图位于 `docs/assets/`

## 迭代版本及讲解

[实现linux服务器开发思路](<./docs/0.仿造muduo,实现linux服务器开发思路.md>)  

[1.从简单的socket编程开始](<./docs/1.从简单的socket编程开始.md>)  
[2.多线程登场，服务于多客户端](<./docs/2.多线程登场，服务于多客户端.md>)  
[3.epoll登场，单线程也可服务多用户](<./docs/3.epoll登场，单线程也可服务多用户.md>)  
[4.添加类，模块化](<./docs/4.添加类，模块化.md>)  
[5.添加Channel类，Reactor模式初形成](<./docs/5.添加Channel类，Reactor模式初形成.md>)  
[6.添加类EventLoop，增添回调函数](<./docs/6.添加类EventLoop，增添回调函数.md>)  
[7.添加Acceptor class](<./docs/7.添加Acceptor class.md>)  
[8.添加Buffer类，缓冲区很有必要](<./docs/8.添加Buffer类，缓冲区很有必要.md>)  
[9.添加Connection类](<./docs/9.添加Connection类.md>)  
[10.继续完善Connection类,单Reactor模式成型](<./docs/10.继续完善Connection类,单Reactor模式成型.md>)  
[11.添加线程池，单Reactor+threadpool模式成型](<./docs/11.添加线程池，单Reactor+threadpool模式成型.md>)  
[12.添加可跨线程调用的函数](<./docs/12.添加可跨线程调用的函数,为了线程安全.md>)  
[13.主从Reactor模型](<./docs/13.主从Reactor模型.md>)  
[14.主从Reactor+thread pool模式，和Connection对象的引用计数的困惑讲解](<./docs/14.主从Reactor+thread pool模式，和Connection对象的引用计数的困惑讲解.md>)  
[15.添加定时器](<./docs/15.添加定时器.md>)  
[16.完善定时器功能，添加EventLoop关于定时器的相关操作函数](<./docs/16.完善定时器功能，添加EventLoop关于定时器的相关操作函数.md>)  
[17.添加异步日志——1.日志消息的存储和输出](<./docs/17.添加异步日志——1.日志消息的存储和输出.md>)  
[18. 添加异步日志——2.实现异步](<./docs/18. 添加异步日志——2.实现异步.md>)  
[19. 添加异步日志——3.继续完善](<./docs/19. 添加异步日志——3.继续完善.md>)  
[20.添加HTTP模块](<./docs/20.添加HTTP模块.md>)  
[21.添加websocket模块](<./docs/21.添加websocket模块.md>)  

## 架构说明

主从 Reactor 模式中，分为了主 Reactor 和从 Reactor，分别处理新建立的连接和分发、处理客户端读写事件。

主从多线程模型由多个 Reactor 线程组成。MainReactor 负责处理客户端连接的 Accept 事件，连接建立成功后将新创建的连接注册到任一 SubReactor。再由 SubReactor 分配线程池中的 I/O 线程与其连接绑定，它将负责连接生命周期内所有的 I/O 事件。

![主从Reactor模型](./docs/assets/14_1.png)

## 许可证

本项目采用 [MIT 协议](./LICENSE)。
