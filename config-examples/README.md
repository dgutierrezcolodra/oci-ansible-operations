# Configuration examples

These folders show the content of the **configuration repositories**. They are examples: nothing in this code repository reads them.

| Repository | Environments | Owners |
|---|---|---|
| `nonprod-exadb` | `dev/`, `test/` (add `uat/` the same way) | the DBAs of each environment, as cloud operators |
| `prod-exadb` | `prod/` | the production DBAs, with their own reviewers, runner and OCI identity |

Each folder is `<environment>/<OCI region>/` and has:

- `dbhosts.oci.yml` – the dynamic inventory of the VMs of that environment (the name must end in `.oci.yml`);
- `<exadb>.yml` – one file per ExaDB-D: OCIDs, secret OCIDs and inputs. No passwords;
- optional `group_vars/all/vault.yml` – an encrypted ansible-vault file (see [docs/secrets.md](../docs/secrets.md)).

`eu-frankfurt-1` is an example: it is the OCI region paired with the Google Cloud region `europe-west3` (Frankfurt). Use the paired OCI region of your Google Cloud region.

## How to use them

1. Create two repositories from these folders (for example `nonprod-exadb` and `prod-exadb`).
2. Rename `.github/CODEOWNERS.example` to `.github/CODEOWNERS`, set your GitHub teams, and protect `main`: pull request, at least one approval, no direct push.
3. In your pipeline, check out a released tag of `oci-ansible-operations` and this repository, and run one operation for one folder:

```bash
CFG=<configuration repository>/<environment>/<OCI region>
ansible-playbook playbooks/<operation>.yml -i $CFG/dbhosts.oci.yml -e @$CFG/<exadb>.yml
```

- Before the merge: the precheck or a read-only operation, with the runner of that environment.
- After the merge, approved by another person: the change, with the same files.
- Production: its own repository, reviewers, runner and OCI identity.

The [Multi-Cloud Control Plane](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane) is a full reference implementation of this flow.
