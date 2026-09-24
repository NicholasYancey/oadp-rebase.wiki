# OADP Rebase Status: oadp-1.6

_Generated 2026-09-24 15:45 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**12/18 repos ready (66%)** | 6 errors

### :white_check_mark: Velero Tag Alignment

All 14 repos pinned at or after `v1.18.2-rc.2` (`c253c7fe37d7`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`e81ee90062e6`](https://github.com/openshift/velero/commit/e81ee90062e6) | :white_check_mark: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`e81ee90062e6`](https://github.com/openshift/velero/commit/e81ee90062e6) | :white_check_mark: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`e81ee90062e6`](https://github.com/openshift/velero/commit/e81ee90062e6) | :white_check_mark: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`e81ee90062e6`](https://github.com/openshift/velero/commit/e81ee90062e6) | :white_check_mark: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`e81ee90062e6`](https://github.com/openshift/velero/commit/e81ee90062e6) | :white_check_mark: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`e81ee90062e6`](https://github.com/openshift/velero/commit/e81ee90062e6) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ✅ | — | [rhel_9_golang_1.25](https://github.com/migtools/kopia/blob/oadp-1.6/konflux.Dockerfile) |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.17](https://github.com/filebrowser/filebrowser/tree/v2.63.17) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-09-24](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-09-24](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-09-24](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 3 — Plugins and Operator (7/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | ✅ | [2026-09-24](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 1/1 | — | [2026-09-24](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-09-24](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | ✅ | [2026-09-24](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | — | [2026-09-24](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | ✅ | [2026-09-24](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-09-24](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 4 — Downstream Controllers (1/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [#387](https://github.com/migtools/oadp-non-admin/pull/387) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-09-24](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 2/2 | — | [2026-09-24](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [#241](https://github.com/migtools/kubevirt-datamover-controller/pull/241) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-09-24](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [#110](https://github.com/migtools/oadp-vm-file-restore/pull/110) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-09-24](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `45ae8e4d75dd` → `c68880e533af`
  - [`b6e4028e29ff`](https://github.com/openshift/oadp-operator/commit/b6e4028e29ff3f335d8158319214bb68ec04c0ed) Grant VMFR controller PVC delete permission
  - [`9d80c2d13710`](https://github.com/openshift/oadp-operator/commit/9d80c2d137104f21d60d4d2059181293e6bbdb22) UPSTREAM: <drop>: Updating go modules
  - [`77e87f8b64d7`](https://github.com/openshift/oadp-operator/commit/77e87f8b64d74c6700606a4dd134bdaec434d232) fix(nodeagent): propagate PodConfig.PriorityClassName to node-agent ConfigMap
  - [`80ca36813bec`](https://github.com/openshift/oadp-operator/commit/80ca36813becaddd07befbfe84f0d735da323ab6) Merge pull request #2459 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`da8a7d59763b`](https://github.com/openshift/oadp-operator/commit/da8a7d59763bb9c001115a390ab822ed4ebb107a) OADP-6065: auto-detect AWS region for CloudStorage-backed BSLs
  - [`e5f674a83ad8`](https://github.com/openshift/oadp-operator/commit/e5f674a83ad8832534d4cac0f80a60fb3ed0f3d7) Address CodeRabbit review on PR#2453
  - [`42b932f82862`](https://github.com/openshift/oadp-operator/commit/42b932f82862770565953a2b045e0e8ccfb1d0c2) Always rebuild BSL config from CloudStorage CR, not conditionally
  - [`ca9e5e1893fb`](https://github.com/openshift/oadp-operator/commit/ca9e5e1893fb0aaf460b3af7610c4102e6fd3097) Preserve nil BSL config when no source provides configuration
  - [`ab0db65a621b`](https://github.com/openshift/oadp-operator/commit/ab0db65a621bd7a68a0718f06c2f001becc558bd) Fix 2 CVEs
  - [`7edc1f553f68`](https://github.com/openshift/oadp-operator/commit/7edc1f553f68383098860edc7118d03cf99ea97a) OADP-8830: use correct selector for non-admin controller policy
  - [`acfe6acd0d61`](https://github.com/openshift/oadp-operator/commit/acfe6acd0d61ff5b4d64a06adf49fb3352139318) assert exact non-admin NetworkPolicy pod selector
  - [`a304f0736c76`](https://github.com/openshift/oadp-operator/commit/a304f0736c76ecce09c8357e69cda8a892e94177) Merge pull request #2460 from openshift-cherrypick-robot/cherry-pick-2452-to-oadp-1.6
  - [`a2c82c6821f7`](https://github.com/openshift/oadp-operator/commit/a2c82c6821f71faff0280a25fe034a8b3ddbe806) fix(bsl): create Secret from inline CACert and use CACertRef for cert rotation
  - [`d580758ad0ea`](https://github.com/openshift/oadp-operator/commit/d580758ad0ea80ace741230ac9fb4e710fd56381) fix(test): avoid import-shadowing of scheme package in new CACert secret test
  - [`e990bc64d4b5`](https://github.com/openshift/oadp-operator/commit/e990bc64d4b548b6615471fb0bdaa1f5e7e1ef0a) fix(bsl): guard CACert secret against foreign ownership, propagate CACertRef resolution errors
  - [`7b81be38c90a`](https://github.com/openshift/oadp-operator/commit/7b81be38c90aedcc833c5fbef8e07c77148df492) fix(bsl): make CACertRef precedence consistent across both CA cert consumers
  - [`a06a53ca043a`](https://github.com/openshift/oadp-operator/commit/a06a53ca043a7e02b35672d6779190bf9f7d9f5c) docs(api): mark inline CACert deprecated in favor of CACertRef
  - [`7b2dd3705829`](https://github.com/openshift/oadp-operator/commit/7b2dd37058292df1dfac3a8fcea038ec9d3a53ea) test(e2e): cover CACertRef alongside legacy CACert, add CloudStorage BSL coverage
  - [`93256b93e366`](https://github.com/openshift/oadp-operator/commit/93256b93e3669b206e7bdec56481d9c75bbf26b3) test(e2e): set uploaderType in CloudStorage CACert E2E DPA spec
  - [`bc6971ceacb4`](https://github.com/openshift/oadp-operator/commit/bc6971ceacb472a2ad8a5301cf529377a458201e) test(e2e): set CloudStorage prefix in CACert E2E DPA spec
  - [`78bced9082f9`](https://github.com/openshift/oadp-operator/commit/78bced9082f9cd415520cb00cc6cae55ddeeebca) fix(e2e): set Default=true on CloudStorage cacert BSL
  - [`edffa5443b4a`](https://github.com/openshift/oadp-operator/commit/edffa5443b4a043f039ccbe1e207d012a50eddde) Merge pull request #2463 from openshift-cherrypick-robot/cherry-pick-2458-to-oadp-1.6
  - [`8d30cc9ad6b5`](https://github.com/openshift/oadp-operator/commit/8d30cc9ad6b5783e4a40b93562d10e1702bec30b) Merge pull request #2462 from oadp-rebasebot/cve-fix/oadp-1.6/20260921-1
  - [`8b6033177de1`](https://github.com/openshift/oadp-operator/commit/8b6033177de18c2473abf5a62e668e5333c82343) Merge pull request #2457 from openshift-cherrypick-robot/cherry-pick-2456-to-oadp-1.6
  - [`a92831677e98`](https://github.com/openshift/oadp-operator/commit/a92831677e98103a252495ba6f2c887b2ab8d81d) UPSTREAM: <drop>: Updating go modules
  - [`4f83c95fbf74`](https://github.com/openshift/oadp-operator/commit/4f83c95fbf7466c985eaaafd256313d493a72b8a) Merge pull request #2465 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3af0f05beb58`](https://github.com/openshift/oadp-operator/commit/3af0f05beb58ebf7395fed3cdd046d241c8ee969) Merge pull request #2464 from openshift-cherrypick-robot/cherry-pick-2454-to-oadp-1.6
  - [`c68880e533af`](https://github.com/openshift/oadp-operator/commit/c68880e533af8fe1c38c4cb0f62351ce660c3c61) Merge pull request #2461 from openshift-cherrypick-robot/cherry-pick-2453-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e81ee90062e6` → `4365110ccbf8`
  - [`ecac71ac65bb`](https://github.com/openshift/velero/commit/ecac71ac65bb97139ec0d894d87bd8458e38cf85) Enforce resource filters on cluster-wide items (#10455)
  - [`ef95718d266c`](https://github.com/openshift/velero/commit/ef95718d266c0408750b7ea1982126d63ab90380) Add operation context to user-facing error messages
  - [`80a7b41f7b97`](https://github.com/openshift/velero/commit/80a7b41f7b9703029a3a8e9a847f9e7cda6a20a2) Merge pull request #10473 from adam-jian-zhang/fix-wildcard-ns-filters-for-1.18
  - [`d7025edf8325`](https://github.com/openshift/velero/commit/d7025edf83258e649fd3154d3b27769db76c25ce) Merge branch 'release-1.18' into backport-10464-to-release-1.18
  - [`0fe080edc67a`](https://github.com/openshift/velero/commit/0fe080edc67a0c902abbbe17ca9b454042864a44) Merge pull request #10474 from chlins/backport-10464-to-release-1.18
  - [`31acdc02d83f`](https://github.com/openshift/velero/commit/31acdc02d83fe26d0e0bc47baf422c875d887e77) Bump Golang and dependencies versions. (#10489)
  - [`1433dc2717bb`](https://github.com/openshift/velero/commit/1433dc2717bb87580366d3792af862ba083e3b3e) update 1.18.3 changelog
  - [`cd3fd10b093d`](https://github.com/openshift/velero/commit/cd3fd10b093dad32ee284e27fcba4e9073c9c94b) Merge pull request #10498 from Lyndon-Li/release-1.18
  - [`3301897ce4d9`](https://github.com/openshift/velero/commit/3301897ce4d9417a773ef75d566b62092a3b605e) merge upstream/v1.18.3 into oadp-1.6
  - [`1f9c742ffba1`](https://github.com/openshift/velero/commit/1f9c742ffba1aed6dc42cd1fdf33dd4343029c79) skip subresource in resource discovery (#6688)
  - [`ff875ea6bf35`](https://github.com/openshift/velero/commit/ff875ea6bf35004e06f382144ba1d9f41042689b) fix issue 6753
  - [`d238714047dc`](https://github.com/openshift/velero/commit/d238714047dc299d4cafde03033d2a167dead091) Update restore controller logic for restore deletion (#6761)
  - [`fdc2a34256c7`](https://github.com/openshift/velero/commit/fdc2a34256c7c3d4b71f728e29e3339e5c32365a) Fix #6752: add namespace exclude check.
  - [`029092569b4e`](https://github.com/openshift/velero/commit/029092569b4ea869c58af0b99b7d69c319403563) add csi snapshot data movement doc
  - [`1d1ec766cbef`](https://github.com/openshift/velero/commit/1d1ec766cbef52b931bb673277bca50fb92681dc) Modify changelogs for v1.12
  - [`28912e65a631`](https://github.com/openshift/velero/commit/28912e65a631f26c17078a6976471448028da3a3) issue 6786:always delete VSC regardless of the deletion policy
  - [`f01c41afb6ac`](https://github.com/openshift/velero/commit/f01c41afb6acc1556f87b753a6803d2e20bbcab5) issue: move plugin depdending podvolume functions to util pkg
  - [`011819d35e82`](https://github.com/openshift/velero/commit/011819d35e82bb95cebf3d38f711397098b1ee5f) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`7653e7998b1f`](https://github.com/openshift/velero/commit/7653e7998b1fbe07e83fdacb77e51f1857677f30) changelog
  - [`eb50831cce78`](https://github.com/openshift/velero/commit/eb50831cce78a8af5f1de449902f1f322c3c622a) Add support for block volumes (#6680) (#6897)
  - [`76d1f1c0d1b4`](https://github.com/openshift/velero/commit/76d1f1c0d1b4e16ca6bdd03b64de177c39365bdf) Replace the base image with paketobuildpacks image
  - [`fa1ac69b612c`](https://github.com/openshift/velero/commit/fa1ac69b612c66cc0d03f6bfc4244715634a9086) issue 6734: spread backup pod evenly
  - [`71e9c63a23ea`](https://github.com/openshift/velero/commit/71e9c63a23ea402ebe8030ccc215db8398260a8f) Add doc links for new features to release note
  - [`b5e23f756013`](https://github.com/openshift/velero/commit/b5e23f7560130466a0a3d02d3885cc5e733001e3) fix issue 6647
  - [`7d073494ed72`](https://github.com/openshift/velero/commit/7d073494ed724ac66edf0a8400ff98552b6fa9b2) Perf improvements for existing resource restore
  - [`ee6dc7fb1da1`](https://github.com/openshift/velero/commit/ee6dc7fb1da16c88d9f838814604047a174c10b7) issue #6807: Retry failed create when using generateName
  - [`7c2d05450c95`](https://github.com/openshift/velero/commit/7c2d05450c955258da953ec1bf32a3a1ac234a17) Import auth provider plugins
  - [`ec059b890732`](https://github.com/openshift/velero/commit/ec059b890732f214c7f1c137fd0fc1ce67808879) Add v1.12.1 changelog
  - [`41665c5390a7`](https://github.com/openshift/velero/commit/41665c5390a765f3e0ce3520472a1d7181568954) Make Windows build skip BlockMode code.
  - [`33508f366de2`](https://github.com/openshift/velero/commit/33508f366de22fc47bde2d6920d1bd343494b04d) udmrepo use region specified in BSL when s3URL is empty
  - [`e35fd3019cc6`](https://github.com/openshift/velero/commit/e35fd3019cc64e0be6bacf149213d940529723da) Change v1.12.1 changelog
  - [`ed26d9363631`](https://github.com/openshift/velero/commit/ed26d93636317e39c66a7d35f1d1171e1b251fea) Dockerfile.ubi/travis local files
  - [`42682b27f0ab`](https://github.com/openshift/velero/commit/42682b27f0abd01049458ea8c7fc09ee4459b936) Add BZ + Publish automation to repo (#82)
  - [`fdc947fa038f`](https://github.com/openshift/velero/commit/fdc947fa038f1af21c3b76f08e9fab171dc0ffd5) remove dependabot config from fork
  - [`50bbaa135572`](https://github.com/openshift/velero/commit/50bbaa135572fd8ea6c7ae8f914dfb14d90ca4c6) Create Makefile.prow
  - [`3e3e31e459b2`](https://github.com/openshift/velero/commit/3e3e31e459b220f7c46a9df49921027147aba416) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`7a5d12dd6bf3`](https://github.com/openshift/velero/commit/7a5d12dd6bf36c58d5d5868264460480bd8d386b) build velero-helper binary for datamover pod
  - [`02ab905b8a99`](https://github.com/openshift/velero/commit/02ab905b8a997a172798eed028c37a2a52492064) restore: Use warning when Create IsAlreadyExist and Get error
  - [`1cb342691ccb`](https://github.com/openshift/velero/commit/1cb342691ccb040a67a0ed0dc321147f6d0b768d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`3d51a39caf06`](https://github.com/openshift/velero/commit/3d51a39caf062667c2cf481fca556e7e62c147f7) use ubi9-latest to build
  - [`cc35c1774d87`](https://github.com/openshift/velero/commit/cc35c1774d8766390a3ff5f276fc2363e6fd9e87) OADP-4225: add tzdata to Dockerfile.ubi
  - [`585d620deaaa`](https://github.com/openshift/velero/commit/585d620deaaa5c696d3c0ed25209bf0fe55712f8) fix: CI (#316)
  - [`b88f050fc47a`](https://github.com/openshift/velero/commit/b88f050fc47a223a395f7e979deded1b6d11e297) fix: ARM images (#332)
  - [`78a35c86c179`](https://github.com/openshift/velero/commit/78a35c86c1799c70b65102583b1845890e5f201a) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7ca0c16f9a92`](https://github.com/openshift/velero/commit/7ca0c16f9a92a15e350bf01d84f5410c2d2fcfb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`8f141eddaed0`](https://github.com/openshift/velero/commit/8f141eddaed011edd79b0354a3bea9b28907265d) Downstream only: Rework of Makefile and incusion of lint
  - [`5075b44282db`](https://github.com/openshift/velero/commit/5075b44282dbac61ce2bce6fa4200a2ad036ee22) Downstream only - fix lint error in downtream change (#343)
  - [`bf030a1dd5aa`](https://github.com/openshift/velero/commit/bf030a1dd5aa6db221eb9c4f84d0e600158d28ab) run oadp-operator e2e test from the velero repo (#353)
  - [`95af523b9f73`](https://github.com/openshift/velero/commit/95af523b9f73a61cfc75bba9267df1a9211f4da9) DS Owners
  - [`37b6f06b762c`](https://github.com/openshift/velero/commit/37b6f06b762c32c5ac70600324f0d4c4ee4843ba) updated controller-gen version
  - [`05bc6dc7486f`](https://github.com/openshift/velero/commit/05bc6dc7486fc341824a9b09d78b452ddb3d6532) Include velero-restore-helper binary in velero image (#374)
  - [`5914e2db524a`](https://github.com/openshift/velero/commit/5914e2db524aef5faea3443283abc7e679979f8f) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c104d1608c3f`](https://github.com/openshift/velero/commit/c104d1608c3fbe23e9e90487209f2821734fdedc) UPSTREAM: <drop>: Updating go modules
  - [`b62c786ac8b5`](https://github.com/openshift/velero/commit/b62c786ac8b58014bab2bec26c31923ff2273c02) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`705d3104011e`](https://github.com/openshift/velero/commit/705d3104011e9855e22cee585463708857dd597f) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`f494d8cd3e1a`](https://github.com/openshift/velero/commit/f494d8cd3e1a4adb8baf46b673dd0aa7460314e3) UPSTREAM: <drop>: Updating go modules
  - [`dea7aaaadf73`](https://github.com/openshift/velero/commit/dea7aaaadf73940caa5113f6db1b906e32956a91) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`d1663f79073c`](https://github.com/openshift/velero/commit/d1663f79073c3f3579480044819faefb2fb0da84) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0afaf98f5595`](https://github.com/openshift/velero/commit/0afaf98f5595241ad68799d58bd9adf9e22c5711) add konflux.Dockerfile to oadp-1.6
  - [`fbd2e25b9378`](https://github.com/openshift/velero/commit/fbd2e25b9378c51515db3048d784726ce0408e45) update velero version to 1.18.0
  - [`b9dc9cc56cc5`](https://github.com/openshift/velero/commit/b9dc9cc56cc55db2579ca9d158cbe0c56edfcdff) UPSTREAM: <drop>: Updating go modules
  - [`8a3044439fc2`](https://github.com/openshift/velero/commit/8a3044439fc273b17a8faea33023df8587ae7adc) UPSTREAM: <drop>: Updating go modules
  - [`3d26370cd390`](https://github.com/openshift/velero/commit/3d26370cd39038c2830a64ce91fa0b6639109c48) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`46b55ab108d6`](https://github.com/openshift/velero/commit/46b55ab108d6a44b7f9338168c5c4fda292b2c01) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`0c3617df90c8`](https://github.com/openshift/velero/commit/0c3617df90c8e6bd1516b1ce606c8f61c89017d7) UPSTREAM: <drop>: Updating go modules
  - [`c48b77bb0b4b`](https://github.com/openshift/velero/commit/c48b77bb0b4bad852e0f72567de2ff66c8541704) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`78dd3e9eb64d`](https://github.com/openshift/velero/commit/78dd3e9eb64d7f76f76a84ab6f138a516efd26e7) UPSTREAM: <drop>: Updating go modules
  - [`b2c870fd22a7`](https://github.com/openshift/velero/commit/b2c870fd22a71100ddc1b49f061fcd8d9954f6ac) Fix CSI snapshot rate limiter context deadline errors
  - [`a7387c32ab51`](https://github.com/openshift/velero/commit/a7387c32ab517afd612a8e33a7ddd3ae00759e2e) Fix backup performance regression with includedNamespaces ["*"]
  - [`7682161fb1f2`](https://github.com/openshift/velero/commit/7682161fb1f23d70a33e3af5421c505b8e27ec06) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`f3d5777742fe`](https://github.com/openshift/velero/commit/f3d5777742fe0cc0151760ee78c97dd5d639b94b) UPSTREAM: <drop>: Updating go modules
  - [`cb7590b19965`](https://github.com/openshift/velero/commit/cb7590b19965d32b5931f7f10db06b754cdd384f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`40a24d48cb76`](https://github.com/openshift/velero/commit/40a24d48cb763838df0863147295d5c312f491c6) Fail fast when golangci-lint version extraction returns empty
  - [`b2f6251cebbe`](https://github.com/openshift/velero/commit/b2f6251cebbedeac0054fded5e54b6777922b1c1) Add joeavaikath to OWNERS
  - [`f820d62547fc`](https://github.com/openshift/velero/commit/f820d62547fc09ed19bad1e2cbd51b05102bb915) UPSTREAM: <drop>: Updating go modules
  - [`ffd9cf9a2224`](https://github.com/openshift/velero/commit/ffd9cf9a2224ac5fc81be1a423b86f9850fbd97b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`01560c2e4b57`](https://github.com/openshift/velero/commit/01560c2e4b579e4c71fc6ea4d915757930a8e438) Remove inactive users from OWNERS
  - [`bc1c6306846d`](https://github.com/openshift/velero/commit/bc1c6306846d0875435f30ec1a3eaf1836430122) UPSTREAM: <drop>: Updating go modules
  - [`ba165bc06001`](https://github.com/openshift/velero/commit/ba165bc06001f38aad24909e4a463ce2e113515e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`325e9b026d5d`](https://github.com/openshift/velero/commit/325e9b026d5d5f60157a060a796603e039cf3367) ci: gate changelog check to upstream repo on oadp-1.6
  - [`9a47cb677b1b`](https://github.com/openshift/velero/commit/9a47cb677b1bcf9f2569926cfa81138ae1b5a01a) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`b798fbac9ccc`](https://github.com/openshift/velero/commit/b798fbac9cccdd82c4254343651f4079df8ce7f2) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`e76cd65f3225`](https://github.com/openshift/velero/commit/e76cd65f322528d432475f4b605e7ce2c3a0e566) Add PrasadJoshi12 as approver and reviewer
  - [`fbc0c336a657`](https://github.com/openshift/velero/commit/fbc0c336a6577fe3207f2f3f981dd122ce8245af) UPSTREAM: <drop>: Updating go modules
  - [`e3e1ec2dc05d`](https://github.com/openshift/velero/commit/e3e1ec2dc05d91c18d55eddafcf59c775e2321b0) Merge pull request #576 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8aeb03f8fec6`](https://github.com/openshift/velero/commit/8aeb03f8fec6ba391908fa0580b3b54e4e458849) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`e12476d802d9`](https://github.com/openshift/velero/commit/e12476d802d95b3395b4a8d793b9ef832324e357) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`11fe4c58a7c0`](https://github.com/openshift/velero/commit/11fe4c58a7c0124f1f3dbd7241b375b93c4e69e7) Merge pull request #579 from redhat-chai-bot/cherry-pick/10141-oadp-1.6
  - [`a57777849dae`](https://github.com/openshift/velero/commit/a57777849dae023fbbce7dbf0651171bacf4e527) Fix 1 CVEs
  - [`dcb44760285c`](https://github.com/openshift/velero/commit/dcb44760285cbd2bd15fa3991638294830ab7cbb) Merge pull request #580 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20260922-1
  - [`56268b748701`](https://github.com/openshift/velero/commit/56268b748701ec0cee78e6d6bbd88b47ff3f8355) UPSTREAM: <drop>: Updating go modules
  - [`81a29f44b813`](https://github.com/openshift/velero/commit/81a29f44b813af9455990f75f55e855689370b4a) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8c922796cf86b5f20976f559d59a9) Merge pull request #581 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e81ee90062e6` → `4365110ccbf8`
  - [`ecac71ac65bb`](https://github.com/openshift/velero/commit/ecac71ac65bb97139ec0d894d87bd8458e38cf85) Enforce resource filters on cluster-wide items (#10455)
  - [`ef95718d266c`](https://github.com/openshift/velero/commit/ef95718d266c0408750b7ea1982126d63ab90380) Add operation context to user-facing error messages
  - [`80a7b41f7b97`](https://github.com/openshift/velero/commit/80a7b41f7b9703029a3a8e9a847f9e7cda6a20a2) Merge pull request #10473 from adam-jian-zhang/fix-wildcard-ns-filters-for-1.18
  - [`d7025edf8325`](https://github.com/openshift/velero/commit/d7025edf83258e649fd3154d3b27769db76c25ce) Merge branch 'release-1.18' into backport-10464-to-release-1.18
  - [`0fe080edc67a`](https://github.com/openshift/velero/commit/0fe080edc67a0c902abbbe17ca9b454042864a44) Merge pull request #10474 from chlins/backport-10464-to-release-1.18
  - [`31acdc02d83f`](https://github.com/openshift/velero/commit/31acdc02d83fe26d0e0bc47baf422c875d887e77) Bump Golang and dependencies versions. (#10489)
  - [`1433dc2717bb`](https://github.com/openshift/velero/commit/1433dc2717bb87580366d3792af862ba083e3b3e) update 1.18.3 changelog
  - [`cd3fd10b093d`](https://github.com/openshift/velero/commit/cd3fd10b093dad32ee284e27fcba4e9073c9c94b) Merge pull request #10498 from Lyndon-Li/release-1.18
  - [`3301897ce4d9`](https://github.com/openshift/velero/commit/3301897ce4d9417a773ef75d566b62092a3b605e) merge upstream/v1.18.3 into oadp-1.6
  - [`1f9c742ffba1`](https://github.com/openshift/velero/commit/1f9c742ffba1aed6dc42cd1fdf33dd4343029c79) skip subresource in resource discovery (#6688)
  - [`ff875ea6bf35`](https://github.com/openshift/velero/commit/ff875ea6bf35004e06f382144ba1d9f41042689b) fix issue 6753
  - [`d238714047dc`](https://github.com/openshift/velero/commit/d238714047dc299d4cafde03033d2a167dead091) Update restore controller logic for restore deletion (#6761)
  - [`fdc2a34256c7`](https://github.com/openshift/velero/commit/fdc2a34256c7c3d4b71f728e29e3339e5c32365a) Fix #6752: add namespace exclude check.
  - [`029092569b4e`](https://github.com/openshift/velero/commit/029092569b4ea869c58af0b99b7d69c319403563) add csi snapshot data movement doc
  - [`1d1ec766cbef`](https://github.com/openshift/velero/commit/1d1ec766cbef52b931bb673277bca50fb92681dc) Modify changelogs for v1.12
  - [`28912e65a631`](https://github.com/openshift/velero/commit/28912e65a631f26c17078a6976471448028da3a3) issue 6786:always delete VSC regardless of the deletion policy
  - [`f01c41afb6ac`](https://github.com/openshift/velero/commit/f01c41afb6acc1556f87b753a6803d2e20bbcab5) issue: move plugin depdending podvolume functions to util pkg
  - [`011819d35e82`](https://github.com/openshift/velero/commit/011819d35e82bb95cebf3d38f711397098b1ee5f) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`7653e7998b1f`](https://github.com/openshift/velero/commit/7653e7998b1fbe07e83fdacb77e51f1857677f30) changelog
  - [`eb50831cce78`](https://github.com/openshift/velero/commit/eb50831cce78a8af5f1de449902f1f322c3c622a) Add support for block volumes (#6680) (#6897)
  - [`76d1f1c0d1b4`](https://github.com/openshift/velero/commit/76d1f1c0d1b4e16ca6bdd03b64de177c39365bdf) Replace the base image with paketobuildpacks image
  - [`fa1ac69b612c`](https://github.com/openshift/velero/commit/fa1ac69b612c66cc0d03f6bfc4244715634a9086) issue 6734: spread backup pod evenly
  - [`71e9c63a23ea`](https://github.com/openshift/velero/commit/71e9c63a23ea402ebe8030ccc215db8398260a8f) Add doc links for new features to release note
  - [`b5e23f756013`](https://github.com/openshift/velero/commit/b5e23f7560130466a0a3d02d3885cc5e733001e3) fix issue 6647
  - [`7d073494ed72`](https://github.com/openshift/velero/commit/7d073494ed724ac66edf0a8400ff98552b6fa9b2) Perf improvements for existing resource restore
  - [`ee6dc7fb1da1`](https://github.com/openshift/velero/commit/ee6dc7fb1da16c88d9f838814604047a174c10b7) issue #6807: Retry failed create when using generateName
  - [`7c2d05450c95`](https://github.com/openshift/velero/commit/7c2d05450c955258da953ec1bf32a3a1ac234a17) Import auth provider plugins
  - [`ec059b890732`](https://github.com/openshift/velero/commit/ec059b890732f214c7f1c137fd0fc1ce67808879) Add v1.12.1 changelog
  - [`41665c5390a7`](https://github.com/openshift/velero/commit/41665c5390a765f3e0ce3520472a1d7181568954) Make Windows build skip BlockMode code.
  - [`33508f366de2`](https://github.com/openshift/velero/commit/33508f366de22fc47bde2d6920d1bd343494b04d) udmrepo use region specified in BSL when s3URL is empty
  - [`e35fd3019cc6`](https://github.com/openshift/velero/commit/e35fd3019cc64e0be6bacf149213d940529723da) Change v1.12.1 changelog
  - [`ed26d9363631`](https://github.com/openshift/velero/commit/ed26d93636317e39c66a7d35f1d1171e1b251fea) Dockerfile.ubi/travis local files
  - [`42682b27f0ab`](https://github.com/openshift/velero/commit/42682b27f0abd01049458ea8c7fc09ee4459b936) Add BZ + Publish automation to repo (#82)
  - [`fdc947fa038f`](https://github.com/openshift/velero/commit/fdc947fa038f1af21c3b76f08e9fab171dc0ffd5) remove dependabot config from fork
  - [`50bbaa135572`](https://github.com/openshift/velero/commit/50bbaa135572fd8ea6c7ae8f914dfb14d90ca4c6) Create Makefile.prow
  - [`3e3e31e459b2`](https://github.com/openshift/velero/commit/3e3e31e459b220f7c46a9df49921027147aba416) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`7a5d12dd6bf3`](https://github.com/openshift/velero/commit/7a5d12dd6bf36c58d5d5868264460480bd8d386b) build velero-helper binary for datamover pod
  - [`02ab905b8a99`](https://github.com/openshift/velero/commit/02ab905b8a997a172798eed028c37a2a52492064) restore: Use warning when Create IsAlreadyExist and Get error
  - [`1cb342691ccb`](https://github.com/openshift/velero/commit/1cb342691ccb040a67a0ed0dc321147f6d0b768d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`3d51a39caf06`](https://github.com/openshift/velero/commit/3d51a39caf062667c2cf481fca556e7e62c147f7) use ubi9-latest to build
  - [`cc35c1774d87`](https://github.com/openshift/velero/commit/cc35c1774d8766390a3ff5f276fc2363e6fd9e87) OADP-4225: add tzdata to Dockerfile.ubi
  - [`585d620deaaa`](https://github.com/openshift/velero/commit/585d620deaaa5c696d3c0ed25209bf0fe55712f8) fix: CI (#316)
  - [`b88f050fc47a`](https://github.com/openshift/velero/commit/b88f050fc47a223a395f7e979deded1b6d11e297) fix: ARM images (#332)
  - [`78a35c86c179`](https://github.com/openshift/velero/commit/78a35c86c1799c70b65102583b1845890e5f201a) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7ca0c16f9a92`](https://github.com/openshift/velero/commit/7ca0c16f9a92a15e350bf01d84f5410c2d2fcfb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`8f141eddaed0`](https://github.com/openshift/velero/commit/8f141eddaed011edd79b0354a3bea9b28907265d) Downstream only: Rework of Makefile and incusion of lint
  - [`5075b44282db`](https://github.com/openshift/velero/commit/5075b44282dbac61ce2bce6fa4200a2ad036ee22) Downstream only - fix lint error in downtream change (#343)
  - [`bf030a1dd5aa`](https://github.com/openshift/velero/commit/bf030a1dd5aa6db221eb9c4f84d0e600158d28ab) run oadp-operator e2e test from the velero repo (#353)
  - [`95af523b9f73`](https://github.com/openshift/velero/commit/95af523b9f73a61cfc75bba9267df1a9211f4da9) DS Owners
  - [`37b6f06b762c`](https://github.com/openshift/velero/commit/37b6f06b762c32c5ac70600324f0d4c4ee4843ba) updated controller-gen version
  - [`05bc6dc7486f`](https://github.com/openshift/velero/commit/05bc6dc7486fc341824a9b09d78b452ddb3d6532) Include velero-restore-helper binary in velero image (#374)
  - [`5914e2db524a`](https://github.com/openshift/velero/commit/5914e2db524aef5faea3443283abc7e679979f8f) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c104d1608c3f`](https://github.com/openshift/velero/commit/c104d1608c3fbe23e9e90487209f2821734fdedc) UPSTREAM: <drop>: Updating go modules
  - [`b62c786ac8b5`](https://github.com/openshift/velero/commit/b62c786ac8b58014bab2bec26c31923ff2273c02) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`705d3104011e`](https://github.com/openshift/velero/commit/705d3104011e9855e22cee585463708857dd597f) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`f494d8cd3e1a`](https://github.com/openshift/velero/commit/f494d8cd3e1a4adb8baf46b673dd0aa7460314e3) UPSTREAM: <drop>: Updating go modules
  - [`dea7aaaadf73`](https://github.com/openshift/velero/commit/dea7aaaadf73940caa5113f6db1b906e32956a91) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`d1663f79073c`](https://github.com/openshift/velero/commit/d1663f79073c3f3579480044819faefb2fb0da84) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0afaf98f5595`](https://github.com/openshift/velero/commit/0afaf98f5595241ad68799d58bd9adf9e22c5711) add konflux.Dockerfile to oadp-1.6
  - [`fbd2e25b9378`](https://github.com/openshift/velero/commit/fbd2e25b9378c51515db3048d784726ce0408e45) update velero version to 1.18.0
  - [`b9dc9cc56cc5`](https://github.com/openshift/velero/commit/b9dc9cc56cc55db2579ca9d158cbe0c56edfcdff) UPSTREAM: <drop>: Updating go modules
  - [`8a3044439fc2`](https://github.com/openshift/velero/commit/8a3044439fc273b17a8faea33023df8587ae7adc) UPSTREAM: <drop>: Updating go modules
  - [`3d26370cd390`](https://github.com/openshift/velero/commit/3d26370cd39038c2830a64ce91fa0b6639109c48) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`46b55ab108d6`](https://github.com/openshift/velero/commit/46b55ab108d6a44b7f9338168c5c4fda292b2c01) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`0c3617df90c8`](https://github.com/openshift/velero/commit/0c3617df90c8e6bd1516b1ce606c8f61c89017d7) UPSTREAM: <drop>: Updating go modules
  - [`c48b77bb0b4b`](https://github.com/openshift/velero/commit/c48b77bb0b4bad852e0f72567de2ff66c8541704) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`78dd3e9eb64d`](https://github.com/openshift/velero/commit/78dd3e9eb64d7f76f76a84ab6f138a516efd26e7) UPSTREAM: <drop>: Updating go modules
  - [`b2c870fd22a7`](https://github.com/openshift/velero/commit/b2c870fd22a71100ddc1b49f061fcd8d9954f6ac) Fix CSI snapshot rate limiter context deadline errors
  - [`a7387c32ab51`](https://github.com/openshift/velero/commit/a7387c32ab517afd612a8e33a7ddd3ae00759e2e) Fix backup performance regression with includedNamespaces ["*"]
  - [`7682161fb1f2`](https://github.com/openshift/velero/commit/7682161fb1f23d70a33e3af5421c505b8e27ec06) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`f3d5777742fe`](https://github.com/openshift/velero/commit/f3d5777742fe0cc0151760ee78c97dd5d639b94b) UPSTREAM: <drop>: Updating go modules
  - [`cb7590b19965`](https://github.com/openshift/velero/commit/cb7590b19965d32b5931f7f10db06b754cdd384f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`40a24d48cb76`](https://github.com/openshift/velero/commit/40a24d48cb763838df0863147295d5c312f491c6) Fail fast when golangci-lint version extraction returns empty
  - [`b2f6251cebbe`](https://github.com/openshift/velero/commit/b2f6251cebbedeac0054fded5e54b6777922b1c1) Add joeavaikath to OWNERS
  - [`f820d62547fc`](https://github.com/openshift/velero/commit/f820d62547fc09ed19bad1e2cbd51b05102bb915) UPSTREAM: <drop>: Updating go modules
  - [`ffd9cf9a2224`](https://github.com/openshift/velero/commit/ffd9cf9a2224ac5fc81be1a423b86f9850fbd97b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`01560c2e4b57`](https://github.com/openshift/velero/commit/01560c2e4b579e4c71fc6ea4d915757930a8e438) Remove inactive users from OWNERS
  - [`bc1c6306846d`](https://github.com/openshift/velero/commit/bc1c6306846d0875435f30ec1a3eaf1836430122) UPSTREAM: <drop>: Updating go modules
  - [`ba165bc06001`](https://github.com/openshift/velero/commit/ba165bc06001f38aad24909e4a463ce2e113515e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`325e9b026d5d`](https://github.com/openshift/velero/commit/325e9b026d5d5f60157a060a796603e039cf3367) ci: gate changelog check to upstream repo on oadp-1.6
  - [`9a47cb677b1b`](https://github.com/openshift/velero/commit/9a47cb677b1bcf9f2569926cfa81138ae1b5a01a) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`b798fbac9ccc`](https://github.com/openshift/velero/commit/b798fbac9cccdd82c4254343651f4079df8ce7f2) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`e76cd65f3225`](https://github.com/openshift/velero/commit/e76cd65f322528d432475f4b605e7ce2c3a0e566) Add PrasadJoshi12 as approver and reviewer
  - [`fbc0c336a657`](https://github.com/openshift/velero/commit/fbc0c336a6577fe3207f2f3f981dd122ce8245af) UPSTREAM: <drop>: Updating go modules
  - [`e3e1ec2dc05d`](https://github.com/openshift/velero/commit/e3e1ec2dc05d91c18d55eddafcf59c775e2321b0) Merge pull request #576 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8aeb03f8fec6`](https://github.com/openshift/velero/commit/8aeb03f8fec6ba391908fa0580b3b54e4e458849) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`e12476d802d9`](https://github.com/openshift/velero/commit/e12476d802d95b3395b4a8d793b9ef832324e357) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`11fe4c58a7c0`](https://github.com/openshift/velero/commit/11fe4c58a7c0124f1f3dbd7241b375b93c4e69e7) Merge pull request #579 from redhat-chai-bot/cherry-pick/10141-oadp-1.6
  - [`a57777849dae`](https://github.com/openshift/velero/commit/a57777849dae023fbbce7dbf0651171bacf4e527) Fix 1 CVEs
  - [`dcb44760285c`](https://github.com/openshift/velero/commit/dcb44760285cbd2bd15fa3991638294830ab7cbb) Merge pull request #580 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20260922-1
  - [`56268b748701`](https://github.com/openshift/velero/commit/56268b748701ec0cee78e6d6bbd88b47ff3f8355) UPSTREAM: <drop>: Updating go modules
  - [`81a29f44b813`](https://github.com/openshift/velero/commit/81a29f44b813af9455990f75f55e855689370b4a) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8c922796cf86b5f20976f559d59a9) Merge pull request #581 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e81ee90062e6` → `4365110ccbf8`
  - [`ecac71ac65bb`](https://github.com/openshift/velero/commit/ecac71ac65bb97139ec0d894d87bd8458e38cf85) Enforce resource filters on cluster-wide items (#10455)
  - [`ef95718d266c`](https://github.com/openshift/velero/commit/ef95718d266c0408750b7ea1982126d63ab90380) Add operation context to user-facing error messages
  - [`80a7b41f7b97`](https://github.com/openshift/velero/commit/80a7b41f7b9703029a3a8e9a847f9e7cda6a20a2) Merge pull request #10473 from adam-jian-zhang/fix-wildcard-ns-filters-for-1.18
  - [`d7025edf8325`](https://github.com/openshift/velero/commit/d7025edf83258e649fd3154d3b27769db76c25ce) Merge branch 'release-1.18' into backport-10464-to-release-1.18
  - [`0fe080edc67a`](https://github.com/openshift/velero/commit/0fe080edc67a0c902abbbe17ca9b454042864a44) Merge pull request #10474 from chlins/backport-10464-to-release-1.18
  - [`31acdc02d83f`](https://github.com/openshift/velero/commit/31acdc02d83fe26d0e0bc47baf422c875d887e77) Bump Golang and dependencies versions. (#10489)
  - [`1433dc2717bb`](https://github.com/openshift/velero/commit/1433dc2717bb87580366d3792af862ba083e3b3e) update 1.18.3 changelog
  - [`cd3fd10b093d`](https://github.com/openshift/velero/commit/cd3fd10b093dad32ee284e27fcba4e9073c9c94b) Merge pull request #10498 from Lyndon-Li/release-1.18
  - [`3301897ce4d9`](https://github.com/openshift/velero/commit/3301897ce4d9417a773ef75d566b62092a3b605e) merge upstream/v1.18.3 into oadp-1.6
  - [`1f9c742ffba1`](https://github.com/openshift/velero/commit/1f9c742ffba1aed6dc42cd1fdf33dd4343029c79) skip subresource in resource discovery (#6688)
  - [`ff875ea6bf35`](https://github.com/openshift/velero/commit/ff875ea6bf35004e06f382144ba1d9f41042689b) fix issue 6753
  - [`d238714047dc`](https://github.com/openshift/velero/commit/d238714047dc299d4cafde03033d2a167dead091) Update restore controller logic for restore deletion (#6761)
  - [`fdc2a34256c7`](https://github.com/openshift/velero/commit/fdc2a34256c7c3d4b71f728e29e3339e5c32365a) Fix #6752: add namespace exclude check.
  - [`029092569b4e`](https://github.com/openshift/velero/commit/029092569b4ea869c58af0b99b7d69c319403563) add csi snapshot data movement doc
  - [`1d1ec766cbef`](https://github.com/openshift/velero/commit/1d1ec766cbef52b931bb673277bca50fb92681dc) Modify changelogs for v1.12
  - [`28912e65a631`](https://github.com/openshift/velero/commit/28912e65a631f26c17078a6976471448028da3a3) issue 6786:always delete VSC regardless of the deletion policy
  - [`f01c41afb6ac`](https://github.com/openshift/velero/commit/f01c41afb6acc1556f87b753a6803d2e20bbcab5) issue: move plugin depdending podvolume functions to util pkg
  - [`011819d35e82`](https://github.com/openshift/velero/commit/011819d35e82bb95cebf3d38f711397098b1ee5f) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`7653e7998b1f`](https://github.com/openshift/velero/commit/7653e7998b1fbe07e83fdacb77e51f1857677f30) changelog
  - [`eb50831cce78`](https://github.com/openshift/velero/commit/eb50831cce78a8af5f1de449902f1f322c3c622a) Add support for block volumes (#6680) (#6897)
  - [`76d1f1c0d1b4`](https://github.com/openshift/velero/commit/76d1f1c0d1b4e16ca6bdd03b64de177c39365bdf) Replace the base image with paketobuildpacks image
  - [`fa1ac69b612c`](https://github.com/openshift/velero/commit/fa1ac69b612c66cc0d03f6bfc4244715634a9086) issue 6734: spread backup pod evenly
  - [`71e9c63a23ea`](https://github.com/openshift/velero/commit/71e9c63a23ea402ebe8030ccc215db8398260a8f) Add doc links for new features to release note
  - [`b5e23f756013`](https://github.com/openshift/velero/commit/b5e23f7560130466a0a3d02d3885cc5e733001e3) fix issue 6647
  - [`7d073494ed72`](https://github.com/openshift/velero/commit/7d073494ed724ac66edf0a8400ff98552b6fa9b2) Perf improvements for existing resource restore
  - [`ee6dc7fb1da1`](https://github.com/openshift/velero/commit/ee6dc7fb1da16c88d9f838814604047a174c10b7) issue #6807: Retry failed create when using generateName
  - [`7c2d05450c95`](https://github.com/openshift/velero/commit/7c2d05450c955258da953ec1bf32a3a1ac234a17) Import auth provider plugins
  - [`ec059b890732`](https://github.com/openshift/velero/commit/ec059b890732f214c7f1c137fd0fc1ce67808879) Add v1.12.1 changelog
  - [`41665c5390a7`](https://github.com/openshift/velero/commit/41665c5390a765f3e0ce3520472a1d7181568954) Make Windows build skip BlockMode code.
  - [`33508f366de2`](https://github.com/openshift/velero/commit/33508f366de22fc47bde2d6920d1bd343494b04d) udmrepo use region specified in BSL when s3URL is empty
  - [`e35fd3019cc6`](https://github.com/openshift/velero/commit/e35fd3019cc64e0be6bacf149213d940529723da) Change v1.12.1 changelog
  - [`ed26d9363631`](https://github.com/openshift/velero/commit/ed26d93636317e39c66a7d35f1d1171e1b251fea) Dockerfile.ubi/travis local files
  - [`42682b27f0ab`](https://github.com/openshift/velero/commit/42682b27f0abd01049458ea8c7fc09ee4459b936) Add BZ + Publish automation to repo (#82)
  - [`fdc947fa038f`](https://github.com/openshift/velero/commit/fdc947fa038f1af21c3b76f08e9fab171dc0ffd5) remove dependabot config from fork
  - [`50bbaa135572`](https://github.com/openshift/velero/commit/50bbaa135572fd8ea6c7ae8f914dfb14d90ca4c6) Create Makefile.prow
  - [`3e3e31e459b2`](https://github.com/openshift/velero/commit/3e3e31e459b220f7c46a9df49921027147aba416) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`7a5d12dd6bf3`](https://github.com/openshift/velero/commit/7a5d12dd6bf36c58d5d5868264460480bd8d386b) build velero-helper binary for datamover pod
  - [`02ab905b8a99`](https://github.com/openshift/velero/commit/02ab905b8a997a172798eed028c37a2a52492064) restore: Use warning when Create IsAlreadyExist and Get error
  - [`1cb342691ccb`](https://github.com/openshift/velero/commit/1cb342691ccb040a67a0ed0dc321147f6d0b768d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`3d51a39caf06`](https://github.com/openshift/velero/commit/3d51a39caf062667c2cf481fca556e7e62c147f7) use ubi9-latest to build
  - [`cc35c1774d87`](https://github.com/openshift/velero/commit/cc35c1774d8766390a3ff5f276fc2363e6fd9e87) OADP-4225: add tzdata to Dockerfile.ubi
  - [`585d620deaaa`](https://github.com/openshift/velero/commit/585d620deaaa5c696d3c0ed25209bf0fe55712f8) fix: CI (#316)
  - [`b88f050fc47a`](https://github.com/openshift/velero/commit/b88f050fc47a223a395f7e979deded1b6d11e297) fix: ARM images (#332)
  - [`78a35c86c179`](https://github.com/openshift/velero/commit/78a35c86c1799c70b65102583b1845890e5f201a) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7ca0c16f9a92`](https://github.com/openshift/velero/commit/7ca0c16f9a92a15e350bf01d84f5410c2d2fcfb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`8f141eddaed0`](https://github.com/openshift/velero/commit/8f141eddaed011edd79b0354a3bea9b28907265d) Downstream only: Rework of Makefile and incusion of lint
  - [`5075b44282db`](https://github.com/openshift/velero/commit/5075b44282dbac61ce2bce6fa4200a2ad036ee22) Downstream only - fix lint error in downtream change (#343)
  - [`bf030a1dd5aa`](https://github.com/openshift/velero/commit/bf030a1dd5aa6db221eb9c4f84d0e600158d28ab) run oadp-operator e2e test from the velero repo (#353)
  - [`95af523b9f73`](https://github.com/openshift/velero/commit/95af523b9f73a61cfc75bba9267df1a9211f4da9) DS Owners
  - [`37b6f06b762c`](https://github.com/openshift/velero/commit/37b6f06b762c32c5ac70600324f0d4c4ee4843ba) updated controller-gen version
  - [`05bc6dc7486f`](https://github.com/openshift/velero/commit/05bc6dc7486fc341824a9b09d78b452ddb3d6532) Include velero-restore-helper binary in velero image (#374)
  - [`5914e2db524a`](https://github.com/openshift/velero/commit/5914e2db524aef5faea3443283abc7e679979f8f) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c104d1608c3f`](https://github.com/openshift/velero/commit/c104d1608c3fbe23e9e90487209f2821734fdedc) UPSTREAM: <drop>: Updating go modules
  - [`b62c786ac8b5`](https://github.com/openshift/velero/commit/b62c786ac8b58014bab2bec26c31923ff2273c02) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`705d3104011e`](https://github.com/openshift/velero/commit/705d3104011e9855e22cee585463708857dd597f) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`f494d8cd3e1a`](https://github.com/openshift/velero/commit/f494d8cd3e1a4adb8baf46b673dd0aa7460314e3) UPSTREAM: <drop>: Updating go modules
  - [`dea7aaaadf73`](https://github.com/openshift/velero/commit/dea7aaaadf73940caa5113f6db1b906e32956a91) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`d1663f79073c`](https://github.com/openshift/velero/commit/d1663f79073c3f3579480044819faefb2fb0da84) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0afaf98f5595`](https://github.com/openshift/velero/commit/0afaf98f5595241ad68799d58bd9adf9e22c5711) add konflux.Dockerfile to oadp-1.6
  - [`fbd2e25b9378`](https://github.com/openshift/velero/commit/fbd2e25b9378c51515db3048d784726ce0408e45) update velero version to 1.18.0
  - [`b9dc9cc56cc5`](https://github.com/openshift/velero/commit/b9dc9cc56cc55db2579ca9d158cbe0c56edfcdff) UPSTREAM: <drop>: Updating go modules
  - [`8a3044439fc2`](https://github.com/openshift/velero/commit/8a3044439fc273b17a8faea33023df8587ae7adc) UPSTREAM: <drop>: Updating go modules
  - [`3d26370cd390`](https://github.com/openshift/velero/commit/3d26370cd39038c2830a64ce91fa0b6639109c48) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`46b55ab108d6`](https://github.com/openshift/velero/commit/46b55ab108d6a44b7f9338168c5c4fda292b2c01) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`0c3617df90c8`](https://github.com/openshift/velero/commit/0c3617df90c8e6bd1516b1ce606c8f61c89017d7) UPSTREAM: <drop>: Updating go modules
  - [`c48b77bb0b4b`](https://github.com/openshift/velero/commit/c48b77bb0b4bad852e0f72567de2ff66c8541704) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`78dd3e9eb64d`](https://github.com/openshift/velero/commit/78dd3e9eb64d7f76f76a84ab6f138a516efd26e7) UPSTREAM: <drop>: Updating go modules
  - [`b2c870fd22a7`](https://github.com/openshift/velero/commit/b2c870fd22a71100ddc1b49f061fcd8d9954f6ac) Fix CSI snapshot rate limiter context deadline errors
  - [`a7387c32ab51`](https://github.com/openshift/velero/commit/a7387c32ab517afd612a8e33a7ddd3ae00759e2e) Fix backup performance regression with includedNamespaces ["*"]
  - [`7682161fb1f2`](https://github.com/openshift/velero/commit/7682161fb1f23d70a33e3af5421c505b8e27ec06) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`f3d5777742fe`](https://github.com/openshift/velero/commit/f3d5777742fe0cc0151760ee78c97dd5d639b94b) UPSTREAM: <drop>: Updating go modules
  - [`cb7590b19965`](https://github.com/openshift/velero/commit/cb7590b19965d32b5931f7f10db06b754cdd384f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`40a24d48cb76`](https://github.com/openshift/velero/commit/40a24d48cb763838df0863147295d5c312f491c6) Fail fast when golangci-lint version extraction returns empty
  - [`b2f6251cebbe`](https://github.com/openshift/velero/commit/b2f6251cebbedeac0054fded5e54b6777922b1c1) Add joeavaikath to OWNERS
  - [`f820d62547fc`](https://github.com/openshift/velero/commit/f820d62547fc09ed19bad1e2cbd51b05102bb915) UPSTREAM: <drop>: Updating go modules
  - [`ffd9cf9a2224`](https://github.com/openshift/velero/commit/ffd9cf9a2224ac5fc81be1a423b86f9850fbd97b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`01560c2e4b57`](https://github.com/openshift/velero/commit/01560c2e4b579e4c71fc6ea4d915757930a8e438) Remove inactive users from OWNERS
  - [`bc1c6306846d`](https://github.com/openshift/velero/commit/bc1c6306846d0875435f30ec1a3eaf1836430122) UPSTREAM: <drop>: Updating go modules
  - [`ba165bc06001`](https://github.com/openshift/velero/commit/ba165bc06001f38aad24909e4a463ce2e113515e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`325e9b026d5d`](https://github.com/openshift/velero/commit/325e9b026d5d5f60157a060a796603e039cf3367) ci: gate changelog check to upstream repo on oadp-1.6
  - [`9a47cb677b1b`](https://github.com/openshift/velero/commit/9a47cb677b1bcf9f2569926cfa81138ae1b5a01a) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`b798fbac9ccc`](https://github.com/openshift/velero/commit/b798fbac9cccdd82c4254343651f4079df8ce7f2) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`e76cd65f3225`](https://github.com/openshift/velero/commit/e76cd65f322528d432475f4b605e7ce2c3a0e566) Add PrasadJoshi12 as approver and reviewer
  - [`fbc0c336a657`](https://github.com/openshift/velero/commit/fbc0c336a6577fe3207f2f3f981dd122ce8245af) UPSTREAM: <drop>: Updating go modules
  - [`e3e1ec2dc05d`](https://github.com/openshift/velero/commit/e3e1ec2dc05d91c18d55eddafcf59c775e2321b0) Merge pull request #576 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8aeb03f8fec6`](https://github.com/openshift/velero/commit/8aeb03f8fec6ba391908fa0580b3b54e4e458849) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`e12476d802d9`](https://github.com/openshift/velero/commit/e12476d802d95b3395b4a8d793b9ef832324e357) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`11fe4c58a7c0`](https://github.com/openshift/velero/commit/11fe4c58a7c0124f1f3dbd7241b375b93c4e69e7) Merge pull request #579 from redhat-chai-bot/cherry-pick/10141-oadp-1.6
  - [`a57777849dae`](https://github.com/openshift/velero/commit/a57777849dae023fbbce7dbf0651171bacf4e527) Fix 1 CVEs
  - [`dcb44760285c`](https://github.com/openshift/velero/commit/dcb44760285cbd2bd15fa3991638294830ab7cbb) Merge pull request #580 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20260922-1
  - [`56268b748701`](https://github.com/openshift/velero/commit/56268b748701ec0cee78e6d6bbd88b47ff3f8355) UPSTREAM: <drop>: Updating go modules
  - [`81a29f44b813`](https://github.com/openshift/velero/commit/81a29f44b813af9455990f75f55e855689370b4a) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8c922796cf86b5f20976f559d59a9) Merge pull request #581 from oadp-rebasebot/rebase-bot-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-09-24)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-09-24)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-09-24)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/6 | — | [2026-09-24](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-09-24](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | — | [2026-09-24](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `25e079bce7ab` → `24ca6dd477bd`
  - [`7d322931e9d0`](https://github.com/migtools/oadp-non-admin/commit/7d322931e9d034d34bd512f560f480683f1ae584) UPSTREAM: <drop>: Updating go modules
  - [`24ca6dd477bd`](https://github.com/migtools/oadp-non-admin/commit/24ca6dd477bd922a4117a7df43266b10094f979e) Merge pull request #386 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `45ae8e4d75dd` → `c68880e533af`
  - [`b6e4028e29ff`](https://github.com/openshift/oadp-operator/commit/b6e4028e29ff3f335d8158319214bb68ec04c0ed) Grant VMFR controller PVC delete permission
  - [`9d80c2d13710`](https://github.com/openshift/oadp-operator/commit/9d80c2d137104f21d60d4d2059181293e6bbdb22) UPSTREAM: <drop>: Updating go modules
  - [`77e87f8b64d7`](https://github.com/openshift/oadp-operator/commit/77e87f8b64d74c6700606a4dd134bdaec434d232) fix(nodeagent): propagate PodConfig.PriorityClassName to node-agent ConfigMap
  - [`80ca36813bec`](https://github.com/openshift/oadp-operator/commit/80ca36813becaddd07befbfe84f0d735da323ab6) Merge pull request #2459 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`da8a7d59763b`](https://github.com/openshift/oadp-operator/commit/da8a7d59763bb9c001115a390ab822ed4ebb107a) OADP-6065: auto-detect AWS region for CloudStorage-backed BSLs
  - [`e5f674a83ad8`](https://github.com/openshift/oadp-operator/commit/e5f674a83ad8832534d4cac0f80a60fb3ed0f3d7) Address CodeRabbit review on PR#2453
  - [`42b932f82862`](https://github.com/openshift/oadp-operator/commit/42b932f82862770565953a2b045e0e8ccfb1d0c2) Always rebuild BSL config from CloudStorage CR, not conditionally
  - [`ca9e5e1893fb`](https://github.com/openshift/oadp-operator/commit/ca9e5e1893fb0aaf460b3af7610c4102e6fd3097) Preserve nil BSL config when no source provides configuration
  - [`ab0db65a621b`](https://github.com/openshift/oadp-operator/commit/ab0db65a621bd7a68a0718f06c2f001becc558bd) Fix 2 CVEs
  - [`7edc1f553f68`](https://github.com/openshift/oadp-operator/commit/7edc1f553f68383098860edc7118d03cf99ea97a) OADP-8830: use correct selector for non-admin controller policy
  - [`acfe6acd0d61`](https://github.com/openshift/oadp-operator/commit/acfe6acd0d61ff5b4d64a06adf49fb3352139318) assert exact non-admin NetworkPolicy pod selector
  - [`a304f0736c76`](https://github.com/openshift/oadp-operator/commit/a304f0736c76ecce09c8357e69cda8a892e94177) Merge pull request #2460 from openshift-cherrypick-robot/cherry-pick-2452-to-oadp-1.6
  - [`a2c82c6821f7`](https://github.com/openshift/oadp-operator/commit/a2c82c6821f71faff0280a25fe034a8b3ddbe806) fix(bsl): create Secret from inline CACert and use CACertRef for cert rotation
  - [`d580758ad0ea`](https://github.com/openshift/oadp-operator/commit/d580758ad0ea80ace741230ac9fb4e710fd56381) fix(test): avoid import-shadowing of scheme package in new CACert secret test
  - [`e990bc64d4b5`](https://github.com/openshift/oadp-operator/commit/e990bc64d4b548b6615471fb0bdaa1f5e7e1ef0a) fix(bsl): guard CACert secret against foreign ownership, propagate CACertRef resolution errors
  - [`7b81be38c90a`](https://github.com/openshift/oadp-operator/commit/7b81be38c90aedcc833c5fbef8e07c77148df492) fix(bsl): make CACertRef precedence consistent across both CA cert consumers
  - [`a06a53ca043a`](https://github.com/openshift/oadp-operator/commit/a06a53ca043a7e02b35672d6779190bf9f7d9f5c) docs(api): mark inline CACert deprecated in favor of CACertRef
  - [`7b2dd3705829`](https://github.com/openshift/oadp-operator/commit/7b2dd37058292df1dfac3a8fcea038ec9d3a53ea) test(e2e): cover CACertRef alongside legacy CACert, add CloudStorage BSL coverage
  - [`93256b93e366`](https://github.com/openshift/oadp-operator/commit/93256b93e3669b206e7bdec56481d9c75bbf26b3) test(e2e): set uploaderType in CloudStorage CACert E2E DPA spec
  - [`bc6971ceacb4`](https://github.com/openshift/oadp-operator/commit/bc6971ceacb472a2ad8a5301cf529377a458201e) test(e2e): set CloudStorage prefix in CACert E2E DPA spec
  - [`78bced9082f9`](https://github.com/openshift/oadp-operator/commit/78bced9082f9cd415520cb00cc6cae55ddeeebca) fix(e2e): set Default=true on CloudStorage cacert BSL
  - [`edffa5443b4a`](https://github.com/openshift/oadp-operator/commit/edffa5443b4a043f039ccbe1e207d012a50eddde) Merge pull request #2463 from openshift-cherrypick-robot/cherry-pick-2458-to-oadp-1.6
  - [`8d30cc9ad6b5`](https://github.com/openshift/oadp-operator/commit/8d30cc9ad6b5783e4a40b93562d10e1702bec30b) Merge pull request #2462 from oadp-rebasebot/cve-fix/oadp-1.6/20260921-1
  - [`8b6033177de1`](https://github.com/openshift/oadp-operator/commit/8b6033177de18c2473abf5a62e668e5333c82343) Merge pull request #2457 from openshift-cherrypick-robot/cherry-pick-2456-to-oadp-1.6
  - [`a92831677e98`](https://github.com/openshift/oadp-operator/commit/a92831677e98103a252495ba6f2c887b2ab8d81d) UPSTREAM: <drop>: Updating go modules
  - [`4f83c95fbf74`](https://github.com/openshift/oadp-operator/commit/4f83c95fbf7466c985eaaafd256313d493a72b8a) Merge pull request #2465 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3af0f05beb58`](https://github.com/openshift/oadp-operator/commit/3af0f05beb58ebf7395fed3cdd046d241c8ee969) Merge pull request #2464 from openshift-cherrypick-robot/cherry-pick-2454-to-oadp-1.6
  - [`c68880e533af`](https://github.com/openshift/oadp-operator/commit/c68880e533af8fe1c38c4cb0f62351ce660c3c61) Merge pull request #2461 from openshift-cherrypick-robot/cherry-pick-2453-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e81ee90062e6` → `4365110ccbf8`
  - [`ecac71ac65bb`](https://github.com/openshift/velero/commit/ecac71ac65bb97139ec0d894d87bd8458e38cf85) Enforce resource filters on cluster-wide items (#10455)
  - [`ef95718d266c`](https://github.com/openshift/velero/commit/ef95718d266c0408750b7ea1982126d63ab90380) Add operation context to user-facing error messages
  - [`80a7b41f7b97`](https://github.com/openshift/velero/commit/80a7b41f7b9703029a3a8e9a847f9e7cda6a20a2) Merge pull request #10473 from adam-jian-zhang/fix-wildcard-ns-filters-for-1.18
  - [`d7025edf8325`](https://github.com/openshift/velero/commit/d7025edf83258e649fd3154d3b27769db76c25ce) Merge branch 'release-1.18' into backport-10464-to-release-1.18
  - [`0fe080edc67a`](https://github.com/openshift/velero/commit/0fe080edc67a0c902abbbe17ca9b454042864a44) Merge pull request #10474 from chlins/backport-10464-to-release-1.18
  - [`31acdc02d83f`](https://github.com/openshift/velero/commit/31acdc02d83fe26d0e0bc47baf422c875d887e77) Bump Golang and dependencies versions. (#10489)
  - [`1433dc2717bb`](https://github.com/openshift/velero/commit/1433dc2717bb87580366d3792af862ba083e3b3e) update 1.18.3 changelog
  - [`cd3fd10b093d`](https://github.com/openshift/velero/commit/cd3fd10b093dad32ee284e27fcba4e9073c9c94b) Merge pull request #10498 from Lyndon-Li/release-1.18
  - [`3301897ce4d9`](https://github.com/openshift/velero/commit/3301897ce4d9417a773ef75d566b62092a3b605e) merge upstream/v1.18.3 into oadp-1.6
  - [`1f9c742ffba1`](https://github.com/openshift/velero/commit/1f9c742ffba1aed6dc42cd1fdf33dd4343029c79) skip subresource in resource discovery (#6688)
  - [`ff875ea6bf35`](https://github.com/openshift/velero/commit/ff875ea6bf35004e06f382144ba1d9f41042689b) fix issue 6753
  - [`d238714047dc`](https://github.com/openshift/velero/commit/d238714047dc299d4cafde03033d2a167dead091) Update restore controller logic for restore deletion (#6761)
  - [`fdc2a34256c7`](https://github.com/openshift/velero/commit/fdc2a34256c7c3d4b71f728e29e3339e5c32365a) Fix #6752: add namespace exclude check.
  - [`029092569b4e`](https://github.com/openshift/velero/commit/029092569b4ea869c58af0b99b7d69c319403563) add csi snapshot data movement doc
  - [`1d1ec766cbef`](https://github.com/openshift/velero/commit/1d1ec766cbef52b931bb673277bca50fb92681dc) Modify changelogs for v1.12
  - [`28912e65a631`](https://github.com/openshift/velero/commit/28912e65a631f26c17078a6976471448028da3a3) issue 6786:always delete VSC regardless of the deletion policy
  - [`f01c41afb6ac`](https://github.com/openshift/velero/commit/f01c41afb6acc1556f87b753a6803d2e20bbcab5) issue: move plugin depdending podvolume functions to util pkg
  - [`011819d35e82`](https://github.com/openshift/velero/commit/011819d35e82bb95cebf3d38f711397098b1ee5f) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`7653e7998b1f`](https://github.com/openshift/velero/commit/7653e7998b1fbe07e83fdacb77e51f1857677f30) changelog
  - [`eb50831cce78`](https://github.com/openshift/velero/commit/eb50831cce78a8af5f1de449902f1f322c3c622a) Add support for block volumes (#6680) (#6897)
  - [`76d1f1c0d1b4`](https://github.com/openshift/velero/commit/76d1f1c0d1b4e16ca6bdd03b64de177c39365bdf) Replace the base image with paketobuildpacks image
  - [`fa1ac69b612c`](https://github.com/openshift/velero/commit/fa1ac69b612c66cc0d03f6bfc4244715634a9086) issue 6734: spread backup pod evenly
  - [`71e9c63a23ea`](https://github.com/openshift/velero/commit/71e9c63a23ea402ebe8030ccc215db8398260a8f) Add doc links for new features to release note
  - [`b5e23f756013`](https://github.com/openshift/velero/commit/b5e23f7560130466a0a3d02d3885cc5e733001e3) fix issue 6647
  - [`7d073494ed72`](https://github.com/openshift/velero/commit/7d073494ed724ac66edf0a8400ff98552b6fa9b2) Perf improvements for existing resource restore
  - [`ee6dc7fb1da1`](https://github.com/openshift/velero/commit/ee6dc7fb1da16c88d9f838814604047a174c10b7) issue #6807: Retry failed create when using generateName
  - [`7c2d05450c95`](https://github.com/openshift/velero/commit/7c2d05450c955258da953ec1bf32a3a1ac234a17) Import auth provider plugins
  - [`ec059b890732`](https://github.com/openshift/velero/commit/ec059b890732f214c7f1c137fd0fc1ce67808879) Add v1.12.1 changelog
  - [`41665c5390a7`](https://github.com/openshift/velero/commit/41665c5390a765f3e0ce3520472a1d7181568954) Make Windows build skip BlockMode code.
  - [`33508f366de2`](https://github.com/openshift/velero/commit/33508f366de22fc47bde2d6920d1bd343494b04d) udmrepo use region specified in BSL when s3URL is empty
  - [`e35fd3019cc6`](https://github.com/openshift/velero/commit/e35fd3019cc64e0be6bacf149213d940529723da) Change v1.12.1 changelog
  - [`ed26d9363631`](https://github.com/openshift/velero/commit/ed26d93636317e39c66a7d35f1d1171e1b251fea) Dockerfile.ubi/travis local files
  - [`42682b27f0ab`](https://github.com/openshift/velero/commit/42682b27f0abd01049458ea8c7fc09ee4459b936) Add BZ + Publish automation to repo (#82)
  - [`fdc947fa038f`](https://github.com/openshift/velero/commit/fdc947fa038f1af21c3b76f08e9fab171dc0ffd5) remove dependabot config from fork
  - [`50bbaa135572`](https://github.com/openshift/velero/commit/50bbaa135572fd8ea6c7ae8f914dfb14d90ca4c6) Create Makefile.prow
  - [`3e3e31e459b2`](https://github.com/openshift/velero/commit/3e3e31e459b220f7c46a9df49921027147aba416) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`7a5d12dd6bf3`](https://github.com/openshift/velero/commit/7a5d12dd6bf36c58d5d5868264460480bd8d386b) build velero-helper binary for datamover pod
  - [`02ab905b8a99`](https://github.com/openshift/velero/commit/02ab905b8a997a172798eed028c37a2a52492064) restore: Use warning when Create IsAlreadyExist and Get error
  - [`1cb342691ccb`](https://github.com/openshift/velero/commit/1cb342691ccb040a67a0ed0dc321147f6d0b768d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`3d51a39caf06`](https://github.com/openshift/velero/commit/3d51a39caf062667c2cf481fca556e7e62c147f7) use ubi9-latest to build
  - [`cc35c1774d87`](https://github.com/openshift/velero/commit/cc35c1774d8766390a3ff5f276fc2363e6fd9e87) OADP-4225: add tzdata to Dockerfile.ubi
  - [`585d620deaaa`](https://github.com/openshift/velero/commit/585d620deaaa5c696d3c0ed25209bf0fe55712f8) fix: CI (#316)
  - [`b88f050fc47a`](https://github.com/openshift/velero/commit/b88f050fc47a223a395f7e979deded1b6d11e297) fix: ARM images (#332)
  - [`78a35c86c179`](https://github.com/openshift/velero/commit/78a35c86c1799c70b65102583b1845890e5f201a) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7ca0c16f9a92`](https://github.com/openshift/velero/commit/7ca0c16f9a92a15e350bf01d84f5410c2d2fcfb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`8f141eddaed0`](https://github.com/openshift/velero/commit/8f141eddaed011edd79b0354a3bea9b28907265d) Downstream only: Rework of Makefile and incusion of lint
  - [`5075b44282db`](https://github.com/openshift/velero/commit/5075b44282dbac61ce2bce6fa4200a2ad036ee22) Downstream only - fix lint error in downtream change (#343)
  - [`bf030a1dd5aa`](https://github.com/openshift/velero/commit/bf030a1dd5aa6db221eb9c4f84d0e600158d28ab) run oadp-operator e2e test from the velero repo (#353)
  - [`95af523b9f73`](https://github.com/openshift/velero/commit/95af523b9f73a61cfc75bba9267df1a9211f4da9) DS Owners
  - [`37b6f06b762c`](https://github.com/openshift/velero/commit/37b6f06b762c32c5ac70600324f0d4c4ee4843ba) updated controller-gen version
  - [`05bc6dc7486f`](https://github.com/openshift/velero/commit/05bc6dc7486fc341824a9b09d78b452ddb3d6532) Include velero-restore-helper binary in velero image (#374)
  - [`5914e2db524a`](https://github.com/openshift/velero/commit/5914e2db524aef5faea3443283abc7e679979f8f) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c104d1608c3f`](https://github.com/openshift/velero/commit/c104d1608c3fbe23e9e90487209f2821734fdedc) UPSTREAM: <drop>: Updating go modules
  - [`b62c786ac8b5`](https://github.com/openshift/velero/commit/b62c786ac8b58014bab2bec26c31923ff2273c02) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`705d3104011e`](https://github.com/openshift/velero/commit/705d3104011e9855e22cee585463708857dd597f) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`f494d8cd3e1a`](https://github.com/openshift/velero/commit/f494d8cd3e1a4adb8baf46b673dd0aa7460314e3) UPSTREAM: <drop>: Updating go modules
  - [`dea7aaaadf73`](https://github.com/openshift/velero/commit/dea7aaaadf73940caa5113f6db1b906e32956a91) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`d1663f79073c`](https://github.com/openshift/velero/commit/d1663f79073c3f3579480044819faefb2fb0da84) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0afaf98f5595`](https://github.com/openshift/velero/commit/0afaf98f5595241ad68799d58bd9adf9e22c5711) add konflux.Dockerfile to oadp-1.6
  - [`fbd2e25b9378`](https://github.com/openshift/velero/commit/fbd2e25b9378c51515db3048d784726ce0408e45) update velero version to 1.18.0
  - [`b9dc9cc56cc5`](https://github.com/openshift/velero/commit/b9dc9cc56cc55db2579ca9d158cbe0c56edfcdff) UPSTREAM: <drop>: Updating go modules
  - [`8a3044439fc2`](https://github.com/openshift/velero/commit/8a3044439fc273b17a8faea33023df8587ae7adc) UPSTREAM: <drop>: Updating go modules
  - [`3d26370cd390`](https://github.com/openshift/velero/commit/3d26370cd39038c2830a64ce91fa0b6639109c48) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`46b55ab108d6`](https://github.com/openshift/velero/commit/46b55ab108d6a44b7f9338168c5c4fda292b2c01) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`0c3617df90c8`](https://github.com/openshift/velero/commit/0c3617df90c8e6bd1516b1ce606c8f61c89017d7) UPSTREAM: <drop>: Updating go modules
  - [`c48b77bb0b4b`](https://github.com/openshift/velero/commit/c48b77bb0b4bad852e0f72567de2ff66c8541704) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`78dd3e9eb64d`](https://github.com/openshift/velero/commit/78dd3e9eb64d7f76f76a84ab6f138a516efd26e7) UPSTREAM: <drop>: Updating go modules
  - [`b2c870fd22a7`](https://github.com/openshift/velero/commit/b2c870fd22a71100ddc1b49f061fcd8d9954f6ac) Fix CSI snapshot rate limiter context deadline errors
  - [`a7387c32ab51`](https://github.com/openshift/velero/commit/a7387c32ab517afd612a8e33a7ddd3ae00759e2e) Fix backup performance regression with includedNamespaces ["*"]
  - [`7682161fb1f2`](https://github.com/openshift/velero/commit/7682161fb1f23d70a33e3af5421c505b8e27ec06) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`f3d5777742fe`](https://github.com/openshift/velero/commit/f3d5777742fe0cc0151760ee78c97dd5d639b94b) UPSTREAM: <drop>: Updating go modules
  - [`cb7590b19965`](https://github.com/openshift/velero/commit/cb7590b19965d32b5931f7f10db06b754cdd384f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`40a24d48cb76`](https://github.com/openshift/velero/commit/40a24d48cb763838df0863147295d5c312f491c6) Fail fast when golangci-lint version extraction returns empty
  - [`b2f6251cebbe`](https://github.com/openshift/velero/commit/b2f6251cebbedeac0054fded5e54b6777922b1c1) Add joeavaikath to OWNERS
  - [`f820d62547fc`](https://github.com/openshift/velero/commit/f820d62547fc09ed19bad1e2cbd51b05102bb915) UPSTREAM: <drop>: Updating go modules
  - [`ffd9cf9a2224`](https://github.com/openshift/velero/commit/ffd9cf9a2224ac5fc81be1a423b86f9850fbd97b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`01560c2e4b57`](https://github.com/openshift/velero/commit/01560c2e4b579e4c71fc6ea4d915757930a8e438) Remove inactive users from OWNERS
  - [`bc1c6306846d`](https://github.com/openshift/velero/commit/bc1c6306846d0875435f30ec1a3eaf1836430122) UPSTREAM: <drop>: Updating go modules
  - [`ba165bc06001`](https://github.com/openshift/velero/commit/ba165bc06001f38aad24909e4a463ce2e113515e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`325e9b026d5d`](https://github.com/openshift/velero/commit/325e9b026d5d5f60157a060a796603e039cf3367) ci: gate changelog check to upstream repo on oadp-1.6
  - [`9a47cb677b1b`](https://github.com/openshift/velero/commit/9a47cb677b1bcf9f2569926cfa81138ae1b5a01a) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`b798fbac9ccc`](https://github.com/openshift/velero/commit/b798fbac9cccdd82c4254343651f4079df8ce7f2) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`e76cd65f3225`](https://github.com/openshift/velero/commit/e76cd65f322528d432475f4b605e7ce2c3a0e566) Add PrasadJoshi12 as approver and reviewer
  - [`fbc0c336a657`](https://github.com/openshift/velero/commit/fbc0c336a6577fe3207f2f3f981dd122ce8245af) UPSTREAM: <drop>: Updating go modules
  - [`e3e1ec2dc05d`](https://github.com/openshift/velero/commit/e3e1ec2dc05d91c18d55eddafcf59c775e2321b0) Merge pull request #576 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8aeb03f8fec6`](https://github.com/openshift/velero/commit/8aeb03f8fec6ba391908fa0580b3b54e4e458849) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`e12476d802d9`](https://github.com/openshift/velero/commit/e12476d802d95b3395b4a8d793b9ef832324e357) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`11fe4c58a7c0`](https://github.com/openshift/velero/commit/11fe4c58a7c0124f1f3dbd7241b375b93c4e69e7) Merge pull request #579 from redhat-chai-bot/cherry-pick/10141-oadp-1.6
  - [`a57777849dae`](https://github.com/openshift/velero/commit/a57777849dae023fbbce7dbf0651171bacf4e527) Fix 1 CVEs
  - [`dcb44760285c`](https://github.com/openshift/velero/commit/dcb44760285cbd2bd15fa3991638294830ab7cbb) Merge pull request #580 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20260922-1
  - [`56268b748701`](https://github.com/openshift/velero/commit/56268b748701ec0cee78e6d6bbd88b47ff3f8355) UPSTREAM: <drop>: Updating go modules
  - [`81a29f44b813`](https://github.com/openshift/velero/commit/81a29f44b813af9455990f75f55e855689370b4a) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8c922796cf86b5f20976f559d59a9) Merge pull request #581 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e81ee90062e6` → `4365110ccbf8`
  - [`ecac71ac65bb`](https://github.com/openshift/velero/commit/ecac71ac65bb97139ec0d894d87bd8458e38cf85) Enforce resource filters on cluster-wide items (#10455)
  - [`ef95718d266c`](https://github.com/openshift/velero/commit/ef95718d266c0408750b7ea1982126d63ab90380) Add operation context to user-facing error messages
  - [`80a7b41f7b97`](https://github.com/openshift/velero/commit/80a7b41f7b9703029a3a8e9a847f9e7cda6a20a2) Merge pull request #10473 from adam-jian-zhang/fix-wildcard-ns-filters-for-1.18
  - [`d7025edf8325`](https://github.com/openshift/velero/commit/d7025edf83258e649fd3154d3b27769db76c25ce) Merge branch 'release-1.18' into backport-10464-to-release-1.18
  - [`0fe080edc67a`](https://github.com/openshift/velero/commit/0fe080edc67a0c902abbbe17ca9b454042864a44) Merge pull request #10474 from chlins/backport-10464-to-release-1.18
  - [`31acdc02d83f`](https://github.com/openshift/velero/commit/31acdc02d83fe26d0e0bc47baf422c875d887e77) Bump Golang and dependencies versions. (#10489)
  - [`1433dc2717bb`](https://github.com/openshift/velero/commit/1433dc2717bb87580366d3792af862ba083e3b3e) update 1.18.3 changelog
  - [`cd3fd10b093d`](https://github.com/openshift/velero/commit/cd3fd10b093dad32ee284e27fcba4e9073c9c94b) Merge pull request #10498 from Lyndon-Li/release-1.18
  - [`3301897ce4d9`](https://github.com/openshift/velero/commit/3301897ce4d9417a773ef75d566b62092a3b605e) merge upstream/v1.18.3 into oadp-1.6
  - [`1f9c742ffba1`](https://github.com/openshift/velero/commit/1f9c742ffba1aed6dc42cd1fdf33dd4343029c79) skip subresource in resource discovery (#6688)
  - [`ff875ea6bf35`](https://github.com/openshift/velero/commit/ff875ea6bf35004e06f382144ba1d9f41042689b) fix issue 6753
  - [`d238714047dc`](https://github.com/openshift/velero/commit/d238714047dc299d4cafde03033d2a167dead091) Update restore controller logic for restore deletion (#6761)
  - [`fdc2a34256c7`](https://github.com/openshift/velero/commit/fdc2a34256c7c3d4b71f728e29e3339e5c32365a) Fix #6752: add namespace exclude check.
  - [`029092569b4e`](https://github.com/openshift/velero/commit/029092569b4ea869c58af0b99b7d69c319403563) add csi snapshot data movement doc
  - [`1d1ec766cbef`](https://github.com/openshift/velero/commit/1d1ec766cbef52b931bb673277bca50fb92681dc) Modify changelogs for v1.12
  - [`28912e65a631`](https://github.com/openshift/velero/commit/28912e65a631f26c17078a6976471448028da3a3) issue 6786:always delete VSC regardless of the deletion policy
  - [`f01c41afb6ac`](https://github.com/openshift/velero/commit/f01c41afb6acc1556f87b753a6803d2e20bbcab5) issue: move plugin depdending podvolume functions to util pkg
  - [`011819d35e82`](https://github.com/openshift/velero/commit/011819d35e82bb95cebf3d38f711397098b1ee5f) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`7653e7998b1f`](https://github.com/openshift/velero/commit/7653e7998b1fbe07e83fdacb77e51f1857677f30) changelog
  - [`eb50831cce78`](https://github.com/openshift/velero/commit/eb50831cce78a8af5f1de449902f1f322c3c622a) Add support for block volumes (#6680) (#6897)
  - [`76d1f1c0d1b4`](https://github.com/openshift/velero/commit/76d1f1c0d1b4e16ca6bdd03b64de177c39365bdf) Replace the base image with paketobuildpacks image
  - [`fa1ac69b612c`](https://github.com/openshift/velero/commit/fa1ac69b612c66cc0d03f6bfc4244715634a9086) issue 6734: spread backup pod evenly
  - [`71e9c63a23ea`](https://github.com/openshift/velero/commit/71e9c63a23ea402ebe8030ccc215db8398260a8f) Add doc links for new features to release note
  - [`b5e23f756013`](https://github.com/openshift/velero/commit/b5e23f7560130466a0a3d02d3885cc5e733001e3) fix issue 6647
  - [`7d073494ed72`](https://github.com/openshift/velero/commit/7d073494ed724ac66edf0a8400ff98552b6fa9b2) Perf improvements for existing resource restore
  - [`ee6dc7fb1da1`](https://github.com/openshift/velero/commit/ee6dc7fb1da16c88d9f838814604047a174c10b7) issue #6807: Retry failed create when using generateName
  - [`7c2d05450c95`](https://github.com/openshift/velero/commit/7c2d05450c955258da953ec1bf32a3a1ac234a17) Import auth provider plugins
  - [`ec059b890732`](https://github.com/openshift/velero/commit/ec059b890732f214c7f1c137fd0fc1ce67808879) Add v1.12.1 changelog
  - [`41665c5390a7`](https://github.com/openshift/velero/commit/41665c5390a765f3e0ce3520472a1d7181568954) Make Windows build skip BlockMode code.
  - [`33508f366de2`](https://github.com/openshift/velero/commit/33508f366de22fc47bde2d6920d1bd343494b04d) udmrepo use region specified in BSL when s3URL is empty
  - [`e35fd3019cc6`](https://github.com/openshift/velero/commit/e35fd3019cc64e0be6bacf149213d940529723da) Change v1.12.1 changelog
  - [`ed26d9363631`](https://github.com/openshift/velero/commit/ed26d93636317e39c66a7d35f1d1171e1b251fea) Dockerfile.ubi/travis local files
  - [`42682b27f0ab`](https://github.com/openshift/velero/commit/42682b27f0abd01049458ea8c7fc09ee4459b936) Add BZ + Publish automation to repo (#82)
  - [`fdc947fa038f`](https://github.com/openshift/velero/commit/fdc947fa038f1af21c3b76f08e9fab171dc0ffd5) remove dependabot config from fork
  - [`50bbaa135572`](https://github.com/openshift/velero/commit/50bbaa135572fd8ea6c7ae8f914dfb14d90ca4c6) Create Makefile.prow
  - [`3e3e31e459b2`](https://github.com/openshift/velero/commit/3e3e31e459b220f7c46a9df49921027147aba416) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`7a5d12dd6bf3`](https://github.com/openshift/velero/commit/7a5d12dd6bf36c58d5d5868264460480bd8d386b) build velero-helper binary for datamover pod
  - [`02ab905b8a99`](https://github.com/openshift/velero/commit/02ab905b8a997a172798eed028c37a2a52492064) restore: Use warning when Create IsAlreadyExist and Get error
  - [`1cb342691ccb`](https://github.com/openshift/velero/commit/1cb342691ccb040a67a0ed0dc321147f6d0b768d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`3d51a39caf06`](https://github.com/openshift/velero/commit/3d51a39caf062667c2cf481fca556e7e62c147f7) use ubi9-latest to build
  - [`cc35c1774d87`](https://github.com/openshift/velero/commit/cc35c1774d8766390a3ff5f276fc2363e6fd9e87) OADP-4225: add tzdata to Dockerfile.ubi
  - [`585d620deaaa`](https://github.com/openshift/velero/commit/585d620deaaa5c696d3c0ed25209bf0fe55712f8) fix: CI (#316)
  - [`b88f050fc47a`](https://github.com/openshift/velero/commit/b88f050fc47a223a395f7e979deded1b6d11e297) fix: ARM images (#332)
  - [`78a35c86c179`](https://github.com/openshift/velero/commit/78a35c86c1799c70b65102583b1845890e5f201a) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7ca0c16f9a92`](https://github.com/openshift/velero/commit/7ca0c16f9a92a15e350bf01d84f5410c2d2fcfb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`8f141eddaed0`](https://github.com/openshift/velero/commit/8f141eddaed011edd79b0354a3bea9b28907265d) Downstream only: Rework of Makefile and incusion of lint
  - [`5075b44282db`](https://github.com/openshift/velero/commit/5075b44282dbac61ce2bce6fa4200a2ad036ee22) Downstream only - fix lint error in downtream change (#343)
  - [`bf030a1dd5aa`](https://github.com/openshift/velero/commit/bf030a1dd5aa6db221eb9c4f84d0e600158d28ab) run oadp-operator e2e test from the velero repo (#353)
  - [`95af523b9f73`](https://github.com/openshift/velero/commit/95af523b9f73a61cfc75bba9267df1a9211f4da9) DS Owners
  - [`37b6f06b762c`](https://github.com/openshift/velero/commit/37b6f06b762c32c5ac70600324f0d4c4ee4843ba) updated controller-gen version
  - [`05bc6dc7486f`](https://github.com/openshift/velero/commit/05bc6dc7486fc341824a9b09d78b452ddb3d6532) Include velero-restore-helper binary in velero image (#374)
  - [`5914e2db524a`](https://github.com/openshift/velero/commit/5914e2db524aef5faea3443283abc7e679979f8f) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c104d1608c3f`](https://github.com/openshift/velero/commit/c104d1608c3fbe23e9e90487209f2821734fdedc) UPSTREAM: <drop>: Updating go modules
  - [`b62c786ac8b5`](https://github.com/openshift/velero/commit/b62c786ac8b58014bab2bec26c31923ff2273c02) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`705d3104011e`](https://github.com/openshift/velero/commit/705d3104011e9855e22cee585463708857dd597f) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`f494d8cd3e1a`](https://github.com/openshift/velero/commit/f494d8cd3e1a4adb8baf46b673dd0aa7460314e3) UPSTREAM: <drop>: Updating go modules
  - [`dea7aaaadf73`](https://github.com/openshift/velero/commit/dea7aaaadf73940caa5113f6db1b906e32956a91) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`d1663f79073c`](https://github.com/openshift/velero/commit/d1663f79073c3f3579480044819faefb2fb0da84) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0afaf98f5595`](https://github.com/openshift/velero/commit/0afaf98f5595241ad68799d58bd9adf9e22c5711) add konflux.Dockerfile to oadp-1.6
  - [`fbd2e25b9378`](https://github.com/openshift/velero/commit/fbd2e25b9378c51515db3048d784726ce0408e45) update velero version to 1.18.0
  - [`b9dc9cc56cc5`](https://github.com/openshift/velero/commit/b9dc9cc56cc55db2579ca9d158cbe0c56edfcdff) UPSTREAM: <drop>: Updating go modules
  - [`8a3044439fc2`](https://github.com/openshift/velero/commit/8a3044439fc273b17a8faea33023df8587ae7adc) UPSTREAM: <drop>: Updating go modules
  - [`3d26370cd390`](https://github.com/openshift/velero/commit/3d26370cd39038c2830a64ce91fa0b6639109c48) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`46b55ab108d6`](https://github.com/openshift/velero/commit/46b55ab108d6a44b7f9338168c5c4fda292b2c01) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`0c3617df90c8`](https://github.com/openshift/velero/commit/0c3617df90c8e6bd1516b1ce606c8f61c89017d7) UPSTREAM: <drop>: Updating go modules
  - [`c48b77bb0b4b`](https://github.com/openshift/velero/commit/c48b77bb0b4bad852e0f72567de2ff66c8541704) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`78dd3e9eb64d`](https://github.com/openshift/velero/commit/78dd3e9eb64d7f76f76a84ab6f138a516efd26e7) UPSTREAM: <drop>: Updating go modules
  - [`b2c870fd22a7`](https://github.com/openshift/velero/commit/b2c870fd22a71100ddc1b49f061fcd8d9954f6ac) Fix CSI snapshot rate limiter context deadline errors
  - [`a7387c32ab51`](https://github.com/openshift/velero/commit/a7387c32ab517afd612a8e33a7ddd3ae00759e2e) Fix backup performance regression with includedNamespaces ["*"]
  - [`7682161fb1f2`](https://github.com/openshift/velero/commit/7682161fb1f23d70a33e3af5421c505b8e27ec06) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`f3d5777742fe`](https://github.com/openshift/velero/commit/f3d5777742fe0cc0151760ee78c97dd5d639b94b) UPSTREAM: <drop>: Updating go modules
  - [`cb7590b19965`](https://github.com/openshift/velero/commit/cb7590b19965d32b5931f7f10db06b754cdd384f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`40a24d48cb76`](https://github.com/openshift/velero/commit/40a24d48cb763838df0863147295d5c312f491c6) Fail fast when golangci-lint version extraction returns empty
  - [`b2f6251cebbe`](https://github.com/openshift/velero/commit/b2f6251cebbedeac0054fded5e54b6777922b1c1) Add joeavaikath to OWNERS
  - [`f820d62547fc`](https://github.com/openshift/velero/commit/f820d62547fc09ed19bad1e2cbd51b05102bb915) UPSTREAM: <drop>: Updating go modules
  - [`ffd9cf9a2224`](https://github.com/openshift/velero/commit/ffd9cf9a2224ac5fc81be1a423b86f9850fbd97b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`01560c2e4b57`](https://github.com/openshift/velero/commit/01560c2e4b579e4c71fc6ea4d915757930a8e438) Remove inactive users from OWNERS
  - [`bc1c6306846d`](https://github.com/openshift/velero/commit/bc1c6306846d0875435f30ec1a3eaf1836430122) UPSTREAM: <drop>: Updating go modules
  - [`ba165bc06001`](https://github.com/openshift/velero/commit/ba165bc06001f38aad24909e4a463ce2e113515e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`325e9b026d5d`](https://github.com/openshift/velero/commit/325e9b026d5d5f60157a060a796603e039cf3367) ci: gate changelog check to upstream repo on oadp-1.6
  - [`9a47cb677b1b`](https://github.com/openshift/velero/commit/9a47cb677b1bcf9f2569926cfa81138ae1b5a01a) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`b798fbac9ccc`](https://github.com/openshift/velero/commit/b798fbac9cccdd82c4254343651f4079df8ce7f2) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`e76cd65f3225`](https://github.com/openshift/velero/commit/e76cd65f322528d432475f4b605e7ce2c3a0e566) Add PrasadJoshi12 as approver and reviewer
  - [`fbc0c336a657`](https://github.com/openshift/velero/commit/fbc0c336a6577fe3207f2f3f981dd122ce8245af) UPSTREAM: <drop>: Updating go modules
  - [`e3e1ec2dc05d`](https://github.com/openshift/velero/commit/e3e1ec2dc05d91c18d55eddafcf59c775e2321b0) Merge pull request #576 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8aeb03f8fec6`](https://github.com/openshift/velero/commit/8aeb03f8fec6ba391908fa0580b3b54e4e458849) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`e12476d802d9`](https://github.com/openshift/velero/commit/e12476d802d95b3395b4a8d793b9ef832324e357) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`11fe4c58a7c0`](https://github.com/openshift/velero/commit/11fe4c58a7c0124f1f3dbd7241b375b93c4e69e7) Merge pull request #579 from redhat-chai-bot/cherry-pick/10141-oadp-1.6
  - [`a57777849dae`](https://github.com/openshift/velero/commit/a57777849dae023fbbce7dbf0651171bacf4e527) Fix 1 CVEs
  - [`dcb44760285c`](https://github.com/openshift/velero/commit/dcb44760285cbd2bd15fa3991638294830ab7cbb) Merge pull request #580 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20260922-1
  - [`56268b748701`](https://github.com/openshift/velero/commit/56268b748701ec0cee78e6d6bbd88b47ff3f8355) UPSTREAM: <drop>: Updating go modules
  - [`81a29f44b813`](https://github.com/openshift/velero/commit/81a29f44b813af9455990f75f55e855689370b4a) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8c922796cf86b5f20976f559d59a9) Merge pull request #581 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.6): `990719ca53f4` → `32bd46f3e62e`
  - [`51c871e4ad17`](https://github.com/openshift/restic/commit/51c871e4ad174d53469afc39a2431f593759bdd8) Fix 5 CVEs
  - [`32bd46f3e62e`](https://github.com/openshift/restic/commit/32bd46f3e62e6fc2e421f18816b32b9458c4ec83) Merge pull request #67 from oadp-rebasebot/cve-fix/oadp-1.6/20260921-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `9d3c597548ee` → `c880aae06643`
  - [`0b52052c9c27`](https://github.com/migtools/kopia/commit/0b52052c9c27065e99a959daf26d6dab7d30a6c4) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`7a0e17b596c9`](https://github.com/migtools/kopia/commit/7a0e17b596c9a3b6785bc1666bfe4633bf1d124e) OADP-7565: bump Go toolchain to 1.25.8 and update dependencies
  - [`edde1044496e`](https://github.com/migtools/kopia/commit/edde1044496e65835f7e367e1c48f6db30bffa6a) Merge pull request #3 from migtools/oadp-1.6-go1.25.8
  - [`56c524bacd68`](https://github.com/migtools/kopia/commit/56c524bacd68759d4a5440fc808b830e294c0ec3) merge upstream/oadp-1.6 into oadp-1.6
  - [`257913d5f79f`](https://github.com/migtools/kopia/commit/257913d5f79f53c670f460b6e6da27c57f1767a4) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`53dd6c419909`](https://github.com/migtools/kopia/commit/53dd6c419909e71187be7508a16ebc271f117cd0) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`25d151a5ad0c`](https://github.com/migtools/kopia/commit/25d151a5ad0cf68293496393d6121bb52cdf4c98) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`272fa6c33339`](https://github.com/migtools/kopia/commit/272fa6c33339ba7abf856a219dee79787c90e0cc) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`b7fc93934631`](https://github.com/migtools/kopia/commit/b7fc9393463141be0b74cf2cba19557c73dee899) UPSTREAM: <carry>: Disable dependency-review workflow
  - [`5641521e7554`](https://github.com/migtools/kopia/commit/5641521e75543c6d93fd1eb78dbb82e06de1afc3) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`f336e8c3cdde`](https://github.com/migtools/kopia/commit/f336e8c3cdded7d3a964eb33e5e09bf21ae771dc) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`1eb4d6aad021`](https://github.com/migtools/kopia/commit/1eb4d6aad0211d895195dc793ca06a8b0d3bc8f9) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`79c650487805`](https://github.com/migtools/kopia/commit/79c650487805b7907621a68b00a81a44d4eaaed2) Merge pull request #7 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`0529f4d829e5`](https://github.com/migtools/kopia/commit/0529f4d829e552b15cdcef73709bec59c3d510fb) add konflux docker file
  - [`d08d9011ab0c`](https://github.com/migtools/kopia/commit/d08d9011ab0c7f763f12f0112f0cea260ca1defa) Merge pull request #8 from weshayutin/konflux
  - [`79026c048f41`](https://github.com/migtools/kopia/commit/79026c048f4153054d6c85ea1fea6344e08e6be5) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`dfff95d85f9e`](https://github.com/migtools/kopia/commit/dfff95d85f9e19f7705f69340ef1a7e8074ec4a0) Upstream: <carry>: Use clean binary names in download server
  - [`2e113bcad6ef`](https://github.com/migtools/kopia/commit/2e113bcad6ef7b8de405159d404c7a4a490cdbc8) UPSTREAM: <carry>: Add OWNERS file
  - [`58a3c8aaa5cf`](https://github.com/migtools/kopia/commit/58a3c8aaa5cfe1af773820957330cda57756ddc0) Merge pull request #12 from migtools/add-owners-oadp-1.6
  - [`4412e641228b`](https://github.com/migtools/kopia/commit/4412e641228bee7b1f4e1a17bc4858871238692a) UPSTREAM: <carry>: Disable remaining irrelevant GitHub Actions workflows
  - [`5a317de5822d`](https://github.com/migtools/kopia/commit/5a317de5822df5736e38508d8229483be9d90301) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`a5fd20a40456`](https://github.com/migtools/kopia/commit/a5fd20a404560d3f8d687b8c1b7fe211cb2549b5) Merge pull request #15 from mpryc/disable-remaining-ci-vmdp-1.6
  - [`ceed983fc65f`](https://github.com/migtools/kopia/commit/ceed983fc65f1d5c2345ad9d9e95fd315799d767) Merge pull request #10 from migtools/cherry-pick-clean-names-oadp-1.6
  - [`490d780ab8ac`](https://github.com/migtools/kopia/commit/490d780ab8ac5616154a63e7c6e022cb8177eb6f) merge upstream/oadp-1.6 into oadp-1.6
  - [`d2eef20cafb1`](https://github.com/migtools/kopia/commit/d2eef20cafb110e29edd21fd354918b7a5bf8fe5) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`552daf433c97`](https://github.com/migtools/kopia/commit/552daf433c970efa53ae981fad34eb701c3b60e5) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`a435199f998b`](https://github.com/migtools/kopia/commit/a435199f998bc8913ec32cb9f36e6022e3827075) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`7baad183286f`](https://github.com/migtools/kopia/commit/7baad183286f74a44cda65ded04e92bef0abdc2c) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`e70c512295ad`](https://github.com/migtools/kopia/commit/e70c512295ad6e37b53f2633073b3c1c4fafa31b) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`c5e57c931256`](https://github.com/migtools/kopia/commit/c5e57c9312565644fe06767f3c3d2e6ebb8547dd) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`8720ddca7ff5`](https://github.com/migtools/kopia/commit/8720ddca7ff588897727ce954abf913c254cd96e) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`54f7c3b375d5`](https://github.com/migtools/kopia/commit/54f7c3b375d5f8820aa3de23e81eb46295d0a17e) add konflux docker file
  - [`7a33bd386c72`](https://github.com/migtools/kopia/commit/7a33bd386c72a8149913ac135f0b57f75a92e743) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`dab7f838ce7f`](https://github.com/migtools/kopia/commit/dab7f838ce7f77a222648fa38664831bf3c15e30) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`31471143676a`](https://github.com/migtools/kopia/commit/31471143676a868105ceada43381373f177a0302) Upstream: <carry>: Use clean binary names in download server
  - [`c992956ae9ef`](https://github.com/migtools/kopia/commit/c992956ae9efc25c5f072d0f39eef04d3f483bcc) Merge pull request #18 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`fca9f884d500`](https://github.com/migtools/kopia/commit/fca9f884d5007544454a155acd8032e962eac602) fips enabled on all things
  - [`38b179810294`](https://github.com/migtools/kopia/commit/38b179810294dbc3d150d951e40ffedcb1a67ae0) Merge pull request #25 from weshayutin/ffff
  - [`18e1c3daa670`](https://github.com/migtools/kopia/commit/18e1c3daa6703e2cc040140c584996c6784b3352) Remove execute bit from archived binaries in konflux build
  - [`2be74f7cc560`](https://github.com/migtools/kopia/commit/2be74f7cc560a0842597cfa10d4c0b306b356864) Merge pull request #27 from mpryc/oadp-1.6-fips
  - [`e4dfd9e5e21c`](https://github.com/migtools/kopia/commit/e4dfd9e5e21cb34e4f9745e2af10f2cfab130908) merge upstream/oadp-1.6 into oadp-1.6
  - [`08dba39fce74`](https://github.com/migtools/kopia/commit/08dba39fce749fa8504045809cc3f6470422d7c4) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`d2f99f929fb2`](https://github.com/migtools/kopia/commit/d2f99f929fb25eb972749c25060bc1ce61dfb292) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`6ce2d7cd53c4`](https://github.com/migtools/kopia/commit/6ce2d7cd53c4921ef143a1cf0e8ee210596c6be7) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`b6785c558688`](https://github.com/migtools/kopia/commit/b6785c55868812f6b7e528872be7fe840540cc28) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`e438540a9f46`](https://github.com/migtools/kopia/commit/e438540a9f46072e03317f9b6c6950cd1c3f4636) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`505056d91494`](https://github.com/migtools/kopia/commit/505056d914940f6d1bc473ea11b6ba7da86a1980) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`06a2ea1a6f27`](https://github.com/migtools/kopia/commit/06a2ea1a6f279f30025c401a4ff9c49b57cccfa0) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`becb7a66ea40`](https://github.com/migtools/kopia/commit/becb7a66ea402c2a0f331e0e0c607d64d5395961) add konflux docker file
  - [`fc75e2f69e64`](https://github.com/migtools/kopia/commit/fc75e2f69e644a3e1e2b4939652f77829b87e615) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`a034109eb0fb`](https://github.com/migtools/kopia/commit/a034109eb0fb2c932e9e7a134d22e8fb5bebdee6) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`773f707f4eab`](https://github.com/migtools/kopia/commit/773f707f4eabf255619e5cee0c64b9240685290a) Upstream: <carry>: Use clean binary names in download server
  - [`4c6522b45bf3`](https://github.com/migtools/kopia/commit/4c6522b45bf36f1f45f84993d8f03e6b7499150a) fips enabled on all things
  - [`99f22d4e02d2`](https://github.com/migtools/kopia/commit/99f22d4e02d206495410ac904294d7365e092df5) Remove execute bit from archived binaries in konflux build
  - [`42abf9cbd875`](https://github.com/migtools/kopia/commit/42abf9cbd8751fe018cbb16c0ab5ce683e2a21d0) fix: bump google.golang.org/grpc to v1.79.3 to address CVE-2026-33186
  - [`20887ef2c4a6`](https://github.com/migtools/kopia/commit/20887ef2c4a633ac336723cf10639dbbf48f0fe9) Merge pull request #30 from weshayutin/cve-grpc-oadp-1.6
  - [`7eeea9a99aac`](https://github.com/migtools/kopia/commit/7eeea9a99aace55144659c812849d7f9ed0b2418) Merge pull request #23 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`06ae59631ff4`](https://github.com/migtools/kopia/commit/06ae59631ff45992ee58abf379161ca12e118856) merge upstream/oadp-1.6 into oadp-1.6
  - [`3c87b3a4c261`](https://github.com/migtools/kopia/commit/3c87b3a4c2614a2fcaf745c1f37f161839ee0ca3) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`20584c2a0a5a`](https://github.com/migtools/kopia/commit/20584c2a0a5a39a0e300c42ad1e6e816468a7a0e) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`4a063684d272`](https://github.com/migtools/kopia/commit/4a063684d27220e6e542fc111652b4d6bb9a6efb) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`ad93361c76bc`](https://github.com/migtools/kopia/commit/ad93361c76bc581ba92f710132883efe718fd3e9) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`a8cd663424c9`](https://github.com/migtools/kopia/commit/a8cd663424c9de03c1faa2f02d92ea32f79c4b84) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`946d59e70271`](https://github.com/migtools/kopia/commit/946d59e70271498fcc66df4efb89d3bf54290d2a) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`c4113f991c42`](https://github.com/migtools/kopia/commit/c4113f991c42026b6d4ae7c0da23e638579be217) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`7c7b18f9e73f`](https://github.com/migtools/kopia/commit/7c7b18f9e73f00dda13123cc48ba816e5eeffbad) add konflux docker file
  - [`835c645b8dc4`](https://github.com/migtools/kopia/commit/835c645b8dc4423d13ee2d4bf30f3f80df412e06) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`9a8ae72ed96a`](https://github.com/migtools/kopia/commit/9a8ae72ed96a322c63564f2e7474a087893a8b5f) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`dab47eb92c1a`](https://github.com/migtools/kopia/commit/dab47eb92c1aeeebf19946186a8098d8792e76df) Upstream: <carry>: Use clean binary names in download server
  - [`bb84b6a0ca64`](https://github.com/migtools/kopia/commit/bb84b6a0ca64174d921774917065d178a7dd768c) fips enabled on all things
  - [`7787965b4386`](https://github.com/migtools/kopia/commit/7787965b43861da6b3e5cd50cba726d22cb8f907) Remove execute bit from archived binaries in konflux build
  - [`cd61279443b6`](https://github.com/migtools/kopia/commit/cd61279443b67b4d728ec802f4180b69754974b4) fix: bump google.golang.org/grpc to v1.79.3 to address CVE-2026-33186
  - [`2a001c281690`](https://github.com/migtools/kopia/commit/2a001c2816900727f40bb9c51f6e34f2880a290b) UPSTREAM: <drop>: Updating go modules
  - [`540eda1b8c3e`](https://github.com/migtools/kopia/commit/540eda1b8c3e673f25bddd05c013fbf757aa38a3) Merge pull request #31 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`ceef9496b08b`](https://github.com/migtools/kopia/commit/ceef9496b08b38f99eddc33c24585c6402627a3b) UPSTREAM: <drop>: sync go.mod from kopia source
  - [`90438f1ac90d`](https://github.com/migtools/kopia/commit/90438f1ac90d3db7e0b816796ce0c30740a1d305) UPSTREAM: <drop>: Updating go modules
  - [`43fb8def69f2`](https://github.com/migtools/kopia/commit/43fb8def69f214584369ba4881702ab65fa975ce) Merge pull request #32 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`529c6ec169c4`](https://github.com/migtools/kopia/commit/529c6ec169c4e03304e8d7ecc7fce85012aa2a2a) Remove inactive users from OWNERS
  - [`a935ed377375`](https://github.com/migtools/kopia/commit/a935ed377375d2c620feb3f75c1a9876b573bbbe) Merge pull request #35 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
  - [`fbdaf2f0612b`](https://github.com/migtools/kopia/commit/fbdaf2f0612b41de73fc62221bb80030291d91b8) Add PrasadJoshi12 as approver and reviewer
  - [`af55d47dc447`](https://github.com/migtools/kopia/commit/af55d47dc447b1804b5f1edb14bffc8566c44ccb) Merge pull request #37 from redhat-chai-bot/add-PrasadJoshi12-owners-1.6
  - [`9577d36ba941`](https://github.com/migtools/kopia/commit/9577d36ba941ec576094d1053f36fcde8aca080b) Fix 8 CVEs
  - [`000c18e72663`](https://github.com/migtools/kopia/commit/000c18e726633d5d03ada2b06c261bfa031beb1a) Merge branch 'oadp-1.6' into cve-fix/oadp-1.6/20260921-1
  - [`6d408294ac24`](https://github.com/migtools/kopia/commit/6d408294ac24da5d27969ebf924797e761a98924) fix(gcs): use service-account credential options
  - [`92190464e624`](https://github.com/migtools/kopia/commit/92190464e62497fa5f12080f799f5edc0f545a1f) fix(gcs): use service-account credential options
  - [`3777fbf924af`](https://github.com/migtools/kopia/commit/3777fbf924af8a8b424a5c0ad99d0f27fc30a17a) Merge pull request #54 from Joeavaikath/fix/gcs-credential-lint
  - [`d4a6eeeffaf8`](https://github.com/migtools/kopia/commit/d4a6eeeffaf890350fdf6747c9cc5cf32f6e2c08) Merge pull request #39 from Joeavaikath/fix/oadp-vmdp-gcs-credential-lint
  - [`8b562ac7aa86`](https://github.com/migtools/kopia/commit/8b562ac7aa86e4f879d5be47d020f575eb3ccdd3) Merge branch 'oadp-1.6' into cve-fix/oadp-1.6/20260921-1
  - [`dfe4309f99c2`](https://github.com/migtools/kopia/commit/dfe4309f99c24ec8fefd431035d4871a00557d66) Merge branch 'oadp-1.6' into cve-fix/oadp-1.6/20260921-1
  - [`c880aae06643`](https://github.com/migtools/kopia/commit/c880aae06643df934594bc0e8025b05193bbf225) Merge pull request #53 from oadp-rebasebot/cve-fix/oadp-1.6/20260921-1

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `25e079bce7ab` → `24ca6dd477bd`
  - [`7d322931e9d0`](https://github.com/migtools/oadp-non-admin/commit/7d322931e9d034d34bd512f560f480683f1ae584) UPSTREAM: <drop>: Updating go modules
  - [`24ca6dd477bd`](https://github.com/migtools/oadp-non-admin/commit/24ca6dd477bd922a4117a7df43266b10094f979e) Merge pull request #386 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `45ae8e4d75dd` → `c68880e533af`
  - [`b6e4028e29ff`](https://github.com/openshift/oadp-operator/commit/b6e4028e29ff3f335d8158319214bb68ec04c0ed) Grant VMFR controller PVC delete permission
  - [`9d80c2d13710`](https://github.com/openshift/oadp-operator/commit/9d80c2d137104f21d60d4d2059181293e6bbdb22) UPSTREAM: <drop>: Updating go modules
  - [`77e87f8b64d7`](https://github.com/openshift/oadp-operator/commit/77e87f8b64d74c6700606a4dd134bdaec434d232) fix(nodeagent): propagate PodConfig.PriorityClassName to node-agent ConfigMap
  - [`80ca36813bec`](https://github.com/openshift/oadp-operator/commit/80ca36813becaddd07befbfe84f0d735da323ab6) Merge pull request #2459 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`da8a7d59763b`](https://github.com/openshift/oadp-operator/commit/da8a7d59763bb9c001115a390ab822ed4ebb107a) OADP-6065: auto-detect AWS region for CloudStorage-backed BSLs
  - [`e5f674a83ad8`](https://github.com/openshift/oadp-operator/commit/e5f674a83ad8832534d4cac0f80a60fb3ed0f3d7) Address CodeRabbit review on PR#2453
  - [`42b932f82862`](https://github.com/openshift/oadp-operator/commit/42b932f82862770565953a2b045e0e8ccfb1d0c2) Always rebuild BSL config from CloudStorage CR, not conditionally
  - [`ca9e5e1893fb`](https://github.com/openshift/oadp-operator/commit/ca9e5e1893fb0aaf460b3af7610c4102e6fd3097) Preserve nil BSL config when no source provides configuration
  - [`ab0db65a621b`](https://github.com/openshift/oadp-operator/commit/ab0db65a621bd7a68a0718f06c2f001becc558bd) Fix 2 CVEs
  - [`7edc1f553f68`](https://github.com/openshift/oadp-operator/commit/7edc1f553f68383098860edc7118d03cf99ea97a) OADP-8830: use correct selector for non-admin controller policy
  - [`acfe6acd0d61`](https://github.com/openshift/oadp-operator/commit/acfe6acd0d61ff5b4d64a06adf49fb3352139318) assert exact non-admin NetworkPolicy pod selector
  - [`a304f0736c76`](https://github.com/openshift/oadp-operator/commit/a304f0736c76ecce09c8357e69cda8a892e94177) Merge pull request #2460 from openshift-cherrypick-robot/cherry-pick-2452-to-oadp-1.6
  - [`a2c82c6821f7`](https://github.com/openshift/oadp-operator/commit/a2c82c6821f71faff0280a25fe034a8b3ddbe806) fix(bsl): create Secret from inline CACert and use CACertRef for cert rotation
  - [`d580758ad0ea`](https://github.com/openshift/oadp-operator/commit/d580758ad0ea80ace741230ac9fb4e710fd56381) fix(test): avoid import-shadowing of scheme package in new CACert secret test
  - [`e990bc64d4b5`](https://github.com/openshift/oadp-operator/commit/e990bc64d4b548b6615471fb0bdaa1f5e7e1ef0a) fix(bsl): guard CACert secret against foreign ownership, propagate CACertRef resolution errors
  - [`7b81be38c90a`](https://github.com/openshift/oadp-operator/commit/7b81be38c90aedcc833c5fbef8e07c77148df492) fix(bsl): make CACertRef precedence consistent across both CA cert consumers
  - [`a06a53ca043a`](https://github.com/openshift/oadp-operator/commit/a06a53ca043a7e02b35672d6779190bf9f7d9f5c) docs(api): mark inline CACert deprecated in favor of CACertRef
  - [`7b2dd3705829`](https://github.com/openshift/oadp-operator/commit/7b2dd37058292df1dfac3a8fcea038ec9d3a53ea) test(e2e): cover CACertRef alongside legacy CACert, add CloudStorage BSL coverage
  - [`93256b93e366`](https://github.com/openshift/oadp-operator/commit/93256b93e3669b206e7bdec56481d9c75bbf26b3) test(e2e): set uploaderType in CloudStorage CACert E2E DPA spec
  - [`bc6971ceacb4`](https://github.com/openshift/oadp-operator/commit/bc6971ceacb472a2ad8a5301cf529377a458201e) test(e2e): set CloudStorage prefix in CACert E2E DPA spec
  - [`78bced9082f9`](https://github.com/openshift/oadp-operator/commit/78bced9082f9cd415520cb00cc6cae55ddeeebca) fix(e2e): set Default=true on CloudStorage cacert BSL
  - [`edffa5443b4a`](https://github.com/openshift/oadp-operator/commit/edffa5443b4a043f039ccbe1e207d012a50eddde) Merge pull request #2463 from openshift-cherrypick-robot/cherry-pick-2458-to-oadp-1.6
  - [`8d30cc9ad6b5`](https://github.com/openshift/oadp-operator/commit/8d30cc9ad6b5783e4a40b93562d10e1702bec30b) Merge pull request #2462 from oadp-rebasebot/cve-fix/oadp-1.6/20260921-1
  - [`8b6033177de1`](https://github.com/openshift/oadp-operator/commit/8b6033177de18c2473abf5a62e668e5333c82343) Merge pull request #2457 from openshift-cherrypick-robot/cherry-pick-2456-to-oadp-1.6
  - [`a92831677e98`](https://github.com/openshift/oadp-operator/commit/a92831677e98103a252495ba6f2c887b2ab8d81d) UPSTREAM: <drop>: Updating go modules
  - [`4f83c95fbf74`](https://github.com/openshift/oadp-operator/commit/4f83c95fbf7466c985eaaafd256313d493a72b8a) Merge pull request #2465 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3af0f05beb58`](https://github.com/openshift/oadp-operator/commit/3af0f05beb58ebf7395fed3cdd046d241c8ee969) Merge pull request #2464 from openshift-cherrypick-robot/cherry-pick-2454-to-oadp-1.6
  - [`c68880e533af`](https://github.com/openshift/oadp-operator/commit/c68880e533af8fe1c38c4cb0f62351ce660c3c61) Merge pull request #2461 from openshift-cherrypick-robot/cherry-pick-2453-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e81ee90062e6` → `4365110ccbf8`
  - [`ecac71ac65bb`](https://github.com/openshift/velero/commit/ecac71ac65bb97139ec0d894d87bd8458e38cf85) Enforce resource filters on cluster-wide items (#10455)
  - [`ef95718d266c`](https://github.com/openshift/velero/commit/ef95718d266c0408750b7ea1982126d63ab90380) Add operation context to user-facing error messages
  - [`80a7b41f7b97`](https://github.com/openshift/velero/commit/80a7b41f7b9703029a3a8e9a847f9e7cda6a20a2) Merge pull request #10473 from adam-jian-zhang/fix-wildcard-ns-filters-for-1.18
  - [`d7025edf8325`](https://github.com/openshift/velero/commit/d7025edf83258e649fd3154d3b27769db76c25ce) Merge branch 'release-1.18' into backport-10464-to-release-1.18
  - [`0fe080edc67a`](https://github.com/openshift/velero/commit/0fe080edc67a0c902abbbe17ca9b454042864a44) Merge pull request #10474 from chlins/backport-10464-to-release-1.18
  - [`31acdc02d83f`](https://github.com/openshift/velero/commit/31acdc02d83fe26d0e0bc47baf422c875d887e77) Bump Golang and dependencies versions. (#10489)
  - [`1433dc2717bb`](https://github.com/openshift/velero/commit/1433dc2717bb87580366d3792af862ba083e3b3e) update 1.18.3 changelog
  - [`cd3fd10b093d`](https://github.com/openshift/velero/commit/cd3fd10b093dad32ee284e27fcba4e9073c9c94b) Merge pull request #10498 from Lyndon-Li/release-1.18
  - [`3301897ce4d9`](https://github.com/openshift/velero/commit/3301897ce4d9417a773ef75d566b62092a3b605e) merge upstream/v1.18.3 into oadp-1.6
  - [`1f9c742ffba1`](https://github.com/openshift/velero/commit/1f9c742ffba1aed6dc42cd1fdf33dd4343029c79) skip subresource in resource discovery (#6688)
  - [`ff875ea6bf35`](https://github.com/openshift/velero/commit/ff875ea6bf35004e06f382144ba1d9f41042689b) fix issue 6753
  - [`d238714047dc`](https://github.com/openshift/velero/commit/d238714047dc299d4cafde03033d2a167dead091) Update restore controller logic for restore deletion (#6761)
  - [`fdc2a34256c7`](https://github.com/openshift/velero/commit/fdc2a34256c7c3d4b71f728e29e3339e5c32365a) Fix #6752: add namespace exclude check.
  - [`029092569b4e`](https://github.com/openshift/velero/commit/029092569b4ea869c58af0b99b7d69c319403563) add csi snapshot data movement doc
  - [`1d1ec766cbef`](https://github.com/openshift/velero/commit/1d1ec766cbef52b931bb673277bca50fb92681dc) Modify changelogs for v1.12
  - [`28912e65a631`](https://github.com/openshift/velero/commit/28912e65a631f26c17078a6976471448028da3a3) issue 6786:always delete VSC regardless of the deletion policy
  - [`f01c41afb6ac`](https://github.com/openshift/velero/commit/f01c41afb6acc1556f87b753a6803d2e20bbcab5) issue: move plugin depdending podvolume functions to util pkg
  - [`011819d35e82`](https://github.com/openshift/velero/commit/011819d35e82bb95cebf3d38f711397098b1ee5f) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`7653e7998b1f`](https://github.com/openshift/velero/commit/7653e7998b1fbe07e83fdacb77e51f1857677f30) changelog
  - [`eb50831cce78`](https://github.com/openshift/velero/commit/eb50831cce78a8af5f1de449902f1f322c3c622a) Add support for block volumes (#6680) (#6897)
  - [`76d1f1c0d1b4`](https://github.com/openshift/velero/commit/76d1f1c0d1b4e16ca6bdd03b64de177c39365bdf) Replace the base image with paketobuildpacks image
  - [`fa1ac69b612c`](https://github.com/openshift/velero/commit/fa1ac69b612c66cc0d03f6bfc4244715634a9086) issue 6734: spread backup pod evenly
  - [`71e9c63a23ea`](https://github.com/openshift/velero/commit/71e9c63a23ea402ebe8030ccc215db8398260a8f) Add doc links for new features to release note
  - [`b5e23f756013`](https://github.com/openshift/velero/commit/b5e23f7560130466a0a3d02d3885cc5e733001e3) fix issue 6647
  - [`7d073494ed72`](https://github.com/openshift/velero/commit/7d073494ed724ac66edf0a8400ff98552b6fa9b2) Perf improvements for existing resource restore
  - [`ee6dc7fb1da1`](https://github.com/openshift/velero/commit/ee6dc7fb1da16c88d9f838814604047a174c10b7) issue #6807: Retry failed create when using generateName
  - [`7c2d05450c95`](https://github.com/openshift/velero/commit/7c2d05450c955258da953ec1bf32a3a1ac234a17) Import auth provider plugins
  - [`ec059b890732`](https://github.com/openshift/velero/commit/ec059b890732f214c7f1c137fd0fc1ce67808879) Add v1.12.1 changelog
  - [`41665c5390a7`](https://github.com/openshift/velero/commit/41665c5390a765f3e0ce3520472a1d7181568954) Make Windows build skip BlockMode code.
  - [`33508f366de2`](https://github.com/openshift/velero/commit/33508f366de22fc47bde2d6920d1bd343494b04d) udmrepo use region specified in BSL when s3URL is empty
  - [`e35fd3019cc6`](https://github.com/openshift/velero/commit/e35fd3019cc64e0be6bacf149213d940529723da) Change v1.12.1 changelog
  - [`ed26d9363631`](https://github.com/openshift/velero/commit/ed26d93636317e39c66a7d35f1d1171e1b251fea) Dockerfile.ubi/travis local files
  - [`42682b27f0ab`](https://github.com/openshift/velero/commit/42682b27f0abd01049458ea8c7fc09ee4459b936) Add BZ + Publish automation to repo (#82)
  - [`fdc947fa038f`](https://github.com/openshift/velero/commit/fdc947fa038f1af21c3b76f08e9fab171dc0ffd5) remove dependabot config from fork
  - [`50bbaa135572`](https://github.com/openshift/velero/commit/50bbaa135572fd8ea6c7ae8f914dfb14d90ca4c6) Create Makefile.prow
  - [`3e3e31e459b2`](https://github.com/openshift/velero/commit/3e3e31e459b220f7c46a9df49921027147aba416) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`7a5d12dd6bf3`](https://github.com/openshift/velero/commit/7a5d12dd6bf36c58d5d5868264460480bd8d386b) build velero-helper binary for datamover pod
  - [`02ab905b8a99`](https://github.com/openshift/velero/commit/02ab905b8a997a172798eed028c37a2a52492064) restore: Use warning when Create IsAlreadyExist and Get error
  - [`1cb342691ccb`](https://github.com/openshift/velero/commit/1cb342691ccb040a67a0ed0dc321147f6d0b768d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`3d51a39caf06`](https://github.com/openshift/velero/commit/3d51a39caf062667c2cf481fca556e7e62c147f7) use ubi9-latest to build
  - [`cc35c1774d87`](https://github.com/openshift/velero/commit/cc35c1774d8766390a3ff5f276fc2363e6fd9e87) OADP-4225: add tzdata to Dockerfile.ubi
  - [`585d620deaaa`](https://github.com/openshift/velero/commit/585d620deaaa5c696d3c0ed25209bf0fe55712f8) fix: CI (#316)
  - [`b88f050fc47a`](https://github.com/openshift/velero/commit/b88f050fc47a223a395f7e979deded1b6d11e297) fix: ARM images (#332)
  - [`78a35c86c179`](https://github.com/openshift/velero/commit/78a35c86c1799c70b65102583b1845890e5f201a) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7ca0c16f9a92`](https://github.com/openshift/velero/commit/7ca0c16f9a92a15e350bf01d84f5410c2d2fcfb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`8f141eddaed0`](https://github.com/openshift/velero/commit/8f141eddaed011edd79b0354a3bea9b28907265d) Downstream only: Rework of Makefile and incusion of lint
  - [`5075b44282db`](https://github.com/openshift/velero/commit/5075b44282dbac61ce2bce6fa4200a2ad036ee22) Downstream only - fix lint error in downtream change (#343)
  - [`bf030a1dd5aa`](https://github.com/openshift/velero/commit/bf030a1dd5aa6db221eb9c4f84d0e600158d28ab) run oadp-operator e2e test from the velero repo (#353)
  - [`95af523b9f73`](https://github.com/openshift/velero/commit/95af523b9f73a61cfc75bba9267df1a9211f4da9) DS Owners
  - [`37b6f06b762c`](https://github.com/openshift/velero/commit/37b6f06b762c32c5ac70600324f0d4c4ee4843ba) updated controller-gen version
  - [`05bc6dc7486f`](https://github.com/openshift/velero/commit/05bc6dc7486fc341824a9b09d78b452ddb3d6532) Include velero-restore-helper binary in velero image (#374)
  - [`5914e2db524a`](https://github.com/openshift/velero/commit/5914e2db524aef5faea3443283abc7e679979f8f) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c104d1608c3f`](https://github.com/openshift/velero/commit/c104d1608c3fbe23e9e90487209f2821734fdedc) UPSTREAM: <drop>: Updating go modules
  - [`b62c786ac8b5`](https://github.com/openshift/velero/commit/b62c786ac8b58014bab2bec26c31923ff2273c02) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`705d3104011e`](https://github.com/openshift/velero/commit/705d3104011e9855e22cee585463708857dd597f) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`f494d8cd3e1a`](https://github.com/openshift/velero/commit/f494d8cd3e1a4adb8baf46b673dd0aa7460314e3) UPSTREAM: <drop>: Updating go modules
  - [`dea7aaaadf73`](https://github.com/openshift/velero/commit/dea7aaaadf73940caa5113f6db1b906e32956a91) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`d1663f79073c`](https://github.com/openshift/velero/commit/d1663f79073c3f3579480044819faefb2fb0da84) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0afaf98f5595`](https://github.com/openshift/velero/commit/0afaf98f5595241ad68799d58bd9adf9e22c5711) add konflux.Dockerfile to oadp-1.6
  - [`fbd2e25b9378`](https://github.com/openshift/velero/commit/fbd2e25b9378c51515db3048d784726ce0408e45) update velero version to 1.18.0
  - [`b9dc9cc56cc5`](https://github.com/openshift/velero/commit/b9dc9cc56cc55db2579ca9d158cbe0c56edfcdff) UPSTREAM: <drop>: Updating go modules
  - [`8a3044439fc2`](https://github.com/openshift/velero/commit/8a3044439fc273b17a8faea33023df8587ae7adc) UPSTREAM: <drop>: Updating go modules
  - [`3d26370cd390`](https://github.com/openshift/velero/commit/3d26370cd39038c2830a64ce91fa0b6639109c48) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`46b55ab108d6`](https://github.com/openshift/velero/commit/46b55ab108d6a44b7f9338168c5c4fda292b2c01) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`0c3617df90c8`](https://github.com/openshift/velero/commit/0c3617df90c8e6bd1516b1ce606c8f61c89017d7) UPSTREAM: <drop>: Updating go modules
  - [`c48b77bb0b4b`](https://github.com/openshift/velero/commit/c48b77bb0b4bad852e0f72567de2ff66c8541704) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`78dd3e9eb64d`](https://github.com/openshift/velero/commit/78dd3e9eb64d7f76f76a84ab6f138a516efd26e7) UPSTREAM: <drop>: Updating go modules
  - [`b2c870fd22a7`](https://github.com/openshift/velero/commit/b2c870fd22a71100ddc1b49f061fcd8d9954f6ac) Fix CSI snapshot rate limiter context deadline errors
  - [`a7387c32ab51`](https://github.com/openshift/velero/commit/a7387c32ab517afd612a8e33a7ddd3ae00759e2e) Fix backup performance regression with includedNamespaces ["*"]
  - [`7682161fb1f2`](https://github.com/openshift/velero/commit/7682161fb1f23d70a33e3af5421c505b8e27ec06) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`f3d5777742fe`](https://github.com/openshift/velero/commit/f3d5777742fe0cc0151760ee78c97dd5d639b94b) UPSTREAM: <drop>: Updating go modules
  - [`cb7590b19965`](https://github.com/openshift/velero/commit/cb7590b19965d32b5931f7f10db06b754cdd384f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`40a24d48cb76`](https://github.com/openshift/velero/commit/40a24d48cb763838df0863147295d5c312f491c6) Fail fast when golangci-lint version extraction returns empty
  - [`b2f6251cebbe`](https://github.com/openshift/velero/commit/b2f6251cebbedeac0054fded5e54b6777922b1c1) Add joeavaikath to OWNERS
  - [`f820d62547fc`](https://github.com/openshift/velero/commit/f820d62547fc09ed19bad1e2cbd51b05102bb915) UPSTREAM: <drop>: Updating go modules
  - [`ffd9cf9a2224`](https://github.com/openshift/velero/commit/ffd9cf9a2224ac5fc81be1a423b86f9850fbd97b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`01560c2e4b57`](https://github.com/openshift/velero/commit/01560c2e4b579e4c71fc6ea4d915757930a8e438) Remove inactive users from OWNERS
  - [`bc1c6306846d`](https://github.com/openshift/velero/commit/bc1c6306846d0875435f30ec1a3eaf1836430122) UPSTREAM: <drop>: Updating go modules
  - [`ba165bc06001`](https://github.com/openshift/velero/commit/ba165bc06001f38aad24909e4a463ce2e113515e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`325e9b026d5d`](https://github.com/openshift/velero/commit/325e9b026d5d5f60157a060a796603e039cf3367) ci: gate changelog check to upstream repo on oadp-1.6
  - [`9a47cb677b1b`](https://github.com/openshift/velero/commit/9a47cb677b1bcf9f2569926cfa81138ae1b5a01a) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`b798fbac9ccc`](https://github.com/openshift/velero/commit/b798fbac9cccdd82c4254343651f4079df8ce7f2) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`e76cd65f3225`](https://github.com/openshift/velero/commit/e76cd65f322528d432475f4b605e7ce2c3a0e566) Add PrasadJoshi12 as approver and reviewer
  - [`fbc0c336a657`](https://github.com/openshift/velero/commit/fbc0c336a6577fe3207f2f3f981dd122ce8245af) UPSTREAM: <drop>: Updating go modules
  - [`e3e1ec2dc05d`](https://github.com/openshift/velero/commit/e3e1ec2dc05d91c18d55eddafcf59c775e2321b0) Merge pull request #576 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8aeb03f8fec6`](https://github.com/openshift/velero/commit/8aeb03f8fec6ba391908fa0580b3b54e4e458849) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`e12476d802d9`](https://github.com/openshift/velero/commit/e12476d802d95b3395b4a8d793b9ef832324e357) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`11fe4c58a7c0`](https://github.com/openshift/velero/commit/11fe4c58a7c0124f1f3dbd7241b375b93c4e69e7) Merge pull request #579 from redhat-chai-bot/cherry-pick/10141-oadp-1.6
  - [`a57777849dae`](https://github.com/openshift/velero/commit/a57777849dae023fbbce7dbf0651171bacf4e527) Fix 1 CVEs
  - [`dcb44760285c`](https://github.com/openshift/velero/commit/dcb44760285cbd2bd15fa3991638294830ab7cbb) Merge pull request #580 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20260922-1
  - [`56268b748701`](https://github.com/openshift/velero/commit/56268b748701ec0cee78e6d6bbd88b47ff3f8355) UPSTREAM: <drop>: Updating go modules
  - [`81a29f44b813`](https://github.com/openshift/velero/commit/81a29f44b813af9455990f75f55e855689370b4a) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8c922796cf86b5f20976f559d59a9) Merge pull request #581 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `9d3c597548ee` → `c880aae06643`
  - [`0b52052c9c27`](https://github.com/migtools/kopia/commit/0b52052c9c27065e99a959daf26d6dab7d30a6c4) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`7a0e17b596c9`](https://github.com/migtools/kopia/commit/7a0e17b596c9a3b6785bc1666bfe4633bf1d124e) OADP-7565: bump Go toolchain to 1.25.8 and update dependencies
  - [`edde1044496e`](https://github.com/migtools/kopia/commit/edde1044496e65835f7e367e1c48f6db30bffa6a) Merge pull request #3 from migtools/oadp-1.6-go1.25.8
  - [`56c524bacd68`](https://github.com/migtools/kopia/commit/56c524bacd68759d4a5440fc808b830e294c0ec3) merge upstream/oadp-1.6 into oadp-1.6
  - [`257913d5f79f`](https://github.com/migtools/kopia/commit/257913d5f79f53c670f460b6e6da27c57f1767a4) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`53dd6c419909`](https://github.com/migtools/kopia/commit/53dd6c419909e71187be7508a16ebc271f117cd0) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`25d151a5ad0c`](https://github.com/migtools/kopia/commit/25d151a5ad0cf68293496393d6121bb52cdf4c98) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`272fa6c33339`](https://github.com/migtools/kopia/commit/272fa6c33339ba7abf856a219dee79787c90e0cc) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`b7fc93934631`](https://github.com/migtools/kopia/commit/b7fc9393463141be0b74cf2cba19557c73dee899) UPSTREAM: <carry>: Disable dependency-review workflow
  - [`5641521e7554`](https://github.com/migtools/kopia/commit/5641521e75543c6d93fd1eb78dbb82e06de1afc3) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`f336e8c3cdde`](https://github.com/migtools/kopia/commit/f336e8c3cdded7d3a964eb33e5e09bf21ae771dc) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`1eb4d6aad021`](https://github.com/migtools/kopia/commit/1eb4d6aad0211d895195dc793ca06a8b0d3bc8f9) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`79c650487805`](https://github.com/migtools/kopia/commit/79c650487805b7907621a68b00a81a44d4eaaed2) Merge pull request #7 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`0529f4d829e5`](https://github.com/migtools/kopia/commit/0529f4d829e552b15cdcef73709bec59c3d510fb) add konflux docker file
  - [`d08d9011ab0c`](https://github.com/migtools/kopia/commit/d08d9011ab0c7f763f12f0112f0cea260ca1defa) Merge pull request #8 from weshayutin/konflux
  - [`79026c048f41`](https://github.com/migtools/kopia/commit/79026c048f4153054d6c85ea1fea6344e08e6be5) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`dfff95d85f9e`](https://github.com/migtools/kopia/commit/dfff95d85f9e19f7705f69340ef1a7e8074ec4a0) Upstream: <carry>: Use clean binary names in download server
  - [`2e113bcad6ef`](https://github.com/migtools/kopia/commit/2e113bcad6ef7b8de405159d404c7a4a490cdbc8) UPSTREAM: <carry>: Add OWNERS file
  - [`58a3c8aaa5cf`](https://github.com/migtools/kopia/commit/58a3c8aaa5cfe1af773820957330cda57756ddc0) Merge pull request #12 from migtools/add-owners-oadp-1.6
  - [`4412e641228b`](https://github.com/migtools/kopia/commit/4412e641228bee7b1f4e1a17bc4858871238692a) UPSTREAM: <carry>: Disable remaining irrelevant GitHub Actions workflows
  - [`5a317de5822d`](https://github.com/migtools/kopia/commit/5a317de5822df5736e38508d8229483be9d90301) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`a5fd20a40456`](https://github.com/migtools/kopia/commit/a5fd20a404560d3f8d687b8c1b7fe211cb2549b5) Merge pull request #15 from mpryc/disable-remaining-ci-vmdp-1.6
  - [`ceed983fc65f`](https://github.com/migtools/kopia/commit/ceed983fc65f1d5c2345ad9d9e95fd315799d767) Merge pull request #10 from migtools/cherry-pick-clean-names-oadp-1.6
  - [`490d780ab8ac`](https://github.com/migtools/kopia/commit/490d780ab8ac5616154a63e7c6e022cb8177eb6f) merge upstream/oadp-1.6 into oadp-1.6
  - [`d2eef20cafb1`](https://github.com/migtools/kopia/commit/d2eef20cafb110e29edd21fd354918b7a5bf8fe5) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`552daf433c97`](https://github.com/migtools/kopia/commit/552daf433c970efa53ae981fad34eb701c3b60e5) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`a435199f998b`](https://github.com/migtools/kopia/commit/a435199f998bc8913ec32cb9f36e6022e3827075) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`7baad183286f`](https://github.com/migtools/kopia/commit/7baad183286f74a44cda65ded04e92bef0abdc2c) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`e70c512295ad`](https://github.com/migtools/kopia/commit/e70c512295ad6e37b53f2633073b3c1c4fafa31b) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`c5e57c931256`](https://github.com/migtools/kopia/commit/c5e57c9312565644fe06767f3c3d2e6ebb8547dd) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`8720ddca7ff5`](https://github.com/migtools/kopia/commit/8720ddca7ff588897727ce954abf913c254cd96e) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`54f7c3b375d5`](https://github.com/migtools/kopia/commit/54f7c3b375d5f8820aa3de23e81eb46295d0a17e) add konflux docker file
  - [`7a33bd386c72`](https://github.com/migtools/kopia/commit/7a33bd386c72a8149913ac135f0b57f75a92e743) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`dab7f838ce7f`](https://github.com/migtools/kopia/commit/dab7f838ce7f77a222648fa38664831bf3c15e30) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`31471143676a`](https://github.com/migtools/kopia/commit/31471143676a868105ceada43381373f177a0302) Upstream: <carry>: Use clean binary names in download server
  - [`c992956ae9ef`](https://github.com/migtools/kopia/commit/c992956ae9efc25c5f072d0f39eef04d3f483bcc) Merge pull request #18 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`fca9f884d500`](https://github.com/migtools/kopia/commit/fca9f884d5007544454a155acd8032e962eac602) fips enabled on all things
  - [`38b179810294`](https://github.com/migtools/kopia/commit/38b179810294dbc3d150d951e40ffedcb1a67ae0) Merge pull request #25 from weshayutin/ffff
  - [`18e1c3daa670`](https://github.com/migtools/kopia/commit/18e1c3daa6703e2cc040140c584996c6784b3352) Remove execute bit from archived binaries in konflux build
  - [`2be74f7cc560`](https://github.com/migtools/kopia/commit/2be74f7cc560a0842597cfa10d4c0b306b356864) Merge pull request #27 from mpryc/oadp-1.6-fips
  - [`e4dfd9e5e21c`](https://github.com/migtools/kopia/commit/e4dfd9e5e21cb34e4f9745e2af10f2cfab130908) merge upstream/oadp-1.6 into oadp-1.6
  - [`08dba39fce74`](https://github.com/migtools/kopia/commit/08dba39fce749fa8504045809cc3f6470422d7c4) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`d2f99f929fb2`](https://github.com/migtools/kopia/commit/d2f99f929fb25eb972749c25060bc1ce61dfb292) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`6ce2d7cd53c4`](https://github.com/migtools/kopia/commit/6ce2d7cd53c4921ef143a1cf0e8ee210596c6be7) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`b6785c558688`](https://github.com/migtools/kopia/commit/b6785c55868812f6b7e528872be7fe840540cc28) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`e438540a9f46`](https://github.com/migtools/kopia/commit/e438540a9f46072e03317f9b6c6950cd1c3f4636) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`505056d91494`](https://github.com/migtools/kopia/commit/505056d914940f6d1bc473ea11b6ba7da86a1980) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`06a2ea1a6f27`](https://github.com/migtools/kopia/commit/06a2ea1a6f279f30025c401a4ff9c49b57cccfa0) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`becb7a66ea40`](https://github.com/migtools/kopia/commit/becb7a66ea402c2a0f331e0e0c607d64d5395961) add konflux docker file
  - [`fc75e2f69e64`](https://github.com/migtools/kopia/commit/fc75e2f69e644a3e1e2b4939652f77829b87e615) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`a034109eb0fb`](https://github.com/migtools/kopia/commit/a034109eb0fb2c932e9e7a134d22e8fb5bebdee6) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`773f707f4eab`](https://github.com/migtools/kopia/commit/773f707f4eabf255619e5cee0c64b9240685290a) Upstream: <carry>: Use clean binary names in download server
  - [`4c6522b45bf3`](https://github.com/migtools/kopia/commit/4c6522b45bf36f1f45f84993d8f03e6b7499150a) fips enabled on all things
  - [`99f22d4e02d2`](https://github.com/migtools/kopia/commit/99f22d4e02d206495410ac904294d7365e092df5) Remove execute bit from archived binaries in konflux build
  - [`42abf9cbd875`](https://github.com/migtools/kopia/commit/42abf9cbd8751fe018cbb16c0ab5ce683e2a21d0) fix: bump google.golang.org/grpc to v1.79.3 to address CVE-2026-33186
  - [`20887ef2c4a6`](https://github.com/migtools/kopia/commit/20887ef2c4a633ac336723cf10639dbbf48f0fe9) Merge pull request #30 from weshayutin/cve-grpc-oadp-1.6
  - [`7eeea9a99aac`](https://github.com/migtools/kopia/commit/7eeea9a99aace55144659c812849d7f9ed0b2418) Merge pull request #23 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`06ae59631ff4`](https://github.com/migtools/kopia/commit/06ae59631ff45992ee58abf379161ca12e118856) merge upstream/oadp-1.6 into oadp-1.6
  - [`3c87b3a4c261`](https://github.com/migtools/kopia/commit/3c87b3a4c2614a2fcaf745c1f37f161839ee0ca3) UPSTREAM: <carry>: Introduce oadp-vmdp CLI (OADP VM Data Protection)
  - [`20584c2a0a5a`](https://github.com/migtools/kopia/commit/20584c2a0a5a39a0e300c42ad1e6e816468a7a0e) UPSTREAM: <carry>: Add download server for oadp-vmdp binary distribution
  - [`4a063684d272`](https://github.com/migtools/kopia/commit/4a063684d27220e6e542fc111652b4d6bb9a6efb) UPSTREAM: <carry>: Rename KOPIA_* env vars to OADP_* in upstream-refactored files
  - [`ad93361c76bc`](https://github.com/migtools/kopia/commit/ad93361c76bc581ba92f710132883efe718fd3e9) UPSTREAM: <carry>: Disable upstream kopia CI workflows, fix lint issues
  - [`a8cd663424c9`](https://github.com/migtools/kopia/commit/a8cd663424c9de03c1faa2f02d92ea32f79c4b84) UPSTREAM: <carry>: Bump Containerfile Go base image to 1.25
  - [`946d59e70271`](https://github.com/migtools/kopia/commit/946d59e70271498fcc66df4efb89d3bf54290d2a) UPSTREAM: <carry>: Bump govulncheck Go version to 1.25.8 in lint workflow
  - [`c4113f991c42`](https://github.com/migtools/kopia/commit/c4113f991c42026b6d4ae7c0da23e638579be217) UPSTREAM: <carry>: Bump otel SDK to v1.42.0, fix CI setup for oadp-vmdp
  - [`7c7b18f9e73f`](https://github.com/migtools/kopia/commit/7c7b18f9e73f00dda13123cc48ba816e5eeffbad) add konflux docker file
  - [`835c645b8dc4`](https://github.com/migtools/kopia/commit/835c645b8dc4423d13ee2d4bf30f3f80df412e06) UPSTREAM: <carry>: Rename konflux.Containerfile.download to konflux.Dockerfile
  - [`9a8ae72ed96a`](https://github.com/migtools/kopia/commit/9a8ae72ed96a322c63564f2e7474a087893a8b5f) UPSTREAM: <carry>: Remove govulncheck from lint workflow
  - [`dab47eb92c1a`](https://github.com/migtools/kopia/commit/dab47eb92c1aeeebf19946186a8098d8792e76df) Upstream: <carry>: Use clean binary names in download server
  - [`bb84b6a0ca64`](https://github.com/migtools/kopia/commit/bb84b6a0ca64174d921774917065d178a7dd768c) fips enabled on all things
  - [`7787965b4386`](https://github.com/migtools/kopia/commit/7787965b43861da6b3e5cd50cba726d22cb8f907) Remove execute bit from archived binaries in konflux build
  - [`cd61279443b6`](https://github.com/migtools/kopia/commit/cd61279443b67b4d728ec802f4180b69754974b4) fix: bump google.golang.org/grpc to v1.79.3 to address CVE-2026-33186
  - [`2a001c281690`](https://github.com/migtools/kopia/commit/2a001c2816900727f40bb9c51f6e34f2880a290b) UPSTREAM: <drop>: Updating go modules
  - [`540eda1b8c3e`](https://github.com/migtools/kopia/commit/540eda1b8c3e673f25bddd05c013fbf757aa38a3) Merge pull request #31 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`ceef9496b08b`](https://github.com/migtools/kopia/commit/ceef9496b08b38f99eddc33c24585c6402627a3b) UPSTREAM: <drop>: sync go.mod from kopia source
  - [`90438f1ac90d`](https://github.com/migtools/kopia/commit/90438f1ac90d3db7e0b816796ce0c30740a1d305) UPSTREAM: <drop>: Updating go modules
  - [`43fb8def69f2`](https://github.com/migtools/kopia/commit/43fb8def69f214584369ba4881702ab65fa975ce) Merge pull request #32 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`529c6ec169c4`](https://github.com/migtools/kopia/commit/529c6ec169c4e03304e8d7ecc7fce85012aa2a2a) Remove inactive users from OWNERS
  - [`a935ed377375`](https://github.com/migtools/kopia/commit/a935ed377375d2c620feb3f75c1a9876b573bbbe) Merge pull request #35 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
  - [`fbdaf2f0612b`](https://github.com/migtools/kopia/commit/fbdaf2f0612b41de73fc62221bb80030291d91b8) Add PrasadJoshi12 as approver and reviewer
  - [`af55d47dc447`](https://github.com/migtools/kopia/commit/af55d47dc447b1804b5f1edb14bffc8566c44ccb) Merge pull request #37 from redhat-chai-bot/add-PrasadJoshi12-owners-1.6
  - [`9577d36ba941`](https://github.com/migtools/kopia/commit/9577d36ba941ec576094d1053f36fcde8aca080b) Fix 8 CVEs
  - [`000c18e72663`](https://github.com/migtools/kopia/commit/000c18e726633d5d03ada2b06c261bfa031beb1a) Merge branch 'oadp-1.6' into cve-fix/oadp-1.6/20260921-1
  - [`6d408294ac24`](https://github.com/migtools/kopia/commit/6d408294ac24da5d27969ebf924797e761a98924) fix(gcs): use service-account credential options
  - [`92190464e624`](https://github.com/migtools/kopia/commit/92190464e62497fa5f12080f799f5edc0f545a1f) fix(gcs): use service-account credential options
  - [`3777fbf924af`](https://github.com/migtools/kopia/commit/3777fbf924af8a8b424a5c0ad99d0f27fc30a17a) Merge pull request #54 from Joeavaikath/fix/gcs-credential-lint
  - [`d4a6eeeffaf8`](https://github.com/migtools/kopia/commit/d4a6eeeffaf890350fdf6747c9cc5cf32f6e2c08) Merge pull request #39 from Joeavaikath/fix/oadp-vmdp-gcs-credential-lint
  - [`8b562ac7aa86`](https://github.com/migtools/kopia/commit/8b562ac7aa86e4f879d5be47d020f575eb3ccdd3) Merge branch 'oadp-1.6' into cve-fix/oadp-1.6/20260921-1
  - [`dfe4309f99c2`](https://github.com/migtools/kopia/commit/dfe4309f99c24ec8fefd431035d4871a00557d66) Merge branch 'oadp-1.6' into cve-fix/oadp-1.6/20260921-1
  - [`c880aae06643`](https://github.com/migtools/kopia/commit/c880aae06643df934594bc0e8025b05193bbf225) Merge pull request #53 from oadp-rebasebot/cve-fix/oadp-1.6/20260921-1

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `6c5691d303b6` → `6a1a241c63a2`
  - [`a41c0207c18b`](https://github.com/migtools/kubevirt-datamover-controller/commit/a41c0207c18bec1a6d783293e9abcce62bcf23fb) UPSTREAM: <drop>: Updating go modules
  - [`6a1a241c63a2`](https://github.com/migtools/kubevirt-datamover-controller/commit/6a1a241c63a240c5c6ed1b976bb05fa90a5ca370) Merge pull request #240 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `e81ee90062e6` → `4365110ccbf8`
  - [`ecac71ac65bb`](https://github.com/openshift/velero/commit/ecac71ac65bb97139ec0d894d87bd8458e38cf85) Enforce resource filters on cluster-wide items (#10455)
  - [`ef95718d266c`](https://github.com/openshift/velero/commit/ef95718d266c0408750b7ea1982126d63ab90380) Add operation context to user-facing error messages
  - [`80a7b41f7b97`](https://github.com/openshift/velero/commit/80a7b41f7b9703029a3a8e9a847f9e7cda6a20a2) Merge pull request #10473 from adam-jian-zhang/fix-wildcard-ns-filters-for-1.18
  - [`d7025edf8325`](https://github.com/openshift/velero/commit/d7025edf83258e649fd3154d3b27769db76c25ce) Merge branch 'release-1.18' into backport-10464-to-release-1.18
  - [`0fe080edc67a`](https://github.com/openshift/velero/commit/0fe080edc67a0c902abbbe17ca9b454042864a44) Merge pull request #10474 from chlins/backport-10464-to-release-1.18
  - [`31acdc02d83f`](https://github.com/openshift/velero/commit/31acdc02d83fe26d0e0bc47baf422c875d887e77) Bump Golang and dependencies versions. (#10489)
  - [`1433dc2717bb`](https://github.com/openshift/velero/commit/1433dc2717bb87580366d3792af862ba083e3b3e) update 1.18.3 changelog
  - [`cd3fd10b093d`](https://github.com/openshift/velero/commit/cd3fd10b093dad32ee284e27fcba4e9073c9c94b) Merge pull request #10498 from Lyndon-Li/release-1.18
  - [`3301897ce4d9`](https://github.com/openshift/velero/commit/3301897ce4d9417a773ef75d566b62092a3b605e) merge upstream/v1.18.3 into oadp-1.6
  - [`1f9c742ffba1`](https://github.com/openshift/velero/commit/1f9c742ffba1aed6dc42cd1fdf33dd4343029c79) skip subresource in resource discovery (#6688)
  - [`ff875ea6bf35`](https://github.com/openshift/velero/commit/ff875ea6bf35004e06f382144ba1d9f41042689b) fix issue 6753
  - [`d238714047dc`](https://github.com/openshift/velero/commit/d238714047dc299d4cafde03033d2a167dead091) Update restore controller logic for restore deletion (#6761)
  - [`fdc2a34256c7`](https://github.com/openshift/velero/commit/fdc2a34256c7c3d4b71f728e29e3339e5c32365a) Fix #6752: add namespace exclude check.
  - [`029092569b4e`](https://github.com/openshift/velero/commit/029092569b4ea869c58af0b99b7d69c319403563) add csi snapshot data movement doc
  - [`1d1ec766cbef`](https://github.com/openshift/velero/commit/1d1ec766cbef52b931bb673277bca50fb92681dc) Modify changelogs for v1.12
  - [`28912e65a631`](https://github.com/openshift/velero/commit/28912e65a631f26c17078a6976471448028da3a3) issue 6786:always delete VSC regardless of the deletion policy
  - [`f01c41afb6ac`](https://github.com/openshift/velero/commit/f01c41afb6acc1556f87b753a6803d2e20bbcab5) issue: move plugin depdending podvolume functions to util pkg
  - [`011819d35e82`](https://github.com/openshift/velero/commit/011819d35e82bb95cebf3d38f711397098b1ee5f) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`7653e7998b1f`](https://github.com/openshift/velero/commit/7653e7998b1fbe07e83fdacb77e51f1857677f30) changelog
  - [`eb50831cce78`](https://github.com/openshift/velero/commit/eb50831cce78a8af5f1de449902f1f322c3c622a) Add support for block volumes (#6680) (#6897)
  - [`76d1f1c0d1b4`](https://github.com/openshift/velero/commit/76d1f1c0d1b4e16ca6bdd03b64de177c39365bdf) Replace the base image with paketobuildpacks image
  - [`fa1ac69b612c`](https://github.com/openshift/velero/commit/fa1ac69b612c66cc0d03f6bfc4244715634a9086) issue 6734: spread backup pod evenly
  - [`71e9c63a23ea`](https://github.com/openshift/velero/commit/71e9c63a23ea402ebe8030ccc215db8398260a8f) Add doc links for new features to release note
  - [`b5e23f756013`](https://github.com/openshift/velero/commit/b5e23f7560130466a0a3d02d3885cc5e733001e3) fix issue 6647
  - [`7d073494ed72`](https://github.com/openshift/velero/commit/7d073494ed724ac66edf0a8400ff98552b6fa9b2) Perf improvements for existing resource restore
  - [`ee6dc7fb1da1`](https://github.com/openshift/velero/commit/ee6dc7fb1da16c88d9f838814604047a174c10b7) issue #6807: Retry failed create when using generateName
  - [`7c2d05450c95`](https://github.com/openshift/velero/commit/7c2d05450c955258da953ec1bf32a3a1ac234a17) Import auth provider plugins
  - [`ec059b890732`](https://github.com/openshift/velero/commit/ec059b890732f214c7f1c137fd0fc1ce67808879) Add v1.12.1 changelog
  - [`41665c5390a7`](https://github.com/openshift/velero/commit/41665c5390a765f3e0ce3520472a1d7181568954) Make Windows build skip BlockMode code.
  - [`33508f366de2`](https://github.com/openshift/velero/commit/33508f366de22fc47bde2d6920d1bd343494b04d) udmrepo use region specified in BSL when s3URL is empty
  - [`e35fd3019cc6`](https://github.com/openshift/velero/commit/e35fd3019cc64e0be6bacf149213d940529723da) Change v1.12.1 changelog
  - [`ed26d9363631`](https://github.com/openshift/velero/commit/ed26d93636317e39c66a7d35f1d1171e1b251fea) Dockerfile.ubi/travis local files
  - [`42682b27f0ab`](https://github.com/openshift/velero/commit/42682b27f0abd01049458ea8c7fc09ee4459b936) Add BZ + Publish automation to repo (#82)
  - [`fdc947fa038f`](https://github.com/openshift/velero/commit/fdc947fa038f1af21c3b76f08e9fab171dc0ffd5) remove dependabot config from fork
  - [`50bbaa135572`](https://github.com/openshift/velero/commit/50bbaa135572fd8ea6c7ae8f914dfb14d90ca4c6) Create Makefile.prow
  - [`3e3e31e459b2`](https://github.com/openshift/velero/commit/3e3e31e459b220f7c46a9df49921027147aba416) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`7a5d12dd6bf3`](https://github.com/openshift/velero/commit/7a5d12dd6bf36c58d5d5868264460480bd8d386b) build velero-helper binary for datamover pod
  - [`02ab905b8a99`](https://github.com/openshift/velero/commit/02ab905b8a997a172798eed028c37a2a52492064) restore: Use warning when Create IsAlreadyExist and Get error
  - [`1cb342691ccb`](https://github.com/openshift/velero/commit/1cb342691ccb040a67a0ed0dc321147f6d0b768d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`3d51a39caf06`](https://github.com/openshift/velero/commit/3d51a39caf062667c2cf481fca556e7e62c147f7) use ubi9-latest to build
  - [`cc35c1774d87`](https://github.com/openshift/velero/commit/cc35c1774d8766390a3ff5f276fc2363e6fd9e87) OADP-4225: add tzdata to Dockerfile.ubi
  - [`585d620deaaa`](https://github.com/openshift/velero/commit/585d620deaaa5c696d3c0ed25209bf0fe55712f8) fix: CI (#316)
  - [`b88f050fc47a`](https://github.com/openshift/velero/commit/b88f050fc47a223a395f7e979deded1b6d11e297) fix: ARM images (#332)
  - [`78a35c86c179`](https://github.com/openshift/velero/commit/78a35c86c1799c70b65102583b1845890e5f201a) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7ca0c16f9a92`](https://github.com/openshift/velero/commit/7ca0c16f9a92a15e350bf01d84f5410c2d2fcfb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`8f141eddaed0`](https://github.com/openshift/velero/commit/8f141eddaed011edd79b0354a3bea9b28907265d) Downstream only: Rework of Makefile and incusion of lint
  - [`5075b44282db`](https://github.com/openshift/velero/commit/5075b44282dbac61ce2bce6fa4200a2ad036ee22) Downstream only - fix lint error in downtream change (#343)
  - [`bf030a1dd5aa`](https://github.com/openshift/velero/commit/bf030a1dd5aa6db221eb9c4f84d0e600158d28ab) run oadp-operator e2e test from the velero repo (#353)
  - [`95af523b9f73`](https://github.com/openshift/velero/commit/95af523b9f73a61cfc75bba9267df1a9211f4da9) DS Owners
  - [`37b6f06b762c`](https://github.com/openshift/velero/commit/37b6f06b762c32c5ac70600324f0d4c4ee4843ba) updated controller-gen version
  - [`05bc6dc7486f`](https://github.com/openshift/velero/commit/05bc6dc7486fc341824a9b09d78b452ddb3d6532) Include velero-restore-helper binary in velero image (#374)
  - [`5914e2db524a`](https://github.com/openshift/velero/commit/5914e2db524aef5faea3443283abc7e679979f8f) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c104d1608c3f`](https://github.com/openshift/velero/commit/c104d1608c3fbe23e9e90487209f2821734fdedc) UPSTREAM: <drop>: Updating go modules
  - [`b62c786ac8b5`](https://github.com/openshift/velero/commit/b62c786ac8b58014bab2bec26c31923ff2273c02) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`705d3104011e`](https://github.com/openshift/velero/commit/705d3104011e9855e22cee585463708857dd597f) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`f494d8cd3e1a`](https://github.com/openshift/velero/commit/f494d8cd3e1a4adb8baf46b673dd0aa7460314e3) UPSTREAM: <drop>: Updating go modules
  - [`dea7aaaadf73`](https://github.com/openshift/velero/commit/dea7aaaadf73940caa5113f6db1b906e32956a91) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`d1663f79073c`](https://github.com/openshift/velero/commit/d1663f79073c3f3579480044819faefb2fb0da84) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0afaf98f5595`](https://github.com/openshift/velero/commit/0afaf98f5595241ad68799d58bd9adf9e22c5711) add konflux.Dockerfile to oadp-1.6
  - [`fbd2e25b9378`](https://github.com/openshift/velero/commit/fbd2e25b9378c51515db3048d784726ce0408e45) update velero version to 1.18.0
  - [`b9dc9cc56cc5`](https://github.com/openshift/velero/commit/b9dc9cc56cc55db2579ca9d158cbe0c56edfcdff) UPSTREAM: <drop>: Updating go modules
  - [`8a3044439fc2`](https://github.com/openshift/velero/commit/8a3044439fc273b17a8faea33023df8587ae7adc) UPSTREAM: <drop>: Updating go modules
  - [`3d26370cd390`](https://github.com/openshift/velero/commit/3d26370cd39038c2830a64ce91fa0b6639109c48) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`46b55ab108d6`](https://github.com/openshift/velero/commit/46b55ab108d6a44b7f9338168c5c4fda292b2c01) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`0c3617df90c8`](https://github.com/openshift/velero/commit/0c3617df90c8e6bd1516b1ce606c8f61c89017d7) UPSTREAM: <drop>: Updating go modules
  - [`c48b77bb0b4b`](https://github.com/openshift/velero/commit/c48b77bb0b4bad852e0f72567de2ff66c8541704) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`78dd3e9eb64d`](https://github.com/openshift/velero/commit/78dd3e9eb64d7f76f76a84ab6f138a516efd26e7) UPSTREAM: <drop>: Updating go modules
  - [`b2c870fd22a7`](https://github.com/openshift/velero/commit/b2c870fd22a71100ddc1b49f061fcd8d9954f6ac) Fix CSI snapshot rate limiter context deadline errors
  - [`a7387c32ab51`](https://github.com/openshift/velero/commit/a7387c32ab517afd612a8e33a7ddd3ae00759e2e) Fix backup performance regression with includedNamespaces ["*"]
  - [`7682161fb1f2`](https://github.com/openshift/velero/commit/7682161fb1f23d70a33e3af5421c505b8e27ec06) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`f3d5777742fe`](https://github.com/openshift/velero/commit/f3d5777742fe0cc0151760ee78c97dd5d639b94b) UPSTREAM: <drop>: Updating go modules
  - [`cb7590b19965`](https://github.com/openshift/velero/commit/cb7590b19965d32b5931f7f10db06b754cdd384f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`40a24d48cb76`](https://github.com/openshift/velero/commit/40a24d48cb763838df0863147295d5c312f491c6) Fail fast when golangci-lint version extraction returns empty
  - [`b2f6251cebbe`](https://github.com/openshift/velero/commit/b2f6251cebbedeac0054fded5e54b6777922b1c1) Add joeavaikath to OWNERS
  - [`f820d62547fc`](https://github.com/openshift/velero/commit/f820d62547fc09ed19bad1e2cbd51b05102bb915) UPSTREAM: <drop>: Updating go modules
  - [`ffd9cf9a2224`](https://github.com/openshift/velero/commit/ffd9cf9a2224ac5fc81be1a423b86f9850fbd97b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`01560c2e4b57`](https://github.com/openshift/velero/commit/01560c2e4b579e4c71fc6ea4d915757930a8e438) Remove inactive users from OWNERS
  - [`bc1c6306846d`](https://github.com/openshift/velero/commit/bc1c6306846d0875435f30ec1a3eaf1836430122) UPSTREAM: <drop>: Updating go modules
  - [`ba165bc06001`](https://github.com/openshift/velero/commit/ba165bc06001f38aad24909e4a463ce2e113515e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`325e9b026d5d`](https://github.com/openshift/velero/commit/325e9b026d5d5f60157a060a796603e039cf3367) ci: gate changelog check to upstream repo on oadp-1.6
  - [`9a47cb677b1b`](https://github.com/openshift/velero/commit/9a47cb677b1bcf9f2569926cfa81138ae1b5a01a) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`b798fbac9ccc`](https://github.com/openshift/velero/commit/b798fbac9cccdd82c4254343651f4079df8ce7f2) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`e76cd65f3225`](https://github.com/openshift/velero/commit/e76cd65f322528d432475f4b605e7ce2c3a0e566) Add PrasadJoshi12 as approver and reviewer
  - [`fbc0c336a657`](https://github.com/openshift/velero/commit/fbc0c336a6577fe3207f2f3f981dd122ce8245af) UPSTREAM: <drop>: Updating go modules
  - [`e3e1ec2dc05d`](https://github.com/openshift/velero/commit/e3e1ec2dc05d91c18d55eddafcf59c775e2321b0) Merge pull request #576 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8aeb03f8fec6`](https://github.com/openshift/velero/commit/8aeb03f8fec6ba391908fa0580b3b54e4e458849) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`e12476d802d9`](https://github.com/openshift/velero/commit/e12476d802d95b3395b4a8d793b9ef832324e357) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`11fe4c58a7c0`](https://github.com/openshift/velero/commit/11fe4c58a7c0124f1f3dbd7241b375b93c4e69e7) Merge pull request #579 from redhat-chai-bot/cherry-pick/10141-oadp-1.6
  - [`a57777849dae`](https://github.com/openshift/velero/commit/a57777849dae023fbbce7dbf0651171bacf4e527) Fix 1 CVEs
  - [`dcb44760285c`](https://github.com/openshift/velero/commit/dcb44760285cbd2bd15fa3991638294830ab7cbb) Merge pull request #580 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20260922-1
  - [`56268b748701`](https://github.com/openshift/velero/commit/56268b748701ec0cee78e6d6bbd88b47ff3f8355) UPSTREAM: <drop>: Updating go modules
  - [`81a29f44b813`](https://github.com/openshift/velero/commit/81a29f44b813af9455990f75f55e855689370b4a) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8c922796cf86b5f20976f559d59a9) Merge pull request #581 from oadp-rebasebot/rebase-bot-oadp-1.6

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
