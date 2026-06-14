# 📈 REX-47 Telemetry Service

> **Repository `08`** · High-throughput data ingestion service built to handle, aggregate, and broadcast real-time sensor streams, battery metrics, and system diagnostics via WebSockets.

[![Platform](https://img.shields.io/badge/Platform-Backend-blue)]()
[![Language](https://img.shields.io/badge/Language-Go-00ADD8?logo=go)]()
[![Database](https://img.shields.io/badge/Database-Redis-DC382D?logo=redis)]()
[![Protocol](https://img.shields.io/badge/Protocol-WebSockets%20%7C%20MQTT-FFB300)]()
[![Status](https://img.shields.io/badge/Status-Active%20Development-green)]()

---

## 📋 Table of Contents

- [Overview](#-what-is-this-repository)
- [Architecture](#-architecture)
- [Features](#-features)
- [Getting Started](#-getting-started)
- [Data Pipeline](#-data-pipeline)
- [Dependencies](#-dependencies)
- [Related Repositories](#-related-repositories)

---

## 🧭 What Is This Repository?

The Telemetry Service acts as the **central nervous system for sensory data**. As the robot moves, its various sensors (IMU, LiDAR, Encoders, Battery Monitors) generate hundreds of data points per second. This service ingests, standardizes, caches, and broadcasts that data to any connected clients (like the Web Dashboard and Mobile App) in real-time.

**Key Highlights:**
- ✅ **High-Throughput WebSockets:** Capable of broadcasting 60+ Hz telemetry updates to multiple connected clients simultaneously without bottlenecking.
- ✅ **Redis In-Memory Caching:** Stores the absolute latest state of every sensor instantly, allowing new clients to get immediate context upon connecting.
- ✅ **Data Normalization:** Converts raw sensor readings (e.g., analog voltages) into standard, consumable JSON units (e.g., percentages, degrees).
- ✅ **Event Triggers:** Detects critical thresholds (e.g., Battery < 10%) and fires asynchronous events to the Notification Engine.

---

## 🏗️ Architecture

### Directory Structure

```
08-rex-telemetry-service/
├── cmd/
│   └── server/               ← Main application entry point
├── internal/
│   ├── config/               ← Environment and Redis configurations
│   ├── handlers/             ← WebSocket upgrade and connection management
│   ├── ingest/               ← MQTT/HTTP endpoints for receiving hardware data
│   ├── models/               ← Struct definitions for Telemetry packets
│   └── pubsub/               ← Redis Pub/Sub integration logic
├── pkg/
│   └── logger/               ← Custom high-performance logging
├── .env.example              ← Environment template
├── docker-compose.yml        ← Infrastructure definitions including Redis
├── Dockerfile                ← Go builder and runner image
├── go.mod                    ← Go module dependencies
└── README.md                 ← This documentation
```

---

## 🎨 Features

### 📡 **Data Ingestion**

| Feature | Description |
|---------|-------------|
| **MQTT Broker Integration** | Subscribes to hardware IoT topics for low-latency sensor updates. |
| **HTTP Webhooks** | Fallback endpoints for batch telemetry uploads. |

### 🔄 **Data Distribution**

| Feature | Description |
|---------|-------------|
| **WebSocket Hub** | Manages a pool of active client connections, broadcasting state deltas. |
| **Redis Pub/Sub** | Allows other microservices (like Sensor Fusion) to subscribe to raw data streams internally. |
| **Historical Archiving** | Periodically flushes aggregated data to long-term storage (Memory Engine). |

---

## 🚀 Getting Started

### Prerequisites

- **Go** ≥ 1.20
- **Redis** (Local instance or Docker container)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/thathsarabandara/08-rex-telemetry-service.git
cd 08-rex-telemetry-service

# 2. Download Go modules
go mod download

# 3. Configure environment
cp .env.example .env
```

### Environment Configuration

Configure your `.env` to point to the Redis cache and define the WebSocket port:

```env
PORT=5003
ENV=development

# Redis Configuration
REDIS_URL=redis://localhost:6379/0
REDIS_PASSWORD=

# MQTT Configuration
MQTT_BROKER=tcp://localhost:1883
```

### Running the Application

```bash
# Run locally
go run cmd/server/main.go

# Build executable
go build -o bin/telemetry cmd/server/main.go
```

---

## 🌊 Data Pipeline

1. **Hardware Emission:** The `02-rex-firmware` reads an IMU sensor and publishes an MQTT message to `rex/sensors/imu`.
2. **Ingestion:** The Telemetry Service receives the message.
3. **Caching:** The service overwrites the `current_imu_state` key in Redis.
4. **Broadcast:** The service marshals the data into a standardized JSON packet and pushes it down the WebSocket pipe to all connected Dashboard clients.

---

## 📦 Dependencies

### Core
- `github.com/gorilla/websocket` — Industry standard Go WebSocket implementation.
- `github.com/redis/go-redis/v9` — Redis client for caching and pub/sub.
- `github.com/eclipse/paho.mqtt.golang` — MQTT client for hardware ingestion.

---

## 🔗 Related Repositories

- [03-rex-web-dashbaord](../03-rex-web-dashbaord) — Primary consumer of this WebSocket data.
- [04-rex-mobile-app](../04-rex-mobile-app) — Mobile consumer of this WebSocket data.
- [05-rex-api-gateway](../05-rex-api-gateway) — Proxies the WSS connections to this service.
- [09-rex-sensor-fusion](../09-rex-sensor-fusion) — Internal consumer of the raw telemetry data.
