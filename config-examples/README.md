# Configuration examples

Examples of your **configuration repositories**. Nothing in this code repository reads them.

```
nonprod-exadb/                     # one repository for dev, test (and uat)
├── .github/CODEOWNERS.example     # reviewers per environment
├── dev/eu-frankfurt-1/            # <environment>/<OCI region>/
│   ├── dbhosts.oci.yml            # inventory of the VMs of this environment
│   └── exadb-a.yml                # one file per ExaDB-D: OCIDs, secret OCIDs, inputs
└── test/eu-frankfurt-1/
prod-exadb/                        # production: its own repository
├── .github/CODEOWNERS.example
└── prod/eu-frankfurt-1/
```

`eu-frankfurt-1` is an example: it is the OCI region paired with Google Cloud `europe-west3` (Frankfurt). Use the paired OCI region of your Google Cloud region.

## Create your repositories

1. Copy `nonprod-exadb/` and `prod-exadb/` into two new private repositories.
2. Fill in the OCIDs. A value that still starts with `<` stops the playbook.
3. Rename `.github/CODEOWNERS.example` to `.github/CODEOWNERS` and set your GitHub teams.
4. Protect `main`: pull request, at least one approval, no direct push.

## Run an operation

Your pipeline checks out a released tag of `oci-ansible-operations` and the configuration repository, then runs:

```bash
CFG=<configuration repository>/<environment>/<OCI region>
ansible-playbook playbooks/<operation>.yml -i $CFG/dbhosts.oci.yml -e @$CFG/<exadb>.yml
```

| When | What runs | Runner |
|---|---|---|
| Merge request opened | the precheck, or a read-only operation | the runner of that environment |
| After the merge, approved by another person | the change, with the same files | the runner of that environment |

Production has its own repository, reviewers, runner and OCI identity. The [Multi-Cloud Control Plane](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane) is a full reference implementation of this flow.
