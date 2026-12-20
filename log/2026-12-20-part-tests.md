# 2026-12-20 — Short title

**Stage: 1 - Driving robot** 
**Time spent: ~1 hour ** 

## What I did

- Set up the Arduino IDE for the UNO R4 Wifi and added config.h
- Wired and tested the HC-SR04 ultrasonic sensor (Trig → D11, Echo → D12)
- Measured distances against a ruler from 2-12in.

## What worked

- Ultrasonic sensor readings tracked distance and were within -1cm of the ruler
- Most accurate between 4 and 8in (within 0.3cm), which is where the rover will stop

## What broke / what I learned

- Board port didn't show up. Used System Report - USB  and a swap test with my Nano to find it was a charge-only USB-C cable
- 

## Numbers (if I tested something)

| Test | Result |
| --- | --- |
| Ultrasonic 2 in (5.1 cm) | 4.2 cm |
| Ultrasonic 4 in (10.2 cm) | 10.4 cm |
| Ultrasonic 6 in (15.2 cm) | 15.4 cm |
| Ultrasonic 8 in (20.3 cm) | 20.0 cm |
| Ultrasonic 12 in (30.5 cm) | 29.3 cm |

## Next

- Encoder test (count per wheel turn, expect ~20)
- Motor test with TB6612FNG
- Milestone: stop before an obstacle at 20 cm

Photos/video: 
![HC-SR04 wired to UNO R4](2026-12-20-ultrasonic-wiring.jpg) 
