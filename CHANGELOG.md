# Changelog

## 2.0.1 – December 2026

- README aligned with the workshop deck v1.2: same demo commands as the demo slides.

## 2.0.0 – December 2026

Rebuilt to match the workshop deck v1.1 (December 2026).

- **Structure:** master playbooks (`playbooks/*.yml`, one per operation) call reusable common tasks (`playbooks/common/*.yml`). One resource file per ExaDB-D (`resources/*.yml`). The old `roles/` tree, `Makefile` and `reorganize_repo.sh` are gone.
- **Resource model:** Exadata Database Service on Dedicated Infrastructure (cloud VM Cluster) on Oracle AI Database@Google Cloud. Database Homes are created with `vm_cluster_id` and `source: VM_CLUSTER_NEW`. Exadata Cloud@Customer modules are no longer used.
- **New operations:** Data Guard group (add standby, switchover, failover, reinstate), snapshot standby, force stop / force reset of a VM, Exadata Live Update, datapatch options and datapatch on its own, older release selection (N-1, N-2), out-of-place database update, infrastructure maintenance.
- **Long-running operations:** OCI CLI operations wait on the work request and fail on error.
- **Secrets:** OCI Vault (recommended) or ansible-vault. No passwords in the repository. Password tasks run with `no_log`.
- **Safety:** explicit confirmation to delete resources or to scale to 0; no `force_create`; SSH host key checking and deprecation warnings stay on.
- **Versions:** ansible-core `>=2.22,<2.24` (Python 3.13+), `oracle.oci` 5.5.0, OCI CLI 3.97.1, execution environment definition for ansible-builder v3.
