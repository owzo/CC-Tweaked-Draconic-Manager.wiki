Every unit alarm (trip, low fuel, waste, link lost, charging stalled,
overspeed, no steam...) can reach players away from the monitor:

| Output | Needs | Behaviour |
| --- | --- | --- |
| Bell | Any speaker on the network | Rings on a new alarm, then every `repeatSeconds` while it lasts |
| Chat | Advanced Peripherals **Chat Box** | One message per new alarm, and one when everything has cleared |
| Redstone | `redstoneSide` (computer side) or an AP **Redstone Integrator** | On while any alarm is active: lamps, sirens, or wire it into a hardware shutdown |

**Tap the red alarm bar** at the bottom of any page (or `SILENCE` on the
System page) to stop the bell until a new alarm appears. Alarms are also
written to the log (`ALARM <unit>: <text>`). Settings are in `config.alarms`.
