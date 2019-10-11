`BeetleX`是`.NET`平台下高性能的`TCP`通讯组件，通过它可以构建高吞吐的通讯应用服务。
- 支持Linux,Windows等多平台部署
- 支持SSL，可制定更可靠安全的通讯服务
- 支持完善的会话管理机制
- 支持百万级别的在线应用通讯
- 基于Stream的数据操作模式，使用起来更简便

### 扩展组件
- **FastHttpApi组件**

  高性能`WebAPI`应用框架，有着`asp.net core webapi`一样的简便方式，但有其2倍的高效性能指标
  
  https://github.com/IKende/FastHttpApi

- **Bumblebee网关组件**

  高性能的`WebAPI`网关组件，提供灵活的应用扩展机制，可以针对业务实际情况编写相关控制业务插件

  https://github.com/IKende/Bumblebee

- **Redis组件**

 基于异步驱动的`Redis`访问组件，支持读写分离，并默认支持json和protobuf不同存储格式

  https://github.com/IKende/BeetleX.Redis

- **XRPC组件**

  基于接口的远程方法访问组件，基于连接复用机制，可以实现百成级别的远程方法调用

  https://github.com/IKende/XRPC

- **WebApiBenchmark工具**

  提供出色的`WebAPI`压力测试能力，可在一台普通PC上实现数十万的HTTP请求测试

  https://github.com/IKende/WebApiBenchmark

- **TCPBenchmarks工具**

  提供出色的`TCP`通讯压力测试，可以模拟上百万连接进行一个通讯模拟测试

  https://github.com/IKende/TCPBenchmarks

## 组件性能测试
- 操作系统2008 2R
- CPU E3-1230v2
- 网络10Gb

### 1k连接

![image](https://user-images.githubusercontent.com/2564178/66659171-8b113400-ec75-11e9-9a41-97e87cf90dc9.png)

### 5k连接

![image](https://user-images.githubusercontent.com/2564178/66659194-95cbc900-ec75-11e9-993f-cd0190b1f5bc.png)

### 10k连接

![image](https://user-images.githubusercontent.com/2564178/66659350-e93e1700-ec75-11e9-9908-a9980fd2ac22.png)

### 50k连接

![image](https://user-images.githubusercontent.com/2564178/66659426-1094e400-ec76-11e9-8c18-5d82624feeb2.png)


### 1m 连接

![image](https://user-images.githubusercontent.com/2564178/66659452-1be80f80-ec76-11e9-8419-280573078108.png)


