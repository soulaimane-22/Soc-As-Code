# compose/iris

**Owner:** Anas

DFIR-IRIS 2.4.29: application, worker, PostgreSQL, RabbitMQ and nginx.

## What goes here

| File | Content |
|---|---|
| `docker-compose.yml` | The containers, with versions, ports and memory limits |

## Rules

- Set `INTERFACE_HTTPS_PORT=8443`: Wazuh uses 443.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.2. Shared formats: [contracts.md](../../docs/contracts.md).
