# compose/shuffle

**Owner:** Anas

Shuffle: frontend, backend, Orborus (starts the workers) and OpenSearch.

## What goes here

| File | Content |
|---|---|
| `docker-compose.yml` | The containers, with versions, ports and memory limits |

## Rules

- Lower the OpenSearch heap from 3 GB to 1 GB, with `mem_limit: 2g`.
- Do not publish port 9200: Wazuh uses it.
- Replace `latest` with an exact version.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.2. Shared formats: [contracts.md](../../docs/contracts.md).
