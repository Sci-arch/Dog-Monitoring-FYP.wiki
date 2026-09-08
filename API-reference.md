# FastAPI Endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/analyze_emotion` | POST | Receives audio + sensor data, runs CRNN, returns emotion score. |
| `/latest_emotion` | GET | Returns the most recent diagnosed emotion state as JSON. |
| `/health` | GET | Health check for Render server (returns `{"status":"ok"}`). |