# Role: firewall

**Owner:** Achraf

Keeps the lab isolated.

## What this role does

- `soc` refuses connections started by `attacker`
- `attacker` can reach only the lab network, after nmap and hydra are installed

Running it twice must change nothing the second time.

More details: [project plan](../../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.3.
