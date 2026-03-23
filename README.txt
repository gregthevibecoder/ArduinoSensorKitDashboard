================================================================
  ASKD — Arduino Sensor Kit Dashboard  v1.0
  This code prompted by Greg Urbano
================================================================

WHAT'S IN THIS PACKAGE
-----------------------
  ASKD.exe              — The dashboard application (run this)
  ASKD_Firmware.ino     — Arduino sketch to upload to your board
  ASKD_Brochure.docx    — Project overview and feature guide
  README.txt            — This file

HARDWARE REQUIRED
-----------------
  - Arduino Uno R4 WiFi
  - Seeed Studio Sensor Kit Base shield
  - USB-C data cable (data cable, not charge-only)
  - Windows PC

  The shield plugs directly onto the Arduino board.
  No wiring. No soldering. No breadboard.

QUICK START
-----------
  STEP 1 — Upload the firmware
    - Install Arduino IDE 2.x (free) from arduino.cc
    - Install these 5 libraries via Library Manager:
        ArduinoJson        (Benoit Blanchon)
        Adafruit AHTX0     (Adafruit)
        SPL07-003          (Kenneract)
        Adafruit LIS3DH    (Adafruit)
        Adafruit SSD1306   (Adafruit)
    - Open ASKD_Firmware.ino in Arduino IDE
    - Select board: Arduino UNO R4 Boards > Arduino Uno R4 WiFi
    - Select your COM port
    - Click Upload

  STEP 2 — Run the dashboard
    - Double-click ASKD.exe
    - Select your COM port from the dropdown
    - Click Connect
    - All 9 sensor cards come alive within 2 seconds

  STEP 3 — Try the WiFi scanner
    - Press the button on the shield once
    - The buzzer sweeps, the OLED animates
    - Up to 8 nearby networks appear in the dashboard
    - Press again any time to rescan

SENSORS
-------
  Temperature   AHT20   I2C 0x38
  Humidity      AHT20   I2C 0x38
  Pressure      SPL07   I2C 0x77
  Altitude      SPL07   I2C 0x77
  Vibration     LIS3DH  I2C 0x19
  Light         Analog  A3
  Sound         Analog  A2
  Rotary Dial   Analog  A0
  WiFi Scanner  Built-in Uno R4 WiFi module

FEATURES
--------
  - Live sensor readings every 500ms
  - Metric and Imperial toggle (View menu)
  - WiFi network discovery with signal strength bars
  - PC audio sweep during WiFi scan
  - Animated toast notification on scan start
  - OLED boot splash and scan animation
  - Buzzer sweep + completion chimes

TROUBLESHOOTING
---------------
  No COM port showing    — Check USB-C is a data cable. Click Refresh Ports.
  Sensors show -1        — Reseat the shield firmly onto the Uno R4.
  Cannot connect         — Close Arduino IDE Serial Monitor first.
  No audio during scan   — Check Windows volume is not muted.
  WiFi scan finds 0      — Normal if no networks nearby. Scan ran correctly.

================================================================
  github.com/gregthevibecoder/ASKD
================================================================
