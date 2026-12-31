# deploy

**Owner:** Achraf

Installs each new version of `main`, tests it, and goes back to the last good version if an alert is missing.

## What goes here

| File | Content |
|---|---|
| `deploy.sh` | Runs the stages in order; one run at a time |
| `stages/` | One script per stage |

## Rules

- It runs from the installed copy in `/opt/soc-deploy/`. After a change here, run `vagrant provision soc`.
- Roll back only when the new commit is the cause. Otherwise, write `HOLD` and wait for a human.
- Without `last_good` (first install), a failure is always `HOLD`.

More details: [project plan](../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.4, 6. Shared formats: [contracts.md](../docs/contracts.md).
