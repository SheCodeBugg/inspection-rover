# 2026-12-20 — Stage 1 part tests + chassis assembly

**Stage: 1 - Driving robot** 
**Time spent: ~6 hours ** 

## What I did

- Set up the Arduino IDE for the UNO R4 Wifi and added config.h
- Wired and tested the HC-SR04 ultrasonic sensor (Trig → D11, Echo → D12)
- Measured distances against a ruler from 2-12in.
- Soldered wires to both TT motors and assembles the chassis (motors, wheels, caster, battery box)
- Test an LM393 encoder (speed sensor) with the slotted discs

## What worked

- Ultrasonic sensor readings tracked distance and were within ~1cm of the ruler
- Most accurate between 4 and 8in (within 0.3cm), which is where the rover will stop
- The encoder sensor detects the disc's slots (the LED blinks and the count goes up)

## What broke / what I learned

- Board port didn't show up. Used System Report - USB  and a swap test with my Nano to find it was a charge-only USB-C cable
- Cracked part of the acrylic chassis and lost a caster screw
- The battery box screws need nuts even though the instructions don't show them.
- Encoder over counted when turned by hand. Raising the debounce from 0.8 ms to 5 ms helped (46 to 40 counts/turn). A sensor mount is needed for more testing.  

## Numbers (if I tested something)

| Test | Result |
| --- | --- |
| Ultrasonic 2 in (5.1 cm) | 4.2 cm |
| Ultrasonic 4 in (10.2 cm) | 10.4 cm |
| Ultrasonic 6 in (15.2 cm) | 15.4 cm |
| Ultrasonic 8 in (20.3 cm) | 20.0 cm |
| Ultrasonic 12 in (30.5 cm) | 29.3 cm |
| Encoder, debounce 0.8 ms (hand) | ~46 counts/turn (expect 20) |
| Encoder, debounce 5 ms (hand) | ~40 counts/turn |
| Encoder, one-slot test | 1, 3, 3 counts per slot |

## Next

- Mount the encoder sensor (quick mount now, Fusion-designed bracket later)
- Solder the TB6612FNG headers, buy AA batteries, run the motor test
- Recheck the encoder with the motor spinning it

Photos/video: 
![HC-SR04 wired to UNO R4](2026-12-20-ultrasonic-wiring.jpg) 
![Assembled chassis](2026-12-21-chassis-assembled.jpg) 
