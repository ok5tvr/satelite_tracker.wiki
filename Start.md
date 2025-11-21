# SAT Tracker – User Guide (EN)

## 1. Accessing the Device

### STA Mode (Normal Operation)
- ESP32 connects to your configured Wi-Fi network  
- Open browser at:  
  `http://<device_ip>/`

### AP Mode (Fallback or first run)
If STA fails:
- SSID: `SAT_TRACKER`
- Password: `sat123456`
- IP: `192.168.4.1`
- Open: `http://192.168.4.1/`

---

## 2. Web Interface Overview

### QTH & Time
- **Latitude / Longitude / Altitude** – your station coordinates  
- **Min elevation** – minimum elevation for pass prediction  
- **Wi-Fi SSID / Password** – STA network credentials  
- **Timezone** – POSIX TZ selection  
- **Doppler** – enable or disable Doppler correction  

### GPS Section
- **GPS enabled** – turn GPS on/off  
- **GPS-only offline mode** – disables Wi-Fi/NTP, uses only GPS  
- **GPS pins + baudrate** – configure UART  
- **Status messages** – OK / waiting for fix  

### Satellites
- Enable/disable individual satellites  
- Shows default RX/TX frequencies  

### Info Block
- Current mode (AP/STA)  
- Assigned IP address  
- FS usage  
- Current timezone  
- Wi-Fi SSID used  

### Saving Changes
Use the button **“Save & recalculate"**:  
- Writes config to SPIFFS  
- Applies settings  
- Recomputes passes (if time available)  

---

## 3. Display Modes

### PASS LIST Mode
Shown when no satellite is above the horizon:
- List of upcoming passes  
- Active pass shown in green  
- Big local time at bottom  

Messages:
- "Waiting for GPS…" if GPS enabled but no fix  
- "No passes." when no future passes  

### TRACKER Mode
Automatically activated when a pass is active:
- Radar view (N/E/S/W markers, trail, live position)  
- Satellite info:  
  - Azimuth  
  - Elevation  
  - Distance  
  - Visual state  
  - Local time  
  - QTH position  
- RX/TX frequencies with Doppler shift  
- IP/FS footer  

### AP Mode Screen
If GPS disabled + AP running:
- Displays AP SSID, password, IP  
- Instructions to open browser  

---

## 4. First-Time Setup

1. Power on ESP32  
2. Connect to AP → `SAT_TRACKER`  
3. Open `http://192.168.4.1/`  
4. Configure:
   - Wi-Fi
   - QTH
   - Timezone
   - Satellites
5. Save  
6. Device reboots → connects to Wi-Fi → syncs time → downloads TLE  
7. Pass prediction starts and display switches automatically  

---

## 5. Usage Notes
- TLEs auto-refresh every 24 hours  
- GPS-only mode is ideal for field use  
- SPIFFS must contain the smooth fonts  
- If display appears blank, check TFT_eSPI pin configuration  

---

## 6. Troubleshooting

### Cannot connect in STA mode
- Wrong Wi-Fi password → re-enter in AP mode  
- Router set to hidden SSID → enter manually  
- Weak signal → move device  

### Display shows "Waiting GPS..."
- No GPS signal or wiring wrong  
- Check TX/RX pin configuration  

### No passes shown
- Wrong QTH  
- GPS time not set + NTP unavailable  
- No satellites enabled  

---

## 7. Summary
The tracker provides reliable real-time satellite tracking with configurable QTH, Doppler, TLE caching, GPS, and Wi-Fi management. Ideal for ham radio satellite operation and educational use.

