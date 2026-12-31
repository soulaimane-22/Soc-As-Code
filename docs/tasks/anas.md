# Anas: response and measurement

**VM profile:** `response`

**So you never wait:** send a saved alert from `tests/sample_alerts/` to the Shuffle webhook.

Tick a box in the same pull request as the work. The order of the steps between the three of us is in [TASKS.md](../../TASKS.md). There are no dates: go at your own speed, and start your tasks of the next part when you are ready.

## Part 1: it works by hand

- [ ] Review `docs/contracts.md`, correct it if needed, and change its status to "confirmed". **Step 1: the others start after it**
- [ ] Shuffle in `compose/shuffle/`: version chosen, heap at 1 GB
- [ ] IRIS in `compose/iris/`, on port 8443
- [ ] Shuffle workflow with only a webhook
- [ ] `<integration>` block in the Wazuh configuration (tell Soulaimane, who owns this folder)
- [ ] SSH alert received by the Shuffle webhook
- [ ] RAM and disk measured with all services running

**Checked together on the full lab:** An SSH alert reaches Shuffle; RAM and disk are measured.

## Part 2: it becomes code

- [ ] Role `shuffle`
- [ ] Role `iris`
- [ ] Role `grafana`
- [ ] First version of the ATT&CK dashboard

**Checked together on the full lab:** A merge changes the SOC; a second `site.yml` run shows `changed=0`.

## Part 3: it repairs itself

- [ ] EICAR rule in `detections/wazuh/` (tell Soulaimane, who owns this folder)
- [ ] Shuffle workflow: VirusTotal lookup, then a case in IRIS
- [ ] Workflow exported to `shuffle/`, without any key
- [ ] Normal traffic script

**Checked together on the full lab:** A broken rule is rolled back automatically.

## Part 4: it reacts and is measured

- [ ] Limited IRIS account for Shuffle
- [ ] TLS and passwords of Shuffle, IRIS and Grafana checked
- [ ] 1 hour of normal traffic, false positives counted
- [ ] `make_results.py` and `docs/results.md`
- [ ] Dashboard finished
- [ ] Demo scenario 4: EICAR to IRIS case

**Checked together on the full lab:** The 5 demo scenarios work and every result is measured.

## Part 5: report and documentation

- [ ] Threat model: Shuffle and IRIS web pages, Docker socket
- [ ] Report: automated response, dashboard, results
- [ ] Video and live demo: scenario 4
- [ ] Record and edit the video, 5 minutes at most

**Checked together:** the live demo is rehearsed and the repository is complete.
