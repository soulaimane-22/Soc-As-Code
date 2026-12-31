# compose

**Owner:** Soulaimane (`wazuh/`), Anas (`shuffle/`, `iris/`, `grafana/`)

One Docker Compose folder per SOC tool.

## What goes here

| File | Content |
|---|---|
| `wazuh/` | Wazuh manager, indexer, dashboard |
| `shuffle/` | Shuffle and its database |
| `iris/` | DFIR-IRIS |
| `grafana/` | Grafana |

## Rules

- Every image has an exact version, never `latest`.
- Every container has a `mem_limit`.
- Use the ports of `docs/contracts.md`: the default ports clash.
- No password in these files: they come from Ansible Vault.

More details: [project plan](../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.2. Shared formats: [contracts.md](../docs/contracts.md).
