| Button | Action |
| --- | --- |
| `<<<` `<<` `<` / `>` `>>` `>>>` (under Output Gate) | Output −/+ 100k, 10k, 1k RF/t (switches to manual) |
| `AU` / `MA` (middle of that row) | Toggle automatic temperature regulation (green = auto, yellow = manual) |
| `START` | Charge + activate; clears a latched trip |
| `STOP` | Controlled shutdown (field stays fed until cold) |

The layout follows [drmon](https://github.com/acidjazz/drmon)'s look:
- label on the left, value on the right
- full RF/t figures with separators
- colour-coded bars with half-cell precision and target markers (`|`)
- blank rows between sections
- the last action, or an active alarm, on the bottom line

The layout fits itself to the monitor: on a 3x3 it drops spacer rows first,
and larger monitors get more breathing room (taller START / STOP buttons,
trend charts).

## Theme

The default `obsidian` theme was designed in Google Stitch
([brief](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/docs/ui/stitch_prompt.md)): a dark violet control-room look. A
monitor has 16 colour slots and CC:Tweaked lets a program set each one to
any RGB value, so the manager recolours them at start-up and puts the stock
palette back on exit (the last screen then gets a red "MANAGER STOPPED"
banner, so a frozen dashboard is never mistaken for live data).

| Role | Colour | Used for |
| --- | --- | --- |
| background / panel / panel-alt / border | `#0f0d14` `#1b1822` `#262232` `#3d364f` | screen, cards, buttons, bar tracks |
| text / text-dim / white | `#e4e1eb` `#878196` `#ffffff` | values, labels, alarm text |
| ok / warn / danger | `#34d399` `#fbbf24` `#ef4444` | status, START / STOP, alarms |
| info / accent | `#38bdf8` `#a855f7` | rates, Draconic, changed settings |
| energy / heat / coolant / field | `#f97316` `#f43f5e` `#06b6d4` `#818cf8` | generation, temperatures, coolant / RPM, field / storage |

Set `config.ui.theme = "classic"` to keep the stock ComputerCraft colours
(for example when other programs share the monitors).

In manual mode, output increases ramp in at 1% of generation per cycle. An
interlock switches back to AUTO when the temperature passes a quarter of the
way from the target to the trip limit, or when it rises faster than 100 °C/s
above the target.
