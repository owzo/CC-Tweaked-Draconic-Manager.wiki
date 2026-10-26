Contributions and test reports are welcome. See
[CONTRIBUTING.md](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/CONTRIBUTING.md) (tests, code style, the in-game test
report form) and the [code of conduct](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/CODE_OF_CONDUCT.md). Report security
problems privately as described in [SECURITY.md](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/SECURITY.md).
[ACCESSIBILITY.md](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/ACCESSIBILITY.md) covers what the UI does for
readability and its known limits.

## Trying it on your PC (CraftOS-PC)

[CraftOS-PC](https://www.craftos-pc.cc), by JackMacWindows
([MCJack123/craftos2](https://github.com/MCJack123/craftos2), MIT),
emulates a ComputerCraft computer with monitors in their own windows (click
one to touch it). Install it from its website; it is not bundled here. It cannot load
the reactor mods, so `tools/craftos/sim_world.lua` adds the test simulators
as peripherals (a Draconic reactor and energy core, a Bigger Reactors
reactor with a turbine, and a Mekanism fission reactor with a turbine),
attaches two monitors on the `top` and `left` sides, and runs
`main_control.lua` unchanged:

```text
craftos --mount-ro /repo=<path to this repository>
> /repo/tools/craftos/sim_world          (or: sim_world draconic | extreme | mekanism)
```

Press `c` on the computer screen to cut / restore the Mekanism coolant
(SCRAM test); hold Ctrl+T to stop. Monitor windows can be resized; the
dashboard re-fits itself.

`tools/craftos/run_scenario.sh <craftos build dir> <rom dir>` runs a
scripted end-to-end session on a virtual display (Xvfb, xdotool,
ImageMagick). It taps through every page, starts the reactors, uses manual
modes, changes and resets a setting, cuts the Mekanism coolant, silences
the alarm and stops the program with Ctrl+T. It checks every step and
saves screenshots of the real CraftOS-PC monitors
([latest results](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/docs/ui/craftos/results.txt)):

| Overview (56x38) | Draconic page | Alarm | 29x19 |
| --- | --- | --- | --- |
| ![](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/craftos/overview_running.png) | ![](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/craftos/draconic.png) | ![](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/craftos/alarm.png) | ![](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/craftos/small_29x19.png) |

This run found a real bug that the unit tests had missed: in CC:Tweaked,
changing a monitor's text scale fires `monitor_resize`. The display setup
answered every resize by setting up again, so any monitor at scale 0.5 got
stuck in a resize loop and lost taps. It is now fixed, with a regression
test.

## Wiki

The [wiki](https://github.com/owzo/CC-Tweaked-Draconic-Manager/wiki) is
generated from this README, `docs/GUIDE.md` and `tools/wiki/pages/`
(Home, Roadmap and status) by `tools/wiki/build_wiki.py`. The `wiki`
workflow publishes it on every push to `main`, so edit those files, not
the wiki pages.

## Screenshots

Screenshots in `docs/ui/` are generated: `python3 tools/screenshots/render.py`
(needs Pillow and lupa) runs `tools/screenshots/scenes.lua`, which drives
`main_control.lua` against the simulators and dumps the monitors.

```text
main_control.lua       scheduler: loads drivers, one coroutine per unit, UI, input, fail-safe exit
persist.lua            saved in-game settings and monitor pins (data/manager.db), settings schema
mek_utils.lua          Mekanism adapters, fission protection + burn governor
drivers/mekanism.lua   Mekanism fission / fusion / turbine / boiler units
alarms.lua             speaker / chat box / redstone alarm outputs, silence
totals.lua             long-term energy totals (data/totals.db)
updater.lua            update check and install from GitHub
drivers/draconic.lua   Draconic reactor units (wraps reac_utils)
drivers/extreme.lua    Extreme / Bigger Reactors units (wraps er_utils)
drivers/storage.lua    read-only energy storage, meter and Energy Network units
reac_utils.lua         Draconic discovery, gate adapter, controller (pure logic)
monitor_utils.lua      overview, unit pages, settings, graphs, navigation, touch hit-testing
theme.lua              16-colour palettes (obsidian, classic) and palette restore
er_utils.lua           Extreme / Bigger Reactors adapters and controllers
storage_utils.lua      storage adapters per mod API, J->FE, flow tracking, network aggregate
stat_utils.lua         event log, per-unit stats CSV, rotation, sink hook
log_shipper.lua        optional remote logging: bounded queue, batched HTTP POST, backoff
config.lua             user settings
install.lua            online installer
offline_install.lua    floppy-disk installer
tests/                 CC mock, reactor simulator, test suite
tools/log_collector.py remote log collector (Python 3.8+, standard library only)
```

Every push and pull request runs the tests automatically on GitHub (Lua 5.2
and 5.4, plus a Lua 5.1 syntax check of every shipped file; see
`.github/workflows/tests.yml`). To run them yourself, use any Lua 5.2+
interpreter from the repository root:

```shell
lua tests/run_tests.lua
python3 -m unittest discover -s tools -p "test_*.py"   # log collector
```

The suite has controller unit tests and closed-loop runs against an
approximate reactor model (`tests/reactor_sim.lua`). The model is transcribed
from DE's `TileReactorCore`, with both the 1.12 and 1.16+ rule sets. There is
also an end-to-end run of `main_control.lua` under a virtual-time CC:Tweaked
mock.
The simulator is only an approximation. Test new settings on a reactor you
can afford to lose.

## Adding support for another mod

Drivers are optional and independent: a missing driver file, or a mod that
isn't installed, only means its units don't appear. A driver is a file in
`drivers/` that returns `{id, label, discover(ctx)}`. `discover` returns a
list of units; each unit provides `run()` (its control loop),
`model()` / `summary()` (for the UI), `act(action)`, `failSafe(reason)` and
`record()`. See the header of `drivers/draconic.lua` for the full contract,
then add the file to `DRIVERS` in `main_control.lua` and to both installers.
The test suite checks that the installers ship every program file.

`tests/er_sim.lua` simulates Extreme/Bigger Reactors reactors and turbines
behind both mods' CC APIs, using the turbine formulas from Extreme Reactors'
source. The reactor model is deliberately simple (output follows rod
insertion with a heat lag): it checks that the controllers converge, not
real FE figures.
