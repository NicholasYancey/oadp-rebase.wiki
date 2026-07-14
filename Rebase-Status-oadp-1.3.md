# OADP Rebase Status: oadp-1.3

_Generated 2026-07-14 23:49 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**7/9 repos ready (77%)** | 3 errors

### :white_check_mark: Velero Tag Alignment

All 7 repos pinned at or after `v1.12.4` (`7d8417b2c587`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.13.0-velero.1](https://github.com/project-velero/kopia/tree/v0.13.0-velero.1) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/migtools/kopia/blob/oadp-1.3/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.4](https://github.com/velero-io/velero/tree/v1.12.4) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-07-14](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.3/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.3` (2026-07-14)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.3` (2026-07-14)

## :construction: Wave 3 — Plugins and Operator (4/5)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.6.2](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.6.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/go.mod) | ❌ | 2/2 | ✅ | ❌ | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-07-14](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-operator/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | ✅ | [2026-07-14](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | ✅ | [2026-07-14](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-07-14](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :package: [kubevirt-velero-plugin](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags): missing `:oadp-1.3`
- :x: no ci-operator config for branch oadp-1.3 in openshift/release
- :x: no images found with tag oadp-1.3 on quay.io; push upstream images

## :white_check_mark: Wave 4 — Downstream Controllers (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | — | [2026-07-14](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |

## :construction: Wave 5 — Final Dependents (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3) | [#147](https://github.com/openshift/oadp-must-gather/pull/147) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 5/6 | — | [2026-07-14](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.3): `059bc655127a` → `5000c2e2a196`
  - [`96063c2c8cb8`](https://github.com/openshift/oadp-operator/commit/96063c2c8cb8f1f650135018b5cbdd970893cf22) Added image ref for oadp-1.3
  - [`ba73c61a57ca`](https://github.com/openshift/oadp-operator/commit/ba73c61a57cae6b4cdd045e3db8abe7063eb86db) Merge pull request #2296 from NicholasYancey/image-ref-oadp-1.3
  - [`d7e87816cef7`](https://github.com/openshift/oadp-operator/commit/d7e87816cef73bee630c886f66843da0d6c737ad) Backport cli download controller to oadp-1.3
  - [`1e630af8589e`](https://github.com/openshift/oadp-operator/commit/1e630af8589eb35cf552c47974f8872b86495eff) Add consoleclidownloads kubebuilder RBAC marker to dpa_controller.go
  - [`5a10b977be5a`](https://github.com/openshift/oadp-operator/commit/5a10b977be5ad19ca9089de976920a93f62099a7) UPSTREAM: <drop>: Updating go modules (#2298)
  - [`0a6d8198d8dd`](https://github.com/openshift/oadp-operator/commit/0a6d8198d8ddb20a50b361631c8f3c61d1a19dfe) Merge pull request #2299 from NicholasYancey/backport-cli-download-1.3
  - [`5000c2e2a196`](https://github.com/openshift/oadp-operator/commit/5000c2e2a196a6702629e161ae36411323682b92) Backport cli e2e 1.3 (#2300)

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
