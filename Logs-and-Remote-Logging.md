Everything the program logs goes through one place (`stat_utils.lua`) into
`config.logging.directory` (`logs/` by default):

| File | Content |
| --- | --- |
| `draconic.log` | Every event (all levels), all units |
| `reactor_stats.csv` / `draconic_<name>.csv` | Draconic reactor stats, one row per `statsInterval` |
| `extreme_<name>.csv` | Extreme/Bigger Reactors reactor and turbine stats |
| `*.old` | The previous copy after a file passed `maxFileBytes` |

There are two ways to read them outside Minecraft.

## Option 1: read the files on the host disk

ComputerCraft keeps each computer's files as plain files in the world
save, under `computercraft/computer/<computer id>/`. Run `id` in the
computer's shell to get its id. The log folder is then:

| Where the world runs | Log folder |
| --- | --- |
| Singleplayer (or Open to LAN) | `.minecraft/saves/<world>/computercraft/computer/<id>/logs/` |
| Dedicated server | `<server folder>/<level-name>/computercraft/computer/<id>/logs/` (`<level-name>` is `world` unless `server.properties` changes it) |

You can open or tail these files while the game runs. A computer's disk
is limited (`computer_space_limit`, 1,000,000 bytes by default), which is
why the files rotate. This only works when you can reach the machine
Minecraft runs on.

## Option 2: send the logs to a collector (any PC or server)

The program can also POST every log line and every CSV row, including the
CSV headers, to `tools/log_collector.py`. The collector writes real files,
one folder per in-game computer:

```text
cc-logs/computer-7-Reactors/draconic.log
cc-logs/computer-7-Reactors/reactor_stats.csv
```

The folder is `computer-<id>`, plus `-<label>` when the computer has a
label (unsafe characters become `_`). If you change the label, a new
folder is started.

Shipping runs in its own coroutine. It never blocks reactor control. Lines
wait in a bounded queue (`maxQueue`, 1000 by default) while the collector
is down. When the queue is full the oldest lines are dropped. The drop
count is written to the local log and sent with the next batch. Failed
sends are retried with exponential backoff, up to one attempt a minute.
Messages from startup are buffered (last 200 lines) and sent once the
controller is running. Lines logged during shutdown are only kept locally.

**1. Run the collector.** You need Python 3.8 or newer and no extra packages:

```shell
python3 -c "import secrets; print(secrets.token_urlsafe(24))"   # make a token
python3 tools/log_collector.py --token <token> --bind 0.0.0.0 --port 8780 --root cc-logs
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--token` | `$CC_LOG_TOKEN` | Shared secret (required) |
| `--bind` | `127.0.0.1` | Listen address. Use `0.0.0.0` (or the PC's LAN IP) when Minecraft runs on another machine |
| `--port` | 8780 | TCP port |
| `--root` | `./cc-logs` | Where the files go |
| `--max-bytes` | 10 MiB | Rotate a file to `.1` … `.N` beyond this size |
| `--backups` | 5 | Rotated copies kept per file |
| `--max-request` | 4 MiB | Largest accepted request body |

`GET /health` answers `{"ok": true}` so you can check that the collector is reachable.

**2. Allow the collector's address in CC:Tweaked.** By default CC:Tweaked
blocks every private address: localhost (127.0.0.0/8, ::1), LAN ranges
(10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16), link-local, 100.64.0.0/10
and others. The default rules are:

```toml
[[http.rules]]
    host = "$private"
    action = "deny"
[[http.rules]]
    host = "*"
    action = "allow"
    max_download = 16777216
    max_upload = 4194304
    max_websocket_message = 131072
    use_proxy = false
```

Rules are checked in order and the first matching rule that sets `action`
wins. Add an allow rule for your collector **above** the `$private` rule in
`computercraft-server.toml`:

```toml
[[http.rules]]
    host = "192.168.1.50"     # collector PC; "127.0.0.1" if it runs on the Minecraft machine
    port = 8780               # optional: only this port
    action = "allow"
[[http.rules]]
    host = "$private"
    action = "deny"
[[http.rules]]
    host = "*"
    action = "allow"
    max_download = 16777216
    max_upload = 4194304
    max_websocket_message = 131072
    use_proxy = false
```

`host` also accepts a CIDR range such as `"192.168.1.0/24"`. Keep
`[http] enabled = true`. If a rule is malformed, CC:Tweaked logs an error
and denies **all** HTTP, so check the game log after editing.

`computercraft-server.toml` is a per-world server config:

| Where the world runs | File |
| --- | --- |
| Singleplayer | `.minecraft/saves/<world>/serverconfig/computercraft-server.toml` (copy it to `.minecraft/defaultconfigs/` to apply it to new worlds) |
| Dedicated server | `<server folder>/<level-name>/serverconfig/computercraft-server.toml` |

Restart the world or server after editing it. A public `https://` URL,
for example the collector behind a reverse proxy with TLS, is allowed by
the default rules and needs no change.

**3. Turn it on in `config.lua`:**

```lua
config.logging = {
    ...
    remote = {
        enabled      = true,
        url          = "http://192.168.1.50:8780/ingest",
        token        = "<token>",
        batchSeconds = 5,       -- seconds between batches
        maxQueue     = 1000,    -- lines kept while the collector is down
        timeout      = 10       -- seconds per HTTP request
    }
}
```

Restart the program. At startup it checks that the `http` API exists, that
the URL is allowed (`http.checkURL`) and that a token is set. If any check
fails it logs a `WARN` explaining why, turns remote logging off, and keeps
logging locally. The reactors are not affected either way.

**Security notes**

- The token is the only thing stopping anyone who can reach the port from
  writing files into `--root`. Use a long random token. Anyone who can read
  `config.lua` on the computer can see it.
- Plain `http://` sends the token and the logs unencrypted. That is fine on
  your own LAN or on the same machine. **Don't expose the collector to the
  internet directly.** Put it behind a reverse proxy with TLS
  (Caddy, nginx) and use the `https://` URL, or use a VPN.
- Bind to `127.0.0.1` when Minecraft and the collector share a machine.
  Otherwise bind to the LAN address and firewall the port.
- The collector only writes `*.log`, `*.csv` and `*.txt` files with simple
  names inside its own folder. It rejects path traversal, absolute paths
  and symlinked folders.
