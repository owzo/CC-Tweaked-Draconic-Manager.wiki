# CC:Tweaked Draconic Manager

**Current version: v4.2** · [Repository](https://github.com/owzo/CC-Tweaked-Draconic-Manager) · [Roadmap and status](Roadmap-and-Status) · [Walkthrough](Walkthrough)

A ComputerCraft: Tweaked program that runs **Draconic Evolution** reactors
and, when installed, **Extreme Reactors** / **Bigger Reactors** reactors and
turbines and **Mekanism** fission, fusion, turbines and boilers, from one
computer with a touchscreen dashboard.

Each mod is optional: with only Draconic Evolution you get the Draconic
features, with only Extreme/Bigger Reactors you get those, and with both
everything shows up side by side.

For Draconic reactors it charges and starts them, holds the containment
field and core temperature at their targets, and trips to a controlled
shutdown on unsafe conditions.

![Overview on a 3x3 monitor (simulated)](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/overview_57x38.png)

**New here? Read the [illustrated walkthrough](Walkthrough)**: every
screen, button and alarm, step by step.

> [!WARNING]
> **Not tested in Minecraft yet.** What has been tested:
> - automated tests against reactor simulators;
> - a full end-to-end run in the [CraftOS-PC](https://www.craftos-pc.cc)
>   emulator (ComputerCraft 1.116.1 runtime, real monitors and touch), with
>   the mods replaced by those simulators ([results](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/docs/ui/craftos/results.txt)).
>
> Nothing has run in Minecraft with the real Draconic Evolution, Extreme /
> Bigger Reactors or Mekanism blocks. In game, rendering may vary and parts
> **may not work at all**, and the mods' real behaviour can differ from the
> simulators. Try it in a creative or test world first, keep backups, and
> set `config.ui.theme = "classic"` if the colours look wrong. Bug reports
> are welcome.

## Start here

| If you want to... | Read |
| --- | --- |
| See what it does | [Features](Features) |
| Build and wire it | [Requirements and wiring](Requirements-and-Wiring), then [Installation](Installation) |
| Run it the first time | [First run](First-Run) |
| Learn every screen and button | [Walkthrough](Walkthrough) (illustrated) |
| Run Extreme / Bigger Reactors, Mekanism or energy storage | [Extreme and Bigger Reactors](Extreme-and-Bigger-Reactors), [Mekanism](Mekanism), [Energy storage](Energy-Storage) |
| Tune a Draconic reactor hard | [How the reactor works](How-the-Reactor-Works), [Pushing to the edge](Pushing-to-the-Edge) |
| Read the logs on your PC | [Logs and remote logging](Logs-and-Remote-Logging) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Know what is tested and what is next | [Roadmap and status](Roadmap-and-Status) |
| Try it without Minecraft or contribute | [Development and testing](Development-and-Testing) |

Install on an in-game computer (HTTP API enabled; offline install: see
[Installation](Installation)):

```text
wget https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/install.lua install.lua
install
```
