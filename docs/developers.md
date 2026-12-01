# For IaC developers

How the code works, and how to change it. Operators only need the [README](../README.md).

## Structure

```
playbooks/
├── <operation>.yml        # MASTER playbook: one operation (createOHCDB, scaleVMC, ...)
└── common/<action>.yml    # COMMON task: one reusable action (oci_cli, create_db_home, wait_operation, ...)
```

- A **master playbook** checks the inputs, then calls common tasks in order: `Step 1`, `Step 2`, ... It has no module calls of its own.
- A **common task** does one action, and many operations use it. Example: `common/create_db_home.yml` serves `createOH.yml` and `createOHCDB.yml`; `common/oci_cli.yml` serves every operation that needs the OCI CLI.
- **No values in the code.** OCIDs, inventories and passwords come from the configuration repositories (`-i $CFG/dbhosts.oci.yml -e @$CFG/<exadb>.yml`).

## Conventions

| Topic | Rule |
|---|---|
| Inputs | Start every master with `common/check_vars.yml`. It stops on a missing value or a `<placeholder>`. |
| Passwords | Read them with `common/load_secrets.yml` (OCI Vault, or ansible-vault). Every task that handles one has `no_log: true`. |
| Outputs | Name new facts `created_*`: a `set_fact` never wins over a variable passed with `-e`. |
| Computed inputs | A master passes a value that it computed (for example `created_pdb_ocid`) with a name that isn't in the configuration file, like `target_pdb_ocid`: the configuration file always wins. |
| Long operations | Modules: `wait_timeout`. OCI CLI: `common/wait_operation.yml` waits for the work request and fails on error. |
| Errors | VM Cluster updates use `block` / `rescue` / `always` and show the update history on failure. |
| Safety | No `force_create`. Destructive operations need an explicit `confirm_*=true`. |
| Names | Task names end with the Jinja value (`ansible-lint` rule `name[template]`). |

## oracle.oci module or OCI CLI?

**Module** (`oracle.oci` 5.5.0, May 2025): read the state (facts modules), create or delete with `state`, and the latest Release Update (N). Check the options with `ansible-doc oracle.oci.<module>`.

**OCI CLI**, always through `common/oci_cli.yml`: features newer than May 2025 (Data Guard group, snapshot standby, force actions, Exadata Live Update, datapatch options), options that `ansible-doc` doesn't show, and older Release Updates (`--is-older-version-acknowledged true`). It runs with `argv` (no shell), parses the JSON answer into `oci_out` and keeps `oci_work_request`. Set `oci_secret: true` when a password is on the command line.

**dbaascli** over SSH, through `common/dbaascli.yml`: only what the OCI API can't do (start or stop a CDB, create a non-CDB).

## Add an operation

1. Write or reuse the common tasks. One action per file, inputs and outputs in the header.
2. Write the master playbook `playbooks/<operation>.yml`: header (what, tool, usage), `check_vars`, then the steps.
3. Add the new inputs, as placeholders, to the files in `config-examples/`.
4. Add a row to the operations table in the README.
5. Validate (below), then test it in a non-production VM Cluster.

## Validate before a release

```bash
for f in playbooks/*.yml; do ansible-playbook --syntax-check -i localhost, "$f"; done
ansible-lint --offline                       # production profile
ansible-doc oracle.oci.<module>              # every parameter that you use
oci <command> --help                         # every OCI CLI flag that you use
```

`--syntax-check` doesn't open the common tasks (`include_tasks`): `ansible-lint` and `ansible-doc` cover them.

## Release

1. Update `CHANGELOG.md`.
2. Tag the release (`vX.Y.Z`) and create the GitHub release.
3. The configuration repositories pin the tag. Run it in non-production first, then in production.

## Not included on purpose

The out-of-place Grid Infrastructure update (August 2026): use the OCI Console or the OCI documentation for that flow.
