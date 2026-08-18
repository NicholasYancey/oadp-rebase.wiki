# OADP Rebase Status: oadp-1.5

_Generated 2026-08-18 02:14 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/13 repos ready (15%)** | 11 errors

### :white_check_mark: Velero Tag Alignment

All 10 repos pinned at or after `v1.16.2` (`a60808256d36`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a) | :white_check_mark: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c37) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.19.0-velero.1](https://github.com/project-velero/kopia/tree/v0.19.0-velero.1) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.5/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.16.2](https://github.com/velero-io/velero/tree/v1.16.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5) | [#563](https://github.com/openshift/velero/pull/563) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | ✅ | [2026-08-18](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.5/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `37718798c4a1` → `6a146e0425c7`
  - [`20b9b159e9bf`](https://github.com/migtools/kopia/commit/20b9b159e9bfaa514c84d77cbe581b5639d404ae) Remove inactive users from OWNERS
  - [`6a146e0425c7`](https://github.com/migtools/kopia/commit/6a146e0425c7a571470069bda21f692c82fa5959) Merge pull request #46 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

## :construction: Wave 3 — Plugins and Operator (1/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.8.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.8.0) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5) | — | ❌ | [1.23.6](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | ✅ | ✅ | [2026-08-18](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5) | [#283](https://github.com/openshift/hypershift-oadp-plugin/pull/283) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-08-18](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/1 | — | [2026-08-18](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5) | [#162](https://github.com/openshift/velero-plugin-for-aws/pull/162) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-08-18](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5) | [#78](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/78) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-08-18](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5) | [#163](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/163) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-08-18](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5) | [#164](https://github.com/openshift/velero-plugin-for-gcp/pull/164) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-08-18](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :x: branch rebase-bot-oadp-1.5 not found in oadp-rebasebot/kubevirt-velero-plugin

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `afb201fb788d` → `7c457d695c37`
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

**velero-plugin-for-aws**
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
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5) | [#355](https://github.com/migtools/oadp-non-admin/pull/355) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-08-18](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5) | [#464](https://github.com/openshift/openshift-velero-plugin/pull/464) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/2 | — | [2026-08-18](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `d5a424bd6488` → `4be7d5970a4d`
  - [`2c10bb87dc47`](https://github.com/openshift/oadp-operator/commit/2c10bb87dc474e763539e86201bbdcbfe0a728ac) [oadp-1.5] OADP-6500: allow nonadmin.enabled.false (#1912)
  - [`7c035f49f104`](https://github.com/openshift/oadp-operator/commit/7c035f49f10420d258d6439350e389a9137f33c9) Use proper ConfigMap for the repository maintenance job (#1917)
  - [`98bf4f93a16f`](https://github.com/openshift/oadp-operator/commit/98bf4f93a16f101d430e8cb31c474933a7b2c439) Fix DPT Azure Authentication with Velero BSL Secret Format (#1920)
  - [`ef852c8f7a35`](https://github.com/openshift/oadp-operator/commit/ef852c8f7a355441c7f53355c0a77b4a50a60f19) [oadp-1.5] OADP-6235: Add CaCert support for DPT (#1919)
  - [`85bba0ab8855`](https://github.com/openshift/oadp-operator/commit/85bba0ab8855d3d660adebd69ad6c3b572127272) OADP-3307: Add Azure and GCP CloudStorage API provider implementations (#1918)
  - [`08a2db80133a`](https://github.com/openshift/oadp-operator/commit/08a2db80133a1ea7a72e0356fd8e4dbf3de26976) Add deprecation warning for PodAnnotations field (OADP-6454) (#1923)
  - [`9fb4c91f5e3b`](https://github.com/openshift/oadp-operator/commit/9fb4c91f5e3b34b5938a4c9aa6a2f8f85eb6a5ed) OADP-1.5: Makefile: ensure the various versions are very visible (#1929)
  - [`de85c5f807f9`](https://github.com/openshift/oadp-operator/commit/de85c5f807f97a86c632e09f119f42d34ec91294) Update CSV for 1.5.1 (#1935)
  - [`7eaf65fe5f01`](https://github.com/openshift/oadp-operator/commit/7eaf65fe5f016e49d26aa7d3bb45c97dcdeb033c) Red Hat Konflux purge oadp-bundle-oadp-1-5 (#1938)
  - [`1533b1491395`](https://github.com/openshift/oadp-operator/commit/1533b1491395ae14c96e448de8efb0138e9fe8d0) Red Hat Konflux purge oadp-operator-oadp-1-5 (#1939)
  - [`7df77b0fd5bd`](https://github.com/openshift/oadp-operator/commit/7df77b0fd5bd17ccc2f4d6628afca01e1c351fdc) oadp-1.5: Prepare for ART Konflux builds (#1940)
  - [`6195bd0b6c6d`](https://github.com/openshift/oadp-operator/commit/6195bd0b6c6de078f0b50b333ef9284edfe9393a) OADP-641: Add AWS_CA_BUNDLE support for custom CA certificates in BackupStorageLocations (#1943)
  - [`1d0b40b2ed49`](https://github.com/openshift/oadp-operator/commit/1d0b40b2ed49bae0dd34d3bf0d9c66505cf6d983) oadp-1.5: Update konflux.Dockerfile FROM (#1944)
  - [`e215e7e1c610`](https://github.com/openshift/oadp-operator/commit/e215e7e1c6101152c253711a260df71805f09d6f) [oadp-1.5] OADP-6652: Fix unnecessary secret updates and logging in STS flow (#1945)
  - [`ae03c8d64976`](https://github.com/openshift/oadp-operator/commit/ae03c8d649765f565c01b3e92ffe5c90aaabda42) [oadp-1.5] OADP-6653: CloudStorage exponential backoff by removing RequeueAfter (#1951)
  - [`003ce1977fb5`](https://github.com/openshift/oadp-operator/commit/003ce1977fb59733b11b04d5864441eee5f5a941) [oadp-1.5] OADP-6669: Use CloudStorage creationSecret and config as fallback for BSL (#1954)
  - [`f95bdd55eb4f`](https://github.com/openshift/oadp-operator/commit/f95bdd55eb4fd49652e538e2e046aa7838c8f5ee) IndexError: list index out of range (#1958)
  - [`7b9ba340fc1d`](https://github.com/openshift/oadp-operator/commit/7b9ba340fc1d5a8a6c70817fab885d1279fbfa8a) Konflux: Add art.yaml and image-references (#1955)
  - [`38ddb55068b1`](https://github.com/openshift/oadp-operator/commit/38ddb55068b1dc9aad14c13c5c697b730ca6876d) Konflux: 1.5: ART updates (#1962)
  - [`7f0ad66cd0ba`](https://github.com/openshift/oadp-operator/commit/7f0ad66cd0ba9f01cb47cccab1f5ee97be99d100) Bump 1.5.1 -> 1.5.2 (#1964)
  - [`dcead30c4543`](https://github.com/openshift/oadp-operator/commit/dcead30c4543f4fb63f0c27ae361ddc44600f6cf) oadp-1.5: OADP-6765: feat(bsl): concatenate all CA certificates from BSLs and include system defaults (#1969)
  - [`8a66aba00d09`](https://github.com/openshift/oadp-operator/commit/8a66aba00d09bd2f270a34fb81c1562bb26ca0e4) Add: operators.openshift.io/must-gather-image (#1965)
  - [`c1f59ebf9f4b`](https://github.com/openshift/oadp-operator/commit/c1f59ebf9f4b9236d7adeba46ce87cba1af614fa) Konflux: ART: Update currentCSV value (#1979)
  - [`b4b41ada473d`](https://github.com/openshift/oadp-operator/commit/b4b41ada473dc312ed56ee2d54a7c4fe291dec01) Konflux: ART: Add LABEL(s) (#1983)
  - [`a552796df527`](https://github.com/openshift/oadp-operator/commit/a552796df5276af86704543c736666dd9059af68) UPSTREAM: <drop>: Updating go modules (#1987)
  - [`cf4e9a5b880c`](https://github.com/openshift/oadp-operator/commit/cf4e9a5b880ccdf8567dda31e949c075df54ac11) UPSTREAM: <carry>: Disable Mongo tests (#2011)
  - [`d10639fd3bbb`](https://github.com/openshift/oadp-operator/commit/d10639fd3bbbb786c84f4ed301a74d4ce63cd1f8) e2e: mongo is back to play (#2014)
  - [`6ad97532f3c7`](https://github.com/openshift/oadp-operator/commit/6ad97532f3c764f181a29a61eab2dbcc7fd48d95) UPSTREAM: <drop>: Updating go modules (#2008)
  - [`4158e96c0569`](https://github.com/openshift/oadp-operator/commit/4158e96c056993cd3d8a4d997532b10f6e2bad57) Bump version from 1.5.3 to 1.5.4 (#2020)
  - [`0b75017e3e94`](https://github.com/openshift/oadp-operator/commit/0b75017e3e94b17a1dbb048f063a889825ff83f3) Fix S3 bucket region unit tests by adding mocking support (#2052) (#2071)
  - [`26be5d47f737`](https://github.com/openshift/oadp-operator/commit/26be5d47f7375ca8f64c29b627010a83426dd98d) golang lint ci v2 oadp 1.5 (#2070)
  - [`e185d8eea674`](https://github.com/openshift/oadp-operator/commit/e185d8eea67480d954a3ce414c4a3332c77ba950) Fix IBU delay on SNO by waiting for CRDs and disabling leader election (#2085)
  - [`4a891fa6b413`](https://github.com/openshift/oadp-operator/commit/4a891fa6b4137abd601f09f6f01ad36d04cb28c8) oadp-1.5.5 is the current 1.5 version (#2102)
  - [`5520b16ab3fc`](https://github.com/openshift/oadp-operator/commit/5520b16ab3fc9f75280c729125ff39b2a97b8ba8) Replace operator-sdk run bundle with catalog-based OLM deployment (#2106)
  - [`745e1b4bb8b9`](https://github.com/openshift/oadp-operator/commit/745e1b4bb8b95d4b26e15f39d66621e581114c5d) fix(controller): prevent NodeAgent restarts from ESO metadata updates
  - [`20528f2e079c`](https://github.com/openshift/oadp-operator/commit/20528f2e079c3472366d886f36b8159684279f5f) Merge pull request #2113 from openshift-cherrypick-robot/cherry-pick-1999-to-oadp-1.5
  - [`0418f9191f93`](https://github.com/openshift/oadp-operator/commit/0418f9191f937d7ee5a65f86e31c302918a2c9e6) OADP-7565,OADP-7570,OADP-7573: Bump Go toolchain to 1.25.8 and fix x/* CVEs
  - [`895deb96c347`](https://github.com/openshift/oadp-operator/commit/895deb96c34748425ce3148ed65d16584476819b) fix(e2e): ignore
  - [`a4c7de906528`](https://github.com/openshift/oadp-operator/commit/a4c7de906528b222a4727e05502ac3a4650e152b) Full flake text
  - [`bdb3608aa0bb`](https://github.com/openshift/oadp-operator/commit/bdb3608aa0bb943312caf1b4085a0f45f779ba0b) Merge pull request #2128 from Joeavaikath/hcp-skip-flake
  - [`d14775990520`](https://github.com/openshift/oadp-operator/commit/d14775990520295673d3c281d18379f4ecc50153) update oadp builds to oadp-1.5.6 (#2124)
  - [`d72d66344315`](https://github.com/openshift/oadp-operator/commit/d72d66344315282d590108ccf1bd8d764d013fec) Merge pull request #2121 from kaovilai/cve-fix-oadp-1.5
  - [`f7ca7902ccd6`](https://github.com/openshift/oadp-operator/commit/f7ca7902ccd6e4b884a7b81325803f4740400f6b) OADP-7882: add dpa config to disable early csi polling interval
  - [`b113603a86d5`](https://github.com/openshift/oadp-operator/commit/b113603a86d5a3f9f806d5c69198d6ac8a8a45ff) Merge pull request #2186 from openshift-cherrypick-robot/cherry-pick-2181-to-oadp-1.5
  - [`86016a4d2d1b`](https://github.com/openshift/oadp-operator/commit/86016a4d2d1b09b2edcedea5fc0f268dde5be1a4) update oadp builds to oadp-1.5.7
  - [`bf63156fc966`](https://github.com/openshift/oadp-operator/commit/bf63156fc966d01efc71adac183e2402ae144072) Merge pull request #2201 from weshayutin/wesoadp157
  - [`ec209d69e4f0`](https://github.com/openshift/oadp-operator/commit/ec209d69e4f0a58279ba0e5ebc43db4df47f5abe) OADP-7017: fix DPA error when podConfig has no nodeSelector with loadAffinity (#2164)
  - [`fbd48a3d9270`](https://github.com/openshift/oadp-operator/commit/fbd48a3d927061ec788918ed474e37b7efbb4abf) disable early frequent polling by default
  - [`af1022d8214c`](https://github.com/openshift/oadp-operator/commit/af1022d8214c8db2dc85d371a41089ceab9227ba) disable early frequent polling by default
  - [`74dc6405ede5`](https://github.com/openshift/oadp-operator/commit/74dc6405ede5d351e7fd556d628fcd7fb25e10c1) Merge pull request #2220 from openshift-cherrypick-robot/cherry-pick-2213-to-oadp-1.5
  - [`f1543b44c69c`](https://github.com/openshift/oadp-operator/commit/f1543b44c69cfd6ec6a56c8c0e434e8cd0d7a349) Merge pull request #2223 from openshift-cherrypick-robot/cherry-pick-2219-to-oadp-1.5
  - [`65f7b6741f3b`](https://github.com/openshift/oadp-operator/commit/65f7b6741f3ba271c4475b44defa775b6a801f72) Update hypershift image ref
  - [`583af1785e61`](https://github.com/openshift/oadp-operator/commit/583af1785e61d1e983af80cba73103847158f7a2) 1.5
  - [`f9b1144e24c4`](https://github.com/openshift/oadp-operator/commit/f9b1144e24c4707577cdf112f9ee72744d243ccb) Update references in all places
  - [`1c106642ae3b`](https://github.com/openshift/oadp-operator/commit/1c106642ae3be0de976efcf5acfceb49a86e90bb) Merge pull request #2237 from Joeavaikath/update-hypershift-ref
  - [`0a9a9e314e9e`](https://github.com/openshift/oadp-operator/commit/0a9a9e314e9e354217127a5d6dcae981b4984cb8) Add ConsoleCLIDownload for oadp-cli (#1997)
  - [`0a54ec8623b4`](https://github.com/openshift/oadp-operator/commit/0a54ec8623b45645f273121fc03490877707fa02) OADP-7868: Skip CLI/VMDP download setup when Console CRD is absent
  - [`368c878ed3ef`](https://github.com/openshift/oadp-operator/commit/368c878ed3ef7e2efaf515be7a6611ec5855f13d) Move check to main.go
  - [`9bece3383b17`](https://github.com/openshift/oadp-operator/commit/9bece3383b1744ac60ba21ffeae65c65bf5b3d94) Pin CLI download fallback image and clarify WATCH_NAMESPACE skip
  - [`73790ee10c77`](https://github.com/openshift/oadp-operator/commit/73790ee10c77d9591d786a24eea18fa8ea1fe831) Merge pull request #2239 from NicholasYancey/backport-cli-download-1.5
  - [`b49db9377e4c`](https://github.com/openshift/oadp-operator/commit/b49db9377e4c1b95092e38aaa695b38083aaab69) Add e2e backup and restore test suite for oadp-cli (#1835)
  - [`4ba971b3c0d3`](https://github.com/openshift/oadp-operator/commit/4ba971b3c0d348641d2be32d1ec1c5682b9f7c34) ci change to avoid interactive prompt (#1899)
  - [`27dff105689d`](https://github.com/openshift/oadp-operator/commit/27dff105689d8133138245c8a8e3dc2cffc1c796) Add timeout and retry to CLI log/describe commands in e2e tests (#2049)
  - [`b19bf509b7a2`](https://github.com/openshift/oadp-operator/commit/b19bf509b7a2cd56dafcfc8625755f3389bf3f11) Backport CLI e2e tests to oadp-1.5
  - [`9e969743b7fc`](https://github.com/openshift/oadp-operator/commit/9e969743b7fc25962ea4ed6a86bdaea42c633aff) Fix CLI E2E tests missing ReadyToStart backup/restore phase (#2129)
  - [`c3492ee7d192`](https://github.com/openshift/oadp-operator/commit/c3492ee7d192186ac900424d81d26991e71c5882) Use string literals for Queued/ReadyToStart backup phases on 1.5
  - [`1e40492e27c9`](https://github.com/openshift/oadp-operator/commit/1e40492e27c9a7d5963cc08c270f143581bd8965) Merge pull request #2240 from NicholasYancey/backport-cli-e2e-1.5
  - [`1682f29d6394`](https://github.com/openshift/oadp-operator/commit/1682f29d63949832ec7790f7e29937970cc63d58) inspiration #2007
  - [`e86dabb4a488`](https://github.com/openshift/oadp-operator/commit/e86dabb4a488397a1847beae16259d05701956f4) Merge pull request #2243 from weshayutin/nuke_must_gather15
  - [`987418899edb`](https://github.com/openshift/oadp-operator/commit/987418899edbf21a62019d65fef23226e4ea9d0e) Add oadp-cli-binaries-rhel9 to image refs for oadp-1.5
  - [`65713a140e2a`](https://github.com/openshift/oadp-operator/commit/65713a140e2a25495a291ce999c818fd3638e860) update oadp builds to oadp-1.5.8
  - [`ba750a922c3d`](https://github.com/openshift/oadp-operator/commit/ba750a922c3dce0cc19043af43b129ec0b349e8e) Merge pull request #2247 from NicholasYancey/oadp-1.5-cli-binaries-image-ref
  - [`f45845573285`](https://github.com/openshift/oadp-operator/commit/f45845573285c02dfd217c8243b5d29efb394b63) Merge pull request #2248 from openshift/wesoadp158
  - [`dc51fe3e99c1`](https://github.com/openshift/oadp-operator/commit/dc51fe3e99c1ea903e789b5f1df19729a449d3c3) Add joeavaikath to OWNERS
  - [`aaebc43eb134`](https://github.com/openshift/oadp-operator/commit/aaebc43eb134393338194f52b80bad1d207fa977) Merge pull request #2270 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`181c14d72fe9`](https://github.com/openshift/oadp-operator/commit/181c14d72fe99c57c89f1c25a6842129e4caab29) UPSTREAM: <drop>: Updating go modules (#2116)
  - [`20cb317cb4d8`](https://github.com/openshift/oadp-operator/commit/20cb317cb4d814bac5a954c2a7c103f0c7c1f6bb) UPSTREAM: <drop>: Updating go modules
  - [`8b31db9e5f3f`](https://github.com/openshift/oadp-operator/commit/8b31db9e5f3ffb3802a767f6e2f775311a27d432) Merge pull request #2278 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`f0e0b45e0bd6`](https://github.com/openshift/oadp-operator/commit/f0e0b45e0bd684d882e7ae4e9b1b50a3db729ad1) Fix CVE-2026-34986
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
  - [`179fac9be8ea`](https://github.com/openshift/oadp-operator/commit/179fac9be8ea2c1e81cc70454f8609a6d2650dfd) reconciling the ServiceAccount
  - [`527bcea7e93e`](https://github.com/openshift/oadp-operator/commit/527bcea7e93e060f8e01eac7c8a697ba960d15a6) Merge pull request #2321 from NicholasYancey/backport-service-account-reconcile-1.5
  - [`c2110c0a570e`](https://github.com/openshift/oadp-operator/commit/c2110c0a570e2725fbf7c096f5d66919a8b86d53) added service probe
  - [`a9247ea8a7e0`](https://github.com/openshift/oadp-operator/commit/a9247ea8a7e0e8b44c4ffa31486ead586e8ba863) Merge pull request #2324 from NicholasYancey/add-startup-probe-1.5-only
  - [`a1f9b91c2893`](https://github.com/openshift/oadp-operator/commit/a1f9b91c2893f0b6a1c1b7b783f83d0c49bab853) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`e7c6c28e9c3c`](https://github.com/openshift/oadp-operator/commit/e7c6c28e9c3c361827ca4c74408d33256077f60c) UPSTREAM: <drop>: Updating go modules
  - [`7aea11616f11`](https://github.com/openshift/oadp-operator/commit/7aea11616f11303f71869db5bda7579a8d9f00e8) Remove inactive users from OWNERS
  - [`72c9bde133db`](https://github.com/openshift/oadp-operator/commit/72c9bde133dbf93d0f9cbdaa7438a6675428d77e) Merge pull request #2330 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`17e49cdb5cce`](https://github.com/openshift/oadp-operator/commit/17e49cdb5ccebb7972150fc39f9f848343b667fa) Merge pull request #2341 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
  - [`6c2d0725c858`](https://github.com/openshift/oadp-operator/commit/6c2d0725c858ab8a1b48feaa9d3c409316d4a4ec) Merge pull request #2329 from openshift-cherrypick-robot/cherry-pick-2313-to-oadp-1.5
  - [`b203a3bbcee9`](https://github.com/openshift/oadp-operator/commit/b203a3bbcee9da7af279d5f31e237945e2f192a0) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`67c6be5520b8`](https://github.com/openshift/oadp-operator/commit/67c6be5520b8574b653c579e55972a5ece7d54bd) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`9085aa3b2267`](https://github.com/openshift/oadp-operator/commit/9085aa3b2267c8429c21e6e77aace991b15ef9f6) add additive extraArgs for Velero server and node-agent (#2209)
  - [`a054e6215c07`](https://github.com/openshift/oadp-operator/commit/a054e6215c07e2c39338d81970ffeb69a562fb24) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`f10cc3555728`](https://github.com/openshift/oadp-operator/commit/f10cc35557286f93f27b715b1207607cab362a04) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`9f1d11fecb39`](https://github.com/openshift/oadp-operator/commit/9f1d11fecb39c2cf2a88d78e1a11b2b8e1bb6b78) Merge pull request #2363 from openshift-cherrypick-robot/cherry-pick-2230-to-oadp-1.5
  - [`b6e2a35fedb1`](https://github.com/openshift/oadp-operator/commit/b6e2a35fedb1203c5de5be53721a45f072028741) Merge pull request #2357 from redhat-chai-bot/cherry-pick-2353-oadp-1.5
  - [`6138d9b5f589`](https://github.com/openshift/oadp-operator/commit/6138d9b5f589060dda6c08fa2ebcb682bc4f6837) Merge pull request #2295 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`980b912ca86d`](https://github.com/openshift/oadp-operator/commit/980b912ca86d21fd7cf7fc4e87904b42078a414e) UPSTREAM: <drop>: Updating go modules
  - [`4be7d5970a4d`](https://github.com/openshift/oadp-operator/commit/4be7d5970a4d76f3c4f33e28ef3a7294d8779212) Merge pull request #2355 from oadp-rebasebot/rebase-bot-oadp-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `04e8f00c613a` → `7c457d695c37`
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`8acbc327962b`](https://github.com/openshift/velero/commit/8acbc327962baae335466b1bb8396e1b87b21df9) Updated kopia dep to pull in tempdir fix
  - [`afb201fb788d`](https://github.com/openshift/velero/commit/afb201fb788d994214183f0bd06d2a4db4ac3c48) Merge pull request #555 from sseago/oadp-1.5-tempdir
  - [`8460055b1b9f`](https://github.com/openshift/velero/commit/8460055b1b9f4336b9fa0a75d611578ec8303a60) Remove inactive users from OWNERS
  - [`7c457d695c37`](https://github.com/openshift/velero/commit/7c457d695c372a8e33c9741fdefbeb31921aa292) Merge pull request #561 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `d5a424bd6488` → `4be7d5970a4d`
  - [`2c10bb87dc47`](https://github.com/openshift/oadp-operator/commit/2c10bb87dc474e763539e86201bbdcbfe0a728ac) [oadp-1.5] OADP-6500: allow nonadmin.enabled.false (#1912)
  - [`7c035f49f104`](https://github.com/openshift/oadp-operator/commit/7c035f49f10420d258d6439350e389a9137f33c9) Use proper ConfigMap for the repository maintenance job (#1917)
  - [`98bf4f93a16f`](https://github.com/openshift/oadp-operator/commit/98bf4f93a16f101d430e8cb31c474933a7b2c439) Fix DPT Azure Authentication with Velero BSL Secret Format (#1920)
  - [`ef852c8f7a35`](https://github.com/openshift/oadp-operator/commit/ef852c8f7a355441c7f53355c0a77b4a50a60f19) [oadp-1.5] OADP-6235: Add CaCert support for DPT (#1919)
  - [`85bba0ab8855`](https://github.com/openshift/oadp-operator/commit/85bba0ab8855d3d660adebd69ad6c3b572127272) OADP-3307: Add Azure and GCP CloudStorage API provider implementations (#1918)
  - [`08a2db80133a`](https://github.com/openshift/oadp-operator/commit/08a2db80133a1ea7a72e0356fd8e4dbf3de26976) Add deprecation warning for PodAnnotations field (OADP-6454) (#1923)
  - [`9fb4c91f5e3b`](https://github.com/openshift/oadp-operator/commit/9fb4c91f5e3b34b5938a4c9aa6a2f8f85eb6a5ed) OADP-1.5: Makefile: ensure the various versions are very visible (#1929)
  - [`de85c5f807f9`](https://github.com/openshift/oadp-operator/commit/de85c5f807f97a86c632e09f119f42d34ec91294) Update CSV for 1.5.1 (#1935)
  - [`7eaf65fe5f01`](https://github.com/openshift/oadp-operator/commit/7eaf65fe5f016e49d26aa7d3bb45c97dcdeb033c) Red Hat Konflux purge oadp-bundle-oadp-1-5 (#1938)
  - [`1533b1491395`](https://github.com/openshift/oadp-operator/commit/1533b1491395ae14c96e448de8efb0138e9fe8d0) Red Hat Konflux purge oadp-operator-oadp-1-5 (#1939)
  - [`7df77b0fd5bd`](https://github.com/openshift/oadp-operator/commit/7df77b0fd5bd17ccc2f4d6628afca01e1c351fdc) oadp-1.5: Prepare for ART Konflux builds (#1940)
  - [`6195bd0b6c6d`](https://github.com/openshift/oadp-operator/commit/6195bd0b6c6de078f0b50b333ef9284edfe9393a) OADP-641: Add AWS_CA_BUNDLE support for custom CA certificates in BackupStorageLocations (#1943)
  - [`1d0b40b2ed49`](https://github.com/openshift/oadp-operator/commit/1d0b40b2ed49bae0dd34d3bf0d9c66505cf6d983) oadp-1.5: Update konflux.Dockerfile FROM (#1944)
  - [`e215e7e1c610`](https://github.com/openshift/oadp-operator/commit/e215e7e1c6101152c253711a260df71805f09d6f) [oadp-1.5] OADP-6652: Fix unnecessary secret updates and logging in STS flow (#1945)
  - [`ae03c8d64976`](https://github.com/openshift/oadp-operator/commit/ae03c8d649765f565c01b3e92ffe5c90aaabda42) [oadp-1.5] OADP-6653: CloudStorage exponential backoff by removing RequeueAfter (#1951)
  - [`003ce1977fb5`](https://github.com/openshift/oadp-operator/commit/003ce1977fb59733b11b04d5864441eee5f5a941) [oadp-1.5] OADP-6669: Use CloudStorage creationSecret and config as fallback for BSL (#1954)
  - [`f95bdd55eb4f`](https://github.com/openshift/oadp-operator/commit/f95bdd55eb4fd49652e538e2e046aa7838c8f5ee) IndexError: list index out of range (#1958)
  - [`7b9ba340fc1d`](https://github.com/openshift/oadp-operator/commit/7b9ba340fc1d5a8a6c70817fab885d1279fbfa8a) Konflux: Add art.yaml and image-references (#1955)
  - [`38ddb55068b1`](https://github.com/openshift/oadp-operator/commit/38ddb55068b1dc9aad14c13c5c697b730ca6876d) Konflux: 1.5: ART updates (#1962)
  - [`7f0ad66cd0ba`](https://github.com/openshift/oadp-operator/commit/7f0ad66cd0ba9f01cb47cccab1f5ee97be99d100) Bump 1.5.1 -> 1.5.2 (#1964)
  - [`dcead30c4543`](https://github.com/openshift/oadp-operator/commit/dcead30c4543f4fb63f0c27ae361ddc44600f6cf) oadp-1.5: OADP-6765: feat(bsl): concatenate all CA certificates from BSLs and include system defaults (#1969)
  - [`8a66aba00d09`](https://github.com/openshift/oadp-operator/commit/8a66aba00d09bd2f270a34fb81c1562bb26ca0e4) Add: operators.openshift.io/must-gather-image (#1965)
  - [`c1f59ebf9f4b`](https://github.com/openshift/oadp-operator/commit/c1f59ebf9f4b9236d7adeba46ce87cba1af614fa) Konflux: ART: Update currentCSV value (#1979)
  - [`b4b41ada473d`](https://github.com/openshift/oadp-operator/commit/b4b41ada473dc312ed56ee2d54a7c4fe291dec01) Konflux: ART: Add LABEL(s) (#1983)
  - [`a552796df527`](https://github.com/openshift/oadp-operator/commit/a552796df5276af86704543c736666dd9059af68) UPSTREAM: <drop>: Updating go modules (#1987)
  - [`cf4e9a5b880c`](https://github.com/openshift/oadp-operator/commit/cf4e9a5b880ccdf8567dda31e949c075df54ac11) UPSTREAM: <carry>: Disable Mongo tests (#2011)
  - [`d10639fd3bbb`](https://github.com/openshift/oadp-operator/commit/d10639fd3bbbb786c84f4ed301a74d4ce63cd1f8) e2e: mongo is back to play (#2014)
  - [`6ad97532f3c7`](https://github.com/openshift/oadp-operator/commit/6ad97532f3c764f181a29a61eab2dbcc7fd48d95) UPSTREAM: <drop>: Updating go modules (#2008)
  - [`4158e96c0569`](https://github.com/openshift/oadp-operator/commit/4158e96c056993cd3d8a4d997532b10f6e2bad57) Bump version from 1.5.3 to 1.5.4 (#2020)
  - [`0b75017e3e94`](https://github.com/openshift/oadp-operator/commit/0b75017e3e94b17a1dbb048f063a889825ff83f3) Fix S3 bucket region unit tests by adding mocking support (#2052) (#2071)
  - [`26be5d47f737`](https://github.com/openshift/oadp-operator/commit/26be5d47f7375ca8f64c29b627010a83426dd98d) golang lint ci v2 oadp 1.5 (#2070)
  - [`e185d8eea674`](https://github.com/openshift/oadp-operator/commit/e185d8eea67480d954a3ce414c4a3332c77ba950) Fix IBU delay on SNO by waiting for CRDs and disabling leader election (#2085)
  - [`4a891fa6b413`](https://github.com/openshift/oadp-operator/commit/4a891fa6b4137abd601f09f6f01ad36d04cb28c8) oadp-1.5.5 is the current 1.5 version (#2102)
  - [`5520b16ab3fc`](https://github.com/openshift/oadp-operator/commit/5520b16ab3fc9f75280c729125ff39b2a97b8ba8) Replace operator-sdk run bundle with catalog-based OLM deployment (#2106)
  - [`745e1b4bb8b9`](https://github.com/openshift/oadp-operator/commit/745e1b4bb8b95d4b26e15f39d66621e581114c5d) fix(controller): prevent NodeAgent restarts from ESO metadata updates
  - [`20528f2e079c`](https://github.com/openshift/oadp-operator/commit/20528f2e079c3472366d886f36b8159684279f5f) Merge pull request #2113 from openshift-cherrypick-robot/cherry-pick-1999-to-oadp-1.5
  - [`0418f9191f93`](https://github.com/openshift/oadp-operator/commit/0418f9191f937d7ee5a65f86e31c302918a2c9e6) OADP-7565,OADP-7570,OADP-7573: Bump Go toolchain to 1.25.8 and fix x/* CVEs
  - [`895deb96c347`](https://github.com/openshift/oadp-operator/commit/895deb96c34748425ce3148ed65d16584476819b) fix(e2e): ignore
  - [`a4c7de906528`](https://github.com/openshift/oadp-operator/commit/a4c7de906528b222a4727e05502ac3a4650e152b) Full flake text
  - [`bdb3608aa0bb`](https://github.com/openshift/oadp-operator/commit/bdb3608aa0bb943312caf1b4085a0f45f779ba0b) Merge pull request #2128 from Joeavaikath/hcp-skip-flake
  - [`d14775990520`](https://github.com/openshift/oadp-operator/commit/d14775990520295673d3c281d18379f4ecc50153) update oadp builds to oadp-1.5.6 (#2124)
  - [`d72d66344315`](https://github.com/openshift/oadp-operator/commit/d72d66344315282d590108ccf1bd8d764d013fec) Merge pull request #2121 from kaovilai/cve-fix-oadp-1.5
  - [`f7ca7902ccd6`](https://github.com/openshift/oadp-operator/commit/f7ca7902ccd6e4b884a7b81325803f4740400f6b) OADP-7882: add dpa config to disable early csi polling interval
  - [`b113603a86d5`](https://github.com/openshift/oadp-operator/commit/b113603a86d5a3f9f806d5c69198d6ac8a8a45ff) Merge pull request #2186 from openshift-cherrypick-robot/cherry-pick-2181-to-oadp-1.5
  - [`86016a4d2d1b`](https://github.com/openshift/oadp-operator/commit/86016a4d2d1b09b2edcedea5fc0f268dde5be1a4) update oadp builds to oadp-1.5.7
  - [`bf63156fc966`](https://github.com/openshift/oadp-operator/commit/bf63156fc966d01efc71adac183e2402ae144072) Merge pull request #2201 from weshayutin/wesoadp157
  - [`ec209d69e4f0`](https://github.com/openshift/oadp-operator/commit/ec209d69e4f0a58279ba0e5ebc43db4df47f5abe) OADP-7017: fix DPA error when podConfig has no nodeSelector with loadAffinity (#2164)
  - [`fbd48a3d9270`](https://github.com/openshift/oadp-operator/commit/fbd48a3d927061ec788918ed474e37b7efbb4abf) disable early frequent polling by default
  - [`af1022d8214c`](https://github.com/openshift/oadp-operator/commit/af1022d8214c8db2dc85d371a41089ceab9227ba) disable early frequent polling by default
  - [`74dc6405ede5`](https://github.com/openshift/oadp-operator/commit/74dc6405ede5d351e7fd556d628fcd7fb25e10c1) Merge pull request #2220 from openshift-cherrypick-robot/cherry-pick-2213-to-oadp-1.5
  - [`f1543b44c69c`](https://github.com/openshift/oadp-operator/commit/f1543b44c69cfd6ec6a56c8c0e434e8cd0d7a349) Merge pull request #2223 from openshift-cherrypick-robot/cherry-pick-2219-to-oadp-1.5
  - [`65f7b6741f3b`](https://github.com/openshift/oadp-operator/commit/65f7b6741f3ba271c4475b44defa775b6a801f72) Update hypershift image ref
  - [`583af1785e61`](https://github.com/openshift/oadp-operator/commit/583af1785e61d1e983af80cba73103847158f7a2) 1.5
  - [`f9b1144e24c4`](https://github.com/openshift/oadp-operator/commit/f9b1144e24c4707577cdf112f9ee72744d243ccb) Update references in all places
  - [`1c106642ae3b`](https://github.com/openshift/oadp-operator/commit/1c106642ae3be0de976efcf5acfceb49a86e90bb) Merge pull request #2237 from Joeavaikath/update-hypershift-ref
  - [`0a9a9e314e9e`](https://github.com/openshift/oadp-operator/commit/0a9a9e314e9e354217127a5d6dcae981b4984cb8) Add ConsoleCLIDownload for oadp-cli (#1997)
  - [`0a54ec8623b4`](https://github.com/openshift/oadp-operator/commit/0a54ec8623b45645f273121fc03490877707fa02) OADP-7868: Skip CLI/VMDP download setup when Console CRD is absent
  - [`368c878ed3ef`](https://github.com/openshift/oadp-operator/commit/368c878ed3ef7e2efaf515be7a6611ec5855f13d) Move check to main.go
  - [`9bece3383b17`](https://github.com/openshift/oadp-operator/commit/9bece3383b1744ac60ba21ffeae65c65bf5b3d94) Pin CLI download fallback image and clarify WATCH_NAMESPACE skip
  - [`73790ee10c77`](https://github.com/openshift/oadp-operator/commit/73790ee10c77d9591d786a24eea18fa8ea1fe831) Merge pull request #2239 from NicholasYancey/backport-cli-download-1.5
  - [`b49db9377e4c`](https://github.com/openshift/oadp-operator/commit/b49db9377e4c1b95092e38aaa695b38083aaab69) Add e2e backup and restore test suite for oadp-cli (#1835)
  - [`4ba971b3c0d3`](https://github.com/openshift/oadp-operator/commit/4ba971b3c0d348641d2be32d1ec1c5682b9f7c34) ci change to avoid interactive prompt (#1899)
  - [`27dff105689d`](https://github.com/openshift/oadp-operator/commit/27dff105689d8133138245c8a8e3dc2cffc1c796) Add timeout and retry to CLI log/describe commands in e2e tests (#2049)
  - [`b19bf509b7a2`](https://github.com/openshift/oadp-operator/commit/b19bf509b7a2cd56dafcfc8625755f3389bf3f11) Backport CLI e2e tests to oadp-1.5
  - [`9e969743b7fc`](https://github.com/openshift/oadp-operator/commit/9e969743b7fc25962ea4ed6a86bdaea42c633aff) Fix CLI E2E tests missing ReadyToStart backup/restore phase (#2129)
  - [`c3492ee7d192`](https://github.com/openshift/oadp-operator/commit/c3492ee7d192186ac900424d81d26991e71c5882) Use string literals for Queued/ReadyToStart backup phases on 1.5
  - [`1e40492e27c9`](https://github.com/openshift/oadp-operator/commit/1e40492e27c9a7d5963cc08c270f143581bd8965) Merge pull request #2240 from NicholasYancey/backport-cli-e2e-1.5
  - [`1682f29d6394`](https://github.com/openshift/oadp-operator/commit/1682f29d63949832ec7790f7e29937970cc63d58) inspiration #2007
  - [`e86dabb4a488`](https://github.com/openshift/oadp-operator/commit/e86dabb4a488397a1847beae16259d05701956f4) Merge pull request #2243 from weshayutin/nuke_must_gather15
  - [`987418899edb`](https://github.com/openshift/oadp-operator/commit/987418899edbf21a62019d65fef23226e4ea9d0e) Add oadp-cli-binaries-rhel9 to image refs for oadp-1.5
  - [`65713a140e2a`](https://github.com/openshift/oadp-operator/commit/65713a140e2a25495a291ce999c818fd3638e860) update oadp builds to oadp-1.5.8
  - [`ba750a922c3d`](https://github.com/openshift/oadp-operator/commit/ba750a922c3dce0cc19043af43b129ec0b349e8e) Merge pull request #2247 from NicholasYancey/oadp-1.5-cli-binaries-image-ref
  - [`f45845573285`](https://github.com/openshift/oadp-operator/commit/f45845573285c02dfd217c8243b5d29efb394b63) Merge pull request #2248 from openshift/wesoadp158
  - [`dc51fe3e99c1`](https://github.com/openshift/oadp-operator/commit/dc51fe3e99c1ea903e789b5f1df19729a449d3c3) Add joeavaikath to OWNERS
  - [`aaebc43eb134`](https://github.com/openshift/oadp-operator/commit/aaebc43eb134393338194f52b80bad1d207fa977) Merge pull request #2270 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`181c14d72fe9`](https://github.com/openshift/oadp-operator/commit/181c14d72fe99c57c89f1c25a6842129e4caab29) UPSTREAM: <drop>: Updating go modules (#2116)
  - [`20cb317cb4d8`](https://github.com/openshift/oadp-operator/commit/20cb317cb4d814bac5a954c2a7c103f0c7c1f6bb) UPSTREAM: <drop>: Updating go modules
  - [`8b31db9e5f3f`](https://github.com/openshift/oadp-operator/commit/8b31db9e5f3ffb3802a767f6e2f775311a27d432) Merge pull request #2278 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`f0e0b45e0bd6`](https://github.com/openshift/oadp-operator/commit/f0e0b45e0bd684d882e7ae4e9b1b50a3db729ad1) Fix CVE-2026-34986
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
  - [`179fac9be8ea`](https://github.com/openshift/oadp-operator/commit/179fac9be8ea2c1e81cc70454f8609a6d2650dfd) reconciling the ServiceAccount
  - [`527bcea7e93e`](https://github.com/openshift/oadp-operator/commit/527bcea7e93e060f8e01eac7c8a697ba960d15a6) Merge pull request #2321 from NicholasYancey/backport-service-account-reconcile-1.5
  - [`c2110c0a570e`](https://github.com/openshift/oadp-operator/commit/c2110c0a570e2725fbf7c096f5d66919a8b86d53) added service probe
  - [`a9247ea8a7e0`](https://github.com/openshift/oadp-operator/commit/a9247ea8a7e0e8b44c4ffa31486ead586e8ba863) Merge pull request #2324 from NicholasYancey/add-startup-probe-1.5-only
  - [`a1f9b91c2893`](https://github.com/openshift/oadp-operator/commit/a1f9b91c2893f0b6a1c1b7b783f83d0c49bab853) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`e7c6c28e9c3c`](https://github.com/openshift/oadp-operator/commit/e7c6c28e9c3c361827ca4c74408d33256077f60c) UPSTREAM: <drop>: Updating go modules
  - [`7aea11616f11`](https://github.com/openshift/oadp-operator/commit/7aea11616f11303f71869db5bda7579a8d9f00e8) Remove inactive users from OWNERS
  - [`72c9bde133db`](https://github.com/openshift/oadp-operator/commit/72c9bde133dbf93d0f9cbdaa7438a6675428d77e) Merge pull request #2330 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`17e49cdb5cce`](https://github.com/openshift/oadp-operator/commit/17e49cdb5ccebb7972150fc39f9f848343b667fa) Merge pull request #2341 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
  - [`6c2d0725c858`](https://github.com/openshift/oadp-operator/commit/6c2d0725c858ab8a1b48feaa9d3c409316d4a4ec) Merge pull request #2329 from openshift-cherrypick-robot/cherry-pick-2313-to-oadp-1.5
  - [`b203a3bbcee9`](https://github.com/openshift/oadp-operator/commit/b203a3bbcee9da7af279d5f31e237945e2f192a0) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`67c6be5520b8`](https://github.com/openshift/oadp-operator/commit/67c6be5520b8574b653c579e55972a5ece7d54bd) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`9085aa3b2267`](https://github.com/openshift/oadp-operator/commit/9085aa3b2267c8429c21e6e77aace991b15ef9f6) add additive extraArgs for Velero server and node-agent (#2209)
  - [`a054e6215c07`](https://github.com/openshift/oadp-operator/commit/a054e6215c07e2c39338d81970ffeb69a562fb24) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`f10cc3555728`](https://github.com/openshift/oadp-operator/commit/f10cc35557286f93f27b715b1207607cab362a04) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`9f1d11fecb39`](https://github.com/openshift/oadp-operator/commit/9f1d11fecb39c2cf2a88d78e1a11b2b8e1bb6b78) Merge pull request #2363 from openshift-cherrypick-robot/cherry-pick-2230-to-oadp-1.5
  - [`b6e2a35fedb1`](https://github.com/openshift/oadp-operator/commit/b6e2a35fedb1203c5de5be53721a45f072028741) Merge pull request #2357 from redhat-chai-bot/cherry-pick-2353-oadp-1.5
  - [`6138d9b5f589`](https://github.com/openshift/oadp-operator/commit/6138d9b5f589060dda6c08fa2ebcb682bc4f6837) Merge pull request #2295 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`980b912ca86d`](https://github.com/openshift/oadp-operator/commit/980b912ca86d21fd7cf7fc4e87904b42078a414e) UPSTREAM: <drop>: Updating go modules
  - [`4be7d5970a4d`](https://github.com/openshift/oadp-operator/commit/4be7d5970a4d76f3c4f33e28ef3a7294d8779212) Merge pull request #2355 from oadp-rebasebot/rebase-bot-oadp-1.5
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
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5) | [#162](https://github.com/openshift/oadp-must-gather/pull/162) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/6 | — | [2026-08-18](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5) | [#257](https://github.com/migtools/oadp-cli/pull/257) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-08-18](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `aad3132759e1` → `dccbd51f6a00`
  - [`6c71b05dc9e2`](https://github.com/migtools/oadp-non-admin/commit/6c71b05dc9e2b4e5efc401b7694ef10f413c6923) [oadp-1.5] Fix VolumeGroupSnapshotLabelKey test panic in TestValidateBackupSpecEnforcedFields
  - [`a06296ddf94f`](https://github.com/migtools/oadp-non-admin/commit/a06296ddf94fb329db5482a5c0618b6e967d5016) [oadp-1.5] Align velero dependency with oadp-operator oadp-1.5
  - [`073d737b4b14`](https://github.com/migtools/oadp-non-admin/commit/073d737b4b1426d3765f652a77c1f260e4b967dd) Fix golang-check CI failure from Go toolchain version mismatch
  - [`40f877bfb277`](https://github.com/migtools/oadp-non-admin/commit/40f877bfb2770b439f2a08a87612b2181910139c) Update setup-envtest to fix GCS 401 Unauthorized error
  - [`8c755c0d078c`](https://github.com/migtools/oadp-non-admin/commit/8c755c0d078c2d02d6dba3572cabb9ffd63718ee) Update velero replace directive to match oadp-operator oadp-1.5
  - [`107e645e8f2b`](https://github.com/migtools/oadp-non-admin/commit/107e645e8f2b8bd9ec91fc0ea5e8c35ab3094a1b) Remove restricted IncludedClusterScopedResources from wildcard exclusion test
  - [`8146c6f00857`](https://github.com/migtools/oadp-non-admin/commit/8146c6f008574d883a5a74eac2711859fe3c4562) Merge pull request #359 from Joeavaikath/fix-vgs-label-key-test
  - [`efcc6b3b02fe`](https://github.com/migtools/oadp-non-admin/commit/efcc6b3b02fe2504ebd283cb2a98369560ca4044) Remove inactive users from OWNERS
  - [`dccbd51f6a00`](https://github.com/migtools/oadp-non-admin/commit/dccbd51f6a00e0763c81a2137a9b096f739cf08c) Merge pull request #370 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `8b31db9e5f3f` → `4be7d5970a4d`
  - [`f0e0b45e0bd6`](https://github.com/openshift/oadp-operator/commit/f0e0b45e0bd684d882e7ae4e9b1b50a3db729ad1) Fix CVE-2026-34986
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
  - [`179fac9be8ea`](https://github.com/openshift/oadp-operator/commit/179fac9be8ea2c1e81cc70454f8609a6d2650dfd) reconciling the ServiceAccount
  - [`527bcea7e93e`](https://github.com/openshift/oadp-operator/commit/527bcea7e93e060f8e01eac7c8a697ba960d15a6) Merge pull request #2321 from NicholasYancey/backport-service-account-reconcile-1.5
  - [`c2110c0a570e`](https://github.com/openshift/oadp-operator/commit/c2110c0a570e2725fbf7c096f5d66919a8b86d53) added service probe
  - [`a9247ea8a7e0`](https://github.com/openshift/oadp-operator/commit/a9247ea8a7e0e8b44c4ffa31486ead586e8ba863) Merge pull request #2324 from NicholasYancey/add-startup-probe-1.5-only
  - [`a1f9b91c2893`](https://github.com/openshift/oadp-operator/commit/a1f9b91c2893f0b6a1c1b7b783f83d0c49bab853) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`e7c6c28e9c3c`](https://github.com/openshift/oadp-operator/commit/e7c6c28e9c3c361827ca4c74408d33256077f60c) UPSTREAM: <drop>: Updating go modules
  - [`7aea11616f11`](https://github.com/openshift/oadp-operator/commit/7aea11616f11303f71869db5bda7579a8d9f00e8) Remove inactive users from OWNERS
  - [`72c9bde133db`](https://github.com/openshift/oadp-operator/commit/72c9bde133dbf93d0f9cbdaa7438a6675428d77e) Merge pull request #2330 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`17e49cdb5cce`](https://github.com/openshift/oadp-operator/commit/17e49cdb5ccebb7972150fc39f9f848343b667fa) Merge pull request #2341 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
  - [`6c2d0725c858`](https://github.com/openshift/oadp-operator/commit/6c2d0725c858ab8a1b48feaa9d3c409316d4a4ec) Merge pull request #2329 from openshift-cherrypick-robot/cherry-pick-2313-to-oadp-1.5
  - [`b203a3bbcee9`](https://github.com/openshift/oadp-operator/commit/b203a3bbcee9da7af279d5f31e237945e2f192a0) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`67c6be5520b8`](https://github.com/openshift/oadp-operator/commit/67c6be5520b8574b653c579e55972a5ece7d54bd) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`9085aa3b2267`](https://github.com/openshift/oadp-operator/commit/9085aa3b2267c8429c21e6e77aace991b15ef9f6) add additive extraArgs for Velero server and node-agent (#2209)
  - [`a054e6215c07`](https://github.com/openshift/oadp-operator/commit/a054e6215c07e2c39338d81970ffeb69a562fb24) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`f10cc3555728`](https://github.com/openshift/oadp-operator/commit/f10cc35557286f93f27b715b1207607cab362a04) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`9f1d11fecb39`](https://github.com/openshift/oadp-operator/commit/9f1d11fecb39c2cf2a88d78e1a11b2b8e1bb6b78) Merge pull request #2363 from openshift-cherrypick-robot/cherry-pick-2230-to-oadp-1.5
  - [`b6e2a35fedb1`](https://github.com/openshift/oadp-operator/commit/b6e2a35fedb1203c5de5be53721a45f072028741) Merge pull request #2357 from redhat-chai-bot/cherry-pick-2353-oadp-1.5
  - [`6138d9b5f589`](https://github.com/openshift/oadp-operator/commit/6138d9b5f589060dda6c08fa2ebcb682bc4f6837) Merge pull request #2295 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`980b912ca86d`](https://github.com/openshift/oadp-operator/commit/980b912ca86d21fd7cf7fc4e87904b42078a414e) UPSTREAM: <drop>: Updating go modules
  - [`4be7d5970a4d`](https://github.com/openshift/oadp-operator/commit/4be7d5970a4d76f3c4f33e28ef3a7294d8779212) Merge pull request #2355 from oadp-rebasebot/rebase-bot-oadp-1.5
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
  - [`1936bbada264`](https://github.com/migtools/kopia/commit/1936bbada2646896a8203b1a048016ad0df6c83e) fix cve's for 1.5.8
  - [`0b8e2ce6467d`](https://github.com/migtools/kopia/commit/0b8e2ce6467d41fbb48cb7510769038f5d7523bf) screw ur checks
  - [`a89770bdd70e`](https://github.com/migtools/kopia/commit/a89770bdd70e4b8070a54b7f9ebd56e6fc313990) Merge pull request #25 from migtools/oadp158cve
  - [`2cea3fc27241`](https://github.com/migtools/kopia/commit/2cea3fc2724170eb808b4292c5e6c3b4f757c901) fix(general): `tempfile.Create` on Linux (x64/arm64) (#4504)
  - [`37718798c4a1`](https://github.com/migtools/kopia/commit/37718798c4a1ba4d2e7c8a37f558e4ceae0e3f6b) Merge pull request #44 from sseago/tmpdir-1.5
  - [`20b9b159e9bf`](https://github.com/migtools/kopia/commit/20b9b159e9bfaa514c84d77cbe581b5639d404ae) Remove inactive users from OWNERS
  - [`6a146e0425c7`](https://github.com/migtools/kopia/commit/6a146e0425c7a571470069bda21f692c82fa5959) Merge pull request #46 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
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

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `aad3132759e1` → `dccbd51f6a00`
  - [`6c71b05dc9e2`](https://github.com/migtools/oadp-non-admin/commit/6c71b05dc9e2b4e5efc401b7694ef10f413c6923) [oadp-1.5] Fix VolumeGroupSnapshotLabelKey test panic in TestValidateBackupSpecEnforcedFields
  - [`a06296ddf94f`](https://github.com/migtools/oadp-non-admin/commit/a06296ddf94fb329db5482a5c0618b6e967d5016) [oadp-1.5] Align velero dependency with oadp-operator oadp-1.5
  - [`073d737b4b14`](https://github.com/migtools/oadp-non-admin/commit/073d737b4b1426d3765f652a77c1f260e4b967dd) Fix golang-check CI failure from Go toolchain version mismatch
  - [`40f877bfb277`](https://github.com/migtools/oadp-non-admin/commit/40f877bfb2770b439f2a08a87612b2181910139c) Update setup-envtest to fix GCS 401 Unauthorized error
  - [`8c755c0d078c`](https://github.com/migtools/oadp-non-admin/commit/8c755c0d078c2d02d6dba3572cabb9ffd63718ee) Update velero replace directive to match oadp-operator oadp-1.5
  - [`107e645e8f2b`](https://github.com/migtools/oadp-non-admin/commit/107e645e8f2b8bd9ec91fc0ea5e8c35ab3094a1b) Remove restricted IncludedClusterScopedResources from wildcard exclusion test
  - [`8146c6f00857`](https://github.com/migtools/oadp-non-admin/commit/8146c6f008574d883a5a74eac2711859fe3c4562) Merge pull request #359 from Joeavaikath/fix-vgs-label-key-test
  - [`efcc6b3b02fe`](https://github.com/migtools/oadp-non-admin/commit/efcc6b3b02fe2504ebd283cb2a98369560ca4044) Remove inactive users from OWNERS
  - [`dccbd51f6a00`](https://github.com/migtools/oadp-non-admin/commit/dccbd51f6a00e0763c81a2137a9b096f739cf08c) Merge pull request #370 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `8b31db9e5f3f` → `4be7d5970a4d`
  - [`f0e0b45e0bd6`](https://github.com/openshift/oadp-operator/commit/f0e0b45e0bd684d882e7ae4e9b1b50a3db729ad1) Fix CVE-2026-34986
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
  - [`179fac9be8ea`](https://github.com/openshift/oadp-operator/commit/179fac9be8ea2c1e81cc70454f8609a6d2650dfd) reconciling the ServiceAccount
  - [`527bcea7e93e`](https://github.com/openshift/oadp-operator/commit/527bcea7e93e060f8e01eac7c8a697ba960d15a6) Merge pull request #2321 from NicholasYancey/backport-service-account-reconcile-1.5
  - [`c2110c0a570e`](https://github.com/openshift/oadp-operator/commit/c2110c0a570e2725fbf7c096f5d66919a8b86d53) added service probe
  - [`a9247ea8a7e0`](https://github.com/openshift/oadp-operator/commit/a9247ea8a7e0e8b44c4ffa31486ead586e8ba863) Merge pull request #2324 from NicholasYancey/add-startup-probe-1.5-only
  - [`a1f9b91c2893`](https://github.com/openshift/oadp-operator/commit/a1f9b91c2893f0b6a1c1b7b783f83d0c49bab853) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`e7c6c28e9c3c`](https://github.com/openshift/oadp-operator/commit/e7c6c28e9c3c361827ca4c74408d33256077f60c) UPSTREAM: <drop>: Updating go modules
  - [`7aea11616f11`](https://github.com/openshift/oadp-operator/commit/7aea11616f11303f71869db5bda7579a8d9f00e8) Remove inactive users from OWNERS
  - [`72c9bde133db`](https://github.com/openshift/oadp-operator/commit/72c9bde133dbf93d0f9cbdaa7438a6675428d77e) Merge pull request #2330 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`17e49cdb5cce`](https://github.com/openshift/oadp-operator/commit/17e49cdb5ccebb7972150fc39f9f848343b667fa) Merge pull request #2341 from redhat-chai-bot/remove-inactive-owners-oadp-1.5
  - [`6c2d0725c858`](https://github.com/openshift/oadp-operator/commit/6c2d0725c858ab8a1b48feaa9d3c409316d4a4ec) Merge pull request #2329 from openshift-cherrypick-robot/cherry-pick-2313-to-oadp-1.5
  - [`b203a3bbcee9`](https://github.com/openshift/oadp-operator/commit/b203a3bbcee9da7af279d5f31e237945e2f192a0) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`67c6be5520b8`](https://github.com/openshift/oadp-operator/commit/67c6be5520b8574b653c579e55972a5ece7d54bd) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`9085aa3b2267`](https://github.com/openshift/oadp-operator/commit/9085aa3b2267c8429c21e6e77aace991b15ef9f6) add additive extraArgs for Velero server and node-agent (#2209)
  - [`a054e6215c07`](https://github.com/openshift/oadp-operator/commit/a054e6215c07e2c39338d81970ffeb69a562fb24) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`f10cc3555728`](https://github.com/openshift/oadp-operator/commit/f10cc35557286f93f27b715b1207607cab362a04) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`9f1d11fecb39`](https://github.com/openshift/oadp-operator/commit/9f1d11fecb39c2cf2a88d78e1a11b2b8e1bb6b78) Merge pull request #2363 from openshift-cherrypick-robot/cherry-pick-2230-to-oadp-1.5
  - [`b6e2a35fedb1`](https://github.com/openshift/oadp-operator/commit/b6e2a35fedb1203c5de5be53721a45f072028741) Merge pull request #2357 from redhat-chai-bot/cherry-pick-2353-oadp-1.5
  - [`6138d9b5f589`](https://github.com/openshift/oadp-operator/commit/6138d9b5f589060dda6c08fa2ebcb682bc4f6837) Merge pull request #2295 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
  - [`980b912ca86d`](https://github.com/openshift/oadp-operator/commit/980b912ca86d21fd7cf7fc4e87904b42078a414e) UPSTREAM: <drop>: Updating go modules
  - [`4be7d5970a4d`](https://github.com/openshift/oadp-operator/commit/4be7d5970a4d76f3c4f33e28ef3a7294d8779212) Merge pull request #2355 from oadp-rebasebot/rebase-bot-oadp-1.5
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
  - [`1936bbada264`](https://github.com/migtools/kopia/commit/1936bbada2646896a8203b1a048016ad0df6c83e) fix cve's for 1.5.8
  - [`0b8e2ce6467d`](https://github.com/migtools/kopia/commit/0b8e2ce6467d41fbb48cb7510769038f5d7523bf) screw ur checks
  - [`a89770bdd70e`](https://github.com/migtools/kopia/commit/a89770bdd70e4b8070a54b7f9ebd56e6fc313990) Merge pull request #25 from migtools/oadp158cve
  - [`2cea3fc27241`](https://github.com/migtools/kopia/commit/2cea3fc2724170eb808b4292c5e6c3b4f757c901) fix(general): `tempfile.Create` on Linux (x64/arm64) (#4504)
  - [`37718798c4a1`](https://github.com/migtools/kopia/commit/37718798c4a1ba4d2e7c8a37f558e4ceae0e3f6b) Merge pull request #44 from sseago/tmpdir-1.5
  - [`20b9b159e9bf`](https://github.com/migtools/kopia/commit/20b9b159e9bfaa514c84d77cbe581b5639d404ae) Remove inactive users from OWNERS
  - [`6a146e0425c7`](https://github.com/migtools/kopia/commit/6a146e0425c7a571470069bda21f692c82fa5959) Merge pull request #46 from redhat-chai-bot/remove-inactive-owners-oadp-1.5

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
