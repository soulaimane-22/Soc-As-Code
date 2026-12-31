# detections/suricata

**Owner:** Soulaimane

Custom Suricata rules.

## What goes here

| File | Content |
|---|---|
| `SID 1000000` | Canary: proves that Suricata saw the attacker. Never edited |
| `SID 1000001` | Port scan: 20 connections. This is the rule being tested |

## Rules

- `suricata -T` must accept the rules.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 5. Shared formats: [contracts.md](../../docs/contracts.md).
