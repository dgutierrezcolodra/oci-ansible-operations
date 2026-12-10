# Changelog

## 2.3.0 – December 2026

The pipeline, for the workshop deck v2.2. Documentation only: no change to the playbooks.

- New `docs/pipeline.md`: run the playbooks from a pipeline, with the rules of the reference implementation (Multi-Cloud Control Plane): one environment and one region per request, an allow-list of playbooks, only the fields of the operation, one runner and OCI identity per environment, pinned versions, one run at a time, logs as evidence. It also explains what runs with `--check`.
- Lab 6: a note for runs through a pipeline.
- README: link to `docs/pipeline.md`; deck v2.2.

## 2.2.0 – December 2026

Hands-on labs for the workshop deck v2.0 (know-how focus).

- New `labs/`: seven labs for a dev VM Cluster (control node, configuration repository, facts, fail early, one OCI CLI call, a new operation from common tasks, a change through a merge request), with solutions for labs 4 and 5.
- `common/pdb_action.yml` accepts `target_pdb_ocid`, so a master can act on a PDB that it just created (the configuration file always wins over `pdb_ocid`).
- README and `docs/developers.md`: links to the labs and the computed-inputs convention.

## 2.1.1 – December 2026

Documentation for operators: shorter and task-oriented.

- README: one command, set-up in five steps, one operations table with the inputs to add, rules, and what to do when it fails.
- New `docs/developers.md`: how the code works and how to add an operation (moved from the README).
- Simpler `docs/secrets.md` and `config-examples/README.md`.
- The configuration examples include the infrastructure maintenance window (it wins over the default in `manageInfraMaintenance.yml`).

## 2.1.0 – December 2026

Aligned with the workshop deck v1.3: separation of duties, as in the Multi-Cloud Control Plane.

- **Code and configuration apart:** this repository has only code. `resources/` and `inventory/` moved to `config-examples/`, which shows the two configuration repositories: `nonprod-exadb` (dev, test) and `prod-exadb`. Each folder is `<environment>/<OCI region>/` with its inventory and one file per ExaDB-D.
- **Run:** `ansible-playbook playbooks/<operation>.yml -i $CFG/dbhosts.oci.yml -e @$CFG/<exadb>.yml`, where `CFG` is one folder of a configuration repository.
- `ansible.cfg` no longer sets the inventory or the SSH key: both come from the environment (`-i`, `ANSIBLE_PRIVATE_KEY_FILE`).
- ansible-vault files live next to the inventory of each environment (`group_vars/all/vault.yml`).
- CODEOWNERS examples with reviewers per environment.
- README: new separation-of-duties section; slide numbers for deck v1.3.

## 2.0.0 – December 2026

Rebuilt to match the workshop deck v1.1 (December 2026).

- **Structure:** master playbooks (`playbooks/*.yml`, one per operation) call reusable common tasks (`playbooks/common/*.yml`). One resource file per ExaDB-D (`resources/*.yml`). The old `roles/` tree, `Makefile` and `reorganize_repo.sh` are gone.
- **Resource model:** Exadata Database Service on Dedicated Infrastructure (cloud VM Cluster) on Oracle AI Database@Google Cloud. Database Homes are created with `vm_cluster_id` and `source: VM_CLUSTER_NEW`. Exadata Cloud@Customer modules are no longer used.
- **New operations:** Data Guard group (add standby, switchover, failover, reinstate), snapshot standby, force stop / force reset of a VM, Exadata Live Update, datapatch options and datapatch on its own, older release selection (N-1, N-2), out-of-place database update, infrastructure maintenance.
- **Long-running operations:** OCI CLI operations wait on the work request and fail on error.
- **Secrets:** OCI Vault (recommended) or ansible-vault. No passwords in the repository. Password tasks run with `no_log`.
- **Safety:** explicit confirmation to delete resources or to scale to 0; no `force_create`; SSH host key checking and deprecation warnings stay on.
- **Versions:** ansible-core `>=2.22,<2.24` (Python 3.13+), `oracle.oci` 5.5.0, OCI CLI 3.97.1, execution environment definition for ansible-builder v3.
