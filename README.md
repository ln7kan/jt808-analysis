# JT/T808 协议深度分析

对 JT/T808（中国交通运输行业标准《道路运输车辆卫星定位系统终端通讯协议及数据格式》）的深度分析，涵盖三套生产级开源实现的设计模式、架构对比与最佳实践。

## 目录结构

```
├── README.md                   # 本文件
├── protocol-overview.md        # JT/T808 协议概览
├── reference-implementations.md # 三套开源实现深度分析
├── simulator-design.md         # 终端模拟器设计规范
├── simulator-implementation.md # 终端模拟器实现参考
└── message-id-reference.md     # 完整消息ID速查表
```

## 三套参考实现一览

| | SmallChi/JT808 | legaoyi/JT808 | azhon/JTTProtocol |
|---|---|---|---|
| **语言** | C# (.NET 8/9/10) | Java (Spring Boot) | Java (Android) |
| **角色** | 协议库(SDK) | 网关中间件 | 终端客户端 |
| **方向** | 服务端 | 服务端 | 客户端 |
| **架构** | Formatter 模式 | Decoder/Encoder + MQ | Netty Pipeline |
| **协议** | 2011/2013/2019 + JT1078 + 苏标/粤标 | 2011免费, 50+付费 | 2013 + JT1078 + 渝标 |

## 核心知识点

- **消息结构**: 起始符(0x7E) | 消息ID | 消息体属性 | 终端手机号(BCD) | 流水号 | 消息体 | 校验码 | 终止符(0x7E)
- **通信流程**: 注册(0x0100) → 鉴权(0x0102) → 心跳(0x0002) → 位置汇报(0x0200)
- **转义规则**: 0x7E→0x7D 0x02, 0x7D→0x7D 0x01
- **分包最大**: 1023 字节（10-bit 消息体长度）
- **校验**: 消息体所有字节异或

## 参考开源项目

- [SmallChi/JT808](https://github.com/SmallChi/JT808) — C# 协议库，185消息体，Formatter+Factory模式
- [legaoyi/JT808](https://github.com/legaoyi/JT808) — Java 网关中间件，MQ解耦架构
- [azhon/JTTProtocol](https://github.com/azhon/JTTProtocol) — Android 终端客户端，含JT1078视频

## 许可

MIT License — 基于对开源项目的分析研究
