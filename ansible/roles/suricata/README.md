# Role: suricata

**Owner:** Soulaimane

Installs Suricata on `target`, listening on the lab network.

## What this role does

- Copies the rules of `detections/suricata/`
- Sends `eve.json` to Wazuh through the agent

Running it twice must change nothing the second time.

More details: [project plan](../../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), sections 4, 5.
