# Secrets

Passwords never go in `resources/`, in the inventory or in Git in clear text. The playbooks need three of them:

| Variable | Used by |
|---|---|
| `admin_password` | createOHCDB, createCDB, createNonCDB, addStandby, dataGuardRoleChange, snapshotStandby |
| `tde_password` | createOHCDB, createCDB, createNonCDB, createPDB |
| `pdb_admin_password` | createPDB |

`common/load_secrets.yml` gets each one in this order:

1. The variable is already defined (for example from an ansible-vault file) → it is used as it is.
2. Else `<name>_secret_ocid` is set → `common/get_secret.yml` reads the secret from **OCI Vault** at runtime.
3. Else the play stops with a clear message.

Every task that handles a password runs with `no_log: true`.

## Option 1 – OCI Vault (recommended)

1. Create the secrets in an OCI Vault (in the paired region).
2. Give the automation user read access to the secrets (`secret-family`, or a narrower policy on the vault).
3. Put the secret OCIDs in the resource file:

```yaml
# resources/exadb-a.yml
admin_password_secret_ocid: "ocid1.vaultsecret.oc1.<region>.<...>"
tde_password_secret_ocid: "ocid1.vaultsecret.oc1.<region>.<...>"
pdb_admin_password_secret_ocid: "ocid1.vaultsecret.oc1.<region>.<...>"
```

The secret OCIDs are identifiers, not secrets: they can be in Git. The common task reads the current version of the secret with `oracle.oci.oci_secrets_secret_bundle_facts` and decodes it from base64.

## Option 2 – ansible-vault

For static files. Ansible reads `playbooks/group_vars/all/` for every host of the play, the implicit `localhost` included.

```bash
mkdir -p playbooks/group_vars/all
cat > playbooks/group_vars/all/vault.yml <<'EOF'
admin_password: "<...>"
tde_password: "<...>"
pdb_admin_password: "<...>"
EOF
ansible-vault encrypt playbooks/group_vars/all/vault.yml

ansible-playbook playbooks/createPDB.yml -e @resources/exadb-a.yml \
  -e new_pdb_name=SALESPDB2 --vault-password-file <file>     # the file lives only in the CI/CD runner
```

Commit only the encrypted file. `.gitignore` already excludes `.vault_pass*`.

## The OCI CLI and passwords

Some operations need the OCI CLI (Data Guard group, snapshot standby). The CLI takes the password on the command line (`--database-admin-password`), so those tasks run with `oci_secret: true`, which sets `no_log` on the task. On a shared runner, remember that other users of the machine can see the process list while the command runs: use a dedicated runner.
