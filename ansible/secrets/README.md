# ansible/secrets

**Owner:** one file per person

Passwords and keys, encrypted with Ansible Vault.

## What goes here

| File | Content |
|---|---|
| `platform.yml` | Achraf |
| `detection.yml` | Soulaimane: Wazuh passwords |
| `response.yml` | Anas: Shuffle, IRIS and Grafana passwords, VirusTotal key |

## Rules

- Encrypt a file with `ansible-vault` **before** the first commit. This repository is public.
- The vault password never goes in Git. We share it privately.
- Edit only your own file: Git cannot merge two changes to an encrypted file.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 9. Shared formats: [contracts.md](../../docs/contracts.md).
