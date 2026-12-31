# detections/wazuh

**Owner:** Soulaimane; the EICAR rule is written by Anas and reviewed by Soulaimane

Custom Wazuh rules.

## What goes here

| File | Content |
|---|---|
| `port scan rule` | ID 100100, child of 86601, only for Suricata SID 1000001, technique T1046 |
| `cron rule` | Persistent scheduled task, T1053.003 |
| `shell rule` | Suspicious shell command, T1059.004 |
| `EICAR rule` | File added in `/opt/eicar-drop`. The only alert sent to Shuffle |

## Rules

- Custom rule IDs start at 100000.
- Never edit rule 5763 (SSH brute force): it is the canary.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 5. Shared formats: [contracts.md](../../docs/contracts.md).
