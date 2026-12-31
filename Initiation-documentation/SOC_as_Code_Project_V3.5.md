# SOC as Code (P1): project plan — V3.5

> Team of 3 (Soulaimane, Anas, Achraf) · VMs on our own Fedora laptops, in VirtualBox · full lab needs 16 GB of RAM · everything runs locally, $0 · 5 parts, no fixed dates

## 1. The project in simple words

A **SOC** (Security Operations Center) is the security control room of a company. It collects logs from machines, spots attacks, raises alerts, and opens incident files.

Normally people configure a SOC by hand, by clicking in web pages. Nobody knows exactly what was changed, and an update can silently break a detection.

**"As code"** means that the whole SOC is described by files in Git. To change the SOC, you change a file. Then machines do the rest:

1. Test the change.
2. Install it on the SOC.
3. Launch harmless fake attacks to check that the SOC still sees them.
4. If an alert is missing because of the change, put the previous version back automatically.

**One-sentence pitch:** *we built a SOC that tests itself after every change and repairs itself when a change makes it blind.*

Step 4 is the heart of the project. If time runs out, cut anything except that (see the priorities in section 10).

## 2. Words you need

| Word | Meaning |
|---|---|
| **Log** | A line written by a machine: "failed login for root from 192.168.57.30" |
| **Detection rule** | "If you see this pattern in the logs, raise an alert" |
| **SIEM** | The software that collects logs and applies the rules. Ours is Wazuh |
| **Agent** | Small program on a monitored machine that sends its logs to Wazuh |
| **IDS** | Watches network traffic instead of logs. Ours is Suricata |
| **SOAR** | Automates the reaction to an alert. Ours is Shuffle |
| **CI** | Automatic tests that run on GitHub when someone proposes a change |
| **GitOps** | The SOC always copies what is in the `main` branch. Nobody edits it by hand |
| **Rollback** | Going back to the previous working version |
| **Idempotent** | Running the same Ansible code twice changes nothing the second time |
| **JVM heap** | Memory reserved by a Java program such as OpenSearch |
| **OOM killer** | Linux kills the biggest process when RAM runs out |
| **MITRE ATT&CK** | Public catalogue of attack techniques, each with an ID such as T1110 |
| **False positive** | An alert when nothing bad happened |

## 3. Architecture

```mermaid
flowchart TB
    subgraph GH["GitHub"]
        PR["Pull request"] --> CI["CI tests"] --> MAIN["main branch"]
    end
    subgraph HOST["Laptop running the full lab"]
        subgraph SOC["VM soc"]
            DEPLOY["deploy.sh + Ansible"]
            WAZUH["Wazuh"]
            SHUFFLE["Shuffle"]
            IRIS["DFIR-IRIS"]
            GRAFANA["Grafana"]
        end
        subgraph TARGET["VM target"]
            SENSORS["sshd, auditd, Suricata"]
            AGENT["Wazuh agent"]
        end
        subgraph ATTACKER["VM attacker"]
            TOOLS["nmap, hydra"]
        end
    end
    MAIN -->|"fetched every minute"| SOC
    DEPLOY -->|"installs and configures"| WAZUH
    DEPLOY -->|"configures (mgmt network)"| AGENT
    DEPLOY -->|"starts the fake attacks"| TOOLS
    TOOLS -->|"attacks (lab network)"| TARGET
    SENSORS --> AGENT
    AGENT -->|"logs (mgmt network)"| WAZUH
    WAZUH -->|"alert"| SHUFFLE
    SHUFFLE -->|"opens a case"| IRIS
    WAZUH -->|"measurements"| GRAFANA
```

`deploy.sh` also installs Shuffle, IRIS and Grafana. Attacks 3 and 4 run directly on the target, not from the attacker VM. These arrows are left out to keep the diagram readable.

### 3.1 Three virtual machines

There are only three VMs in the project. Their names and roles are the same on every laptop.

| VM | System | Role |
|---|---|---|
| **soc** | Ubuntu server | The control room: receives logs, raises alerts, opens cases, runs the deploy script |
| **target** | Ubuntu server | The victim: gets attacked and sends its logs to `soc` |
| **attacker** | Small Debian | The hacker: launches nmap and hydra. Not a full Kali, to save RAM |

**Where they run.** On each person's own laptop, inside VirtualBox. There is no shared server and no cloud. We share the **code** through GitHub, not the VMs: if one person breaks their VMs, the others are not affected.

**Everyone runs only the part they need.** What changes from one laptop to another is what is installed inside the VMs. A setting named `LAB_PROFILE` chooses it:

| Profile | Used by | `soc` | `target` | `attacker` | Total RAM |
|---|---|---|---|---|---|
| `detection` | Soulaimane | 5 GB: Wazuh | 1.5 GB: Wazuh agent, auditd, Suricata | 0.5 GB: nmap, hydra | 7 GB |
| `response` | Anas | 6 GB: Shuffle + IRIS, or Wazuh + Grafana | not started | not started | 6 GB |
| `pipeline` | Achraf | 2 GB: Docker, `deploy.sh`, a fake `attacks.sh` | 1 GB: basic Ubuntu | 0.5 GB: firewall | 3.5 GB |
| `full` (default) | Anyone, when needed | 10 GB: everything | 1.5 GB: same as `detection` | 0.5 GB: nmap, hydra, firewall | 12 GB |

These sizes are starting values. Correct them with the measurements of part 1.

In the `response` profile, a saved sample alert replaces the target and the attacker: Anas sends it to the Shuffle webhook and checks that a case opens in IRIS. For the Grafana dashboard, Anas stops Shuffle and IRIS and starts Wazuh and Grafana in the same VM.

**When the full lab is needed:** the check at the end of each part, the complete deploy and rollback, the measurements, the video and the live demo. It runs on any of our laptops with 16 GB of RAM, with the IDE and browser tabs closed. It does not have to stay on: when it starts, `deploy.sh` fetches the latest `main` and catches up.

**Automatic deployment runs only in the `full` and `pipeline` profiles.** In `detection` and `response`, the every-minute fetch is off, otherwise it would overwrite the changes being tested. There, Ansible applies the local files with `vagrant provision`.

### 3.1.1 Installing the VMs on Fedora

Nobody creates a VM or installs Ubuntu by hand. Each person installs three programs once:

| Program | Job |
|---|---|
| **VirtualBox 7.2** | Runs the VMs |
| **Vagrant 2.4.9 or newer** | Reads the `Vagrantfile` and creates the VMs in VirtualBox |
| **Git** | Downloads the project |

Ansible runs inside the VMs, so it is not installed on the laptops.

Fedora's own Vagrant package (2.3.4) is too old: VirtualBox 7.2 is supported from Vagrant 2.4.9. Add the HashiCorp repository first:

```bash
sudo curl -o /etc/yum.repos.d/hashicorp.repo https://rpm.releases.hashicorp.com/fedora/hashicorp.repo
sudo dnf install vagrant git
vagrant --version        # must show 2.4.9 or newer
VBoxManage --version     # must show 7.2.x
```

VirtualBox comes from the RPM Fusion repository (package `VirtualBox`). If a VM refuses to start because AMD-V or VT-x is already in use, Fedora's own virtualisation (KVM) is holding the processor: stop any KVM VM, then run `sudo modprobe -r kvm_amd` (or `kvm_intel` on an Intel laptop).

Then, once the `Vagrantfile` exists (part 1):

```bash
git clone https://github.com/soulaimane-22/Soc-As-Code.git
cd Soc-As-Code
LAB_PROFILE=detection vagrant up     # or response, pipeline
vagrant up                           # full lab
```

`vagrant up` downloads the Ubuntu and Debian images, creates the VMs, sets their RAM and networks, then starts Ansible, which installs the tools.

| Command | What it does |
|---|---|
| `vagrant up` | Create or start the VMs |
| `vagrant ssh soc` | Enter the `soc` VM |
| `vagrant provision` | Apply the local files again after a change |
| `vagrant halt` | Turn the VMs off and free the RAM |
| `vagrant destroy` | Delete the VMs; `vagrant up` rebuilds them |

Use the same `LAB_PROFILE` for every command on a given laptop. To avoid typing it each time, put `export LAB_PROFILE=detection` in `~/.bashrc`.

The Wazuh, Shuffle and IRIS web pages open in the laptop's normal browser, at the address of the `soc` VM.

### 3.2 Memory budget of the `soc` VM (full lab)

Shuffle's official docker-compose ships **its own OpenSearch**, and the Wazuh indexer is also OpenSearch. So the `soc` VM runs **two Java databases**. Rough estimate (to be replaced by real measurements):

| Service | Estimated RAM |
|---|---|
| Wazuh indexer (OpenSearch) | 1.5 – 2.5 GB |
| Wazuh manager + dashboard | 1 – 1.5 GB |
| Shuffle OpenSearch | 1.5 – 2.5 GB |
| Shuffle backend, frontend, workers | 0.5 – 1 GB |
| DFIR-IRIS (app, worker, Postgres, RabbitMQ) | 1 – 1.5 GB |
| Grafana | 0.2 GB |
| Ubuntu + Docker | 0.5 GB |
| **Total** | **6 – 9.5 GB of 10** |

**Why it matters:** if RAM runs out, Linux kills the indexer, alerts stop, and the test script would roll back a good commit. RAM problems would attack the core feature.

**Rules:**

- Cap the heap of **both** OpenSearch services: `OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g`. Shuffle's compose file reserves 3 GB by default, so it must be lowered.
- Pin every image to an exact version. Shuffle's compose file uses `latest`, so the SOC could change without any commit: choose the Shuffle version in part 1 and write it in `docs/contracts.md`.
- Set `mem_limit` on every container. For the two OpenSearch containers, use about **twice the heap** (`mem_limit: 2g` for `-Xmx1g`): OpenSearch also uses memory outside the heap, and a tight limit makes the container's OOM killer stop the indexer.
- Set `vm.max_map_count=262144` on the `soc` VM in the Ansible `common` role (applied to `soc` only). Without it, both OpenSearch containers fail at startup.
- In part 1, run `docker stats` with all services up, and write the numbers in `docs/results.md`.
- Keep the disk below 80%: when the disk fills up, OpenSearch makes its indices read-only and alerts stop.

### 3.3 Two networks

- `mgmt` 192.168.56.0/24: agent traffic and administration.
- `lab` 192.168.57.0/24: attacker to target only. Suricata listens here.

The firewall on `soc` refuses every connection started by `attacker`. Attack scripts accept only the target's IP address.

**Vagrant's NAT interface.** With VirtualBox, Vagrant gives every VM a first NAT interface with Internet access, so that `vagrant ssh` works. To keep the lab isolated, Ansible first installs nmap and hydra on `attacker`, then adds a firewall rule that blocks all outgoing traffic from `attacker` except the `lab` network and Vagrant's SSH. This is also written in the threat model.

### 3.3.1 Addresses and ports

By default, Wazuh and IRIS both want port 443, and Wazuh and Shuffle both want port 9200. So the ports are fixed here:

| VM | `mgmt` address | `lab` address |
|---|---|---|
| `soc` | 192.168.56.10 | – |
| `target` | 192.168.56.20 | 192.168.57.20 |
| `attacker` | 192.168.56.30 | 192.168.57.30 |

| Service on `soc` | Port | Change from the default |
|---|---|---|
| Wazuh dashboard | 443 | none |
| Wazuh indexer | 9200 | none |
| Wazuh agents | 1514, 1515 | none |
| Wazuh API | 55000 | none |
| IRIS | 8443 | `INTERFACE_HTTPS_PORT=8443` (default 443) |
| Shuffle web page | 3443 | none |
| Shuffle OpenSearch | not published | remove `9200:9200` from its compose file: only Shuffle's own containers use it |
| Grafana | 3000 | none |

### 3.4 Life of a change (the DevOps part)

```mermaid
flowchart TD
    A["Pull request on GitHub"] --> B{"CI tests pass?"}
    B -->|"no"| X["Merge blocked"]
    B -->|"yes"| C["Merge to main (review if asked)"]
    C --> D["deploy.sh starts (every minute)"]
    D --> H0{"HOLD file present?"}
    H0 -->|"yes"| Z["Exit: waiting for a human"]
    H0 -->|"no"| N{"New commit, not in bad_commits?"}
    N -->|"no"| Z2["Exit: nothing new"]
    N -->|"yes"| P{"SOC healthy BEFORE applying?"}
    P -->|"no"| I["INFRA_FAILURE + HOLD"]
    P -->|"yes"| E["Ansible applies it"]
    E --> F{"Health check OK after applying?"}
    F -->|"no"| R["Rollback to last good version"]
    F -->|"yes"| S{"Canary: SSH brute force alert seen?"}
    S -->|"no"| I
    S -->|"yes"| G["Attacks 2, 3, 4, one by one"]
    G --> L{"Logs arrived for each attack?"}
    L -->|"no"| I
    L -->|"yes"| H{"Expected alerts seen?"}
    H -->|"no"| R
    H -->|"yes"| K["Commit saved as last good"]
    R --> T{"Re-test on the old version OK?"}
    T -->|"yes"| B2["New commit added to bad_commits"]
    T -->|"no"| I
```

**Rollback rule:** roll back only when the failure comes from the new commit:

- The SOC was healthy before the deploy and unhealthy after → **rollback**.
- The canary passed, logs arrived, but an expected alert did not fire → the rule is broken → **rollback**.
- The SOC was already unhealthy, the canary failed, or logs did not arrive → infrastructure problem (RAM, disk, agent, network, indexer path) → **no rollback**, `INFRA_FAILURE` + `HOLD`.
- The re-test after a rollback fails → the old version does not work either → `INFRA_FAILURE` + `HOLD`.

This stops the system from rolling back a good commit because of a RAM or disk problem.

**The canary.** Attack 1 (SSH brute force) always runs first. Its rule, 5763, is a built-in Wazuh rule that the team never edits. So if it does not fire, the problem is not one of our rules: the path from the target to the indexer is broken (manager, Filebeat, indexer). If the canary passes, the whole path works, and a missing alert on attacks 2–4 points to their rules. Limit: a commit that breaks the collection of sshd logs would be reported as `INFRA_FAILURE` instead of being rolled back. With `HOLD`, a human sees it, so the risk is small.

**The `HOLD` state.** On `INFRA_FAILURE`, `deploy.sh` writes the file `state/HOLD` and stops. Every later run sees the file and exits at once, so the system does not repeat 4 attacks every minute, flooding alerts, IRIS cases and VirusTotal. A human fixes the problem and deletes the file. The next run then tries the same commit again.

**The first install.** `vagrant up` installs the SOC, but does not write `last_good`: nothing has been tested yet. The first run of `deploy.sh` tests the current commit and writes `last_good` if everything passes. If a check fails while `last_good` does not exist, there is nothing to go back to, so the result is always `HOLD`, never a rollback.

**`deploy.sh` runs from an installed copy.** `deploy.sh` is in the repository it deploys, so a bad commit could break the rollback itself. `vagrant up` therefore copies `deploy/` to `/opt/soc-deploy/` on the `soc` VM, and only this copy runs. The playbook started by `deploy.sh` never changes it. After a merge that changes `deploy/`, a human updates the copy with `vagrant provision soc`.

**State files on the `soc` VM** (`/opt/soc-deploy/state/`, not in Git):

| File | Content |
|---|---|
| `last_good` | The last commit that passed every test |
| `bad_commits` | One commit per line: commits that were rolled back. `main` keeps pointing at a bad commit after a rollback, so without this file the next run would try it again |
| `HOLD` | Present = stop and wait for a human |

**What a rollback restores:** configuration only (Wazuh rules, Suricata rules, Ansible config, compose files). Data is never deleted: alerts already stored and IRIS cases stay. After a rollback, the health check and the attacks run again to prove the SOC sees again.

The team fixes a bad commit with a new pull request.

### 3.5 CI on GitHub's own runners

Each tool runs in **its own job**, so a red job name shows directly where the problem is.

| Job | Question it answers |
|---|---|
| ansible-lint, yamllint | Is the code clean? |
| Gitleaks, Trivy | Is there a secret or a vulnerable dependency? |
| Molecule | Does one light Ansible role (`common`) work in a throwaway container, and is a second run idempotent? |
| wazuh-logtest | Does each Wazuh rule fire on recorded attack logs and stay silent on normal logs? |
| `suricata -T` | Is the Suricata config valid? |

The full Wazuh manager is not run inside Molecule: it is heavy and flaky on GitHub runners. Rules are tested with wazuh-logtest, and the real SOC is tested by the live attacks.

**Idempotence of the whole install.** Molecule only covers one role, but the professor asks that the whole install can be re-run without breaking anything. So, in part 2, run `ansible-playbook site.yml` twice: the second run must show `changed=0` in the `PLAY RECAP`. Tasks that always report "changed" (often `shell` or `command`) are fixed with `creates:` or `changed_when:`. A screenshot of the second run goes in `docs/results.md`.

### 3.6 Life of an attack (the SOC part)

```mermaid
sequenceDiagram
    participant A as Attacker
    participant T as Target
    participant W as Wazuh
    participant S as Shuffle
    participant I as DFIR-IRIS
    A->>T: Attack (example: SSH brute force)
    T->>T: Writes log lines
    T->>W: Agent sends the logs
    W->>W: A rule matches
    W->>S: Alert
    S->>S: Enriches the alert
    S->>I: Opens a case
```

## 4. Tools: decisions, one reason each

| Decision | Reason |
|---|---|
| **Wazuh 4.14.12, version pinned** | Wazuh 5.0 came out on 15 December 2026 and does not load 4.x XML rules. It also removes `wazuh-integratord`, which sends alerts to Shuffle in 4.x. Most tutorials and integrations still target 4.x |
| **Suricata on the target VM** | This is the setup in Wazuh's own guide. No network mirroring needed |
| **auditd on the target VM** | Records commands and file changes as log lines, so the rules can be tested in CI |
| **Shuffle + DFIR-IRIS 2.4.29** | Required by the professor. IRIS 3 is still a beta |
| **Vagrant + Ansible + Docker Compose** | VMs, then configuration, then services. `vagrant up` is the one-command install |
| **A pull script instead of ArgoCD, Flux or ansible-pull** | Approved by the professor. GitHub advises against self-hosted runners on public repos, and `ansible-pull` configures one machine itself, while we must test two machines together before accepting a version |
| **Bash scripts based on Atomic Red Team** | `Invoke-AtomicRedTeam` needs PowerShell. We copy the commands from the atomics YAML files into Bash, so the target needs no `pwsh` |
| **Ansible Vault for secrets** | Secrets are encrypted in the repo, one file per person. The vault password is shared privately between the three of us and stored on the `soc` VMs, never in Git |
| **Grafana reading the Wazuh indexer** | The ATT&CK coverage dashboard reads the alerts Wazuh already stores, with no extra database. Measurements go to `results.csv` |

## 5. The attacks

| # | Attack | ATT&CK | Launched with | Seen by |
|---|---|---|---|---|
| 1 | SSH brute force | T1110.001 | hydra, from attacker | sshd logs + built-in Wazuh rule |
| 2 | Port scan | T1046 | nmap, from attacker | Suricata, custom rule (plus a Suricata canary rule) |
| 3 | Persistent scheduled task (cron) | T1053.003 | Bash, based on Atomic Red Team, on target | auditd + custom Wazuh rule |
| 4 | Suspicious shell command | T1059.004 | Bash, based on Atomic Red Team, on target | auditd + custom Wazuh rule |

Number 4 replaces the professor's "suspicious PowerShell" example, because a Windows VM does not fit in 16 GB next to the SOC. **The professor approved this change.**

Each attack is described in one file, so that the test script stays generic:

```yaml
- name: ssh_bruteforce              # always first: it is the canary (section 3.4)
  technique: T1110.001
  run_on: attacker
  command: ./attacks/ssh_bruteforce.sh
  cleanup: ./attacks/ssh_bruteforce_cleanup.sh
  log_file: /var/log/auth.log
  log_check: "Failed password"
  expected_rule_id: 5763
  timeout_seconds: 120

- name: port_scan
  technique: T1046
  run_on: attacker
  command: ./attacks/port_scan.sh
  cleanup: ""
  log_file: /var/log/suricata/eve.json
  log_check: '"signature_id":1000000'  # Suricata canary rule: Suricata saw the attacker
  expected_rule_id: 100100          # our Wazuh rule: child of 86601, only for SID 1000001
  timeout_seconds: 120
```

Check the rule IDs and the SID in your own setup: an attempt on a user that does not exist triggers a different rule chain (5710 → 5712), and the generic Suricata rule ID (86601) may differ in your version.

**Port scan: what the log check proves.** For Suricata, the sensor and the rule are the same component: the alert line in `eve.json` *is* the alert. And flow events cannot be used instead: Suricata writes them only when a flow ends or times out, often tens of seconds after nmap finishes. So `detections/suricata/` holds **two rules**:

| SID | Rule | Role |
|---|---|---|
| 1000000 | Any SYN from the attacker's IP to any port **except 22**, fires on the first packet, never edited, `threshold: type limit, track by_src, count 1, seconds 10` | Suricata canary: proves Suricata saw the traffic and loaded its rules. Port 22 is excluded so that hydra (attack 1) does not use up the limit just before the port scan. The 10-second limit keeps the number of alerts small |
| 1000001 | Port scan with a threshold (20 connections) | The detection being tested |

Suricata alerts are written at once, so there is no delay problem. In demo scenario 3, rule 1000000 fires and rule 1000001 does not: "log OK, alert FAIL", and the system rolls back as intended.

**Port scan: why a custom Wazuh rule.** Every Suricata alert reaches Wazuh through the same generic rule, 86601, which has no ATT&CK technique. So `detections/wazuh/` holds rule 100100, a child of 86601 that matches only `alert.signature_id` 1000001 and carries the technique T1046. This does two things: the port scan appears on the ATT&CK dashboard, and another Suricata signature cannot make attack 2 pass.

**Cleanup is mandatory.** If the cron entry from attack 3 stays in the crontab, the next run changes nothing, no alert fires, and the system rolls back for no reason.

**Only new data counts.** An alert counts only if it has the expected rule ID, comes from the target agent, and was created after the attack started. The log check reads only the lines written after the attack started. Otherwise old alerts or old log lines would hide a broken rule or broken logging.

**Timeouts and retry.** Alerts are not instant, and rule 5763 waits for several failed logins before firing. Measure the real delay of each attack in part 3, set `timeout_seconds` to twice the largest delay, and query once more 30 seconds later before declaring "alert FAIL".

**Quiet window of the SSH canary.** After it fires, rule 5763 stays silent for a while (its `ignore` attribute; check the value in your Wazuh). Two canary runs inside that window give a false `HOLD`. Wait longer than that window between two canary runs, including the re-test after a rollback and the 10× measurement runs. The same applies to the Suricata canary (SID 1000000): leave more than 10 seconds between two port scans.

### Enrichment trap

Shuffle must enrich an alert. Looking up the attacker's IP in AbuseIPDB returns nothing useful, because our lab addresses are private. Instead, drop the **EICAR test file** (harmless, made to test antivirus software) in a dedicated folder on the target, for example `/opt/eicar-drop`, monitored in real time by Wazuh FIM. Wazuh reports its hash, Shuffle looks the hash up in VirusTotal, and the result goes into the IRIS case.

**VirusTotal rules:**

- The API key goes in `ansible/secrets/response.yml`, encrypted with Ansible Vault. It never goes in Git in clear text.
- The free API allows 4 requests per minute and 500 per day. When measuring, wait 20 seconds between two EICAR runs (`sleep 20`). Otherwise requests 5 and up fail with error 429, and the results would show failed enrichments although the system works.

**Only EICAR goes to Shuffle.** If every alert went to Shuffle, each deploy would open 4 IRIS cases, and the 10× measurement runs 40 or more. Wazuh sees EICAR through FIM, and the built-in "file added" rule fires for every new file in any monitored folder. So a small custom child rule matches "file added" in `/opt/eicar-drop` only, and the Shuffle `<integration>` block in `ossec.conf` is filtered with `<rule_id>` on that child rule.

## 6. Pipeline stages and diagnostics

Goal: when something fails, know **exactly where** without reading all the logs.

**Rules for `deploy.sh`:**

- Only one run at a time (`flock`): a full run takes several minutes and starts every minute.
- `deploy.sh` and its stages run from `/opt/soc-deploy/`, not from the fetched repository (3.4).
- Each stage is a separate script in `deploy/stages/`, run with `bash -e`. Bash functions would not work: `set -e` is ignored inside a function called on the left of `||`.
- Every check prints one line to the terminal and to `deploy.log`, for example `2026-12-20T10:15:02Z r042 a1b2c3 health agent_connected FAIL`. A text file and the exit code are enough to find the failing stage.

**Stages, in order:**

| # | Stage | If it fails | Exit code |
|---|---|---|---|
| 0 | Lock taken, or `HOLD` present | Exit quietly | 0 |
| 1 | `fetch` | fail | 20 |
| 1b | Nothing new (fetched commit = `last_good`), or commit in `bad_commits` | Exit quietly | 0 |
| 2 | `pre_health` | hold | 10 |
| 3 | `apply` | rollback | 30 |
| 4 | `post_health` | rollback | 40 |
| 5 | `canary` (SSH brute force) | hold | 45 |
| 6 | `attacks` 2–4: alert missing | rollback | 50 |
| 6 | `attacks` 2–4: log missing | hold | 55 |
| – | **Any other exit code** | hold | 59 |
| 7 | All passed | Commit saved in `last_good` | 0 |

- `fail` writes the line and exits. `hold` does the same and writes `state/HOLD`.
- `rollback` calls `hold` if `last_good` does not exist (first install). Otherwise it applies `last_good`, re-runs the checks, adds the commit to `bad_commits` (or calls `hold` if the re-test fails), and **always ends with `exit`**. If it returned, the next line would save the bad commit as good.
- The attacks script (written by Soulaimane) and `deploy.sh` (written by Achraf) share this contract: `attacks.sh` exits **0** when all passed, **10** for "alert missing", **20** for "log missing". These values are chosen because ordinary commands never return them. `grep` returns 1 and `curl` returns 7 or 28, so a stray failure must never look like a test result. Any unknown code means `HOLD`.

**The health check is split into small checks.**

| Check | If it fails, look at |
|---|---|
| All containers up | Docker, RAM |
| Wazuh indexer status green | OpenSearch |
| Disk below 80% | Disk |
| Agent connected | Network, agent |
| Suricata running | Suricata |

**Attacks run one by one, the canary first, and each is checked in 3 steps.**

| Step | Question | If it fails, look at |
|---|---|---|
| Executed | Did the attack script run? | Attack script, attacker VM |
| Log arrived | Is the `log_check` line among the new lines of the target's log file, and is the agent connected? | Agent, auditd, Suricata, network |
| Alert fired | Did the expected alert appear before the timeout, including one retry? | **The rule** (once the canary passed) |

The raw log is checked on the target, not inside Wazuh: Wazuh stores alerts, not every log line, and its archives would fill the disk. The canary covers the rest of the path.

Example output:

```
ssh_bruteforce   executed OK   log OK   alert OK     <- canary passed
port_scan        executed OK   log OK   alert FAIL   <- rule broken: rollback
cron_persist     executed OK   log FAIL              <- infra problem: HOLD
suspicious_shell executed OK   log OK   alert OK
```

## 7. The demo (5 scenarios)

| # | What we show | What it proves |
|---|---|---|
| 1 | A new rule goes from pull request to live alert | Detection as code |
| 2 | A broken Wazuh rule is refused by CI | Quality gate |
| 3 | **A broken rule passes CI, then is rolled back automatically** | The core of P1 |
| 4 | EICAR file: alert, VirusTotal, case in IRIS | Automated response |
| 5 | `vagrant destroy`, then `vagrant up` | The SOC really is code |

**How to prepare scenario 3.** The rule must be broken in a way CI cannot see. Take the port-scan rule and raise its threshold from 20 to 2,000,000 connections. The syntax is valid, so `suricata -T` accepts it, but it never fires. The live attack test shows "log OK, alert FAIL" for the port scan, and the SOC rolls back. Show the `deploy.sh` output during the demo.

Scenario 5 is too slow for a live demo. Show it in the video, sped up, with the measured time.

## 8. Results to measure

| Result | How |
|---|---|
| Detection rate per attack | Play each attack 10 times, count the alerts |
| Average detection delay | Alert time minus attack start time |
| Deployment duration | Timestamps written by `deploy.sh` |
| Rollback duration | From the failed test to the "last good" version running again |
| False positives | 1 hour of normal activity (logins, apt, web requests), count the alerts from our rules. The Suricata canary (SID 1000000) is left out of the count: it fires on any traffic from `attacker` by design. Write this choice in `docs/results.md` |
| ATT&CK techniques detected | Counted from the **real attack results**, not from the number of rules written |
| RAM per service | `docker stats` with all services running |

The test script appends each run to `results.csv`. A small Python script computes the averages and writes `docs/results.md`.

Grafana has **one dashboard: ATT&CK coverage** (techniques tested, techniques detected, detection rate). It reads the alerts already stored by Wazuh, because the rules of our 4 attacks carry a `rule.mitre.id`. The built-in rule 5763 reports T1110, the parent of T1110.001. No new index is needed.

Report what you measure, even when it is not perfect.

## 9. Security of the SOC itself

- TLS on Wazuh, IRIS and Shuffle. Reuse the self-signed certificates that the Wazuh Docker setup generates.
- No default passwords. All secrets in Ansible Vault, including the VirusTotal key. This covers the three tools that start with a default or generated password:
  - **Wazuh Docker** ships with default passwords for the indexer admin and the API user, documented publicly.
  - **DFIR-IRIS** generates a random admin password at first start and prints it in its logs.
  - **Shuffle** lets the first visitor of its web page create the admin account.

  Ansible passes every password from the Vault to the containers as environment variables before their first start (check each tool's docs for the exact variable names).
- Separate limited accounts: one that only reads alerts (test script), one that only creates cases (Shuffle).
- Two networks and a firewall (section 3.3).
- `main` protected by GitHub branch protection: no direct push, every change goes through a branch and a pull request, and CI must pass. A teammate's review is optional: we ask for it when we are stuck or not sure.

**Threat model (STRIDE), required.** The professor asks for three things: what we protect, who attacks, and from where. `docs/threat-model.md` follows that order.

**1. Assets (what we protect)**

| Asset | Why it matters |
|---|---|
| Detection rules | A changed rule can hide an attack |
| Secrets in the Vault | They open every tool |
| Alerts and IRIS cases | Evidence of what happened |
| The `soc` VM itself | It runs everything |

**2. Attackers (who attacks)**

| Attacker | Example |
|---|---|
| Outsider with a stolen GitHub account | Pushes a rule that hides an attack |
| Attacker who took over the target | Stops the agent, floods logs |
| Someone on the network | Reaches a web page of the SOC |
| Insider (a team member's mistake) | Merges a broken rule |

**3. Entry points (from where)**

| Entry point | Example of threat |
|---|---|
| GitHub repository | Malicious rule merged |
| Wazuh agent on the target | Agent stopped, or log flood to hide or fill the disk |
| Shuffle, IRIS, Wazuh web pages | Default password, missing TLS |
| Docker socket used by Shuffle | Whoever controls Shuffle controls the whole `soc` VM |
| Vagrant NAT interface on `attacker` | Lab not isolated from the Internet (section 3.3) |

**4. STRIDE per entry point.** For each entry point, go through the six letters (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege), write the threats that apply, and the mitigation in place or missing. Example: stolen GitHub account → Tampering → partly mitigated by branch protection and CI; a mandatory review or signed commits would make it stronger (bonus).

## 10. Execution plan

Rule: **always keep something that works.** Build one thin line from end to end, then widen it.

### 10.1 Priorities

Do not start a lower level before the level above it works.

| Level | Content |
|---|---|
| 🔴 **MUST** (without it, the project fails) | Wazuh + agent · 4 attacks with cleanup and automatic 3-step check (new log lines only) · custom Wazuh rule for the port scan (T1046) · SSH brute force as canary · timeouts from measured delays, with one retry · `deploy.sh` with `flock`, one script per stage, exit codes and `deploy.log` · "nothing new" exit, `bad_commits`, `HOLD` · health check (incl. disk) · **rollback** with re-test · CI (lint, Gitleaks, Trivy, wazuh-logtest, `suricata -T`) · RAM limits · Ansible Vault with every tool password · attacker outbound firewall · branch protection · threat model (assets, attackers, entry points, STRIDE) · README · video |
| 🟡 **SHOULD** (required by the professor: built second, never dropped) | Shuffle → IRIS with EICAR and VirusTotal, integration filtered to the EICAR rule · Grafana ATT&CK coverage dashboard · TLS and limited accounts · Molecule on one role with idempotence test · `site.yml` run twice with `changed=0` · all results of section 8 |
| 🟢 **COULD** (bonus, section 12) | Signed commits · IP blocking with human approval · configuration drift · ATT&CK Navigator export · Grafana dashboard of pipeline stages |

### 10.2 The five parts

The project is split into parts, not weeks. There are no dates: a part is finished when its "Finished when" column is true, not when a day has passed.

| Part | Goal | Finished when |
|---|---|---|
| **1. It works by hand** | 3 VMs, Wazuh, one agent, SSH brute force, heap and memory limits, **early Shuffle test** | The alert is visible in Wazuh, RAM and disk have been measured with all services running, and the same alert reaches a Shuffle webhook |
| **2. It becomes code** | Ansible roles, GitHub repo, CI, `deploy.sh` with `flock` and stages, without rollback | `vagrant up` rebuilds everything, a merge changes the SOC, and a second `site.yml` run shows `changed=0` |
| **3. It repairs itself** | The 4 attacks with cleanup, measured delays and timeouts, 3-step check, rollback rule | Demo scenarios 1, 2 and 3 work |
| **4. It reacts and is measured** | Shuffle to IRIS, Grafana, hardening, measurements | Demo scenarios 4 and 5 work, and every result in section 8 is measured |
| **5. Report and documentation** | Threat model, report (detailed README in English), video of 5 minutes at most, live demo | Someone outside the team can install the SOC with the README, and the live demo has been rehearsed |

The order of every step, and who starts first, is in `TASKS.md` at the root of the repository.

**Moving at different speeds.** Each person works when they want. Someone who finishes their tasks early starts their own tasks of the next part, using the stand-ins of section 10.4. Only the check on the full lab, at the end of each part, needs the work of all three.

**Why test Shuffle in part 1.** The link between Wazuh, Shuffle and IRIS is the biggest risk, and the full scenario is only finished in part 4. So in part 1, start Shuffle, create a workflow with only a webhook, add Shuffle's `<integration>` block with the webhook URL to Wazuh's `ossec.conf`, and check that the SSH brute force alert arrives. If it fails, we know it early. This work is reused in part 4.

### 10.3 Who does what

Soulaimane and Anas are strong in SOC, Achraf in DevOps. Each person owns whole folders, so that two people rarely edit the same file.

| | **Achraf: platform and pipeline** | **Soulaimane: detection and attacks** | **Anas: response and measurement** |
|---|---|---|---|
| **Builds** | `Vagrantfile` and profiles, networks, firewall, CI, `deploy.sh` and its stages, rollback | Wazuh, agent, auditd, Suricata, detection rules, the 4 attacks and cleanups, `attacks.sh` and the 3-step check, recorded logs | Shuffle, IRIS, EICAR and VirusTotal, Grafana, normal traffic and false positives, results |
| **Folders** | `Vagrantfile`, `.github/`, `deploy/`, `ansible/site.yml`, `ansible/inventory.yml` | `detections/`, `attacks/`, `tests/` | `shuffle/`, `grafana/`, `measure/` |
| **Ansible roles** | `common`, `firewall` | `wazuh`, `agent`, `suricata` | `shuffle`, `iris`, `grafana` |
| **Compose folders** | – | `compose/wazuh/` | `compose/shuffle/`, `compose/iris/`, `compose/grafana/` |
| **Secrets file** | `ansible/secrets/platform.yml` | `ansible/secrets/detection.yml` | `ansible/secrets/response.yml` |
| **Demo scenarios** | 3 (rollback), 5 (rebuild) | 1 (new rule), 2 (CI refuses) | 4 (EICAR to IRIS case) |

**Everyone:** TLS, passwords and limited accounts of their own tools, the threat model, the README and the video. Each person commits their own work, because the professor looks at the commits of each member. Each person must also be able to explain the other two areas.

**Part by part:**

| Part | Achraf | Soulaimane | Anas | Checked together on the full lab |
|---|---|---|---|---|
| 1 | VMs, networks, profiles | Wazuh, agent, SSH brute force | Shuffle webhook, IRIS started | An SSH alert reaches Shuffle; RAM and disk measured |
| 2 | CI, `deploy.sh` without rollback | Wazuh, agent and Suricata roles, first rules | Shuffle, IRIS and Grafana roles | A merge changes the SOC; second `site.yml` run shows `changed=0` |
| 3 | Rollback, `HOLD`, `bad_commits` | 4 attacks, cleanups, 3-step check | EICAR to VirusTotal to IRIS | A broken rule is rolled back |
| 4 | Rebuild test, hardening | Timeouts and rule tuning | Measurements, dashboard | All 5 demo scenarios |
| 5 | Report: installation and pipeline; README tested on a clean laptop | Report: detection and attacks; report assembled | Report: response and results; video | Live demo rehearsed |

### 10.4 How we avoid blocking each other

- **One Ansible role per tool**, not one big `soc` role that everyone edits.
- **One encrypted secrets file per person:** Git cannot merge two changes to the same encrypted file.
- **Stand-ins while waiting.** Achraf uses a fake `attacks.sh` that exits 0, 10 or 20. Anas sends a saved sample alert to Shuffle. Until the `Vagrantfile` is ready, Soulaimane and Anas start their tools directly with Docker Compose.
- **Changes in someone else's folder** go through a pull request like any other, and we tell the owner. Example: Anas adds the EICAR rule and the Shuffle `<integration>` block to the Wazuh files, and tells Soulaimane.
- **Shared formats, agreed before coding starts** in `docs/contracts.md` and changed only when all three agree:

| Format | Written by | Used by |
|---|---|---|
| `attacks.yml` fields (section 5) | Soulaimane | Achraf, Anas |
| `attacks.sh` exit codes 0, 10, 20 (section 6) | Soulaimane | Achraf |
| `deploy.log` line (section 6) | Achraf | Anas |
| `results.csv` columns | Soulaimane | Anas |
| Sample Wazuh alert (JSON) | Soulaimane | Anas |
| VM names, IP addresses and ports | Achraf | Everyone |

## 11. Repository

```
Soc-As-Code/
├── README.md              in English, with the architecture diagrams
├── TASKS.md               every step in order: who, and after what
├── Vagrantfile            the 3 VMs and the profiles                        Achraf
├── .github/workflows/     ci.yml (one job per tool)                         Achraf
├── ansible/
│   ├── site.yml                                                             Achraf
│   ├── inventory.yml                                                        Achraf
│   ├── secrets/           platform.yml · detection.yml · response.yml       one each
│   └── roles/
│       ├── common · firewall                                                Achraf
│       ├── wazuh · agent · suricata                                         Soulaimane
│       └── shuffle · iris · grafana                                         Anas
├── compose/               heap and mem_limit set
│   ├── wazuh/                                                               Soulaimane
│   └── shuffle/ · iris/ · grafana/                                          Anas
├── detections/            wazuh/ · suricata/                                Soulaimane
├── attacks/               attacks.yml · attacks.sh · check_detections.py    Soulaimane
│                          attack scripts, cleanup scripts
├── tests/                 logs/attack/ · logs/normal/ · sample_alerts/      Soulaimane
├── deploy/                deploy.sh                                         Achraf
│   └── stages/            fetch · pre_health · apply · post_health · canary · attacks
├── shuffle/               exported workflow (JSON)                          Anas
├── grafana/               ATT&CK coverage dashboard (JSON)                  Anas
├── measure/               normal traffic script · make_results.py           Anas
└── docs/                  contracts.md · threat-model.md · results.md       everyone
```

## 12. Bonus

Only when the 5 demo scenarios work and the results are measured, pick one or more:

- **Signed commits:** every commit must be signed, and `deploy.sh` runs `git verify-commit` before applying anything. Answers the "stolen GitHub account" threat.
- Blocking an IP after human approval (Shuffle can ask for it).
- Detecting configuration drift.
- Exporting the coverage to ATT&CK Navigator.
- A Grafana dashboard showing the pipeline stages of each run, built from `deploy.log`.

## 13. Changes from V3.3 to V3.5

- The VMs run on each person's Fedora laptop, not on one shared server. Four profiles choose what is started (3.1).
- Installation steps for VirtualBox and Vagrant on Fedora (3.1.1).
- Automatic deployment only in the `full` and `pipeline` profiles (3.1).
- Work split by name, with one owner per folder and a part-by-part table (10.3).
- Five parts without dates instead of four weeks; the last one is the report and documentation (10.2). The order of the steps is in `TASKS.md`.
- Fixed addresses and ports, because the defaults of Wazuh, IRIS and Shuffle clash (3.3.1).
- Every image pinned; Wazuh 4.14.12 instead of 4.14.7 (3.2, 4).
- Custom Wazuh rule 100100 for the port scan, tagged T1046. It replaces `expected_field` (5).
- First install without `last_good`, and `deploy.sh` run from an installed copy (3.4, 6).
- The SHOULD level is required by the professor, so it is never dropped (10.1).
- Rules to avoid blocking each other: one Ansible role and one secrets file per owner, stand-ins, shared formats (10.4).
- `attacks.sh` and `check_detections.py` belong to Soulaimane and move to `attacks/`; `make_results.py` belongs to Anas and moves to `measure/` (10.3, 11).

The next step is building: the measurements of part 1 will teach more than another version of the plan.

### Changes from V3.2 to V3.3

- Port scan log check uses a Suricata canary rule (SID 1000000, limited to one alert per 10 seconds, port 22 excluded) instead of flow events, which are written late (5).
- Stage order corrected: `fetch` comes before the "nothing new" check (6).
- Exit codes of `attacks.sh` written down (0, 10, 20), so B and C use the same values (6).
- Quiet window of rule 5763 between two canary runs (5).
- EICAR dropped in a dedicated folder, with a custom child rule sent to Shuffle (5).
- Suricata canary excludes port 22 and uses a 10-second limit, so the SSH attack does not silence it before the port scan (5).

## 13a. Changes from V3.1 to V3.2

- Port scan log check now looks for Suricata flow events from the attacker, so demo scenario 3 ends in a rollback, not in `HOLD` (5).
- Exit-code rule: any unexpected exit code means `HOLD`, and `rollback` always exits (6).
- Shorter plan: code snippets removed from sections 5 and 6 and replaced by rules and a stage table. The code itself goes in the repository.

## 13b. Changes from V3 to V3.1

- Each stage is a separate script run with `bash -e`: `set -e` does not work inside functions on the left of `||` (6).
- The log check reads only lines written after the attack started (5).
- SSH brute force runs first as a canary, because its rule is built-in: if it fails, the problem is infrastructure, not our rules (3.4, 6).
- Port scan matched on the Suricata SID with `expected_field`, not only on the generic rule ID (5).
- `HOLD` state after `INFRA_FAILURE` and after a failed re-test (3.4).
- "Nothing new" exit and a `bad_commits` file (3.4, 6).
- Shuffle integration filtered so only the EICAR alert opens an IRIS case (5).
- `vm.max_map_count`, and `mem_limit` about twice the heap for OpenSearch (3.2).
- Section 4 Grafana line corrected (4).

## 14. Changes from V2 to V3

- Memory budget, heap limits, `mem_limit`, disk check (3.2).
- Pre-deploy health check and a rollback rule that ignores infrastructure failures (3.4).
- Rollback scope: configuration only, followed by a re-test (3.4).
- One CI job per tool; Molecule only for light roles, with an idempotence test (3.5).
- Professor's approval of the pull script and of the Linux shell attack (4, 5).
- Bash scripts based on Atomic Red Team instead of `Invoke-AtomicRedTeam` (4).
- Second reason to pin Wazuh 4.14.7 (4).
- Cleanup scripts, `log_check`, and strict alert matching (5).
- VirusTotal key in Vault and 20 seconds between EICAR runs (5).
- New section on pipeline stages and diagnostics (6).
- ATT&CK coverage dashboard based on real results; RAM measured (8).
- MUST / SHOULD / COULD priorities (10.1).
- Signed commits moved to bonus; branch protection kept (9, 12).
- Attacker outbound firewall because of Vagrant's NAT interface (3.3).
- Idempotence check of the whole `site.yml` (3.5).
- Timeouts from measured delays, with one retry before "alert FAIL" (5, 6).
- `flock` so that only one deploy runs at a time (6).
- Every tool password (Wazuh, IRIS, Shuffle) in the Vault (9).
- Threat model organised as assets, attackers, entry points, then STRIDE (9).
- Early Shuffle webhook test at the start of the project (10.2).
- Kept simple on purpose: pipeline logs in a text file, the log check done on the target instead of the Wazuh archives, results in a CSV file, and one Grafana dashboard that reads the existing Wazuh alerts (6, 8).

## 15. Sources

- [Wazuh 5.0.0 release notes](https://documentation.wazuh.com/current/release-notes/release-5-0-0.html)
- [Wazuh 4.14.12 release](https://github.com/wazuh/wazuh/releases/tag/v4.14.12)
- [Wazuh on Docker, requirements (4.12 docs)](https://documentation.wazuh.com/4.12/deployment-options/docker/prerequisites.html)
- [Wazuh indexer tuning (heap size)](https://documentation.wazuh.com/current/user-manual/elasticsearch/elastic-tuning.html)
- [Wazuh ruleset as code (RaC)](https://wazuh.com/blog/wazuh-ruleset-as-code-rac/)
- [Suricata with Wazuh (4.8 docs)](https://documentation.wazuh.com/4.8/proof-of-concept-guide/integrate-network-ids-suricata.html)
- [Shuffle install guide](https://github.com/frikky/shuffle/blob/master/.github/install-guide.md)
- [DFIR-IRIS repository](https://github.com/dfir-iris/iris-web)
- [GitHub: adding self-hosted runners](https://docs.github.com/en/enterprise-server@3.22/actions/how-tos/manage-runners/self-hosted-runners/add-runners)
- [GitLab WATCH: automated detection testing framework](https://about.gitlab.com/blog/automated-detection-testing-framework/)
- [SIEMulate: automating attack simulations for SIEM validation (GWU thesis)](https://scholarspace.library.gwu.edu/concern/gw_etds/3197xn07k)
