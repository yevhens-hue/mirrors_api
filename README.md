# Distributed Endpoint API Router

A resilient Python routing API designed to handle high availability and load balancing by dynamically directing traffic to live mirrored endpoints.

## Architecture Highlights
- **Health Checks & Monitoring**: Continuously pings downstream nodes to ensure only live, healthy servers receive active traffic.
- **Dynamic Failover**: Instantly reroutes API payloads to backup mirrors if a primary node goes offline or times out.
- **Tech Stack**: Python, Load Balancing algorithms, REST API architecture.

## Setup
```bash
pip install -r requirements.txt
python router.py --config mirrors.json
```


<!-- activity-sync: 2026-08-28 -->


<!-- activity-sync: 2026-08-28 -->


<!-- activity-sync: 2026-08-29 -->


<!-- activity-sync: 2026-09-26 -->


<!-- activity-sync: 2026-10-10 -->


<!-- activity-sync: 2026-10-24 -->


<!-- activity-sync: 2026-10-31 -->


<!-- activity-sync: 2026-11-07 -->


<!-- activity-sync: 2026-11-21 -->


<!-- activity-sync: 2026-11-28 -->


<!-- activity-sync: 2026-12-05 -->
