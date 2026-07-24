# OADP Rebase Status: oadp-1.6

_Generated 2026-07-24 20:16 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**3/18 repos ready (16%)** | 15 errors

### :white_check_mark: Velero Tag Alignment

All 14 repos pinned at or after `v1.18.2-rc.2` (`c253c7fe37d7`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.17](https://github.com/filebrowser/filebrowser/tree/v2.63.17) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-07-24](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-07-24](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | [#551](https://github.com/openshift/velero/pull/551) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | ✅ | [2026-07-24](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

**velero**
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.6): `6accd09859c7` → `990719ca53f4`
  - [`7e67ef3dc8e9`](https://github.com/openshift/restic/commit/7e67ef3dc8e92ae0f53e29ae9e1437966307b9c8) Fix CVE-2025-65637: github.com/sirupsen/logrus@v1.9.3
  - [`990719ca53f4`](https://github.com/openshift/restic/commit/990719ca53f488209d7fe834ad1c3e35ee7d4126) Merge pull request #62 from oadp-rebasebot/cve-fix/oadp-1.6/20260713-1

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-07-24](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-07-24](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-07-24](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-07-24](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-07-24](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-07-24](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-07-24](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-07-24](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-07-24](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-07-24](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-07-24](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → `44ea2ee1bcc9`
  - [`7f8b0d7c56ee`](https://github.com/openshift/oadp-operator/commit/7f8b0d7c56ee38537157a0b79985e2db380fcdc2) fix(gcp): use errors.Is/As for GCS bucket not-found checks
  - [`368a16c5bdce`](https://github.com/openshift/oadp-operator/commit/368a16c5bdce1e42caa35a4bc68904c08d2b43f6) add readiness probes to CLI and VMDP
  - [`e4c7155f5fef`](https://github.com/openshift/oadp-operator/commit/e4c7155f5fef9dfd80804228b0565771dd1159be) Add pods/log RBAC for kubevirt datamover controller
  - [`7957ae93b1bc`](https://github.com/openshift/oadp-operator/commit/7957ae93b1bceb4cd27172923e5c8d3759f3c78c) Merge pull request #2307 from openshift-cherrypick-robot/cherry-pick-2306-to-oadp-1.6
  - [`ca1b83e8a788`](https://github.com/openshift/oadp-operator/commit/ca1b83e8a7886d9837935dd2d1b03d42916c01a5) Merge pull request #2308 from openshift-cherrypick-robot/cherry-pick-2297-to-oadp-1.6
  - [`38eeab7c38d2`](https://github.com/openshift/oadp-operator/commit/38eeab7c38d24bc6ce4169ea1cee6d72f933f653) Merge pull request #2256 from openshift-cherrypick-robot/cherry-pick-2233-to-oadp-1.6
  - [`f4211ec5ffea`](https://github.com/openshift/oadp-operator/commit/f4211ec5ffea0eba46c7a918aa7936b9e6e3b918) added service account to dev branch
  - [`667173a91807`](https://github.com/openshift/oadp-operator/commit/667173a91807fc0b7f63f817a74e1a7f86d41b85) AutomountServiceAccountToken independently of ServiceAccountName
  - [`21ca652b3ae5`](https://github.com/openshift/oadp-operator/commit/21ca652b3ae576f326aff9b3a3a9cfb71d664d99) Reconciled the ServiceAccount object
  - [`4c768e7b5e8e`](https://github.com/openshift/oadp-operator/commit/4c768e7b5e8ed09f137a0a9d87c7cf8360bb73d5) CodeRabbit feedback implemented
  - [`44ea2ee1bcc9`](https://github.com/openshift/oadp-operator/commit/44ea2ee1bcc94c6c6618b6ec0e81460c2a80b813) Merge pull request #2320 from openshift-cherrypick-robot/cherry-pick-2318-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-07-24)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-07-24)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-07-24)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/6 | — | [2026-07-24](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 2/4 | — | [2026-07-24](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | — | [2026-07-24](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → `44ea2ee1bcc9`
  - [`7f8b0d7c56ee`](https://github.com/openshift/oadp-operator/commit/7f8b0d7c56ee38537157a0b79985e2db380fcdc2) fix(gcp): use errors.Is/As for GCS bucket not-found checks
  - [`368a16c5bdce`](https://github.com/openshift/oadp-operator/commit/368a16c5bdce1e42caa35a4bc68904c08d2b43f6) add readiness probes to CLI and VMDP
  - [`e4c7155f5fef`](https://github.com/openshift/oadp-operator/commit/e4c7155f5fef9dfd80804228b0565771dd1159be) Add pods/log RBAC for kubevirt datamover controller
  - [`7957ae93b1bc`](https://github.com/openshift/oadp-operator/commit/7957ae93b1bceb4cd27172923e5c8d3759f3c78c) Merge pull request #2307 from openshift-cherrypick-robot/cherry-pick-2306-to-oadp-1.6
  - [`ca1b83e8a788`](https://github.com/openshift/oadp-operator/commit/ca1b83e8a7886d9837935dd2d1b03d42916c01a5) Merge pull request #2308 from openshift-cherrypick-robot/cherry-pick-2297-to-oadp-1.6
  - [`38eeab7c38d2`](https://github.com/openshift/oadp-operator/commit/38eeab7c38d24bc6ce4169ea1cee6d72f933f653) Merge pull request #2256 from openshift-cherrypick-robot/cherry-pick-2233-to-oadp-1.6
  - [`f4211ec5ffea`](https://github.com/openshift/oadp-operator/commit/f4211ec5ffea0eba46c7a918aa7936b9e6e3b918) added service account to dev branch
  - [`667173a91807`](https://github.com/openshift/oadp-operator/commit/667173a91807fc0b7f63f817a74e1a7f86d41b85) AutomountServiceAccountToken independently of ServiceAccountName
  - [`21ca652b3ae5`](https://github.com/openshift/oadp-operator/commit/21ca652b3ae576f326aff9b3a3a9cfb71d664d99) Reconciled the ServiceAccount object
  - [`4c768e7b5e8e`](https://github.com/openshift/oadp-operator/commit/4c768e7b5e8ed09f137a0a9d87c7cf8360bb73d5) CodeRabbit feedback implemented
  - [`44ea2ee1bcc9`](https://github.com/openshift/oadp-operator/commit/44ea2ee1bcc94c6c6618b6ec0e81460c2a80b813) Merge pull request #2320 from openshift-cherrypick-robot/cherry-pick-2318-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → `44ea2ee1bcc9`
  - [`7f8b0d7c56ee`](https://github.com/openshift/oadp-operator/commit/7f8b0d7c56ee38537157a0b79985e2db380fcdc2) fix(gcp): use errors.Is/As for GCS bucket not-found checks
  - [`368a16c5bdce`](https://github.com/openshift/oadp-operator/commit/368a16c5bdce1e42caa35a4bc68904c08d2b43f6) add readiness probes to CLI and VMDP
  - [`e4c7155f5fef`](https://github.com/openshift/oadp-operator/commit/e4c7155f5fef9dfd80804228b0565771dd1159be) Add pods/log RBAC for kubevirt datamover controller
  - [`7957ae93b1bc`](https://github.com/openshift/oadp-operator/commit/7957ae93b1bceb4cd27172923e5c8d3759f3c78c) Merge pull request #2307 from openshift-cherrypick-robot/cherry-pick-2306-to-oadp-1.6
  - [`ca1b83e8a788`](https://github.com/openshift/oadp-operator/commit/ca1b83e8a7886d9837935dd2d1b03d42916c01a5) Merge pull request #2308 from openshift-cherrypick-robot/cherry-pick-2297-to-oadp-1.6
  - [`38eeab7c38d2`](https://github.com/openshift/oadp-operator/commit/38eeab7c38d24bc6ce4169ea1cee6d72f933f653) Merge pull request #2256 from openshift-cherrypick-robot/cherry-pick-2233-to-oadp-1.6
  - [`f4211ec5ffea`](https://github.com/openshift/oadp-operator/commit/f4211ec5ffea0eba46c7a918aa7936b9e6e3b918) added service account to dev branch
  - [`667173a91807`](https://github.com/openshift/oadp-operator/commit/667173a91807fc0b7f63f817a74e1a7f86d41b85) AutomountServiceAccountToken independently of ServiceAccountName
  - [`21ca652b3ae5`](https://github.com/openshift/oadp-operator/commit/21ca652b3ae576f326aff9b3a3a9cfb71d664d99) Reconciled the ServiceAccount object
  - [`4c768e7b5e8e`](https://github.com/openshift/oadp-operator/commit/4c768e7b5e8ed09f137a0a9d87c7cf8360bb73d5) CodeRabbit feedback implemented
  - [`44ea2ee1bcc9`](https://github.com/openshift/oadp-operator/commit/44ea2ee1bcc94c6c6618b6ec0e81460c2a80b813) Merge pull request #2320 from openshift-cherrypick-robot/cherry-pick-2318-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `0258f59b50f1` → `e59101fda7d7`
  - [`0d40e5011804`](https://github.com/migtools/kubevirt-datamover-controller/commit/0d40e501180423863b0fe9400af79690734d996b) Remove PR automation workflow
  - [`3e3e089f100b`](https://github.com/migtools/kubevirt-datamover-controller/commit/3e3e089f100be3ac73b870e20a392823d9082dae) Phase 0+1: DataDownload prerequisites and shared helper extraction
  - [`bdba8852061f`](https://github.com/migtools/kubevirt-datamover-controller/commit/bdba8852061f99f57fbf02736a42e9b438668035) fix: use ubi9 full image for qemu-img availability
  - [`06f3f108d9d9`](https://github.com/migtools/kubevirt-datamover-controller/commit/06f3f108d9d9f957e5b4dfcb763efe34a67208a0) fix: use centos stream 9 base for qemu-img
  - [`9306a8c3f675`](https://github.com/migtools/kubevirt-datamover-controller/commit/9306a8c3f6750af4b8d25d1064fda9c9aae3a207) docs: add reference for downstream UBI9 qemu-img availability
  - [`40bd10e0739b`](https://github.com/migtools/kubevirt-datamover-controller/commit/40bd10e0739b9c214aff85c7747cb8a3453c5516) fix: use centos stream9-minimal for smaller image
  - [`3b75ecf8676f`](https://github.com/migtools/kubevirt-datamover-controller/commit/3b75ecf8676f07809a8432bf251650e5fcc16f4e) fix: align import ordering and pod type constant vocabulary
  - [`28a34853006d`](https://github.com/migtools/kubevirt-datamover-controller/commit/28a34853006d6572c439bb480abbaab96e95435b) fix: add Reason fallback for init container failure messages
  - [`a7d399be8f04`](https://github.com/migtools/kubevirt-datamover-controller/commit/a7d399be8f045f3bb1cd66d76c0f983b8a4b59a7) fix: address review feedback on shared helpers
  - [`9c09cfa6ce65`](https://github.com/migtools/kubevirt-datamover-controller/commit/9c09cfa6ce6512f14a4862a37a2e9d08a61bb5ae) fix: improve error messages and test completeness
  - [`a23795a88120`](https://github.com/migtools/kubevirt-datamover-controller/commit/a23795a88120296cc55135c3825b1a0859c0c2a8) fix: update section header and wrap BSL error with DU context
  - [`d422549878c8`](https://github.com/migtools/kubevirt-datamover-controller/commit/d422549878c845c2f77e55b5d3802dbf540cf547) Merge pull request #114 from openshift-cherrypick-robot/cherry-pick-83-to-oadp-1.6
  - [`628711be80b5`](https://github.com/migtools/kubevirt-datamover-controller/commit/628711be80b5eead8840edf38ce2d204fa6e4b5e) Add PodLogCollector field and emitPodLogs to reconciler
  - [`9beabf5a406f`](https://github.com/migtools/kubevirt-datamover-controller/commit/9beabf5a406fee15f590daafd2b3a7dc4a6e8f21) Add NewPodLogCollector factory to helpers.go
  - [`4fe218838c97`](https://github.com/migtools/kubevirt-datamover-controller/commit/4fe218838c97444a4c572d79f7c8d8a4554da4ed) Wire PodLogCollector into reconciler via main.go
  - [`30ce7ce4207c`](https://github.com/migtools/kubevirt-datamover-controller/commit/30ce7ce4207c22270d03616a34ec504afd1c6697) Regenerate RBAC with pods/log permission
  - [`91ce534285b2`](https://github.com/migtools/kubevirt-datamover-controller/commit/91ce534285b2a10c714b423e6271b593bbe89614) Add tests for datamover pod log collection
  - [`70e6181b4db9`](https://github.com/migtools/kubevirt-datamover-controller/commit/70e6181b4db96e577acc07ee0abc6ff025a28006) Fix errcheck lint: handle stream.Close() return value
  - [`239d1d7b7451`](https://github.com/migtools/kubevirt-datamover-controller/commit/239d1d7b74518a513a6d14c5cb21365d695e2f46) Merge pull request #117 from openshift-cherrypick-robot/cherry-pick-107-to-oadp-1.6
  - [`0881e85d5575`](https://github.com/migtools/kubevirt-datamover-controller/commit/0881e85d5575a6abf79c1a8c46f61a1a5dc4b153) refactor: move S3ObjectStore to s3_objectstore.go (#125)
  - [`ffec0dc70cfd`](https://github.com/migtools/kubevirt-datamover-controller/commit/ffec0dc70cfdc6a569548f3c2bdf186491645917) [oadp-1.6] Migrate from deprecated s3/manager to s3/transfermanager
  - [`cf540da831e4`](https://github.com/migtools/kubevirt-datamover-controller/commit/cf540da831e47e887384ebfd75f7cd1c8473d2fd) Merge pull request #128 from shubham-pampattiwar/cherry-pick-126-to-oadp-1.6
  - [`fea107c9bea8`](https://github.com/migtools/kubevirt-datamover-controller/commit/fea107c9bea8a9f3d587c9d215f7f04cd3946f17) Merge pull request #100 from openshift-cherrypick-robot/cherry-pick-92-to-oadp-1.6
  - [`f8b25fdd2e64`](https://github.com/migtools/kubevirt-datamover-controller/commit/f8b25fdd2e64fcc30989cbf611f415bbbda097ed) fix: read VMBackup failure detail from Reason, not Message
  - [`112264312bd0`](https://github.com/migtools/kubevirt-datamover-controller/commit/112264312bd0269f94c33801c8cc27231f8f1872) Merge pull request #132 from openshift-cherrypick-robot/cherry-pick-110-to-oadp-1.6
  - [`a005a22b09b0`](https://github.com/migtools/kubevirt-datamover-controller/commit/a005a22b09b0595e554f8e6e1d6fd8f2e85dc5bb) [oadp-1.6] Force full backup when BSL checkpoint validation cannot confirm chain
  - [`1fafebd365f0`](https://github.com/migtools/kubevirt-datamover-controller/commit/1fafebd365f00807d0174ab1368c423b55881c48) Merge pull request #137 from shubham-pampattiwar/cherry-pick-77-to-oadp-1.6
  - [`cc249134c4dd`](https://github.com/migtools/kubevirt-datamover-controller/commit/cc249134c4ddc46257108b7be3a50f8e5662550e) [oadp-1.6] ci: upgrade workflow actions off deprecated Node 20
  - [`e59101fda7d7`](https://github.com/migtools/kubevirt-datamover-controller/commit/e59101fda7d7e591681c967fa55540b97b66450c) Merge pull request #140 from shubham-pampattiwar/fix-lint-workflow-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `6eaceb8ae162`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2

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
