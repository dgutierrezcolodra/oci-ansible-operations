# Hands-on labs

Labs for the workshop *ExaDB-D Ansible Operations on Oracle AI Database@Google Cloud*. You work in **your dev VM Cluster**, never in production.

| Lab | Role | Time | You do |
|---|---|---|---|
| [0 – Set up the control node](lab0-control-node.md) | everyone | 15 min | Install Ansible, the collection and the OCI CLI. Test the access. |
| [1 – Your configuration repository](lab1-configuration.md) | DBA | 20 min | Create your own configuration repository and fill in your dev OCIDs. |
| [2 – Facts first](lab2-facts.md) | DBA | 15 min | Read the VM Cluster, its VMs and its updates. Change nothing. |
| [3 – Fail early](lab3-fail-early.md) | DBA | 10 min | See how a wrong input stops a run before any call to OCI. |
| [4 – One OCI CLI call](lab4-oci-cli.md) | IaC developer | 20 min | Write a master playbook that calls the OCI CLI through the common task. |
| [5 – A new operation](lab5-new-operation.md) | IaC developer | 25 min | Build an operation only from common tasks: create, stop and start a PDB. |
| [6 – A change through a merge request](lab6-merge-request.md) | both | 30 min | Precheck a Database Home patch, review it, then apply it in dev. |

## Before you start

- A dev VM Cluster on Oracle AI Database@Google Cloud, with a Database Home and a CDB.
- An OCI identity for dev, in an OD@GCP group (for example `odbg-db-family-administrators`).
- A Git platform (for example GitHub) for your configuration repository, and a colleague to review your merge requests.

## Rules for the labs

- **Dev only.** Every command uses the files of your dev folder (`$CFG`).
- **Read first.** Labs 1 to 4 only read. Labs 5 and 6 change dev: clean up at the end.
- **Code and configuration apart.** As a DBA, you change only your configuration repository. As an IaC developer, you change the code in a branch.

Each lab has the same parts: goal, steps, expected result, and check. The solutions of labs 4 and 5 are in [`solutions/`](solutions/).
