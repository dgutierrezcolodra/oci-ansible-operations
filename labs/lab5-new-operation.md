# Lab 5 – A new operation from common tasks

**Role:** IaC developer · **Time:** 25 min · **Goal:** build an operation without writing a new module call.

## Steps

1. In your branch, write `playbooks/pdbLifecycle.yml`. Use only common tasks:
   1. `common/check_vars.yml` with `cdb_ocid` and `new_pdb_name`;
   2. `common/load_secrets.yml` with `pdb_admin_password` and `tde_password`;
   3. `common/create_pdb.yml` – it returns `created_pdb_ocid`;
   4. `common/pdb_action.yml` twice: `stop`, then `start`.
2. **The trap:** `common/pdb_action.yml` acts on `pdb_ocid` by default, and `pdb_ocid` comes from your configuration file. Extra vars (`-e @`) always win, so `vars: pdb_ocid: ...` in your master has no effect. Pass the new PDB as `target_pdb_ocid` instead.
3. Check and run it in dev:

   ```bash
   ansible-playbook --syntax-check -i localhost, playbooks/pdbLifecycle.yml
   ansible-lint playbooks/pdbLifecycle.yml
   ansible-playbook playbooks/pdbLifecycle.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml \
     -e new_pdb_name=LAB<your initials> [-e pdb_backup=false]
   ```

4. Run it a second time with the same name. Then clean up:

   ```bash
   ansible-playbook playbooks/deleteResources.yml -i $CFG/dbhosts.oci.yml \
     -e confirm_delete=true -e delete_pdb_ocid=<the OCID from the run>
   ```

## Expected result

- First run: the PDB is created, stopped and started. `failed=0`. The passwords never appear in the output.
- Second run: the create task doesn't create a second PDB (no `force_create`: create is idempotent).

## Check

- Your master has no module call of its own: only common tasks.
- Compare with the solution: [`solutions/pdbLifecycle.yml`](solutions/pdbLifecycle.yml).
