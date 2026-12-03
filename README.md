# Mozilla Terraform GitHub Actions

This repository contains GitHub Actions Composite Actions used for Terraform Automation.

## Desired CI Workflow

1. Discover each Terraform module or project directory & if it has changed & iterate rest of steps on this;
2. Terraform init --backend=false, format, validate checks;
3. Required metadata checks:
    i. terraform.required_version (if Terraform instantiation code) exists;
    i. terraform.backend.gcs.prefix (if Terraform instantiation code) is same as that Terraform’s directory name;
4. Required files & documentation checks;
    i. Has README.md (though not necessarily that the README matches a terraform-docs output, to allow for edits);
    i. Warning if .terraform-version doesn’t exist;
    i. Warning if .terraform.lock.hcl doesn’t exist;
5. Security checks:
    i. secrets scanning;
    i. approved providers & modules only being used (maybe via checkov or conftest);
6. (someday goal) tflint run with cloud provider support;
7. (someday goal) Terratest style Terraform configuration unit tests demoed at least.

## Matrixify

The `mozilla/tf-actions/matrixify` action will return a list of directories that contain a versions.tf & where there has been a change in the latest git commit(s). This is useful for running a set of commands in each Terraform root directory under a given project.

Inputs:
* `default_branch`: The default branch of the repository. Defaults to main. Used for first commit on a new branch diffs.
* `filter_file`: Files to filter for as a representation of a Terraform module or project direcotry. Defaults to "version.tf".
* `ignore_dir`: Directories to filter out of the resulting matrix. Defaults to "ignoreme".
* `ignore_path`: Filepaths to filter out of the resulting matrix. Defaults to "*.ignore".

```
jobs:
  matrixify:
    name: Matrixify
    runs-on: ubuntu-latest

    steps:
    - name: Get Changed Terraform directories
      id: search
      uses: mozilla/tf-actions/matrixify@main
    - name: Outputs
      run: echo "${{ steps.search.outputs.matrix }}"
```

## CI

The `mozilla/tf-actions/ci` action will run stateless Terraform automated checks on a given Terraform root directory.

Inputs:
* `tfpath`: The directory of the Terraform project or module to run the checks on. Defaults to ".".
* `tfmodule`: Whether or not the Terrform checks are running on a module. Matches on "true" or "false". Defaults to "false".
* `workspace`: The Terraform workspace to run the checks on. Defaults to "default".

```
jobs:
  terraform-ci:
    name: Terraform CI on "${{ matrix.directory }}"
    needs: matrixify
    runs-on: ubuntu-latest
    strategy:
        matrix: ${{fromJson(needs.matrixify.outputs.matrix)}}

    steps:
    - id: terraform-checks
      name: Terraform Checks
      uses: mozilla/tf-actions/ci@main
      with:
        tfpath: ${{ matrix.directory }}
```

## Dependabot automerge

The `.github/workflows/dependabot-automerge.yml` reusable workflow merges Dependabot PRs once every Spacelift plan they trigger reports no changes. It merges with `gh pr merge --admin`, which bypasses the default branch ruleset, so it re-checks the ruleset itself before merging.

Inputs:
* `app_id` (required): ID of the GitHub App that merges the PR. The app must be able to bypass the default branch ruleset.
* `stack_prefix`: Prefix of the Spacelift stack names derived from Terraform root paths. Defaults to "".
* `stack_overrides`: Stacks whose names are not derived from their root path, one `<root dir> <stack name>` pair per line. Defaults to "".

Secrets:
* `app_private_key` (required): Private key of the GitHub App that merges the PR.

```
name: Automerge no-op dependabot PRs

on:
  check_suite:
    types: [completed]

jobs:
  automerge:
    uses: mozilla/tf-actions/.github/workflows/dependabot-automerge.yml@<commit sha>
    with:
      app_id: ${{ vars.AUTOMERGE_APP_ID }}
    secrets:
      app_private_key: ${{ secrets.DEPENDABOT_AUTOMERGE_KEY }}
```

Requirements:
* The caller workflow must be on the default branch. GitHub only starts `check_suite` workflows from the default branch, so changes to the caller can't be tested from a PR.
* Dependabot must be configured for the `terraform` or `opentofu` ecosystem, and the repository must use the `<dir>/tf/<root>` layout, with shared modules under `<dir>/tf/modules/`.

What it checks before merging:
1. The Spacelift (`spacelift-io`) check suite completed as `neutral`. Spacelift reports a plan with no changes as a neutral check titled "Plan contains no changes", and a plan with changes as `success`.
2. The PR is open, targets the default branch, and is still at the commit that was validated. The merge uses `--match-head-commit`.
3. Dependabot opened the PR, and every commit is authored by Dependabot with a verified signature.
4. Every changed file is a `.tf` or `.terraform.lock.hcl` file under `<dir>/tf/`.
5. Every check and workflow that the default branch ruleset requires exists on the commit and passed. Each is looked up by name, because `gh pr checks --required` only lists checks that exist. The workflow waits for the required checks, and up to 10 minutes for the required workflow runs. Optional checks aren't waited on, because some never finish (for example an `atlantis/plan` and `Semantic PR` often hang indefinitely).
6. Every Spacelift stack that should have planned the change reported "Plan contains no changes". A change to `<dir>/tf/<root>` expects the stack named `stack_prefix` + the root path with each `/tf/` and `/` replaced by `-` (for example `myapp/tf/prod` expects `myapp-prod`), unless `stack_overrides` names the root. A change under `<dir>/tf/modules/` expects every root under `<dir>/tf/`. A stack whose check GitHub never created therefore blocks the merge instead of being skipped, and so does a changed root or module that no stack watches.

A failed check ends the run with a `::warning::` annotation and exit code 0, which leaves the PR open for a human. `check_suite` runs report on the default branch's latest commit, so failing the run would mark the default branch red. The run does fail, and so marks it red, when the merge itself fails (after commenting on the PR) or when a GitHub API call errors. If a Spacelift check arrives late, the suite completes again and the workflow re-runs on its own. A late required check does not re-trigger it, so re-run the workflow or merge by hand.
