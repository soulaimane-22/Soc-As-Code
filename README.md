# SOC as Code

A Security Operations Center (SOC) described entirely by files in Git. Every change is tested, installed, then checked with harmless simulated attacks. **If a change makes the SOC blind, the previous version comes back automatically.**

> **Status:** project skeleton. The folders and rules are ready; the code is not written yet.

## How it works

```mermaid
flowchart LR
    PR["Pull request"] --> CI["CI tests"]
    CI --> MAIN["main branch"]
    MAIN --> DEPLOY["deploy.sh + Ansible"]
    DEPLOY --> SOC["SOC updated"]
    SOC --> ATTACKS["4 simulated attacks"]
    ATTACKS -->|"alerts seen"| GOOD["Version kept"]
    ATTACKS -->|"alert missing"| BACK["Automatic rollback"]
```

Three virtual machines run on a laptop, in VirtualBox:

| VM | Role | Main tools |
|---|---|---|
| `soc` | Receives logs, raises alerts, opens cases | Wazuh, Shuffle, DFIR-IRIS, Grafana |
| `target` | Gets attacked and sends its logs | Wazuh agent, auditd, Suricata |
| `attacker` | Launches the simulated attacks | nmap, hydra |

## Simulated attacks

| Attack | MITRE ATT&CK |
|---|---|
| SSH brute force | T1110.001 |
| Port scan | T1046 |
| Persistent scheduled task (cron) | T1053.003 |
| Suspicious shell command | T1059.004 |

## Installation

Not available yet: the `Vagrantfile` is written in part 1. The goal is one command, `vagrant up`. To prepare a Fedora laptop, follow section 3.1.1 of the [project plan](Initiation-documentation/SOC_as_Code_Project_V3.5.md).

## Team

Who starts first, and the order of every step: **[TASKS.md](TASKS.md)**.

| Person | Area | Tasks |
|---|---|---|
| Achraf | Platform and pipeline | [achraf.md](docs/tasks/achraf.md) |
| Soulaimane | Detection and attacks | [soulaimane.md](docs/tasks/soulaimane.md) |
| Anas | Response and measurement | [anas.md](docs/tasks/anas.md) |

## Repository

| Folder | Content | Owner |
|---|---|---|
| [.github/workflows](.github/workflows/) | CI tests | Achraf |
| [ansible](ansible/) | Installation and configuration of the VMs | One role per owner |
| [compose](compose/) | Docker Compose files of the SOC tools | One folder per owner |
| [detections](detections/) | Wazuh and Suricata rules | Soulaimane |
| [attacks](attacks/) | Simulated attacks and the alert check | Soulaimane |
| [tests](tests/) | Recorded logs and sample alerts | Soulaimane |
| [deploy](deploy/) | Deployment and rollback | Achraf |
| [shuffle](shuffle/) | Automated response workflow | Anas |
| [grafana](grafana/) | ATT&CK coverage dashboard | Anas |
| [measure](measure/) | Measurements and results | Anas |
| [docs](docs/) | Contracts, threat model, results, tasks | Everyone |

## Working together

**Nobody pushes directly to `main`.** Every change goes through a branch and a pull request, because `main` is what the SOC installs.

**Branch names:** `area/subject`. The area is the tool or folder you change, the subject is what you do there. Some examples:

| Area | Example |
|---|---|
| `shuffle` | `shuffle/virustotal-lookup` |
| `iris` | `iris/limited-account` |
| `wazuh` | `wazuh/port-scan-rule` |
| `suricata` | `suricata/canary-rule` |
| `attacks` | `attacks/cron-cleanup` |
| `deploy` | `deploy/rollback` |
| `ci` | `ci/gitleaks-job` |
| `docs` | `docs/threat-model` |

**Example, for reference only** (replace the names with your own change):

```bash
git switch main && git pull
git switch -c shuffle/virustotal-lookup
# change your files
git add shuffle/
git commit -m "Add the VirusTotal lookup"
git push -u origin shuffle/virustotal-lookup
```

Then open a pull request on GitHub. The CI tests must pass once they exist, then you merge it yourself and delete the branch.

**A review is optional.** If you are stuck or not sure, ask a teammate to review before you merge. If you change someone else's folder, tell its owner.

Never commit a password, a key or the vault password.

## Ethical use

The attacks are simulations. They run only inside the isolated lab network, against our own `target` VM. No real malware is used.
