Fission reactors, fusion reactors, industrial turbines and thermoelectric
boilers are found automatically through their ports/valves. Several ports on
one structure count as one unit.

**A Mekanism fission reactor can melt down.** Damage builds above 1200 K, and
at 100% damage an explosion is likely within about a minute (meltdowns are
on by default). The program protects it the way the widely used cc-mek-scada
does, and SCRAMs (instant shutdown) on any of these:

| Trip | Default (`config.mekanism`) |
| --- | --- |
| Temperature | ≥ 1000 K (`maxTemperature`; can't be set above 1150) |
| Damage | any (`maxDamage = 0`) |
| Coolant | < 20% |
| Heated coolant / steam | > 95% (turbines not keeping up) |
| Waste | > 90% |

- **No automatic restart after a trip:** a person presses START.
- **The burn rate ramps up gradually** to the target you set (`-10 -1 +1 +10`
  on the page). It is cut back automatically while the temperature is within
  100 K of the trip or coolant runs low, so most excursions are handled
  before a SCRAM is needed.
- **When the program stops** (Ctrl+T, crash, update), running fission
  reactors are SCRAMmed (`scramOnExit`), because an unsupervised reactor is
  the riskier state. Make sure the computer is chunk-loaded.
- **Turbines and boilers** are monitored, with alarms for steam backing up
  or low water.
- **Fusion reactors** can't explode. They're monitored, and the injection
  rate is adjustable with `-2 / +2` (it must be even).
- **Every Mekanism call costs a server tick**, so all readings are taken in
  parallel each cycle. Energy is converted from Mekanism's Joules to FE
  using the server's own conversion rate.
