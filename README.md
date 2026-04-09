## Socket Data Flow
- `socket_sensor.py` generates random temperature values (20–35°C) every 5 seconds
- Sends data via TCP socket to `127.0.0.1` on port `5000`
- `edge_device.py` receives the data and publishes it to the MQTT broker

## MQTT Configuration
- **Broker:** `broker.emqx.io`
- **Port:** `1883`
- **Topic:** `savonia/ahmedDaba/temperature`

## Grafana Dashboard
![Grafana Dashboard](screenshot.png)

The panel shows a live time series graph of incoming temperature values subscribed from the MQTT topic.

## Limitation
The MQTT data source in Grafana only supports live monitoring. It does not store historical data. To view past data, a storage backend like InfluxDB or Loki would be needed.

## How to Run
1. `python edge_device.py`
2. `python socket_sensor.py`
3. Open Grafana at `http://localhost:3000`

## Reflection Questions

**1. What is the role of Grafana in this system?**
Grafana visualizes the incoming MQTT data in real time, making it easy to monitor sensor values through a dashboard.

**2. Why is MQTT useful for monitoring applications?**
MQTT is lightweight and uses a publish/subscribe model, making it efficient for sending and receiving data from many IoT devices simultaneously.

**3. What is the difference between live monitoring and historical storage?**
Live monitoring shows only current data as it arrives. Historical storage saves data over time so you can query and analyze past values — which requires a database like InfluxDB.
