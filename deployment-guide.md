# Deployment Guide

1. **Cloud (Render):** Connect repo to Render. Root directory contains `main.py` and `Procfile`. Auto-deploys on push.
2. **Edge (ESP32):** Open the `.ino` file in `ESP32_Code/`. Update Wi-Fi credentials and server URL. Flash via Arduino IDE.
3. **Mobile:** Open `Android_App/` in Android Studio. Build APK and install on phone.