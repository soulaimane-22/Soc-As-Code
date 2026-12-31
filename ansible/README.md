# ansible

**Owner:** Achraf (`site.yml`, `inventory.yml`); each role has its own owner

Installs and configures the three VMs. Ansible runs inside the VMs, so it is not needed on the laptops.

## What goes here

| File | Content |
|---|---|
| `site.yml` | Which roles run on which VM |
| `inventory.yml` | The three VMs and their addresses |
| `secrets/` | Encrypted passwords, one file per person |
| `roles/` | One role per tool |

## Rules

- Running `site.yml` a second time must show `changed=0`.

More details: [project plan](../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.5. Shared formats: [contracts.md](../docs/contracts.md).
