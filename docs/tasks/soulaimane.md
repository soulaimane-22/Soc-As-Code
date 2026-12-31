# Soulaimane: detection and attacks

**VM profile:** `detection`

**So you never wait:** start Wazuh with Docker Compose until the `Vagrantfile` is ready.

Tick a box in the same pull request as the work. The order of the steps between the three of us is in [TASKS.md](../../TASKS.md). There are no dates: go at your own speed, and start your tasks of the next part when you are ready.

## Part 1: it works by hand

- [ ] Confirm `docs/contracts.md` with the team
- [ ] Protect the `main` branch on GitHub (only the owner of the repository can do it)
- [ ] Wazuh in `compose/wazuh/`, with memory limits
- [ ] Wazuh agent connected
- [ ] SSH brute force, and its alert seen in Wazuh
- [ ] Save this alert in `tests/sample_alerts/` for Anas

**Checked together on the full lab:** An SSH alert reaches Shuffle; RAM and disk are measured.

## Part 2: it becomes code

- [ ] Role `wazuh`
- [ ] Role `agent`, with auditd
- [ ] Role `suricata`
- [ ] Suricata rules 1000000 and 1000001
- [ ] Wazuh rule 100100 (port scan, T1046)
- [ ] Attack and normal logs in `tests/logs/` for the CI

**Checked together on the full lab:** A merge changes the SOC; a second `site.yml` run shows `changed=0`.

## Part 3: it repairs itself

- [ ] Cron attack, its cleanup and its rule
- [ ] Shell attack, its cleanup and its rule
- [ ] `attacks.yml`
- [ ] `check_detections.py`: executed, log arrived, alert fired
- [ ] `attacks.sh` with exit codes 0, 10, 20
- [ ] `results.csv`
- [ ] Real delay of each attack measured, timeouts set
- [ ] Demo scenarios 1 and 2: new rule, broken rule refused by CI

**Checked together on the full lab:** A broken rule is rolled back automatically.

## Part 4: it reacts and is measured

- [ ] Rules adjusted after the false positive test
- [ ] Each attack played 10 times
- [ ] Read-only Wazuh account for the test script
- [ ] TLS and passwords of Wazuh checked

**Checked together on the full lab:** The 5 demo scenarios work and every result is measured.

## Part 5: report and documentation

- [ ] Threat model: Wazuh agent, Wazuh web page
- [ ] Report: detection rules, attacks, ATT&CK techniques
- [ ] Video and live demo: scenarios 1 and 2
- [ ] Assemble the report and check that it reads as one text

**Checked together:** the live demo is rehearsed and the repository is complete.
