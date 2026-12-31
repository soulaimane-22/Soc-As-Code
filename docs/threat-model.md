# Threat model

**Owner:** everyone. Each person fills in the entry points of their own area.

**Status:** structure only. The starting content is in section 9 of the [project plan](../Initiation-documentation/SOC_as_Code_Project_V3.5.md).

## 1. Assets: what we protect

| Asset | Why it matters |
|---|---|
| Detection rules | A changed rule can hide an attack |
| Secrets in the vault | They open every tool |
| Alerts and IRIS cases | Evidence of what happened |
| The `soc` VM | It runs everything |

## 2. Attackers: who attacks

| Attacker | Example |
|---|---|
| Outsider with a stolen GitHub account | Pushes a rule that hides an attack |
| Attacker who took over the target | Stops the agent, floods logs |
| Someone on the network | Reaches a web page of the SOC |
| Insider (a team member's mistake) | Merges a broken rule |

## 3. Entry points and STRIDE: from where

For each entry point, go through the six letters: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.

| Entry point | Filled in by | Threats | Mitigation |
|---|---|---|---|
| GitHub repository | Achraf | | |
| Vagrant NAT interface on `attacker` | Achraf | | |
| Wazuh agent on the target | Soulaimane | | |
| Wazuh web page | Soulaimane | | |
| Shuffle and IRIS web pages | Anas | | |
| Docker socket used by Shuffle | Anas | | |
