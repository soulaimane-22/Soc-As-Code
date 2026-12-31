# shuffle

**Owner:** Anas

The automated response: EICAR alert, VirusTotal lookup, case in IRIS.

## What goes here

| File | Content |
|---|---|
| `workflow (JSON)` | The workflow exported from Shuffle |

## Rules

- Remove every key from the exported file before committing it.
- Only the EICAR alert is sent to Shuffle.
- VirusTotal free limit: 4 requests per minute. Wait 20 seconds between two tests.

More details: [project plan](../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 5. Shared formats: [contracts.md](../docs/contracts.md).
