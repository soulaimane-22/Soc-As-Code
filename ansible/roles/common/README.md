# Role: common

**Owner:** Achraf

Base setup of every VM.

## What this role does

- Packages, Docker and `vm.max_map_count` on `soc`
- Installed copy of `deploy/` in `/opt/soc-deploy/`

Running it twice must change nothing the second time.

More details: [project plan](../../../Initiation-documentation/SOC_as_Code_Project_V3.5.md), sections 3.2, 3.4.
