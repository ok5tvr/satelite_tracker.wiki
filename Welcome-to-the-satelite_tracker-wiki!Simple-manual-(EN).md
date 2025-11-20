1. Requirements

ESP32 board (DevKitC or similar).

TFT ST7789 320×240 (SPI, compatible with TFT_eSPI).

Jumper wires, USB cable.

PC with Arduino IDE or PlatformIO.

2. Wiring (short)

Connect SPI lines (MOSI, SCK, CS, DC, RST) between ESP32 and ST7789 according to your TFT_eSPI User_Setup.h.

Connect the display backlight pin to GPIO 4 (as #define TFT_BL 4), or change this pin in the code.

3. Uploading the firmware

Open the project in Arduino IDE / PlatformIO.

Select ESP32 Dev Module as target board.

Set WIFI_SSID and WIFI_PASS in the code.

Upload necessary font files to SPIFFS (via SPIFFS uploader).

Upload the sketch to the ESP32.

4. First boot

After reset, a boot screen with logo and status messages is shown (loading config, Wi-Fi, NTP, TLE…).

When initialization is done, the main screen appears:

SAT TRACKER title at the top,

radar circles in the center,

local time + IP + SPIFFS usage at the bottom.

5. Web interface

Read the device IP address from the TFT (IP:... line).

Open http://<IP> in your browser.

In the QTH section fill in:

Lat – latitude in degrees,

Lon – longitude in degrees,

Alt – altitude in meters,

MinEl – minimal elevation in degrees.

In the Satelity section select the satellites you want to track (checkboxes).

Press “Ulozit a prepocitat” (Save & recalc) – configuration is saved and passes are recomputed.

6. TFT screens

Pass list (MODE_LIST):

title “PRULETY:”,

up to 7 upcoming passes,

format: >1) ISS dd.mm hh:mm-hh:mm El°,

the currently active pass is marked with > and printed in green.

Tracker view (MODE_TRACKER):

shown while a pass is in progress,

satellite name at the top,

azimuth, elevation, distance, visibility (BELOW/DAY/DIM/BRIGHT),

radar with trail and current satellite position (green dot).

Display mode switches automatically depending on whether there is an active pass.

7. Serial interface

Set serial monitor to 115200 baud.

Command pocitej + Enter:

recomputes passes for the next 24 hours from “now”,

prints a table of passes (AOS/LOS, max elevation) to the serial monitor.