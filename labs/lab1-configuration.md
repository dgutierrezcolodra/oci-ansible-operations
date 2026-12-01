# Lab 1 – Your configuration repository

**Role:** DBA · **Time:** 20 min · **Goal:** your values live in your repository, not in the code.

## Steps

1. Create a private repository `nonprod-<your-name>` on your Git platform.
2. Copy the content of `config-examples/nonprod-exadb/` into it. Keep only the `dev/` folder, and rename `eu-frankfurt-1` to your paired OCI region.
3. In a branch, fill in `dev/<region>/exadb-a.yml`: `compartment_ocid`, `exa_ocid`, `vmc_ocid`, `db_home_ocid`, `cdb_ocid`. Get the VM Cluster OCID from Google Cloud:

   ```bash
   gcloud oracle-database cloud-vm-clusters describe <cluster> --location=<region> \
     --format='value(properties.ocid)'
   ```

4. In `dev/<region>/dbhosts.oci.yml`, set the region and the compartment.
5. Open a merge request. A colleague reviews it and merges it. **You don't merge your own change.**
6. On the control node, point `CFG` to your dev folder and read the inventory:

   ```bash
   CFG=../nonprod-<your-name>/dev/<region>
   ansible-inventory -i $CFG/dbhosts.oci.yml --graph
   ```

## Expected result

The graph shows the group `db_hosts` with the private IPs of the VMs of your VM Cluster.

## Check

- In `oci-ansible-operations`, `git status` shows no change: the code didn't change.
- Your configuration file has no password.
