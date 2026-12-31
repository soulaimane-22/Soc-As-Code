# detections

**Owner:** Soulaimane

The detection rules. This is the "detection as code" part of the project.

## What goes here

| File | Content |
|---|---|
| `wazuh/` | Custom Wazuh rules (XML) |
| `suricata/` | Custom Suricata rules |

## Rules

- Every rule for an attack carries its MITRE ATT&CK technique.
- Every new Wazuh rule comes with an attack log and a normal log in `tests/logs/`.

More details: [project plan](../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 5. Shared formats: [contracts.md](../docs/contracts.md).
