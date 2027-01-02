# zmk-config-totem-dongle

Please see [here](https://github.com/GEIGEIGEIST/zmk-config-totem/tree/master) for all details

## Firmware Versioning (Automated Practical SemVer)

Firmware releases use annotated Git tags (`vMAJOR.MINOR.PATCH`, never rewriting commit SHAs). The AI agent automatically evaluates each ZMK diff and creates the next tag after committing:

| Bump | Trigger | Examples |
| :--- | :--- | :--- |
| **MAJOR** (`X.0.0`) | Breaking typing / muscle-memory change | Base alpha moves, full layer rewrites (e.g., right numpad <-> `1-0` home row), moving or removing **core** typing triggers |
| **MINOR** (`x.Y.0`) | Non-breaking new capability | New layer (`num_word`/FN/Roblox), new adaptive/magic rule, new macro/shortcut, populating `&none` slots |
| **PATCH** (`x.y.Z`) | Tweaks, fixes, config, cleanups & reverts | Timing thresholds (`timeout-ms`, `quick-tap-ms`, `require-prior-idle-ms`, `max-prior-idle-ms`), BLE TX/PHY/queue, USB debug logging, label renames, reverts, utility/dead-combo removal |

- Docs-only commits (e.g., `README.md`) do not bump the firmware tag; tools resolve the nearest `v*` ancestor tag.
- Existing legacy tag `pre-numword-backup` (`4a09a8a`) is kept intact.
- Local Monkeytype server version (`serverVersion: 13` in `monkeytype-telemetry/desktop-runner/server.mjs`) is tracked separately from ZMK firmware tags.
- Create tags with `git tag -a vX.Y.Z <sha> -m "<BUMP>: <summary>"`. Do not push tags unless explicitly requested.



