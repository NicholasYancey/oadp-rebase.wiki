# OADP Rebase Status: oadp-1.6

_Generated 2026-08-24 04:39 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/18 repos ready (22%)** | 14 errors

### :construction: Velero Tag Alignment

13/14 repos at or after `v1.18.2-rc.2` (`c253c7fe37d7`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`e2178e7e7c29`](https://github.com/openshift/velero/commit/e2178e7e7c29) | :x: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba58) | :white_check_mark: |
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
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.17](https://github.com/filebrowser/filebrowser/tree/v2.63.17) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-08-24](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-08-24](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | [#551](https://github.com/openshift/velero/pull/551) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | ✅ | [2026-08-24](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

**velero**
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.6): `6accd09859c7` → `990719ca53f4`
  - [`7e67ef3dc8e9`](https://github.com/openshift/restic/commit/7e67ef3dc8e92ae0f53e29ae9e1437966307b9c8) Fix CVE-2025-65637: github.com/sirupsen/logrus@v1.9.3
  - [`990719ca53f4`](https://github.com/openshift/restic/commit/990719ca53f488209d7fe834ad1c3e35ee7d4126) Merge pull request #62 from oadp-rebasebot/cve-fix/oadp-1.6/20260713-1

## :construction: Wave 3 — Plugins and Operator (1/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | ✅ | [2026-08-24](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | [#304](https://github.com/openshift/hypershift-oadp-plugin/pull/304) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-08-24](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [#2400](https://github.com/openshift/oadp-operator/pull/2400) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-08-24](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [#163](https://github.com/openshift/velero-plugin-for-aws/pull/163) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-08-24](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [#79](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/79) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-08-24](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [#164](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/164) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-08-24](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [#165](https://github.com/openshift/velero-plugin-for-gcp/pull/165) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-08-24](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [#375](https://github.com/migtools/oadp-non-admin/pull/375) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-08-24](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | [#465](https://github.com/openshift/openshift-velero-plugin/pull/465) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-08-24](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-08-24](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [#100](https://github.com/migtools/oadp-vm-file-restore/pull/100) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-08-24](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → `16f3955743b1`
  - [`4fed427d8e29`](https://github.com/openshift/oadp-operator/commit/4fed427d8e29fcf8d7ecae793fc858641c83b8be) OADP-7943: Fix DPA annotation changes not triggering reconciliation
  - [`7f8b0d7c56ee`](https://github.com/openshift/oadp-operator/commit/7f8b0d7c56ee38537157a0b79985e2db380fcdc2) fix(gcp): use errors.Is/As for GCS bucket not-found checks
  - [`d30031f450d1`](https://github.com/openshift/oadp-operator/commit/d30031f450d15936b27f61ee1846c4f22cc1f81c) Update e2e and kubevirt-dm design to use custom volume policy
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
  - [`b44e22d41cbf`](https://github.com/openshift/oadp-operator/commit/b44e22d41cbf5e5ab1b555980ea851f73883c921) Add startup probe to CLI and VMDP download servers
  - [`da882c3fb37c`](https://github.com/openshift/oadp-operator/commit/da882c3fb37c21cd89de4ecf9e5ee08bd9c3477c) Fix import shadowing lint error in CLI download controller tests
  - [`e2587845ec4b`](https://github.com/openshift/oadp-operator/commit/e2587845ec4b1754a3d213d0a964fcdc5e7fc563) Merge pull request #2327 from NicholasYancey/add-startup-probe-1.6
  - [`b20f052a4c79`](https://github.com/openshift/oadp-operator/commit/b20f052a4c796721e4c435ea3ba94de6629ad838) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`36d387321447`](https://github.com/openshift/oadp-operator/commit/36d387321447f1d703448748b1fd22813e9dfaaf) Merge pull request #2258 from openshift-cherrypick-robot/cherry-pick-2254-to-oadp-1.6
  - [`f309cf668117`](https://github.com/openshift/oadp-operator/commit/f309cf66811739b209b7e9915237759f12a763ec) Remove inactive users from OWNERS
  - [`fec1b2143c4b`](https://github.com/openshift/oadp-operator/commit/fec1b2143c4b9f44d390c7056ca4cfe6842f7258) Merge pull request #2342 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
  - [`645fbc598da9`](https://github.com/openshift/oadp-operator/commit/645fbc598da937c672d27a9bce2a0e73d06c7ffc) Add datadownloads RBAC to kubevirt-datamover ClusterRole
  - [`76d29d4a5a9d`](https://github.com/openshift/oadp-operator/commit/76d29d4a5a9d4664f01f13303432119c5eee2470) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`c18c5cee8dc8`](https://github.com/openshift/oadp-operator/commit/c18c5cee8dc82eb1135a19a0e5257a8bd9011b40) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`8d303c25bf0f`](https://github.com/openshift/oadp-operator/commit/8d303c25bf0f0788ae2bdf0dab4a24a70faefb12) Merge pull request #2354 from openshift-cherrypick-robot/cherry-pick-2352-to-oadp-1.6
  - [`9fd5f0ad0e00`](https://github.com/openshift/oadp-operator/commit/9fd5f0ad0e00b1d3319506cab93ba5e40a9aeb74) feat: use velero SA and add bound-sa-token volume for KDM controller
  - [`f230e1d72446`](https://github.com/openshift/oadp-operator/commit/f230e1d72446943df368f79e9676cb407fbe4cf7) Merge pull request #2328 from openshift-cherrypick-robot/cherry-pick-2313-to-oadp-1.6
  - [`81f6fb533e36`](https://github.com/openshift/oadp-operator/commit/81f6fb533e367be554fe157c3536a7ed1c798d73) Merge pull request #2359 from openshift-cherrypick-robot/cherry-pick-2349-to-oadp-1.6
  - [`828d9bdcc890`](https://github.com/openshift/oadp-operator/commit/828d9bdcc890f643e532b8c490bc79b33d123c44) Merge pull request #2356 from openshift-cherrypick-robot/cherry-pick-2353-to-oadp-1.6
  - [`32d3dfb68062`](https://github.com/openshift/oadp-operator/commit/32d3dfb68062907832b3e4a3f010686811920743) add additive extraArgs for Velero server and node-agent (#2209)
  - [`02b36427ecfc`](https://github.com/openshift/oadp-operator/commit/02b36427ecfcad71d2ab9200f5b4d85957eda354) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`8f3badb4ff18`](https://github.com/openshift/oadp-operator/commit/8f3badb4ff1800e74af71ea8530f51b5b9c3316b) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`561e02dc2601`](https://github.com/openshift/oadp-operator/commit/561e02dc2601690bb02a9f1951efab855caddad8) feat: add Azure Workload Identity support to kubevirt-datamover controller
  - [`e6790c7ecb86`](https://github.com/openshift/oadp-operator/commit/e6790c7ecb86eef4e0e056a3fb315d83a0bb1c16) Merge pull request #2369 from openshift-cherrypick-robot/cherry-pick-2362-to-oadp-1.6
  - [`3899a7893140`](https://github.com/openshift/oadp-operator/commit/3899a7893140653bbfea97bae276ca2099b771f5) feat: expose staleDataUploadThreshold in DPA KubevirtDatamoverConfig
  - [`6b551aecebfc`](https://github.com/openshift/oadp-operator/commit/6b551aecebfc76eb24e42f4bce0c4af9c9c8a4b6) Merge pull request #2364 from openshift-cherrypick-robot/cherry-pick-2230-to-oadp-1.6
  - [`cf8a40ec286b`](https://github.com/openshift/oadp-operator/commit/cf8a40ec286b9a05ca2ff38f2d6c69089c40fe69) Merge pull request #2370 from openshift-cherrypick-robot/cherry-pick-2361-to-oadp-1.6
  - [`182d32c1bf08`](https://github.com/openshift/oadp-operator/commit/182d32c1bf08052fd68801b3bb6cb15daf15e7fd) fix: check errors.IsNotFound before failing DaemonSet delete in NodeAgent reconcile
  - [`1cd6a87f5a9d`](https://github.com/openshift/oadp-operator/commit/1cd6a87f5a9d396213f9d741901c37fe3ffe1266) Merge pull request #2206 from kaovilai/OADP-7943-fix-annotation-reconcile-1.6
  - [`e027a8c58cdf`](https://github.com/openshift/oadp-operator/commit/e027a8c58cdf204b6659a8d11e7762bedaca3ee0) PodResources must be complete for Velero parser
  - [`7112359060f1`](https://github.com/openshift/oadp-operator/commit/7112359060f14b6c71779214a93dcd166fffb515) Revise to prevent DPA Spec mutation
  - [`956cb0b5b376`](https://github.com/openshift/oadp-operator/commit/956cb0b5b37678cc855776ae9cbba1411dc42401) Add test of defaults due to more complex logic returning new object
  - [`6b06adb50329`](https://github.com/openshift/oadp-operator/commit/6b06adb50329431e9803c49a2174a88636891d63) revise to handle older and newer versions of PodResources with strings, unit test changes requested
  - [`86db6ebcb2de`](https://github.com/openshift/oadp-operator/commit/86db6ebcb2de0a74ec85b9f62e061976e1892b0b) resolve nits
  - [`34d4c4defcab`](https://github.com/openshift/oadp-operator/commit/34d4c4defcab0aa1f19b52c6b45de719b132bf08) Add multi-PVC VM e2e scaffolding for kubevirt-datamover
  - [`def860a70f1c`](https://github.com/openshift/oadp-operator/commit/def860a70f1c31d4a86cb29258fea15878e77be8) Add incremental-sequence e2e coverage for kubevirt-datamover
  - [`0a4bf826ce47`](https://github.com/openshift/oadp-operator/commit/0a4bf826ce4797fc23786a04e738bfa7de789b36) Fix CodeRabbit findings on incremental-sequence e2e coverage
  - [`079cbf7165c7`](https://github.com/openshift/oadp-operator/commit/079cbf7165c7ea56f8222894176862a3f5bc014a) Use utilruntime.Must for e2e scheme registration
  - [`b42d299a6589`](https://github.com/openshift/oadp-operator/commit/b42d299a65898a175fe29ff0566246a6d13d36c4) Fail explicitly when VMB.status.type is not yet populated
  - [`0b9bc823eff9`](https://github.com/openshift/oadp-operator/commit/0b9bc823eff97264aa0255959a018e95372b4fcb) Pin kubevirt-datamover-controller image to unmerged DataDownload PR
  - [`570552d5ce9d`](https://github.com/openshift/oadp-operator/commit/570552d5ce9d7cee5f11244c5b3fa051de913052) Add restore-from-CBT-backup e2e coverage, plus phase 4/5 scaffolds
  - [`a56401c260c1`](https://github.com/openshift/oadp-operator/commit/a56401c260c15a142ff5daa468ffcd9d4a79bd2c) Fix CodeRabbit findings: rollout check, checkpointName, image-override gate
  - [`9c4dca8a77ea`](https://github.com/openshift/oadp-operator/commit/9c4dca8a77ea046ed697c7be1084adf7a901383e) Sync kubevirt-datamover-controller RBAC for DataDownload/restore support
  - [`2df732467a8f`](https://github.com/openshift/oadp-operator/commit/2df732467a8fc5ba0010a85527f688cc09347e56) Add kubevirt#18724 VMB-finalizer workaround, fix VMB-status race, pin to plugin PR #44
  - [`523158c517a9`](https://github.com/openshift/oadp-operator/commit/523158c517a9e8ae6643a2f1bcf1bb263e9533c8) Regenerate bundle to fix RBAC drift from oadp-dev rebase conflict
  - [`b772c1f661e1`](https://github.com/openshift/oadp-operator/commit/b772c1f661e157a76f983a16e192768a977b1b1c) Grant update on kubevirt.io/virtualmachines for kdm-controller RBAC
  - [`63ff6023c7ac`](https://github.com/openshift/oadp-operator/commit/63ff6023c7ac9ecb59d4223a0bb4f4304c7c808d) Fix coderabbit findings in virt_helpers.go
  - [`5bad261833ae`](https://github.com/openshift/oadp-operator/commit/5bad261833ae93c81a6d1832de17c2972c11b729) Bump kubevirt-datamover-plugin digest to latest pr-44 build
  - [`c7c31ca15333`](https://github.com/openshift/oadp-operator/commit/c7c31ca153339522052073ba082671d831880f81) Assert Block volumeMode is actually exercised on CBT restore
  - [`0d2d2706766b`](https://github.com/openshift/oadp-operator/commit/0d2d2706766b2916b6553242c4f72dfe224770e8) Assert VM stays halted when its DataDownload is rejected
  - [`ae772766b602`](https://github.com/openshift/oadp-operator/commit/ae772766b6021f0528f09bcc4b0dd48f546866e1) Confirm kubevirt-datamover PVCs carry no spec.selector
  - [`87e55a086e7b`](https://github.com/openshift/oadp-operator/commit/87e55a086e7b094be6b23aaaef726521d4aa4f55) Bump plugin+controller digests to both PRs' latest tips
  - [`257454eab486`](https://github.com/openshift/oadp-operator/commit/257454eab48653349cddb28cc070aca60c9181ef) Add data-integrity checksum verification to CBT restore e2e, and #169 regression coverage
  - [`d2ee3c31f7e1`](https://github.com/openshift/oadp-operator/commit/d2ee3c31f7e181741c8288598e6785f507849331) Add useEmulation-based Fedora skip check for kubevirt-datamover CBT e2e
  - [`6021f83e4626`](https://github.com/openshift/oadp-operator/commit/6021f83e462646e8428c2010f4aff76437a734a2) Add incremental CBT restore data-integrity test via Alpine guest-exec
  - [`5a7caedc4982`](https://github.com/openshift/oadp-operator/commit/5a7caedc4982071ade7e33a7f67359cadb5f6987) Consolidate CBT restore data-integrity tests onto Alpine guest-exec fixture
  - [`f107a9b520bf`](https://github.com/openshift/oadp-operator/commit/f107a9b520bfec22641e47fdee7ace5483eb71ca) Promote Fedora CBT case from backup-only to full backup+restore test
  - [`cf0bebcab9f7`](https://github.com/openshift/oadp-operator/commit/cf0bebcab9f70adee503f34718ad939a4bf9d75f) Add TEST_VIRT_KDM to run only kubevirt-datamover-specific e2e specs
  - [`87aea12415a0`](https://github.com/openshift/oadp-operator/commit/87aea12415a0635da6780486349e442a1bbe5c90) Update kubevirt-datamover-controller test image to e66317e build
  - [`776d56e193e8`](https://github.com/openshift/oadp-operator/commit/776d56e193e8156e069a5536d9c0332471d188b8) Remove kubevirt-datamover plugin/controller test image overrides
  - [`a67b1ea30643`](https://github.com/openshift/oadp-operator/commit/a67b1ea30643571f89e97aeea30464545d946816) Address shubham-pampattiwar review feedback on PR #2350
  - [`9ec877f89b47`](https://github.com/openshift/oadp-operator/commit/9ec877f89b47c124d6b19d6b60c007c06f13701e) Add curl/git retry resilience to CI/dev tool fetches
  - [`e4ecba0772c6`](https://github.com/openshift/oadp-operator/commit/e4ecba0772c6a0f18ba231a73672664f689bd943) Fix silent retry-loop failure and harden checksum-helper pod name
  - [`0e8a216a03ed`](https://github.com/openshift/oadp-operator/commit/0e8a216a03ed2fbfb30f1a2916ba6bd7f2ce226e) Expose kubevirt-datamover --max-concurrent-data-movers via DPA CRD
  - [`1133d44c0ac3`](https://github.com/openshift/oadp-operator/commit/1133d44c0ac374047ded295669b5b74638d31748) Add e2e coverage for kubevirt-datamover max-concurrent-data-movers limiter
  - [`54949ba9d41c`](https://github.com/openshift/oadp-operator/commit/54949ba9d41cf5c7bd92a6c733e4aa6630e464a3) Hardcode kdm concurrency-limiter test image so Prow actually runs it
  - [`1829224b79a6`](https://github.com/openshift/oadp-operator/commit/1829224b79a677ff154458c8590d10ffde3836b8) Drop personal quay.io override, test against default kdm image
  - [`290ec487c729`](https://github.com/openshift/oadp-operator/commit/290ec487c729df25696bfd17c552fef6ce0d1a40) Merge pull request #2396 from redhat-chai-bot/cherry-pick-2350-oadp-1.6
  - [`f72da482f222`](https://github.com/openshift/oadp-operator/commit/f72da482f222199d1cc460023a575b22013e9f9c) Merge pull request #2393 from openshift-cherrypick-robot/cherry-pick-2385-to-oadp-1.6
  - [`a471adbd65b0`](https://github.com/openshift/oadp-operator/commit/a471adbd65b0b4eba5605c7429b5f62b958d0180) Bump CSV metadata to v1.6.2
  - [`5f76dac0b5ce`](https://github.com/openshift/oadp-operator/commit/5f76dac0b5ceb5d8ce30db196d503a9cfbeccfd5) Merge pull request #2374 from kaovilai/fix-nodeagent-daemonset-notfound-1.6
  - [`16f3955743b1`](https://github.com/openshift/oadp-operator/commit/16f3955743b18bb148e74cbd6e8e0305903032f4) Merge pull request #2401 from Joeavaikath/bump-csv-1.6.2
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e2178e7e7c29` → `9bb8423aba58`
  - [`a01dc2182518`](https://github.com/openshift/velero/commit/a01dc2182518b72c98954ceb71b4afb99f3c945e) Downstream only - fix lint error in downtream change (#343)
  - [`7b813e2431a6`](https://github.com/openshift/velero/commit/7b813e2431a6eb01f6166032150eab49320e4925) run oadp-operator e2e test from the velero repo (#353)
  - [`9edfd8fabf17`](https://github.com/openshift/velero/commit/9edfd8fabf1729b410248f23a5d80183209673c2) DS Owners
  - [`88838f630b6e`](https://github.com/openshift/velero/commit/88838f630b6e369e7849ca7d44d323acd242389e) updated controller-gen version
  - [`cc24c49b0954`](https://github.com/openshift/velero/commit/cc24c49b0954141c4898479f42c1427497839c4e) Include velero-restore-helper binary in velero image (#374)
  - [`cae775976552`](https://github.com/openshift/velero/commit/cae775976552fa564877604b24a11d1950203096) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`7f5b150a1f51`](https://github.com/openshift/velero/commit/7f5b150a1f51f56aea008d2aed3557dedfe3a45a) UPSTREAM: <drop>: Updating go modules
  - [`d4d86737ff35`](https://github.com/openshift/velero/commit/d4d86737ff35b95ef513ab6aeea1f4cead3c52a2) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`f419aa266a26`](https://github.com/openshift/velero/commit/f419aa266a26218673cc20e490380601cb4a43bb) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`97532ab515fb`](https://github.com/openshift/velero/commit/97532ab515fb85fafafd7bd7d7a1c602c4159699) UPSTREAM: <drop>: Updating go modules
  - [`96beb758623b`](https://github.com/openshift/velero/commit/96beb758623bdec696014706849fba2d19c9f153) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`ec84d50a24f7`](https://github.com/openshift/velero/commit/ec84d50a24f70827ba34520e424786fdc23a6f6b) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4a2bc54ee4d2`](https://github.com/openshift/velero/commit/4a2bc54ee4d230b1b02f0ce977ff71c2f52ea996) add konflux.Dockerfile to oadp-1.6
  - [`df65c59035c7`](https://github.com/openshift/velero/commit/df65c59035c7869d80acfe73f48f10a29a55f506) update velero version to 1.18.0
  - [`d9a9c9045d7b`](https://github.com/openshift/velero/commit/d9a9c9045d7b957d241696ee92fece19737f2b48) UPSTREAM: <drop>: Updating go modules
  - [`06548221a6cb`](https://github.com/openshift/velero/commit/06548221a6cbe45a9cf656300821300e09669369) UPSTREAM: <drop>: Updating go modules
  - [`8ec246fd598f`](https://github.com/openshift/velero/commit/8ec246fd598f2ce65b2a4bfef7fb272448de1f50) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`5908f62089a3`](https://github.com/openshift/velero/commit/5908f62089a3dbbf51094d3bb6f646ce2ee49482) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8373027be9ec`](https://github.com/openshift/velero/commit/8373027be9ec89c448b0eac0e63705d66aeb210a) Merge pull request #503 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`d245d3b0d562`](https://github.com/openshift/velero/commit/d245d3b0d562aaf26235dc756ac23ad2bd0def34) Bump golang.net/x/net to 0.51.0 to fix CVE-2026-27141
  - [`383c796386cf`](https://github.com/openshift/velero/commit/383c796386cf6fb840b1d8a45ec124f1091124de) Merge pull request #9774 from blackpiglet/xj014661/1.18/CVE-2026-27141
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
  - [`cc3f2d419ef6`](https://github.com/openshift/velero/commit/cc3f2d419ef6821a832fc49adb7e0f87727c463e) merge upstream/v1.18.1-rc.2 into oadp-1.6
  - [`7482783755aa`](https://github.com/openshift/velero/commit/7482783755aa1fe81f853e502dba1b4b20b4edb4) skip subresource in resource discovery (#6688)
  - [`b066270ba517`](https://github.com/openshift/velero/commit/b066270ba517e2888526483bcdd7b0eb50ddfa02) fix issue 6753
  - [`c4252507a061`](https://github.com/openshift/velero/commit/c4252507a061bcf6f25e2c7bc9e586dbe6728b35) Update restore controller logic for restore deletion (#6761)
  - [`c19bf39a9fca`](https://github.com/openshift/velero/commit/c19bf39a9fca75ebb873e03186ad86c72578229a) Fix #6752: add namespace exclude check.
  - [`083d1a134ec4`](https://github.com/openshift/velero/commit/083d1a134ec41c8eeb105f565b09fe208b19edb7) add csi snapshot data movement doc
  - [`cd1acc2fe0d5`](https://github.com/openshift/velero/commit/cd1acc2fe0d5d278449e8d35cd3a3d378b0c214e) Modify changelogs for v1.12
  - [`ff5deb319b8e`](https://github.com/openshift/velero/commit/ff5deb319b8ec1fcce509fdd66bfadb381fb641f) issue 6786:always delete VSC regardless of the deletion policy
  - [`b36b2f1e1cb0`](https://github.com/openshift/velero/commit/b36b2f1e1cb0b3a5536c0cbf0f314f19dc8898d2) issue: move plugin depdending podvolume functions to util pkg
  - [`8f93574de224`](https://github.com/openshift/velero/commit/8f93574de2241f2daafe911caeee76ef50d5dc4e) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`70a2e1a5dcb2`](https://github.com/openshift/velero/commit/70a2e1a5dcb246625a8d5338cda29d67cb5f9603) changelog
  - [`5f4b36f6f606`](https://github.com/openshift/velero/commit/5f4b36f6f6068cb6e03639c05990deabd7c79b2e) Add support for block volumes (#6680) (#6897)
  - [`7ff69a833eab`](https://github.com/openshift/velero/commit/7ff69a833eab00d191de30d88c78913f70bd0c22) Replace the base image with paketobuildpacks image
  - [`62090cc316a7`](https://github.com/openshift/velero/commit/62090cc316a78990053d8e07091b6600a2394666) issue 6734: spread backup pod evenly
  - [`eef0e7492a29`](https://github.com/openshift/velero/commit/eef0e7492a2912a54b9b2ab2c6dbef427d3c9878) Add doc links for new features to release note
  - [`43243df828c4`](https://github.com/openshift/velero/commit/43243df828c47366251c12a2621fbbaef32c19ed) fix issue 6647
  - [`0f29db18db0d`](https://github.com/openshift/velero/commit/0f29db18db0d993427b0118b7c16ec1af433025a) Perf improvements for existing resource restore
  - [`b9cc69e3691c`](https://github.com/openshift/velero/commit/b9cc69e3691cc10c6a0257435b17294df843e555) issue #6807: Retry failed create when using generateName
  - [`055bebaccb79`](https://github.com/openshift/velero/commit/055bebaccb79b808206206f414e6d9a8a9d71bca) Import auth provider plugins
  - [`03a0ec1368e1`](https://github.com/openshift/velero/commit/03a0ec1368e1cf4244bd9f35f34da5a5a703246b) Add v1.12.1 changelog
  - [`766f70de6768`](https://github.com/openshift/velero/commit/766f70de67682399ce38ae5859cf0172fee0c7a3) Make Windows build skip BlockMode code.
  - [`1c9942679ada`](https://github.com/openshift/velero/commit/1c9942679ada784e24feb4c95221478db81ef30c) udmrepo use region specified in BSL when s3URL is empty
  - [`fd3cc2d632c8`](https://github.com/openshift/velero/commit/fd3cc2d632c82806514d53662a4457890e9b9f02) Change v1.12.1 changelog
  - [`be6b1ea4de39`](https://github.com/openshift/velero/commit/be6b1ea4de395858cfb357e47d8de0607d84cb99) Dockerfile.ubi/travis local files
  - [`715477b59724`](https://github.com/openshift/velero/commit/715477b59724b7af855bcd0cf67d754fb1d3eab0) Add BZ + Publish automation to repo (#82)
  - [`f140d4fbf74f`](https://github.com/openshift/velero/commit/f140d4fbf74f5a3ca3c19f71d3856e5797e6decd) remove dependabot config from fork
  - [`9c5e20f8b64d`](https://github.com/openshift/velero/commit/9c5e20f8b64df43698175be53c81e0b13fa4e316) Create Makefile.prow
  - [`6e9bc2218dce`](https://github.com/openshift/velero/commit/6e9bc2218dcec3d9ac8621f632b5b66c621ab1dc) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`de8f84adce37`](https://github.com/openshift/velero/commit/de8f84adce375c18cc3487467187d2e5857bab21) build velero-helper binary for datamover pod
  - [`a63ac5e10409`](https://github.com/openshift/velero/commit/a63ac5e10409bf33161f918c1f7b4f81892346bc) restore: Use warning when Create IsAlreadyExist and Get error
  - [`4d95c4f2969c`](https://github.com/openshift/velero/commit/4d95c4f2969cb7007473b1c5e3f1ce30074bf6f0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c37b37d9dbdb`](https://github.com/openshift/velero/commit/c37b37d9dbdb5f0c7136a516c5f94ce1fe4d9f43) use ubi9-latest to build
  - [`5c6d68e996f0`](https://github.com/openshift/velero/commit/5c6d68e996f0d058189f667d05a9598d42904dd2) OADP-4225: add tzdata to Dockerfile.ubi
  - [`ba10bf57d93d`](https://github.com/openshift/velero/commit/ba10bf57d93d46fbd3c9596ec79042f0a40f5f74) fix: CI (#316)
  - [`17858ee18a87`](https://github.com/openshift/velero/commit/17858ee18a870ca0b330c215cbfd060844060964) fix: ARM images (#332)
  - [`a80a81dd9d39`](https://github.com/openshift/velero/commit/a80a81dd9d3998e4d9319d3ae06b4441e0968e11) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`763f89b43ab0`](https://github.com/openshift/velero/commit/763f89b43ab084a7415ee870afeb4357185a0644) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`de2abbe6601d`](https://github.com/openshift/velero/commit/de2abbe6601dbe4d0c019eb42ddc232c120ba3e5) Downstream only: Rework of Makefile and incusion of lint
  - [`b7dbf9d73d39`](https://github.com/openshift/velero/commit/b7dbf9d73d391ca99b211fc2dcc0b4b36e70c39b) Downstream only - fix lint error in downtream change (#343)
  - [`116cc72f34c3`](https://github.com/openshift/velero/commit/116cc72f34c323c47c33ffa07efef104d9b699ad) run oadp-operator e2e test from the velero repo (#353)
  - [`639df8619613`](https://github.com/openshift/velero/commit/639df86196136b7fdd9106f7e6df7e895ff923b1) DS Owners
  - [`ff614dcb7916`](https://github.com/openshift/velero/commit/ff614dcb79162b0fb8f6938a6a162ebaf850cd98) updated controller-gen version
  - [`ee5bc2f8316f`](https://github.com/openshift/velero/commit/ee5bc2f8316fd97cb137d3a8e5c7a54ecaae2b11) Include velero-restore-helper binary in velero image (#374)
  - [`95fbd1ee979d`](https://github.com/openshift/velero/commit/95fbd1ee979dce01c75f99ffcc185bb7bdb19a89) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`8415dec71f7f`](https://github.com/openshift/velero/commit/8415dec71f7fcd856c4bc23d042bf0c105ff2f8f) UPSTREAM: <drop>: Updating go modules
  - [`877a469fd7de`](https://github.com/openshift/velero/commit/877a469fd7de1f896632aae92c7f62263d9026ad) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`59035748ccea`](https://github.com/openshift/velero/commit/59035748ccea1c1ba437abec86a51da5d11237c1) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`3bb55c014a9c`](https://github.com/openshift/velero/commit/3bb55c014a9cbaa01f14b1cd3ec750b96abe9c8e) UPSTREAM: <drop>: Updating go modules
  - [`d733c6d18d3a`](https://github.com/openshift/velero/commit/d733c6d18d3a620362eac068525b4ac9f998179b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a6ecadab6a91`](https://github.com/openshift/velero/commit/a6ecadab6a913e7b5d5ef01ea50dd9dba5f4216d) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ef887b17f1eb`](https://github.com/openshift/velero/commit/ef887b17f1eb4c867c872a40fbce75efba7137b0) add konflux.Dockerfile to oadp-1.6
  - [`e09032578354`](https://github.com/openshift/velero/commit/e090325783546cb63ec6e8bfb7dac34672a084f6) update velero version to 1.18.0
  - [`b5bf18bb8105`](https://github.com/openshift/velero/commit/b5bf18bb81055a44cb7daacc2bac9252c3cd3f8d) UPSTREAM: <drop>: Updating go modules
  - [`8a00505f9414`](https://github.com/openshift/velero/commit/8a00505f941458247b0f5299dbdf151df70cc2bc) UPSTREAM: <drop>: Updating go modules
  - [`a898ef631dcc`](https://github.com/openshift/velero/commit/a898ef631dcc578b7dccd1130091c427956a550b) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ad3688a0fb21`](https://github.com/openshift/velero/commit/ad3688a0fb2188aee698f7af23fa27b94fb0462a) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8f2bdc6c9cff`](https://github.com/openshift/velero/commit/8f2bdc6c9cff9fda09a213b02e6cedaab4827a24) UPSTREAM: <drop>: Updating go modules
  - [`1507da80091a`](https://github.com/openshift/velero/commit/1507da80091ac56e2c91211eed3b2244661e6a76) Merge pull request #504 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`26ef8fa7df68`](https://github.com/openshift/velero/commit/26ef8fa7df68dfa9ab8aa4669b8ac47340b0c510) Modify the E2E version comparison logic. (#9787)
  - [`a8588c0c9f03`](https://github.com/openshift/velero/commit/a8588c0c9f038dc4f362f463d5979c3c4e1acec0) merge upstream/v1.18.1 into oadp-1.6
  - [`3eec75c51319`](https://github.com/openshift/velero/commit/3eec75c5131934ca59effa22795bfa2214e4af9e) skip subresource in resource discovery (#6688)
  - [`ec96b2eead05`](https://github.com/openshift/velero/commit/ec96b2eead05a1ba88ba2348f79a0078ffb48299) fix issue 6753
  - [`ea2b00bba430`](https://github.com/openshift/velero/commit/ea2b00bba4309e3f37ac187b77536bb7370246fc) Update restore controller logic for restore deletion (#6761)
  - [`2937c70c8ad2`](https://github.com/openshift/velero/commit/2937c70c8ad241779fd5a4d8be899d36de3a1b88) Fix #6752: add namespace exclude check.
  - [`ae012752b725`](https://github.com/openshift/velero/commit/ae012752b7254c207bdc0381c3c5b3490671d6d0) add csi snapshot data movement doc
  - [`da006f569b6c`](https://github.com/openshift/velero/commit/da006f569b6c63373716fc971ec3964773de7b79) Modify changelogs for v1.12
  - [`30a5be5774ae`](https://github.com/openshift/velero/commit/30a5be5774aef1d742f8971c44901334ad3a6511) issue 6786:always delete VSC regardless of the deletion policy
  - [`e42238824cb7`](https://github.com/openshift/velero/commit/e42238824cb7d30aaa41521b92b4e9cd4e47f55e) issue: move plugin depdending podvolume functions to util pkg
  - [`32e4d62186ed`](https://github.com/openshift/velero/commit/32e4d62186edf419fe6f51802e89a654f3babe24) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`147a269a2e8f`](https://github.com/openshift/velero/commit/147a269a2e8fe56a74aaf1ecf80d34ecad6b98d8) changelog
  - [`972b5f22060c`](https://github.com/openshift/velero/commit/972b5f22060c9b477018828a07ce40b5804bb16c) Add support for block volumes (#6680) (#6897)
  - [`e9995fb96040`](https://github.com/openshift/velero/commit/e9995fb960409293e174e2a492f719904af5f784) Replace the base image with paketobuildpacks image
  - [`9bb8fd3782ac`](https://github.com/openshift/velero/commit/9bb8fd3782ac21337ff27bfc3e4db64fbfed3a02) issue 6734: spread backup pod evenly
  - [`4e286732c915`](https://github.com/openshift/velero/commit/4e286732c9155c9dffddbb96bcfac3951d4793f1) Add doc links for new features to release note
  - [`7c20b79ee740`](https://github.com/openshift/velero/commit/7c20b79ee74092e1012f2fcf5d251595cce11749) fix issue 6647
  - [`e49b4e14ffad`](https://github.com/openshift/velero/commit/e49b4e14ffad6ae445e519455aa391ec1c6e2873) Perf improvements for existing resource restore
  - [`00983ee76b6d`](https://github.com/openshift/velero/commit/00983ee76b6d827a0126f3750e7f598f79890810) issue #6807: Retry failed create when using generateName
  - [`5a325fac9613`](https://github.com/openshift/velero/commit/5a325fac9613dadeac280a9d08af617ad8c7e298) Import auth provider plugins
  - [`030e17ff4ec8`](https://github.com/openshift/velero/commit/030e17ff4ec8f8051fdefeffa6b8bdf42a744b8a) Add v1.12.1 changelog
  - [`43519bdf5027`](https://github.com/openshift/velero/commit/43519bdf5027f53201c1f56bd3363006d8deb1cb) Make Windows build skip BlockMode code.
  - [`80b42865ccaa`](https://github.com/openshift/velero/commit/80b42865ccaa59142746db7fd17b3a87098f9ccc) udmrepo use region specified in BSL when s3URL is empty
  - [`1556d2b7b983`](https://github.com/openshift/velero/commit/1556d2b7b9836f9cb99e48ed79fa984ee2a73b5c) Change v1.12.1 changelog
  - [`329bc8679ae4`](https://github.com/openshift/velero/commit/329bc8679ae400053c31bbef89cfe0adee94dfcd) Dockerfile.ubi/travis local files
  - [`059c27e57653`](https://github.com/openshift/velero/commit/059c27e57653c1210a401e928df1bda2c650ecc8) Add BZ + Publish automation to repo (#82)
  - [`b764920725c4`](https://github.com/openshift/velero/commit/b764920725c4a3fb199ad6123633e80229fd4b68) remove dependabot config from fork
  - [`6f7721fc2b00`](https://github.com/openshift/velero/commit/6f7721fc2b0045954ed4e5e47e9450a3b6d90dae) Create Makefile.prow
  - [`a8d1d39e49de`](https://github.com/openshift/velero/commit/a8d1d39e49dec17e642640f102b41e1f8f9c6c51) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`364ea115b738`](https://github.com/openshift/velero/commit/364ea115b738012565e4e7c9f5dac9154ae25146) build velero-helper binary for datamover pod
  - [`6093056fb301`](https://github.com/openshift/velero/commit/6093056fb3013899d62c8057eee23cdd3bed11ab) restore: Use warning when Create IsAlreadyExist and Get error
  - [`f0b258012ef0`](https://github.com/openshift/velero/commit/f0b258012ef0bf50394f54fe3172b4acbc5b0b32) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`a98e2d090580`](https://github.com/openshift/velero/commit/a98e2d0905808b7554417d091b57d1da6af0d935) use ubi9-latest to build
  - [`2d4e39466882`](https://github.com/openshift/velero/commit/2d4e394668829965d021773b0bb55d6a9aff0595) OADP-4225: add tzdata to Dockerfile.ubi
  - [`bf275bf3e8f4`](https://github.com/openshift/velero/commit/bf275bf3e8f41ae414d1977badae93e16fd7dfae) fix: CI (#316)
  - [`d414c5fb69c1`](https://github.com/openshift/velero/commit/d414c5fb69c16a2689573ef16730fc49a7b9e826) fix: ARM images (#332)
  - [`b3731e93f646`](https://github.com/openshift/velero/commit/b3731e93f64672fd9f533436ecc47053364d6c1f) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`89cb2eb07f08`](https://github.com/openshift/velero/commit/89cb2eb07f082e14f0578b83a998d6c0b05eede3) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`35e3116cf845`](https://github.com/openshift/velero/commit/35e3116cf84540a75f090f754b688322711b0476) Downstream only: Rework of Makefile and incusion of lint
  - [`f1508cfc9a8e`](https://github.com/openshift/velero/commit/f1508cfc9a8eb86632e78247b0ec2cfe54b073f0) Downstream only - fix lint error in downtream change (#343)
  - [`c517d0736fc3`](https://github.com/openshift/velero/commit/c517d0736fc3d732e988038226504fc68a289550) run oadp-operator e2e test from the velero repo (#353)
  - [`888650638f4d`](https://github.com/openshift/velero/commit/888650638f4dcc3c8b167767f90ce54525b7dfbe) DS Owners
  - [`0f1cc6eaa976`](https://github.com/openshift/velero/commit/0f1cc6eaa976b8dd9505a921bc860d8be5c16e26) updated controller-gen version
  - [`843d9ba8f0d3`](https://github.com/openshift/velero/commit/843d9ba8f0d3b097af1227020235c42f65831588) Include velero-restore-helper binary in velero image (#374)
  - [`54fccdbdf51b`](https://github.com/openshift/velero/commit/54fccdbdf51be2bc451f07bf25fa1cb386ebf380) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`281509f3173b`](https://github.com/openshift/velero/commit/281509f3173bcacfe6c4a70efb3b14281ddbf349) UPSTREAM: <drop>: Updating go modules
  - [`4ec06fb7b795`](https://github.com/openshift/velero/commit/4ec06fb7b79546c6a0f10ea56fdaa21897ab7af9) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`d7cb281b175e`](https://github.com/openshift/velero/commit/d7cb281b175e68f306501a60b415a091283cd6ee) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`e302c2cd485c`](https://github.com/openshift/velero/commit/e302c2cd485ceb20cf5e8cacf4d4d04e64d17e5d) UPSTREAM: <drop>: Updating go modules
  - [`5b1edd20114b`](https://github.com/openshift/velero/commit/5b1edd20114bf47545c9279f61af643d1e023602) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`85e07a34a221`](https://github.com/openshift/velero/commit/85e07a34a221e9c68fabcb38c3e20d8ef2b63984) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0d627af1e86a`](https://github.com/openshift/velero/commit/0d627af1e86a0767a2041b7ca0a7b83d299808c5) add konflux.Dockerfile to oadp-1.6
  - [`5bb46f1de876`](https://github.com/openshift/velero/commit/5bb46f1de8765b0780326095164c1f7c370d57fb) update velero version to 1.18.0
  - [`df890a099fe2`](https://github.com/openshift/velero/commit/df890a099fe2f99b3773d9009e2d044760bd0a00) UPSTREAM: <drop>: Updating go modules
  - [`f7c4fe29acd6`](https://github.com/openshift/velero/commit/f7c4fe29acd6fe33d32b863f1b9f34909bb56d87) UPSTREAM: <drop>: Updating go modules
  - [`9adc84ca6065`](https://github.com/openshift/velero/commit/9adc84ca6065e72b5b9ae5a6c3b39cbbd0a48d31) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`fde241fed4d7`](https://github.com/openshift/velero/commit/fde241fed4d7e1f24bed69290c79f1541cd69fac) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`f949e7eaf121`](https://github.com/openshift/velero/commit/f949e7eaf1210c354cbbe56c6a2a7d5197c19726) UPSTREAM: <drop>: Updating go modules
  - [`22fe9f39da21`](https://github.com/openshift/velero/commit/22fe9f39da215f2a3428b0be3006f29ab9adcdb1) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`922c12bc425f`](https://github.com/openshift/velero/commit/922c12bc425fb68ce5b0f527a42e472bd8752d32) Merge pull request #506 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`246dbc3c3367`](https://github.com/openshift/velero/commit/246dbc3c3367c8531089222dc9371d072743a709) Fix DataUploadDeleteAction creating CMs for foreign DataUploads
  - [`14733d889264`](https://github.com/openshift/velero/commit/14733d8892646ea2d98950832a186182dcb6d55b) Warn instead of silently skipping foreign DataUploads
  - [`2309e98e86c6`](https://github.com/openshift/velero/commit/2309e98e86c68bab8899b86fc9d9004dd01715ae) Also skip snapshot-info CM when DataUpload has no owner label
  - [`8f565d495e0c`](https://github.com/openshift/velero/commit/8f565d495e0c3ad81d8768c710740bcacb8f4cf4) Add changelog for unreleased version 9791
  - [`a43a13b6ecd5`](https://github.com/openshift/velero/commit/a43a13b6ecd5ddd65cde814cda409ac6f5b49e88) Merge pull request #9842 from Lyndon-Li/release-1.18
  - [`1193835217f1`](https://github.com/openshift/velero/commit/1193835217f1f35172cd0fed78d4fe0cf785e82c) Fix CSI snapshot rate limiter context deadline errors
  - [`8ef26317c1b0`](https://github.com/openshift/velero/commit/8ef26317c1b098321dc6bca0b557675fc2a2391f) Merge pull request #509 from PrasadJoshi12/fix-csi-rate-limiter-deadline
  - [`ff20d670d171`](https://github.com/openshift/velero/commit/ff20d670d1713718f0d6725f335c4b093a6bc4f9) Modify the e2e upgrade test to support n-1 upgrade.
  - [`81757c272bb7`](https://github.com/openshift/velero/commit/81757c272bb70c2151e56db7396aa692be96858a) Merge pull request #9857 from blackpiglet/jxun/1.18_n-3_upgrade_test
  - [`f05783aff94a`](https://github.com/openshift/velero/commit/f05783aff94ab4b8fcd70421034145b8e286e6d2) Fix backup performance regression with includedNamespaces ["*"]
  - [`af1b4409d3db`](https://github.com/openshift/velero/commit/af1b4409d3db7af73397cc4101708b2a87fa507d) Merge pull request #512 from shubham-pampattiwar/cherry-pick-wildcard-perf-fix-oadp-1.6
  - [`80067a8863f8`](https://github.com/openshift/velero/commit/80067a8863f8d9f287e064a949a9995fda75a22d) Fix unknown containerd config version error in run-e2e-test action (#9883)
  - [`c7c749bda88b`](https://github.com/openshift/velero/commit/c7c749bda88b36989eb2b476902a273152b76447) Skip VGS cleanup when backup did not use VolumeGroupSnapshots
  - [`8f9f9cc745c9`](https://github.com/openshift/velero/commit/8f9f9cc745c963177c672b12ea7bde2c585f1939) Add changelog for PR #9900
  - [`f90a37302e58`](https://github.com/openshift/velero/commit/f90a37302e58ae38fd7a1e5460919ba3681b689a) Merge pull request #9884 from blackpiglet/jxun/1.18/bump_dependency_packages
  - [`8c7f70312e0e`](https://github.com/openshift/velero/commit/8c7f70312e0ea65c18c172b096e611000f21f72a) Merge branch 'release-1.18' into cherry-pick/9896-release-1.18
  - [`7ffef7609e8a`](https://github.com/openshift/velero/commit/7ffef7609e8a6bc7f864d2f02d433ede30798071) Merge pull request #9900 from shubham-pampattiwar/cherry-pick/9896-release-1.18
  - [`ea1f23f3f6a2`](https://github.com/openshift/velero/commit/ea1f23f3f6a23a76581b22c5a03ab46757e561ad) Fix backup performance regression with includedNamespaces ["*"]
  - [`a5e3c25fc92e`](https://github.com/openshift/velero/commit/a5e3c25fc92ef68924f83b2342dcd3951648cd8c) Fix excluded namespace objects leaking into backup with cross-namespace listing
  - [`b0d1e36ac10f`](https://github.com/openshift/velero/commit/b0d1e36ac10fb0834eebfbab245cb34015bb59e2) Merge pull request #9870 from shubham-pampattiwar/fix-wildcard-ns-perf-regression
  - [`d0c74b477e3c`](https://github.com/openshift/velero/commit/d0c74b477e3cb33639146e71e2e119d2a2608a92) Add external-snapshotter version requirement to VGS docs (#9909)
  - [`c8ca0670d229`](https://github.com/openshift/velero/commit/c8ca0670d229b2d54ec937f182cfcd6f0fcc57cc) Bump depedencies to fix CVEs for v1.18.2 (#9919)
  - [`bb8160a4b183`](https://github.com/openshift/velero/commit/bb8160a4b183ad635e35f39ed799932bcbfa4d8e) 1.18.2 change-log
  - [`35afb23ba1e2`](https://github.com/openshift/velero/commit/35afb23ba1e2a2db51b421a38c54a5e0254417f5) Merge pull request #9929 from Lyndon-Li/release-1.18
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`821415cb7042`](https://github.com/openshift/velero/commit/821415cb7042d6227b95e63d7676e40d9edaaccd) Bump golang.org/x/crypto to v0.52.0 for Restic.
  - [`c253c7fe37d7`](https://github.com/openshift/velero/commit/c253c7fe37d78c9b7e55c68544f7c5b2608712d8) Merge pull request #9940 from blackpiglet/jxun/1.18/bump_crypto_for_restic
  - [`95ff3620dc19`](https://github.com/openshift/velero/commit/95ff3620dc1903604bc61de17a1201d9232422d3) merge upstream/v1.18.2-rc.2 into oadp-1.6
  - [`d57149d03620`](https://github.com/openshift/velero/commit/d57149d03620710b0a81529c1cc457b33246ce4e) skip subresource in resource discovery (#6688)
  - [`8a5a85c87846`](https://github.com/openshift/velero/commit/8a5a85c87846fc9711c3f18eb287cd8309c116c8) fix issue 6753
  - [`c38f49ba2036`](https://github.com/openshift/velero/commit/c38f49ba2036567195841a53f3cd5106f9443c8b) Update restore controller logic for restore deletion (#6761)
  - [`16c53a64e376`](https://github.com/openshift/velero/commit/16c53a64e3768b47874e93e0e8a1260867fee1fe) Fix #6752: add namespace exclude check.
  - [`55d2ee62e754`](https://github.com/openshift/velero/commit/55d2ee62e7544c013e53955599195d1c2b4870d3) add csi snapshot data movement doc
  - [`7ce182480844`](https://github.com/openshift/velero/commit/7ce182480844c4b05c4e4cdfdfaf23851fe7167b) Modify changelogs for v1.12
  - [`34e54dc85d03`](https://github.com/openshift/velero/commit/34e54dc85d034176c0305b0b22084c76666a2a77) issue 6786:always delete VSC regardless of the deletion policy
  - [`f0f160517195`](https://github.com/openshift/velero/commit/f0f160517195a1e073c0d2b46c21222b4f200842) issue: move plugin depdending podvolume functions to util pkg
  - [`b263a598c88d`](https://github.com/openshift/velero/commit/b263a598c88df77f0bd9aa0c7a563d4beaa90294) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`c814759aac4b`](https://github.com/openshift/velero/commit/c814759aac4b404cb6feb3267ba9445b723826a0) changelog
  - [`7effd73823c2`](https://github.com/openshift/velero/commit/7effd73823c26242465484452036ead579e84488) Add support for block volumes (#6680) (#6897)
  - [`a65dcd34c65f`](https://github.com/openshift/velero/commit/a65dcd34c65f6b9c72bbbeaf69f16d8c3537b6c3) Replace the base image with paketobuildpacks image
  - [`8f1d6e92d07b`](https://github.com/openshift/velero/commit/8f1d6e92d07b3eaf6b7f9e95b0409d5723d8f727) issue 6734: spread backup pod evenly
  - [`de1387d2d3e0`](https://github.com/openshift/velero/commit/de1387d2d3e00f36452c4a42f5b04df0e450baca) Add doc links for new features to release note
  - [`91d49ad2ef07`](https://github.com/openshift/velero/commit/91d49ad2ef070f44e2da3e2b4ba3b7001485c61c) fix issue 6647
  - [`22ad3226e68e`](https://github.com/openshift/velero/commit/22ad3226e68e9a0abfc9edbb3014820b6984a5f1) Perf improvements for existing resource restore
  - [`be21b9de4f65`](https://github.com/openshift/velero/commit/be21b9de4f65e7a92a3c53b2ed56b9b38653cc35) issue #6807: Retry failed create when using generateName
  - [`1ad69f14ecad`](https://github.com/openshift/velero/commit/1ad69f14ecad4166b0bd03b3f6cbae1a7cfaed25) Import auth provider plugins
  - [`c55898d43ae8`](https://github.com/openshift/velero/commit/c55898d43ae82ea8a1e2d870563cf0c44b687ea7) Add v1.12.1 changelog
  - [`3dcb8c549ca4`](https://github.com/openshift/velero/commit/3dcb8c549ca4f0f47ebb623ee4953a6ab4309a06) Make Windows build skip BlockMode code.
  - [`03badfae72bd`](https://github.com/openshift/velero/commit/03badfae72bdeb7da394bb7d9c9f4ae270b1ff82) udmrepo use region specified in BSL when s3URL is empty
  - [`51812e7b917b`](https://github.com/openshift/velero/commit/51812e7b917ba2405054386e813a78f7f5e175d0) Change v1.12.1 changelog
  - [`bf163ed9b231`](https://github.com/openshift/velero/commit/bf163ed9b23137cb1539988698772114041ba66b) Dockerfile.ubi/travis local files
  - [`e85fc3ab4866`](https://github.com/openshift/velero/commit/e85fc3ab48661124fb5afd132fa6160ee56d895b) Add BZ + Publish automation to repo (#82)
  - [`5071056247ad`](https://github.com/openshift/velero/commit/5071056247ade6b308aebdf5c44931195944d49a) remove dependabot config from fork
  - [`c1f209ea1919`](https://github.com/openshift/velero/commit/c1f209ea19198f5c553a81f578fd36b1485b3cb8) Create Makefile.prow
  - [`bf87fedbe567`](https://github.com/openshift/velero/commit/bf87fedbe567b4107952eb5916fd18ea795719c1) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`1c7d25e47d2b`](https://github.com/openshift/velero/commit/1c7d25e47d2b08962fede083da12489c02501a2e) build velero-helper binary for datamover pod
  - [`f511c638f5a4`](https://github.com/openshift/velero/commit/f511c638f5a433541806818768e29f7cf0583cbe) restore: Use warning when Create IsAlreadyExist and Get error
  - [`a721c7b6dd43`](https://github.com/openshift/velero/commit/a721c7b6dd43f5e413412ddb4144f9297a1b7982) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`2f435a38eda3`](https://github.com/openshift/velero/commit/2f435a38eda3196495c42f140bc67b4864ce78f5) use ubi9-latest to build
  - [`8d26dfa14740`](https://github.com/openshift/velero/commit/8d26dfa147408abe206286a5a66306bee668fa7f) OADP-4225: add tzdata to Dockerfile.ubi
  - [`17b62099304b`](https://github.com/openshift/velero/commit/17b62099304b29c15970ac48ba146795ea3eae57) fix: CI (#316)
  - [`8dc515543919`](https://github.com/openshift/velero/commit/8dc515543919a43901b7eed9a36829d164963a2b) fix: ARM images (#332)
  - [`f557370de9cd`](https://github.com/openshift/velero/commit/f557370de9cd275cefe16c4d5904219b91c779b2) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`8af77790901f`](https://github.com/openshift/velero/commit/8af77790901f93718f43d482886f89d4e9014768) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4b3eb9d9ce5d`](https://github.com/openshift/velero/commit/4b3eb9d9ce5db9839f7da6970ebbe4d6770bda0f) Downstream only: Rework of Makefile and incusion of lint
  - [`b53e933dc568`](https://github.com/openshift/velero/commit/b53e933dc568d7a4cbf889908a86a14128e92741) Downstream only - fix lint error in downtream change (#343)
  - [`0ce369c2f19e`](https://github.com/openshift/velero/commit/0ce369c2f19ea26c1ca05fa14db5526a1d75bdf6) run oadp-operator e2e test from the velero repo (#353)
  - [`503ceabddf36`](https://github.com/openshift/velero/commit/503ceabddf36b0400870a4a05298951fefddfccd) DS Owners
  - [`e5239458e8d4`](https://github.com/openshift/velero/commit/e5239458e8d487296f425e6d86f7ca5b8e6a63ca) updated controller-gen version
  - [`aee1ea51eac4`](https://github.com/openshift/velero/commit/aee1ea51eac4fadf991fed9547e4fd017cf25914) Include velero-restore-helper binary in velero image (#374)
  - [`5536b0f8efe2`](https://github.com/openshift/velero/commit/5536b0f8efe2f00e4dccb4f5ac4704d86510a834) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`70a3ee826f8d`](https://github.com/openshift/velero/commit/70a3ee826f8dc1f2d8a9c7de91a14d983f471165) UPSTREAM: <drop>: Updating go modules
  - [`a5c2d59799ce`](https://github.com/openshift/velero/commit/a5c2d59799ce4ade6b0f3c6dd869a8ecd63c8d74) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`5291f96f1f9d`](https://github.com/openshift/velero/commit/5291f96f1f9dd64fb07855bbe1f629833660f6a7) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`425cdab44cc0`](https://github.com/openshift/velero/commit/425cdab44cc0dd7425ca5efaab6e4ea6a5d1e7a2) UPSTREAM: <drop>: Updating go modules
  - [`eb96d451b053`](https://github.com/openshift/velero/commit/eb96d451b05306e71308df67698ff017517b0e3b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a2bbe13f69fc`](https://github.com/openshift/velero/commit/a2bbe13f69fce2dccba2de4bb5c678d428a8b427) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`cb582b9b0d81`](https://github.com/openshift/velero/commit/cb582b9b0d81114da9c50ca8257bdc27339997dd) add konflux.Dockerfile to oadp-1.6
  - [`3c4047e89e06`](https://github.com/openshift/velero/commit/3c4047e89e06f79e837df85a2d5cb5f34ec67c8e) update velero version to 1.18.0
  - [`86ff492272fe`](https://github.com/openshift/velero/commit/86ff492272fef3a5f1d7a9aec2917ae7b6f2259b) UPSTREAM: <drop>: Updating go modules
  - [`f0653191ab03`](https://github.com/openshift/velero/commit/f0653191ab039081cfc77dde1f2a17a0dd967805) UPSTREAM: <drop>: Updating go modules
  - [`e147103868ca`](https://github.com/openshift/velero/commit/e147103868ca3994de84264bf4f840a7bbf59f1d) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`63cef83e7c4a`](https://github.com/openshift/velero/commit/63cef83e7c4a5b90bbeb9e06ac672a1966cfbbe8) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`902b788e4459`](https://github.com/openshift/velero/commit/902b788e4459fcf40273f5f55e00a689f368f196) UPSTREAM: <drop>: Updating go modules
  - [`3881acfbb6a1`](https://github.com/openshift/velero/commit/3881acfbb6a177bbfdae1b2eecfd041d0c4026bc) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`df6106d99f4d`](https://github.com/openshift/velero/commit/df6106d99f4d2e47c0ac3d221e7e4e11974fb7c9) UPSTREAM: <drop>: Updating go modules
  - [`feee6dcac44e`](https://github.com/openshift/velero/commit/feee6dcac44efae091a0d1875e465b3285d04449) Fix CSI snapshot rate limiter context deadline errors
  - [`32c98abc4849`](https://github.com/openshift/velero/commit/32c98abc4849280b8483b79ccab3bfec6e48de7f) Fix backup performance regression with includedNamespaces ["*"]
  - [`7073b19ed955`](https://github.com/openshift/velero/commit/7073b19ed955ff6a452b38f9ce7209d5c8da2fbc) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`06047ddc696c`](https://github.com/openshift/velero/commit/06047ddc696cdae1aadcb9487e514b34f58b0e45) UPSTREAM: <drop>: Updating go modules
  - [`06a975d4227b`](https://github.com/openshift/velero/commit/06a975d4227ba802e25dca0dfd7aa9a15b0b3b73) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`c330f1288630`](https://github.com/openshift/velero/commit/c330f1288630945de533ece085d975068a304af4) Fail fast when golangci-lint version extraction returns empty
  - [`8f4a89dfd6a6`](https://github.com/openshift/velero/commit/8f4a89dfd6a6a205c46ca41024e299a04596c3eb) Merge pull request #521 from openshift-cherrypick-robot/cherry-pick-520-to-oadp-1.6
  - [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d5d22b0c147510b2d2df3853a0df2) Merge pull request #518 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-08-24)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-08-24)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-08-24)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [#163](https://github.com/openshift/oadp-must-gather/pull/163) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 2/6 | — | [2026-08-24](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [#258](https://github.com/migtools/oadp-cli/pull/258) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | — | [2026-08-24](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [#49](https://github.com/migtools/kubevirt-datamover-plugin/pull/49) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | — | [2026-08-24](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `a512175613de` → `b85b84a03536`
  - [`a4338d1693ae`](https://github.com/migtools/oadp-non-admin/commit/a4338d1693ae5fa83d0bc18d1a7fa413beed7f45) Remove inactive users from OWNERS
  - [`b85b84a03536`](https://github.com/migtools/oadp-non-admin/commit/b85b84a03536990ef3c91482f7df12b6444a10a3) Merge pull request #371 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → `16f3955743b1`
  - [`4fed427d8e29`](https://github.com/openshift/oadp-operator/commit/4fed427d8e29fcf8d7ecae793fc858641c83b8be) OADP-7943: Fix DPA annotation changes not triggering reconciliation
  - [`7f8b0d7c56ee`](https://github.com/openshift/oadp-operator/commit/7f8b0d7c56ee38537157a0b79985e2db380fcdc2) fix(gcp): use errors.Is/As for GCS bucket not-found checks
  - [`d30031f450d1`](https://github.com/openshift/oadp-operator/commit/d30031f450d15936b27f61ee1846c4f22cc1f81c) Update e2e and kubevirt-dm design to use custom volume policy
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
  - [`b44e22d41cbf`](https://github.com/openshift/oadp-operator/commit/b44e22d41cbf5e5ab1b555980ea851f73883c921) Add startup probe to CLI and VMDP download servers
  - [`da882c3fb37c`](https://github.com/openshift/oadp-operator/commit/da882c3fb37c21cd89de4ecf9e5ee08bd9c3477c) Fix import shadowing lint error in CLI download controller tests
  - [`e2587845ec4b`](https://github.com/openshift/oadp-operator/commit/e2587845ec4b1754a3d213d0a964fcdc5e7fc563) Merge pull request #2327 from NicholasYancey/add-startup-probe-1.6
  - [`b20f052a4c79`](https://github.com/openshift/oadp-operator/commit/b20f052a4c796721e4c435ea3ba94de6629ad838) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`36d387321447`](https://github.com/openshift/oadp-operator/commit/36d387321447f1d703448748b1fd22813e9dfaaf) Merge pull request #2258 from openshift-cherrypick-robot/cherry-pick-2254-to-oadp-1.6
  - [`f309cf668117`](https://github.com/openshift/oadp-operator/commit/f309cf66811739b209b7e9915237759f12a763ec) Remove inactive users from OWNERS
  - [`fec1b2143c4b`](https://github.com/openshift/oadp-operator/commit/fec1b2143c4b9f44d390c7056ca4cfe6842f7258) Merge pull request #2342 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
  - [`645fbc598da9`](https://github.com/openshift/oadp-operator/commit/645fbc598da937c672d27a9bce2a0e73d06c7ffc) Add datadownloads RBAC to kubevirt-datamover ClusterRole
  - [`76d29d4a5a9d`](https://github.com/openshift/oadp-operator/commit/76d29d4a5a9d4664f01f13303432119c5eee2470) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`c18c5cee8dc8`](https://github.com/openshift/oadp-operator/commit/c18c5cee8dc82eb1135a19a0e5257a8bd9011b40) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`8d303c25bf0f`](https://github.com/openshift/oadp-operator/commit/8d303c25bf0f0788ae2bdf0dab4a24a70faefb12) Merge pull request #2354 from openshift-cherrypick-robot/cherry-pick-2352-to-oadp-1.6
  - [`9fd5f0ad0e00`](https://github.com/openshift/oadp-operator/commit/9fd5f0ad0e00b1d3319506cab93ba5e40a9aeb74) feat: use velero SA and add bound-sa-token volume for KDM controller
  - [`f230e1d72446`](https://github.com/openshift/oadp-operator/commit/f230e1d72446943df368f79e9676cb407fbe4cf7) Merge pull request #2328 from openshift-cherrypick-robot/cherry-pick-2313-to-oadp-1.6
  - [`81f6fb533e36`](https://github.com/openshift/oadp-operator/commit/81f6fb533e367be554fe157c3536a7ed1c798d73) Merge pull request #2359 from openshift-cherrypick-robot/cherry-pick-2349-to-oadp-1.6
  - [`828d9bdcc890`](https://github.com/openshift/oadp-operator/commit/828d9bdcc890f643e532b8c490bc79b33d123c44) Merge pull request #2356 from openshift-cherrypick-robot/cherry-pick-2353-to-oadp-1.6
  - [`32d3dfb68062`](https://github.com/openshift/oadp-operator/commit/32d3dfb68062907832b3e4a3f010686811920743) add additive extraArgs for Velero server and node-agent (#2209)
  - [`02b36427ecfc`](https://github.com/openshift/oadp-operator/commit/02b36427ecfcad71d2ab9200f5b4d85957eda354) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`8f3badb4ff18`](https://github.com/openshift/oadp-operator/commit/8f3badb4ff1800e74af71ea8530f51b5b9c3316b) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`561e02dc2601`](https://github.com/openshift/oadp-operator/commit/561e02dc2601690bb02a9f1951efab855caddad8) feat: add Azure Workload Identity support to kubevirt-datamover controller
  - [`e6790c7ecb86`](https://github.com/openshift/oadp-operator/commit/e6790c7ecb86eef4e0e056a3fb315d83a0bb1c16) Merge pull request #2369 from openshift-cherrypick-robot/cherry-pick-2362-to-oadp-1.6
  - [`3899a7893140`](https://github.com/openshift/oadp-operator/commit/3899a7893140653bbfea97bae276ca2099b771f5) feat: expose staleDataUploadThreshold in DPA KubevirtDatamoverConfig
  - [`6b551aecebfc`](https://github.com/openshift/oadp-operator/commit/6b551aecebfc76eb24e42f4bce0c4af9c9c8a4b6) Merge pull request #2364 from openshift-cherrypick-robot/cherry-pick-2230-to-oadp-1.6
  - [`cf8a40ec286b`](https://github.com/openshift/oadp-operator/commit/cf8a40ec286b9a05ca2ff38f2d6c69089c40fe69) Merge pull request #2370 from openshift-cherrypick-robot/cherry-pick-2361-to-oadp-1.6
  - [`182d32c1bf08`](https://github.com/openshift/oadp-operator/commit/182d32c1bf08052fd68801b3bb6cb15daf15e7fd) fix: check errors.IsNotFound before failing DaemonSet delete in NodeAgent reconcile
  - [`1cd6a87f5a9d`](https://github.com/openshift/oadp-operator/commit/1cd6a87f5a9d396213f9d741901c37fe3ffe1266) Merge pull request #2206 from kaovilai/OADP-7943-fix-annotation-reconcile-1.6
  - [`e027a8c58cdf`](https://github.com/openshift/oadp-operator/commit/e027a8c58cdf204b6659a8d11e7762bedaca3ee0) PodResources must be complete for Velero parser
  - [`7112359060f1`](https://github.com/openshift/oadp-operator/commit/7112359060f14b6c71779214a93dcd166fffb515) Revise to prevent DPA Spec mutation
  - [`956cb0b5b376`](https://github.com/openshift/oadp-operator/commit/956cb0b5b37678cc855776ae9cbba1411dc42401) Add test of defaults due to more complex logic returning new object
  - [`6b06adb50329`](https://github.com/openshift/oadp-operator/commit/6b06adb50329431e9803c49a2174a88636891d63) revise to handle older and newer versions of PodResources with strings, unit test changes requested
  - [`86db6ebcb2de`](https://github.com/openshift/oadp-operator/commit/86db6ebcb2de0a74ec85b9f62e061976e1892b0b) resolve nits
  - [`34d4c4defcab`](https://github.com/openshift/oadp-operator/commit/34d4c4defcab0aa1f19b52c6b45de719b132bf08) Add multi-PVC VM e2e scaffolding for kubevirt-datamover
  - [`def860a70f1c`](https://github.com/openshift/oadp-operator/commit/def860a70f1c31d4a86cb29258fea15878e77be8) Add incremental-sequence e2e coverage for kubevirt-datamover
  - [`0a4bf826ce47`](https://github.com/openshift/oadp-operator/commit/0a4bf826ce4797fc23786a04e738bfa7de789b36) Fix CodeRabbit findings on incremental-sequence e2e coverage
  - [`079cbf7165c7`](https://github.com/openshift/oadp-operator/commit/079cbf7165c7ea56f8222894176862a3f5bc014a) Use utilruntime.Must for e2e scheme registration
  - [`b42d299a6589`](https://github.com/openshift/oadp-operator/commit/b42d299a65898a175fe29ff0566246a6d13d36c4) Fail explicitly when VMB.status.type is not yet populated
  - [`0b9bc823eff9`](https://github.com/openshift/oadp-operator/commit/0b9bc823eff97264aa0255959a018e95372b4fcb) Pin kubevirt-datamover-controller image to unmerged DataDownload PR
  - [`570552d5ce9d`](https://github.com/openshift/oadp-operator/commit/570552d5ce9d7cee5f11244c5b3fa051de913052) Add restore-from-CBT-backup e2e coverage, plus phase 4/5 scaffolds
  - [`a56401c260c1`](https://github.com/openshift/oadp-operator/commit/a56401c260c15a142ff5daa468ffcd9d4a79bd2c) Fix CodeRabbit findings: rollout check, checkpointName, image-override gate
  - [`9c4dca8a77ea`](https://github.com/openshift/oadp-operator/commit/9c4dca8a77ea046ed697c7be1084adf7a901383e) Sync kubevirt-datamover-controller RBAC for DataDownload/restore support
  - [`2df732467a8f`](https://github.com/openshift/oadp-operator/commit/2df732467a8fc5ba0010a85527f688cc09347e56) Add kubevirt#18724 VMB-finalizer workaround, fix VMB-status race, pin to plugin PR #44
  - [`523158c517a9`](https://github.com/openshift/oadp-operator/commit/523158c517a9e8ae6643a2f1bcf1bb263e9533c8) Regenerate bundle to fix RBAC drift from oadp-dev rebase conflict
  - [`b772c1f661e1`](https://github.com/openshift/oadp-operator/commit/b772c1f661e157a76f983a16e192768a977b1b1c) Grant update on kubevirt.io/virtualmachines for kdm-controller RBAC
  - [`63ff6023c7ac`](https://github.com/openshift/oadp-operator/commit/63ff6023c7ac9ecb59d4223a0bb4f4304c7c808d) Fix coderabbit findings in virt_helpers.go
  - [`5bad261833ae`](https://github.com/openshift/oadp-operator/commit/5bad261833ae93c81a6d1832de17c2972c11b729) Bump kubevirt-datamover-plugin digest to latest pr-44 build
  - [`c7c31ca15333`](https://github.com/openshift/oadp-operator/commit/c7c31ca153339522052073ba082671d831880f81) Assert Block volumeMode is actually exercised on CBT restore
  - [`0d2d2706766b`](https://github.com/openshift/oadp-operator/commit/0d2d2706766b2916b6553242c4f72dfe224770e8) Assert VM stays halted when its DataDownload is rejected
  - [`ae772766b602`](https://github.com/openshift/oadp-operator/commit/ae772766b6021f0528f09bcc4b0dd48f546866e1) Confirm kubevirt-datamover PVCs carry no spec.selector
  - [`87e55a086e7b`](https://github.com/openshift/oadp-operator/commit/87e55a086e7b094be6b23aaaef726521d4aa4f55) Bump plugin+controller digests to both PRs' latest tips
  - [`257454eab486`](https://github.com/openshift/oadp-operator/commit/257454eab48653349cddb28cc070aca60c9181ef) Add data-integrity checksum verification to CBT restore e2e, and #169 regression coverage
  - [`d2ee3c31f7e1`](https://github.com/openshift/oadp-operator/commit/d2ee3c31f7e181741c8288598e6785f507849331) Add useEmulation-based Fedora skip check for kubevirt-datamover CBT e2e
  - [`6021f83e4626`](https://github.com/openshift/oadp-operator/commit/6021f83e462646e8428c2010f4aff76437a734a2) Add incremental CBT restore data-integrity test via Alpine guest-exec
  - [`5a7caedc4982`](https://github.com/openshift/oadp-operator/commit/5a7caedc4982071ade7e33a7f67359cadb5f6987) Consolidate CBT restore data-integrity tests onto Alpine guest-exec fixture
  - [`f107a9b520bf`](https://github.com/openshift/oadp-operator/commit/f107a9b520bfec22641e47fdee7ace5483eb71ca) Promote Fedora CBT case from backup-only to full backup+restore test
  - [`cf0bebcab9f7`](https://github.com/openshift/oadp-operator/commit/cf0bebcab9f70adee503f34718ad939a4bf9d75f) Add TEST_VIRT_KDM to run only kubevirt-datamover-specific e2e specs
  - [`87aea12415a0`](https://github.com/openshift/oadp-operator/commit/87aea12415a0635da6780486349e442a1bbe5c90) Update kubevirt-datamover-controller test image to e66317e build
  - [`776d56e193e8`](https://github.com/openshift/oadp-operator/commit/776d56e193e8156e069a5536d9c0332471d188b8) Remove kubevirt-datamover plugin/controller test image overrides
  - [`a67b1ea30643`](https://github.com/openshift/oadp-operator/commit/a67b1ea30643571f89e97aeea30464545d946816) Address shubham-pampattiwar review feedback on PR #2350
  - [`9ec877f89b47`](https://github.com/openshift/oadp-operator/commit/9ec877f89b47c124d6b19d6b60c007c06f13701e) Add curl/git retry resilience to CI/dev tool fetches
  - [`e4ecba0772c6`](https://github.com/openshift/oadp-operator/commit/e4ecba0772c6a0f18ba231a73672664f689bd943) Fix silent retry-loop failure and harden checksum-helper pod name
  - [`0e8a216a03ed`](https://github.com/openshift/oadp-operator/commit/0e8a216a03ed2fbfb30f1a2916ba6bd7f2ce226e) Expose kubevirt-datamover --max-concurrent-data-movers via DPA CRD
  - [`1133d44c0ac3`](https://github.com/openshift/oadp-operator/commit/1133d44c0ac374047ded295669b5b74638d31748) Add e2e coverage for kubevirt-datamover max-concurrent-data-movers limiter
  - [`54949ba9d41c`](https://github.com/openshift/oadp-operator/commit/54949ba9d41cf5c7bd92a6c733e4aa6630e464a3) Hardcode kdm concurrency-limiter test image so Prow actually runs it
  - [`1829224b79a6`](https://github.com/openshift/oadp-operator/commit/1829224b79a677ff154458c8590d10ffde3836b8) Drop personal quay.io override, test against default kdm image
  - [`290ec487c729`](https://github.com/openshift/oadp-operator/commit/290ec487c729df25696bfd17c552fef6ce0d1a40) Merge pull request #2396 from redhat-chai-bot/cherry-pick-2350-oadp-1.6
  - [`f72da482f222`](https://github.com/openshift/oadp-operator/commit/f72da482f222199d1cc460023a575b22013e9f9c) Merge pull request #2393 from openshift-cherrypick-robot/cherry-pick-2385-to-oadp-1.6
  - [`a471adbd65b0`](https://github.com/openshift/oadp-operator/commit/a471adbd65b0b4eba5605c7429b5f62b958d0180) Bump CSV metadata to v1.6.2
  - [`5f76dac0b5ce`](https://github.com/openshift/oadp-operator/commit/5f76dac0b5ceb5d8ce30db196d503a9cfbeccfd5) Merge pull request #2374 from kaovilai/fix-nodeagent-daemonset-notfound-1.6
  - [`16f3955743b1`](https://github.com/openshift/oadp-operator/commit/16f3955743b18bb148e74cbd6e8e0305903032f4) Merge pull request #2401 from Joeavaikath/bump-csv-1.6.2
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `a512175613de` → `b85b84a03536`
  - [`a4338d1693ae`](https://github.com/migtools/oadp-non-admin/commit/a4338d1693ae5fa83d0bc18d1a7fa413beed7f45) Remove inactive users from OWNERS
  - [`b85b84a03536`](https://github.com/migtools/oadp-non-admin/commit/b85b84a03536990ef3c91482f7df12b6444a10a3) Merge pull request #371 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → `16f3955743b1`
  - [`4fed427d8e29`](https://github.com/openshift/oadp-operator/commit/4fed427d8e29fcf8d7ecae793fc858641c83b8be) OADP-7943: Fix DPA annotation changes not triggering reconciliation
  - [`7f8b0d7c56ee`](https://github.com/openshift/oadp-operator/commit/7f8b0d7c56ee38537157a0b79985e2db380fcdc2) fix(gcp): use errors.Is/As for GCS bucket not-found checks
  - [`d30031f450d1`](https://github.com/openshift/oadp-operator/commit/d30031f450d15936b27f61ee1846c4f22cc1f81c) Update e2e and kubevirt-dm design to use custom volume policy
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
  - [`b44e22d41cbf`](https://github.com/openshift/oadp-operator/commit/b44e22d41cbf5e5ab1b555980ea851f73883c921) Add startup probe to CLI and VMDP download servers
  - [`da882c3fb37c`](https://github.com/openshift/oadp-operator/commit/da882c3fb37c21cd89de4ecf9e5ee08bd9c3477c) Fix import shadowing lint error in CLI download controller tests
  - [`e2587845ec4b`](https://github.com/openshift/oadp-operator/commit/e2587845ec4b1754a3d213d0a964fcdc5e7fc563) Merge pull request #2327 from NicholasYancey/add-startup-probe-1.6
  - [`b20f052a4c79`](https://github.com/openshift/oadp-operator/commit/b20f052a4c796721e4c435ea3ba94de6629ad838) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`36d387321447`](https://github.com/openshift/oadp-operator/commit/36d387321447f1d703448748b1fd22813e9dfaaf) Merge pull request #2258 from openshift-cherrypick-robot/cherry-pick-2254-to-oadp-1.6
  - [`f309cf668117`](https://github.com/openshift/oadp-operator/commit/f309cf66811739b209b7e9915237759f12a763ec) Remove inactive users from OWNERS
  - [`fec1b2143c4b`](https://github.com/openshift/oadp-operator/commit/fec1b2143c4b9f44d390c7056ca4cfe6842f7258) Merge pull request #2342 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
  - [`645fbc598da9`](https://github.com/openshift/oadp-operator/commit/645fbc598da937c672d27a9bce2a0e73d06c7ffc) Add datadownloads RBAC to kubevirt-datamover ClusterRole
  - [`76d29d4a5a9d`](https://github.com/openshift/oadp-operator/commit/76d29d4a5a9d4664f01f13303432119c5eee2470) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`c18c5cee8dc8`](https://github.com/openshift/oadp-operator/commit/c18c5cee8dc82eb1135a19a0e5257a8bd9011b40) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`8d303c25bf0f`](https://github.com/openshift/oadp-operator/commit/8d303c25bf0f0788ae2bdf0dab4a24a70faefb12) Merge pull request #2354 from openshift-cherrypick-robot/cherry-pick-2352-to-oadp-1.6
  - [`9fd5f0ad0e00`](https://github.com/openshift/oadp-operator/commit/9fd5f0ad0e00b1d3319506cab93ba5e40a9aeb74) feat: use velero SA and add bound-sa-token volume for KDM controller
  - [`f230e1d72446`](https://github.com/openshift/oadp-operator/commit/f230e1d72446943df368f79e9676cb407fbe4cf7) Merge pull request #2328 from openshift-cherrypick-robot/cherry-pick-2313-to-oadp-1.6
  - [`81f6fb533e36`](https://github.com/openshift/oadp-operator/commit/81f6fb533e367be554fe157c3536a7ed1c798d73) Merge pull request #2359 from openshift-cherrypick-robot/cherry-pick-2349-to-oadp-1.6
  - [`828d9bdcc890`](https://github.com/openshift/oadp-operator/commit/828d9bdcc890f643e532b8c490bc79b33d123c44) Merge pull request #2356 from openshift-cherrypick-robot/cherry-pick-2353-to-oadp-1.6
  - [`32d3dfb68062`](https://github.com/openshift/oadp-operator/commit/32d3dfb68062907832b3e4a3f010686811920743) add additive extraArgs for Velero server and node-agent (#2209)
  - [`02b36427ecfc`](https://github.com/openshift/oadp-operator/commit/02b36427ecfcad71d2ab9200f5b4d85957eda354) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`8f3badb4ff18`](https://github.com/openshift/oadp-operator/commit/8f3badb4ff1800e74af71ea8530f51b5b9c3316b) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`561e02dc2601`](https://github.com/openshift/oadp-operator/commit/561e02dc2601690bb02a9f1951efab855caddad8) feat: add Azure Workload Identity support to kubevirt-datamover controller
  - [`e6790c7ecb86`](https://github.com/openshift/oadp-operator/commit/e6790c7ecb86eef4e0e056a3fb315d83a0bb1c16) Merge pull request #2369 from openshift-cherrypick-robot/cherry-pick-2362-to-oadp-1.6
  - [`3899a7893140`](https://github.com/openshift/oadp-operator/commit/3899a7893140653bbfea97bae276ca2099b771f5) feat: expose staleDataUploadThreshold in DPA KubevirtDatamoverConfig
  - [`6b551aecebfc`](https://github.com/openshift/oadp-operator/commit/6b551aecebfc76eb24e42f4bce0c4af9c9c8a4b6) Merge pull request #2364 from openshift-cherrypick-robot/cherry-pick-2230-to-oadp-1.6
  - [`cf8a40ec286b`](https://github.com/openshift/oadp-operator/commit/cf8a40ec286b9a05ca2ff38f2d6c69089c40fe69) Merge pull request #2370 from openshift-cherrypick-robot/cherry-pick-2361-to-oadp-1.6
  - [`182d32c1bf08`](https://github.com/openshift/oadp-operator/commit/182d32c1bf08052fd68801b3bb6cb15daf15e7fd) fix: check errors.IsNotFound before failing DaemonSet delete in NodeAgent reconcile
  - [`1cd6a87f5a9d`](https://github.com/openshift/oadp-operator/commit/1cd6a87f5a9d396213f9d741901c37fe3ffe1266) Merge pull request #2206 from kaovilai/OADP-7943-fix-annotation-reconcile-1.6
  - [`e027a8c58cdf`](https://github.com/openshift/oadp-operator/commit/e027a8c58cdf204b6659a8d11e7762bedaca3ee0) PodResources must be complete for Velero parser
  - [`7112359060f1`](https://github.com/openshift/oadp-operator/commit/7112359060f14b6c71779214a93dcd166fffb515) Revise to prevent DPA Spec mutation
  - [`956cb0b5b376`](https://github.com/openshift/oadp-operator/commit/956cb0b5b37678cc855776ae9cbba1411dc42401) Add test of defaults due to more complex logic returning new object
  - [`6b06adb50329`](https://github.com/openshift/oadp-operator/commit/6b06adb50329431e9803c49a2174a88636891d63) revise to handle older and newer versions of PodResources with strings, unit test changes requested
  - [`86db6ebcb2de`](https://github.com/openshift/oadp-operator/commit/86db6ebcb2de0a74ec85b9f62e061976e1892b0b) resolve nits
  - [`34d4c4defcab`](https://github.com/openshift/oadp-operator/commit/34d4c4defcab0aa1f19b52c6b45de719b132bf08) Add multi-PVC VM e2e scaffolding for kubevirt-datamover
  - [`def860a70f1c`](https://github.com/openshift/oadp-operator/commit/def860a70f1c31d4a86cb29258fea15878e77be8) Add incremental-sequence e2e coverage for kubevirt-datamover
  - [`0a4bf826ce47`](https://github.com/openshift/oadp-operator/commit/0a4bf826ce4797fc23786a04e738bfa7de789b36) Fix CodeRabbit findings on incremental-sequence e2e coverage
  - [`079cbf7165c7`](https://github.com/openshift/oadp-operator/commit/079cbf7165c7ea56f8222894176862a3f5bc014a) Use utilruntime.Must for e2e scheme registration
  - [`b42d299a6589`](https://github.com/openshift/oadp-operator/commit/b42d299a65898a175fe29ff0566246a6d13d36c4) Fail explicitly when VMB.status.type is not yet populated
  - [`0b9bc823eff9`](https://github.com/openshift/oadp-operator/commit/0b9bc823eff97264aa0255959a018e95372b4fcb) Pin kubevirt-datamover-controller image to unmerged DataDownload PR
  - [`570552d5ce9d`](https://github.com/openshift/oadp-operator/commit/570552d5ce9d7cee5f11244c5b3fa051de913052) Add restore-from-CBT-backup e2e coverage, plus phase 4/5 scaffolds
  - [`a56401c260c1`](https://github.com/openshift/oadp-operator/commit/a56401c260c15a142ff5daa468ffcd9d4a79bd2c) Fix CodeRabbit findings: rollout check, checkpointName, image-override gate
  - [`9c4dca8a77ea`](https://github.com/openshift/oadp-operator/commit/9c4dca8a77ea046ed697c7be1084adf7a901383e) Sync kubevirt-datamover-controller RBAC for DataDownload/restore support
  - [`2df732467a8f`](https://github.com/openshift/oadp-operator/commit/2df732467a8fc5ba0010a85527f688cc09347e56) Add kubevirt#18724 VMB-finalizer workaround, fix VMB-status race, pin to plugin PR #44
  - [`523158c517a9`](https://github.com/openshift/oadp-operator/commit/523158c517a9e8ae6643a2f1bcf1bb263e9533c8) Regenerate bundle to fix RBAC drift from oadp-dev rebase conflict
  - [`b772c1f661e1`](https://github.com/openshift/oadp-operator/commit/b772c1f661e157a76f983a16e192768a977b1b1c) Grant update on kubevirt.io/virtualmachines for kdm-controller RBAC
  - [`63ff6023c7ac`](https://github.com/openshift/oadp-operator/commit/63ff6023c7ac9ecb59d4223a0bb4f4304c7c808d) Fix coderabbit findings in virt_helpers.go
  - [`5bad261833ae`](https://github.com/openshift/oadp-operator/commit/5bad261833ae93c81a6d1832de17c2972c11b729) Bump kubevirt-datamover-plugin digest to latest pr-44 build
  - [`c7c31ca15333`](https://github.com/openshift/oadp-operator/commit/c7c31ca153339522052073ba082671d831880f81) Assert Block volumeMode is actually exercised on CBT restore
  - [`0d2d2706766b`](https://github.com/openshift/oadp-operator/commit/0d2d2706766b2916b6553242c4f72dfe224770e8) Assert VM stays halted when its DataDownload is rejected
  - [`ae772766b602`](https://github.com/openshift/oadp-operator/commit/ae772766b6021f0528f09bcc4b0dd48f546866e1) Confirm kubevirt-datamover PVCs carry no spec.selector
  - [`87e55a086e7b`](https://github.com/openshift/oadp-operator/commit/87e55a086e7b094be6b23aaaef726521d4aa4f55) Bump plugin+controller digests to both PRs' latest tips
  - [`257454eab486`](https://github.com/openshift/oadp-operator/commit/257454eab48653349cddb28cc070aca60c9181ef) Add data-integrity checksum verification to CBT restore e2e, and #169 regression coverage
  - [`d2ee3c31f7e1`](https://github.com/openshift/oadp-operator/commit/d2ee3c31f7e181741c8288598e6785f507849331) Add useEmulation-based Fedora skip check for kubevirt-datamover CBT e2e
  - [`6021f83e4626`](https://github.com/openshift/oadp-operator/commit/6021f83e462646e8428c2010f4aff76437a734a2) Add incremental CBT restore data-integrity test via Alpine guest-exec
  - [`5a7caedc4982`](https://github.com/openshift/oadp-operator/commit/5a7caedc4982071ade7e33a7f67359cadb5f6987) Consolidate CBT restore data-integrity tests onto Alpine guest-exec fixture
  - [`f107a9b520bf`](https://github.com/openshift/oadp-operator/commit/f107a9b520bfec22641e47fdee7ace5483eb71ca) Promote Fedora CBT case from backup-only to full backup+restore test
  - [`cf0bebcab9f7`](https://github.com/openshift/oadp-operator/commit/cf0bebcab9f70adee503f34718ad939a4bf9d75f) Add TEST_VIRT_KDM to run only kubevirt-datamover-specific e2e specs
  - [`87aea12415a0`](https://github.com/openshift/oadp-operator/commit/87aea12415a0635da6780486349e442a1bbe5c90) Update kubevirt-datamover-controller test image to e66317e build
  - [`776d56e193e8`](https://github.com/openshift/oadp-operator/commit/776d56e193e8156e069a5536d9c0332471d188b8) Remove kubevirt-datamover plugin/controller test image overrides
  - [`a67b1ea30643`](https://github.com/openshift/oadp-operator/commit/a67b1ea30643571f89e97aeea30464545d946816) Address shubham-pampattiwar review feedback on PR #2350
  - [`9ec877f89b47`](https://github.com/openshift/oadp-operator/commit/9ec877f89b47c124d6b19d6b60c007c06f13701e) Add curl/git retry resilience to CI/dev tool fetches
  - [`e4ecba0772c6`](https://github.com/openshift/oadp-operator/commit/e4ecba0772c6a0f18ba231a73672664f689bd943) Fix silent retry-loop failure and harden checksum-helper pod name
  - [`0e8a216a03ed`](https://github.com/openshift/oadp-operator/commit/0e8a216a03ed2fbfb30f1a2916ba6bd7f2ce226e) Expose kubevirt-datamover --max-concurrent-data-movers via DPA CRD
  - [`1133d44c0ac3`](https://github.com/openshift/oadp-operator/commit/1133d44c0ac374047ded295669b5b74638d31748) Add e2e coverage for kubevirt-datamover max-concurrent-data-movers limiter
  - [`54949ba9d41c`](https://github.com/openshift/oadp-operator/commit/54949ba9d41cf5c7bd92a6c733e4aa6630e464a3) Hardcode kdm concurrency-limiter test image so Prow actually runs it
  - [`1829224b79a6`](https://github.com/openshift/oadp-operator/commit/1829224b79a677ff154458c8590d10ffde3836b8) Drop personal quay.io override, test against default kdm image
  - [`290ec487c729`](https://github.com/openshift/oadp-operator/commit/290ec487c729df25696bfd17c552fef6ce0d1a40) Merge pull request #2396 from redhat-chai-bot/cherry-pick-2350-oadp-1.6
  - [`f72da482f222`](https://github.com/openshift/oadp-operator/commit/f72da482f222199d1cc460023a575b22013e9f9c) Merge pull request #2393 from openshift-cherrypick-robot/cherry-pick-2385-to-oadp-1.6
  - [`a471adbd65b0`](https://github.com/openshift/oadp-operator/commit/a471adbd65b0b4eba5605c7429b5f62b958d0180) Bump CSV metadata to v1.6.2
  - [`5f76dac0b5ce`](https://github.com/openshift/oadp-operator/commit/5f76dac0b5ceb5d8ce30db196d503a9cfbeccfd5) Merge pull request #2374 from kaovilai/fix-nodeagent-daemonset-notfound-1.6
  - [`16f3955743b1`](https://github.com/openshift/oadp-operator/commit/16f3955743b18bb148e74cbd6e8e0305903032f4) Merge pull request #2401 from Joeavaikath/bump-csv-1.6.2
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `37185892c605` → `7af7b5bbf269`
  - [`61c7dd73350f`](https://github.com/migtools/kubevirt-datamover-controller/commit/61c7dd73350fba204c959acd75f76d0511174e1b) UPSTREAM: <drop>: Updating go modules
  - [`5aa68a3b0bae`](https://github.com/migtools/kubevirt-datamover-controller/commit/5aa68a3b0bae2341f6c340a7aee0de791cc191ed) Merge pull request #36 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`b6c57ed1ba22`](https://github.com/migtools/kubevirt-datamover-controller/commit/b6c57ed1ba22c12c983d883874e1113a06138d2b) first pass at konflux.dockerfile
  - [`41442b69a3a8`](https://github.com/migtools/kubevirt-datamover-controller/commit/41442b69a3a8810599b9628e2b69e340daf9226f) fix: update Go toolchain to 1.25.8 and bump golang.org/x/* deps for CVE fixes
  - [`8a9a752f8f3e`](https://github.com/migtools/kubevirt-datamover-controller/commit/8a9a752f8f3eb152da449c57f575360f3e544cac) fix: upgrade actions/setup-go to v6 for toolchain directive support
  - [`e07bb531b5be`](https://github.com/migtools/kubevirt-datamover-controller/commit/e07bb531b5be002d05c78d4b810775571803980e) Merge pull request #37 from weshayutin/konfluxdockerfile16
  - [`4dcfe6dd2a40`](https://github.com/migtools/kubevirt-datamover-controller/commit/4dcfe6dd2a40aa6871e7ce1dc7e2a3122e844dcc) Merge pull request #39 from kaovilai/oadp-1.6
  - [`08479c869716`](https://github.com/migtools/kubevirt-datamover-controller/commit/08479c86971663c0815378638948959eefa8e36d) UPSTREAM: <drop>: Updating go modules
  - [`4ef956e18201`](https://github.com/migtools/kubevirt-datamover-controller/commit/4ef956e18201bf7ffbc0edc64fb8460ba5fd6e92) Merge pull request #48 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`30652da351f2`](https://github.com/migtools/kubevirt-datamover-controller/commit/30652da351f2c807aec9bb3f931768e288005ce7) fix: stop deleting VMBT between backups to preserve checkpoint chain
  - [`713f8088b094`](https://github.com/migtools/kubevirt-datamover-controller/commit/713f8088b094e92acb3094301bde38b7422493e2) Merge pull request #51 from openshift-cherrypick-robot/cherry-pick-49-to-oadp-1.6
  - [`5e1cd00d41f3`](https://github.com/migtools/kubevirt-datamover-controller/commit/5e1cd00d41f32999da8c0b1a56b129fda2e93d37) feat: Add PVC storage request sizes to checkpoint entries
  - [`54bbffe3c2bd`](https://github.com/migtools/kubevirt-datamover-controller/commit/54bbffe3c2bd5498f5fe5a7d970dd7bad841b07b) feat: Add GetVolumeMapForVm and refactor volume PVC extraction
  - [`619f81ad5134`](https://github.com/migtools/kubevirt-datamover-controller/commit/619f81ad513424ba1950615481afb243b90caa48) fix: Resolve PVC names from VM volume map
  - [`05dd240d4add`](https://github.com/migtools/kubevirt-datamover-controller/commit/05dd240d4add63dda59c1615adba28bb06bbb7fb) update pull policy for mover pod, fix apiserver calls
  - [`7b8069414ea3`](https://github.com/migtools/kubevirt-datamover-controller/commit/7b8069414ea3c1219d7083508454f7391ba25cd8) fixed tests
  - [`81c464f259d9`](https://github.com/migtools/kubevirt-datamover-controller/commit/81c464f259d939e3e41fe7a4150f52ff96053e94) lint/gofmt
  - [`3348f3e5453a`](https://github.com/migtools/kubevirt-datamover-controller/commit/3348f3e5453a72aa6169694dcbc606a3b471ac5d) refactor: Extract common scheme setup into getTestScheme helper func
  - [`f1789f73f363`](https://github.com/migtools/kubevirt-datamover-controller/commit/f1789f73f36312d63348b1aadd20ace5ed69fc87) refactor: Extract common client object setup into test helper func
  - [`4034d10955f7`](https://github.com/migtools/kubevirt-datamover-controller/commit/4034d10955f71a9a3c0e0b6a2e8000e075cbb7c2) test: Add storage requests to test PVCs
  - [`195000090a5b`](https://github.com/migtools/kubevirt-datamover-controller/commit/195000090a5b697b057803b9dac4ecf5b66fa96f) error out if pvc size is missing
  - [`1458f72ecc67`](https://github.com/migtools/kubevirt-datamover-controller/commit/1458f72ecc674986491bfa8ae1108a5028f3c71e) lint fix
  - [`0f8814dbb0ac`](https://github.com/migtools/kubevirt-datamover-controller/commit/0f8814dbb0ac2a345bf1a7d1098b319798bf8a30) test: Configure VM volumes in getTestClientObjects
  - [`2ff1ad566549`](https://github.com/migtools/kubevirt-datamover-controller/commit/2ff1ad5665495383d31b11e4b34a53f7ecfd1121) error out if no pvc for volume
  - [`d7dad575a3cc`](https://github.com/migtools/kubevirt-datamover-controller/commit/d7dad575a3cc36ae4cecb79458beff3e936ab758) Merge pull request #58 from openshift-cherrypick-robot/cherry-pick-54-to-oadp-1.6
  - [`1151c25b8193`](https://github.com/migtools/kubevirt-datamover-controller/commit/1151c25b8193c67a0fdb00b77aee41e2f40bed47) fix: detect VMB failure when Done=True and size temp PVC from source disk
  - [`9f9b58c71b52`](https://github.com/migtools/kubevirt-datamover-controller/commit/9f9b58c71b52c28a67ad10e6a3b54634fd58e105) fix: add 20% overhead to backup PVC sizing and comprehensive tests
  - [`c027bb4347a1`](https://github.com/migtools/kubevirt-datamover-controller/commit/c027bb4347a1d0db0987eebc9cf0e194243ee463) fix: sum multi-disk PVC capacities and fail on missing PVCs
  - [`7a31b4332ba6`](https://github.com/migtools/kubevirt-datamover-controller/commit/7a31b4332ba61c9782c62d5a549afbed056d4453) fix: fail DataUpload on NotFound PVC and abort on partial VM sizing
  - [`078320a198ab`](https://github.com/migtools/kubevirt-datamover-controller/commit/078320a198abb5a8971879d6f011048c28541e8d) Merge pull request #62 from openshift-cherrypick-robot/cherry-pick-61-to-oadp-1.6
  - [`8a0e4f99b439`](https://github.com/migtools/kubevirt-datamover-controller/commit/8a0e4f99b439dd2d97d93fd35b02e1fb73cd1100) feat: add --max-incremental-backups flag to cap incremental chain length
  - [`237eab19de72`](https://github.com/migtools/kubevirt-datamover-controller/commit/237eab19de72ee8ebceb724c2fc84880088f209e) fix: reject negative --max-incremental-backups values
  - [`e770f0379509`](https://github.com/migtools/kubevirt-datamover-controller/commit/e770f0379509e7f62f3f8facf6abdf2cc8c35562) Merge pull request #65 from openshift-cherrypick-robot/cherry-pick-59-to-oadp-1.6
  - [`70ad6c6a37ae`](https://github.com/migtools/kubevirt-datamover-controller/commit/70ad6c6a37ae1ce9b179589a33833f57167845d3) fix: replace custom AWS credential parser with SDK's built-in parser
  - [`f55addfcfd7d`](https://github.com/migtools/kubevirt-datamover-controller/commit/f55addfcfd7deceb71bf4ca244a9e1394e0246c8) test: add InitObjectStore end-to-end tests for CredentialsData path
  - [`53ea0a50679d`](https://github.com/migtools/kubevirt-datamover-controller/commit/53ea0a50679d76c7045784726f19bf7c3f5f8465) Merge pull request #68 from openshift-cherrypick-robot/cherry-pick-66-to-oadp-1.6
  - [`5e52f2d425a6`](https://github.com/migtools/kubevirt-datamover-controller/commit/5e52f2d425a6c0f16f8b4327ab38c9292034d589) UPSTREAM: <drop>: Updating go modules
  - [`383f31c813ec`](https://github.com/migtools/kubevirt-datamover-controller/commit/383f31c813ec8671124733a5e3967e8c0f968870) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`95582f054e18`](https://github.com/migtools/kubevirt-datamover-controller/commit/95582f054e1834713f2f253ed42340e58f42d7a9) Merge pull request #67 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`58c5bb527911`](https://github.com/migtools/kubevirt-datamover-controller/commit/58c5bb527911f00d9522990828218599b1a50189) [oadp-1.6] feat: support S3-compatible storage providers (s3Url, s3ForcePathStyle, caCert) (#76)
  - [`908b6d5101c7`](https://github.com/migtools/kubevirt-datamover-controller/commit/908b6d5101c711c7db303cb8965720d2f37ae9ca) UPSTREAM: <drop>: Updating go modules (#78)
  - [`b962cc4ea2a7`](https://github.com/migtools/kubevirt-datamover-controller/commit/b962cc4ea2a73f713693e756492155b22fa2bfef) refactor: Move object store initialization logic to uploader package
  - [`798dcf1de702`](https://github.com/migtools/kubevirt-datamover-controller/commit/798dcf1de702bb55bf2fe7735c2e4b167b8ca781) fix: Update KubeVirtDataUpload tests to use uploader.GetCredentialsFromBSL
  - [`10436c04c8bd`](https://github.com/migtools/kubevirt-datamover-controller/commit/10436c04c8bd336539c7acb344034c08676cd768) update tests for refactor
  - [`f0039cd6305f`](https://github.com/migtools/kubevirt-datamover-controller/commit/f0039cd6305f47c2ae180c6d802ac119741e478d) feat: Expose object store byte operations and refactor callers
  - [`82605de78cf7`](https://github.com/migtools/kubevirt-datamover-controller/commit/82605de78cf7173d49d014a12a667e458587ac23) refactor: Call exported GetObjectBytes function
  - [`4c3123718f0f`](https://github.com/migtools/kubevirt-datamover-controller/commit/4c3123718f0f8ca7f5bd244d36d36bf118b4e5ae) remove unused imports
  - [`e7792bea1596`](https://github.com/migtools/kubevirt-datamover-controller/commit/e7792bea15964031304c6a0c04ea57f2d0c82584) higher level API calls for updating s3 artifacts
  - [`10e123371dfd`](https://github.com/migtools/kubevirt-datamover-controller/commit/10e123371dfda7bfaef0115551b67cb3192353f0) remove unused return val from GetVMBackupManifest
  - [`5c78a9d3372a`](https://github.com/migtools/kubevirt-datamover-controller/commit/5c78a9d3372accd988a31389dbd58063e9f61b6f) refactor: Simplify CheckpointChain to string slice
  - [`422f54477a47`](https://github.com/migtools/kubevirt-datamover-controller/commit/422f54477a47b37f23881c6bd7901f7f75d68bb2) feat: Add CheckpointIDs function to extract IDs
  - [`162f896117cf`](https://github.com/migtools/kubevirt-datamover-controller/commit/162f896117cf8371c2c84dfd84e1d8c8d94c75e8) updating VMBackupManifest checkpointChain
  - [`38ce5ca22deb`](https://github.com/migtools/kubevirt-datamover-controller/commit/38ce5ca22debdf8c002ce3919daf11d6ce05097c) allow for deleting qcow files
  - [`b3d1e41a68ad`](https://github.com/migtools/kubevirt-datamover-controller/commit/b3d1e41a68adc4540b650a741ccd5e9c9eaca8b0) fix lint
  - [`4b1b4d032a2d`](https://github.com/migtools/kubevirt-datamover-controller/commit/4b1b4d032a2d66e9402932d80b6cd82e88d740bc) fixed arg ordering bug
  - [`dafeea876dc9`](https://github.com/migtools/kubevirt-datamover-controller/commit/dafeea876dc96568ecc15d31fb4668b803399c97) fixed another arg ordering bug
  - [`91db1b069efd`](https://github.com/migtools/kubevirt-datamover-controller/commit/91db1b069efdcc3c01d37126da14462d63ceab8b) fixed param ordering again
  - [`a73f702a5e24`](https://github.com/migtools/kubevirt-datamover-controller/commit/a73f702a5e24a9ed1eceed79d2947ba3fbf217f3) fixed copy-paste typos
  - [`6244a0728974`](https://github.com/migtools/kubevirt-datamover-controller/commit/6244a0728974ae9bcf92e0f2d19c5f1dab0c1c86) fixed some git merge errors
  - [`2fdee3a7ba35`](https://github.com/migtools/kubevirt-datamover-controller/commit/2fdee3a7ba35fd196c1a93dac47eec633312661b) don't swallow parse errors
  - [`04a0c19720be`](https://github.com/migtools/kubevirt-datamover-controller/commit/04a0c19720be3ed6d4f744dbea7c6857e9d61161) UPSTREAM: <drop>: Updating go modules
  - [`9169b8d1bbfb`](https://github.com/migtools/kubevirt-datamover-controller/commit/9169b8d1bbfbf7427e33f4583b38d22fbc257520) Merge pull request #80 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`ed5a0ef8193a`](https://github.com/migtools/kubevirt-datamover-controller/commit/ed5a0ef8193a6a1fc17de3d3dfe6305041be0553) UPSTREAM: <drop>: Updating go modules
  - [`2047892922b7`](https://github.com/migtools/kubevirt-datamover-controller/commit/2047892922b7b2ddbe231e933712023ac532afa4) Merge pull request #81 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`97ff8e732489`](https://github.com/migtools/kubevirt-datamover-controller/commit/97ff8e732489dcfb1b8c9ca99f7038f56b1abbd7) Merge branch 'oadp-1.6' into cherry-pick-70-to-oadp-1.6
  - [`779bb0664fac`](https://github.com/migtools/kubevirt-datamover-controller/commit/779bb0664fac565cb6073e8e7b3a64cb3cc1eb6f) Merge pull request #79 from openshift-cherrypick-robot/cherry-pick-70-to-oadp-1.6
  - [`f18c6633dde7`](https://github.com/migtools/kubevirt-datamover-controller/commit/f18c6633dde7ff5d4bb678c37cf2542b294cb62a) UPSTREAM: <drop>: Updating go modules
  - [`d4dbe0886746`](https://github.com/migtools/kubevirt-datamover-controller/commit/d4dbe0886746416dac2ff6add3beed5d991c291d) Detect backup type mismatch and mark superseded S3 checkpoint entries
  - [`882e6c54ddbf`](https://github.com/migtools/kubevirt-datamover-controller/commit/882e6c54ddbf51db24c9fbb8843f216a04f8651b) Fix gofmt alignment in pod_builder.go and types.go
  - [`39414991e481`](https://github.com/migtools/kubevirt-datamover-controller/commit/39414991e481f7a0cfe00b51d950174e5a9bdb2f) Remove Superseded field and datamover-side plumbing
  - [`9d36192c708d`](https://github.com/migtools/kubevirt-datamover-controller/commit/9d36192c708d1aab8aa4642c896a1506d5e15ad4) Fix gofmt alignment in controller and run.go
  - [`1999135b4794`](https://github.com/migtools/kubevirt-datamover-controller/commit/1999135b479434aab7e76b5cb4d9e7f20a47758c) Use case-insensitive comparison for backup type mismatch detection
  - [`78bd83bfd3ed`](https://github.com/migtools/kubevirt-datamover-controller/commit/78bd83bfd3edf5d28f6e0be285848a879d3a1480) Merge pull request #85 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`5dda52e244e8`](https://github.com/migtools/kubevirt-datamover-controller/commit/5dda52e244e8064237795821fcfb5fb3db838c7f) UPSTREAM: <drop>: Updating go modules
  - [`7c47cee237cd`](https://github.com/migtools/kubevirt-datamover-controller/commit/7c47cee237cdb9b3933119ac787774781a0c3e2e) Merge pull request #89 from openshift-cherrypick-robot/cherry-pick-82-to-oadp-1.6
  - [`4097f9e9ddc3`](https://github.com/migtools/kubevirt-datamover-controller/commit/4097f9e9ddc348a8bd980b66e7e8a477dbb82871) Merge pull request #90 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`ae1169a17a20`](https://github.com/migtools/kubevirt-datamover-controller/commit/ae1169a17a20ab2d0e33191b22e42aad3e71396f) UPSTREAM: <drop>: Updating go modules
  - [`347909007cb4`](https://github.com/migtools/kubevirt-datamover-controller/commit/347909007cb4f63af3574c5aad155dade2dde7da) Merge pull request #93 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`dc980d43dd04`](https://github.com/migtools/kubevirt-datamover-controller/commit/dc980d43dd04b7a7684dc0b0c30ab3d3b6b46258) UPSTREAM: <drop>: Updating go modules
  - [`0258f59b50f1`](https://github.com/migtools/kubevirt-datamover-controller/commit/0258f59b50f1c090738c51daa809af320ba8bc66) Merge pull request #94 from oadp-rebasebot/rebase-bot-oadp-1.6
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
  - [`50a76b5b76d8`](https://github.com/migtools/kubevirt-datamover-controller/commit/50a76b5b76d810ee2103c7dc96350e20ccee6095) Issue #95: Add GCP Cloud Storage support (#134)
  - [`50bba63681a3`](https://github.com/migtools/kubevirt-datamover-controller/commit/50bba63681a3319e8be1b32975fe6a56fbe4dd70) Bump GitHub Actions to node24 runtime versions
  - [`f968d516c469`](https://github.com/migtools/kubevirt-datamover-controller/commit/f968d516c4699b9e6435d1666d22f2db92c1bf1d) fix: bump Dockerfile builder to golang:1.26
  - [`423ea904f183`](https://github.com/migtools/kubevirt-datamover-controller/commit/423ea904f183dd5e4c69e303354adb62a20257f4) Merge pull request #139 from shubham-pampattiwar/cherry-pick-134-to-oadp-1.6
  - [`782a46a1d534`](https://github.com/migtools/kubevirt-datamover-controller/commit/782a46a1d534be8792dfe1181732d840fe72a2ef) feat: implement downloader runtime for VM restore (issue #73 Phase 2)
  - [`61f8add93545`](https://github.com/migtools/kubevirt-datamover-controller/commit/61f8add935456f28c143b83da657e036c2f0e4a2) Merge pull request #148 from openshift-cherrypick-robot/cherry-pick-115-to-oadp-1.6
  - [`763bcf2f538e`](https://github.com/migtools/kubevirt-datamover-controller/commit/763bcf2f538eff1cb78b41ffd4da901dd8934d9b) feat: add AzureObjectStore implementation and tests
  - [`601cab28e6b1`](https://github.com/migtools/kubevirt-datamover-controller/commit/601cab28e6b1f52bf30f2ae5911f93f4b84f74d1) Updated to fix ai-generated code
  - [`e9eaf93cd00f`](https://github.com/migtools/kubevirt-datamover-controller/commit/e9eaf93cd00fe256789b1431e87c935fd7d6724d) fix: update Azure storage account key environment variables
  - [`c23b879bdfb1`](https://github.com/migtools/kubevirt-datamover-controller/commit/c23b879bdfb165e6cafadfa4a3715b96c8bd4015) refactor: use Velero's azure.NewStorageClient in AzureObjectStore
  - [`87a3364725e2`](https://github.com/migtools/kubevirt-datamover-controller/commit/87a3364725e246c34536442298cd231044e682e7) style: remove trailing whitespace in azure_objectstore.go
  - [`b609d2f7dd86`](https://github.com/migtools/kubevirt-datamover-controller/commit/b609d2f7dd86a7e76f24ab953fcbbc55de5d0608) fix: populate required Azure storage config for Velero client
  - [`d9d195bf73e7`](https://github.com/migtools/kubevirt-datamover-controller/commit/d9d195bf73e7d449f978a87beacef5e902cf43aa) go mod tidy
  - [`1afb733f5dfa`](https://github.com/migtools/kubevirt-datamover-controller/commit/1afb733f5dfa69ea30cbcacd268aa8eb063f73fb) fix: set AZURE_CREDENTIALS_FILE env var and add newline to test data
  - [`642fe463e90f`](https://github.com/migtools/kubevirt-datamover-controller/commit/642fe463e90fc985c692f2bcb6f190604e74fb56) feat: add Azure-specific config fields to BSL and Uploader configs
  - [`1e6924813926`](https://github.com/migtools/kubevirt-datamover-controller/commit/1e69248139268b9032974b43a137f50a0fd17dc3) feat: add Azure-specific environment variables and pod config fields
  - [`2f3057ccce08`](https://github.com/migtools/kubevirt-datamover-controller/commit/2f3057ccce08f4c23f11bc410260e5bdcf35b204) style: fix indentation in evaluateVMBackupStatus
  - [`2bf9a94a5ab8`](https://github.com/migtools/kubevirt-datamover-controller/commit/2bf9a94a5ab8c682ccc00804b2f732429906792c) feat: add BSLStorageAccountKeyEnvVar to Azure config
  - [`5ff485694880`](https://github.com/migtools/kubevirt-datamover-controller/commit/5ff485694880a5dae98583041413a2feed287bfc) test: update Azure object store tests for new config fields
  - [`9f603ea40676`](https://github.com/migtools/kubevirt-datamover-controller/commit/9f603ea40676078f5d8e57cd3ac212da7249924b) removed unnecessary block
  - [`811462516fc4`](https://github.com/migtools/kubevirt-datamover-controller/commit/811462516fc4c8be09e40926b2cd0fabc79cd074) fixed tests
  - [`ac3413787e13`](https://github.com/migtools/kubevirt-datamover-controller/commit/ac3413787e1351e46169a49442f690a5beb05554) feat: add storageAccountURI and activeDirectoryAuthorityURI to Azure config
  - [`21a1dec3430f`](https://github.com/migtools/kubevirt-datamover-controller/commit/21a1dec3430f8a4c6ad24efbd91c9897e02ba6a6) removed unneeded code block
  - [`e0957ecbe71b`](https://github.com/migtools/kubevirt-datamover-controller/commit/e0957ecbe71b379b96949fc83eaabff8aa0643d1) fix: resolve make lint errors in azure objectstore
  - [`e3886d8a2a9b`](https://github.com/migtools/kubevirt-datamover-controller/commit/e3886d8a2a9bbfc55d5e467ab67a6ceb52868233) style: fix lint errors for goconst and long lines
  - [`23189c148f29`](https://github.com/migtools/kubevirt-datamover-controller/commit/23189c148f29bb5ea1ea03e202923a0081717183) fix: resolve remaining lint errors in azure objectstore
  - [`3d154ded56a5`](https://github.com/migtools/kubevirt-datamover-controller/commit/3d154ded56a558fe48257cb69962fa0dc43df342) post-rebase fixes
  - [`cd6696614bc3`](https://github.com/migtools/kubevirt-datamover-controller/commit/cd6696614bc3703d7a0120555999f15bcb154c54) [oadp-1.6] Fix lint for golangci-lint v2.12.2
  - [`f7e901db3a27`](https://github.com/migtools/kubevirt-datamover-controller/commit/f7e901db3a27d45956e8188aab3783f67d90d17b) Merge pull request #143 from redhat-chai-bot/bump-gha-node20-oadp-1.6
  - [`55cdd9950a8f`](https://github.com/migtools/kubevirt-datamover-controller/commit/55cdd9950a8f4e2ad54fa66e9b7ab35b50541b9b) Merge pull request #150 from openshift-cherrypick-robot/cherry-pick-131-to-oadp-1.6
  - [`cdd4c659ee2e`](https://github.com/migtools/kubevirt-datamover-controller/commit/cdd4c659ee2e8190797edaad319dc614e4e62ce4) Merge pull request #151 from shubham-pampattiwar/fix-lint-workflow-oadp-1.6
  - [`3717b62b4acf`](https://github.com/migtools/kubevirt-datamover-controller/commit/3717b62b4acf9ea329c3299ed9ddc40af464f8fd) Remove inactive users from OWNERS
  - [`cf83872176c7`](https://github.com/migtools/kubevirt-datamover-controller/commit/cf83872176c733060079af2e0a086d829d77dc39) Merge pull request #157 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
  - [`fc36b006ef41`](https://github.com/migtools/kubevirt-datamover-controller/commit/fc36b006ef41c4380a6d19d4b8ee9542d2794376) feat: add bound-sa-token projected volume to datamover pod for STS auth
  - [`788c085290dc`](https://github.com/migtools/kubevirt-datamover-controller/commit/788c085290dc6a45313d058e224ee3ca300a0344) Merge pull request #161 from openshift-cherrypick-robot/cherry-pick-158-to-oadp-1.6
  - [`d894b59bf912`](https://github.com/migtools/kubevirt-datamover-controller/commit/d894b59bf9120b525e01d9fa628e42ca584900cb) fix: handle hyphenated disk names in extractDiskName
  - [`84a419d98280`](https://github.com/migtools/kubevirt-datamover-controller/commit/84a419d9828050e4d86e68f9f37c5f8c36044ebd) fix: resolve lint failures (gofmt, gocyclo)
  - [`3d9cb42bf081`](https://github.com/migtools/kubevirt-datamover-controller/commit/3d9cb42bf081f14c75dbeb18f2b1e35ef7723e20) feat: inject Azure Workload Identity env vars into datamover pods
  - [`8f38716c9631`](https://github.com/migtools/kubevirt-datamover-controller/commit/8f38716c9631083a8b90d2a4397b01735a90fe9b) Merge pull request #176 from openshift-cherrypick-robot/cherry-pick-173-to-oadp-1.6
  - [`465a60ad2a80`](https://github.com/migtools/kubevirt-datamover-controller/commit/465a60ad2a80e67d5810fdec02b1045d70cf998a) fix: delete VMB on genuine DataUpload Failed transition
  - [`bc700337d546`](https://github.com/migtools/kubevirt-datamover-controller/commit/bc700337d546c0786c56c21181c13057118daf6e) test: verify VMB cleanup on Failed only targets the owning DataUpload
  - [`b4ffa9d56648`](https://github.com/migtools/kubevirt-datamover-controller/commit/b4ffa9d5664895ffadaf87ebb5871274293c478c) fix: defer PVC/PV cleanup instead of blocking reconcile on pod teardown
  - [`69ce43af87c4`](https://github.com/migtools/kubevirt-datamover-controller/commit/69ce43af87c47c0171e09cc2642297d36e34ce9b) revert: keep VMB in place on Failed transitions (was #168 fix)
  - [`c1c7b47cc8d0`](https://github.com/migtools/kubevirt-datamover-controller/commit/c1c7b47cc8d0be6d5c7036749eed05560e747f3b) test: verify rebound PVC lifecycle across deferred cleanup rounds
  - [`6de7353b8791`](https://github.com/migtools/kubevirt-datamover-controller/commit/6de7353b879128db3a219fe7075a1d3c55245595) docs: clarify cleanup-deferral semantics in comments
  - [`9423b4854bbe`](https://github.com/migtools/kubevirt-datamover-controller/commit/9423b4854bbe64bbe78b862705bc61b8564fd0c0) test: strengthen deferral/preservation test assertions
  - [`80d98893784f`](https://github.com/migtools/kubevirt-datamover-controller/commit/80d98893784fb6651e9b833674e196489475d142) test: assert pod deletion requested in canceling deferral test too
  - [`f813510e6b70`](https://github.com/migtools/kubevirt-datamover-controller/commit/f813510e6b700c471046cb76021b457c59ca8344) test: cover PV cleanup and pod preservation in cleanup tests
  - [`da23b3e69729`](https://github.com/migtools/kubevirt-datamover-controller/commit/da23b3e697292c19466ff3311081650fa2136aa4) feat: add BSL config parity with Velero AWS plugin (#127)
  - [`4618bdc5f74b`](https://github.com/migtools/kubevirt-datamover-controller/commit/4618bdc5f74b4ea1848198547cc81d8639ab9e3f) fix: switch SSE-C to customerKeyEncryptionSecret, add mutual exclusivity and newline trimming
  - [`251035587e9d`](https://github.com/migtools/kubevirt-datamover-controller/commit/251035587e9daf7569a2fc53a78d67686bda1d0e) fix: address CI lint and CodeRabbit review feedback
  - [`8eb2e2d15c75`](https://github.com/migtools/kubevirt-datamover-controller/commit/8eb2e2d15c75bee2ef4834de3b2969a313dbf937) Merge pull request #178 from openshift-cherrypick-robot/cherry-pick-167-to-oadp-1.6
  - [`527497d07c6a`](https://github.com/migtools/kubevirt-datamover-controller/commit/527497d07c6a670c4bcb2a27aedc8bd74aa84845) Merge pull request #177 from openshift-cherrypick-robot/cherry-pick-170-to-oadp-1.6
  - [`6a6e4eab8c6d`](https://github.com/migtools/kubevirt-datamover-controller/commit/6a6e4eab8c6d2743c82502597f04cc50284a1df0) fix: wire BSL profile config through to S3 credential resolution
  - [`ecabcb4d05aa`](https://github.com/migtools/kubevirt-datamover-controller/commit/ecabcb4d05aae861b8035650c29d91db20594c17) fix: isolate TestInitWithNamedProfile from ambient AWS credentials
  - [`cacdaab17eed`](https://github.com/migtools/kubevirt-datamover-controller/commit/cacdaab17eedc98cd567577ce1b4dd10429d9f4a) test: strengthen TestInitWithNamedProfile to prove profile precedence
  - [`91dec2678bd0`](https://github.com/migtools/kubevirt-datamover-controller/commit/91dec2678bd01cc92c463ed57cb68350d1c8d142) Merge pull request #181 from openshift-cherrypick-robot/cherry-pick-180-to-oadp-1.6
  - [`0d98435911f7`](https://github.com/migtools/kubevirt-datamover-controller/commit/0d98435911f7708e6707b84e6eeae804cd8e338c) Merge pull request #165 from openshift-cherrypick-robot/cherry-pick-164-to-oadp-1.6
  - [`7cc6006ae461`](https://github.com/migtools/kubevirt-datamover-controller/commit/7cc6006ae4612dd892b7fd8d4500f5a5081f5a18) feat: add staleness check for per-VM DataUpload serialization
  - [`3b5f87e1eb2c`](https://github.com/migtools/kubevirt-datamover-controller/commit/3b5f87e1eb2ce74d5f35ab299ae618109a3e72e1) fix: set checksum options on S3 client to match velero-plugin-for-aws
  - [`380c88684e8b`](https://github.com/migtools/kubevirt-datamover-controller/commit/380c88684e8b9828fcc2d6b2763ed375951363d6) fix: resolve lint failures (gofmt, lll)
  - [`d49728b98714`](https://github.com/migtools/kubevirt-datamover-controller/commit/d49728b98714480a5c3f4a10aa80b0561da97089) Merge pull request #183 from openshift-cherrypick-robot/cherry-pick-172-to-oadp-1.6
  - [`1dcbce2d2d03`](https://github.com/migtools/kubevirt-datamover-controller/commit/1dcbce2d2d03d2dd83927508f9102ec3dfce33e3) feat: implement DataDownload controller for VM restore (issue #73 Phase 3)
  - [`cd08bacc2505`](https://github.com/migtools/kubevirt-datamover-controller/commit/cd08bacc250553cec9682c1fc711fa9681d75b2a) fix: add uncached APIReader fallback for cached-client child-resource lookups (#122)
  - [`c101fec43dac`](https://github.com/migtools/kubevirt-datamover-controller/commit/c101fec43dac41b505e4f8de8bab9f5696c9de10) fix: classify BSL lookup errors instead of always treating them as terminal Failed (#123)
  - [`d40b48dbec42`](https://github.com/migtools/kubevirt-datamover-controller/commit/d40b48dbec427830faa827df56da687ecf811416) fix: emit Event when a rebound PV is left permanently Retain'd (#152)
  - [`2c5d10bb864f`](https://github.com/migtools/kubevirt-datamover-controller/commit/2c5d10bb864f28a39c9ef5bd300bb3aea1f6778c) fix: recover rebindPVToNamespace via UID-label PV search when source PVC is already gone (#153)
  - [`7ce7c14bcdd3`](https://github.com/migtools/kubevirt-datamover-controller/commit/7ce7c14bcdd38d00c39b4ed033d6ce52f644f30a) fix: cap emitPodLogs at 200 lines to bound log flooding (#154 partial)
  - [`995122a490ad`](https://github.com/migtools/kubevirt-datamover-controller/commit/995122a490adfc1e1b50d45c5e417315d0e10699) fix: populate Status.StartTimestamp/CompletionTimestamp on phase transitions (#155)
  - [`2cc066e852cd`](https://github.com/migtools/kubevirt-datamover-controller/commit/2cc066e852cd5280750730c9e97a3b95f5132d58) feat: add Block volumeMode restore support (downloader + pod builder layers)
  - [`fafe47666c3a`](https://github.com/migtools/kubevirt-datamover-controller/commit/fafe47666c3a8c25b5a7208cd7cc36a1836a1ec5) feat: wire Block volumeMode restore support into DataDownload controller
  - [`ef60eb0bf417`](https://github.com/migtools/kubevirt-datamover-controller/commit/ef60eb0bf417f739a81f0061abd1385d506a3004) fix: address coderabbit-iterate findings across the branch
  - [`b3f5f876c346`](https://github.com/migtools/kubevirt-datamover-controller/commit/b3f5f876c34610a293149b2d60375d1c98a48e48) fix: address round-2 coderabbit-iterate findings
  - [`1806e3a1534f`](https://github.com/migtools/kubevirt-datamover-controller/commit/1806e3a1534fdfdb8a7835cd6c34e7d03c59e60a) fix: address round-3 coderabbit-iterate findings
  - [`47d01cd91e21`](https://github.com/migtools/kubevirt-datamover-controller/commit/47d01cd91e210f1399b70db5991e89bcbbc2bddb) fix: address round-4 coderabbit-iterate findings
  - [`f65398185aa6`](https://github.com/migtools/kubevirt-datamover-controller/commit/f65398185aa68ef7f7ae3f19a33a700bc1e72605) fix: restore VM run state after all sibling DataDownloads complete
  - [`a89353891d72`](https://github.com/migtools/kubevirt-datamover-controller/commit/a89353891d7268b5e7d140ab81306610c30da8b5) fix: address coderabbit-iterate findings (round 1)
  - [`88f0f9505553`](https://github.com/migtools/kubevirt-datamover-controller/commit/88f0f950555364ddc24762b7f2b2910fa17afa6d) fix: address coderabbit-iterate findings (round 2)
  - [`b201804a65fb`](https://github.com/migtools/kubevirt-datamover-controller/commit/b201804a65fb2b4aa8d71148e30370f21b132ce7) fix: address coderabbit-iterate findings (round 3)
  - [`4acd342ea0c4`](https://github.com/migtools/kubevirt-datamover-controller/commit/4acd342ea0c40945981433e938f6e2e45dc9012a) fix: address coderabbit-iterate findings (round 4)
  - [`cd0c6ddff76a`](https://github.com/migtools/kubevirt-datamover-controller/commit/cd0c6ddff76af6bbc159f104385faade414b6bda) fix: restore ErrPodsStillTerminating sentinel dropped during oadp-dev rebase
  - [`0222b27d97d3`](https://github.com/migtools/kubevirt-datamover-controller/commit/0222b27d97d38fa6eafe8af50b2bdd68f618d408) fix: suppress staticcheck SA1019 on GetEventRecorderFor, note real fix
  - [`b15ab64a4b83`](https://github.com/migtools/kubevirt-datamover-controller/commit/b15ab64a4b832a43c8f4c28e7d2c6f31dddcc52a) fix: scope sibling-DataDownload completion check to current restore
  - [`f9c641e60826`](https://github.com/migtools/kubevirt-datamover-controller/commit/f9c641e608261ca6d210bbfcc055fdc063482f55) fix: address CodeRabbit round-1 findings
  - [`d0e5f3d2df5c`](https://github.com/migtools/kubevirt-datamover-controller/commit/d0e5f3d2df5c33aadf43197d17c0daaf5bc3d54b) fix: address CodeRabbit round-2 findings
  - [`9216a6ab34c0`](https://github.com/migtools/kubevirt-datamover-controller/commit/9216a6ab34c05b945c57d844482610a41d3924cd) Merge pull request #185 from openshift-cherrypick-robot/cherry-pick-124-to-oadp-1.6
  - [`51c09e9da5d4`](https://github.com/migtools/kubevirt-datamover-controller/commit/51c09e9da5d42405b74ed022331806d23c6ee588) fix: correct S3 checkpoint index when backup type mismatch detected
  - [`8cdebf7a56a8`](https://github.com/migtools/kubevirt-datamover-controller/commit/8cdebf7a56a8b13b1765647a20b73c7c8a6ef715) Merge pull request #188 from openshift-cherrypick-robot/cherry-pick-182-to-oadp-1.6
  - [`d33d27787fc0`](https://github.com/migtools/kubevirt-datamover-controller/commit/d33d27787fc026b156c90a3a31a76b29bd557967) feat: Phase 4 - multi-disk isolation test + scratch PVC provisioning hardening
  - [`0a4a58467f67`](https://github.com/migtools/kubevirt-datamover-controller/commit/0a4a58467f6743b745d8ff28de88b60ddfa0066f) Merge pull request #189 from openshift-cherrypick-robot/cherry-pick-186-to-oadp-1.6
  - [`1b2f17134015`](https://github.com/migtools/kubevirt-datamover-controller/commit/1b2f17134015733c7b53d52036e620baec43d307) feat: concurrency limiter for DataUpload controller (issue #174)
  - [`6183d994e183`](https://github.com/migtools/kubevirt-datamover-controller/commit/6183d994e1834c8ead74b584a4aaaed637908d71) fix: rank DataUploads to break concurrency-limiter deadlock
  - [`7af7b5bbf269`](https://github.com/migtools/kubevirt-datamover-controller/commit/7af7b5bbf269d71cd324fc422185e36266079320) Merge pull request #190 from openshift-cherrypick-robot/cherry-pick-187-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `9bb8423aba58`
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6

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
