# OADP Rebase Status: oadp-1.6

_Generated 2026-08-07 19:35 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**18/18 repos ready (100%)** | 24 warnings

### :construction: Velero Tag Alignment

0/4 repos at or after `v1.18.2-rc.2` (`c253c7fe37d7`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :warning: err |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :warning: err |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :warning: err |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :warning: err |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ⚠️ err | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.17](https://github.com/filebrowser/filebrowser/tree/v2.63.17) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-vmfr-access-filebrowser.yml) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ⚠️ err | ✅ | [2026-08-07](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-vmdp.yml) |

**kopia**
- :warning: fetch upstream go.mod: GitHub API /repos/project-velero/kopia/contents/go.mod?ref=v0.22.3-velero-patch returned 403

**filebrowser**
- :warning: API error loading .gitmodules: GitHub API /repos/migtools/filebrowser/contents/.gitmodules?ref=oadp-1.6 returned 403
- :warning: fetch upstream go.mod: GitHub API /repos/filebrowser/filebrowser/contents/go.mod?ref=v2.63.17 returned 403

**oadp-vmdp**
- :warning: API error loading .gitmodules: GitHub API /repos/migtools/oadp-vmdp/contents/.gitmodules?ref=oadp-1.6 returned 403

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | [#551](https://github.com/openshift/velero/pull/551) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-velero.yml) |

**velero**
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/velero/contents/.gitmodules?ref=oadp-1.6 returned 403
- :warning: fetch upstream go.mod: GitHub API /repos/velero-io/velero/contents/go.mod?ref=v1.18.2-rc.2 returned 403

## :white_check_mark: Wave 3 — Plugins and Operator (7/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-kubevirt-velero-plugin.yml) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-hypershift-velero-plugin.yml) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-operator.yml) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-velero-plugin-for-aws.yml) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-velero-plugin-for-legacy-aws.yml) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | ⚠️ 0/1 | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-velero-plugin-for-microsoft-azure.yml) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-velero-plugin-for-gcp.yml) |

**kubevirt-velero-plugin**
- :warning: API error loading .gitmodules: GitHub API /repos/migtools/kubevirt-velero-plugin/contents/.gitmodules?ref=oadp-1.6 returned 403
- :warning: fetch upstream go.mod: GitHub API /repos/kubevirt/kubevirt-velero-plugin/contents/go.mod?ref=v0.9.0 returned 403

**hypershift-oadp-plugin**
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/hypershift-oadp-plugin/contents/.gitmodules?ref=oadp-1.6 returned 403

**oadp-operator**
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/oadp-operator/contents/.gitmodules?ref=oadp-1.6 returned 403

**velero-plugin-for-aws**
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/velero-plugin-for-aws/contents/.gitmodules?ref=oadp-1.6 returned 403
- :warning: fetch upstream go.mod: GitHub API /repos/velero-io/velero-plugin-for-aws/contents/go.mod?ref=v1.14.1 returned 403

**velero-plugin-for-legacy-aws**
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/velero-plugin-for-legacy-aws/contents/.gitmodules?ref=oadp-1.6 returned 403

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → ``
- :warning: could not resolve 1 internal dep(s)
- :warning: fetch upstream go.mod: GitHub API /repos/velero-io/velero-plugin-for-microsoft-azure/contents/go.mod?ref=v1.14.1 returned 403

**velero-plugin-for-gcp**
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/velero-plugin-for-gcp/contents/.gitmodules?ref=oadp-1.6 returned 403
- :warning: fetch upstream go.mod: GitHub API /repos/velero-io/velero-plugin-for-gcp/contents/go.mod?ref=v1.14.1 returned 403

## :white_check_mark: Wave 4 — Downstream Controllers (4/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | ⚠️ 0/2 | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-non-admin.yml) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | ⚠️ 0/1 | — | [2026-08-07](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-velero-plugin.yml) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-kubevirt-datamover-controller.yml) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [3 cfgs](https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.6/images) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → ``
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → ``
- :warning: could not resolve 2 internal dep(s)

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → ``
- :warning: could not resolve 1 internal dep(s)

**kubevirt-datamover-controller**
- :warning: API error loading .gitmodules: GitHub API /repos/migtools/kubevirt-datamover-controller/contents/.gitmodules?ref=oadp-1.6 returned 403

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-08-07)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-08-07)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-08-07)
- :warning: API error loading .gitmodules: GitHub API /repos/migtools/oadp-vm-file-restore/contents/.gitmodules?ref=oadp-1.6 returned 403

## :white_check_mark: Wave 5 — Final Dependents (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-mustgather.yml) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | ⚠️ 0/4 | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-cli-binaries.yml) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [konflux.Dockerfile](https://github.com/openshift-eng/ocp-build-data/blob/oadp-1.6/images/oadp-kubevirt-datamover-plugin.yml) |

**oadp-must-gather**
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/oadp-must-gather/contents/.gitmodules?ref=oadp-1.6 returned 403

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `a512175613de` → ``
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `cefcbc39372b` → ``
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → ``
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `9ee940e2e48c` → ``
- :warning: could not resolve 4 internal dep(s)

**kubevirt-datamover-plugin**
- :warning: API error loading .gitmodules: GitHub API /repos/migtools/kubevirt-datamover-plugin/contents/.gitmodules?ref=oadp-1.6 returned 403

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
