# SAT Tracker – GitHub Wiki Summary (EN)

This project is an ESP32-based **Multi-Satellite Tracker** using an ST7789 320×240 TFT display and optional GPS module.  
It calculates satellite passes using the **SGP4 orbital model**, caches TLE data in SPIFFS, and displays:

- Upcoming satellite passes  
- Live satellite tracking on a radar-style display  
- RX/TX frequencies with Doppler shift  
- GPS-based or NTP-based time  
- Web interface for configuration  
- Wi-Fi STA + fallback AP mode  

### Main Features
- Tracks ISS, SO-50, FO-29, AO-91 (customizable)
- Predicts passes for next 24 hours
- Smooth fonts display, radar visualization, pass list
- Configurable via built-in web UI
- Works offline (GPS-only mode)
- TLE caching with auto-refresh
- English-only UI on TFT and web

### Hardware Requirements
- ESP32 dev module
- ST7789 320×240 TFT display (TFT_eSPI)
- Optional GPS module (TinyGPSPlus)
- SPIFFS enabled for config + TLE cache

### Quick Start
1. Flash the firmware to ESP32  
2. Connect to AP mode:  
   - SSID: `SAT_TRACKER`  
   - Pass: `sat123456`  
3. Open browser → `http://192.168.4.1/`  
4. Enter your Wi-Fi, QTH, timezone  
5. Save & reboot  
6. Tracker starts in STA mode → NTP sync → TLE update → tracking

More details in the **User Guide** page.

