# Passwords

No password goes in Git in clear text: not in this repository, not in the configuration repositories.

The playbooks need up to three passwords. For each one: if the variable is already set (ansible-vault), they use it; if not, they read the OCI Vault secret.

| Password | Option 1 – OCI Vault (recommended) | Option 2 – ansible-vault | Used by |
|---|---|---|---|
| `admin_password` | `admin_password_secret_ocid` | `admin_password` | createOHCDB, createCDB, createNonCDB, addStandby, dataGuardRoleChange, snapshotStandby |
| `tde_password` | `tde_password_secret_ocid` | `tde_password` | createOHCDB, createCDB, createNonCDB, createPDB |
| `pdb_admin_password` | `pdb_admin_password_secret_ocid` | `pdb_admin_password` | createPDB |

If none is set, the playbook stops and tells you which one is missing. Every task that handles a password runs with `no_log: true`.

## Option 1 – OCI Vault (recommended)

1. Create the secrets in OCI Vault, in the paired OCI region. Use separate secrets for each environment.
2. Give the OCI identity of each environment read access to the secrets of that environment only.
3. Put the secret OCIDs in the configuration file. They are identifiers, not secrets:

```yaml
# nonprod-exadb/dev/eu-frankfurt-1/exadb-a.yml
admin_password_secret_ocid: "ocid1.vaultsecret.oc1.<region>.<...>"
tde_password_secret_ocid: "ocid1.vaultsecret.oc1.<region>.<...>"
pdb_admin_password_secret_ocid: "ocid1.vaultsecret.oc1.<region>.<...>"
```

The playbook reads the current version of each secret at runtime.

## Option 2 – ansible-vault

An encrypted file next to the inventory of the environment, in the configuration repository. Ansible reads it for every host of the play, `localhost` included.

```bash
CFG=../nonprod-exadb/dev/eu-frankfurt-1
mkdir -p $CFG/group_vars/all
cat > $CFG/group_vars/all/vault.yml <<'EOF'
admin_password: "<...>"
tde_password: "<...>"
pdb_admin_password: "<...>"
EOF
ansible-vault encrypt $CFG/group_vars/all/vault.yml

ansible-playbook playbooks/createPDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml \
  -e new_pdb_name=SALESPDB2 --vault-password-file <file>
```

Commit only the encrypted file. The vault password file stays in the runner of that environment, never in Git.

## The OCI CLI and passwords

The OCI CLI takes some passwords on the command line (`--database-admin-password`: Data Guard group, snapshot standby). Those tasks hide their output (`no_log`), but other users of the same machine can see the process list while the command runs. Use a dedicated runner.
