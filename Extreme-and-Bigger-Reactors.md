Put a **Computer Port** in each reactor and turbine and connect it with a
wired modem (right-clicked) or place it against the computer. Both mods are
detected automatically, as is the difference between passive (FE) and
active (steam) cooling. Settings live in `config.extreme`.

| Unit | What the program does |
| --- | --- |
| Passive reactor | Moves the control rods so the reactor's own FE battery stays between `bufferLow` and `bufferHigh` (30–70%). It estimates real demand from production and the change in stored energy, so it tracks load changes. Rods go fully in as soon as the battery is full, because both mods throw away energy (and fuel) when it is. |
| Active (steam) reactor | Matches steam production to what the turbines are set to draw, and uses its steam tank level only as a trim. A steam tank holds only seconds of mismatch, too little to steer by on its own. |
| Turbine | Spins up with the coils off (engaged coils brake the rotor; Bigger Reactors turbines start engaged), then a PI loop on steam flow holds `targetRPM` (1800, the efficiency peak in both mods). When the turbine's own buffer is full, the coils switch off and the rotor is kept at speed; they switch back on below `coilsOnBelow`. Steam is cut above `maxRPM`. |

By default all steam-cooled reactors and turbines on the network are treated
as one steam system (the usual build: reactors feed a shared pipe network).
If you run separate steam systems, give each unit a `steamGroup`; only
units in the same group share steam demand:

```lua
config.extreme.units = {
    {peripheral = "BigReactors-Reactor_0", steamGroup = "A"},
    {peripheral = "BigReactors-Turbine_0", steamGroup = "A"},
    {peripheral = "BigReactors-Reactor_1", steamGroup = "B"},
    {peripheral = "BigReactors-Turbine_1", steamGroup = "B"},
}
```

**Tuning:** every control loop has a speed multiplier you can change live on
the unit's `S` page: `Output Gain` (Draconic), `Rod Gain` (fission) and
`Flow Gain` (turbines). Lower it if rods, output or flow keep hunting back
and forth; raise it if the buffer, temperature or RPM drifts and recovers
slowly. Changes are saved, and `RESET` returns to `config.lua`.

**Neither mod can melt down or explode**, and turbines take no damage from
overspeed. The worst outcome of bad control is wasted fuel or steam, so
these controllers aim for efficiency rather than safety margins.

**Waste and fuel:** waste shares the fuel tank, so once it passes
`wasteEjectAt` (20% of the tank) the program ejects it. That needs a reactor
access port set to output. If waste keeps piling up past `wasteAlarmAt`
anyway, an alarm says to check the access port. Fission pages show fuel and
waste side by side, and low fuel raises an alarm.

Each page has `START` / `STOP` (activate or deactivate). Reactor pages also
have `-10 -1 AU +1 +10`, where `AU`/`MA` toggles automatic rod control and
the other buttons set the rods by hand. Name units or override settings per
unit in `config.extreme.units`.

| Mod difference | Handled by |
| --- | --- |
| Extreme Reactors setters apply a tick later and never raise errors | Values are validated before sending, and only changes are written |
| Bigger Reactors reports temperatures in Kelvin | Converted to °C |
| Bigger Reactors has no battery when actively cooled, and object accessors (`battery()`, `rotor()`) | Hidden behind one adapter (`er_utils.lua`) |
| Bigger Reactors turbine vents can't be set from CC | Not touched by the program in either mod |
