# oci-ansible-operations

Day 2 operations for **Exadata Database Service on Dedicated Infrastructure (ExaDB-D) on Oracle AI Database@Google Cloud**, with Ansible.

This repository is the companion of the workshop deck *ExaDB-D Ansible Operations on Oracle AI Database@Google Cloud* (v1.3, December 2026). Every operation in the deck has a playbook here, with the same name.

> Status: validated with `ansible-playbook --syntax-check`, `ansible-lint` (production profile), the `oracle.oci` 5.5.0 module documentation and the OCI CLI 3.97.1 help. Test every playbook in a non-production VM Cluster before you use it in production.

---

## Scope: Day 1 in Google Cloud, Day 2 in OCI

| | Where | Tool |
|---|---|---|
| **Day 1** – ODB network, Exadata Infrastructure, VM Cluster | Google Cloud | Terraform `google` provider or `gcloud` (not in this repo) |
| **Day 2** – Database Homes, databases, PDBs, Data Guard, scaling, patching, maintenance | OCI (**Manage in OCI**) | **this repo**: Ansible with `oracle.oci`, the OCI CLI and `dbaascli` |

- The OCI resources are in the **paired OCI region**, in a compartment under `MulticloudLink_ODBG_*`.
- After Day 1, the only VM Cluster change in Google Cloud is the Identity Connector (on or off, since November 2026). You need it for Google Cloud KMS keys.
- The playbooks use the cloud VM Cluster resource model (`cloud_vm_cluster`). They are not for Exadata Cloud@Customer (`vm_cluster`) or Exascale VM Clusters (`exadb_vm_cluster`).

---

## Separation of duties: code, configuration, environments

The same operating model as the [Multi-Cloud Control Plane](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane): one person proposes a change, another person approves it, trusted automation runs it. No single person can change the code and production alone.

| | Code | Configuration | Environments |
|---|---|---|---|
| **Who** | IaC developers | Cloud operators (the DBAs) | |
| **Where** | **this repository** | `nonprod-<name>` and `prod-<name>` repositories | `nonprod`: dev, test, uat · `prod`: its own repository |
| **What** | master playbooks, common tasks, Execution Environment, pinned versions | one file per ExaDB-D (OCIDs, secret OCIDs, inputs), the inventory of each environment | own reviewers per environment; production has its own runner, OCI identity and secrets |
| **Never** | OCIDs or passwords in the code; changes to an environment's configuration | changes to the code; approving their own change | the same identity for production and non-production |

- Every configuration change is a **merge request**: the pipeline runs the precheck, another person approves, and the pipeline runs the change after the merge.
- The configuration repositories run a **pinned, released tag** of this repository. A new tag runs in non-production first, then in production.
- [`config-examples/`](config-examples/) shows the content of the two configuration repositories. Copy it into your own repositories: it is not configuration for this repository.
- Git controls (CODEOWNERS, protected `main`, reviews, no secrets in Git): see [Git Security](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/operational-security/git-security). The Multi-Cloud Control Plane is a full reference implementation (pipelines, approvals, runners).

---

## The pattern: master playbooks + common tasks

```
oci-ansible-operations/               # CODE repository (this one)
├── ansible.cfg                       # SSH user and output only – no inventory, no environment values
├── requirements.txt / .yml           # ansible-core, OCI SDK, OCI CLI, oracle.oci (pinned)
├── execution-environment.yml         # ansible-builder v3 (same pins)
├── playbooks/
│   ├── <operation>.yml               # MASTER playbooks: one per operation (createOHCDB, scaleVMC, ...)
│   └── common/<action>.yml           # COMMON tasks: reusable actions (oci_cli, create_db_home, wait_operation, ...)
└── config-examples/                  # what goes in the CONFIGURATION repositories (not used from here)
    ├── nonprod-exadb/                #   dev, test (and uat)
    │   ├── .github/CODEOWNERS.example
    │   ├── dev/eu-frankfurt-1/       #   <environment>/<OCI region>/
    │   │   ├── dbhosts.oci.yml       #     inventory of the dev VM Clusters
    │   │   └── exadb-a.yml           #     one file per ExaDB-D
    │   └── test/eu-frankfurt-1/
    └── prod-exadb/                   #   production, in its own repository
        ├── .github/CODEOWNERS.example
        └── prod/eu-frankfurt-1/
```

- **Master playbook = one operation.** It checks the inputs, then calls common tasks in order (`Step 1`, `Step 2`, ...). It has no module calls of its own.
- **Common task = one reusable action.** Many operations use it: `common/create_db_home.yml` is used by `createOH.yml` and `createOHCDB.yml`; `common/oci_cli.yml` by every operation that needs the OCI CLI.
- **Configuration folder = one environment and region.** The same playbook runs on any ExaDB-D: pass the inventory and the configuration file of that folder.

```bash
# from the code repository; CFG = one folder of a configuration repository
CFG=../nonprod-exadb/dev/eu-frankfurt-1
ansible-playbook playbooks/<operation>.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml [-e key=value ...]
```

---

## Prerequisites (December 1, 2026)

| Component | Version | Note |
|---|---|---|
| Python | 3.13 or later | ansible-core 2.22 needs Python 3.13+ on the control node |
| ansible-core | `>=2.22,<2.24` | `oracle.oci` 5.5.0 shows deprecation warnings with 2.22; the removals happen in 2.24 |
| `oracle.oci` collection | 5.5.0 | latest release on Ansible Galaxy (May 2025) |
| OCI Python SDK | `>=2.152.1` | |
| OCI CLI | 3.97.1 | for the features that are not in the collection |
| `dbaascli` | on the VMs | for the tasks that are not in the OCI API |

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
oci setup config                      # API key for the OCI user (or use instance/resource principals)
```

Or build an execution environment:

```bash
ansible-builder build --tag oci-ee:1.0
ansible-navigator run playbooks/getFacts.yml --mode stdout \
  --execution-environment-image oci-ee:1.0 -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
```

### OCI identity and access

When the multicloud link is created, OCI gets groups and policies for Oracle AI Database@Google Cloud, for example `odbg-db-family-administrators`, `odbg-exa-cdb-administrators` and `odbg-exa-pdb-administrators`. Give each pipeline runner its own OCI identity, in the group that matches the operations it runs, or ask your OCI administrator for a least-privilege policy. Production and non-production never share an identity. To read secrets, the identity also needs access to the OCI Vault secrets of its environment.

### Find the OCIDs

```bash
gcloud oracle-database cloud-vm-clusters describe <cluster> --location=<region> \
  --format='value(properties.ocid)'
```

Then `playbooks/getFacts.yml` lists the VMs, and `ansible-inventory -i $CFG/dbhosts.oci.yml --graph` shows their private IPs (for `target_node`).

---

## First run

1. Create your configuration repositories from `config-examples/` (for example `nonprod-exadb` and `prod-exadb`), and fill in the OCIDs of each ExaDB-D. Every value that still starts with `<` stops the playbook.
2. In each `dbhosts.oci.yml`, set the paired OCI region and the compartment of that environment. The runner of each environment sets its SSH key (`ANSIBLE_PRIVATE_KEY_FILE`).
3. Start read-only, in dev:

```bash
CFG=../nonprod-exadb/dev/eu-frankfurt-1
ansible-playbook playbooks/getFacts.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
ansible-inventory -i $CFG/dbhosts.oci.yml --graph
```

---

## Operations

Slide numbers are from deck v1.3 (hidden slides included).

### Provisioning

| Operation | Master playbook | Tool | Slide |
|---|---|---|---|
| Read the VM Cluster and its VMs | `getFacts.yml` | oracle.oci | 30 |
| Create a database software image | `createDBSWImage.yml` | oracle.oci · OCI CLI for N-1/N-2 | 34 |
| Create a Database Home and a CDB | `createOHCDB.yml` | oracle.oci · OCI CLI for N-1/N-2 | 35, 36 |
| Create an empty Database Home | `createOH.yml` | oracle.oci · OCI CLI for N-1/N-2 | 37 |
| Create a CDB in an existing home | `createCDB.yml` | oracle.oci | 38 |
| Create a non-CDB (19c) | `createNonCDB.yml` | dbaascli | 39 |
| Create a PDB | `createPDB.yml` | oracle.oci | 40 |
| Add a standby database | `addStandby.yml` | OCI CLI (Data Guard group) · oracle.oci (association) | 41 |
| Delete database resources | `deleteResources.yml` | oracle.oci | 42 |

### Change

| Operation | Master playbook | Tool | Slide |
|---|---|---|---|
| Scale the VM Cluster | `scaleVMC.yml` | oracle.oci | 45 |
| Restart a VM (graceful) | `restartDBNode.yml` | oracle.oci | 46 |
| Force stop / force reset a VM | `forceDBNode.yml` | OCI CLI | 46 |
| Stop and start a CDB | `restartCDB.yml` | dbaascli | 47 |
| Stop and start a PDB | `restartPDB.yml` | oracle.oci | 48 |
| Switchover, failover, reinstate | `dataGuardRoleChange.yml` | OCI CLI (group) · oracle.oci (association) | 49 |
| Snapshot standby and back | `snapshotStandby.yml` | OCI CLI | 23, 31 |

### Maintenance

| Operation | Master playbook | Tool | Slide |
|---|---|---|---|
| Infrastructure maintenance preferences and runs | `manageInfraMaintenance.yml` | oracle.oci | 52 |
| List guest OS / GI updates | `listVMCOSupdates.yml`, `listVMCGIupdates.yml` | oracle.oci | 53 |
| Precheck / apply a guest OS or GI update | `patchVMCOSGI-precheck.yml`, `patchVMCOSGI-apply.yml` | oracle.oci | 53 |
| Guest OS update with Exadata Live Update | `liveUpdateOS.yml` | OCI CLI | 53 |
| In-place Database Home patch | `patchInPlaceCDB-precheck.yml`, `patchInPlaceCDB-apply.yml` | oracle.oci · OCI CLI for datapatch options and N-1/N-2 | 55–57 |
| Out-of-place update (move to a new home) | `patchOutOfPlaceCDB.yml` | oracle.oci | 55–56 |
| Datapatch on its own | `runDatapatch.yml` | OCI CLI | 56 |

### Common tasks

| Common task | What it does | Slide |
|---|---|---|
| `check_vars.yml` | stops early when a required variable is missing or still a placeholder | |
| `load_secrets.yml`, `get_secret.yml` | read passwords from OCI Vault (or use ansible-vault), never logged | 28 |
| `oci_cli.yml` | runs one OCI CLI command, parses the JSON, keeps the work request id | 31 |
| `wait_operation.yml`, `wait_resource.yml` | wait for the work request (or the resource state) and fail on error | 54 |
| `get_vm_cluster.yml`, `list_databases.yml` | read the VM Cluster and its VMs; list the databases of a home | 30, 36 |
| `create_db_sw_image.yml`, `create_db_home.yml`, `create_database.yml`, `create_pdb.yml` | provisioning actions | 34–40 |
| `dg_association_create.yml`, `dg_association_action.yml` | Data Guard association model | 41, 49 |
| `scale_vm_cluster.yml`, `db_node_action.yml`, `pdb_action.yml`, `dbaascli.yml` | change actions | 45–48 |
| `list_vmc_updates.yml`, `vmc_update.yml`, `vmc_update_cli.yml` | VM Cluster updates (module and OCI CLI) | 53 |
| `dbhome_patch.yml`, `dbhome_patch_cli.yml`, `move_database.yml`, `run_datapatch.yml` | database updates | 55–57 |
| `set_maintenance_window.yml`, `list_maintenance_runs.yml` | infrastructure maintenance | 52 |
| `delete_db_resource.yml` | deletes one database resource | 42 |

---

## oracle.oci module or OCI CLI?

**Use the `oracle.oci` module when:**
- you read the state: the facts modules return structured data;
- you create or delete with `state: present | absent`;
- the module has every option you need (check with `ansible-doc oracle.oci.<module>`);
- you use the latest Release Update (N), the default.

**Use the OCI CLI (through `common/oci_cli.yml`) when:**
- the feature is newer than the collection release (May 2025): Data Guard group, snapshot standby, force actions on a VM, Exadata Live Update, datapatch options;
- you need an option that `ansible-doc` doesn't show;
- you select an older release (N-1, N-2) with `--is-older-version-acknowledged true` (October 2026). Pass `-e older_release=true`.

**Use `dbaascli` on a VM when** the OCI API has no operation for it: start or stop a CDB, create a non-CDB.

---

## Long-running operations

- Modules wait with `wait_timeout` (default here: 4 hours for updates and patches).
- OCI CLI commands that return at once (updates, role changes, datapatch) are followed by `common/wait_operation.yml`. It polls the **work request** until `SUCCEEDED`, `FAILED` or `CANCELED`, and fails the play on error. When the answer has no work request id, it waits on the resource state instead.
- Failed VM Cluster updates show the last update history entries before the play fails.

---

## Secrets

Passwords never go in Git in clear text, neither here nor in the configuration repositories. Two options (details in [docs/secrets.md](docs/secrets.md)):

1. **OCI Vault (recommended):** set `admin_password_secret_ocid`, `tde_password_secret_ocid`, `pdb_admin_password_secret_ocid` in the configuration file. The playbooks read them at runtime with `no_log`.
2. **ansible-vault:** an encrypted `group_vars/all/vault.yml` next to the inventory of the environment, with the vault password file only in the runner of that environment.

With the OCI CLI, the password is on the command line: those tasks run with `no_log` too.

---

## Safety rules built in

- Prechecks first: `patchVMCOSGI-precheck.yml`, `patchInPlaceCDB-precheck.yml`, `liveUpdateOS.yml -e apply=false`, `runDatapatch.yml -e apply=false`.
- `deleteResources.yml` deletes only the OCIDs that you pass, needs `-e confirm_delete=true`, and keeps the final backup of a CDB by default.
- `scaleVMC.yml` with `cpu_core_count=0` (shut down) needs `-e confirm_shutdown=true`.
- No `force_create`: a create fails if the resource already exists, it doesn't make a second one.
- SSH host key checking stays on. Deprecation warnings stay on.
- One owner per field: what Ansible changes in OCI is ignored in the Google Cloud Terraform stack. See [docs/one-owner-per-field.md](docs/one-owner-per-field.md).

**Not included on purpose:** out-of-place Grid Infrastructure update (August 2026). Use the OCI Console or the OCI documentation for that flow.

---

## Examples in the deck

The deck shows two complete runs (slides 36 and 57), with example output:

```bash
# Create a Database Home and a CDB in dev (slide 36)
CFG=../nonprod-exadb/dev/eu-frankfurt-1
ansible-playbook playbooks/createOHCDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml \
  -e db_home_display_name=dbhome-19-sales -e db_name=SALES -e pdb_name=SALESPDB1

# Patch a Database Home, dev first (slide 57): merge request with the new image_ocid, then
ansible-playbook playbooks/patchInPlaceCDB-precheck.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml   # before the merge
ansible-playbook playbooks/patchInPlaceCDB-apply.yml    -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml   # after the merge
```

After a create, the playbook shows the new OCIDs: add them to the configuration file with a merge request.

---

## License

MIT – see [LICENSE](LICENSE).
