# Smart Diaper: A Bowel Movement Alert System

A sensor attached to a diaper detects urine or stool and sends an alert to a smartphone over Bluetooth.
Built as a team project (team Garry, 4 members) in the second semester of 2017 at Dongguk University. It won an **Excellence Award at the Winter 2017 ICIP & Capstone Design Exhibition**.

![At the exhibition](docs/exhibit.jpg)

## How it works

1. **Baseline**: One minute after power-on, the board reads temperature and humidity 20 times at 4-second intervals and uses the average as the baseline. The baseline is reset every 30 minutes to follow changes in room temperature.
2. **Wetness detection**: After 5 minutes it keeps measuring. If humidity rises 20% or more above the baseline and temperature also rises, it counts as a bowel movement.
   The temperature threshold depends on room temperature (15% at 22℃ or below, 8% at 22–26℃, 3% at 26℃ or above).
3. **Stool or urine**: Only when wetness is detected does the board turn on the gas (VOC) sensor and read it. Above the threshold it sends stool (`1`), otherwise urine (`0`).
4. **Alerts and history**: The Android app receives `0`/`1` over Bluetooth and shows an alert. It stores each event on a server (PHP, MySQL) and shows the history on a calendar.
5. **Power saving**: The gas sensor is on only when needed, and between readings a watchdog timer puts the board into sleep mode (`SLEEP_MODE_PWR_DOWN`).

## Components

| Part | Details |
|---|---|
| Sensor board | Arduino-compatible DFRobot Bluno (built-in BLE), DHT11 and DHT22 temperature/humidity sensors, MiCS-5524 gas sensor |
| App | Android (Java): Bluetooth connection, alerts, calendar history, baby profile |
| Server | PHP + MySQL: stores profiles (`profile.sql`) and events (`digest.sql`) |
| Case | 3D-printed rabbit-shaped case (`TOKI*.stl`) |

![Sensor board](앞면.jpg)

## Files

The files were uploaded as they were used during the course, so they are mixed together in the root. The main ones:

| File | Contents |
|---|---|
| `sensor_final.ino` | Final sensor code (detection logic, power saving) |
| `Bluno_*.java` | Android app, BLE (Bluno) version |
| `HC06_*.java` | Android app, classic Bluetooth (HC-06) version |
| `profile.sql`, `digest.sql` | Server DB schema and test data |
| `TOKI*.stl`, `*.makerbot` | 3D-printed case models |
| `*.hwp`, `*.pptx`, `*.jpg` | Report, presentation slides, build photos (in Korean) |
