# Shared formats

These formats connect our three areas. As long as nobody changes them, each person can work alone.

**Rule:** once confirmed, a change to this file needs the agreement of all three.

**Status:** draft, to be reviewed and confirmed by Anas before coding starts.

## 1. Machines

| VM | `mgmt` address | `lab` address |
|---|---|---|
| `soc` | 192.168.56.10 | – |
| `target` | 192.168.56.20 | 192.168.57.20 |
| `attacker` | 192.168.56.30 | 192.168.57.30 |

## 2. Ports on `soc`

| Service | Port |
|---|---|
| Wazuh dashboard | 443 |
| Wazuh indexer | 9200 |
| Wazuh agents | 1514, 1515 |
| Wazuh API | 55000 |
| IRIS | 8443 |
| Shuffle web page | 3443 |
| Shuffle OpenSearch | not published |
| Grafana | 3000 |

## 3. Versions

| Tool | Version |
|---|---|
| Wazuh | 4.14.12 |
| DFIR-IRIS | 2.4.29 |
| Shuffle | to choose in part 1 (Anas) |
| Grafana | to choose in part 1 (Anas) |

## 4. `attacks.yml`

Written by Soulaimane, used by Achraf and Anas.

```yaml
- name: ssh_bruteforce              # always first: it is the canary
  technique: T1110.001
  run_on: attacker                  # attacker or target
  command: ./attacks/ssh_bruteforce.sh
  cleanup: ./attacks/ssh_bruteforce_cleanup.sh   # "" when there is nothing to clean
  log_file: /var/log/auth.log       # on the target
  log_check: "Failed password"
  expected_rule_id: 5763
  timeout_seconds: 120
```

## 5. Exit codes of `attacks.sh`

Written by Soulaimane, used by Achraf.

| Code | Meaning | What `deploy.sh` does |
|---|---|---|
| 0 | All attacks were detected | Keeps the version |
| 10 | The log arrived, but the alert is missing | Rolls back |
| 20 | The log is missing | `HOLD` |
| Any other | Unexpected error | `HOLD` |

Exception: when the canary (SSH brute force) fails, the result is always `HOLD`.

## 6. `deploy.log`

Written by Achraf, used by Anas to measure durations. One line per check, fields separated by a space:

```
2026-12-20T10:15:02Z r042 a1b2c3 health agent_connected FAIL
```

Fields: UTC time, run number, commit, stage, check, result (`OK` or `FAIL`).

## 7. `results.csv`

Written by Soulaimane's script, used by Anas. One line per attack played:

| Column | Example |
|---|---|
| `run_id` | `r042` |
| `commit` | `a1b2c3` |
| `attack` | `port_scan` |
| `technique` | `T1046` |
| `started_at` | `2026-12-20T10:16:00Z` |
| `alert_at` | `2026-12-20T10:16:09Z`, empty when there was no alert |
| `executed` | `OK` or `FAIL` |
| `log` | `OK` or `FAIL` |
| `alert` | `OK` or `FAIL` |

## 8. Sample alert

Written by Soulaimane, used by Anas: real Wazuh alerts saved as JSON in `tests/sample_alerts/`. The first one is the SSH brute force alert, the second is the EICAR alert.
