# compose/grafana

**Owner:** Anas

Grafana, which reads the alerts stored in the Wazuh indexer.

## What goes here

| File | Content |
|---|---|
| `docker-compose.yml` | The containers, with versions, ports and memory limits |

## Rules

- Use a read-only Wazuh account.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.2. Shared formats: [contracts.md](../../docs/contracts.md).
