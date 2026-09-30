# OADP Rebase Status: oadp-1.6

_Generated 2026-09-30 13:16 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/18 repos ready (22%)** | 14 errors

### :white_check_mark: Velero Tag Alignment

All 14 repos pinned at or after `v1.18.2-rc.2` (`c253c7fe37d7`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f3152) | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d506) | :white_check_mark: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f3152) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`4365110ccbf8`](https://github.com/openshift/velero/commit/4365110ccbf8) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d506) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f3152) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f3152) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f3152) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f3152) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ✅ | — | [rhel_9_golang_1.25](https://github.com/migtools/kopia/blob/oadp-1.6/konflux.Dockerfile) |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.17](https://github.com/filebrowser/filebrowser/tree/v2.63.17) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-09-30](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-09-30](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-09-30](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | [#95](https://github.com/migtools/kubevirt-velero-plugin/pull/95) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-09-30](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | [#318](https://github.com/openshift/hypershift-oadp-plugin/pull/318) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-09-30](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [#2471](https://github.com/openshift/oadp-operator/pull/2471) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-09-30](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [#176](https://github.com/openshift/velero-plugin-for-aws/pull/176) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-09-30](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [#117](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/117) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-09-30](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [#177](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/177) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-09-30](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [#177](https://github.com/openshift/velero-plugin-for-gcp/pull/177) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-09-30](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `33ae2d9f3152` → `8752b8364664`
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `33ae2d9f3152` → `8752b8364664`
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `4365110ccbf8` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`93b77b580c69`](https://github.com/openshift/velero/commit/93b77b580c69336aba9cb8cd4c17b9a78b3bbf6e) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d5068c3d8499894f7634517d856a8933) Merge pull request #575 from sseago/backup-queue-race
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `33ae2d9f3152` → `8752b8364664`
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `33ae2d9f3152` → `8752b8364664`
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `33ae2d9f3152` → `8752b8364664`
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `33ae2d9f3152` → `8752b8364664`
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [#388](https://github.com/migtools/oadp-non-admin/pull/388) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-09-30](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/2 | — | [2026-09-30](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [#242](https://github.com/migtools/kubevirt-datamover-controller/pull/242) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-09-30](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-09-30](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `c68880e533af` → `69dc60e69000`
  - [`6447355b61ee`](https://github.com/openshift/oadp-operator/commit/6447355b61eec8df0bfb5f2bdfe93575f279e213) test(e2e): pin MinIO to migtools Bitnami image
  - [`69dc60e69000`](https://github.com/openshift/oadp-operator/commit/69dc60e690007471c72723b53474b6a5bdae9933) Merge pull request #2470 from openshift-cherrypick-robot/cherry-pick-2469-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `4365110ccbf8` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`93b77b580c69`](https://github.com/openshift/velero/commit/93b77b580c69336aba9cb8cd4c17b9a78b3bbf6e) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d5068c3d8499894f7634517d856a8933) Merge pull request #575 from sseago/backup-queue-race
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `bec15527d506` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `4365110ccbf8` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`93b77b580c69`](https://github.com/openshift/velero/commit/93b77b580c69336aba9cb8cd4c17b9a78b3bbf6e) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d5068c3d8499894f7634517d856a8933) Merge pull request #575 from sseago/backup-queue-race
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `bec15527d506` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-09-30)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-09-30)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-09-30)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [#172](https://github.com/openshift/oadp-must-gather/pull/172) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/6 | — | [2026-09-30](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [#276](https://github.com/migtools/oadp-cli/pull/276) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 2/4 | — | [2026-09-30](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [#68](https://github.com/migtools/kubevirt-datamover-plugin/pull/68) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 1/2 | — | [2026-09-30](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `c68880e533af` → `69dc60e69000`
  - [`6447355b61ee`](https://github.com/openshift/oadp-operator/commit/6447355b61eec8df0bfb5f2bdfe93575f279e213) test(e2e): pin MinIO to migtools Bitnami image
  - [`69dc60e69000`](https://github.com/openshift/oadp-operator/commit/69dc60e690007471c72723b53474b6a5bdae9933) Merge pull request #2470 from openshift-cherrypick-robot/cherry-pick-2469-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `4365110ccbf8` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`93b77b580c69`](https://github.com/openshift/velero/commit/93b77b580c69336aba9cb8cd4c17b9a78b3bbf6e) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d5068c3d8499894f7634517d856a8933) Merge pull request #575 from sseago/backup-queue-race
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `4365110ccbf8` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`93b77b580c69`](https://github.com/openshift/velero/commit/93b77b580c69336aba9cb8cd4c17b9a78b3bbf6e) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d5068c3d8499894f7634517d856a8933) Merge pull request #575 from sseago/backup-queue-race
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `c68880e533af` → `69dc60e69000`
  - [`6447355b61ee`](https://github.com/openshift/oadp-operator/commit/6447355b61eec8df0bfb5f2bdfe93575f279e213) test(e2e): pin MinIO to migtools Bitnami image
  - [`69dc60e69000`](https://github.com/openshift/oadp-operator/commit/69dc60e690007471c72723b53474b6a5bdae9933) Merge pull request #2470 from openshift-cherrypick-robot/cherry-pick-2469-to-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `4365110ccbf8` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`93b77b580c69`](https://github.com/openshift/velero/commit/93b77b580c69336aba9cb8cd4c17b9a78b3bbf6e) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d5068c3d8499894f7634517d856a8933) Merge pull request #575 from sseago/backup-queue-race
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `4365110ccbf8` → `8752b8364664`
  - [`50e0626c6e2f`](https://github.com/openshift/velero/commit/50e0626c6e2f891e15cce61dc1ff6732df457e56) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`aaafb4c5d634`](https://github.com/openshift/velero/commit/aaafb4c5d6342efb16ca1d84d4454493f3467d51) Rename changelog to match backport PR #10539
  - [`c3a88cfb9b4b`](https://github.com/openshift/velero/commit/c3a88cfb9b4b54988ba746e73b6cbb8aa063b9c9) Merge pull request #10539 from velero-io/backport-10521-to-release-1.18
  - [`903e441667c6`](https://github.com/openshift/velero/commit/903e441667c63e66afd30bdb8d46899124c0767f) Pin e2e third-party clones to reviewed commits
  - [`9b70b5cdfaf2`](https://github.com/openshift/velero/commit/9b70b5cdfaf2aaf45a1e7a8dc6193e154aa96062) Merge pull request #10567 from redhat-chai-bot/cherry-pick/10141-release-1.18
  - [`fdf3c30df4f9`](https://github.com/openshift/velero/commit/fdf3c30df4f9991855dc0b8681eda5d370b0f9b1) Fix CVEs for v1.18.4
  - [`2082609e8f5a`](https://github.com/openshift/velero/commit/2082609e8f5abb057df7164641344602c8c26f9c) Merge pull request #10569 from blackpiglet/jxun/fix_cve_for_1.18.4
  - [`0ebe0c8d3652`](https://github.com/openshift/velero/commit/0ebe0c8d365241a6b76af5cafb0092ab3c9ccf52) add 1.18.4 changelog
  - [`4ee1e79a7aed`](https://github.com/openshift/velero/commit/4ee1e79a7aed367fd9b767b8219ec65bd0c96892) Merge pull request #10577 from Lyndon-Li/release-1.18
  - [`93b77b580c69`](https://github.com/openshift/velero/commit/93b77b580c69336aba9cb8cd4c17b9a78b3bbf6e) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`bec15527d506`](https://github.com/openshift/velero/commit/bec15527d5068c3d8499894f7634517d856a8933) Merge pull request #575 from sseago/backup-queue-race
  - [`0cbb99fd4448`](https://github.com/openshift/velero/commit/0cbb99fd44483f78875a99950dd334fcb70f3866) merge upstream/v1.18.4 into oadp-1.6
  - [`6e7728e476fd`](https://github.com/openshift/velero/commit/6e7728e476fd9c738d82ca7cc2c769450c41b5cc) skip subresource in resource discovery (#6688)
  - [`c5c831404f3b`](https://github.com/openshift/velero/commit/c5c831404f3b308838a995e384dcbf6fa911f615) fix issue 6753
  - [`9ec794561974`](https://github.com/openshift/velero/commit/9ec794561974e4a9f8160f6f3dbdf5906729f3a9) Update restore controller logic for restore deletion (#6761)
  - [`ba6604b1849e`](https://github.com/openshift/velero/commit/ba6604b1849e86e32d42ac856f3d6f4a519c6e1a) Fix #6752: add namespace exclude check.
  - [`008c09aa952e`](https://github.com/openshift/velero/commit/008c09aa952eda471f5fdd36fcaf3a003f0a627d) add csi snapshot data movement doc
  - [`e64e090bd5d7`](https://github.com/openshift/velero/commit/e64e090bd5d7ded0cc58fcc169e71d8be8e9aff4) Modify changelogs for v1.12
  - [`99667a8939a7`](https://github.com/openshift/velero/commit/99667a8939a7fa46bfada2c1ff74e8c7799014fa) issue 6786:always delete VSC regardless of the deletion policy
  - [`65f4554616d9`](https://github.com/openshift/velero/commit/65f4554616d92329056315c010b72871edf4d4a5) issue: move plugin depdending podvolume functions to util pkg
  - [`55560bc97290`](https://github.com/openshift/velero/commit/55560bc9729069a73a42b1967c0a2d17d854ee92) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`fc6cffb21de1`](https://github.com/openshift/velero/commit/fc6cffb21de1cc17df28ccaf4e68b5be5e26dd16) changelog
  - [`ddc1259a6b06`](https://github.com/openshift/velero/commit/ddc1259a6b06a67effce3670a6e3abd7fb154a3a) Add support for block volumes (#6680) (#6897)
  - [`b66eda1bdcd4`](https://github.com/openshift/velero/commit/b66eda1bdcd4dd6547d4d785e375f551d9dba287) Replace the base image with paketobuildpacks image
  - [`62534cf3174c`](https://github.com/openshift/velero/commit/62534cf3174c9398ac0f5f2f93dbffbef72a0514) issue 6734: spread backup pod evenly
  - [`3dc31b4df076`](https://github.com/openshift/velero/commit/3dc31b4df076d4f7bfd59f80a47843abdaa7c2f3) Add doc links for new features to release note
  - [`030caa269550`](https://github.com/openshift/velero/commit/030caa26955063fe32f9a5f8c0a7e19cd66aec1e) fix issue 6647
  - [`0124fc3cd880`](https://github.com/openshift/velero/commit/0124fc3cd88002a808d45edb03d282c66ebc2baf) Perf improvements for existing resource restore
  - [`3a4620044229`](https://github.com/openshift/velero/commit/3a46200442293f189ea2674a1d52339d092f850b) issue #6807: Retry failed create when using generateName
  - [`ca29af6c53e0`](https://github.com/openshift/velero/commit/ca29af6c53e0fb4005cd475c5f9a4a2b20d0d08b) Import auth provider plugins
  - [`16842b65ef1a`](https://github.com/openshift/velero/commit/16842b65ef1a2a8caf8a03524d32c4762c1b7402) Add v1.12.1 changelog
  - [`202398159b34`](https://github.com/openshift/velero/commit/202398159b342d909604d60c23f99088ad5273cf) Make Windows build skip BlockMode code.
  - [`43d84cbc78ea`](https://github.com/openshift/velero/commit/43d84cbc78ea63b4e5817776258453498cce06ab) udmrepo use region specified in BSL when s3URL is empty
  - [`8d22181a23d4`](https://github.com/openshift/velero/commit/8d22181a23d4ef31b42bbe59fbb2fc82f170f067) Change v1.12.1 changelog
  - [`1abeda824337`](https://github.com/openshift/velero/commit/1abeda824337707f64690f5a827209c261f366f8) Dockerfile.ubi/travis local files
  - [`c770a51c1ad8`](https://github.com/openshift/velero/commit/c770a51c1ad887c47ba317b278a620d767fdeaf1) Add BZ + Publish automation to repo (#82)
  - [`fb66e337794e`](https://github.com/openshift/velero/commit/fb66e337794eb5fdd90f38bb1e9a0702051061b2) remove dependabot config from fork
  - [`2239b9e9e4ee`](https://github.com/openshift/velero/commit/2239b9e9e4eefd782e62bd8580387df11a37381b) Create Makefile.prow
  - [`736e6f5a2ab4`](https://github.com/openshift/velero/commit/736e6f5a2ab4b27300bbe5a0d93cc01f15d461aa) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00c80da3d056`](https://github.com/openshift/velero/commit/00c80da3d056974775e5084c4793145f686d13d9) build velero-helper binary for datamover pod
  - [`fc6fe7a1955d`](https://github.com/openshift/velero/commit/fc6fe7a1955d8957f533dce415ab9e362b18a26e) restore: Use warning when Create IsAlreadyExist and Get error
  - [`41a1ab4d52d9`](https://github.com/openshift/velero/commit/41a1ab4d52d9330e3be9737eac415545ee41d06d) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`f020724703a8`](https://github.com/openshift/velero/commit/f020724703a88f6ee116bfbedcb8f779750705ae) use ubi9-latest to build
  - [`75e321e37f59`](https://github.com/openshift/velero/commit/75e321e37f5940b4add08f7efd6532032c015030) OADP-4225: add tzdata to Dockerfile.ubi
  - [`d60ef470b2b4`](https://github.com/openshift/velero/commit/d60ef470b2b42313498b02d6647077898f4575a8) fix: CI (#316)
  - [`026f71787edd`](https://github.com/openshift/velero/commit/026f71787edd9397c58a6cf5c48d1d593ca306d5) fix: ARM images (#332)
  - [`ecaba6e39051`](https://github.com/openshift/velero/commit/ecaba6e39051b9347acf9cf2cb623945ac958c22) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`42f12d582d39`](https://github.com/openshift/velero/commit/42f12d582d397a6aed5073e69197fd9c0efefe3d) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`b41f7a890cff`](https://github.com/openshift/velero/commit/b41f7a890cff631e082151c859f261bfc817fc42) Downstream only: Rework of Makefile and incusion of lint
  - [`dd2d30922f9e`](https://github.com/openshift/velero/commit/dd2d30922f9e1e4f4538e40f2123e7fdb4776fe4) Downstream only - fix lint error in downtream change (#343)
  - [`750022d4eaf0`](https://github.com/openshift/velero/commit/750022d4eaf07e1da5be753cc95fdc3009c1a885) run oadp-operator e2e test from the velero repo (#353)
  - [`d9a74e2c94fe`](https://github.com/openshift/velero/commit/d9a74e2c94fe406d1b00a0c1f125ebaf3ad20194) DS Owners
  - [`b518dea9f5cc`](https://github.com/openshift/velero/commit/b518dea9f5cc391f8d2e91f5a39bf3fe8ba7db32) updated controller-gen version
  - [`79d927a1c123`](https://github.com/openshift/velero/commit/79d927a1c123f7d857af36ac4fb3c50cc12c6fd7) Include velero-restore-helper binary in velero image (#374)
  - [`3f24638a268f`](https://github.com/openshift/velero/commit/3f24638a268fd0fa90eeae9f3872c6bcb8d98038) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`2c0a6f002e47`](https://github.com/openshift/velero/commit/2c0a6f002e4758d9078fe3c73b001201331a2b73) UPSTREAM: <drop>: Updating go modules
  - [`cd2102bb8251`](https://github.com/openshift/velero/commit/cd2102bb82511ff04e98ed098baedb82e1690a48) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`9a0c23519e2c`](https://github.com/openshift/velero/commit/9a0c23519e2c07e5730a090d64a0554292d9294d) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`cf910d1f2be7`](https://github.com/openshift/velero/commit/cf910d1f2be7c3da7039016abff7986fb49c3220) UPSTREAM: <drop>: Updating go modules
  - [`4590a1531a4b`](https://github.com/openshift/velero/commit/4590a1531a4b52c2418d800ba6c97c444b81ffe4) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`179751a83c45`](https://github.com/openshift/velero/commit/179751a83c458223435302f9292881ab1770f883) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4acdd69f83a3`](https://github.com/openshift/velero/commit/4acdd69f83a385230fd5b76924e8457fd1fbc8e4) add konflux.Dockerfile to oadp-1.6
  - [`23a0996abd80`](https://github.com/openshift/velero/commit/23a0996abd800095fc6476b66f29b7262db0309e) update velero version to 1.18.0
  - [`2fa32e443379`](https://github.com/openshift/velero/commit/2fa32e4433799514c51ef4fd730bbbc5d71d7d41) UPSTREAM: <drop>: Updating go modules
  - [`ac077433a733`](https://github.com/openshift/velero/commit/ac077433a73365e64d9b0bc312abccc78857ba57) UPSTREAM: <drop>: Updating go modules
  - [`b026725ec431`](https://github.com/openshift/velero/commit/b026725ec43135b5d9a939e4cb22fc5c31be1f8e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`a95b6a334790`](https://github.com/openshift/velero/commit/a95b6a334790ea3dceb10ff78dc25fb6e5d6f431) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`1c0072aaa300`](https://github.com/openshift/velero/commit/1c0072aaa300223976e635144dbff473045c7cac) UPSTREAM: <drop>: Updating go modules
  - [`f1ed541d6098`](https://github.com/openshift/velero/commit/f1ed541d60986f767ea21494b0dc2a6aa3752086) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`68b96897f288`](https://github.com/openshift/velero/commit/68b96897f288f53ee80f2d72d3d67ab5c23daaa6) UPSTREAM: <drop>: Updating go modules
  - [`560880042155`](https://github.com/openshift/velero/commit/560880042155c3f9ffc95377118d9b7a419f82fd) Fix CSI snapshot rate limiter context deadline errors
  - [`da0ec8ede517`](https://github.com/openshift/velero/commit/da0ec8ede51758cc1113aedd81258e8264fc2710) Fix backup performance regression with includedNamespaces ["*"]
  - [`9814ef79e76c`](https://github.com/openshift/velero/commit/9814ef79e76ccc07b0b17b991deb0353ba218c4d) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`b49f50954784`](https://github.com/openshift/velero/commit/b49f5095478475411d3fe776b4016fb29457c366) UPSTREAM: <drop>: Updating go modules
  - [`aa4e9f6ae3a0`](https://github.com/openshift/velero/commit/aa4e9f6ae3a0a2d7eafc026a63f76553426b2528) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`7c4f4b72b764`](https://github.com/openshift/velero/commit/7c4f4b72b76451b092e7f6e2d04c961669da4744) Fail fast when golangci-lint version extraction returns empty
  - [`34c81eea10e3`](https://github.com/openshift/velero/commit/34c81eea10e3476d625980b0a5585c3e8281ee87) Add joeavaikath to OWNERS
  - [`72c0e840c38d`](https://github.com/openshift/velero/commit/72c0e840c38d3a7c9fe79dce9c5d867a63cdebf2) UPSTREAM: <drop>: Updating go modules
  - [`ca5386618e7c`](https://github.com/openshift/velero/commit/ca5386618e7c759dc7c83bdb03a211a322323308) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`a9d2ff99a69c`](https://github.com/openshift/velero/commit/a9d2ff99a69cdaa086b1f4ad32d04279c8e39b47) Remove inactive users from OWNERS
  - [`90fb19408847`](https://github.com/openshift/velero/commit/90fb194088476f284b30b75f8168ae72c930aa49) UPSTREAM: <drop>: Updating go modules
  - [`505a48654ced`](https://github.com/openshift/velero/commit/505a48654cedd75225397db5e9edaa5be65e2ed0) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`7e6147dd2116`](https://github.com/openshift/velero/commit/7e6147dd21166f6d9078849e4c98884fbd40b49e) ci: gate changelog check to upstream repo on oadp-1.6
  - [`c9c0ce5f094b`](https://github.com/openshift/velero/commit/c9c0ce5f094b67117b9412600e771e40a7aba362) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`c6069b4f7ed8`](https://github.com/openshift/velero/commit/c6069b4f7ed803e697a7ed11f3b73ed884cea27a) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`36299db4267f`](https://github.com/openshift/velero/commit/36299db4267f3b6061d6b954c72ab95824fc0368) Add PrasadJoshi12 as approver and reviewer
  - [`22fd609c326b`](https://github.com/openshift/velero/commit/22fd609c326b845e0e87f41a92bc98e0da070d63) UPSTREAM: <drop>: Updating go modules
  - [`aac8cefe4ed6`](https://github.com/openshift/velero/commit/aac8cefe4ed6db35a2184b81625d74d79220b9a1) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`d0bcd64c2a0e`](https://github.com/openshift/velero/commit/d0bcd64c2a0ee4e8764177c70c3918d9e0126608) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`6498b45b2bdd`](https://github.com/openshift/velero/commit/6498b45b2bdde1d00050452298f2c4659985e5ba) Fix 1 CVEs
  - [`4493162980ae`](https://github.com/openshift/velero/commit/4493162980ae960ba03f875d0e061c9a554ef308) UPSTREAM: <drop>: Updating go modules
  - [`825718de19e9`](https://github.com/openshift/velero/commit/825718de19e9aab6b91adcd0cb9a382752941b33) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`e245cffa992d`](https://github.com/openshift/velero/commit/e245cffa992df60192b5ad7aa9efddb7a00884b6) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`33ae2d9f3152`](https://github.com/openshift/velero/commit/33ae2d9f31520454cd44fa691719e3ded94fc3d7) Merge pull request #584 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`a841b5ac2e8e`](https://github.com/openshift/velero/commit/a841b5ac2e8ec6daec71d7cbc5258e643228cf87) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`12d3832cf961`](https://github.com/openshift/velero/commit/12d3832cf961121774284ecb0a282cc412fc468f) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`8752b8364664`](https://github.com/openshift/velero/commit/8752b8364664f5a2c8cdd01c388e1ecd71587088) Merge pull request #586 from shubham-pampattiwar/vgs-multiversion-oadp-1.6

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
