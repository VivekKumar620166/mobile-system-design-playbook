# 05. Real-Time Location Tracking & Chat

- **Tracking:** Batch GPS coordinates locally every N seconds; compute haversine speed between consecutive fixes to reject spoofed/impossible jumps; interpolate marker bearing client-side at 60 FPS.
- **Chat Delivery:** Client assigns `localTempId`; server ACKs transition message from `SENDING -> SENT -> DELIVERED -> READ` over WebSocket with REST catch-up sync on reconnect.
