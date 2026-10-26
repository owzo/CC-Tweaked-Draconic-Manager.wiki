One computer can run any number of Draconic reactors. Each reactor needs its
own pair of flux gates on the same wired network, and runs in its own control
loop, so a slow or broken reactor never delays the others.

- **Setup wizard:** with several reactors and nothing in `config.lua`, the
  first run asks, for each reactor peripheral, which gate feeds its injector
  and which takes its output, and lets you name it. If you put modems on two
  blocks of the *same* reactor, it appears twice: leave the input gate blank
  to skip the duplicate. The answers are saved; run `set draconic.units nil`
  to set up again.
- **Or list them in `config.lua`.** Per-reactor `settings` override the
  shared `config.reactor` values:

  ```lua
  config.peripherals.reactors = {
      {name = "Alpha", reactor = "draconic_reactor_0",
       inputGate = "flow_gate_0", outputGate = "flow_gate_1"},
      {name = "Beta",  reactor = "draconic_reactor_1",
       inputGate = "flow_gate_2", outputGate = "flow_gate_3",
       settings = {targetTemperature = 6500}},
  }
  ```

- **Monitors:** see [Menus and monitors](Menus-and-Monitors).
- **Logs:** log lines are tagged `[Alpha]`, and every reactor gets its own
  stats file (`logs/draconic_alpha.csv`).
