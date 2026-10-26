![Overview on a 3x3 monitor at text scale 0.5 (57x38), simulated](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/overview_alarm_57x38.png)

> [!NOTE]
> Screenshots are simulated (see the warning at the top). The
> [walkthrough](Walkthrough) shows every page with what each part does.

With more than one unit (reactor, turbine or energy store), every monitor
opens on the **Overview**: total generation in the top bar (tap it for the
System page), then one card per unit with its mod tag (`DE`, `ER`, `BR`,
`MK`...), name, status, key reading, a bar and its alarm strip. Monitors 55
columns or wider (a 3x3 at text scale 0.5 is 57x38) show two columns of
cards. Tap a card to open that unit's page. If there are more cards than
fit, `<` / `>` in the footer pages through them; the rest of the footer
shows the first active alarm (tap it to silence the alarm sound).

| Unit page (57x38) | Graphs (57x38) | Compact 3x3 at scale 1 (29x19) |
| --- | --- | --- |
| ![Draconic page](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/detail_57x38.png) | ![Graphs](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/graphs_57x38.png) | ![Compact overview](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/overview_29x19.png) ![Compact unit page](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/detail_29x19.png) |

Every unit page has a navigation row at the top:

| Button | Opens |
| --- | --- |
| `<` / `< Back` | Back to the Overview |
| `G` | **Graphs**: history charts. Draconic: temperature, field, saturation, output. Fission: buffer, generation, rods. Turbine: RPM, generation, steam flow. Storage: charge, net flow, input, output. Energy Network: generation, consumption, storage net, charge. One sample every `ui.graphInterval` seconds. The first chart is energy per hour over the last day. |
| `S` | **Settings**: the unit's tunable values, each with `-` / `+` |
| `X` | Back to the unit page (from Graphs or Settings) |

Charts use ComputerCraft's 2x3-dot characters, so a 57-wide monitor plots
110 points per chart. Line charts zoom to the range of their samples (the
range is printed beside the title); bar charts start at zero. On tall
monitors the unit page fills its spare rows with live trend charts.

**Settings apply immediately and are saved** (`data/manager.db`), so they
survive reboots. A value changed from its `config.lua` default is shown in
purple, with the default beside it on wide monitors. Linked limits are enforced: a target can never pass its trip
limit, and Draconic field and temperature targets stay inside their trips.
`RESET` returns that unit to its `config.lua` values.

| Unit | Settings |
| --- | --- |
| Draconic | Target / trip temperature, target / trip field, restart temperature, auto-restart |
| Fission | Buffer band low / high |
| Turbine | Target RPM, steam cut-off RPM, coils-off / coils-on buffer levels |

**Dedicated monitors:** `PIN HERE` on a unit's Settings page keeps that
monitor on that unit, remembered across reboots; press `UNPIN` to free it.
The same can be set in `config.lua`, by unit name:

```lua
config.ui.monitorUnits = {monitor_1 = "Alpha", monitor_2 = "Turbine 1"}
```

Any mix works: one monitor on the Overview, others pinned to single reactors.
Each monitor navigates on its own.
