# Web JT/T808 Device Simulator — Design Spec

> Session: 2026-07-04
> Status: ✅ Phase 1 implemented — see `references/simulator-implementation.md`
> Location: `/home/jt808-simulator/` (13 Java · 1,597 lines · Spring Boot + Netty + H2)
> Phases 1-3 done (Core JT808 + Web UI + Extended JT808)

## Requirements (User-Confirmed)

1. **Independent project** — any tech stack, standalone
2. **Full protocol**: JT/T808 2013 + JT1078 video + 苏标/渝标 ADAS alarm + attachment upload
3. **Video streaming**: Push real RTP streams from local MP4 files (loop playback)
4. **Web-based UI**
5. **Architecture leaves room for expansion**

## Tech Stack Decision

| Layer | Technology | Reason |
|-------|-----------|--------|
| Backend | Java + Spring Boot + Netty | Same stack as 7kan, Netty best for JT808 TCP |
| Frontend | Single-page HTML + Vanilla JS | Simple, no build tools needed |
| Video | JavaCV (FFmpeg wrapper) | Read MP4 → demux → RTP packetize |
| Realtime | WebSocket (SockJS) | Live logs/status to browser |
| Build | Spring Boot fat JAR | Zero deployment |

## Architecture

```
Browser (HTML/JS)
  │ REST API + WebSocket
  ▼
Spring Boot Backend
  ├── DeviceEngine     — Multi-device lifecycle, auto heartbeat
  ├── NettyClientPool  — TCP connections to JT808 server
  ├── MessageCodec     — Encoder/Decoder (SmallChi Formatter pattern)
  ├── RTPStreamer      — MP4→H.264→RTP via JavaCV
  ├── FileUploader     — 0x9208 alarm attachment upload
  └── AlarmSimulator   — ADAS/DMS/tire pressure alerts
      │
      ├── TCP:6030 → JT808 Server (7kan/exlive3)
      ├── TCP → Attach Server (for 0x1210/0x1211/0x1212)
      └── UDP → Streaming Server (RTP over UDP)
```

## Frontend Layout

```
┌──────────────────────────────────────────────────┐
│  JT/T808 Device Simulator              [+ Add]   │
├──────────────────────────────────────────────────┤
│ Device List:                                      │
│ ┌──────────────────────────────────────────────┐ │
│ │ 📱 Device-1  123456789012  ●Online  [Control]│ │
│ │ 📱 Device-2  123456789013  ○Offline [Control]│ │
│ └──────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────┤
│ Control Panel (selected device):                  │
│ ┌──────────────────────────────────────────────┐ │
│ │ Server: [host:port]                          │ │
│ │ [Register] [Auth] [Heartbeat: auto/manual]   │ │
│ │ ───────────────────────────────────────      │ │
│ │ Location:  Lat[    ]  Lng[    ]  [Send]      │ │
│ │ GPS Route: [Choose file...] [Start replay]   │ │
│ │ ───────────────────────────────────────      │ │
│ │ Alarm: [Smoking] [Phone] [Fatigue] [Block]   │ │
│ │ Video: [Push stream] [Stop]  [Attach files]  │ │
│ └──────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────┤
│ Live Log:                                        │
│ [10:30:01] → 0x0100 Register                     │
│ [10:30:02] ← 0x8100 Register ACK (success)       │
│ [10:30:02] → 0x0102 Auth                         │
└──────────────────────────────────────────────────┘
```

## Protocol Coverage (Phase Order)

### Phase 1: Core JT808 (MVP)
- Netty TCP client (0x7E delimiter + escape + CRC)
- 0x0100/0x8100 registration
- 0x0102 authentication
- 0x0002 heartbeat (configurable interval)
- 0x0200 location report (all 14 standard attach IDs)
- 0x8001 universal response (auto-reply to all downlink)
- Multi-device management (CRUD via REST API)

### Phase 2: Web UI
- Single-page HTML with device list + control panel
- WebSocket for real-time logs
- Manual location input + send
- Auto heartbeat toggle

### Phase 3: Extended JT808
- 0x8103 terminal param reception + display
- 0x8105 terminal control reception + display
- 0x8201 location query → 0x0201 response
- 0x8202 temporary tracking control

### Phase 4: JT1078 Video
- 0x9101 reception → connect LiveClient → RTP push
- MP4 → JavaCV demux → H.264 NAL → RTP (JT1078 format: 0x30316364 + filename + offset + length + data)
- 0x9102 video control (pause/resume/stop/stream switch)
- 0x9105 status notification (packet loss rate)
- G.711A audio simulation (optional)

### Phase 5: ADAS + Attachments
- 0x0200 alarm flags (ADAS/DMS/tire/blind spot)
- 0x0200 attach data (0x64~0x67 alarm detail)
- 0x9208 reception → JTT1078Client → file upload
- 0x1210 → 0x1211 → 0x1212 upload sequence
- File naming convention: `<type>_<channel>_<alarm>_<seq>_<number>.<ext>`

### Phase 6: GPS Route Replay
- Read GPS track files (CSV/JSON)
- Time-based sequential location upload
- Speed/direction derived from consecutive points

## Key Design Decisions

1. **Message codec uses Formatter pattern** (from SmallChi): Each message class is self-describing with `msgId()`, `serialize()`, `deserialize()`. Interface-based with a registry.

2. **Attach data uses Factory + fallback chain** (from SmallChi): Standard attach IDs → custom IDs → raw bytes fallback. Never drop unknown data.

3. **Device-per-config isolation**: Each simulated device has its own Netty channel + state. Device configs stored separately.

4. **Video RTP format**: JT1078 requires specific RTP header (0x30316364 magic + 50-byte filename + 4-byte offset + 4-byte length + payload). Standard H.264 NAL unit fragmentation for >MTU frames.

5. **Single JAR deployment**: Everything in one Spring Boot app. Run with `java -jar simulator.jar --server.port=8080`.

## Dependencies

```xml
<!-- Netty -->
io.netty:netty-all
<!-- Spring Boot Web + WebSocket -->
org.springframework.boot:spring-boot-starter-web
org.springframework.boot:spring-boot-starter-websocket
<!-- JavaCV for video -->
org.bytedeco:javacv-platform:1.5.9
<!-- Optional: Lombok -->
org.projectlombok:lombok
```
