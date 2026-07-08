# 三套 JT/T808 开源实现深度对比

| | SmallChi/JT808 | legaoyi/JT808 | azhon/JTTProtocol |
|---|---|---|---|
| **GitHub** | SmallChi/JT808 | legaoyi/JT808 | azhon/JTTProtocol |
| **Stars** | 608 | 120 | 77 |
| **语言** | C# (.NET 8/9/10) | Java (Spring Boot) | Java (Android) |
| **角色** | 协议库(SDK) | 网关中间件 | 终端客户端(Android) |
| **方向** | 服务端 | 服务端 | 客户端(设备) |
| **架构** | Formatter 模式 | Decoder/Encoder + MQ | Netty Client Pipeline |
| **协议** | 2011/2013/2019 + JT1078 + 苏标/粤标 | 2011免费, 50+付费 | 2013 + JT1078 + 渝标 |
| **分发** | NuGet (JT808 + 4扩展) | Maven模块 | Gradle模块 |

---

## 一、SmallChi — Formatter模式（最优雅的设计）

### 自描述消息体

每个消息体就是自己的序列化器：

```csharp
class JT808_0x0200 : JT808MessagePackFormatter<JT808_0x0200>, 
                      JT808Bodies, IJT808Analyze
{
    ushort MsgId => 0x0200;    // 自描述
    // Serialize + Deserialize + Analyze(Hex→JSON) 三合一
}
```

> ✅ 消息体数量：185，其中 JT808=75，JT1078=31，苏标=19，粤标=21

### 5级附加数据兼容链（关键模式）

解析 0x0200 位置附加数据时的优先级：

```
1. JT808_0X0200_Factory     → 标准ID (0x01~0x31)
2. JT808_0X0200_Custom_Factory → 自定义1字节ID
3. CustomBodyBase2          → 自定义2字节ID (变体A)
4. CustomBodyBase3          → 自定义2字节ID (变体B)
5. CustomBodyBase4          → 自定义1字节ID (变体C)
6. UnknownLocationAttachData → 原始字节回退（绝不丢数据）
7. ExceptionLocationAttachOriginalData → 重复/错误数据
```

同样模式应用于 0x8103 终端参数。

### 多设备配置隔离

```csharp
IJT808Config configA = new DT1Config();  // 设备类型A
configA.Register(AssemblyA);
configA.MsgIdFactory.SetMap<DT1Demo6>();
JT808Serializer serializerA = new JT808Serializer(configA);

IJT808Config configB = new DT2Config();  // 设备类型B
// 完全隔离：不同MsgId映射，不同Formatter
```

### 扩展注册（一行代码）

```csharp
JT808Serializer.Instance.Register(
    JT808_JT1078_Constants.GetCurrentAssembly());
// 扫描JT808Bodies实现 → 注册到MsgIdFactory + FormatterFactory
```

### JT1078 实时视频 (0x9101) 字段

```
ServerIpLength(1B) + ServerIp(变长) + TcpPort(2B) + UdpPort(2B)
+ ChannelNo(1B) + DataType(1B) + StreamType(1B)

DataType:  0=音视频 1=视频 2=对讲 3=监听 4=广播 5=透传
StreamType: 0=主码流 1=子码流
ChannelNo:  1=驾驶员 2=正前方 3=车前门 4=车厢前部 5=车厢后部 ...
```

---

## 二、legaoyi — 网关架构（最适合平台）

### 模块拆分

```
elink-iov-message-gateway   ← TCP Server + Codec + MQ
elink-iov-message-processor ← 业务逻辑（MQ消费者）
elink-iov-platform-web      ← Web界面
```

### 数据流

```
Terminal ──TCP:6030──→ [Gateway: Decode → JSON → ActiveMQ] 
                                          ↑
                                     Platform Auth
                                          │
                               ──→ [Processor: Handle → DB]
                               REST API
                                          │
                               [MQ Response] ←── [下行指令]
```

### Spring Bean 命名约定

```java
Decoder: decoder_0200_2011  → Jt808_0200_MessageBodyDecoder
Encoder: encoder_8100_2011  → Jt808_8100_MessageBodyEncoder
// 通过消息ID自动路由，无需显式映射表
```

### 责任链

```
AuthResponseMessageHandler → UpstreamMessageHandler → ResponseMessageHandler
       (8102鉴权)              (所有上行→MQ)          (其他响应)
```

### ExchangeMessage 格式（JSON over MQ）

```json
{
    "exchangeId": "uuid",
    "messageId": "0000",       // 0000=上行 8000=下行 8102=鉴权
    "gatewayId": "gateway-1",
    "message": { ... },
    "createTime": 1234567890
}
```

### Decoder风格（if-else，无工厂）

```java
// 0x0200 附加数据 — 简单if-else链
if (param == 0x01) → 里程
else if (param == 0x02) → 油量
...
else → addExt(hexParamId, hexData)  // 未知→Map回退
```

⚠️ 免费版是 Mina + 2011-only，N种if-else不可扩展。生产项目建议用 SmallChi 的 Factory 模式。

### 付费版特性

- Netty（vs Mina）— 更高并发
- RabbitMQ/Kafka（vs ActiveMQ）— 更高吞吐
- 50+ 省级ADAS标准
- 集群 + 限流 + IP黑名单
- 不限制终端数（免费版上限500）

---

## 三、azhon — Android终端模式（最贴近设备）

### Netty Pipeline（终端→服务器）

```
DelimiterBasedFrameDecoder(0x7E)  ← 帧边界
IdleStateHandler(0, 15s, 0)       ← 15秒写空闲发心跳
JTT808Decoder()                    ← 反转义 + CRC校验
JTT808Encoder()                    ← 转义 + 打包
JTT808Handler()                    ← 业务逻辑(switch on msgId)
```

### Handler — 下行指令分发

```java
switch (msgId) {
    case 0x8100: registerResult()      // 提取鉴权码 → 发0x0102
    case 0x8001: universalResult()     // 日志
    case 0x9208: uploadFiles()         // 连接附件服务器
    case 0x8103: terminalParams()      // 解析参数 → 回调
    case 0x9101: audioVideoLive()      // 应答0x8001 → 连LiveClient
    case 0x9102: audioVideoLiveControl() // 回调UI
    case 0x9105: audioVideoLiveState()   // 日志丢包率
}
```

### JT1078 附件上传流程

```
1. 平台下发 0x9208 (IP + port + alarm ID + 报警序号)
2. 客户端响应 0x8001 (通用应答)
3. 客户端通过 JTT1078Client 连接附件服务器（新TCP连接）
4. 上传序列：
   → 报警附件信息消息（文件列表）
   → 文件信息上传（每文件：类型+名称+大小）
   → 文件数据分包（1000字节/包，0x30316364头 + 50B文件名 + offset + length + data）
   → 文件上传完成消息
5. 断开附件服务器
```

### 视频编码管线

```
Camera (NV21) → NV21EncoderH264 (MediaCodec "video/avc") → H.264 NAL
Mic (PCM) → G711Code (linear2alaw) → G.711A帧
→ RTP封装 → LiveClient (TCP/UDP) → 流媒体服务器
```

关键类：
- `NV21EncoderH264.java` — Android MediaCodec H.264硬编码
- `G711Code.java` — PCM→G.711A (ITU-T G.711 A-law)
- `RecorderAudio.java` — AudioRecord 8000Hz单声道
- `LiveClient.java` — Netty TCP客户端推送RTP

---

## 设计模式速选

| 如果你需要... | 参考... |
|---|---|
| 消息序列化设计 | SmallChi Formatter模式 |
| 多设备协议隔离 | SmallChi IJT808Config per device |
| 未知附加数据处理 | SmallChi 5级回退链 |
| 网关+平台解耦 | legaoyi MQ架构 |
| 会话/鉴权管理 | legaoyi AuthResponseMessageHandler |
| 设备模拟器 | azhon JTT808Client + Handler |
| JT1078视频推送 | azhon LiveClient + NV21EncoderH264 |
| JT1078附件上传 | azhon JTT1078Client 文件上传 |
| 50+省级标准列表 | legaoyi README |

## 常见坑

1. **legaoyi免费版仅Mina+2011** — 不要直接用它的编解码器，if-else不扩展
2. **SmallChi是C#** — 不能直接抄代码，设计模式可移植到Java
3. **azhon缺少消息构建器源码** — JTT808Util(register/heartbeat/location builder)被引用但未提交
4. **0x0200经纬度符号** — 检查StatusFlag bit2(南纬)和bit3(西经)取负
5. **分包最大1023字节** — 10-bit消息体长度，硬限制
6. **Maven 3.5.4 + compiler-plugin** — Anolis 8需降级到3.8.1 + BOM导入 + annotationProcessorPath
7. **H2 VARCHAR过短** — BCD手机号需14字符
8. **firewalld拦截** — 非标端口需显式开口
