# compose/wazuh

**Owner:** Soulaimane

Wazuh 4.14.12: manager, indexer and dashboard.

## What goes here

| File | Content |
|---|---|
| `docker-compose.yml` | The containers, with versions, ports and memory limits |

## Rules

- Indexer heap: 1 GB (`-Xms1g -Xmx1g`), `mem_limit: 2g`.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.2. Shared formats: [contracts.md](../../docs/contracts.md).
