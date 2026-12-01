# One owner per field

On Oracle AI Database@Google Cloud, Day 1 resources are created in Google Cloud (Terraform `google` provider or `gcloud`), and Day 2 changes run in OCI (this repository). When two tools change the same field, the next `terraform plan` in the Google stack sees a difference. Most properties of the `google_oracle_database_*` resources force a new resource, so the plan can show a **replacement** of the VM Cluster or the Exadata Infrastructure.

The rule: **every field has one owner.** If Ansible (or the OCI Console) changes a field in OCI, the Google stack ignores that field with a `lifecycle` block.

## VM Cluster – fields that change in OCI

`scaleVMC.yml` changes the CPU count, the memory and the storage. The OD@GCP documentation gives this block for the **Create** configuration of the Exadata VM Cluster:

```hcl
resource "google_oracle_database_cloud_vm_cluster" "exadata_vm_cluster" {
  # ...
  lifecycle {
    ignore_changes = [
      properties[0].db_server_ocids,
      properties[0].cpu_core_count,
      properties[0].memory_size_gb,
      properties[0].db_node_storage_size_gb,
      properties[0].data_storage_size_tb,
      properties[0].local_backup_enabled,
      properties[0].sparse_diskgroup_enabled,
    ]
  }
}
```

Source: [Oracle AI Database@Google Cloud – Modify an Exadata VM Cluster](https://docs.oracle.com/en-us/iaas/Content/database-at-gcp/gcpmd-modify-exadata-vm-cluster.html)

## Exadata Infrastructure – fields that change in OCI

When you scale the infrastructure in OCI, the documented block for the **Create** configuration is:

```hcl
lifecycle {
  ignore_changes = [
    properties[0].compute_count,
    properties[0].storage_count,
  ]
}
```

Source: [Oracle AI Database@Google Cloud – Modify an Exadata Infrastructure](https://docs.oracle.com/en-us/iaas/Content/database-at-gcp/gcpmd-modify-exadata-infrastructure.html)

## Other fields

- **Labels:** since `google` provider 8.9.0, labels change in place. Change them in the Google stack only.
- **Identity Connector:** since November 2026 you can turn it on or off after creation, in Google Cloud. It is a Google Cloud field: the Google stack (or `gcloud`) owns it.
- **Maintenance preferences** (`manageInfraMaintenance.yml`): if your Google stack also sets them, choose one owner and ignore the field in the other tool.
- **OCI-side Terraform** (if a team manages Database Homes with the `oci` provider): when Ansible patches the home, ignore the image and the version in that stack:

```hcl
# oci_database_db_home – Ansible patches the home
lifecycle {
  ignore_changes = [
    database[0].admin_password,   # rotated outside
    database[0].database_software_image_id,
    database_software_image_id,
    db_version,
  ]
}
```

## Check

After every Day 2 change, run `terraform plan` in the Google stack. It must show **no changes**. A replacement in the plan means that a field has two owners.
