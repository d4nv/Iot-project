# ESP32 Home Security Alarm

A home security alarm built on an ESP32 for my Year 2 Internet of Things Project module at ATU Galway.

A PIR motion sensor sets off the alarm. A buzzer sounds until the right passcode is entered on a keypad. When nothing is going on, an LCD shows the room temperature and humidity. The ESP32 also serves a small web page on the local Wi-Fi network that shows the readings and whether the alarm is going off.

<!-- add a photo of the build here -->

## Features

- **Motion trigger:** the alarm goes off when the PIR sensor detects movement.
- **Audible alarm:** while the alarm is active, the buzzer plays a 1 kHz tone.
- **Keypad disarm:** you enter a 3-digit passcode on a 4x3 keypad. The LCD shows the digits as you type. The right code turns the alarm off. A wrong code shows "Wrong Passcode" and clears the entry.
- **Environment display:** when the alarm isn't active, the 16x2 LCD shows temperature (°C) and humidity (%) from a DHT11 sensor.
- **Live web page:** the ESP32 joins Wi-Fi and runs a web server on port 80. The page at `/` shows temperature, humidity and alarm status ("ALARM ACTIVE!" or "System Normal"), and it refreshes every second.

### Earlier version (May 2025)

The end-of-module version of the sketch (May 2025, in the commit history) also had:

- an **ultrasonic distance sensor** that set off the alarm when something came within 30 cm
- **two LEDs** that flashed in turn while the alarm was active
- **ThingSpeak logging**, which sent temperature, humidity and distance to a ThingSpeak channel every 15 seconds over HTTP

## Hardware

| Component | ESP32 pin(s) |
|---|---|
| ESP32 dev board | – |
| PIR motion sensor | GPIO 12 |
| Buzzer | GPIO 23 |
| DHT11 temperature and humidity sensor | GPIO 27 |
| 4x3 matrix keypad | rows 15, 2, 0, 4 / columns 16, 17, 5 |
| Grove 16x2 RGB backlight LCD (I2C) | default I2C pins (SDA 21, SCL 22) |
| *Earlier version:* ultrasonic sensor | TRIG 32, ECHO 33 |
| *Earlier version:* 2 LEDs | GPIO 18, 19 |

## Software and libraries

- Arduino IDE with the **ESP32 board package** (Espressif), which includes `WiFi`, `WebServer` and `HTTPClient`
- **Grove LCD RGB Backlight** (Seeed Studio), which provides `rgb_lcd.h`
- **Keypad** (Mark Stanley and Alexander Brevig)
- A **DHT11** library that provides `dht11.h`

## How to build and run

1. Install the Arduino IDE, add the ESP32 board package, and install the libraries above.
2. Open `IOTPROJECT.ino`.
3. Copy `secrets.example.h` to `secrets.h` (in the same folder as the sketch) and put your Wi-Fi network name and password in it. `secrets.h` is git-ignored, so your credentials stay out of the repo.
4. Select your ESP32 board and port, then upload.
5. Open the Serial Monitor at **9600 baud**. When the board connects, it prints its IP address.
6. Open `http://<that IP>/` in a browser on the same network to see the live status page.

The passcode is set by the `correctCode` constant in the sketch.

## Project structure

```
Iot-project/
├── IOTPROJECT.ino   # the whole sketch: sensors, alarm logic, LCD and web server
├── secrets.example.h # template for secrets.h (Wi-Fi name and password)
├── .gitignore       # keeps secrets.h out of git
└── README.md
```

How the sketch is laid out:

- `setup()` sets up the pins and LCD, connects to Wi-Fi and starts the web server.
- `loop()` runs `readSensors()`, then `checkAlarm()`, then `server.handleClient()`, every 200 ms.
- `checkAlarm()` holds the alarm logic: the PIR trigger, the buzzer, keypad entry and the LCD display.
- `handleRoot()` builds the HTML status page.

## My role

This was my own project for the Year 2 IoT module. I designed and built the system and wrote the code.

## What I'd improve next

- Make the passcode configurable instead of hard-coded, and lock the keypad after several wrong attempts.
- Replace the blocking `delay()` calls with `millis()` timing so the web server responds while messages are on screen.
