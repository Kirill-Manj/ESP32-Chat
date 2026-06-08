A browser-based text chat that runs entirely on an ESP32 DOIT DEVKIT V1. No internet, no app, no server. Power the board, connect to its Wi-Fi, open the IP in a browser.

What it does
The ESP32 creates its own Wi-Fi access point. Any device that connects can open the chat page in a browser. Multiple users work at the same time, and new messages show up automatically every couple of seconds without refreshing the page.
The board stores up to 100 messages before it starts dropping the oldest ones.

Hardware

Board: ESP32 DOIT DEVKIT V1
520 KB SRAM, 4-16 MB flash
Powered via micro-USB

Note: In hot or poorly ventilated spots the chip runs warm. Give it some airflow if you're leaving it on for a while.

Requirements

Arduino IDE 2.x
ESP32 board package by Espressif — install via Boards Manager, search esp32

No extra libraries. WiFi.h and WebServer.h come with the Espressif package.

Setup
1. Install the board package
Arduino IDE -> Tools -> Board -> Boards Manager -> search esp32 by Espressif -> Install.
2. Edit credentials (optional)
At the top of the sketch:
cppconst char* AP_SSID     = "ESP32-Chat";
const char* AP_PASSWORD = "12345678";    // min 8 chars, or "" for open
3. Select the board and upload
Tools -> Board -> ESP32 Arduino -> DOIT ESP32 DEVKIT V1
Use a data-capable micro-USB cable — charge-only cables won't work for uploading.
4. Connect and open the page

Connect to the ESP32-Chat Wi-Fi network on your phone or computer
Open a browser and go to http://192.168.4.1
Set a name, type a message, hit send

The Serial Monitor at 115200 baud will print the IP address and confirm the server is running.

Configuration
All options are at the top of the sketch: AP_SSID and AP_PASSWORD set the network name and password (use "" for an open network), MAX_MESSAGES controls how many messages to keep before overwriting old ones (default 100), and MAX_MSG_LEN sets the character limit per message (default 200).

License
MIT
