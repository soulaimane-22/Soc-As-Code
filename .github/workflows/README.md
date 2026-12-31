# .github/workflows

**Owner:** Achraf

The CI tests that GitHub runs on every pull request. One job per tool, so a red job name shows where the problem is.

## What goes here

| File | Content |
|---|---|
| `ci.yml` | ansible-lint, yamllint, Gitleaks, Trivy, Molecule, wazuh-logtest, `suricata -T` |

## Rules

- A pull request cannot be merged while a job is red.
- Soulaimane provides the logs used by the wazuh-logtest job, in `tests/logs/`.

More details: [project plan](../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), section 3.5. Shared formats: [contracts.md](../../docs/contracts.md).
