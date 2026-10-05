# OADP Rebase Status: oadp-1.4

_Generated 2026-10-05 20:07 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/11 repos ready (18%)** | 9 errors

### :white_check_mark: Velero Tag Alignment

All 9 repos pinned at or after `v1.14.0` (`2fc6300f2239`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-10-05](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-10-05)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-10-05)

## :construction: Wave 3 — Plugins and Operator (0/6)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-10-05](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-10-05](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-10-05](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-10-05](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-10-05](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-10-05](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

## :construction: Wave 4 — Downstream Controllers (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-10-05](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/6 | — | [2026-10-05](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/2 | — | [2026-10-05](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `9744818c8909` → `3aabcf069ded`
  - [`d6d25ac40ab4`](https://github.com/openshift/oadp-operator/commit/d6d25ac40ab4fcf158623a909e6b59b4dd5ab92d) Make controller-gen/kustomize/golangci-lint version checks reliable
  - [`af5468b0883c`](https://github.com/openshift/oadp-operator/commit/af5468b0883c730044aa99a6d913a6b0338bda2c) Fix envtest arch-check to test exit code 126 specifically
  - [`ef5af152ac28`](https://github.com/openshift/oadp-operator/commit/ef5af152ac289836e24c57d3f74493ef174cea93) Extend arch-check to controller-gen/kustomize/golangci-lint too
  - [`0c97089c9b99`](https://github.com/openshift/oadp-operator/commit/0c97089c9b99fc433a85a002691d2496b88fe63f) Fix a real crash: exit-126 arch check aborts under -e in modern Make
  - [`999e0fba8c84`](https://github.com/openshift/oadp-operator/commit/999e0fba8c84f1a8a8fa4e189844085c886e1493) Fix ENVTESTPATH arch decided at Makefile-parse time on cold bin/
  - [`ceed7ca78bfc`](https://github.com/openshift/oadp-operator/commit/ceed7ca78bfc99a2298bde274d1afbf3ae7de7f9) Revert "Fix ENVTESTPATH arch decided at Makefile-parse time on cold bin/"
  - [`d3ca37d75c0d`](https://github.com/openshift/oadp-operator/commit/d3ca37d75c0da71081c566c7a17b79bd07786a11) Rewrite comments to describe current design, not review history
  - [`346de1f3dd57`](https://github.com/openshift/oadp-operator/commit/346de1f3dd57421e6677e224d6c1f27d8500f648) [OADP-8700] Guard NodeAgent.ExtraArgs access against nil when using restic config
  - [`a5a8583315c2`](https://github.com/openshift/oadp-operator/commit/a5a8583315c2e5d80f138b3a179ddb0ce3d007bf) Merge pull request #2394 from PrasadJoshi12/fix-8700
  - [`ceb152b754b5`](https://github.com/openshift/oadp-operator/commit/ceb152b754b569647bf0788169ca621b0e50eed7) Add --ginkgo.junit-report flag to oadp-1.4 test-e2e target
  - [`431ca46e0000`](https://github.com/openshift/oadp-operator/commit/431ca46e00006d42be0484fa58c6d894673f5032) Merge pull request #2411 from kaovilai/issue-2410-oadp-1.4-junit-report
  - [`c0b5d8408adc`](https://github.com/openshift/oadp-operator/commit/c0b5d8408adc2e2a673af9945abbb396d854c054) Merge pull request #2368 from kaovilai/fix-tool-version-check-oadp-1.4
  - [`da4f1cc07c66`](https://github.com/openshift/oadp-operator/commit/da4f1cc07c667117635f31fef38e32b30c334a89) oadp-1.5: OADP-6765: feat(bsl): concatenate all CA certificates from BSLs and include system defaults (#1969)
  - [`71b3622580b4`](https://github.com/openshift/oadp-operator/commit/71b3622580b4d4dc21e10a9c9afd8637b6533da6) fix: include missing bsl.go changes from original PR
  - [`f7f0c7bb1bdb`](https://github.com/openshift/oadp-operator/commit/f7f0c7bb1bdb1bafc10839899ae896d6880abf32) fix: align DPA namespace with CloudStorage namespace in test
  - [`6b45016621e3`](https://github.com/openshift/oadp-operator/commit/6b45016621e359b5aa606def944a5dea9b4c17d5) OADP-8835: fix CA cert ConfigMap creation in processCACertForBSLs
  - [`9a0d51616944`](https://github.com/openshift/oadp-operator/commit/9a0d5161694446605d6e7668234dbcee7116c22a) OADP-8835: add DPA owner reference on velero-ca-bundle ConfigMap
  - [`3aabcf069ded`](https://github.com/openshift/oadp-operator/commit/3aabcf069ded9b04414d2bc82f1f358883cc0f6f) Merge pull request #2466 from redhat-chai-bot/cherry-pick-1969-to-oadp-1.4
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

**oadp-cli**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `4afd95eb159a`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4

---

<details>
<summary>Column legend</summary>

| Column | Description |
| --- | --- |
| **Component** | Repository name (links to rebase PRs) |
| **Upstream** | Upstream repo and branch/tag being rebased from |
| **Rebase CI** | Prow rebasebot job status badge (links to job history) |
| **PR** | Open rebase PR from oadp-rebasebot (links to PR) |
| **Rebase** | Rebase config + rebasebot scratch branch ready |
| **Go** | Go version detected in the repo |
| **CI** | CI operator config exists in openshift/release |
| **Deps** | Internal OADP dependency sync status |
| **Quay** | Upstream [quay.io](https://quay.io/organization/konveyor) image tag + [bundle/image-references](https://github.com/openshift/oadp-operator) entry |
| **Konflux** | Build pipeline: `konflux.Dockerfile` + [ocp-build-data](https://github.com/openshift-eng/ocp-build-data) config |

</details>
