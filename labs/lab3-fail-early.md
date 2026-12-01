# Lab 3 – Fail early

**Role:** DBA · **Time:** 10 min · **Goal:** see how the code stops a wrong run before it calls OCI.

## Steps

1. Your `image_ocid` is still a placeholder (`<ocid1.databasesoftwareimage...>`). Run the precheck of a Database Home patch:

   ```bash
   ansible-playbook playbooks/patchInPlaceCDB-precheck.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

2. Now forget a required input. `createPDB.yml` needs `new_pdb_name`:

   ```bash
   ansible-playbook playbooks/createPDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

## Expected result

- Step 1 stops at *Check the required variables* with:
  `Set image_ocid in the configuration file (-e @$CFG/<exadb>.yml) or with -e image_ocid=...`
- Step 2 stops with:
  `Set new_pdb_name in the configuration file (-e @$CFG/<exadb>.yml) or with -e new_pdb_name=...`
- In both recaps: `failed=1`, `changed=0`. Nothing ran in OCI.

## Check

Read the master playbooks: the first step of each one is `common/check_vars.yml`, with the list of the required inputs.
