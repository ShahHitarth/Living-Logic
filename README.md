# Living Logic: solar-powered smart-home prototype

An ESP32-based smart-home automation prototype combining manual control, Bluetooth, voice commands and sensor-based automation, with local control that works offline. Built for the Design Engineering subject.

![Prototype](docs/images/prototype.webp)

**[Demo video](https://youtu.be/aRhjmCQC6b4?si=dLYbFPb6HkvQK6Ew)** · **[Portfolio](https://shahhitarth.github.io/)**

## The problem
Home automation that depends on one app or an internet connection stops being useful when either fails. This prototype explores giving the same loads several control paths, with the local ones working without Wi-Fi.

## Architecture
![System architecture](docs/system-architecture.svg)

## Control modes
| Control source | Affects | Behaviour | Needs Wi-Fi |
|---|---|---|---|
| Push buttons 1-4 | Relays 1-4 | Toggle. Button 2 also holds off PIR control for 30 s | No |
| Bluetooth `1`-`4` | Relays 1-4 | Toggle | No |
| Google Home (Sinric Pro) | Relays 1 and 4 | On / off | Yes |
| PIR sensor | Relay 2 | On with motion; off after 10 s without | No |
| Clap (sound sensor) | Relay 3 | Toggle, at most once a second | No |
| Flame sensor | Buzzer | Sounds while flame is detected | No |

More detail: [control modes](docs/control-modes.md) · [components, wiring and power](hardware/README.md)

## Mobile Application
Built with MIT App Inventor. **[Download LL2.apk](app/LL2.apk?raw=true)**

<img src="docs/images/mobile-app.jpg" alt="Living Logic app: Bluetooth connection, voice commands and four relay buttons" width="300">

- **Connect to Bluetooth:** choose the paired HC-05.
- **Relay 1-4:** send `1` to `4`, toggling the matching relay.
- **Voice Commands:** sends the recognised speech as text. The firmware acts only on the characters `1` to `4`, so other words are ignored.

## Setup
1. Install the ESP32 board package and the **SinricPro** library in Arduino IDE.
2. In `firmware/living_logic/living_logic.ino`, fill in Wi-Fi and Sinric Pro values. Do not commit real values.
3. Flash the board, install the [mobile app](app/LL2.apk?raw=true) on an Android phone and pair the HC-05.

## Known limitations
- GPIO 3 and 1 are also the USB serial pins, so disconnect the HC-05 while flashing; debug text is also sent to it.
- Button handling waits for release, which pauses the other controls while a button is held.
- The manual override applies only to relay 2.
- Voice commands from the app work only when the speech is recognised as the digits `1` to `4`.

## Related patent application
A related patent application, *Living Logic: A Deterministic Distributed Control System for Smart Automation* (Indian application No. 202621081255 A, filed 1 July 2026, published 21 August 2026), has been published; it is not a granted patent. Shahid S. Modasiya, Hitarth D. Shah, Mahi A. Thakor, Riddhi H. Patel.

This repository covers the original single-ESP32 demonstration prototype only. It is not an implementation of the architecture described in the application.

## Team
Hitarth Shah, Mahi Thakor, Riddhi Patel, Mansi Valera
