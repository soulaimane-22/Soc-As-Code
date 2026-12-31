# Achraf: platform and pipeline

**VM profile:** `pipeline`

**So you never wait:** use a fake `attacks.sh` that exits 0, 10 or 20.

Tick a box in the same pull request as the work. The order of the steps between the three of us is in [TASKS.md](../../TASKS.md). There are no dates: go at your own speed, and start your tasks of the next part when you are ready.

## Part 1: it works by hand

- [ ] Confirm `docs/contracts.md` with the team
- [ ] `Vagrantfile`: 3 VMs and the `mgmt` and `lab` networks
- [ ] `LAB_PROFILE` setting: `detection`, `response`, `pipeline`, `full`

**Checked together on the full lab:** An SSH alert reaches Shuffle; RAM and disk are measured.

## Part 2: it becomes code

- [ ] `site.yml` and `inventory.yml`
- [ ] Role `common`
- [ ] Role `firewall`
- [ ] CI: one job per tool, then ask Soulaimane to make them mandatory on `main` (owner only)
- [ ] Molecule test of the `common` role
- [ ] `deploy.sh` with `flock`, one script per stage, `deploy.log`
- [ ] Installed copy in `/opt/soc-deploy/`

**Checked together on the full lab:** A merge changes the SOC; a second `site.yml` run shows `changed=0`.

## Part 3: it repairs itself

- [ ] Health check before and after each change
- [ ] `last_good`, `bad_commits` and `HOLD`
- [ ] Rollback with re-test
- [ ] First install without `last_good`
- [ ] Real `attacks.sh` connected to `deploy.sh`
- [ ] Demo scenario 3: rollback

**Checked together on the full lab:** A broken rule is rolled back automatically.

## Part 4: it reacts and is measured

- [ ] Rebuild from zero with `vagrant destroy` and `vagrant up`, time measured
- [ ] Check that `attacker` cannot reach the Internet
- [ ] Vault passwords checked: none in clear text in Git
- [ ] Demo scenario 5: rebuild

**Checked together on the full lab:** The 5 demo scenarios work and every result is measured.

## Part 5: report and documentation

- [ ] Threat model: GitHub repository, Vagrant NAT interface
- [ ] Report: installation, architecture, CI, deployment and rollback
- [ ] Video and live demo: scenarios 3 and 5
- [ ] Follow the README on a clean laptop and fix what is missing

**Checked together:** the live demo is rehearsed and the repository is complete.
