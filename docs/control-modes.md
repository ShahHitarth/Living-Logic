# Control modes

As implemented in `firmware/living_logic/living_logic.ino`.

| Control source | Affects | Behaviour | Needs Wi-Fi |
|---|---|---|---|
| Push buttons 1-4 | Relays 1-4 | Toggle. Button 2 also holds off PIR control for 30 s | No |
| Bluetooth `1`-`4` (app buttons or voice) | Relays 1-4 | Toggle | No |
| Google Home (Sinric Pro) | Relays 1 and 4 | On / off | Yes |
| PIR sensor | Relay 2 | On with motion; off after 10 s without | No |
| Clap (sound sensor) | Relay 3 | Toggle, at most once a second | No |
| Flame sensor | Buzzer | Sounds while flame is detected | No |

## How the sources interact
- The sources share the relay states; the most recent change applies.
- Only button 2 pauses the PIR. A Bluetooth "off" on relay 2 is reversed if motion is detected.
- Changes made locally are not reported back to Google Home, so its displayed state can be out of date.
