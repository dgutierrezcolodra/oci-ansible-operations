# Lab 2 – Facts first

**Role:** DBA · **Time:** 15 min · **Goal:** read the state before any change.

## Steps

1. Read the VM Cluster and its VMs:

   ```bash
   ansible-playbook playbooks/getFacts.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

2. Run it again with `-v`. In the result of the task *Get the VM Cluster*, find `system_version` (the Exadata image of the VMs) and `gi_version`.
3. List the updates that you could apply:

   ```bash
   ansible-playbook playbooks/listVMCGIupdates.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ansible-playbook playbooks/listVMCOSupdates.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

## Expected result

- `getFacts.yml` shows the name and the state of the VM Cluster, the CPU count, the GI version and the host names of the VMs.
- The list playbooks show one line per update: version, OCID and available actions.
- In the recap: `changed=0`. These playbooks only read.

## Check

Compare the GI version and the VMs with the OCI Console (**Manage in OCI**). They must be the same.
