# oci-ansible-operations

Ansible playbooks for **Day 2 operations on ExaDB-D on Oracle AI Database@Google Cloud**.
Companion of the workshop *ExaDB-D Ansible Operations on Oracle AI Database@Google Cloud* (deck v2.2, December 2026).

## In one minute

- **Day 1** (Exadata Infrastructure, VM Cluster) happens in Google Cloud. **Day 2** (Database Homes, databases, patching, scaling) happens in OCI, with these playbooks.
- **This repository is code.** Your values (OCIDs, inventory) live in **your configuration repositories**, one folder per environment. See [`config-examples/`](config-examples/).
- **One command for every operation**, from this repository:

```bash
CFG=../nonprod-exadb/dev/eu-frankfurt-1      # one folder of your configuration repository
ansible-playbook playbooks/<operation>.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml [-e key=value]
```

- **Read, then precheck, then change.** Every change is a merge request in the configuration repository, approved by another person.

## Set up (once)

1. **Control node** – a VM with Python 3.13 or later. For SSH tasks, use a VM in the VPC of the VM Cluster.

   ```bash
   pip install -r requirements.txt
   ansible-galaxy collection install -r requirements.yml
   oci setup config
   ```

2. **OCI access** – one OCI identity for non-production and another one for production, each in the matching OD@GCP group (for example `odbg-db-family-administrators`).
3. **Configuration** – create your repositories from [`config-examples/`](config-examples/) and fill in the OCIDs. A value that still starts with `<` stops the playbook.

   ```bash
   gcloud oracle-database cloud-vm-clusters describe <cluster> --location=<region> \
     --format='value(properties.ocid)'          # the VM Cluster OCID
   ```

4. **Passwords** – put OCI Vault secret OCIDs in the configuration file, never passwords. See [docs/secrets.md](docs/secrets.md).
5. **Test** – both commands only read:

   ```bash
   ansible-inventory -i $CFG/dbhosts.oci.yml --graph
   ansible-playbook playbooks/getFacts.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

## Operations

Add the inputs of the last column with `-e`. Everything else comes from the configuration file.
The header of each playbook lists all its inputs.

| Operation | Playbook | Add with `-e` |
|---|---|---|
| **Read only** | | |
| Read the VM Cluster and its VMs | `getFacts.yml` | – |
| List the guest OS updates / GI updates | `listVMCOSupdates.yml` / `listVMCGIupdates.yml` | – |
| List the infrastructure maintenance runs | `manageInfraMaintenance.yml` | – |
| **Provisioning** | | |
| Create a database software image | `createDBSWImage.yml` | `image_display_name` `image_db_version` `image_patch_set` |
| Create a Database Home and a CDB | `createOHCDB.yml` | `db_home_display_name` `db_name` `pdb_name` |
| Create an empty Database Home | `createOH.yml` | `db_home_display_name` |
| Create a CDB in an existing home | `createCDB.yml` | `db_name` `pdb_name` |
| Create a PDB | `createPDB.yml` | `new_pdb_name` |
| Create a 19c non-CDB (SSH) | `createNonCDB.yml` | `db_name` `oracle_home` |
| Add a standby (Data Guard group) | `addStandby.yml` | – |
| Delete database resources | `deleteResources.yml` | `confirm_delete=true` and the `delete_*_ocid` to delete |
| **Change** | | |
| Scale the VM Cluster | `scaleVMC.yml` | `cpu_core_count` (0 also needs `confirm_shutdown=true`) |
| Restart a VM / force stop or reset it | `restartDBNode.yml` / `forceDBNode.yml` | – / `force_action=force-stop` or `force-reset` |
| Restart a CDB (SSH) / a PDB | `restartCDB.yml` / `restartPDB.yml` | `db_name` / – |
| Switchover, failover, reinstate | `dataGuardRoleChange.yml` | `dg_action` |
| Open the standby for tests, and back | `snapshotStandby.yml` | `conversion=SNAPSHOT` or `PHYSICAL` |
| **Maintenance** | | |
| Precheck / apply a guest OS or GI update | `patchVMCOSGI-precheck.yml` / `patchVMCOSGI-apply.yml` | `update_ocid` `update_type=OS_UPDATE` or `GI_PATCH` |
| Online guest OS update (Exadata Live Update) | `liveUpdateOS.yml` | `update_ocid` (`apply=false`: precheck only) |
| Set the infrastructure maintenance preferences | `manageInfraMaintenance.yml` | `set_window=true` |
| Patch a Database Home in place | `patchInPlaceCDB-precheck.yml` / `patchInPlaceCDB-apply.yml` | – (`skip_datapatch=true` to run it later) |
| Move a database to a new home (out-of-place) | `patchOutOfPlaceCDB.yml` | – |
| Run datapatch on its own | `runDatapatch.yml` | – (`apply=false`: precheck only) |

**Older Release Update (N-1, N-2):** add `older_release=true` to `createDBSWImage`, `createOH`, `patchInPlaceCDB-*` or `liveUpdateOS`. Older than N-2: Service Request.

## Rules

- **Order:** read → precheck → change. VM Cluster (OS, GI) first, then Database Homes and databases.
- **Environments:** dev first, then test, then prod, with the same released tag of this repository.
- **Data Guard:** for Standby-First patches, patch the standby first.
- **Maintenance window:** from 24 hours before infrastructure maintenance, no guest VM image update and no GI upgrade.
- **After a change:** check the work request in the OCI Console, and run `terraform plan` on the Google Cloud stack: it must show no replacement ([one owner per field](docs/one-owner-per-field.md)).

## When it fails

| You see | Do this |
|---|---|
| `Set <name> in the configuration file ...` | The value is missing, or still `<...>`. Fix the configuration file, or pass `-e <name>=...`. |
| `<name>_secret_ocid is not a vault secret OCID` | Use the OCID of an OCI Vault secret (`ocid1.vaultsecret...`). |
| `Set <name>_secret_ocid (OCI Vault) or <name> in an ansible-vault file` | The password is missing. See [docs/secrets.md](docs/secrets.md). |
| `Work request ...: FAILED` | Open the work request in the OCI Console and read its errors. |
| `... state: FAILED` or `... failed. VM Cluster state: ...` | Read the lifecycle details in the OCI Console. Fix the cause, then run the precheck again. |
| `ansible-inventory --graph` shows no VMs | Check the region, the compartment and the OCI identity of that environment. |
| Deprecation warnings (`ansible.module_utils._text`, `six`) | Expected with `oracle.oci` 5.5.0 on ansible-core 2.22. Keep ansible-core below 2.24. |

## More

- [labs/](labs/) – hands-on labs for your dev VM Cluster, with solutions.
- [config-examples/](config-examples/) – how to build your configuration repositories.
- [docs/secrets.md](docs/secrets.md) – OCI Vault or ansible-vault.
- [docs/one-owner-per-field.md](docs/one-owner-per-field.md) – Terraform on Google Cloud and Ansible in OCI, without conflicts.
- [docs/developers.md](docs/developers.md) – for IaC developers: how the code works, and how to add an operation.
- [docs/pipeline.md](docs/pipeline.md) – run the playbooks from a pipeline: the rules of the reference implementation.
- The operating model: [Multi-Cloud Control Plane](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane) and [Git Security](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/operational-security/git-security).

**Versions (December 1, 2026):** Python 3.13+, ansible-core `>=2.22,<2.24`, `oracle.oci` 5.5.0, OCI CLI 3.97.1, OCI Python SDK `>=2.152.1`. They are pinned in `requirements.txt`, `requirements.yml` and `execution-environment.yml`.

Sample code: test every playbook in a non-production VM Cluster first. License: MIT – see [LICENSE](LICENSE).
