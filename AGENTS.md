# AGENTS.md

## Role and path map

This repository holds shell scripts that check the health of a Camunda 8 Self-Managed installation on Kubernetes and the connectivity to Zeebe.
The [README](README.md) gives the options, examples and dependencies of each check.

No path needs a review from a specific team. The repository has no `CODEOWNERS` file.

- `checks/kube/`: the cluster checks `deployment.sh`, `connectivity.sh` and `aws-irsa.sh`.
  - `checks/kube/lib/`: functions that the checks source. They call no `kubectl`, so the unit tests can run them.
- `checks/zeebe/`: `token.sh` gets an OAuth token. `connectivity.sh` calls the Zeebe Gateway over gRPC or REST.
- `test/`: [test/README.md](test/README.md) and `test/kube/`, one `*.test.sh` unit test for each file in `checks/kube/lib/`.
- `.github/`: workflows, `renovate.json5` (extends `default.json5` of camunda/infraex-common-config) and `zizmor.yml` (pinning policy of the `zizmor` hook).
  - `.github/workflows/crev-review.yml` and `lint.yml`: created by camunda/infraex-terraform from `modules/github-repo-defaults/`, which does not change them later. Change them here with a PR.
- `.pre-commit-config.yaml`: the hooks, including the unit tests. `lint.yml` runs them.
- `.yamllint.yaml`: configuration of the `yamllint` hook.
- `lychee-links.toml`: configuration of the link check in `links.yml`.
- `.tool-versions`: the versions of `just`, `pre-commit` and the tools that the hooks run.
- `justfile`: `just install-tooling` installs the tools of `.tool-versions` without asdf. It uses the installer of camunda/infraex-common-config at the commit in `installer_ref`.
- `MAINTENANCE.md`: release and maintenance steps.
- `.gitignore`: ignores `gateway.proto`, which `checks/zeebe/connectivity.sh` downloads.
- `README.md`: usage of each check. `LICENSE`: Apache License 2.0.

## Architecture

- The five check scripts run alone from a shell against a live installation. No CI job runs them.
- The kube checks use the current `kubectl` context. `deployment.sh` and `aws-irsa.sh` also call `helm`. `aws-irsa.sh` also calls the AWS CLI, `jq` and `yq`.
- `aws-irsa.sh` reads the release values with `helm get values` and the chart defaults from the Helm repository `camunda`. For a `0.0.0` chart, or when `helm show values` fails, it reads them from camunda/camunda-platform-helm on GitHub.
- By default `aws-irsa.sh` starts Jobs with the image `amazonlinux:latest` in the namespace. Option `-s` turns this off.
- For gRPC, `checks/zeebe/connectivity.sh` downloads `gateway.proto` from camunda/camunda into the current folder when `-f` gives no file.
- `connectivity.sh` and `aws-irsa.sh` in `checks/kube/` source `checks/kube/lib/`. The tests in `test/kube/` source the same files and need no cluster.
- `lint.yml` calls `lint-global.yml` of camunda/infraex-common-config on each PR and push to `main`, or manually. When `renovate[bot]` or `smx-misc[bot]` starts the run on a PR, it commits the hook fixes to the PR branch.
- `links.yml` runs on each push, each month, on PRs that change it, or manually. A failed scheduled run opens an issue and posts to Slack.
- `crev-review.yml` calls `crev-review-global.yml` of camunda/infraex-common-config when a PR comment is `/crev` or starts with `/crev `.

## GitHub Actions policy

- `uses:` may reference only `actions/*`, `github/*`, `camunda/*` and local `./` actions. SMX does not accept other third-party actions: replace them with a `camunda/*` composite, an `actions/*` equivalent, or a `run:` step with a pinned, Renovate-tracked tool.
- Pin each action to a full commit SHA (`.github/zizmor.yml`).

## Commit rules

- Commit titles use Conventional Commits with a scope: `type(scope): summary`. Source: the `conventional-pre-commit` hook (`--strict --force-scope`, stage `commit-msg`) in `.pre-commit-config.yaml`. It permits its default types, for example `feat`, `fix`, `docs`, `ci` and `chore`.
- PR titles become the squash commit titles on `main`, with `(#N)` at the end. Source: the titles of the last 20 commits on `main`. They use the scopes `deps`, `ci`, `kube`, `lint` and `zeebe`.
- No workflow checks commit titles or PR titles. CI runs `pre-commit run --all-files`, which skips the `commit-msg` stage.

## Commands

- `pre-commit run --all-files`: `lint.yml`, through `lint-global.yml`. It runs each hook of `.pre-commit-config.yaml` except `conventional-pre-commit`: the file checks, `actionlint`, `zizmor`, `renovate-config-validator`, `shellcheck`, `yamllint`, `yamlfmt` and `action-pin-spacing`.
- The unit tests `test/kube/*.test.sh` are local hooks in the same run. Run one with `./test/kube/<name>.test.sh`. The tests of `aws-irsa-opensearch` and `keycloak-mode` need `jq`.
- The `renovate annotations` job of `lint-global.yml` checks the Renovate annotation comments against the shared preset: `lint.yml`.
- `lint / baseline`: the central hook list of camunda/infraex-common-config ([Baseline](https://github.com/camunda/infraex-common-config/blob/main/README.md#baseline)). Local run: clone that repository into `.infraex-common-config`, then run `pre-commit run --config .infraex-common-config/baseline/.pre-commit-config.yaml --all-files`. Do not stage that folder.
- lychee with `-c ./lychee-links.toml` over `*.md` and `./**/*.md`: `links.yml`.
- The `todos` CLI on the lines that a PR adds: `internal_global_pr_todo_checker.yml`, through `todo-checker-global.yml` of camunda/infraex-common-config.
- `.tool-versions` pins `pre-commit`, `just` and each tool that a hook runs. `lint-global.yml` installs them and fails when `pre-commit` has a different version. All hooks except the local ones come from camunda/infraex-common-config at the `rev` in `.pre-commit-config.yaml`, and none needs Docker.
- `links.yml` runs the `lychee-link-check` action of camunda/infraex-common-config, which pins the lychee image. No file pins `jq`, `yq` or lychee for a local run.

## Companion PRs

- **Backports:** this repo has no release branches: releases are tags from
  `main`. A fix for an old version uses a dedicated branch (`MAINTENANCE.md`,
  "Bug Fixes on Old Versions"). Open that PR in the same session as the `main`
  PR and link both PRs.
- **Docs:** update `README.md` in the same PR. When the change affects the
  camunda-docs pages listed in `MAINTENANCE.md`, also open the matching PR in
  [camunda/camunda-docs](https://github.com/camunda/camunda-docs) and
  cross-link both PRs.
- If no backport or docs change is needed, state why in one line in the PR body.
