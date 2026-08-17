# OADP Rebase Status: oadp-dev

_Generated 2026-08-17 14:22 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/19 repos ready (21%)** | 17 errors | 1 warnings

### :white_check_mark: No open CVE fix PRs


## :construction: Wave 1 — Independent Dependencies (3/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO](https://github.com/project-velero/kopia/tree/$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-dev) | [1.25.8](https://github.com/migtools/kopia/blob/oadp-dev/go.mod) | — | ✅ | — | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-dev) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | 4 | [2026-08-17](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | — |
| [udistribution](https://github.com/migtools/udistribution/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main) | — | [✅](https://github.com/oadp-rebasebot/udistribution/tree/rebase-bot-main) | [1.23.0](https://github.com/migtools/udistribution/blob/main/go.mod) | — | ✅ | — | — | — |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-dev](https://github.com/migtools/kopia/tree/oadp-dev) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-dev) | [1.25.8](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-08-17](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/konflux.Dockerfile) |

**filebrowser**
- :chart_with_downwards_trend: `golang.org/x/crypto`: `v0.53.0` → `v0.54.0`
- :chart_with_downwards_trend: `golang.org/x/text`: `v0.38.0` → `v0.40.0`
- :chart_with_downwards_trend: `golang.org/x/image`: `v0.43.0` → `v0.44.0`
- :chart_with_downwards_trend: `github.com/asticode/go-astisub`: `v0.41.0` → `v0.42.0`
- :x: 4 direct deps downgraded vs upstream

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | 1 | [2026-08-17](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-dev/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `81dddf4e925a` → `8961a5c645c9`
- :chart_with_downwards_trend: `google.golang.org/protobuf`: `v1.36.12-0.20260120151049-f2248ac996af` → `v1.36.12`
- :x: 1 direct deps downgraded vs upstream

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/kubevirt/kubevirt-velero-plugin/tree/main) | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-main) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/main/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | — |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | [#298](https://github.com/openshift/hypershift-oadp-plugin/pull/298) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-main) | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/main/go.mod) | — | 0/1 | — | — | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/main/konflux.Dockerfile) |
| [velero-plugin-for-csi](https://github.com/openshift/velero-plugin-for-csi/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | — |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-aws/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev) | [#157](https://github.com/openshift/velero-plugin-for-aws/pull/157) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev) | [#68](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/68) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-dev) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-gcp/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev) | [#163](https://github.com/openshift/velero-plugin-for-gcp/pull/163) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/main): `c1eb1d016cd2` → `9835db7cd88f`

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/main): `e2178e7e7c29` → `9835db7cd88f`

**oadp-operator**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `b68c22afd36d` → `8961a5c645c9`

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `e2178e7e7c29` → `9835db7cd88f`

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `5cf28471570d` → `9835db7cd88f`

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev) | [#374](https://github.com/migtools/oadp-non-admin/pull/374) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/go.mod) | ❌ | 0/2 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev) | [#463](https://github.com/openshift/openshift-velero-plugin/pull/463) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev) | [#147](https://github.com/migtools/kubevirt-datamover-controller/pull/147) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | — |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev) | [#98](https://github.com/migtools/oadp-vm-file-restore/pull/98) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `5e9c79ae4b09` → `d4e20d753d1d`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`
- :x: no ci-operator config for branch oadp-dev in openshift/release

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `e2178e7e7c29` → `9835db7cd88f`

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:latest` (2026-08-17)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:latest` (2026-08-17)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:latest` (2026-08-17)

## :construction: Wave 5 — Final Dependents (1/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev) | [#81](https://github.com/openshift/oadp-must-gather/pull/81) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-dev) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | ⚠️ 0/6 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev) | [#234](https://github.com/migtools/oadp-cli/pull/234) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-dev) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-cli/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | — | [2026-08-17](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | — |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-dev): `4e222296abc4` → `6f2798f88e67`
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `d68148204751` → `d4e20d753d1d`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `584cf1148a74` → `9835db7cd88f`
  - [`911cc9eb9e8e`](https://github.com/openshift/velero/commit/911cc9eb9e8ed5aadbb7a85c6acfd8ca2ff38bd9) Fix gofmt alignment in backupReconciler struct
  - [`0f01b534c314`](https://github.com/openshift/velero/commit/0f01b534c314dbdd2378df5dfff93c7e3888f8d2) Remove unused collectGaugeCount, assert surviving label values
  - [`e2249c26d5ed`](https://github.com/openshift/velero/commit/e2249c26d5edda46ae1bfae77e4895126ab3a8c0) Update docs and governance links from vmware-tanzu to velero-io
  - [`d69f6abe5cc3`](https://github.com/openshift/velero/commit/d69f6abe5cc31fbc5c0543db9ebce9f3e26a6c4d) Add param to StartRestore to facilitates future expansion (#10057)
  - [`c676fdd03e5c`](https://github.com/openshift/velero/commit/c676fdd03e5c2e3f7a38c1fc3e6169f3dd242720) Merge pull request #10000 from shubham-pampattiwar/fix/cleanup-stale-backup-metrics
  - [`564d213e6b75`](https://github.com/openshift/velero/commit/564d213e6b7541925978107c589d97e845262a85) Merge pull request #10035 from HajimohammadiNet/fix-install-plugin-spacing
  - [`b6749d882ca0`](https://github.com/openshift/velero/commit/b6749d882ca0a1494078ffee5a36685e53b47869) Merge pull request #10059 from shubham-pampattiwar/docs/migrate-links-to-velero-io
  - [`e5654fa7eda5`](https://github.com/openshift/velero/commit/e5654fa7eda520408896a2f1b09c806ab8c07012) Fix flaky TestKopiaObjectWriterEx_ConcurrentAsyncErrors (#10030)
  - [`5ecf38b5d7fd`](https://github.com/openshift/velero/commit/5ecf38b5d7fdcd081aa7b64f4777eab74e350de1) Derive dev-tool CLI versions from go.mod (ginkgo, protoc-gen-go, goimports) (#10024)
  - [`92f636ca528e`](https://github.com/openshift/velero/commit/92f636ca528e98e70fcf8986a544b3c598f0678c) Bump google.golang.org/grpc from 1.81.1 to 1.82.1 (#10058)
  - [`37c17dda0586`](https://github.com/openshift/velero/commit/37c17dda0586779d0e6f3f27c46d6baae18f66c3) Merge pull request #554 from oadp-rebasebot/rebase-bot-oadp-dev
  - [`236c45b44362`](https://github.com/openshift/velero/commit/236c45b4436229c0012d28fdccbafdc720578a71) block uploader restore UT
  - [`f6f2ecf8cce9`](https://github.com/openshift/velero/commit/f6f2ecf8cce97ae8dd9392e7c629ab7f756cb39b) Merge branch 'main' into block-uploader-restore-implementation
  - [`00f1626f7aaf`](https://github.com/openshift/velero/commit/00f1626f7aaf318f4b5fb436e70889abbd05363b) block uploader restore implementation
  - [`d44a18511509`](https://github.com/openshift/velero/commit/d44a185115096a180990979043ee36529f5ba6be) Remove community health files now provided by org-level .github repo
  - [`a12b373e4cd3`](https://github.com/openshift/velero/commit/a12b373e4cd379d2ab619c0cfbbd988f1f2684f1) Support set-based filter label selectors (#10064)
  - [`5fa1cc3bf5d1`](https://github.com/openshift/velero/commit/5fa1cc3bf5d12c6634bc66d347112c67f98b77e4) Add SnapshotClassParameter constant and GetSnapshotClass getter
  - [`436c82b97773`](https://github.com/openshift/velero/commit/436c82b977738964e3af85451095d2aea2105284) Add snapshotClass parameter validation
  - [`9eaefe79088b`](https://github.com/openshift/velero/commit/9eaefe79088baa716c095bda099e25ecf038795b) Add volume policy tier to VolumeSnapshotClass selection
  - [`1e8555f14294`](https://github.com/openshift/velero/commit/1e8555f14294f00f5896c21cd06c316bad5023aa) Wire snapshotClass from volume policy through CSI plugin
  - [`7582f899fe73`](https://github.com/openshift/velero/commit/7582f899fe7318bd3dd3864ea2e3e2b4024ea492) Add changelog for PR #10070
  - [`43a41adbf0a5`](https://github.com/openshift/velero/commit/43a41adbf0a5eb1882a27884646ea874cc1e937c) Document snapshotClass volume policy parameter
  - [`0f45175bf81c`](https://github.com/openshift/velero/commit/0f45175bf81c1107084fbb85b2d5dca3e8e6d137) Fix import ordering in pvc_action.go
  - [`928310d02044`](https://github.com/openshift/velero/commit/928310d0204401c8c47536a0d0acfc9a8197f71e) Add end-to-end test for snapshotClass volume policy parameter
  - [`6527b1e301ab`](https://github.com/openshift/velero/commit/6527b1e301abdf469a2ae57f2ec203f43641fdf8) Fix gofmt struct field alignment in pvc_action_test.go
  - [`cc91b74846ab`](https://github.com/openshift/velero/commit/cc91b74846aba29bcffc4d6916cd8df5b047f4f7) Add GetSnapshotClass to VolumeHelper interface
  - [`931232caba32`](https://github.com/openshift/velero/commit/931232caba3225b77997f96af1c057dbef39ba58) Fix gofmt formatting in resource_policies.go
  - [`ff7273548b5d`](https://github.com/openshift/velero/commit/ff7273548b5d2d1283120db5c7d0b1bc9de5fe9f) Bump codecov/codecov-action from 6 to 7
  - [`91e089d3e6d1`](https://github.com/openshift/velero/commit/91e089d3e6d1797099bd76ebc165b82978b9aec6) Bump actions/labeler from 5 to 7
  - [`07ab16ffc074`](https://github.com/openshift/velero/commit/07ab16ffc0741fc3faeed670ba49cf17f14daa02) Merge pull request #10075 from velero-io/dependabot/github_actions/actions/labeler-7
  - [`713c2f3b0a08`](https://github.com/openshift/velero/commit/713c2f3b0a086f97325140c185b715ff3790ee93) Merge pull request #10074 from velero-io/dependabot/github_actions/codecov/codecov-action-7
  - [`d81b319abf21`](https://github.com/openshift/velero/commit/d81b319abf21a57e98149182351ceec3700a2c4d) Merge branch 'main' into block-uploader-restore-implementation
  - [`bc596da38666`](https://github.com/openshift/velero/commit/bc596da38666c8e813953b91db7f2fe94ebfe0f9) block uploader restore implementation
  - [`77e119c27464`](https://github.com/openshift/velero/commit/77e119c274640951d030b104f749c1b068609a8f) Fix stale 'Latest Release Information' link on velero.io (#10081)
  - [`ae772382a83e`](https://github.com/openshift/velero/commit/ae772382a83eb88c17f6d027f10cd2281db95af1) Merge pull request #10062 from shubham-pampattiwar/remove-health-files
  - [`d2c46dad7ac9`](https://github.com/openshift/velero/commit/d2c46dad7ac97928d1dd16f2886af7b29331dd48) Merge pull request #10056 from adam-jian-zhang/ria-must-include-design
  - [`3905ccb0eaa5`](https://github.com/openshift/velero/commit/3905ccb0eaa5f472606e509d1702396d9a073e8f) Backup workflow for block data mover. (#10067)
  - [`1711094110cd`](https://github.com/openshift/velero/commit/1711094110cd317298832732758d5915739753d9) Merge pull request #10071 from Lyndon-Li/block-uploader-restore-implementation
  - [`a43a1bce6a5e`](https://github.com/openshift/velero/commit/a43a1bce6a5e92d942bbb389823a18cad3a45bd9) Add RIA must-include additional items (#10082)
  - [`c95597720a0e`](https://github.com/openshift/velero/commit/c95597720a0e5705b4581e5af6c14fb41e909fde) build(image): remove kubectl installation from build image (#10065)
  - [`b635d3f8ed6a`](https://github.com/openshift/velero/commit/b635d3f8ed6acabc73fe973eaaccd85312598f26) refactor block uploader thread module
  - [`a389cb45606b`](https://github.com/openshift/velero/commit/a389cb45606bebb115d19602d1589a87f3354721) Merge branch 'main' into block-uploader-thread-module-refactor
  - [`ef100da89b27`](https://github.com/openshift/velero/commit/ef100da89b27842bd2faf0ed1ed87671987602c0) remove VolumeSnapshotContents from resourceMustHave list
  - [`525fb9eaa2c1`](https://github.com/openshift/velero/commit/525fb9eaa2c19059f0f681df5c28c58cbe79fdf3) Merge branch 'main' into optimize-sub-object-description
  - [`d685b818ad41`](https://github.com/openshift/velero/commit/d685b818ad41e7a75b2b1853e2102598fca79d0b) refactor block uploader thread module
  - [`63cfddd18de1`](https://github.com/openshift/velero/commit/63cfddd18de1204c801febab72c8fa24cf3ab845) add tests to cover pvc and vsc ria
  - [`f59217b9ea80`](https://github.com/openshift/velero/commit/f59217b9ea801570f1c17b4f155529cb57af8676) Merge pull request #10091 from Lyndon-Li/block-uploader-thread-module-refactor
  - [`041f577343b6`](https://github.com/openshift/velero/commit/041f577343b679ca682e0e96185369489d023370) Merge branch 'main' into fix-vsc-hardcode
  - [`00274607178c`](https://github.com/openshift/velero/commit/00274607178c3964fa79402ae9edb9c47bfda54d) Merge pull request #10087 from adam-jian-zhang/fix-vsc-hardcode
  - [`4745c45fafc9`](https://github.com/openshift/velero/commit/4745c45fafc9dda87b3b7a29ceb37112c9dd9203) Pin prow GitHub action to commit SHA
  - [`5ca38aa07581`](https://github.com/openshift/velero/commit/5ca38aa075817a0b1d4ce010b0ee20407eace847) ci(push): pin action versions to commit SHAs and restrict permissions (#10083)
  - [`5691f7f29d35`](https://github.com/openshift/velero/commit/5691f7f29d35a43b05b657826a58edcb1cbc3187) Support overriding Schedule annotations via template.metadata.annotations (#10045)
  - [`c7d7801ae946`](https://github.com/openshift/velero/commit/c7d7801ae946f8089acbbe82a7576d40055621db) Merge branch 'main' into optimize-sub-object-description
  - [`d3692d08ed14`](https://github.com/openshift/velero/commit/d3692d08ed14c4f4aa5642c9c889728f6adbbd37) Merge pull request #10105 from Lyndon-Li/optimize-sub-object-description
  - [`c1f3e81484e5`](https://github.com/openshift/velero/commit/c1f3e81484e50614547f7fe3e891ddd53a80a732) Merge pull request #10094 from chlins/fix/pin-prow-action
  - [`a266a2577e46`](https://github.com/openshift/velero/commit/a266a2577e46eee733e78975cee32b4507e749df) add auto-documenting help command to Makefile
  - [`9063ee5fb7f0`](https://github.com/openshift/velero/commit/9063ee5fb7f0913f22e25aec0bfab7503be6eafe) Replace rebase action with GitHub CLI (#10093)
  - [`95e76381fda4`](https://github.com/openshift/velero/commit/95e76381fda49e802a10156502283b7117aafb27) Site: update homepage CTA and add LinkedIn to footer (#10113)
  - [`96bf9e2ec18d`](https://github.com/openshift/velero/commit/96bf9e2ec18d4d6c5707666914eabddec0644c43) site: add blog post for Velero joining CNCF Sandbox
  - [`0c2b588f5a2d`](https://github.com/openshift/velero/commit/0c2b588f5a2da173bb227d7fefd4d0a4d7367691) Merge pull request #10124 from shubham-pampattiwar/site/cncf-sandbox-blog-post
  - [`0f86521735cb`](https://github.com/openshift/velero/commit/0f86521735cb98ee5f8cd71ffee6cd14a9ac7caa) Verify extracted item paths stay inside the backup directory
  - [`4220c7abe8ac`](https://github.com/openshift/velero/commit/4220c7abe8ac9c6e424811ef3b38a7ee14b0986d) Cancel hook exec stream on timeout and bound hook timeouts
  - [`950e4adc73fe`](https://github.com/openshift/velero/commit/950e4adc73fe9a8ee67457466069ffb33245c4a8) Merge branch 'main' into fix/hook-exec-timeout-and-leak
  - [`f0797c91048d`](https://github.com/openshift/velero/commit/f0797c91048d6d8c149fe407e6d7a9b53b55a461) Use "" as parentSnapshot for DU when BackupType is incremental.
  - [`70478f437748`](https://github.com/openshift/velero/commit/70478f43774891d01895b3f5da9a644fb4f991e2) Merge pull request #10126 from blackpiglet/jxun/parent_snapshot
  - [`ce59fad96230`](https://github.com/openshift/velero/commit/ce59fad96230d371447a843c8b4c6d25e6bca6eb) Remove inactive users from OWNERS
  - [`dad0b5522325`](https://github.com/openshift/velero/commit/dad0b5522325b92c2104fee305dd5c5f5d8cc612) Merge pull request #557 from redhat-chai-bot/remove-inactive-owners
  - [`c9f784ef66d0`](https://github.com/openshift/velero/commit/c9f784ef66d0401ae6d27040bf97cf1e8024abc6) Bump actions/checkout from 6 to 7
  - [`2685a5dd1d01`](https://github.com/openshift/velero/commit/2685a5dd1d01975898d5537954ecab542f43e6f2) Bump docker/setup-buildx-action from 3 to 4
  - [`8ec4b2249686`](https://github.com/openshift/velero/commit/8ec4b224968693eba686cffb305781a802051f34) fix: return errors correctly in block restore validation and BatchForget
  - [`8fe02224b9df`](https://github.com/openshift/velero/commit/8fe02224b9df5a43043894106f041f0ee3d5fea7) set CBT service to uploader
  - [`2649b2554c05`](https://github.com/openshift/velero/commit/2649b2554c05ba4dc35d8a9facf5943b7d1e45e3) Fix hook timeout review feedback
  - [`02fe822860ed`](https://github.com/openshift/velero/commit/02fe822860ed02ddff044dafd9d1a61a8bb1b85f) Pin e2e third-party clones to reviewed commits
  - [`036e9944e4a9`](https://github.com/openshift/velero/commit/036e9944e4a9bdc963b7bb8805c46f4ca97a834f) empty CBT secret ns when secret is not set
  - [`46f5adb7a37f`](https://github.com/openshift/velero/commit/46f5adb7a37f9096835c65b27b1814dc67422f7b) fix(provider): return immediately when BatchForget flush fails
  - [`f22b7c86d78a`](https://github.com/openshift/velero/commit/f22b7c86d78adb383cc309ab11efefad53dbc0ed) upload progress every 10s
  - [`ef95e11c8f24`](https://github.com/openshift/velero/commit/ef95e11c8f240f0ddccfdb6b623c4887b05496e7) Merge pull request #10140 from Lyndon-Li/set-cbt-service-to-uploader
  - [`c832bb767e74`](https://github.com/openshift/velero/commit/c832bb767e74a6bdae66a560a31ac251df68c653) Merge pull request #10142 from Lyndon-Li/upload-progerss-interval
  - [`466148dfbe70`](https://github.com/openshift/velero/commit/466148dfbe700ecbd9f1c2dc8b3d9e3b85800544) add documentation for fine-grained restore filters
  - [`24d109bc888a`](https://github.com/openshift/velero/commit/24d109bc888ac6f1f36a1e819271127cdc5ef198) address review comments
  - [`861292be04a6`](https://github.com/openshift/velero/commit/861292be04a6e5d11ad5e6f3f982a04999be4988) add support for set-based label selectors
  - [`ef1b8a6ced0e`](https://github.com/openshift/velero/commit/ef1b8a6ced0e27a718c60cac2ceb3ca5e5f99298) address review comments
  - [`1249e699990e`](https://github.com/openshift/velero/commit/1249e699990ebee2cee0b45a09ca4792c77b5843) empty sa namespace when secret is empty for getChangedBlocks
  - [`0ba682902e21`](https://github.com/openshift/velero/commit/0ba682902e2106be31fa12a164e6cbe36fe5f68d) update the  description and regex pattern
  - [`723a9a0ae50a`](https://github.com/openshift/velero/commit/723a9a0ae50a516d3025ae95e7ea0e0a39a79f86) Merge branch 'main' into enhance/Make/help
  - [`ddbe054b330e`](https://github.com/openshift/velero/commit/ddbe054b330e57305ed7fcd6f490be1dc23d3204) Merge pull request #10144 from Lyndon-Li/empty-sa-namespace-for-get-changed-blocks
  - [`c3ef38c225b5`](https://github.com/openshift/velero/commit/c3ef38c225b503bb9f000ec6a3dcfb8435d06c98) Modify the ParentSnapshot to "" and ForceFull to true when ParentSnapshot is "none".
  - [`6e511f2c802e`](https://github.com/openshift/velero/commit/6e511f2c802edfea4bbf7c007622fb78f5a38a16) Merge pull request #10146 from blackpiglet/jxun/modify_parent_snapshot_in_data_mover_when_is_none
  - [`b74f8c9511d6`](https://github.com/openshift/velero/commit/b74f8c9511d6d0543627ca410decba6fc4adf0ee) Bump github/codeql-action from 3 to 4.37.3 (#10135)
  - [`72107e60b3bf`](https://github.com/openshift/velero/commit/72107e60b3bfb89cbfc5c0b35276329383b993a9) Merge branch 'main' into dependabot/github_actions/docker/setup-buildx-action-4
  - [`f011fc4ef658`](https://github.com/openshift/velero/commit/f011fc4ef658cd0e1c948c618f08b85c249bba04) Add --default-resource-modifier-configmap server flag
  - [`70e70f14e252`](https://github.com/openshift/velero/commit/70e70f14e252661dff7b5fc54361c584b2715db0) Add SkipDefaultResourceModifier field to RestoreSpec
  - [`8ef8ab3b1d7d`](https://github.com/openshift/velero/commit/8ef8ab3b1d7ddb3c50d28eb1627552b421c17040) Implement default resource modifier in restore controller
  - [`34bc3c7e1a66`](https://github.com/openshift/velero/commit/34bc3c7e1a660e8805dd4d11f78be850e12abaac) Add --skip-default-resource-modifier flag to restore CLI
  - [`c509e5369c67`](https://github.com/openshift/velero/commit/c509e5369c6710ef1e4b6ca42b04ffdedb410202) Wire default resource modifier through install path and builder
  - [`d87a66393dff`](https://github.com/openshift/velero/commit/d87a66393dff288527786251e5e2aa797ea00f2d) Add changelog for PR #10098
  - [`a6f800c591b5`](https://github.com/openshift/velero/commit/a6f800c591b5c7bae9a0263aba5c782679e80d8e) Address review feedback on default resource modifier
  - [`2be71e3c3b11`](https://github.com/openshift/velero/commit/2be71e3c3b113d56156f7b0e05ce2aaaf1638bbf) Add docs, example ConfigMap, describer, and review fixes
  - [`bd9563396776`](https://github.com/openshift/velero/commit/bd9563396776e3ac8835d541fd14f1e4242a2663) Add skip log and improve test coverage
  - [`ee2c3a4cd23d`](https://github.com/openshift/velero/commit/ee2c3a4cd23d8bb8eb6b4e84c9f9cfc9901c636b) Add test coverage for --skip-default-resource-modifier CLI flag
  - [`b025fe3a9bdb`](https://github.com/openshift/velero/commit/b025fe3a9bdb7e539f1f43c530ce73118c47d6c9) Add test for DefaultResourceModifierConfigMap in AllResources
  - [`738dfe8bb960`](https://github.com/openshift/velero/commit/738dfe8bb960fd8b9b126db97067b5681e9a0988) site: add blog posts for Velero v1.17 and v1.18 releases
  - [`ff0876a56d3c`](https://github.com/openshift/velero/commit/ff0876a56d3ca7870a786d2b5ce4bdf4b486eaa4) Merge pull request #10098 from shubham-pampattiwar/impl/default-resource-modifier
  - [`0eec47e5744c`](https://github.com/openshift/velero/commit/0eec47e5744c26fa22f4cfc5de44947bb085ed0c) Drop node-agent host path mounts from data mover pods
  - [`bfda68ca3a06`](https://github.com/openshift/velero/commit/bfda68ca3a061ee7f250ea493a0f2abd467f232c) Address review comments on host path exclusion
  - [`11545ee63cec`](https://github.com/openshift/velero/commit/11545ee63cecab818e64ccb5ae75a0bbedc6df05) Fix logs, CRD, and GetDataMover for CBT features.
  - [`de32d93b8ee4`](https://github.com/openshift/velero/commit/de32d93b8ee44d65cc6202385aa42830c62acbb5) Fix ResourceDeletionStatusTracker key Kind mismatch in terminating-namespace wait (#9987)
  - [`4f1456f7de78`](https://github.com/openshift/velero/commit/4f1456f7de78dab25e78b4146a627a0075edaef1) Merge pull request #10116 from wolf-06/enhance/Make/help
  - [`0e16235a9ba2`](https://github.com/openshift/velero/commit/0e16235a9ba238685ba2536c9f91e047f54d2050) Merge pull request #10150 from chlins/fix/data-mover-drop-host-mounts
  - [`4548e5eb9e76`](https://github.com/openshift/velero/commit/4548e5eb9e765893c07d2900b4f8b12af157d684) Merge pull request #10134 from velero-io/dependabot/github_actions/docker/setup-buildx-action-4
  - [`23a0cbe163f7`](https://github.com/openshift/velero/commit/23a0cbe163f7b063649218451f673879b2a5dcf3) add incremental size for block uploader (#10151)
  - [`0e8664a018d0`](https://github.com/openshift/velero/commit/0e8664a018d058136a790e89272b2679b49a5384) Merge pull request #10106 from blackpiglet/jxun/cbt_modification
  - [`094a183d9489`](https://github.com/openshift/velero/commit/094a183d9489b7b8997243533a42a7d629054aad) Merge pull request #10016 from adam-jian-zhang/restore-filters-guide
  - [`9b34594cd3c7`](https://github.com/openshift/velero/commit/9b34594cd3c73be7ac781362514ad66d8c7a3245) Merge pull request #10133 from velero-io/dependabot/github_actions/actions/checkout-7
  - [`b8db629c26b0`](https://github.com/openshift/velero/commit/b8db629c26b06c341acaa7146a64eeb8474efac9) Merge pull request #10149 from shubham-pampattiwar/site/v1.18-release-blog
  - [`b2dea8d169f5`](https://github.com/openshift/velero/commit/b2dea8d169f55413bc5553d13b677271fa55d27b) chore: add one-line changelog for PR 10138
  - [`5a615ad580af`](https://github.com/openshift/velero/commit/5a615ad580af17706332a5494fb5664cd2f11d11) Verify build tool downloads
  - [`b4b72a35624b`](https://github.com/openshift/velero/commit/b4b72a35624bb5f6aed722519dde334b5345e7f8) Add regression test for additional item with invalid JSON (#10103)
  - [`e1cd2b826692`](https://github.com/openshift/velero/commit/e1cd2b826692166af3d94bdf23e8154f2fa6cfa4) docs: update community page backlog links away from classic projects (#10157)
  - [`cf6202be46bb`](https://github.com/openshift/velero/commit/cf6202be46bb57424844e6ddc37868f0204f424f) docs: document ownership loss on mount-constant filesystems (#10044) (#10147)
  - [`ca72c2e7e2cc`](https://github.com/openshift/velero/commit/ca72c2e7e2cc448fb071d2df756fd44f0295ce4e) Fix missing `gcFailureBSLUnavailable` label during garbage collection (#10154)
  - [`02bff1e77116`](https://github.com/openshift/velero/commit/02bff1e771169d30d3a4e29755027e9951366b02) Merge pull request #10141 from chlins/fix/pin-e2e-third-party-sources
  - [`2091b09b93bb`](https://github.com/openshift/velero/commit/2091b09b93bb2a4b058cc2c57646fb3c6b106fe3) Merge pull request #517 from sseago/vss-oadp-dev
  - [`f73888abbd28`](https://github.com/openshift/velero/commit/f73888abbd28f9733d3be8b15fabd9fb3f2e13dc) Add snapshotClass parameter to volume policy snapshot action (#10070)
  - [`3c49bbec7525`](https://github.com/openshift/velero/commit/3c49bbec752556e295f7f3f48573ea9c21564717) Add dynamic resource autocompletion to Velero CLI
  - [`80440f5d5a26`](https://github.com/openshift/velero/commit/80440f5d5a26009ce22a1c0cb1b1193024a16060) Apply suggestions from code review
  - [`3775abc37cd0`](https://github.com/openshift/velero/commit/3775abc37cd0aa47792fe71c977addf5d1090d64) Merge pull request #9720 from Joeavaikath/feature/dynamic-cli-completion
  - [`64079056b7b0`](https://github.com/openshift/velero/commit/64079056b7b058c5998028379cdeed3b5ecd8ebb) Fast-fail backup when built-in data mover has no running node-agent
  - [`8850862e9e3f`](https://github.com/openshift/velero/commit/8850862e9e3f6330deddced8a8fecbc364c96298) Merge pull request #9697 from Joeavaikath/add-nodeagent-check-datamover
  - [`a5c14755d172`](https://github.com/openshift/velero/commit/a5c14755d172937a5e5c2f53e5ee39ef56c530c5) Merge pull request #10102 from chlins/fix/archive-item-path-containment
  - [`66b637e398b8`](https://github.com/openshift/velero/commit/66b637e398b886a764a7c249c28660baac59f8f8) update protocol buffer code
  - [`7346ec527c99`](https://github.com/openshift/velero/commit/7346ec527c99c156bcbbb4a76d83c31b2370f504) Merge pull request #10175 from Lyndon-Li/update-protocol-buffer-code-2
  - [`22ae12575ca4`](https://github.com/openshift/velero/commit/22ae12575ca4a5ae412d5f2a7f9698ea6e96cae2) Fix excluded namespace objects leaking into backup with cross-namespa… (#10159)
  - [`cc4161b7edd3`](https://github.com/openshift/velero/commit/cc4161b7edd3cd4c92cfb38bf11a5848a7a61d63) ci: add backport/cherry-pick GitHub Action for release branches (#10158)
  - [`c9d4501d3699`](https://github.com/openshift/velero/commit/c9d4501d3699537cf24aa1c5a90da26994ca2357) Design for supporting volume data in-place restore (#10014)
  - [`fb86290def98`](https://github.com/openshift/velero/commit/fb86290def985b2c27285e2faf5dc19347b98e0d) Merge pull request #10208 from velero-io/copilot/edit-autoassign-workflow
  - [`ced051b72f3a`](https://github.com/openshift/velero/commit/ced051b72f3abb467fa57eb2b85a0e7aedcf4936) Fix restore-wait init container ignoring pod-level securityContext (#10047)
  - [`513e93ff4bb7`](https://github.com/openshift/velero/commit/513e93ff4bb7bf57abc0093ac853a7dcd795d0e6) fix: correct typos in log messages and status strings (#10192)
  - [`943a4d6bb414`](https://github.com/openshift/velero/commit/943a4d6bb414c61cd1008a57ec3e9a2baee20382) docs: fix restore logs command name in self-signed-certificates (#10213)
  - [`ccbb7d1cc7e1`](https://github.com/openshift/velero/commit/ccbb7d1cc7e13cbe536a4c04cea3d08bff5508a9) Bump actions/setup-go from 6 to 7 (#10202)
  - [`476a7ca160a8`](https://github.com/openshift/velero/commit/476a7ca160a8cd9a6ea941fd09ecf4d7b281cec5) Bump github/codeql-action from 4.37.3 to 4.37.6 (#10203)
  - [`9a549f781f65`](https://github.com/openshift/velero/commit/9a549f781f650e78fbf370a3db10dbb5bcb68f0e) docs: fix grammar and typos in customize-installation (#10190)
  - [`40de7f9f97f3`](https://github.com/openshift/velero/commit/40de7f9f97f3004129653d0de9c90e6a63ef1c6a) Make backupType case insensitive in the CLI. (#10189)
  - [`e354e7aec4ec`](https://github.com/openshift/velero/commit/e354e7aec4ec657c5ab5e5bad1dddc785ac0ecfa) Merge pull request #10138 from Jay2006sawant/fix/block-uploader-and-batchforget-errors
  - [`a41cb1190250`](https://github.com/openshift/velero/commit/a41cb1190250a531f1948d37755a37013055b83f) add prefetch options for repo interface
  - [`b74824f9c0b7`](https://github.com/openshift/velero/commit/b74824f9c0b7ad39260dbb5dda382490bd276746) extend object reader for prefetch
  - [`de87def9d902`](https://github.com/openshift/velero/commit/de87def9d902df85d48c6add91c278bb754698ea) enable object reader prefetch for block uploader
  - [`c27343fc4e25`](https://github.com/openshift/velero/commit/c27343fc4e256647310d754e3c52e01afb2d45a3) fix UT errors
  - [`92bcf5a3b33d`](https://github.com/openshift/velero/commit/92bcf5a3b33dc27649e12e81eb755c4520a7e33d) add UT for prefetch
  - [`c8127e243b78`](https://github.com/openshift/velero/commit/c8127e243b78b8dc67b8fda6858088195cafd04e) object reader throughput improvement
  - [`8b7951426b5d`](https://github.com/openshift/velero/commit/8b7951426b5d282f041b3708f70db0f661c0e80d) Add "SnapshotClass" to DataUploadResult (#10227)
  - [`23c215d054ea`](https://github.com/openshift/velero/commit/23c215d054ea217217a979f7de95118a0e523a11) Merge pull request #10225 from Lyndon-Li/object-reader-throughput-improvement
  - [`bbb0f11f3315`](https://github.com/openshift/velero/commit/bbb0f11f3315d656f53281f479956e4565b50700) use source size in progress for block uploader restore
  - [`882ad944f387`](https://github.com/openshift/velero/commit/882ad944f387ff5b2ab493eda76c570c011cda0c) Merge branch 'main' into block-uploader-restore-progress
  - [`41df2dbe24a2`](https://github.com/openshift/velero/commit/41df2dbe24a2b3dad0e19fc6c88b44940314fb7d) Merge pull request #10155 from chlins/fix/verify-build-tool-downloads
  - [`bb95f680cb4f`](https://github.com/openshift/velero/commit/bb95f680cb4f3e91b7d30b4ec50803b0fd6e0a11) Merge pull request #10125 from chlins/fix/hook-exec-timeout-and-leak
  - [`79d9a5cde479`](https://github.com/openshift/velero/commit/79d9a5cde47980b61319b2cc6cd15c99c54ad2dc) Support to set data mover for the uploader from volume policy.
  - [`93df34d2ea61`](https://github.com/openshift/velero/commit/93df34d2ea6187b74aee94bc81c36c6366190685) Add printer columns for VolumeSnapshotLocation (#10216)
  - [`6506d6d9da86`](https://github.com/openshift/velero/commit/6506d6d9da862481282e5b9957505e60ca98bbb4) Merge branch 'main' into block-uploader-restore-progress
  - [`57da5e5f051a`](https://github.com/openshift/velero/commit/57da5e5f051ab3a3b341895d43ec36ed8b2b8259) docs: fix grammar and typos in backup-restore-windows (#10228)
  - [`48f2095dc9f7`](https://github.com/openshift/velero/commit/48f2095dc9f704edf05d2798d34c743838e03402) Site: document artifact download failures with an in-cluster s3Url (#10231)
  - [`3da77b946938`](https://github.com/openshift/velero/commit/3da77b9469381d8caf08b96ffb04b6c3f872d111) Site: add conference talks to resources and LinkedIn to community page (#10180)
  - [`ae1d869c776b`](https://github.com/openshift/velero/commit/ae1d869c776b86c5e38fe03e9f35ad9ff48a984e) Add printer columns for Backup and Restore CRDs (#10200)
  - [`105350b78b56`](https://github.com/openshift/velero/commit/105350b78b56c0a18d395baa46bb6344d89f753a) Make restore logs testable by returning errors (#10234)
  - [`1832f099f296`](https://github.com/openshift/velero/commit/1832f099f296366276668b484653e926da9c8ad4) backport: add pre-merge label-on-comment support; add copilot-instructions and auto-labeler for changelog exemptions (#10211)
  - [`9cb2c25eb8dd`](https://github.com/openshift/velero/commit/9cb2c25eb8dd126ee0a8344806a0301898467bd7) Bump kentaro-m/auto-assign-action from 2.0.0 to 2.0.2 (#10201)
  - [`0ba74dbf510b`](https://github.com/openshift/velero/commit/0ba74dbf510bf63b3eb125aaadeab9a386f9451c) Group Dependabot GitHub Actions updates (#10220)
  - [`c303809857fe`](https://github.com/openshift/velero/commit/c303809857fec756531379d7a045e8167c2595af) Enhancement: Add missing test assertions for PVCBackupSummary in podvolume backupper (#10218)
  - [`550bec10edb7`](https://github.com/openshift/velero/commit/550bec10edb7dad2c04fe9ae25a6cae1487fe242) Merge pull request #10230 from Lyndon-Li/block-uploader-restore-progress
  - [`2aa5175594c6`](https://github.com/openshift/velero/commit/2aa5175594c69894e584a83d8558887a8ba45118) Mark the existed resource as skipped during restore (#10243)
  - [`9a1d2e6eb0b0`](https://github.com/openshift/velero/commit/9a1d2e6eb0b06dd5e5631035c28f872b0e0238e4) Fix switch case ordering bug in `filterBackupOwnerReferences` (#10161)
  - [`8d275e69cc21`](https://github.com/openshift/velero/commit/8d275e69cc21875e8cc4585458dcf54cd6fbe111) Print n/a for unset timestamps in backup and restore get (#10206)
  - [`2d10d3685fc3`](https://github.com/openshift/velero/commit/2d10d3685fc347562ef4872f597cc4a39ac5f56a) Bump the github-actions group with 4 updates (#10239)
  - [`158f403d3400`](https://github.com/openshift/velero/commit/158f403d3400a9d4fbf93913a7ef8d8017cbc9e7) Merge branch 'main' into pvr-restorer-could-run-concurrently
  - [`5dd0b9e8493a`](https://github.com/openshift/velero/commit/5dd0b9e8493a3d61e070769bc63bed932b47b795) fix node-agent check contest
  - [`1e368b07784f`](https://github.com/openshift/velero/commit/1e368b07784facb82c03aa214e4af7f1aec21919) add curl --fail flag to kubectl download in e2e kind workflow (#10174)
  - [`7d36376109f2`](https://github.com/openshift/velero/commit/7d36376109f28ce3f0503599297c0ecafe93ff7a) Merge pull request #10251 from Lyndon-Li/pvr-restorer-could-run-concurrently
  - [`b353fafe5ece`](https://github.com/openshift/velero/commit/b353fafe5ece35c23cfba9ec0b9125ad472e1e8a) Merge pull request #10176 from blackpiglet/jxun/volume_policy_support_data_mover_setting
  - [`b6e091a44103`](https://github.com/openshift/velero/commit/b6e091a441036a583056c581604efb3d8145d8dc) chore(changelogs): rename unreleased changelog entry to 10155-chlins
  - [`de8642d4fd47`](https://github.com/openshift/velero/commit/de8642d4fd477b806453eacd44e2623c0e9e875a) Merge pull request #10261 from chlins/docs/changelog-10155
  - [`4f55fb5a6577`](https://github.com/openshift/velero/commit/4f55fb5a657706d6ee67e594f12a6967ddd537cd) Fix pvr deadlock (#10250)
  - [`d1189bf1f87a`](https://github.com/openshift/velero/commit/d1189bf1f87a584828ee0fa663019679a916d620) merge upstream/main into oadp-dev
  - [`2608b9df9826`](https://github.com/openshift/velero/commit/2608b9df982691369b76a76d0046b3bfd480787f) skip subresource in resource discovery (#6688)
  - [`512b5fa86909`](https://github.com/openshift/velero/commit/512b5fa8690916af51c97dc04506dbaa7cf6b185) fix issue 6753
  - [`f145163aa7bb`](https://github.com/openshift/velero/commit/f145163aa7bb9d818d7be7feee4cc450462fd0af) Update restore controller logic for restore deletion (#6761)
  - [`d28dfaffbee1`](https://github.com/openshift/velero/commit/d28dfaffbee15c468d57a461c997034d82f3e465) Fix #6752: add namespace exclude check.
  - [`2cc533dd2556`](https://github.com/openshift/velero/commit/2cc533dd2556eeb53fcdf7037bf5e9c8feb19fb4) add csi snapshot data movement doc
  - [`b2a9a3c30b3d`](https://github.com/openshift/velero/commit/b2a9a3c30b3da8bac53def70dae9446865e7a7d0) Modify changelogs for v1.12
  - [`d255cfc8e28b`](https://github.com/openshift/velero/commit/d255cfc8e28bb5d4ab985d8da7b3b9621d49942e) issue 6786:always delete VSC regardless of the deletion policy
  - [`03598f122cc5`](https://github.com/openshift/velero/commit/03598f122cc5d4ccd485c138323ba04fc34bb5b5) issue: move plugin depdending podvolume functions to util pkg
  - [`5e5a5eaa1f34`](https://github.com/openshift/velero/commit/5e5a5eaa1f34c6e298ffcdb77b01f1cd073962b6) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`b30edf2a9cef`](https://github.com/openshift/velero/commit/b30edf2a9cef1b73208bf0a895a8bf43df4c2d2e) changelog
  - [`9451dee93246`](https://github.com/openshift/velero/commit/9451dee9324662299f0a0481830fdc3f27ab59c7) Add support for block volumes (#6680) (#6897)
  - [`39c3fcb5c462`](https://github.com/openshift/velero/commit/39c3fcb5c462e8a6b601369637a8c6d461790bf3) Replace the base image with paketobuildpacks image
  - [`d254559e66b9`](https://github.com/openshift/velero/commit/d254559e66b9c6c3208a54fdb2255f69c09d0f73) issue 6734: spread backup pod evenly
  - [`0279a5c15578`](https://github.com/openshift/velero/commit/0279a5c15578f5be0a5b32319c726ed0b3c291a7) Add doc links for new features to release note
  - [`135c339061d0`](https://github.com/openshift/velero/commit/135c339061d0bca83a800663cfc9f9e34375c0c4) fix issue 6647
  - [`c74cb71fa805`](https://github.com/openshift/velero/commit/c74cb71fa8058dbb80b697f230dd10b4ad3e2dd4) Perf improvements for existing resource restore
  - [`53955fbf28c6`](https://github.com/openshift/velero/commit/53955fbf28c656f41dba68899ba8ffde04f05396) issue #6807: Retry failed create when using generateName
  - [`d3163ab27cdb`](https://github.com/openshift/velero/commit/d3163ab27cdb3997fc8fd5bae5e1d2bfa7af1e66) Import auth provider plugins
  - [`cb684672a8b2`](https://github.com/openshift/velero/commit/cb684672a8b2c861423f357d25a17cd6b1f2af63) Add v1.12.1 changelog
  - [`1b17e6b53c68`](https://github.com/openshift/velero/commit/1b17e6b53c688f21e97ea744fde806bc359dea15) Make Windows build skip BlockMode code.
  - [`47aa0c4a60da`](https://github.com/openshift/velero/commit/47aa0c4a60dad5f39de14af5c387dea74f8c2b7e) udmrepo use region specified in BSL when s3URL is empty
  - [`bf56fc1bb2e1`](https://github.com/openshift/velero/commit/bf56fc1bb2e1be0533d2cf49e317e5fdec0de292) Change v1.12.1 changelog
  - [`37248fe8c1e1`](https://github.com/openshift/velero/commit/37248fe8c1e1220f61b8ce65a789e576873e6128) Dockerfile.ubi/travis local files
  - [`a6ceb9fa8c44`](https://github.com/openshift/velero/commit/a6ceb9fa8c440f36341f2a6bd1f943f13a4c70af) Add BZ + Publish automation to repo (#82)
  - [`7cc703d06e4c`](https://github.com/openshift/velero/commit/7cc703d06e4c099635cdc783c3f37bf4073dad69) remove dependabot config from fork
  - [`343ea6428f57`](https://github.com/openshift/velero/commit/343ea6428f57fe3cbd3436f9d0ded941f8a673e1) Create Makefile.prow
  - [`04c2c91405aa`](https://github.com/openshift/velero/commit/04c2c91405aae9ad291d02e7737396cb95820abf) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`b4f401ccff1f`](https://github.com/openshift/velero/commit/b4f401ccff1fd58310e1f0edfdd27f94da7ee897) build velero-helper binary for datamover pod
  - [`dc20d5e514d2`](https://github.com/openshift/velero/commit/dc20d5e514d2f3b76a9e9ceace9a4eebde2257b9) restore: Use warning when Create IsAlreadyExist and Get error
  - [`5b0659699392`](https://github.com/openshift/velero/commit/5b06596993922ffa097dbcee85df816a1802475f) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`d9869f2be598`](https://github.com/openshift/velero/commit/d9869f2be5989a5074837bb593bfc0d1f0e93c97) use ubi9-latest to build
  - [`a399d74aeb21`](https://github.com/openshift/velero/commit/a399d74aeb21bb3a4b05e1d03f04ba9b31582b44) OADP-4225: add tzdata to Dockerfile.ubi
  - [`523efe193cd7`](https://github.com/openshift/velero/commit/523efe193cd7da0d74ab66b8c9e238cfc8112003) fix: CI (#316)
  - [`efaabe1c38fc`](https://github.com/openshift/velero/commit/efaabe1c38fca3dff3f73bc7247c0f61513db6df) fix: ARM images (#332)
  - [`0605f1bc94a1`](https://github.com/openshift/velero/commit/0605f1bc94a1be9d723d7feddb81cfc9b7f27252) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`215e465eff88`](https://github.com/openshift/velero/commit/215e465eff88da1d206de0cda61e1de1f5422048) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`afdc79f731a5`](https://github.com/openshift/velero/commit/afdc79f731a518a2e14d3edf0a34cd17c1197269) Downstream only: Rework of Makefile and incusion of lint
  - [`e306abeb9a23`](https://github.com/openshift/velero/commit/e306abeb9a23c55b5375d3bc9cac59a8deb2c3e1) Downstream only - fix lint error in downtream change (#343)
  - [`e577bbf4a2bd`](https://github.com/openshift/velero/commit/e577bbf4a2bd931bfd66e4a4c286e7cc3e6d1173) run oadp-operator e2e test from the velero repo (#353)
  - [`965654f7b7c6`](https://github.com/openshift/velero/commit/965654f7b7c6a3e7e03d83ce07e234191aed8c9b) DS Owners
  - [`78ddb918d42e`](https://github.com/openshift/velero/commit/78ddb918d42ef173b05ddf90c1b72487b0a4b3b2) updated controller-gen version
  - [`7732e8cef0b7`](https://github.com/openshift/velero/commit/7732e8cef0b7a018f8cefe80d010fc015c772347) Include velero-restore-helper binary in velero image (#374)
  - [`d810366a4e79`](https://github.com/openshift/velero/commit/d810366a4e7993bdd4a678299f3275cc62f5b1d2) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`f38376673194`](https://github.com/openshift/velero/commit/f38376673194e77fbe02f08ad098a04f125d22ea) UPSTREAM: <drop>: Updating go modules
  - [`21a7ee4f3c2a`](https://github.com/openshift/velero/commit/21a7ee4f3c2ab7df13402b409cfc26dd8465fa7c) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`a61c811297c8`](https://github.com/openshift/velero/commit/a61c811297c83a5a51726c45bfd9e3cffc61c867) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`bb3696141c37`](https://github.com/openshift/velero/commit/bb3696141c3753241621d0b57f01b9ba9195dff6) UPSTREAM: <drop>: Updating go modules
  - [`9740326f71d8`](https://github.com/openshift/velero/commit/9740326f71d87da06cee2c234c900d04369f2794) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`b4b61aefe3e4`](https://github.com/openshift/velero/commit/b4b61aefe3e49ed3d5787d45f8bfe76cd7b18714) add konfluxdockerfile for future
  - [`eae42fb623e9`](https://github.com/openshift/velero/commit/eae42fb623e95f7ca618625d348c8ebe77768b07) UPSTREAM: <drop>: Updating go modules
  - [`67c81596edae`](https://github.com/openshift/velero/commit/67c81596edaebdce6352607eac1d670d72b85509) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`96cb07c23878`](https://github.com/openshift/velero/commit/96cb07c2387860b838154403713206f4166ff8ff) Fail fast when golangci-lint version extraction returns empty
  - [`774d41a79b0e`](https://github.com/openshift/velero/commit/774d41a79b0eafffdbac335942c7970430e7794f) Add joeavaikath to OWNERS
  - [`5e9dc2fcdd02`](https://github.com/openshift/velero/commit/5e9dc2fcdd027926f3a53ed7584efa56b7a61c98) UPSTREAM: <carry>: Fix non-constant format strings flagged by go vet
  - [`6ad76820c4ce`](https://github.com/openshift/velero/commit/6ad76820c4cef9e602409d5a2183dbaa8c05e2fd) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`5d00304e9796`](https://github.com/openshift/velero/commit/5d00304e9796492b7516bc7a89630b70692b4a9b) UPSTREAM: <drop>: Updating go modules
  - [`6679d1e25126`](https://github.com/openshift/velero/commit/6679d1e2512649174be636c7324226f8189a60ec) UPSTREAM: <drop>: update restic @ 179f18d3d (branch oadp-dev)
  - [`ae85212b7643`](https://github.com/openshift/velero/commit/ae85212b76437199d74e66ab346703bf95bde7dc) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`024c9f7954cf`](https://github.com/openshift/velero/commit/024c9f7954cf17fb876eaacc94d41969bde28f93) UPSTREAM: <drop>: Updating go modules
  - [`71dafa8ff8b0`](https://github.com/openshift/velero/commit/71dafa8ff8b0e796842a27bfbce94bc42a91d65d) UPSTREAM: <drop>: update restic @ 21e781dec (branch oadp-dev)
  - [`62ecc7193add`](https://github.com/openshift/velero/commit/62ecc7193add3ec56bd5e9f47f122a48d99ea00e) Remove inactive users from OWNERS
  - [`73a441e63908`](https://github.com/openshift/velero/commit/73a441e6390816da7b183231bbc3e38f43224675) refactor: Optimize VSC handle readiness polling for VSS backups
  - [`61d7512b0ec1`](https://github.com/openshift/velero/commit/61d7512b0ec12967b0221001edf54123605edda2) feat: Implement early frequent polling for CSI snapshots
  - [`ac3579f41d6b`](https://github.com/openshift/velero/commit/ac3579f41d6b7333b9163fccfe5fd45034412a96) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`7838c7aabffe`](https://github.com/openshift/velero/commit/7838c7aabffe96e31755b6b1945939679a391e59) UPSTREAM: <carry>: restore DefaultResourceModifierConfigMap field dropped during rebase
  - [`50842420d7ce`](https://github.com/openshift/velero/commit/50842420d7ce913f92759a862b594d719aa1a53e) UPSTREAM: <drop>: Updating go modules
  - [`bd5ff20b1307`](https://github.com/openshift/velero/commit/bd5ff20b130765a091f7c459d79cb9d765d258c2) UPSTREAM: <carry>: gofmt alignment fix for install package structs
  - [`9835db7cd88f`](https://github.com/openshift/velero/commit/9835db7cd88f1edee71881250111e6742fcc5c4e) Merge pull request #562 from oadp-rebasebot/rebase-bot-oadp-dev
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `56ba9c6f9c7f` → ``
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-dev): `35c7b5331189` → ``
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `20bfabbfc7a0` → `8961a5c645c9`
- :warning: could not resolve 2 internal dep(s)

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-dev): `31a3bfc20310` → `6f2798f88e67`
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `f2f8c5ed3c61` → `d4e20d753d1d`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `5ef912f438f6` → `9835db7cd88f`
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `30d2789aa138` → `8961a5c645c9`

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-dev): `d1bbb9d5d32f` → `630a96768a1a`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `2091b09b93bb` → `9835db7cd88f`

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
