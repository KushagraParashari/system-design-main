# 📡 IoT System Architecture

---

## 1. Simple Explanation

IoT systems connect thousands to millions of physical devices (sensors, actuators, vehicles) to the cloud for data collection, monitoring, and control. The architectural challenge: manage massive numbers of constrained devices with intermittent connectivity.

```
Devices → Gateway → Cloud Platform → Applications
(sensors,  (local     (ingest, store,  (dashboards,
 actuators) aggregator) process)        alerts, ML)
```

---

## 2. Real-World Analogy

**Weather station network**: Thousands of weather stations (devices) across a country send temperature/humidity readings (telemetry) to a regional office (gateway), which forwards to the national center (cloud). The national center aggregates data into forecasts (analytics) and sends severe weather alerts back (commands). Some stations are solar-powered and only send data hourly (constrained devices).

---

## 3. Technical Deep Dive

### IoT Architecture Layers

```
┌─────────────────────────────────────────────────────┐
│ DEVICE LAYER                                         │
│ Sensors: temperature, GPS, accelerometer             │
│ Constraints: battery, memory, bandwidth              │
│ Protocols: MQTT, CoAP, BLE                           │
├─────────────────────────────────────────────────────┤
│ GATEWAY LAYER                                        │
│ Local aggregation, protocol translation              │
│ Edge processing (filter, compress, buffer)           │
│ Store-and-forward when cloud is unreachable           │
├─────────────────────────────────────────────────────┤
│ PLATFORM LAYER (Cloud)                               │
│ Device management (provisioning, OTA updates)         │
│ Message ingestion (MQTT broker, event hub)            │
│ Stream processing (real-time analytics, alerting)     │
│ Storage (time-series DB for telemetry)               │
├─────────────────────────────────────────────────────┤
│ APPLICATION LAYER                                     │
│ Dashboards, alerts, ML analytics                     │
│ Device control (send commands back to devices)        │
│ Business logic (predictive maintenance, automation)   │
└─────────────────────────────────────────────────────┘
```

### MQTT Protocol

```
MQTT: lightweight pub/sub messaging for IoT
  - Designed for constrained devices and unreliable networks
  - Tiny packet overhead (~2 bytes minimum header)
  - QoS levels:
    0: at-most-once (fire and forget)
    1: at-least-once (guaranteed delivery, may duplicate)
    2: exactly-once (guaranteed, no duplicates, slowest)

  Topics: hierarchical
    home/living-room/temperature
    factory/line-3/motor-5/rpm
  
  Retained messages: new subscribers get the last value immediately
  Last Will: broker publishes a message if device disconnects unexpectedly
```

### Device Management at Scale

```
CHALLENGES WITH 1M+ DEVICES:
  Provisioning: securely onboard new devices
  Authentication: each device needs unique credentials (X.509 certs)
  OTA updates: push firmware to 1M devices safely
  Monitoring: detect offline/malfunctioning devices
  Shadow/Twin: cloud representation of device state

DEVICE SHADOW (AWS IoT):
  Cloud stores last-known state of each device:
  {
    "reported": {"temperature": 23.5, "firmware": "v2.1"},
    "desired": {"firmware": "v2.2"}
  }
  When device reconnects → syncs desired state → updates firmware
```

---

## 4. Real Systems

| Company | IoT Platform |
|---------|-------------|
| **AWS IoT Core** | MQTT broker, device shadows, rules engine |
| **Azure IoT Hub** | Device management, edge modules, digital twins |
| **Google Cloud IoT** | MQTT/HTTP, Pub/Sub integration, Edge TPU |
| **Tesla** | Custom IoT platform — cars send telemetry, receive OTA updates |
| **Nest (Google)** | Home automation — thermostats, cameras, sensors |

---

## 5. Practical Code

```javascript
const mqtt = require('mqtt');

// Device-side: publish sensor readings
const device = mqtt.connect('mqtts://iot-broker.example.com', {
  clientId: `device-${DEVICE_ID}`,
  username: DEVICE_ID,
  password: DEVICE_TOKEN,
});

device.on('connect', () => {
  // Publish temperature every 30 seconds
  setInterval(() => {
    const payload = JSON.stringify({
      deviceId: DEVICE_ID,
      temperature: readSensor(),
      timestamp: Date.now(),
    });
    device.publish(`sensors/${DEVICE_ID}/temperature`, payload, { qos: 1 });
  }, 30000);

  // Subscribe to commands from cloud
  device.subscribe(`commands/${DEVICE_ID}/#`);
});

device.on('message', (topic, message) => {
  const command = JSON.parse(message.toString());
  if (command.type === 'SET_THRESHOLD') {
    setAlertThreshold(command.value);
  }
  if (command.type === 'OTA_UPDATE') {
    downloadAndInstall(command.firmwareUrl);
  }
});

// Cloud-side: ingest and process telemetry
const broker = mqtt.connect('mqtt://iot-broker.example.com');
broker.subscribe('sensors/+/temperature');  // + = single-level wildcard

broker.on('message', async (topic, message) => {
  const data = JSON.parse(message.toString());
  // Store in time-series database
  await timescaledb.query(
    'INSERT INTO sensor_data (device_id, temperature, ts) VALUES ($1, $2, $3)',
    [data.deviceId, data.temperature, new Date(data.timestamp)]
  );
  // Alert if threshold exceeded
  if (data.temperature > 85) {
    await alertService.send(`Device ${data.deviceId}: HIGH TEMP ${data.temperature}°C`);
  }
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| HTTPS for all device communication | Too heavy for constrained devices (battery, bandwidth) | Use MQTT (tiny overhead) or CoAP (UDP-based) |
| No device authentication | Anyone can impersonate devices and inject false data | X.509 certificates per device, mutual TLS |
| All processing in cloud | Bandwidth + latency costs for raw sensor data | Edge processing: filter, aggregate, send summaries |
| No offline buffering | Network outage → data loss | Gateway buffers telemetry, sends when connectivity returns |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  4 layers: device → gateway → cloud platform → app     │
│  MQTT: lightweight pub/sub, 3 QoS levels               │
│  Device shadow: cloud representation of device state    │
│  Edge gateway: aggregate, filter, buffer offline        │
│  Per-device X.509 authentication                        │
│  OTA updates: safe firmware rollout to millions          │
│  Time-series DB for telemetry (TimescaleDB, InfluxDB)   │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Why is MQTT preferred over HTTP for IoT devices? Give 3 specific reasons.
2. You have 100,000 devices sending telemetry every 10 seconds. Calculate the ingestion rate and daily storage.
3. A device hasn't sent telemetry in 2 hours. Is it offline, or did it just have nothing to report? How do you distinguish?

---

## 9. Answer Key

1. **MQTT over HTTP**: (a) **Packet size**: MQTT header = 2 bytes min vs HTTP headers = 200-800 bytes. For battery-powered devices, this 100x difference matters. (b) **Persistent connection**: MQTT keeps one TCP connection open, HTTP opens new connection per request (TCP handshake overhead). (c) **Push model**: MQTT broker pushes commands to device instantly vs HTTP polling (device must keep asking "any commands for me?"). Also: MQTT has built-in QoS levels, Last Will (detect disconnects), and retained messages.

2. **Ingestion rate**: 100K devices × 1 event/10 sec = 10K events/sec. Average event: 200 bytes. Throughput: 10K × 200 = 2MB/sec. Daily: 2MB/sec × 86400 = 172.8GB/day. Monthly: ~5.2TB. At TimescaleDB compression (10:1): ~17GB/day stored.

3. **Distinguishing offline vs idle**: (a) Use MQTT Last Will — when a device disconnects ungracefully, the broker publishes a "device offline" message. (b) Heartbeat: device sends a lightweight "alive" message every 5 minutes regardless of telemetry. No heartbeat = offline. (c) Device shadow: track `lastSeen` timestamp. If `lastSeen > 2 hours` and no Last Will → investigate (could be network issue).
