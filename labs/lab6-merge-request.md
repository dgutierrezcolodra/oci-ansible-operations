# Lab 6 – A change through a merge request

**Role:** DBA and reviewer · **Time:** 30 min · **Goal:** the full flow: change, precheck, review, apply.

You need a database software image with a newer Release Update than your dev Database Home. Your instructor gives you its OCID, or you create one with `createDBSWImage.yml` (it takes time).

## Steps

1. **DBA:** in a branch of your configuration repository, set `image_ocid` to the new image. Open a merge request.
2. **Precheck:** run it with the files of the branch (or let your pipeline run it):

   ```bash
   ansible-playbook playbooks/patchInPlaceCDB-precheck.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

   Paste the `PLAY RECAP` in the merge request.

   > **With a pipeline** ([docs/pipeline.md](../docs/pipeline.md)): a check run with `--check` does not call OCI. Run this precheck as a request of its own, then the apply as the next one.

3. **Reviewer** (a colleague, not the author) checks:
   - one environment only (`dev`), and the right OCIDs;
   - the precheck result: `failed=0`.
   Then approves and merges.
4. **Apply**, only if your instructor says so: every database in the home restarts, node by node.

   ```bash
   ansible-playbook playbooks/patchInPlaceCDB-apply.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

5. **Verify:** check the Database Home version in the OCI Console (**Manage in OCI**), and the work request.

## Expected result

- Precheck: the task *Database Home patch (...): PRECHECK* shows `changed` (it runs an operation in OCI), `failed=0`.
- Apply: `failed=0`, and the Database Home shows the new version.

## Check

- The change, the precheck result and the approval are in the merge request: that is your evidence.
- **Production** (discussion only): the same code tag, the production repository, the production reviewers and runner.
