Tap `[i] Overview` (the top row of the Overview) for the System page:

- **Version** and **update check**. `CHECK` asks GitHub for the latest
  version; `UPDATE`, then `CONFIRM` within 10 seconds, puts every reactor in
  its fail-safe state, runs the official installer (which keeps your
  `config.lua`) and reboots into the new version. Source: `config.update.repoBase`.
- **Energy totals**: energy produced in the last 24 hours, lifetime total,
  and a per-hour bar chart, kept across reboots in `data/totals.db`. Each
  unit's Graphs page also starts with its own energy-per-hour chart.
- **Alarms**: how many are active, one row per active alarm (unit and
  message) when the monitor has room, and `SILENCE`.
- **Log shipping**: `OK` / `FAILING` and the number of queued lines when
  [remote logging](Logs-and-Remote-Logging#option-2-send-the-logs-to-a-collector-any-pc-or-server)
  is enabled.

![System page (57x38)](https://raw.githubusercontent.com/owzo/CC-Tweaked-Draconic-Manager/main/docs/ui/system_57x38.png)
