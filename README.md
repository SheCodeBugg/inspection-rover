# Secure Autonomous Inspection Rover

![Motor test: both wheels running forward, backward, and through speed ramps](log/2026-12-21-motor-test.gif)

*First motor test, Dec 21, 2026 ([log](log/2026-12-21-motor-test.md))*

An autonomous rover that patrols a mock server-rack aisle, finds overheating or alarming equipment, alerts a phone, and blocks the wireless attacks that worked on its first version.

> **Status:** Stage 1 – Building. Chassis assembled; ultrasonic, encoder, and motor tests done. Follow progress in [`/log`](log/).

## The problem

Data centers, warehouses and factories rely on people walking routes to spot failing equipment. Robots are starting to do those patrols — but connected robots can be hijacked. This project builds an inspection rover that **finds faults on its own** and **can't be taken over** with spoofed or replayed commands.

## What it does

1. Drives a set route and avoids obstacles (Arduino UNO R4 WiFi, C++)
2. Knows which "rack" it's at using a floor line and RFID tags
3. Reads equipment temperature and spots red or blinking warning LEDs with a camera (Raspberry Pi, Python, OpenCV)
4. Sends readings to a dashboard and alerts to a phone
5. Rejects spoofed and replayed commands (TLS + message authentication)

## System overview

```mermaid
flowchart LR
    S[Sensors<br/>distance, line, RFID, temp] --> E[Arduino UNO R4 WiFi<br/>drive, sense, Wi-Fi]
    C[Camera] --> P[Raspberry Pi<br/>OpenCV vision]
    E <--> P
    E --> M[Motor driver] --> W[Motors + encoders]
    E --> N[Wi-Fi network<br/>MQTT, encrypted in v2]
    P --> N
    N --> D[Dashboard + phone alerts]
```

Full diagram and notes: [`docs/system-diagram.md`](docs/system-diagram.md)

## Roadmap

| Stage | Dates | Goal | Release |
| --- | --- | --- | --- |
| 0 – Planning | Nov 24 – Dec 20, 2026 | Requirements, wiring diagram, test plan, parts ordered | — |
| 1 – Driving robot | Dec 21, 2026 – Jan 17, 2027 | Drives straight with PID, avoids obstacles | `v0.1` |
| 2 – Patrol + sensing | Jan 18 – May 2, 2027 | Follows the aisle, stops at racks, logs temperatures, dashboard | `v0.2` |
| 3 – Camera + alerts | May 10 – Aug 22, 2027 | Detects warning LEDs, phone alerts | `v0.3` |
| 4 – Attack + secure | Aug 23 – Nov 20, 2027 | Attack v1, secure v2, prove it | `v1.0` |
| 5 – Showcase | Nov 21 – Dec 31, 2027 | Demo video, final write-up | — |

### Progress

- [x] **Stage 0 – Planning**
- [ ] **Stage 1 – Driving robot**
  - [x] Chassis assembled
  - [x] Ultrasonic sensor tested against a ruler
  - [x] Both motors tested forward, backward, and through speed ramps
  - [ ] Encoders mounted and counting correctly (reading about 40 counts/turn, expected 20)
  - [ ] Stops before obstacles
  - [ ] Drives straight with PID
- [ ] **Stage 2 – Patrol + sensing**
- [ ] **Stage 3 – Camera + alerts**
- [ ] **Stage 4 – Attack + secure**
- [ ] **Stage 5 – Showcase**

## Stage 1 results so far

- **Ultrasonic sensor:** within about 1 cm of a ruler from 5–30 cm, and within 0.3 cm from 10–20 cm, where the rover will stop ([data](log/2026-12-20-part-tests.md))
- **Motors:** passed the forward, reverse, and speed ramp test ([log](log/2026-12-21-motor-test.md))
- **Encoders:** debounce raised from 0.8 ms to 5 ms, which cut the count from about 46 to 40 per turn. The target is 20, so it's still over-counting; fix in progress ([data](log/2026-12-20-part-tests.md))

## Results

Filled in as each stage is tested. See [`docs/test-plan.md`](docs/test-plan.md) for how each is measured.

| Measure | Target | Actual |
| --- | --- | --- |
| Completes patrol route without help | 10 of 10 laps | — |
| Stops at the correct rack | 95%+ | — |
| Detects planted warning LEDs | 90%+ of 50 trials | — |
| Detection-to-phone-alert time | < 5 s | — |
| Spoofed/replayed commands accepted (v2) | 0 of 20 | — |

## Repository layout

```
firmware/    Arduino UNO R4 WiFi code (C++), incl. part test programs
vision/      Raspberry Pi camera + OpenCV code (Python)
dashboard/   Dashboard and phone alerts
hardware/    Parts list and wiring diagrams
docs/        Requirements, system diagram, test plan, security docs
log/         Dated build log
```

## Getting started (firmware)

I use the [Arduino IDE](https://www.arduino.cc/en/software).

1. In **Tools → Board → Boards Manager**, install **Arduino UNO R4 Boards**.
2. Plug in the board with a USB-C **data** cable (a charge-only cable won't show a port), then select **Arduino UNO R4 WiFi** and its port.
3. Create a new sketch and replace its contents with [`firmware/src/main.cpp`](firmware/src/main.cpp).
4. Add a new tab named `config.h` and paste in [`firmware/include/config.h`](firmware/include/config.h).
5. Upload, then open the Serial Monitor at 115200 baud. The onboard LED should blink and a heartbeat should print.

Wi-Fi isn't used yet. When it is, copy `firmware/include/secrets.example.h` to `secrets.h` and fill in your details. **`firmware/include/secrets.h` is git-ignored — never commit real passwords or keys.**

### Part test programs (Stage 1)

Wire each part using the pin map in [`hardware/wiring/README.md`](hardware/wiring/README.md), then follow the same steps with the test file in place of `main.cpp`:

| File in `firmware/src/tests/` | Tests | What you should see |
| --- | --- | --- |
| [`motor_test.cpp`](firmware/src/tests/motor_test.cpp) | TB6612FNG + both motors (wheels off the ground!) | Each wheel ramps up, reverses, then both spin |
| [`encoder_test.cpp`](firmware/src/tests/encoder_test.cpp) | LM393 speed sensors | Counts rise ~20 per wheel turn as you turn wheels by hand |
| [`ultrasonic_test.cpp`](firmware/src/tests/ultrasonic_test.cpp) | HC-SR04 | Distance in cm tracks your hand |

`firmware/platformio.ini` is there for PlatformIO, but it isn't the setup I use now.

## Security and ethics

All attack testing in Stage 4 is done **only on my own rover, on my own network**. Testing devices or networks you don't own without permission is illegal. See [`docs/security/threat-model.md`](docs/security/threat-model.md).

## License

[MIT](LICENSE)
