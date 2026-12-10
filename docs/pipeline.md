# Run the playbooks from a pipeline

Every change goes through a merge request, and a pipeline runs it. This page gives the rules, taken from our reference implementation: the [Multi-Cloud Control Plane][mccp] (GitHub Actions; in GitHub, a merge request is a pull request).

This repository has no pipeline file. Your platform team owns the pipeline, as Platform CI does in the reference.

## The flow

1. **Request:** the DBA changes a file in one folder `<environment>/<region>/` of a configuration repository, and opens a merge request.
2. **Check:** the pipeline runs on the runner of that environment. The output goes back to the merge request.
3. **Review:** another person approves. The `main` branch needs a merge request and at least one approval.
4. **Run:** after the merge, the same files run on the same runner.
5. **Evidence:** the logs stay as an artifact of the run.

## The rules

| Rule | Why | In the reference |
|---|---|---|
| One merge request = one environment, one region, one request. | The path selects the runner and its OCI identity. | Job `validate-path` in the [caller workflow][caller]. |
| No merge requests from forks. No production paths in the non-production repository. | Only trusted changes reach a runner. | Job `validate-path`. Production has its [own repository][prod]. |
| The request names an operation. The pipeline picks the playbook from an allow-list. | Nobody runs a playbook that was not approved. | Step *Resolve operation playbook* in the [action][action]. |
| The request has only the fields of that operation. | The file is loaded with `-e`, and extra vars always win: a request must not set other variables. | [validate_operation_manifest.py][manifest]. |
| One runner per environment, with its own OCI identity. Production has its own runner. | A dev identity cannot change production. | Runner labels `self-hosted`, `oci`, `<environment>`. OCI Instance Principal. |
| Pinned versions. | The same code gives the same result. | `ansible==9.0.1`, and the `oracle.oci` 5.5.0 archive checked with SHA-256, in the [action][action]. |
| One run at a time per environment. | Two operations on the same ExaDB-D do not overlap. | `concurrency` with `cancel-in-progress: false` in the [shared workflow][shared]. |
| Code from a tag of this repository. | You know which code ran. | Use the same tag in non-production first, then in production. |

## What runs with `--check`

The reference runs the check with `ansible-playbook --check --diff`. With this repository:

- The `oracle.oci` facts modules read OCI as usual.
- The `oracle.oci` modules that create, update, delete or run an action (for example the patch `PRECHECK`) do not call OCI. They only report `changed`.
- `common/oci_cli.yml` does not run the command (`ansible.builtin.command` skips in check mode): `oci_out` is `{}`.

So a check run tests the inputs and the flow. A real precheck in OCI (`patchInPlaceCDB-precheck.yml`, `patchVMCOSGI-precheck.yml`) is a request of its own, run after the merge, before the apply.

## To use the reference pipeline with this repository

- **Allow-list:** add one entry for each master playbook that the pipeline may run, and its allowed fields. The extension point is described at the top of [validate_operation_manifest.py][manifest].
- **Inventory:** most playbooks run on `localhost`; the `dbaascli` ones run on a VM of the inventory. Pass the inventory of the environment: `-i $CFG/dbhosts.oci.yml`.
- **Identity:** an Instance Principal needs an OCI Compute instance. On a Google Cloud VM, use an API key in the OCI config file of the runner, outside Git.
- **Network:** for operations over SSH (`dbaascli`), the runner must reach the VM Cluster network, like the control node.

## Reference files

- [Caller workflow (non-production)][caller] and [production][prod]
- [Shared workflow][shared] and [action][action] (Platform CI)
- [Request validation][manifest]
- [Runners and review rules][runbook] (installation runbook, steps 3 and 4)

[mccp]: https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane
[caller]: https://github.com/oracle-devrel/technology-engineering/blob/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane/repository-sources/nonprod-project-template/.github/workflows/ansible.yaml
[prod]: https://github.com/oracle-devrel/technology-engineering/blob/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane/repository-sources/prod-project-template/.github/workflows/ansible.yaml
[shared]: https://github.com/oracle-devrel/technology-engineering/blob/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane/repository-sources/platform-ci/.github/workflows/ansible-shared.yaml
[action]: https://github.com/oracle-devrel/technology-engineering/blob/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane/repository-sources/platform-ci/actions/ansible-execution/action.yml
[manifest]: https://github.com/oracle-devrel/technology-engineering/blob/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane/repository-sources/platform-ci/scripts_python/validate_operation_manifest.py
[runbook]: https://github.com/oracle-devrel/technology-engineering/blob/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane/docs/installation/installation-runbook.md
