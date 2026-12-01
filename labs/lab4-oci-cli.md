# Lab 4 – One OCI CLI call, as a common task

**Role:** IaC developer · **Time:** 20 min · **Goal:** call the OCI CLI from a playbook the right way.

## Steps

1. In the code repository, create a branch: `git switch -c lab4-<your-name>`.
2. Write `playbooks/listDbHomes.yml`, a master playbook that:
   - runs on `localhost`, with `gather_facts: false`;
   - checks `compartment_ocid` and `vmc_ocid` with `common/check_vars.yml`;
   - calls `common/oci_cli.yml` with `oci_change: false` and these arguments:
     `db db-home list --compartment-id <compartment> --vm-cluster-id <VM Cluster> --all`;
   - shows one line per Database Home from `oci_out`: `display-name`, `db-version`, `lifecycle-state`, `id`. The OCI CLI uses dashes in the JSON keys.
3. Check it, then run it:

   ```bash
   ansible-playbook --syntax-check -i localhost, playbooks/listDbHomes.yml
   ansible-lint playbooks/listDbHomes.yml
   ansible-playbook playbooks/listDbHomes.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

## Expected result

One line per Database Home of your dev VM Cluster, with its version and state. `changed=0` in the recap.

## Check

- The playbook has no `ansible.builtin.command` or `shell` task of its own: the CLI call is in the common task.
- Compare with the solution: [`solutions/listDbHomes.yml`](solutions/listDbHomes.yml).
