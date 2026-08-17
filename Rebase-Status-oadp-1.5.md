# OADP Rebase Status: oadp-1.5

_Generated 2026-08-17 13:38 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**1/13 repos ready (7%)** | 12 errors

### :construction: Velero Tag Alignment

1/10 repos at or after `v1.16.2` (`a60808256d36`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :warning: err |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a) | :warning: err |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d) | :warning: err |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :warning: err |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d) | :warning: err |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :warning: err |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :warning: err |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :warning: err |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :warning: err |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.19.0-velero.1](https://github.com/project-velero/kopia/tree/v0.19.0-velero.1) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.5/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.16.2](https://github.com/velero-io/velero/tree/v1.16.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.5/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `37718798c4a1` → `6a146e0425c7`

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.8.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.8.0) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5) | — | ❌ | [1.23.6](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | ✅ | ✅ | [2026-08-17](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5) | [#283](https://github.com/openshift/hypershift-oadp-plugin/pull/283) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5) | [#2355](https://github.com/openshift/oadp-operator/pull/2355) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :x: branch rebase-bot-oadp-1.5 not found in oadp-rebasebot/kubevirt-velero-plugin

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `afb201fb788d` → `7c457d695c37`

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `afb201fb788d` → `7c457d695c37`

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5) | [#355](https://github.com/migtools/oadp-non-admin/pull/355) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/2 | — | [2026-08-17](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `d5a424bd6488` → `6138d9b5f589`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `04e8f00c613a` → `7c457d695c37`

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `d5a424bd6488` → `6138d9b5f589`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/6 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `aad3132759e1` → `dccbd51f6a00`
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `8b31db9e5f3f` → `6138d9b5f589`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `84facc5965e3` → `6a146e0425c7`

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `aad3132759e1` → `dccbd51f6a00`
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `8b31db9e5f3f` → `6138d9b5f589`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `7c457d695c37`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `84facc5965e3` → `6a146e0425c7`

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
