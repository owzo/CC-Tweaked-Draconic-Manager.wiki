Energy stores on the network are found automatically and shown read-only
next to the reactors, each with its own page (stored, capacity, input,
output, net flow, time to full or empty, charge bar) and graphs. Storage is
optional and works with any mix of reactor mods. Everything is shown in FE
(= RF) per tick.

| Mod / block | How it is detected | Flow figures |
| --- | --- | --- |
| Draconic Evolution energy core | Energy **pylon** (`draconic_rf_storage`) | Input / output per tick from the pylon (DE 1.18+), else its net transfer |
| Mekanism induction matrix | **Induction Port** (`inductionPort`) | `getLastInput` / `getLastOutput` |
| Mekanism energy cube | `basicEnergyCube` … `creativeEnergyCube` | Measured from the stored energy |
| Flux Networks | Flux **Controller** with the [UnlimitedPeripheralWorks](https://github.com/SirEdvin/UnlimitedPeripheralWorks) addon (`flux_controller`): network energy and `getStatistic()` input/output. Flux Networks itself has no CC support on 1.20.1 | Network input / output |
| Powah energy / ender cells | Advanced Peripherals (`energyCell`, `enderCell`), or CC's generic peripheral without it | Measured |
| EnderIO capacitor banks, Thermal energy cells, anything else with Forge energy | CC:Tweaked's generic **`energy_storage`** peripheral (`getEnergy` / `getEnergyCapacity`) on a wired modem | Measured |
| Advanced Peripherals **Energy Detector** (`energyDetector`) | Shown as an **Energy Meter**: the FE/t passing through it. Never changes its limit | Measured by the block |

Notes from the mods' source:

- **Mekanism reports Joules.** They are converted to FE with Mekanism's own
  `mekanismEnergyHelper.joulesToFE` (so a server's custom conversion rate is
  honoured), or 2.5 J = 1 FE when that API is missing.
- CC's generic `energy_storage` returns 32-bit numbers, so a block holding
  more than 2.1G FE reads as 2.1G (its page then says `OVER 2.1G`). Use the
  mod's own peripheral where one exists (pylon, induction port).
- CC only offers the generic peripheral for blocks **without** a peripheral
  of their own, and per side: a side configured to "none" may show nothing.
- Draconic tier-8 cores beyond the 64-bit range are read through the pylon's
  `...InNotation` methods.

**Nothing is counted twice:**

- Peripherals other drivers control (Draconic reactors and flux gates,
  Extreme/Bigger Reactors computer ports) are skipped.
- Generic energy blocks of reactor mods (reactor/turbine power taps) and
  Flux Networks plugs/points (only a small transfer buffer) are skipped.
- Several ports of one induction matrix (same multiblock bounds), and several
  blocks of one EnderIO capacitor bank or Powah ender network (same type and
  identical readings at discovery), count once. Two separate stores of the
  same type that read exactly the same at that moment would also be merged;
  name them in `exclude`/`include` if that ever happens.

## Flow math

For each store the **net flow** (+ charging, − discharging) is
`input − output` when the mod reports both, the mod's own net figure when
it reports one, otherwise the change in stored energy over game time
(`Δstored / Δticks`). Rates are smoothed with a 5-second exponential
average. **Time to full** is `(capacity − stored) / net`, **time to empty**
`stored / −net`.

The **Energy Network** (its own card, page and graphs, plus a line under the
Overview total) adds everything up:

```text
generation   = sum of producing units' output   (Draconic output gate, ER/BR FE)
storage net  = sum of every store's net flow
consumption  = generation − storage net          (includes the Draconic injector draw)
```

Example: a Draconic reactor outputs 60M RF/t into an energy core and the core
gains 35M RF/t, so the base (injector included) uses 25M RF/t. Generation
the program does not control (solar, other generators) is not counted, so
consumption is a lower bound in that case. Stats go to
`logs/storage_<name>.csv` and `logs/energy_network.csv`.

## Configuration

```lua
config.storage = {
    enabled = true,
    include = {},     -- non-empty: use ONLY these peripherals (also forces skipped ones)
    exclude = {},     -- never use these
    names   = {inductionPort_0 = "Main Matrix"},
    pollInterval = 1  -- seconds; every reading costs a server tick
}
```

Entries are peripheral names as `peripherals` prints them; `*` matches
anything (`"enderio:*"`). `config.peripherals.energyCore` still works: that
peripheral becomes the **primary** store, the one shown on Draconic reactor
pages (otherwise the first Draconic pylon, then the first other store).
