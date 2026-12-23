# Hardware

## Components
| Component | Qty | Role |
|---|---:|---|
| ESP32 development board | 1 | Controller |
| 4-channel relay module (active LOW) | 1 | Load switching |
| LEDs | 12 | Demonstration loads |
| Push buttons | 4 | Manual control |
| HC-05 Bluetooth module | 1 | Phone control |
| PIR motion sensor | 1 | Occupancy |
| Sound sensor | 1 | Clap switch |
| Flame sensor | 1 | Fire alert |
| Buzzer | 1 | Alarm |
| Solar panel | 1 | Charging source |
| TP4056 charger module | 1 | Li-ion charging |
| Li-ion cell | 1 | Storage |
| Boost converter | 1 | Supply for the electronics |

## Wiring
![Wiring](wiring-diagram.svg)

Signal connections only, drawn from the pin assignments in the firmware. Power, ground and relay load wiring are not shown.

## Power
![Power](power-architecture.svg)

Block diagram; voltages and ratings are not specified here.
