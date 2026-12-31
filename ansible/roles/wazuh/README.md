# Role: wazuh

**Owner:** Soulaimane

Installs Wazuh on `soc` and loads our rules.

## What this role does

- Starts `compose/wazuh/`
- Copies the rules of `detections/wazuh/`

Running it twice must change nothing the second time.

More details: [project plan](../../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), sections 4, 5.
