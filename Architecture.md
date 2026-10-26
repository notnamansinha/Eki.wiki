# Architecture

```mermaid
flowchart LR
  GNSS[NEO-M8N GNSS] --> ESP32[ESP32 tracker]
  ESP32 -->|Authenticated HTTPS| API[Express backend]
  API --> RTDB[Firebase RTDB]
  API --> FS[Firestore]
  RTDB --> WEB[Next.js PWA]
  FS --> WEB
  RTDB --> WORKER[Trip worker]
  WORKER --> FS
```

The protected device registry assigns each tracker to a bus and route. The backend validates telemetry and publishes accepted live state. Browsers subscribe to Firebase for live updates and use authenticated HTTP for commands. A durable ride record and bus lock help recover sessions and prevent simultaneous rides on one physical bus.

For exact behavior and data contracts, read:

- [Architecture and lifecycle summary](https://github.com/notnamansinha/Eki/blob/main/docs/design/ARCHITECTURE.md)
- [High-level design](https://github.com/notnamansinha/Eki/blob/main/docs/design/HIGH_LEVEL_DESIGN.md) and [low-level design](https://github.com/notnamansinha/Eki/blob/main/docs/design/LOW_LEVEL_DESIGN.md)
- [Firebase data model](https://github.com/notnamansinha/Eki/blob/main/docs/data/FIREBASE_DATA_MODEL.md)
- [Backend API reference](https://github.com/notnamansinha/Eki/blob/main/backend/API.md)
- [Hardware telemetry contract](https://github.com/notnamansinha/Eki/blob/main/docs/hardware/HARDWARE_TELEMETRY.md)

The [documentation index](https://github.com/notnamansinha/Eki/blob/main/docs/index/README.md) lists the current design decisions and operations documents.
