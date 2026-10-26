| Key | Default | Meaning |
| --- | --- | --- |
| `peripherals.*` | `nil` | Force a peripheral name instead of auto-detecting |
| `reactor.targetTemperature` | 7000 | Regulated core temperature (°C) |
| `reactor.targetField` | 0.50 | Regulated field strength |
| `reactor.maxTemperature` | 8000 | Trip above this |
| `reactor.minField` | 0.20 | Trip below this |
| `reactor.minFuel` | 0.10 | Trip when remaining fuel is below this |
| `reactor.safeTemperature` | 3000 | Auto-restart only below this |
| `reactor.autoRestart` | true | Restart after temperature/field trips |
| `reactor.chargeInflow` | 2,000,000 | Input during warm-up (RF/t) |
| `reactor.maxInflow` | 100,000,000 | Input cap, also used for field emergencies |
| `reactor.maxOutflow` | 1,000,000,000 | Output cap (the regulator sets the real rate) |
| `reactor.outputAggressiveness` | 1.0 | Temperature loop gain multiplier |
| `reactor.controlInterval` | 0.05 | Seconds per control cycle (1 game tick) |
| `storage.*` | see [Energy storage](Energy-Storage) | Storage include/exclude/names, poll interval |
| `ui.textScale` | auto | Monitor text scale |
| `logging.statsInterval` | 10 | Seconds between CSV rows |
| `logging.directory` | `logs` | Folder for every log and stats file |
| `logging.remote.enabled` | false | Send all logs to `tools/log_collector.py` (see [Logs on a real computer](Logs-and-Remote-Logging)) |
| `logging.remote.url` / `token` | | Collector URL (`.../ingest`) and its `--token` |
| `logging.remote.batchSeconds` | 5 | Seconds between batches |
| `logging.remote.maxQueue` | 1000 | Lines kept while the collector is unreachable |
| `logging.remote.timeout` | 10 | Seconds per HTTP request |

The program checks the config at startup and refuses to run with
inconsistent limits (for example a target above the trip temperature).
