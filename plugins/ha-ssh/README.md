# ha-ssh

Home Assistant SSH skill for my HAOS instance running on a Raspberry Pi 4 at `homeassistant.local`.

## What it does

Automatically activates when you ask Claude to interact with Home Assistant — checking status, viewing logs, restarting, editing config, managing automations, etc.

## Contents

- **`skills/ha-ssh/`** — Context skill that injects HA-specific knowledge: connection details, `ha` CLI reference, config management scripts, integration inventory, and safe operation checklist.

## Installation

```bash
/plugin install ha-ssh@jsh
```

## Requirements

- SSH key auth to `root@homeassistant.local` already configured
- Local repo at `~/src/ha-ops/` with `scripts/pull.sh` and `scripts/deploy.sh`
