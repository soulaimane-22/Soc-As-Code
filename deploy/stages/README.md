# deploy/stages

**Owner:** Achraf

One script per stage, each run with `bash -e`.

## What goes here

| File | Content |
|---|---|
| `fetch` | Gets the new commit |
| `pre_health` | Is the SOC healthy before the change? |
| `apply` | Runs Ansible |
| `post_health` | Is it still healthy after? |
| `canary` | SSH brute force: does the whole path work? |
| `attacks` | Attacks 2 to 4 |

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 6. Shared formats: [contracts.md](../../docs/contracts.md).
