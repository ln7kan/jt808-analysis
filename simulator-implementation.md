# JT808 Simulator — Implementation Reference

> **Implemented**: 2026-07-04 · **Location**: `/home/jt808-simulator/`
> **13 Java files · 1,597 lines · 1 HTML frontend · Spring Boot 3.4.3 + Netty + H2**

## Quick Start

```bash
cd /home/jt808-simulator
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-21.0.11.0.10-1.0.2.an8.x86_64
mvn package -DskipTests -q
java -Xmx128m -jar target/jt808-simulator-1.0.0.jar --server.port=8088
# Web UI: http://localhost:8088
```

## Architecture

```
Browser (HTML/JS + WebSocket)
  │ REST + WS
  ▼
Spring Boot (:8088)
├── DeviceManager (ConcurrentHashMap<id, DeviceEngine>)
│   └── DeviceEngine (per device lifecycle)
│       ├── Jt808Client (Netty TCP, one per device)
│       │   └── DelimiterBasedFrameDecoder(0x7E) → SimpleChannelInboundHandler
│       ├── heartbeatExecutor (ScheduledExecutorService)
│       └── locationExecutor (ScheduledExecutorService)
├── H2 file DB → sim_device table (JPA auto-DDL)
└── LogWebSocketHandler → browser real-time log push
```

## Protocol Flow (per device)

```
DeviceEngine.start()
  → Jt808Client.connect() → TCP handshake
  → 0x0100 Register (province, city, manufacturer, terminal type/ID, plate)
  ← 0x8100 RegisterResp → extract authCode
  → 0x0102 Auth (authCode)
  ← 0x8001 CommonResp (ack for 0x0102) → transition to AUTHENTICATED
  → heartbeat loop (configurable interval, default 30s)
  → location loop (every 10s, 0x0200 with mileage/signal/satellite attach data)
```

## Key Classes

| Class | Role | Lines |
|-------|------|-------|
| `Jt808Const` | Message IDs, frame markers, result codes | ~60 |
| `Jt808Util` | XOR checksum, escape/unescape, BCD encode/decode, header parse | ~180 |
| `Jt808MessageBuilder` | Build uplink messages: 0x0100/0x0102/0x0002/0x0200/0x0001 | ~220 |
| `Jt808MessageDecoder` | Parse downlink: 0x8100/0x8001/0x8103/0x8201, build auto-ack | ~140 |
| `Jt808Client` | Netty TCP client, reconnect, delimiter framing | ~180 |
| `SimDevice` | JPA entity, status state machine | ~90 |
| `DeviceEngine` | Full lifecycle: connect→register→auth→hb→location | ~270 |
| `DeviceManager` | Singleton, ConcurrentHashMap of engines, @PreDestroy cleanup | ~70 |
| `DeviceController` | REST CRUD + start/stop/location/batch | ~200 |
| `LogWebSocketHandler` | WebSocket broadcast to all connected browsers | ~90 |

## API Reference

```bash
# Create single device
curl -X POST :8088/api/devices -H "Content-Type: application/json" \
  -d '{"imei":"14145200123","serverHost":"192.168.0.159","serverPort":8800}'

# Batch create N devices
curl -X POST :8088/api/devices/batch -H "Content-Type: application/json" \
  -d '{"count":100,"imeiPrefix":"14145200","serverHost":"192.168.0.159","serverPort":8800}'

# Start / stop / delete
curl -X POST :8088/api/devices/{id}/start
curl -X POST :8088/api/devices/{id}/stop
curl -X DELETE :8088/api/devices/{id}

# Send manual location
curl -X POST :8088/api/devices/{id}/location -H "Content-Type: application/json" \
  -d '{"lat":39.9,"lng":116.4,"speed":60,"direction":90}'

# Start all / stop all
curl -X POST :8088/api/devices/start-all
curl -X POST :8088/api/devices/stop-all
```

## Database

- **H2 file mode**: `./data/simulator.mv.db` (auto-created, survives restart)
- **Table**: `sim_device` (auto-DDL via Hibernate, 20+ columns)
- **Console**: `http://localhost:8088/h2-console` (JDBC URL: `jdbc:h2:file:./data/simulator`)

## Build Pitfalls (Anolis 8 / Maven 3.5.4)

1. **maven-compiler-plugin 3.13 requires Maven ≥ 3.6.3** → use 3.8.1
2. **lombok annotationProcessorPath**: use `<annotationProcessorPath>` element, not `<path>`, for Maven 3.5.4 compat
3. **spring-boot-starter-parent incompatible** → use `spring-boot-dependencies` BOM (import scope) instead
4. **H2 VARCHAR column length**: `terminal_id VARCHAR(7)` too short for BCD phone numbers → use VARCHAR(14)
5. **firewalld blocks remote access**: `firewall-cmd --add-port=8088/tcp --permanent && firewall-cmd --reload`. Anolis 8 enables firewalld; localhost works but remote IP returns connection refused without explicit port opening.

## Extension Points (Phase 2+)

- **JT1078 Video**: 0x9101→RTP push via JavaCV, `references/simulator-design.md` Phase 4
- **GPS Track Replay**: GPX/JSON parse → timed sequential 0x0200 send, Phase 6
- **ADAS Alarms**: 0x0200 alarm flags + SuBiao/YuBiao attach data, Phase 5
