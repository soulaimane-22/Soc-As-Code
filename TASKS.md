# Tasks: who does what, in which order

This is the overview. The details of each task are in the personal files: [Achraf](docs/tasks/achraf.md), [Soulaimane](docs/tasks/soulaimane.md), [Anas](docs/tasks/anas.md).

## How to read it

- **Start after** gives the steps that must be finished first. Two steps with the same "Start after" can be done **at the same time**.
- There are no dates. If your step is waiting, use the stand-in described in your personal file.
- When a step is finished, change ⬜ to ✅ in the same pull request as the work.
- Every step reaches `main` through a branch and a pull request, as explained in the [README](README.md#working-together).

## Part 1: it works by hand

One SSH attack goes from the attacker to an alert in Wazuh, then to Shuffle.

| Step | Who | Task | Start after | Details | Done |
|---|---|---|---|---|---|
| 1 | Anas | Review and confirm the shared formats in [contracts.md](docs/contracts.md) | – | [anas.md](docs/tasks/anas.md#part-1-it-works-by-hand) | ⬜ |
| 2 | Achraf | Create the 3 VMs, the networks and the profiles | 1 | [achraf.md](docs/tasks/achraf.md#part-1-it-works-by-hand) | ⬜ |
| 3 | Soulaimane | Start Wazuh | 1 | [soulaimane.md](docs/tasks/soulaimane.md#part-1-it-works-by-hand) | ⬜ |
| 4 | Anas | Start Shuffle and IRIS | 1 | [anas.md](docs/tasks/anas.md#part-1-it-works-by-hand) | ⬜ |
| 5 | Soulaimane | Connect the agent, launch the SSH brute force, save its alert | 2, 3 | [soulaimane.md](docs/tasks/soulaimane.md#part-1-it-works-by-hand) | ⬜ |
| 6 | Anas | Make the SSH alert reach Shuffle | 4, 5 | [anas.md](docs/tasks/anas.md#part-1-it-works-by-hand) | ⬜ |
| 7 | **Everyone** | **Check 1 on the full lab:** the alert reaches Shuffle, RAM and disk are measured | 6 | all three files | ⬜ |

## Part 2: it becomes code

The SOC is installed by files in Git, not by hand.

| Step | Who | Task | Start after | Details | Done |
|---|---|---|---|---|---|
| 8 | Achraf | Main playbook, `common` and `firewall` roles | 7 | [achraf.md](docs/tasks/achraf.md#part-2-it-becomes-code) | ⬜ |
| 9 | Soulaimane | `wazuh`, `agent` and `suricata` roles | 7 | [soulaimane.md](docs/tasks/soulaimane.md#part-2-it-becomes-code) | ⬜ |
| 10 | Anas | `shuffle`, `iris` and `grafana` roles | 7 | [anas.md](docs/tasks/anas.md#part-2-it-becomes-code) | ⬜ |
| 11 | Soulaimane | Port scan rules, and recorded logs for the CI | 9 | [soulaimane.md](docs/tasks/soulaimane.md#part-2-it-becomes-code) | ⬜ |
| 12 | Achraf | `deploy.sh`, without rollback | 8 | [achraf.md](docs/tasks/achraf.md#part-2-it-becomes-code) | ⬜ |
| 13 | Achraf | CI tests on every pull request | 8, 11 | [achraf.md](docs/tasks/achraf.md#part-2-it-becomes-code) | ⬜ |
| 14 | Anas | First version of the ATT&CK dashboard | 10, 11 | [anas.md](docs/tasks/anas.md#part-2-it-becomes-code) | ⬜ |
| 15 | **Everyone** | **Check 2 on the full lab:** a merge changes the SOC, a second install changes nothing | 8 to 14 | all three files | ⬜ |

## Part 3: it repairs itself

A broken rule is detected and the old version comes back.

| Step | Who | Task | Start after | Details | Done |
|---|---|---|---|---|---|
| 16 | Soulaimane | Cron and shell attacks, with their cleanups and rules | 15 | [soulaimane.md](docs/tasks/soulaimane.md#part-3-it-repairs-itself) | ⬜ |
| 17 | Achraf | Health checks, `HOLD` and rollback, tested with a fake `attacks.sh` | 15 | [achraf.md](docs/tasks/achraf.md#part-3-it-repairs-itself) | ⬜ |
| 18 | Anas | EICAR alert, VirusTotal lookup, case in IRIS | 15 | [anas.md](docs/tasks/anas.md#part-3-it-repairs-itself) | ⬜ |
| 19 | Soulaimane | `attacks.sh` and the automatic alert check | 16 | [soulaimane.md](docs/tasks/soulaimane.md#part-3-it-repairs-itself) | ⬜ |
| 20 | Anas | Normal traffic script | 18 | [anas.md](docs/tasks/anas.md#part-3-it-repairs-itself) | ⬜ |
| 21 | Achraf | Connect the real `attacks.sh` to `deploy.sh` | 17, 19 | [achraf.md](docs/tasks/achraf.md#part-3-it-repairs-itself) | ⬜ |
| 22 | **Everyone** | **Check 3 on the full lab:** a broken rule is rolled back automatically | 18, 20, 21 | all three files | ⬜ |

## Part 4: it reacts and is measured

The automated response is complete and every result is measured.

| Step | Who | Task | Start after | Details | Done |
|---|---|---|---|---|---|
| 23 | Achraf | Rebuild everything from zero, check that the attacker is isolated | 22 | [achraf.md](docs/tasks/achraf.md#part-4-it-reacts-and-is-measured) | ⬜ |
| 24 | Anas | Limited accounts, 1 hour of normal traffic, false positives counted | 22 | [anas.md](docs/tasks/anas.md#part-4-it-reacts-and-is-measured) | ⬜ |
| 25 | Soulaimane | Adjust the rules that raise false positives | 24 | [soulaimane.md](docs/tasks/soulaimane.md#part-4-it-reacts-and-is-measured) | ⬜ |
| 26 | Soulaimane | Play each attack 10 times | 25 | [soulaimane.md](docs/tasks/soulaimane.md#part-4-it-reacts-and-is-measured) | ⬜ |
| 27 | Anas | Compute the results, finish the dashboard | 23, 26 | [anas.md](docs/tasks/anas.md#part-4-it-reacts-and-is-measured) | ⬜ |
| 28 | **Everyone** | **Check 4 on the full lab:** the 5 demo scenarios work | 27 | all three files | ⬜ |

## Part 5: report and documentation

Someone who was not in the team can understand, install and judge the project.

| Step | Who | Task | Start after | Details | Done |
|---|---|---|---|---|---|
| 29 | **Everyone** | Fill in the [threat model](docs/threat-model.md), each for their own area | 28 | all three files | ⬜ |
| 30 | **Everyone** | Write the report (detailed README in English), each for their own area | 28 | all three files | ⬜ |
| 31 | Soulaimane | Assemble the report and check that it reads as one text | 29, 30 | [soulaimane.md](docs/tasks/soulaimane.md#part-5-report-and-documentation) | ⬜ |
| 32 | Anas | Record and edit the demo video, 5 minutes at most | 28 | [anas.md](docs/tasks/anas.md#part-5-report-and-documentation) | ⬜ |
| 33 | Achraf | Follow the README on a clean laptop, fix what is missing | 31 | [achraf.md](docs/tasks/achraf.md#part-5-report-and-documentation) | ⬜ |
| 34 | **Everyone** | Rehearse the live demo, then final check of the repository | 31 to 33 | all three files | ⬜ |
