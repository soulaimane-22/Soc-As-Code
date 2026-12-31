# attacks

**Owner:** Soulaimane

The four simulated attacks and the script that checks that each one raised its alert.

## What goes here

| File | Content |
|---|---|
| `attacks.yml` | The list of attacks and their expected alerts |
| `attacks.sh` | Runs the attacks one by one, the canary first |
| `check_detections.py` | Checks each attack: executed, log arrived, alert fired |
| `<attack>.sh` | One script per attack |
| `<attack>_cleanup.sh` | Puts the target back in its first state |

## Rules

- Scripts accept only the address of `target`.
- Cleanup is mandatory for the cron attack.
- `attacks.sh` exits 0, 10 or 20, and nothing else on purpose.

More details: [project plan](../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 5, 6. Shared formats: [contracts.md](../docs/contracts.md).
