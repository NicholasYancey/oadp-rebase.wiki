# OADP Rebase Status: oadp-1.6

_Generated 2026-09-04 00:39 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**13/18 repos ready (72%)** | 5 errors

### :white_check_mark: Velero Tag Alignment

All 14 repos pinned at or after `v1.18.2-rc.2` (`c253c7fe37d7`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba58) | :white_check_mark: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba58) | :white_check_mark: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba58) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc18) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f76121) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.17](https://github.com/filebrowser/filebrowser/tree/v2.63.17) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-09-04](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-09-04](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-09-04](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (6/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | ✅ | [2026-09-04](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.26](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 1/1 | — | [2026-09-04](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-09-04](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | ✅ | [2026-09-04](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | — | [2026-09-04](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | ✅ | [2026-09-04](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [#165](https://github.com/openshift/velero-plugin-for-gcp/pull/165) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-09-04](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b7b4cdc9cc18` → `2561b5f76121`
  - [`25402b620981`](https://github.com/openshift/velero/commit/25402b6209817369f26d906b0a9147d7113eba23) [1.18] Deprecate inactive maintained packages (#9912)
  - [`b198a352f167`](https://github.com/openshift/velero/commit/b198a352f1672f0aeac751f905e5a15759dbcb9b) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`6eaceb8ae162`](https://github.com/openshift/velero/commit/6eaceb8ae162be4386a8ac25d09cd3225ecc6930) Merge pull request #545 from PrasadJoshi12/oadp-1.6-velero-v1.18.2-rc.2
  - [`89e8642d3d92`](https://github.com/openshift/velero/commit/89e8642d3d921aae36cc26f2b59c959c1ecf4420) Fix PodVolumeBackup metadata loss on fs-backup timeout (#9995)
  - [`ef2eb6f78a41`](https://github.com/openshift/velero/commit/ef2eb6f78a41ec9b7e0ff1ba61003679527a0d79) Fix changelog filename for cherry-pick PR #9999
  - [`2fcac2285bf2`](https://github.com/openshift/velero/commit/2fcac2285bf2fe15d76be4a16089f007fccadfe8) Merge pull request #9999 from shubham-pampattiwar/cherry-pick-9995-release-1.18
  - [`a5d55474cc24`](https://github.com/openshift/velero/commit/a5d55474cc24c8f330111c8aa8017efb386b735c) Add maintainers as code owners (#9998) (#10002)
  - [`81f7a2457259`](https://github.com/openshift/velero/commit/81f7a2457259b575ef973b73889fe059c56f2286) Merge pull request #9783 from adam-jian-zhang/backup-filter-design
  - [`0fd77fd04c00`](https://github.com/openshift/velero/commit/0fd77fd04c009551e6efa2983e0e8cae1668b5fb) Merge pull request #9821 from adam-jian-zhang/enhance-backup-filters-interface
  - [`38a2ebf175bf`](https://github.com/openshift/velero/commit/38a2ebf175bfaaa39d17ad5be76c0fc3e6cafa3d) Merge pull request #9840 from adam-jian-zhang/legacy_filters_incompatibility_validation
  - [`fe7a7456f601`](https://github.com/openshift/velero/commit/fe7a7456f601acb52947b2fb16ae297941d7a256) Merge pull request #9847 from adam-jian-zhang/cluster-scoped-filter-policy-validation
  - [`385ac961e5c2`](https://github.com/openshift/velero/commit/385ac961e5c2a21960aaa82030669aaf9d4ff836) Merge pull request #9848 from adam-jian-zhang/namespaced-filter-policies-validation
  - [`837c085ea47d`](https://github.com/openshift/velero/commit/837c085ea47da9f284d9fe85f5502f3f2a65413e) Merge pull request #9880 from adam-jian-zhang/backup-filters-core
  - [`78647768c444`](https://github.com/openshift/velero/commit/78647768c4442f5e5c226e119d367777d21d9046) Merge pull request #9881 from adam-jian-zhang/backup-filters-cli
  - [`0af087c19a17`](https://github.com/openshift/velero/commit/0af087c19a17bdf973515589831af3b4ee7b678c) Merge pull request #9908 from adam-jian-zhang/cache-ns-filter-lookup
  - [`72b2fb2dc06d`](https://github.com/openshift/velero/commit/72b2fb2dc06d420a37fa9ba85ccd2eabd6237768) add change logs
  - [`8e6fb316a2ed`](https://github.com/openshift/velero/commit/8e6fb316a2edfcc1cfe6bc9ea1b8e31afa857cee) Merge pull request #10011 from adam-jian-zhang/fine-grained-backup-filters-for-1.18
  - [`2190f8795027`](https://github.com/openshift/velero/commit/2190f8795027a176dbb905842f98078860a24f31) docs(volume-policy): propose PVC volume mode and access mode criteria
  - [`97a0375a8d2e`](https://github.com/openshift/velero/commit/97a0375a8d2efda7ca412f9589f8bcb048b9d3a2) feat(resourcepolicies): support PVC volume mode and access mode matching
  - [`9cc2a4979192`](https://github.com/openshift/velero/commit/9cc2a4979192954d9e12a739a9c17e1e393a9024) Design for global volume policies
  - [`f28850e11734`](https://github.com/openshift/velero/commit/f28850e11734aca38a2d642ef3c9017963790410) feat(backup): add global backup volume policies
  - [`5675a744d9a4`](https://github.com/openshift/velero/commit/5675a744d9a4deeeeb4043bf431dfd0ca36da351) Merge pull request #10012 from chlins/cp/global-policy
  - [`3ecec1fd820a`](https://github.com/openshift/velero/commit/3ecec1fd820ae344ec1dc92347a263059579e1f2) restore filter enhancement (#9924)
  - [`6e3f613904db`](https://github.com/openshift/velero/commit/6e3f613904dbe0c8d08eec0ef8f89cdd17825d7f) Merge pull request #9939 from adam-jian-zhang/resource_policy_for_restore
  - [`6b34d9bf95fc`](https://github.com/openshift/velero/commit/6b34d9bf95fc7d41bca83477c8cac20f581d6c77) Merge pull request #9946 from adam-jian-zhang/restore_filters_via_resource_policy
  - [`e3bfce3697db`](https://github.com/openshift/velero/commit/e3bfce3697dbce61e686e57f0746effa0da12e35) add cli for create/view restore resource policies (#9966)
  - [`fdc22a921724`](https://github.com/openshift/velero/commit/fdc22a9217240cb0d0719a7f3df12014c9b247f3) Merge pull request #9989 from adam-jian-zhang/fix-globalExcludes-lookup
  - [`042f49005dd0`](https://github.com/openshift/velero/commit/042f49005dd027af99c2817511f4e8f24e419c2f) consolidated change logs
  - [`99a8590b17ce`](https://github.com/openshift/velero/commit/99a8590b17ceff6e5005fceb237b400656d76f7b) Merge pull request #10015 from adam-jian-zhang/fine-grained-restore-filters-for-1.18
  - [`16f0df492a18`](https://github.com/openshift/velero/commit/16f0df492a18f30d9d13908fb935842db55b4f67) issue 9997: cancel ongoing PVB on timeout (#10039)
  - [`202778a386cc`](https://github.com/openshift/velero/commit/202778a386cc8fa0c1f56ce4a97b0b1644fd1550) Prioritize exact namespace match in restore (#10033)
  - [`893000a36984`](https://github.com/openshift/velero/commit/893000a36984455b931bf37e30f4219b69044c69) update changelog id to match PR
  - [`bf0ad2949de0`](https://github.com/openshift/velero/commit/bf0ad2949de0c8a7f6ca9276406eaa0518498193) Merge pull request #10052 from adam-jian-zhang/prioritize-exact-ns-match-for-1.18
  - [`ad0f74ee9dee`](https://github.com/openshift/velero/commit/ad0f74ee9deed646c150e8acf0c2ee5dbbe9f0c5) [Cherry-pick]Set based label selectors for 1.18 (#10072)
  - [`8b761803ff3e`](https://github.com/openshift/velero/commit/8b761803ff3e743bcc14f7d5657585eb817bb9ff) [Cherry-Pick] RIA MustInclude annotation and VSC fix for 1.18 (#10101)
  - [`03fc5aa51e53`](https://github.com/openshift/velero/commit/03fc5aa51e53e830df6b93b70ad8192a9b89e1da) Remove inactive users from OWNERS
  - [`9bb8423aba58`](https://github.com/openshift/velero/commit/9bb8423aba5857ce97e53e1d229ca4c79258281b) Merge pull request #558 from redhat-chai-bot/remove-inactive-owners-oadp-1.6
  - [`101496d5a3bd`](https://github.com/openshift/velero/commit/101496d5a3bd9c573fdc3c2ef9499a82f620ae0a) add documentation for fine-grained restore filters
  - [`e41322700993`](https://github.com/openshift/velero/commit/e41322700993a777e1eb1d836038641d9f28fa40) Merge pull request #10164 from adam-jian-zhang/restore-filters-guide-for-1.18
  - [`4e19118e04d1`](https://github.com/openshift/velero/commit/4e19118e04d167703e66ed8462e1b0a7d12c1633) 1.18: Backport #10047: Fix restore-wait init container ignoring pod-level securityContext (#10224)
  - [`843a3b4696ee`](https://github.com/openshift/velero/commit/843a3b4696ee6de07ada00d36df455d954349903) Backport typo fixes from #10192 (#10222)
  - [`636be631a47d`](https://github.com/openshift/velero/commit/636be631a47db220c783d8283c96026dd8aebccd) Backport #10250: fix pvr deadlock
  - [`d469d8112541`](https://github.com/openshift/velero/commit/d469d81125418e88afee1103f67c0faf39bb9735) Add changelog for release 10263
  - [`2454335c80a4`](https://github.com/openshift/velero/commit/2454335c80a4a5df3353c9a8b00ea724e302a77b) Merge pull request #10263 from velero-io/copilot/backport-10250
  - [`3872b039bb30`](https://github.com/openshift/velero/commit/3872b039bb3083b716143254b50b523b046916ef) Remove PVC and PV inclusion check during creating PVR.
  - [`ffe6cffe3769`](https://github.com/openshift/velero/commit/ffe6cffe376907fcbcd001dc5ef89dba3ecf7c02) Merge pull request #10319 from blackpiglet/jxun/1.18_remove_pvc_pv_check_for_pvr_creation
  - [`7922bb33c24d`](https://github.com/openshift/velero/commit/7922bb33c24de2d198cb5bcb66626cd645fac48f) Support copying namespace-scoped secrets/configmaps for backup and restore PVC provisioning
  - [`cda5aab24dd6`](https://github.com/openshift/velero/commit/cda5aab24dd6011107015b2e3c71edf9256040ad) Merge pull request #10335 from shubham-pampattiwar/cherry-pick/9920-release-1.18
  - [`25a2a449cb46`](https://github.com/openshift/velero/commit/25a2a449cb4672a1eb3cb45eb4854e9207c7eba9) Only sync finished backups from object storage (#10347)
  - [`61a4cdd09cf3`](https://github.com/openshift/velero/commit/61a4cdd09cf3e91373acaf88e4df1e7dc28e831f) fix repo connection contest of the two repositories with the same storage type
  - [`301ed14dbdec`](https://github.com/openshift/velero/commit/301ed14dbdec217947ef94e0181cc53498e4c535) Fix e2e kind matrix misparsing pre-release node tags (#10359) (#10378)
  - [`27453d2dc504`](https://github.com/openshift/velero/commit/27453d2dc504e4f8a15aa7d369a5d4091083b15c) Merge branch 'release-1.18' into release-1.18
  - [`b6c763badfe8`](https://github.com/openshift/velero/commit/b6c763badfe8a6c470501b72c9d3ec10bb70a7d4) Merge pull request #10377 from Lyndon-Li/release-1.18
  - [`ec1a1d7d1895`](https://github.com/openshift/velero/commit/ec1a1d7d18956c93ade5fbfda3d524a33c176765) Avoid io.ReadAll in buildFinalTarball() (#10311) (#10387)
  - [`651e74097719`](https://github.com/openshift/velero/commit/651e740977196e3ba148b3fe55c9f70f4a87c2a2) Avoid duplicated InitContainer names generated in velero install CLI.
  - [`882d409195f7`](https://github.com/openshift/velero/commit/882d409195f759dcf2f89887312e632d981c0e6e) Merge pull request #10396 from blackpiglet/jxun/1.18_resolve_duplicate_initCotainer_name
  - [`3cd1a6947e94`](https://github.com/openshift/velero/commit/3cd1a6947e94f1c6c6af64d9574328f17633d4c3) fix log format string mismatches that produce wrong or mangled output (#10370)
  - [`827c6e3bcd2a`](https://github.com/openshift/velero/commit/827c6e3bcd2abddbdb99b94ab6ad1466d3d1d539) Create changelog entry for release 10392-samay43
  - [`7770a0884e0b`](https://github.com/openshift/velero/commit/7770a0884e0bdc423b405717c9528de6be2436d7) [cherry-pick release-1.18] Fast-fail backup when built-in data mover has no running node-agent (#10360)
  - [`a171687dd75e`](https://github.com/openshift/velero/commit/a171687dd75e2ebc81562b946a164c442d8110ad) fix node agent rediness check issue
  - [`e21fd918c471`](https://github.com/openshift/velero/commit/e21fd918c47145ce5047dcbcde335123fcf41515) chore(deps): bump golang.org/x libs to fix CVEs (release-1.18)
  - [`ba3d50ff7abe`](https://github.com/openshift/velero/commit/ba3d50ff7abe2b616d507b953b8a91d85f5808e9) Merge pull request #10405 from Joeavaikath/backport-10397-release-1.18
  - [`793f4d62d6b4`](https://github.com/openshift/velero/commit/793f4d62d6b41a3f3815d716653a3f44071ee57a) Merge branch 'release-1.18' into cherry-pick/10402-release-1.18
  - [`8ee1cf013789`](https://github.com/openshift/velero/commit/8ee1cf0137897de8626072acdcfbbe0bb2a71fe5) Merge pull request #10408 from Joeavaikath/cherry-pick/10402-release-1.18
  - [`3e55988c5663`](https://github.com/openshift/velero/commit/3e55988c566330dae0cbe3c3613475b729eb3b84) Fix LoadAffinity mutation accumulating OS node selector terms (#10342)
  - [`cd5f8064a6d7`](https://github.com/openshift/velero/commit/cd5f8064a6d781fc6c63c7e0b499aceb41b97ad7) Apply remaining changes
  - [`46cd67c8a279`](https://github.com/openshift/velero/commit/46cd67c8a2792b7f5051d59299dd308a885e9916) Add new changelog for unreleased updates
  - [`3f4415d16f1f`](https://github.com/openshift/velero/commit/3f4415d16f1fb508d8e016c1120bdee0d71c9274) Fix go.sum: restore checksum entries needed by go.mod
  - [`2b49e8e0ce4f`](https://github.com/openshift/velero/commit/2b49e8e0ce4f82236bd608cf10ebfbb57ec904d7) Validate kind node tags before adding to e2e test matrix (#10407)
  - [`cedd89affff3`](https://github.com/openshift/velero/commit/cedd89affff3c8f400bee23ab644db459c308937) Merge branch 'release-1.18' into copilot/backport-10342
  - [`02dd30a9009d`](https://github.com/openshift/velero/commit/02dd30a9009d71c11a15ecf5e6c7072bc9dc266b) Merge pull request #10348 from velero-io/copilot/backport-10342
  - [`79f6249110f9`](https://github.com/openshift/velero/commit/79f6249110f9b776787f3ff646c878ca058b0245) Bump google.golang.org/grpc to v1.82.1 to fix CVE
  - [`2b8da49df1d2`](https://github.com/openshift/velero/commit/2b8da49df1d2703e9d0a0872f6a90c0f99326f42) Bump dependencies in restic patch to fix CVEs
  - [`32db61415442`](https://github.com/openshift/velero/commit/32db61415442670fd915e4ef2d53c3a8b8d3a9d4) Bump base images and Go version to fix CVEs
  - [`69dbce1fea5b`](https://github.com/openshift/velero/commit/69dbce1fea5be8430b32486aad7849fee6cf5bdd) Delete Requeue from ctrl.Result, because Requeue is deprecated by controller-runtime.
  - [`438942cc55e3`](https://github.com/openshift/velero/commit/438942cc55e35bb2f18aebbc8ae535fbd53e35c3) Merge pull request #10420 from blackpiglet/jxun/fix_cves_for_1.18.3
  - [`c205acd54b34`](https://github.com/openshift/velero/commit/c205acd54b3473298e11e5acf513a76245abbd0f) Merge branch 'release-1.18' into backport-10370-to-release-1.18
  - [`e2610c78607f`](https://github.com/openshift/velero/commit/e2610c78607f8ae13d7cef0fdac7656af8309ad4) Merge pull request #10392 from velero-io/backport-10370-to-release-1.18
  - [`ddbd646eb715`](https://github.com/openshift/velero/commit/ddbd646eb715659b9898d64011a5d0764901a7c6) [Backport release-1.18] fix(restore_finalizer): bound WaitRestoreExecHook poll with resourceT… (#10394)
  - [`b521c555cd7c`](https://github.com/openshift/velero/commit/b521c555cd7c8b11176aa773402e978866bb0bee) 1.18: #9795: Skip DeleteSnapshot when ProviderSnapshotID is empty (#10381)
  - [`3f70a01dfad8`](https://github.com/openshift/velero/commit/3f70a01dfad81505c5f204a2d58601d70a045955) add 1.18.3 changelog
  - [`6e8f61c35f5c`](https://github.com/openshift/velero/commit/6e8f61c35f5cecd388f395c0dcd51456270a621a) Merge pull request #10450 from Lyndon-Li/release-1.18
  - [`846df4162cc1`](https://github.com/openshift/velero/commit/846df4162cc155affe1f1edf55f8d8ae3c4d323d) merge upstream/v1.18.3-rc.1 into oadp-1.6
  - [`4f799e20b7c8`](https://github.com/openshift/velero/commit/4f799e20b7c839900cb45c59df00bf20c663105b) skip subresource in resource discovery (#6688)
  - [`e939ea032aad`](https://github.com/openshift/velero/commit/e939ea032aadeff5b0bfff4e512264fedc5c6d77) fix issue 6753
  - [`ae185bc5f05d`](https://github.com/openshift/velero/commit/ae185bc5f05da51b4413f94c3b3126e1ed597410) Update restore controller logic for restore deletion (#6761)
  - [`64515804ab18`](https://github.com/openshift/velero/commit/64515804ab18a6744249018d8e9d84d23d717c53) Fix #6752: add namespace exclude check.
  - [`1ef1a6a1213a`](https://github.com/openshift/velero/commit/1ef1a6a1213a69ede8f77ae400196bb1a9f7815b) add csi snapshot data movement doc
  - [`573521db54f1`](https://github.com/openshift/velero/commit/573521db54f140a163762ded050f69c274001cd3) Modify changelogs for v1.12
  - [`f410c0ac69f3`](https://github.com/openshift/velero/commit/f410c0ac69f3a238243db74ed706a3663f1b6d80) issue 6786:always delete VSC regardless of the deletion policy
  - [`f6ceaa63885a`](https://github.com/openshift/velero/commit/f6ceaa63885a7a8dcaf659f8d946ff25450c5953) issue: move plugin depdending podvolume functions to util pkg
  - [`88bebc8d379a`](https://github.com/openshift/velero/commit/88bebc8d379a2b562c7bb356cab0f1fcdae17690) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`5bb097f05a75`](https://github.com/openshift/velero/commit/5bb097f05a75b1b57693591584e7eb6b2ffb055c) changelog
  - [`e933a512fc68`](https://github.com/openshift/velero/commit/e933a512fc6874f87f0b65dbf160be4464729df8) Add support for block volumes (#6680) (#6897)
  - [`e37b0bab1170`](https://github.com/openshift/velero/commit/e37b0bab1170c32675bb07228e5d0de5b3ad21b4) Replace the base image with paketobuildpacks image
  - [`0679fb893587`](https://github.com/openshift/velero/commit/0679fb8935874e207c97eb29ecc09d3bc17dd638) issue 6734: spread backup pod evenly
  - [`dc3d6da9d591`](https://github.com/openshift/velero/commit/dc3d6da9d59134cae06d3b94fa9d7502cc8dfd82) Add doc links for new features to release note
  - [`7cb083f0e08c`](https://github.com/openshift/velero/commit/7cb083f0e08cefd4035daf6d9f6e78425b9e91ff) fix issue 6647
  - [`28fbac5f1442`](https://github.com/openshift/velero/commit/28fbac5f1442709464599d7d6a4b76d384f76d50) Perf improvements for existing resource restore
  - [`0b3e1b7952d2`](https://github.com/openshift/velero/commit/0b3e1b7952d27743208e3722370d05a19ff3f140) issue #6807: Retry failed create when using generateName
  - [`f5ff437cf35e`](https://github.com/openshift/velero/commit/f5ff437cf35e240726486ed1fc425dea7ca4c86a) Import auth provider plugins
  - [`5db9b590cdac`](https://github.com/openshift/velero/commit/5db9b590cdacf74fa82a98f9417f8df400c08a73) Add v1.12.1 changelog
  - [`1906282f3adf`](https://github.com/openshift/velero/commit/1906282f3adfd3a66d8ddd043dec00d52f6eec5d) Make Windows build skip BlockMode code.
  - [`eba44afb68b5`](https://github.com/openshift/velero/commit/eba44afb68b546d0707cc864c8a41181286ab3cf) udmrepo use region specified in BSL when s3URL is empty
  - [`ff86de1b1255`](https://github.com/openshift/velero/commit/ff86de1b1255fc87bf928fb3752f31943ae15f56) Change v1.12.1 changelog
  - [`9a61120b2643`](https://github.com/openshift/velero/commit/9a61120b2643c7bfdb16041bcbf0ff5504d76dd2) Dockerfile.ubi/travis local files
  - [`0beeed1e0e36`](https://github.com/openshift/velero/commit/0beeed1e0e361c7104965d64983c8b52a7c5fff7) Add BZ + Publish automation to repo (#82)
  - [`8c0a15ff0bfa`](https://github.com/openshift/velero/commit/8c0a15ff0bfa1c7b43cc2859eb9d9c64250bde41) remove dependabot config from fork
  - [`afe54eca8895`](https://github.com/openshift/velero/commit/afe54eca88955dd84eb689c557bacdfd879351fc) Create Makefile.prow
  - [`a4a4af60b6cc`](https://github.com/openshift/velero/commit/a4a4af60b6cc50c1c7122ebe87f1b2429054deae) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00bf21e6391c`](https://github.com/openshift/velero/commit/00bf21e6391c243ec428027be201fbfab3e54789) build velero-helper binary for datamover pod
  - [`2f8659949827`](https://github.com/openshift/velero/commit/2f865994982748773c7b9ad9a15c0174c541f2a8) restore: Use warning when Create IsAlreadyExist and Get error
  - [`5b50d0963660`](https://github.com/openshift/velero/commit/5b50d0963660893ffc987ee9dcd760fac4469c60) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`ff826ba4bdac`](https://github.com/openshift/velero/commit/ff826ba4bdac7851872dfacd6be044cab6a30a55) use ubi9-latest to build
  - [`3af55368e614`](https://github.com/openshift/velero/commit/3af55368e6145afd4748db6827acaee46ac07f7b) OADP-4225: add tzdata to Dockerfile.ubi
  - [`2296e451c921`](https://github.com/openshift/velero/commit/2296e451c921d30af94e8a0e45a57368f1f4bf4d) fix: CI (#316)
  - [`d6feb7924219`](https://github.com/openshift/velero/commit/d6feb7924219e1b5e0c50edd0687362322510794) fix: ARM images (#332)
  - [`a4d399a38133`](https://github.com/openshift/velero/commit/a4d399a381332b8f0854157ca2f6944f11acfdc5) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`aa7c099e2f8e`](https://github.com/openshift/velero/commit/aa7c099e2f8e0190141fdcf42ec0a9a51350a327) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`c61c30472b32`](https://github.com/openshift/velero/commit/c61c30472b32c03b413ae14e5ea54045dcf8032c) Downstream only: Rework of Makefile and incusion of lint
  - [`2faddaa89e13`](https://github.com/openshift/velero/commit/2faddaa89e13f2c17094732c265dd109b11f53de) Downstream only - fix lint error in downtream change (#343)
  - [`6276c9439732`](https://github.com/openshift/velero/commit/6276c9439732e5e2a0509ef52b7dd0d86328a63b) run oadp-operator e2e test from the velero repo (#353)
  - [`537ce584ec4a`](https://github.com/openshift/velero/commit/537ce584ec4a9bec170bdda9d488f417faaa61a5) DS Owners
  - [`47f62a845e50`](https://github.com/openshift/velero/commit/47f62a845e507d6d04b9a94526577e3724d784b4) updated controller-gen version
  - [`d0ecccdc3eb9`](https://github.com/openshift/velero/commit/d0ecccdc3eb99ef2c9667dfb074b67f90b406f8b) Include velero-restore-helper binary in velero image (#374)
  - [`8321bec1543d`](https://github.com/openshift/velero/commit/8321bec1543d629ac7abfc89f71d15e92003d0d8) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c64bf69998ee`](https://github.com/openshift/velero/commit/c64bf69998ee20835a37a29747686ef885f03659) UPSTREAM: <drop>: Updating go modules
  - [`f01efa0f15f2`](https://github.com/openshift/velero/commit/f01efa0f15f2e848b97638e89824f5b6c609971c) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`7c093fd4fe63`](https://github.com/openshift/velero/commit/7c093fd4fe631f7a639eb232bdba0bfe6c65082c) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`8ec31affabd3`](https://github.com/openshift/velero/commit/8ec31affabd3e88bd4ca5fe94855302473c1b4ec) UPSTREAM: <drop>: Updating go modules
  - [`d92b606e2f7e`](https://github.com/openshift/velero/commit/d92b606e2f7e28d2d33ce195d6aa37c3d8f2682b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`1e30d2e00bbe`](https://github.com/openshift/velero/commit/1e30d2e00bbe9049caabb7d5f624949bc45599be) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`80a1780dde89`](https://github.com/openshift/velero/commit/80a1780dde892df189d8f610e138c90c9be50355) add konflux.Dockerfile to oadp-1.6
  - [`137ccafca377`](https://github.com/openshift/velero/commit/137ccafca377198e24ada548b93d4a40fbcb2ee1) update velero version to 1.18.0
  - [`423ccac15def`](https://github.com/openshift/velero/commit/423ccac15defefc255ba0ec0c3465a65acdb9516) UPSTREAM: <drop>: Updating go modules
  - [`4cb562b5db7d`](https://github.com/openshift/velero/commit/4cb562b5db7d3c7a9acd785147f6bca27c89bf76) UPSTREAM: <drop>: Updating go modules
  - [`800ebada7dce`](https://github.com/openshift/velero/commit/800ebada7dcee6dd96d060fb97bc3f6e3b358598) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`8718d5c29860`](https://github.com/openshift/velero/commit/8718d5c29860abe54daf806afd9fbcb268b5bed6) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`11a3a1489e14`](https://github.com/openshift/velero/commit/11a3a1489e14791dd84aa2db0151baa9262e6a62) UPSTREAM: <drop>: Updating go modules
  - [`1fc20f97906d`](https://github.com/openshift/velero/commit/1fc20f97906df6a58f36d5a21fa787eeeb2b4f6d) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`baa4ccf1f466`](https://github.com/openshift/velero/commit/baa4ccf1f466e6948b76c7b58188fb460e206c8d) UPSTREAM: <drop>: Updating go modules
  - [`be1b724fa8e5`](https://github.com/openshift/velero/commit/be1b724fa8e52dc9750fb426e6681a342cf5889e) Fix CSI snapshot rate limiter context deadline errors
  - [`e45814ecd2df`](https://github.com/openshift/velero/commit/e45814ecd2df0f92ae7c014210e4984266582955) Fix backup performance regression with includedNamespaces ["*"]
  - [`728f593fdc87`](https://github.com/openshift/velero/commit/728f593fdc8735ebf2aadabfe05b5665a7b27f41) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`98462de607c0`](https://github.com/openshift/velero/commit/98462de607c0b4bf6542b99323bc685e0b0785b1) UPSTREAM: <drop>: Updating go modules
  - [`35781315dd26`](https://github.com/openshift/velero/commit/35781315dd267e5fc30feff2114d8791a182e789) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`980a388da2a6`](https://github.com/openshift/velero/commit/980a388da2a6547c3db354df29ca6c6dcaaee203) Fail fast when golangci-lint version extraction returns empty
  - [`acde06a17cdd`](https://github.com/openshift/velero/commit/acde06a17cddcfe52278fdd29622de3f0525e569) Add joeavaikath to OWNERS
  - [`7d0f2772bc19`](https://github.com/openshift/velero/commit/7d0f2772bc19b82b7eebee26b9a23bf2d18c001f) UPSTREAM: <drop>: Updating go modules
  - [`907daa5e1a4e`](https://github.com/openshift/velero/commit/907daa5e1a4e7438e2df1bfa712a28789692e717) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`c31f1bf40dce`](https://github.com/openshift/velero/commit/c31f1bf40dcea9ac9df7d5dcf2052051724cde04) Remove inactive users from OWNERS
  - [`90fd50e77645`](https://github.com/openshift/velero/commit/90fd50e77645f3db5b138287957a808fff125ef0) UPSTREAM: <drop>: Updating go modules
  - [`c11541905fba`](https://github.com/openshift/velero/commit/c11541905fbaacb2ea09d377fd60ee777868ad6e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`0de4a93fd501`](https://github.com/openshift/velero/commit/0de4a93fd5012d64b38494655e6b64c12b4aab02) ci: gate changelog check to upstream repo on oadp-1.6
  - [`298af6d7dcd0`](https://github.com/openshift/velero/commit/298af6d7dcd0936b16fe637b0833e6e9b5854a4d) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`1b8173e68720`](https://github.com/openshift/velero/commit/1b8173e687204d123f5ca2fd205bd32903284186) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f761217094a2d50e9c41989837b7a933a1) Merge pull request #551 from oadp-rebasebot/rebase-bot-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (3/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [#381](https://github.com/migtools/oadp-non-admin/pull/381) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 1/2 | — | [2026-09-04](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | — | [2026-09-04](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 1/1 | — | [2026-09-04](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | — | [2026-09-04](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `259f8345b293` → `bbd94e2895e1`
  - [`c8f9b61b1b1e`](https://github.com/openshift/oadp-operator/commit/c8f9b61b1b1e9e82853504a0660b6110a877219e) test: unpend two kdm restore PIts, fixing bugs found via live e2e validation
  - [`9c07107fde8b`](https://github.com/openshift/oadp-operator/commit/9c07107fde8b8263a17ee3d821ab3fcdea435a7c) test: unit test FilterLogLinesContaining/CheckIfFlakeOccurred with real kdm-controller log data
  - [`654850e9894e`](https://github.com/openshift/oadp-operator/commit/654850e9894ea0435b233ef7dd0521be515bca55) docs: record name-bearing status of each flake pattern for CheckIfFlakeOccurred
  - [`ce314578fcae`](https://github.com/openshift/oadp-operator/commit/ce314578fcae53bd3ef8af0d83d023c0f5abdbc8) test: temporarily override kdm-controller image with a fix build for two unmerged upstream PRs
  - [`2ce4aa9f8422`](https://github.com/openshift/oadp-operator/commit/2ce4aa9f842219e098a0daef84cc8926e2802abb) test: remove #208/#212 flake patterns, now fixed and confirmed live
  - [`50c80695a4dc`](https://github.com/openshift/oadp-operator/commit/50c80695a4dc65fc2cd57bb6321465f2ef8275e4) fix: don't fail must-gather check on the expected unsupportedOverrides warning
  - [`1d036c266bf8`](https://github.com/openshift/oadp-operator/commit/1d036c266bf855c156643d7e3bdc152bbd898d07) test: bump kdm-controller override to combined-208-212v2-test
  - [`4d5897ad1de6`](https://github.com/openshift/oadp-operator/commit/4d5897ad1de66cb98c4d415b81500ddb1d27c9f9) test: bump kdm-controller override to combined-208-212v3-test
  - [`0777f1e429ee`](https://github.com/openshift/oadp-operator/commit/0777f1e429eef37910da1d9f957e0f352df9e8b3) fix: also detect VMB-never-gets-any-condition as the CNV-85377/#18949 flake
  - [`b32b10d082b5`](https://github.com/openshift/oadp-operator/commit/b32b10d082b52a91b321eba442eef7f8292f6d4d) fix: send HCO spec.featureGates in its real array shape, not an object
  - [`814f9439a6b2`](https://github.com/openshift/oadp-operator/commit/814f9439a6b2ced2c6a47298fb46d76db820e1cb) Revert "fix: send HCO spec.featureGates in its real array shape, not an object"
  - [`10a5d613e2b5`](https://github.com/openshift/oadp-operator/commit/10a5d613e2b5f7b83a005e4dc3a2d622c23909fe) fix: prefer HCO v1 API over v1beta1, avoiding its conversion webhook
  - [`a030c9ccf7fc`](https://github.com/openshift/oadp-operator/commit/a030c9ccf7fca320d6bd87bb2479d95a3838c981) fix: clear stuck VMB finalizers in shared deleteNamespace, not just virt's own path
  - [`2f7ec4cf64f4`](https://github.com/openshift/oadp-operator/commit/2f7ec4cf64f4da26a023232efe4bb3f73a308028) test: remove kdm-controller image override, upstream fixes merged
  - [`e39e6deae2ed`](https://github.com/openshift/oadp-operator/commit/e39e6deae2ed6be9e408d346c5727d87d57f3b4f) fix: make kdm restore checksum verification actually run (#2421 item 1)
  - [`65e6118098ca`](https://github.com/openshift/oadp-operator/commit/65e6118098ca7f518205852da8e625c76a300bb4) UPSTREAM: <drop>: Updating go modules
  - [`c93c9c5cd6d4`](https://github.com/openshift/oadp-operator/commit/c93c9c5cd6d4cdf68500f530038488cad1623a14) UPSTREAM: <drop>: update Velero CRDs @ oadp-1.6
  - [`78b88a7ab0ee`](https://github.com/openshift/oadp-operator/commit/78b88a7ab0ee64fb2166abf87c87cae7b20428f4) UPSTREAM: <drop>: make bundle update
  - [`13fdb5ee57af`](https://github.com/openshift/oadp-operator/commit/13fdb5ee57af23a53ce58f6fa26abc84cba8bc12) Merge pull request #2427 from openshift-cherrypick-robot/cherry-pick-2404-to-oadp-1.6
  - [`ee4817829080`](https://github.com/openshift/oadp-operator/commit/ee4817829080c47d7328e47d69d9e96788a5347e) fix: allow VMFR NetworkPolicy egress to BSL endpoints
  - [`d55672681547`](https://github.com/openshift/oadp-operator/commit/d556726815478188a031b5043be63b0894af073d) Merge pull request #2432 from openshift-cherrypick-robot/cherry-pick-2430-to-oadp-1.6
  - [`bbd94e2895e1`](https://github.com/openshift/oadp-operator/commit/bbd94e2895e186314af97820ca75c7361d02e5bc) Merge pull request #2428 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-09-04)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-09-04)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-09-04)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [#164](https://github.com/openshift/oadp-must-gather/pull/164) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 2/6 | — | [2026-09-04](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [#260](https://github.com/migtools/oadp-cli/pull/260) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | — | [2026-09-04](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [#56](https://github.com/migtools/kubevirt-datamover-plugin/pull/56) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | — | [2026-09-04](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `b85b84a03536` → `a5b9844d569d`
  - [`54030520150b`](https://github.com/migtools/oadp-non-admin/commit/54030520150b98adab027aece46d8491b2964034) UPSTREAM: <drop>: Updating go modules
  - [`63a89f8a54a7`](https://github.com/migtools/oadp-non-admin/commit/63a89f8a54a7df381fdadf2ba21aa0d1a0d1fb44) Merge pull request #375 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`fca339487937`](https://github.com/migtools/oadp-non-admin/commit/fca339487937409c641a38557d02d46c90fae201) UPSTREAM: <drop>: Updating go modules
  - [`b11ee8933ed4`](https://github.com/migtools/oadp-non-admin/commit/b11ee8933ed46ee8edbc339baa7c5e11d50d1cad) UPSTREAM: <drop>: make manifests update
  - [`f7afa6bd12fc`](https://github.com/migtools/oadp-non-admin/commit/f7afa6bd12fc2c7b5d811c15ddd6b872c35b3d3b) Merge pull request #378 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`b97fcebcbd90`](https://github.com/migtools/oadp-non-admin/commit/b97fcebcbd908651bcd3ebb3ec2f6ccc857875c3) OADP-7895 : Fix for oc oadp nonadmin backup describe shows Pod Volume Backups: <none included>
  - [`a5b9844d569d`](https://github.com/migtools/oadp-non-admin/commit/a5b9844d569dd4eeffd0fc5731132ea7b43db955) Merge pull request #379 from openshift-cherrypick-robot/cherry-pick-377-to-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `f72da482f222` → `bbd94e2895e1`
  - [`182d32c1bf08`](https://github.com/openshift/oadp-operator/commit/182d32c1bf08052fd68801b3bb6cb15daf15e7fd) fix: check errors.IsNotFound before failing DaemonSet delete in NodeAgent reconcile
  - [`1d05fc84ea2d`](https://github.com/openshift/oadp-operator/commit/1d05fc84ea2d2277d55bc6bdeb42fa7e770b6a6d) UPSTREAM: <drop>: Updating go modules
  - [`a471adbd65b0`](https://github.com/openshift/oadp-operator/commit/a471adbd65b0b4eba5605c7429b5f62b958d0180) Bump CSV metadata to v1.6.2
  - [`5f76dac0b5ce`](https://github.com/openshift/oadp-operator/commit/5f76dac0b5ceb5d8ce30db196d503a9cfbeccfd5) Merge pull request #2374 from kaovilai/fix-nodeagent-daemonset-notfound-1.6
  - [`16f3955743b1`](https://github.com/openshift/oadp-operator/commit/16f3955743b18bb148e74cbd6e8e0305903032f4) Merge pull request #2401 from Joeavaikath/bump-csv-1.6.2
  - [`ee505b775046`](https://github.com/openshift/oadp-operator/commit/ee505b77504641935255eccf1d071dcea31c4ff1) Merge pull request #2400 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`4f5d0eb06791`](https://github.com/openshift/oadp-operator/commit/4f5d0eb067915a602ddbb02d20711e04e624bf02) Migrate Claude e2e failure analysis to claude-ai-helpers step-registry
  - [`7eb81de355ee`](https://github.com/openshift/oadp-operator/commit/7eb81de355ee52c08a01d35df1317c7d289ff747) Rewrite design doc for claude-ai-helpers step-registry architecture
  - [`6322b058336b`](https://github.com/openshift/oadp-operator/commit/6322b058336b66d7b9948229617b1630fe6c28d7) Merge pull request #2409 from kaovilai/issue-2407-claude-ai-helpers-migration-1.6
  - [`64d9ac583791`](https://github.com/openshift/oadp-operator/commit/64d9ac583791aa5dde584ba521a2b0c7f564de89) fix(e2e): pin MCE to stable-2.8, matching the real HCP target env
  - [`5d5b2efbed5b`](https://github.com/openshift/oadp-operator/commit/5d5b2efbed5b600af1c3cc893c6882220a459917) fix(e2e): make MCE channel pin conditional on cluster OCP version
  - [`7f38a33cecc2`](https://github.com/openshift/oadp-operator/commit/7f38a33cecc2791210324012a0094105868e2f87) fix(e2e): bound diagnostics context, redact logged errors and log lines
  - [`542412f1e1fa`](https://github.com/openshift/oadp-operator/commit/542412f1e1fa91c194eaaf1903e7c55d18a3ddc9) Merge pull request #2412 from openshift-cherrypick-robot/cherry-pick-2406-to-oadp-1.6
  - [`a272dc44bcb0`](https://github.com/openshift/oadp-operator/commit/a272dc44bcb0631d5d49b9ecc04f7a8ae5ec4786) e2e: add cacert tests using in-cluster minio with TLS
  - [`e1cceda7f270`](https://github.com/openshift/oadp-operator/commit/e1cceda7f27090b07bc44f715cf29043e653afeb) Merge pull request #2422 from openshift-cherrypick-robot/cherry-pick-2395-to-oadp-1.6
  - [`580520d03362`](https://github.com/openshift/oadp-operator/commit/580520d033622703c3ab862fed67e556277d032b) fix(e2e): TEST_VIRT excludes kdm specs, split-job support
  - [`cb3554a76996`](https://github.com/openshift/oadp-operator/commit/cb3554a76996b17ad0f12cbcd6708e9baebb719d) fix(e2e): distinguish unset vs explicit TEST_VIRT_KDM=false
  - [`7d620e1d141e`](https://github.com/openshift/oadp-operator/commit/7d620e1d141e2b77f121bed4e706824d2932bfb5) Merge pull request #2424 from openshift-cherrypick-robot/cherry-pick-2423-to-oadp-1.6
  - [`61d429ffab31`](https://github.com/openshift/oadp-operator/commit/61d429ffab31189e5f91de2d5ced2915952d35d5) feat: Add NetworkPolicy support for OADP operands (OADP-6074)
  - [`ceb7cd2acb65`](https://github.com/openshift/oadp-operator/commit/ceb7cd2acb6532c8fe008bd6b1691f3ac759d575) test(networkpolicy): add comprehensive unit tests for NetworkPolicy reconciliation
  - [`068f9891cd16`](https://github.com/openshift/oadp-operator/commit/068f9891cd16ec646bd229a30d6ca8902b9770fc) fix(networkpolicy): add NetworkPolicy for OADP operator pod itself
  - [`729cf442339d`](https://github.com/openshift/oadp-operator/commit/729cf442339d8b151f4fd2555923826c45323037) fix(networkpolicy): add NetworkPolicies for CLI and VMDP server pods
  - [`973599361437`](https://github.com/openshift/oadp-operator/commit/973599361437b04afb172ae224c2ce2d9dea5112) fix(networkpolicy): gate reconcile logs/events on actual op result
  - [`1554a6f66dfe`](https://github.com/openshift/oadp-operator/commit/1554a6f66dfe2ea9c86a45afe0bb5f873acbb035) Harden NetworkPolicy egress and cover Velero mover/maintenance pods
  - [`e1756dbd8912`](https://github.com/openshift/oadp-operator/commit/e1756dbd8912b256ff27680c56da57de8cd4911c) fix: remove unused revive nolint directive in isNodeAgentCMRequired
  - [`6b299b56d1f6`](https://github.com/openshift/oadp-operator/commit/6b299b56d1f628547acee1d40985fab698fcb9f1) fix: allow kubelet health-probe port and scope repo-maintenance CM to node-agent
  - [`b07d83fd49c4`](https://github.com/openshift/oadp-operator/commit/b07d83fd49c4b728e360747ba3f9e4aa601435a8) fix: scope operator/velero metrics ingress to monitoring namespace, assert IsNotFound in NP tests
  - [`8c7846f191ba`](https://github.com/openshift/oadp-operator/commit/8c7846f191ba2dd9a32361bae90fe5cf470aa8cf) test: allow ingress to cacert e2e minio fixture under default-deny NetworkPolicy
  - [`1052322010a2`](https://github.com/openshift/oadp-operator/commit/1052322010a26c9f4bf231adf0c5a3b52f38afba) fix: allow unrestricted egress for operator pod NetworkPolicy
  - [`61e909ed00b1`](https://github.com/openshift/oadp-operator/commit/61e909ed00b1f30887e8dde356abb4fe634fc3f6) fix: retry NetworkPolicy reconcile on AlreadyExists to avoid DPA reconcile stalls
  - [`a128af0fa1ed`](https://github.com/openshift/oadp-operator/commit/a128af0fa1ed3101f975a7815036ace1b2013ea1) fix: reconcile default-deny NetworkPolicy last, after all allow-NPs
  - [`bf57a0608169`](https://github.com/openshift/oadp-operator/commit/bf57a06081693e2a89f17f89394e533460f1beeb) fix: add NetworkPolicy for KubeVirt datamover's dynamically-spawned pods
  - [`259f8345b293`](https://github.com/openshift/oadp-operator/commit/259f8345b293495ccc617bf0579c24b9ed9c3e47) Merge pull request #2426 from openshift-cherrypick-robot/cherry-pick-2405-to-oadp-1.6
  - [`c8f9b61b1b1e`](https://github.com/openshift/oadp-operator/commit/c8f9b61b1b1e9e82853504a0660b6110a877219e) test: unpend two kdm restore PIts, fixing bugs found via live e2e validation
  - [`9c07107fde8b`](https://github.com/openshift/oadp-operator/commit/9c07107fde8b8263a17ee3d821ab3fcdea435a7c) test: unit test FilterLogLinesContaining/CheckIfFlakeOccurred with real kdm-controller log data
  - [`654850e9894e`](https://github.com/openshift/oadp-operator/commit/654850e9894ea0435b233ef7dd0521be515bca55) docs: record name-bearing status of each flake pattern for CheckIfFlakeOccurred
  - [`ce314578fcae`](https://github.com/openshift/oadp-operator/commit/ce314578fcae53bd3ef8af0d83d023c0f5abdbc8) test: temporarily override kdm-controller image with a fix build for two unmerged upstream PRs
  - [`2ce4aa9f8422`](https://github.com/openshift/oadp-operator/commit/2ce4aa9f842219e098a0daef84cc8926e2802abb) test: remove #208/#212 flake patterns, now fixed and confirmed live
  - [`50c80695a4dc`](https://github.com/openshift/oadp-operator/commit/50c80695a4dc65fc2cd57bb6321465f2ef8275e4) fix: don't fail must-gather check on the expected unsupportedOverrides warning
  - [`1d036c266bf8`](https://github.com/openshift/oadp-operator/commit/1d036c266bf855c156643d7e3bdc152bbd898d07) test: bump kdm-controller override to combined-208-212v2-test
  - [`4d5897ad1de6`](https://github.com/openshift/oadp-operator/commit/4d5897ad1de66cb98c4d415b81500ddb1d27c9f9) test: bump kdm-controller override to combined-208-212v3-test
  - [`0777f1e429ee`](https://github.com/openshift/oadp-operator/commit/0777f1e429eef37910da1d9f957e0f352df9e8b3) fix: also detect VMB-never-gets-any-condition as the CNV-85377/#18949 flake
  - [`b32b10d082b5`](https://github.com/openshift/oadp-operator/commit/b32b10d082b52a91b321eba442eef7f8292f6d4d) fix: send HCO spec.featureGates in its real array shape, not an object
  - [`814f9439a6b2`](https://github.com/openshift/oadp-operator/commit/814f9439a6b2ced2c6a47298fb46d76db820e1cb) Revert "fix: send HCO spec.featureGates in its real array shape, not an object"
  - [`10a5d613e2b5`](https://github.com/openshift/oadp-operator/commit/10a5d613e2b5f7b83a005e4dc3a2d622c23909fe) fix: prefer HCO v1 API over v1beta1, avoiding its conversion webhook
  - [`a030c9ccf7fc`](https://github.com/openshift/oadp-operator/commit/a030c9ccf7fca320d6bd87bb2479d95a3838c981) fix: clear stuck VMB finalizers in shared deleteNamespace, not just virt's own path
  - [`2f7ec4cf64f4`](https://github.com/openshift/oadp-operator/commit/2f7ec4cf64f4da26a023232efe4bb3f73a308028) test: remove kdm-controller image override, upstream fixes merged
  - [`e39e6deae2ed`](https://github.com/openshift/oadp-operator/commit/e39e6deae2ed6be9e408d346c5727d87d57f3b4f) fix: make kdm restore checksum verification actually run (#2421 item 1)
  - [`65e6118098ca`](https://github.com/openshift/oadp-operator/commit/65e6118098ca7f518205852da8e625c76a300bb4) UPSTREAM: <drop>: Updating go modules
  - [`c93c9c5cd6d4`](https://github.com/openshift/oadp-operator/commit/c93c9c5cd6d4cdf68500f530038488cad1623a14) UPSTREAM: <drop>: update Velero CRDs @ oadp-1.6
  - [`78b88a7ab0ee`](https://github.com/openshift/oadp-operator/commit/78b88a7ab0ee64fb2166abf87c87cae7b20428f4) UPSTREAM: <drop>: make bundle update
  - [`13fdb5ee57af`](https://github.com/openshift/oadp-operator/commit/13fdb5ee57af23a53ce58f6fa26abc84cba8bc12) Merge pull request #2427 from openshift-cherrypick-robot/cherry-pick-2404-to-oadp-1.6
  - [`ee4817829080`](https://github.com/openshift/oadp-operator/commit/ee4817829080c47d7328e47d69d9e96788a5347e) fix: allow VMFR NetworkPolicy egress to BSL endpoints
  - [`d55672681547`](https://github.com/openshift/oadp-operator/commit/d556726815478188a031b5043be63b0894af073d) Merge pull request #2432 from openshift-cherrypick-robot/cherry-pick-2430-to-oadp-1.6
  - [`bbd94e2895e1`](https://github.com/openshift/oadp-operator/commit/bbd94e2895e186314af97820ca75c7361d02e5bc) Merge pull request #2428 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9bb8423aba58` → `2561b5f76121`
  - [`25402b620981`](https://github.com/openshift/velero/commit/25402b6209817369f26d906b0a9147d7113eba23) [1.18] Deprecate inactive maintained packages (#9912)
  - [`89e8642d3d92`](https://github.com/openshift/velero/commit/89e8642d3d921aae36cc26f2b59c959c1ecf4420) Fix PodVolumeBackup metadata loss on fs-backup timeout (#9995)
  - [`ef2eb6f78a41`](https://github.com/openshift/velero/commit/ef2eb6f78a41ec9b7e0ff1ba61003679527a0d79) Fix changelog filename for cherry-pick PR #9999
  - [`2fcac2285bf2`](https://github.com/openshift/velero/commit/2fcac2285bf2fe15d76be4a16089f007fccadfe8) Merge pull request #9999 from shubham-pampattiwar/cherry-pick-9995-release-1.18
  - [`a5d55474cc24`](https://github.com/openshift/velero/commit/a5d55474cc24c8f330111c8aa8017efb386b735c) Add maintainers as code owners (#9998) (#10002)
  - [`81f7a2457259`](https://github.com/openshift/velero/commit/81f7a2457259b575ef973b73889fe059c56f2286) Merge pull request #9783 from adam-jian-zhang/backup-filter-design
  - [`0fd77fd04c00`](https://github.com/openshift/velero/commit/0fd77fd04c009551e6efa2983e0e8cae1668b5fb) Merge pull request #9821 from adam-jian-zhang/enhance-backup-filters-interface
  - [`38a2ebf175bf`](https://github.com/openshift/velero/commit/38a2ebf175bfaaa39d17ad5be76c0fc3e6cafa3d) Merge pull request #9840 from adam-jian-zhang/legacy_filters_incompatibility_validation
  - [`fe7a7456f601`](https://github.com/openshift/velero/commit/fe7a7456f601acb52947b2fb16ae297941d7a256) Merge pull request #9847 from adam-jian-zhang/cluster-scoped-filter-policy-validation
  - [`385ac961e5c2`](https://github.com/openshift/velero/commit/385ac961e5c2a21960aaa82030669aaf9d4ff836) Merge pull request #9848 from adam-jian-zhang/namespaced-filter-policies-validation
  - [`837c085ea47d`](https://github.com/openshift/velero/commit/837c085ea47da9f284d9fe85f5502f3f2a65413e) Merge pull request #9880 from adam-jian-zhang/backup-filters-core
  - [`78647768c444`](https://github.com/openshift/velero/commit/78647768c4442f5e5c226e119d367777d21d9046) Merge pull request #9881 from adam-jian-zhang/backup-filters-cli
  - [`0af087c19a17`](https://github.com/openshift/velero/commit/0af087c19a17bdf973515589831af3b4ee7b678c) Merge pull request #9908 from adam-jian-zhang/cache-ns-filter-lookup
  - [`72b2fb2dc06d`](https://github.com/openshift/velero/commit/72b2fb2dc06d420a37fa9ba85ccd2eabd6237768) add change logs
  - [`8e6fb316a2ed`](https://github.com/openshift/velero/commit/8e6fb316a2edfcc1cfe6bc9ea1b8e31afa857cee) Merge pull request #10011 from adam-jian-zhang/fine-grained-backup-filters-for-1.18
  - [`2190f8795027`](https://github.com/openshift/velero/commit/2190f8795027a176dbb905842f98078860a24f31) docs(volume-policy): propose PVC volume mode and access mode criteria
  - [`97a0375a8d2e`](https://github.com/openshift/velero/commit/97a0375a8d2efda7ca412f9589f8bcb048b9d3a2) feat(resourcepolicies): support PVC volume mode and access mode matching
  - [`9cc2a4979192`](https://github.com/openshift/velero/commit/9cc2a4979192954d9e12a739a9c17e1e393a9024) Design for global volume policies
  - [`f28850e11734`](https://github.com/openshift/velero/commit/f28850e11734aca38a2d642ef3c9017963790410) feat(backup): add global backup volume policies
  - [`5675a744d9a4`](https://github.com/openshift/velero/commit/5675a744d9a4deeeeb4043bf431dfd0ca36da351) Merge pull request #10012 from chlins/cp/global-policy
  - [`3ecec1fd820a`](https://github.com/openshift/velero/commit/3ecec1fd820ae344ec1dc92347a263059579e1f2) restore filter enhancement (#9924)
  - [`6e3f613904db`](https://github.com/openshift/velero/commit/6e3f613904dbe0c8d08eec0ef8f89cdd17825d7f) Merge pull request #9939 from adam-jian-zhang/resource_policy_for_restore
  - [`6b34d9bf95fc`](https://github.com/openshift/velero/commit/6b34d9bf95fc7d41bca83477c8cac20f581d6c77) Merge pull request #9946 from adam-jian-zhang/restore_filters_via_resource_policy
  - [`e3bfce3697db`](https://github.com/openshift/velero/commit/e3bfce3697dbce61e686e57f0746effa0da12e35) add cli for create/view restore resource policies (#9966)
  - [`fdc22a921724`](https://github.com/openshift/velero/commit/fdc22a9217240cb0d0719a7f3df12014c9b247f3) Merge pull request #9989 from adam-jian-zhang/fix-globalExcludes-lookup
  - [`042f49005dd0`](https://github.com/openshift/velero/commit/042f49005dd027af99c2817511f4e8f24e419c2f) consolidated change logs
  - [`99a8590b17ce`](https://github.com/openshift/velero/commit/99a8590b17ceff6e5005fceb237b400656d76f7b) Merge pull request #10015 from adam-jian-zhang/fine-grained-restore-filters-for-1.18
  - [`16f0df492a18`](https://github.com/openshift/velero/commit/16f0df492a18f30d9d13908fb935842db55b4f67) issue 9997: cancel ongoing PVB on timeout (#10039)
  - [`202778a386cc`](https://github.com/openshift/velero/commit/202778a386cc8fa0c1f56ce4a97b0b1644fd1550) Prioritize exact namespace match in restore (#10033)
  - [`893000a36984`](https://github.com/openshift/velero/commit/893000a36984455b931bf37e30f4219b69044c69) update changelog id to match PR
  - [`bf0ad2949de0`](https://github.com/openshift/velero/commit/bf0ad2949de0c8a7f6ca9276406eaa0518498193) Merge pull request #10052 from adam-jian-zhang/prioritize-exact-ns-match-for-1.18
  - [`ad0f74ee9dee`](https://github.com/openshift/velero/commit/ad0f74ee9deed646c150e8acf0c2ee5dbbe9f0c5) [Cherry-pick]Set based label selectors for 1.18 (#10072)
  - [`8b761803ff3e`](https://github.com/openshift/velero/commit/8b761803ff3e743bcc14f7d5657585eb817bb9ff) [Cherry-Pick] RIA MustInclude annotation and VSC fix for 1.18 (#10101)
  - [`101496d5a3bd`](https://github.com/openshift/velero/commit/101496d5a3bd9c573fdc3c2ef9499a82f620ae0a) add documentation for fine-grained restore filters
  - [`e41322700993`](https://github.com/openshift/velero/commit/e41322700993a777e1eb1d836038641d9f28fa40) Merge pull request #10164 from adam-jian-zhang/restore-filters-guide-for-1.18
  - [`4e19118e04d1`](https://github.com/openshift/velero/commit/4e19118e04d167703e66ed8462e1b0a7d12c1633) 1.18: Backport #10047: Fix restore-wait init container ignoring pod-level securityContext (#10224)
  - [`843a3b4696ee`](https://github.com/openshift/velero/commit/843a3b4696ee6de07ada00d36df455d954349903) Backport typo fixes from #10192 (#10222)
  - [`636be631a47d`](https://github.com/openshift/velero/commit/636be631a47db220c783d8283c96026dd8aebccd) Backport #10250: fix pvr deadlock
  - [`d469d8112541`](https://github.com/openshift/velero/commit/d469d81125418e88afee1103f67c0faf39bb9735) Add changelog for release 10263
  - [`2454335c80a4`](https://github.com/openshift/velero/commit/2454335c80a4a5df3353c9a8b00ea724e302a77b) Merge pull request #10263 from velero-io/copilot/backport-10250
  - [`3872b039bb30`](https://github.com/openshift/velero/commit/3872b039bb3083b716143254b50b523b046916ef) Remove PVC and PV inclusion check during creating PVR.
  - [`ffe6cffe3769`](https://github.com/openshift/velero/commit/ffe6cffe376907fcbcd001dc5ef89dba3ecf7c02) Merge pull request #10319 from blackpiglet/jxun/1.18_remove_pvc_pv_check_for_pvr_creation
  - [`7922bb33c24d`](https://github.com/openshift/velero/commit/7922bb33c24de2d198cb5bcb66626cd645fac48f) Support copying namespace-scoped secrets/configmaps for backup and restore PVC provisioning
  - [`cda5aab24dd6`](https://github.com/openshift/velero/commit/cda5aab24dd6011107015b2e3c71edf9256040ad) Merge pull request #10335 from shubham-pampattiwar/cherry-pick/9920-release-1.18
  - [`25a2a449cb46`](https://github.com/openshift/velero/commit/25a2a449cb4672a1eb3cb45eb4854e9207c7eba9) Only sync finished backups from object storage (#10347)
  - [`61a4cdd09cf3`](https://github.com/openshift/velero/commit/61a4cdd09cf3e91373acaf88e4df1e7dc28e831f) fix repo connection contest of the two repositories with the same storage type
  - [`301ed14dbdec`](https://github.com/openshift/velero/commit/301ed14dbdec217947ef94e0181cc53498e4c535) Fix e2e kind matrix misparsing pre-release node tags (#10359) (#10378)
  - [`27453d2dc504`](https://github.com/openshift/velero/commit/27453d2dc504e4f8a15aa7d369a5d4091083b15c) Merge branch 'release-1.18' into release-1.18
  - [`b6c763badfe8`](https://github.com/openshift/velero/commit/b6c763badfe8a6c470501b72c9d3ec10bb70a7d4) Merge pull request #10377 from Lyndon-Li/release-1.18
  - [`ec1a1d7d1895`](https://github.com/openshift/velero/commit/ec1a1d7d18956c93ade5fbfda3d524a33c176765) Avoid io.ReadAll in buildFinalTarball() (#10311) (#10387)
  - [`651e74097719`](https://github.com/openshift/velero/commit/651e740977196e3ba148b3fe55c9f70f4a87c2a2) Avoid duplicated InitContainer names generated in velero install CLI.
  - [`882d409195f7`](https://github.com/openshift/velero/commit/882d409195f759dcf2f89887312e632d981c0e6e) Merge pull request #10396 from blackpiglet/jxun/1.18_resolve_duplicate_initCotainer_name
  - [`3cd1a6947e94`](https://github.com/openshift/velero/commit/3cd1a6947e94f1c6c6af64d9574328f17633d4c3) fix log format string mismatches that produce wrong or mangled output (#10370)
  - [`827c6e3bcd2a`](https://github.com/openshift/velero/commit/827c6e3bcd2abddbdb99b94ab6ad1466d3d1d539) Create changelog entry for release 10392-samay43
  - [`7770a0884e0b`](https://github.com/openshift/velero/commit/7770a0884e0bdc423b405717c9528de6be2436d7) [cherry-pick release-1.18] Fast-fail backup when built-in data mover has no running node-agent (#10360)
  - [`a171687dd75e`](https://github.com/openshift/velero/commit/a171687dd75e2ebc81562b946a164c442d8110ad) fix node agent rediness check issue
  - [`e21fd918c471`](https://github.com/openshift/velero/commit/e21fd918c47145ce5047dcbcde335123fcf41515) chore(deps): bump golang.org/x libs to fix CVEs (release-1.18)
  - [`ba3d50ff7abe`](https://github.com/openshift/velero/commit/ba3d50ff7abe2b616d507b953b8a91d85f5808e9) Merge pull request #10405 from Joeavaikath/backport-10397-release-1.18
  - [`793f4d62d6b4`](https://github.com/openshift/velero/commit/793f4d62d6b41a3f3815d716653a3f44071ee57a) Merge branch 'release-1.18' into cherry-pick/10402-release-1.18
  - [`8ee1cf013789`](https://github.com/openshift/velero/commit/8ee1cf0137897de8626072acdcfbbe0bb2a71fe5) Merge pull request #10408 from Joeavaikath/cherry-pick/10402-release-1.18
  - [`3e55988c5663`](https://github.com/openshift/velero/commit/3e55988c566330dae0cbe3c3613475b729eb3b84) Fix LoadAffinity mutation accumulating OS node selector terms (#10342)
  - [`cd5f8064a6d7`](https://github.com/openshift/velero/commit/cd5f8064a6d781fc6c63c7e0b499aceb41b97ad7) Apply remaining changes
  - [`46cd67c8a279`](https://github.com/openshift/velero/commit/46cd67c8a2792b7f5051d59299dd308a885e9916) Add new changelog for unreleased updates
  - [`3f4415d16f1f`](https://github.com/openshift/velero/commit/3f4415d16f1fb508d8e016c1120bdee0d71c9274) Fix go.sum: restore checksum entries needed by go.mod
  - [`2b49e8e0ce4f`](https://github.com/openshift/velero/commit/2b49e8e0ce4f82236bd608cf10ebfbb57ec904d7) Validate kind node tags before adding to e2e test matrix (#10407)
  - [`cedd89affff3`](https://github.com/openshift/velero/commit/cedd89affff3c8f400bee23ab644db459c308937) Merge branch 'release-1.18' into copilot/backport-10342
  - [`02dd30a9009d`](https://github.com/openshift/velero/commit/02dd30a9009d71c11a15ecf5e6c7072bc9dc266b) Merge pull request #10348 from velero-io/copilot/backport-10342
  - [`79f6249110f9`](https://github.com/openshift/velero/commit/79f6249110f9b776787f3ff646c878ca058b0245) Bump google.golang.org/grpc to v1.82.1 to fix CVE
  - [`2b8da49df1d2`](https://github.com/openshift/velero/commit/2b8da49df1d2703e9d0a0872f6a90c0f99326f42) Bump dependencies in restic patch to fix CVEs
  - [`32db61415442`](https://github.com/openshift/velero/commit/32db61415442670fd915e4ef2d53c3a8b8d3a9d4) Bump base images and Go version to fix CVEs
  - [`69dbce1fea5b`](https://github.com/openshift/velero/commit/69dbce1fea5be8430b32486aad7849fee6cf5bdd) Delete Requeue from ctrl.Result, because Requeue is deprecated by controller-runtime.
  - [`438942cc55e3`](https://github.com/openshift/velero/commit/438942cc55e35bb2f18aebbc8ae535fbd53e35c3) Merge pull request #10420 from blackpiglet/jxun/fix_cves_for_1.18.3
  - [`c205acd54b34`](https://github.com/openshift/velero/commit/c205acd54b3473298e11e5acf513a76245abbd0f) Merge branch 'release-1.18' into backport-10370-to-release-1.18
  - [`e2610c78607f`](https://github.com/openshift/velero/commit/e2610c78607f8ae13d7cef0fdac7656af8309ad4) Merge pull request #10392 from velero-io/backport-10370-to-release-1.18
  - [`ddbd646eb715`](https://github.com/openshift/velero/commit/ddbd646eb715659b9898d64011a5d0764901a7c6) [Backport release-1.18] fix(restore_finalizer): bound WaitRestoreExecHook poll with resourceT… (#10394)
  - [`b521c555cd7c`](https://github.com/openshift/velero/commit/b521c555cd7c8b11176aa773402e978866bb0bee) 1.18: #9795: Skip DeleteSnapshot when ProviderSnapshotID is empty (#10381)
  - [`3f70a01dfad8`](https://github.com/openshift/velero/commit/3f70a01dfad81505c5f204a2d58601d70a045955) add 1.18.3 changelog
  - [`6e8f61c35f5c`](https://github.com/openshift/velero/commit/6e8f61c35f5cecd388f395c0dcd51456270a621a) Merge pull request #10450 from Lyndon-Li/release-1.18
  - [`846df4162cc1`](https://github.com/openshift/velero/commit/846df4162cc155affe1f1edf55f8d8ae3c4d323d) merge upstream/v1.18.3-rc.1 into oadp-1.6
  - [`4f799e20b7c8`](https://github.com/openshift/velero/commit/4f799e20b7c839900cb45c59df00bf20c663105b) skip subresource in resource discovery (#6688)
  - [`e939ea032aad`](https://github.com/openshift/velero/commit/e939ea032aadeff5b0bfff4e512264fedc5c6d77) fix issue 6753
  - [`ae185bc5f05d`](https://github.com/openshift/velero/commit/ae185bc5f05da51b4413f94c3b3126e1ed597410) Update restore controller logic for restore deletion (#6761)
  - [`64515804ab18`](https://github.com/openshift/velero/commit/64515804ab18a6744249018d8e9d84d23d717c53) Fix #6752: add namespace exclude check.
  - [`1ef1a6a1213a`](https://github.com/openshift/velero/commit/1ef1a6a1213a69ede8f77ae400196bb1a9f7815b) add csi snapshot data movement doc
  - [`573521db54f1`](https://github.com/openshift/velero/commit/573521db54f140a163762ded050f69c274001cd3) Modify changelogs for v1.12
  - [`f410c0ac69f3`](https://github.com/openshift/velero/commit/f410c0ac69f3a238243db74ed706a3663f1b6d80) issue 6786:always delete VSC regardless of the deletion policy
  - [`f6ceaa63885a`](https://github.com/openshift/velero/commit/f6ceaa63885a7a8dcaf659f8d946ff25450c5953) issue: move plugin depdending podvolume functions to util pkg
  - [`88bebc8d379a`](https://github.com/openshift/velero/commit/88bebc8d379a2b562c7bb356cab0f1fcdae17690) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`5bb097f05a75`](https://github.com/openshift/velero/commit/5bb097f05a75b1b57693591584e7eb6b2ffb055c) changelog
  - [`e933a512fc68`](https://github.com/openshift/velero/commit/e933a512fc6874f87f0b65dbf160be4464729df8) Add support for block volumes (#6680) (#6897)
  - [`e37b0bab1170`](https://github.com/openshift/velero/commit/e37b0bab1170c32675bb07228e5d0de5b3ad21b4) Replace the base image with paketobuildpacks image
  - [`0679fb893587`](https://github.com/openshift/velero/commit/0679fb8935874e207c97eb29ecc09d3bc17dd638) issue 6734: spread backup pod evenly
  - [`dc3d6da9d591`](https://github.com/openshift/velero/commit/dc3d6da9d59134cae06d3b94fa9d7502cc8dfd82) Add doc links for new features to release note
  - [`7cb083f0e08c`](https://github.com/openshift/velero/commit/7cb083f0e08cefd4035daf6d9f6e78425b9e91ff) fix issue 6647
  - [`28fbac5f1442`](https://github.com/openshift/velero/commit/28fbac5f1442709464599d7d6a4b76d384f76d50) Perf improvements for existing resource restore
  - [`0b3e1b7952d2`](https://github.com/openshift/velero/commit/0b3e1b7952d27743208e3722370d05a19ff3f140) issue #6807: Retry failed create when using generateName
  - [`f5ff437cf35e`](https://github.com/openshift/velero/commit/f5ff437cf35e240726486ed1fc425dea7ca4c86a) Import auth provider plugins
  - [`5db9b590cdac`](https://github.com/openshift/velero/commit/5db9b590cdacf74fa82a98f9417f8df400c08a73) Add v1.12.1 changelog
  - [`1906282f3adf`](https://github.com/openshift/velero/commit/1906282f3adfd3a66d8ddd043dec00d52f6eec5d) Make Windows build skip BlockMode code.
  - [`eba44afb68b5`](https://github.com/openshift/velero/commit/eba44afb68b546d0707cc864c8a41181286ab3cf) udmrepo use region specified in BSL when s3URL is empty
  - [`ff86de1b1255`](https://github.com/openshift/velero/commit/ff86de1b1255fc87bf928fb3752f31943ae15f56) Change v1.12.1 changelog
  - [`9a61120b2643`](https://github.com/openshift/velero/commit/9a61120b2643c7bfdb16041bcbf0ff5504d76dd2) Dockerfile.ubi/travis local files
  - [`0beeed1e0e36`](https://github.com/openshift/velero/commit/0beeed1e0e361c7104965d64983c8b52a7c5fff7) Add BZ + Publish automation to repo (#82)
  - [`8c0a15ff0bfa`](https://github.com/openshift/velero/commit/8c0a15ff0bfa1c7b43cc2859eb9d9c64250bde41) remove dependabot config from fork
  - [`afe54eca8895`](https://github.com/openshift/velero/commit/afe54eca88955dd84eb689c557bacdfd879351fc) Create Makefile.prow
  - [`a4a4af60b6cc`](https://github.com/openshift/velero/commit/a4a4af60b6cc50c1c7122ebe87f1b2429054deae) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00bf21e6391c`](https://github.com/openshift/velero/commit/00bf21e6391c243ec428027be201fbfab3e54789) build velero-helper binary for datamover pod
  - [`2f8659949827`](https://github.com/openshift/velero/commit/2f865994982748773c7b9ad9a15c0174c541f2a8) restore: Use warning when Create IsAlreadyExist and Get error
  - [`5b50d0963660`](https://github.com/openshift/velero/commit/5b50d0963660893ffc987ee9dcd760fac4469c60) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`ff826ba4bdac`](https://github.com/openshift/velero/commit/ff826ba4bdac7851872dfacd6be044cab6a30a55) use ubi9-latest to build
  - [`3af55368e614`](https://github.com/openshift/velero/commit/3af55368e6145afd4748db6827acaee46ac07f7b) OADP-4225: add tzdata to Dockerfile.ubi
  - [`2296e451c921`](https://github.com/openshift/velero/commit/2296e451c921d30af94e8a0e45a57368f1f4bf4d) fix: CI (#316)
  - [`d6feb7924219`](https://github.com/openshift/velero/commit/d6feb7924219e1b5e0c50edd0687362322510794) fix: ARM images (#332)
  - [`a4d399a38133`](https://github.com/openshift/velero/commit/a4d399a381332b8f0854157ca2f6944f11acfdc5) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`aa7c099e2f8e`](https://github.com/openshift/velero/commit/aa7c099e2f8e0190141fdcf42ec0a9a51350a327) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`c61c30472b32`](https://github.com/openshift/velero/commit/c61c30472b32c03b413ae14e5ea54045dcf8032c) Downstream only: Rework of Makefile and incusion of lint
  - [`2faddaa89e13`](https://github.com/openshift/velero/commit/2faddaa89e13f2c17094732c265dd109b11f53de) Downstream only - fix lint error in downtream change (#343)
  - [`6276c9439732`](https://github.com/openshift/velero/commit/6276c9439732e5e2a0509ef52b7dd0d86328a63b) run oadp-operator e2e test from the velero repo (#353)
  - [`537ce584ec4a`](https://github.com/openshift/velero/commit/537ce584ec4a9bec170bdda9d488f417faaa61a5) DS Owners
  - [`47f62a845e50`](https://github.com/openshift/velero/commit/47f62a845e507d6d04b9a94526577e3724d784b4) updated controller-gen version
  - [`d0ecccdc3eb9`](https://github.com/openshift/velero/commit/d0ecccdc3eb99ef2c9667dfb074b67f90b406f8b) Include velero-restore-helper binary in velero image (#374)
  - [`8321bec1543d`](https://github.com/openshift/velero/commit/8321bec1543d629ac7abfc89f71d15e92003d0d8) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c64bf69998ee`](https://github.com/openshift/velero/commit/c64bf69998ee20835a37a29747686ef885f03659) UPSTREAM: <drop>: Updating go modules
  - [`f01efa0f15f2`](https://github.com/openshift/velero/commit/f01efa0f15f2e848b97638e89824f5b6c609971c) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`7c093fd4fe63`](https://github.com/openshift/velero/commit/7c093fd4fe631f7a639eb232bdba0bfe6c65082c) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`8ec31affabd3`](https://github.com/openshift/velero/commit/8ec31affabd3e88bd4ca5fe94855302473c1b4ec) UPSTREAM: <drop>: Updating go modules
  - [`d92b606e2f7e`](https://github.com/openshift/velero/commit/d92b606e2f7e28d2d33ce195d6aa37c3d8f2682b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`1e30d2e00bbe`](https://github.com/openshift/velero/commit/1e30d2e00bbe9049caabb7d5f624949bc45599be) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`80a1780dde89`](https://github.com/openshift/velero/commit/80a1780dde892df189d8f610e138c90c9be50355) add konflux.Dockerfile to oadp-1.6
  - [`137ccafca377`](https://github.com/openshift/velero/commit/137ccafca377198e24ada548b93d4a40fbcb2ee1) update velero version to 1.18.0
  - [`423ccac15def`](https://github.com/openshift/velero/commit/423ccac15defefc255ba0ec0c3465a65acdb9516) UPSTREAM: <drop>: Updating go modules
  - [`4cb562b5db7d`](https://github.com/openshift/velero/commit/4cb562b5db7d3c7a9acd785147f6bca27c89bf76) UPSTREAM: <drop>: Updating go modules
  - [`800ebada7dce`](https://github.com/openshift/velero/commit/800ebada7dcee6dd96d060fb97bc3f6e3b358598) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`8718d5c29860`](https://github.com/openshift/velero/commit/8718d5c29860abe54daf806afd9fbcb268b5bed6) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`11a3a1489e14`](https://github.com/openshift/velero/commit/11a3a1489e14791dd84aa2db0151baa9262e6a62) UPSTREAM: <drop>: Updating go modules
  - [`1fc20f97906d`](https://github.com/openshift/velero/commit/1fc20f97906df6a58f36d5a21fa787eeeb2b4f6d) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`baa4ccf1f466`](https://github.com/openshift/velero/commit/baa4ccf1f466e6948b76c7b58188fb460e206c8d) UPSTREAM: <drop>: Updating go modules
  - [`be1b724fa8e5`](https://github.com/openshift/velero/commit/be1b724fa8e52dc9750fb426e6681a342cf5889e) Fix CSI snapshot rate limiter context deadline errors
  - [`e45814ecd2df`](https://github.com/openshift/velero/commit/e45814ecd2df0f92ae7c014210e4984266582955) Fix backup performance regression with includedNamespaces ["*"]
  - [`728f593fdc87`](https://github.com/openshift/velero/commit/728f593fdc8735ebf2aadabfe05b5665a7b27f41) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`98462de607c0`](https://github.com/openshift/velero/commit/98462de607c0b4bf6542b99323bc685e0b0785b1) UPSTREAM: <drop>: Updating go modules
  - [`35781315dd26`](https://github.com/openshift/velero/commit/35781315dd267e5fc30feff2114d8791a182e789) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`980a388da2a6`](https://github.com/openshift/velero/commit/980a388da2a6547c3db354df29ca6c6dcaaee203) Fail fast when golangci-lint version extraction returns empty
  - [`acde06a17cdd`](https://github.com/openshift/velero/commit/acde06a17cddcfe52278fdd29622de3f0525e569) Add joeavaikath to OWNERS
  - [`7d0f2772bc19`](https://github.com/openshift/velero/commit/7d0f2772bc19b82b7eebee26b9a23bf2d18c001f) UPSTREAM: <drop>: Updating go modules
  - [`907daa5e1a4e`](https://github.com/openshift/velero/commit/907daa5e1a4e7438e2df1bfa712a28789692e717) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`c31f1bf40dce`](https://github.com/openshift/velero/commit/c31f1bf40dcea9ac9df7d5dcf2052051724cde04) Remove inactive users from OWNERS
  - [`90fd50e77645`](https://github.com/openshift/velero/commit/90fd50e77645f3db5b138287957a808fff125ef0) UPSTREAM: <drop>: Updating go modules
  - [`c11541905fba`](https://github.com/openshift/velero/commit/c11541905fbaacb2ea09d377fd60ee777868ad6e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`0de4a93fd501`](https://github.com/openshift/velero/commit/0de4a93fd5012d64b38494655e6b64c12b4aab02) ci: gate changelog check to upstream repo on oadp-1.6
  - [`298af6d7dcd0`](https://github.com/openshift/velero/commit/298af6d7dcd0936b16fe637b0833e6e9b5854a4d) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`1b8173e68720`](https://github.com/openshift/velero/commit/1b8173e687204d123f5ca2fd205bd32903284186) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f761217094a2d50e9c41989837b7a933a1) Merge pull request #551 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9bb8423aba58` → `2561b5f76121`
  - [`25402b620981`](https://github.com/openshift/velero/commit/25402b6209817369f26d906b0a9147d7113eba23) [1.18] Deprecate inactive maintained packages (#9912)
  - [`89e8642d3d92`](https://github.com/openshift/velero/commit/89e8642d3d921aae36cc26f2b59c959c1ecf4420) Fix PodVolumeBackup metadata loss on fs-backup timeout (#9995)
  - [`ef2eb6f78a41`](https://github.com/openshift/velero/commit/ef2eb6f78a41ec9b7e0ff1ba61003679527a0d79) Fix changelog filename for cherry-pick PR #9999
  - [`2fcac2285bf2`](https://github.com/openshift/velero/commit/2fcac2285bf2fe15d76be4a16089f007fccadfe8) Merge pull request #9999 from shubham-pampattiwar/cherry-pick-9995-release-1.18
  - [`a5d55474cc24`](https://github.com/openshift/velero/commit/a5d55474cc24c8f330111c8aa8017efb386b735c) Add maintainers as code owners (#9998) (#10002)
  - [`81f7a2457259`](https://github.com/openshift/velero/commit/81f7a2457259b575ef973b73889fe059c56f2286) Merge pull request #9783 from adam-jian-zhang/backup-filter-design
  - [`0fd77fd04c00`](https://github.com/openshift/velero/commit/0fd77fd04c009551e6efa2983e0e8cae1668b5fb) Merge pull request #9821 from adam-jian-zhang/enhance-backup-filters-interface
  - [`38a2ebf175bf`](https://github.com/openshift/velero/commit/38a2ebf175bfaaa39d17ad5be76c0fc3e6cafa3d) Merge pull request #9840 from adam-jian-zhang/legacy_filters_incompatibility_validation
  - [`fe7a7456f601`](https://github.com/openshift/velero/commit/fe7a7456f601acb52947b2fb16ae297941d7a256) Merge pull request #9847 from adam-jian-zhang/cluster-scoped-filter-policy-validation
  - [`385ac961e5c2`](https://github.com/openshift/velero/commit/385ac961e5c2a21960aaa82030669aaf9d4ff836) Merge pull request #9848 from adam-jian-zhang/namespaced-filter-policies-validation
  - [`837c085ea47d`](https://github.com/openshift/velero/commit/837c085ea47da9f284d9fe85f5502f3f2a65413e) Merge pull request #9880 from adam-jian-zhang/backup-filters-core
  - [`78647768c444`](https://github.com/openshift/velero/commit/78647768c4442f5e5c226e119d367777d21d9046) Merge pull request #9881 from adam-jian-zhang/backup-filters-cli
  - [`0af087c19a17`](https://github.com/openshift/velero/commit/0af087c19a17bdf973515589831af3b4ee7b678c) Merge pull request #9908 from adam-jian-zhang/cache-ns-filter-lookup
  - [`72b2fb2dc06d`](https://github.com/openshift/velero/commit/72b2fb2dc06d420a37fa9ba85ccd2eabd6237768) add change logs
  - [`8e6fb316a2ed`](https://github.com/openshift/velero/commit/8e6fb316a2edfcc1cfe6bc9ea1b8e31afa857cee) Merge pull request #10011 from adam-jian-zhang/fine-grained-backup-filters-for-1.18
  - [`2190f8795027`](https://github.com/openshift/velero/commit/2190f8795027a176dbb905842f98078860a24f31) docs(volume-policy): propose PVC volume mode and access mode criteria
  - [`97a0375a8d2e`](https://github.com/openshift/velero/commit/97a0375a8d2efda7ca412f9589f8bcb048b9d3a2) feat(resourcepolicies): support PVC volume mode and access mode matching
  - [`9cc2a4979192`](https://github.com/openshift/velero/commit/9cc2a4979192954d9e12a739a9c17e1e393a9024) Design for global volume policies
  - [`f28850e11734`](https://github.com/openshift/velero/commit/f28850e11734aca38a2d642ef3c9017963790410) feat(backup): add global backup volume policies
  - [`5675a744d9a4`](https://github.com/openshift/velero/commit/5675a744d9a4deeeeb4043bf431dfd0ca36da351) Merge pull request #10012 from chlins/cp/global-policy
  - [`3ecec1fd820a`](https://github.com/openshift/velero/commit/3ecec1fd820ae344ec1dc92347a263059579e1f2) restore filter enhancement (#9924)
  - [`6e3f613904db`](https://github.com/openshift/velero/commit/6e3f613904dbe0c8d08eec0ef8f89cdd17825d7f) Merge pull request #9939 from adam-jian-zhang/resource_policy_for_restore
  - [`6b34d9bf95fc`](https://github.com/openshift/velero/commit/6b34d9bf95fc7d41bca83477c8cac20f581d6c77) Merge pull request #9946 from adam-jian-zhang/restore_filters_via_resource_policy
  - [`e3bfce3697db`](https://github.com/openshift/velero/commit/e3bfce3697dbce61e686e57f0746effa0da12e35) add cli for create/view restore resource policies (#9966)
  - [`fdc22a921724`](https://github.com/openshift/velero/commit/fdc22a9217240cb0d0719a7f3df12014c9b247f3) Merge pull request #9989 from adam-jian-zhang/fix-globalExcludes-lookup
  - [`042f49005dd0`](https://github.com/openshift/velero/commit/042f49005dd027af99c2817511f4e8f24e419c2f) consolidated change logs
  - [`99a8590b17ce`](https://github.com/openshift/velero/commit/99a8590b17ceff6e5005fceb237b400656d76f7b) Merge pull request #10015 from adam-jian-zhang/fine-grained-restore-filters-for-1.18
  - [`16f0df492a18`](https://github.com/openshift/velero/commit/16f0df492a18f30d9d13908fb935842db55b4f67) issue 9997: cancel ongoing PVB on timeout (#10039)
  - [`202778a386cc`](https://github.com/openshift/velero/commit/202778a386cc8fa0c1f56ce4a97b0b1644fd1550) Prioritize exact namespace match in restore (#10033)
  - [`893000a36984`](https://github.com/openshift/velero/commit/893000a36984455b931bf37e30f4219b69044c69) update changelog id to match PR
  - [`bf0ad2949de0`](https://github.com/openshift/velero/commit/bf0ad2949de0c8a7f6ca9276406eaa0518498193) Merge pull request #10052 from adam-jian-zhang/prioritize-exact-ns-match-for-1.18
  - [`ad0f74ee9dee`](https://github.com/openshift/velero/commit/ad0f74ee9deed646c150e8acf0c2ee5dbbe9f0c5) [Cherry-pick]Set based label selectors for 1.18 (#10072)
  - [`8b761803ff3e`](https://github.com/openshift/velero/commit/8b761803ff3e743bcc14f7d5657585eb817bb9ff) [Cherry-Pick] RIA MustInclude annotation and VSC fix for 1.18 (#10101)
  - [`101496d5a3bd`](https://github.com/openshift/velero/commit/101496d5a3bd9c573fdc3c2ef9499a82f620ae0a) add documentation for fine-grained restore filters
  - [`e41322700993`](https://github.com/openshift/velero/commit/e41322700993a777e1eb1d836038641d9f28fa40) Merge pull request #10164 from adam-jian-zhang/restore-filters-guide-for-1.18
  - [`4e19118e04d1`](https://github.com/openshift/velero/commit/4e19118e04d167703e66ed8462e1b0a7d12c1633) 1.18: Backport #10047: Fix restore-wait init container ignoring pod-level securityContext (#10224)
  - [`843a3b4696ee`](https://github.com/openshift/velero/commit/843a3b4696ee6de07ada00d36df455d954349903) Backport typo fixes from #10192 (#10222)
  - [`636be631a47d`](https://github.com/openshift/velero/commit/636be631a47db220c783d8283c96026dd8aebccd) Backport #10250: fix pvr deadlock
  - [`d469d8112541`](https://github.com/openshift/velero/commit/d469d81125418e88afee1103f67c0faf39bb9735) Add changelog for release 10263
  - [`2454335c80a4`](https://github.com/openshift/velero/commit/2454335c80a4a5df3353c9a8b00ea724e302a77b) Merge pull request #10263 from velero-io/copilot/backport-10250
  - [`3872b039bb30`](https://github.com/openshift/velero/commit/3872b039bb3083b716143254b50b523b046916ef) Remove PVC and PV inclusion check during creating PVR.
  - [`ffe6cffe3769`](https://github.com/openshift/velero/commit/ffe6cffe376907fcbcd001dc5ef89dba3ecf7c02) Merge pull request #10319 from blackpiglet/jxun/1.18_remove_pvc_pv_check_for_pvr_creation
  - [`7922bb33c24d`](https://github.com/openshift/velero/commit/7922bb33c24de2d198cb5bcb66626cd645fac48f) Support copying namespace-scoped secrets/configmaps for backup and restore PVC provisioning
  - [`cda5aab24dd6`](https://github.com/openshift/velero/commit/cda5aab24dd6011107015b2e3c71edf9256040ad) Merge pull request #10335 from shubham-pampattiwar/cherry-pick/9920-release-1.18
  - [`25a2a449cb46`](https://github.com/openshift/velero/commit/25a2a449cb4672a1eb3cb45eb4854e9207c7eba9) Only sync finished backups from object storage (#10347)
  - [`61a4cdd09cf3`](https://github.com/openshift/velero/commit/61a4cdd09cf3e91373acaf88e4df1e7dc28e831f) fix repo connection contest of the two repositories with the same storage type
  - [`301ed14dbdec`](https://github.com/openshift/velero/commit/301ed14dbdec217947ef94e0181cc53498e4c535) Fix e2e kind matrix misparsing pre-release node tags (#10359) (#10378)
  - [`27453d2dc504`](https://github.com/openshift/velero/commit/27453d2dc504e4f8a15aa7d369a5d4091083b15c) Merge branch 'release-1.18' into release-1.18
  - [`b6c763badfe8`](https://github.com/openshift/velero/commit/b6c763badfe8a6c470501b72c9d3ec10bb70a7d4) Merge pull request #10377 from Lyndon-Li/release-1.18
  - [`ec1a1d7d1895`](https://github.com/openshift/velero/commit/ec1a1d7d18956c93ade5fbfda3d524a33c176765) Avoid io.ReadAll in buildFinalTarball() (#10311) (#10387)
  - [`651e74097719`](https://github.com/openshift/velero/commit/651e740977196e3ba148b3fe55c9f70f4a87c2a2) Avoid duplicated InitContainer names generated in velero install CLI.
  - [`882d409195f7`](https://github.com/openshift/velero/commit/882d409195f759dcf2f89887312e632d981c0e6e) Merge pull request #10396 from blackpiglet/jxun/1.18_resolve_duplicate_initCotainer_name
  - [`3cd1a6947e94`](https://github.com/openshift/velero/commit/3cd1a6947e94f1c6c6af64d9574328f17633d4c3) fix log format string mismatches that produce wrong or mangled output (#10370)
  - [`827c6e3bcd2a`](https://github.com/openshift/velero/commit/827c6e3bcd2abddbdb99b94ab6ad1466d3d1d539) Create changelog entry for release 10392-samay43
  - [`7770a0884e0b`](https://github.com/openshift/velero/commit/7770a0884e0bdc423b405717c9528de6be2436d7) [cherry-pick release-1.18] Fast-fail backup when built-in data mover has no running node-agent (#10360)
  - [`a171687dd75e`](https://github.com/openshift/velero/commit/a171687dd75e2ebc81562b946a164c442d8110ad) fix node agent rediness check issue
  - [`e21fd918c471`](https://github.com/openshift/velero/commit/e21fd918c47145ce5047dcbcde335123fcf41515) chore(deps): bump golang.org/x libs to fix CVEs (release-1.18)
  - [`ba3d50ff7abe`](https://github.com/openshift/velero/commit/ba3d50ff7abe2b616d507b953b8a91d85f5808e9) Merge pull request #10405 from Joeavaikath/backport-10397-release-1.18
  - [`793f4d62d6b4`](https://github.com/openshift/velero/commit/793f4d62d6b41a3f3815d716653a3f44071ee57a) Merge branch 'release-1.18' into cherry-pick/10402-release-1.18
  - [`8ee1cf013789`](https://github.com/openshift/velero/commit/8ee1cf0137897de8626072acdcfbbe0bb2a71fe5) Merge pull request #10408 from Joeavaikath/cherry-pick/10402-release-1.18
  - [`3e55988c5663`](https://github.com/openshift/velero/commit/3e55988c566330dae0cbe3c3613475b729eb3b84) Fix LoadAffinity mutation accumulating OS node selector terms (#10342)
  - [`cd5f8064a6d7`](https://github.com/openshift/velero/commit/cd5f8064a6d781fc6c63c7e0b499aceb41b97ad7) Apply remaining changes
  - [`46cd67c8a279`](https://github.com/openshift/velero/commit/46cd67c8a2792b7f5051d59299dd308a885e9916) Add new changelog for unreleased updates
  - [`3f4415d16f1f`](https://github.com/openshift/velero/commit/3f4415d16f1fb508d8e016c1120bdee0d71c9274) Fix go.sum: restore checksum entries needed by go.mod
  - [`2b49e8e0ce4f`](https://github.com/openshift/velero/commit/2b49e8e0ce4f82236bd608cf10ebfbb57ec904d7) Validate kind node tags before adding to e2e test matrix (#10407)
  - [`cedd89affff3`](https://github.com/openshift/velero/commit/cedd89affff3c8f400bee23ab644db459c308937) Merge branch 'release-1.18' into copilot/backport-10342
  - [`02dd30a9009d`](https://github.com/openshift/velero/commit/02dd30a9009d71c11a15ecf5e6c7072bc9dc266b) Merge pull request #10348 from velero-io/copilot/backport-10342
  - [`79f6249110f9`](https://github.com/openshift/velero/commit/79f6249110f9b776787f3ff646c878ca058b0245) Bump google.golang.org/grpc to v1.82.1 to fix CVE
  - [`2b8da49df1d2`](https://github.com/openshift/velero/commit/2b8da49df1d2703e9d0a0872f6a90c0f99326f42) Bump dependencies in restic patch to fix CVEs
  - [`32db61415442`](https://github.com/openshift/velero/commit/32db61415442670fd915e4ef2d53c3a8b8d3a9d4) Bump base images and Go version to fix CVEs
  - [`69dbce1fea5b`](https://github.com/openshift/velero/commit/69dbce1fea5be8430b32486aad7849fee6cf5bdd) Delete Requeue from ctrl.Result, because Requeue is deprecated by controller-runtime.
  - [`438942cc55e3`](https://github.com/openshift/velero/commit/438942cc55e35bb2f18aebbc8ae535fbd53e35c3) Merge pull request #10420 from blackpiglet/jxun/fix_cves_for_1.18.3
  - [`c205acd54b34`](https://github.com/openshift/velero/commit/c205acd54b3473298e11e5acf513a76245abbd0f) Merge branch 'release-1.18' into backport-10370-to-release-1.18
  - [`e2610c78607f`](https://github.com/openshift/velero/commit/e2610c78607f8ae13d7cef0fdac7656af8309ad4) Merge pull request #10392 from velero-io/backport-10370-to-release-1.18
  - [`ddbd646eb715`](https://github.com/openshift/velero/commit/ddbd646eb715659b9898d64011a5d0764901a7c6) [Backport release-1.18] fix(restore_finalizer): bound WaitRestoreExecHook poll with resourceT… (#10394)
  - [`b521c555cd7c`](https://github.com/openshift/velero/commit/b521c555cd7c8b11176aa773402e978866bb0bee) 1.18: #9795: Skip DeleteSnapshot when ProviderSnapshotID is empty (#10381)
  - [`3f70a01dfad8`](https://github.com/openshift/velero/commit/3f70a01dfad81505c5f204a2d58601d70a045955) add 1.18.3 changelog
  - [`6e8f61c35f5c`](https://github.com/openshift/velero/commit/6e8f61c35f5cecd388f395c0dcd51456270a621a) Merge pull request #10450 from Lyndon-Li/release-1.18
  - [`846df4162cc1`](https://github.com/openshift/velero/commit/846df4162cc155affe1f1edf55f8d8ae3c4d323d) merge upstream/v1.18.3-rc.1 into oadp-1.6
  - [`4f799e20b7c8`](https://github.com/openshift/velero/commit/4f799e20b7c839900cb45c59df00bf20c663105b) skip subresource in resource discovery (#6688)
  - [`e939ea032aad`](https://github.com/openshift/velero/commit/e939ea032aadeff5b0bfff4e512264fedc5c6d77) fix issue 6753
  - [`ae185bc5f05d`](https://github.com/openshift/velero/commit/ae185bc5f05da51b4413f94c3b3126e1ed597410) Update restore controller logic for restore deletion (#6761)
  - [`64515804ab18`](https://github.com/openshift/velero/commit/64515804ab18a6744249018d8e9d84d23d717c53) Fix #6752: add namespace exclude check.
  - [`1ef1a6a1213a`](https://github.com/openshift/velero/commit/1ef1a6a1213a69ede8f77ae400196bb1a9f7815b) add csi snapshot data movement doc
  - [`573521db54f1`](https://github.com/openshift/velero/commit/573521db54f140a163762ded050f69c274001cd3) Modify changelogs for v1.12
  - [`f410c0ac69f3`](https://github.com/openshift/velero/commit/f410c0ac69f3a238243db74ed706a3663f1b6d80) issue 6786:always delete VSC regardless of the deletion policy
  - [`f6ceaa63885a`](https://github.com/openshift/velero/commit/f6ceaa63885a7a8dcaf659f8d946ff25450c5953) issue: move plugin depdending podvolume functions to util pkg
  - [`88bebc8d379a`](https://github.com/openshift/velero/commit/88bebc8d379a2b562c7bb356cab0f1fcdae17690) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`5bb097f05a75`](https://github.com/openshift/velero/commit/5bb097f05a75b1b57693591584e7eb6b2ffb055c) changelog
  - [`e933a512fc68`](https://github.com/openshift/velero/commit/e933a512fc6874f87f0b65dbf160be4464729df8) Add support for block volumes (#6680) (#6897)
  - [`e37b0bab1170`](https://github.com/openshift/velero/commit/e37b0bab1170c32675bb07228e5d0de5b3ad21b4) Replace the base image with paketobuildpacks image
  - [`0679fb893587`](https://github.com/openshift/velero/commit/0679fb8935874e207c97eb29ecc09d3bc17dd638) issue 6734: spread backup pod evenly
  - [`dc3d6da9d591`](https://github.com/openshift/velero/commit/dc3d6da9d59134cae06d3b94fa9d7502cc8dfd82) Add doc links for new features to release note
  - [`7cb083f0e08c`](https://github.com/openshift/velero/commit/7cb083f0e08cefd4035daf6d9f6e78425b9e91ff) fix issue 6647
  - [`28fbac5f1442`](https://github.com/openshift/velero/commit/28fbac5f1442709464599d7d6a4b76d384f76d50) Perf improvements for existing resource restore
  - [`0b3e1b7952d2`](https://github.com/openshift/velero/commit/0b3e1b7952d27743208e3722370d05a19ff3f140) issue #6807: Retry failed create when using generateName
  - [`f5ff437cf35e`](https://github.com/openshift/velero/commit/f5ff437cf35e240726486ed1fc425dea7ca4c86a) Import auth provider plugins
  - [`5db9b590cdac`](https://github.com/openshift/velero/commit/5db9b590cdacf74fa82a98f9417f8df400c08a73) Add v1.12.1 changelog
  - [`1906282f3adf`](https://github.com/openshift/velero/commit/1906282f3adfd3a66d8ddd043dec00d52f6eec5d) Make Windows build skip BlockMode code.
  - [`eba44afb68b5`](https://github.com/openshift/velero/commit/eba44afb68b546d0707cc864c8a41181286ab3cf) udmrepo use region specified in BSL when s3URL is empty
  - [`ff86de1b1255`](https://github.com/openshift/velero/commit/ff86de1b1255fc87bf928fb3752f31943ae15f56) Change v1.12.1 changelog
  - [`9a61120b2643`](https://github.com/openshift/velero/commit/9a61120b2643c7bfdb16041bcbf0ff5504d76dd2) Dockerfile.ubi/travis local files
  - [`0beeed1e0e36`](https://github.com/openshift/velero/commit/0beeed1e0e361c7104965d64983c8b52a7c5fff7) Add BZ + Publish automation to repo (#82)
  - [`8c0a15ff0bfa`](https://github.com/openshift/velero/commit/8c0a15ff0bfa1c7b43cc2859eb9d9c64250bde41) remove dependabot config from fork
  - [`afe54eca8895`](https://github.com/openshift/velero/commit/afe54eca88955dd84eb689c557bacdfd879351fc) Create Makefile.prow
  - [`a4a4af60b6cc`](https://github.com/openshift/velero/commit/a4a4af60b6cc50c1c7122ebe87f1b2429054deae) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00bf21e6391c`](https://github.com/openshift/velero/commit/00bf21e6391c243ec428027be201fbfab3e54789) build velero-helper binary for datamover pod
  - [`2f8659949827`](https://github.com/openshift/velero/commit/2f865994982748773c7b9ad9a15c0174c541f2a8) restore: Use warning when Create IsAlreadyExist and Get error
  - [`5b50d0963660`](https://github.com/openshift/velero/commit/5b50d0963660893ffc987ee9dcd760fac4469c60) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`ff826ba4bdac`](https://github.com/openshift/velero/commit/ff826ba4bdac7851872dfacd6be044cab6a30a55) use ubi9-latest to build
  - [`3af55368e614`](https://github.com/openshift/velero/commit/3af55368e6145afd4748db6827acaee46ac07f7b) OADP-4225: add tzdata to Dockerfile.ubi
  - [`2296e451c921`](https://github.com/openshift/velero/commit/2296e451c921d30af94e8a0e45a57368f1f4bf4d) fix: CI (#316)
  - [`d6feb7924219`](https://github.com/openshift/velero/commit/d6feb7924219e1b5e0c50edd0687362322510794) fix: ARM images (#332)
  - [`a4d399a38133`](https://github.com/openshift/velero/commit/a4d399a381332b8f0854157ca2f6944f11acfdc5) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`aa7c099e2f8e`](https://github.com/openshift/velero/commit/aa7c099e2f8e0190141fdcf42ec0a9a51350a327) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`c61c30472b32`](https://github.com/openshift/velero/commit/c61c30472b32c03b413ae14e5ea54045dcf8032c) Downstream only: Rework of Makefile and incusion of lint
  - [`2faddaa89e13`](https://github.com/openshift/velero/commit/2faddaa89e13f2c17094732c265dd109b11f53de) Downstream only - fix lint error in downtream change (#343)
  - [`6276c9439732`](https://github.com/openshift/velero/commit/6276c9439732e5e2a0509ef52b7dd0d86328a63b) run oadp-operator e2e test from the velero repo (#353)
  - [`537ce584ec4a`](https://github.com/openshift/velero/commit/537ce584ec4a9bec170bdda9d488f417faaa61a5) DS Owners
  - [`47f62a845e50`](https://github.com/openshift/velero/commit/47f62a845e507d6d04b9a94526577e3724d784b4) updated controller-gen version
  - [`d0ecccdc3eb9`](https://github.com/openshift/velero/commit/d0ecccdc3eb99ef2c9667dfb074b67f90b406f8b) Include velero-restore-helper binary in velero image (#374)
  - [`8321bec1543d`](https://github.com/openshift/velero/commit/8321bec1543d629ac7abfc89f71d15e92003d0d8) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c64bf69998ee`](https://github.com/openshift/velero/commit/c64bf69998ee20835a37a29747686ef885f03659) UPSTREAM: <drop>: Updating go modules
  - [`f01efa0f15f2`](https://github.com/openshift/velero/commit/f01efa0f15f2e848b97638e89824f5b6c609971c) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`7c093fd4fe63`](https://github.com/openshift/velero/commit/7c093fd4fe631f7a639eb232bdba0bfe6c65082c) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`8ec31affabd3`](https://github.com/openshift/velero/commit/8ec31affabd3e88bd4ca5fe94855302473c1b4ec) UPSTREAM: <drop>: Updating go modules
  - [`d92b606e2f7e`](https://github.com/openshift/velero/commit/d92b606e2f7e28d2d33ce195d6aa37c3d8f2682b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`1e30d2e00bbe`](https://github.com/openshift/velero/commit/1e30d2e00bbe9049caabb7d5f624949bc45599be) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`80a1780dde89`](https://github.com/openshift/velero/commit/80a1780dde892df189d8f610e138c90c9be50355) add konflux.Dockerfile to oadp-1.6
  - [`137ccafca377`](https://github.com/openshift/velero/commit/137ccafca377198e24ada548b93d4a40fbcb2ee1) update velero version to 1.18.0
  - [`423ccac15def`](https://github.com/openshift/velero/commit/423ccac15defefc255ba0ec0c3465a65acdb9516) UPSTREAM: <drop>: Updating go modules
  - [`4cb562b5db7d`](https://github.com/openshift/velero/commit/4cb562b5db7d3c7a9acd785147f6bca27c89bf76) UPSTREAM: <drop>: Updating go modules
  - [`800ebada7dce`](https://github.com/openshift/velero/commit/800ebada7dcee6dd96d060fb97bc3f6e3b358598) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`8718d5c29860`](https://github.com/openshift/velero/commit/8718d5c29860abe54daf806afd9fbcb268b5bed6) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`11a3a1489e14`](https://github.com/openshift/velero/commit/11a3a1489e14791dd84aa2db0151baa9262e6a62) UPSTREAM: <drop>: Updating go modules
  - [`1fc20f97906d`](https://github.com/openshift/velero/commit/1fc20f97906df6a58f36d5a21fa787eeeb2b4f6d) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`baa4ccf1f466`](https://github.com/openshift/velero/commit/baa4ccf1f466e6948b76c7b58188fb460e206c8d) UPSTREAM: <drop>: Updating go modules
  - [`be1b724fa8e5`](https://github.com/openshift/velero/commit/be1b724fa8e52dc9750fb426e6681a342cf5889e) Fix CSI snapshot rate limiter context deadline errors
  - [`e45814ecd2df`](https://github.com/openshift/velero/commit/e45814ecd2df0f92ae7c014210e4984266582955) Fix backup performance regression with includedNamespaces ["*"]
  - [`728f593fdc87`](https://github.com/openshift/velero/commit/728f593fdc8735ebf2aadabfe05b5665a7b27f41) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`98462de607c0`](https://github.com/openshift/velero/commit/98462de607c0b4bf6542b99323bc685e0b0785b1) UPSTREAM: <drop>: Updating go modules
  - [`35781315dd26`](https://github.com/openshift/velero/commit/35781315dd267e5fc30feff2114d8791a182e789) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`980a388da2a6`](https://github.com/openshift/velero/commit/980a388da2a6547c3db354df29ca6c6dcaaee203) Fail fast when golangci-lint version extraction returns empty
  - [`acde06a17cdd`](https://github.com/openshift/velero/commit/acde06a17cddcfe52278fdd29622de3f0525e569) Add joeavaikath to OWNERS
  - [`7d0f2772bc19`](https://github.com/openshift/velero/commit/7d0f2772bc19b82b7eebee26b9a23bf2d18c001f) UPSTREAM: <drop>: Updating go modules
  - [`907daa5e1a4e`](https://github.com/openshift/velero/commit/907daa5e1a4e7438e2df1bfa712a28789692e717) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`c31f1bf40dce`](https://github.com/openshift/velero/commit/c31f1bf40dcea9ac9df7d5dcf2052051724cde04) Remove inactive users from OWNERS
  - [`90fd50e77645`](https://github.com/openshift/velero/commit/90fd50e77645f3db5b138287957a808fff125ef0) UPSTREAM: <drop>: Updating go modules
  - [`c11541905fba`](https://github.com/openshift/velero/commit/c11541905fbaacb2ea09d377fd60ee777868ad6e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`0de4a93fd501`](https://github.com/openshift/velero/commit/0de4a93fd5012d64b38494655e6b64c12b4aab02) ci: gate changelog check to upstream repo on oadp-1.6
  - [`298af6d7dcd0`](https://github.com/openshift/velero/commit/298af6d7dcd0936b16fe637b0833e6e9b5854a4d) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`1b8173e68720`](https://github.com/openshift/velero/commit/1b8173e687204d123f5ca2fd205bd32903284186) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f761217094a2d50e9c41989837b7a933a1) Merge pull request #551 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `b85b84a03536` → `a5b9844d569d`
  - [`54030520150b`](https://github.com/migtools/oadp-non-admin/commit/54030520150b98adab027aece46d8491b2964034) UPSTREAM: <drop>: Updating go modules
  - [`63a89f8a54a7`](https://github.com/migtools/oadp-non-admin/commit/63a89f8a54a7df381fdadf2ba21aa0d1a0d1fb44) Merge pull request #375 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`fca339487937`](https://github.com/migtools/oadp-non-admin/commit/fca339487937409c641a38557d02d46c90fae201) UPSTREAM: <drop>: Updating go modules
  - [`b11ee8933ed4`](https://github.com/migtools/oadp-non-admin/commit/b11ee8933ed46ee8edbc339baa7c5e11d50d1cad) UPSTREAM: <drop>: make manifests update
  - [`f7afa6bd12fc`](https://github.com/migtools/oadp-non-admin/commit/f7afa6bd12fc2c7b5d811c15ddd6b872c35b3d3b) Merge pull request #378 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`b97fcebcbd90`](https://github.com/migtools/oadp-non-admin/commit/b97fcebcbd908651bcd3ebb3ec2f6ccc857875c3) OADP-7895 : Fix for oc oadp nonadmin backup describe shows Pod Volume Backups: <none included>
  - [`a5b9844d569d`](https://github.com/migtools/oadp-non-admin/commit/a5b9844d569dd4eeffd0fc5731132ea7b43db955) Merge pull request #379 from openshift-cherrypick-robot/cherry-pick-377-to-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `f72da482f222` → `bbd94e2895e1`
  - [`182d32c1bf08`](https://github.com/openshift/oadp-operator/commit/182d32c1bf08052fd68801b3bb6cb15daf15e7fd) fix: check errors.IsNotFound before failing DaemonSet delete in NodeAgent reconcile
  - [`1d05fc84ea2d`](https://github.com/openshift/oadp-operator/commit/1d05fc84ea2d2277d55bc6bdeb42fa7e770b6a6d) UPSTREAM: <drop>: Updating go modules
  - [`a471adbd65b0`](https://github.com/openshift/oadp-operator/commit/a471adbd65b0b4eba5605c7429b5f62b958d0180) Bump CSV metadata to v1.6.2
  - [`5f76dac0b5ce`](https://github.com/openshift/oadp-operator/commit/5f76dac0b5ceb5d8ce30db196d503a9cfbeccfd5) Merge pull request #2374 from kaovilai/fix-nodeagent-daemonset-notfound-1.6
  - [`16f3955743b1`](https://github.com/openshift/oadp-operator/commit/16f3955743b18bb148e74cbd6e8e0305903032f4) Merge pull request #2401 from Joeavaikath/bump-csv-1.6.2
  - [`ee505b775046`](https://github.com/openshift/oadp-operator/commit/ee505b77504641935255eccf1d071dcea31c4ff1) Merge pull request #2400 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`4f5d0eb06791`](https://github.com/openshift/oadp-operator/commit/4f5d0eb067915a602ddbb02d20711e04e624bf02) Migrate Claude e2e failure analysis to claude-ai-helpers step-registry
  - [`7eb81de355ee`](https://github.com/openshift/oadp-operator/commit/7eb81de355ee52c08a01d35df1317c7d289ff747) Rewrite design doc for claude-ai-helpers step-registry architecture
  - [`6322b058336b`](https://github.com/openshift/oadp-operator/commit/6322b058336b66d7b9948229617b1630fe6c28d7) Merge pull request #2409 from kaovilai/issue-2407-claude-ai-helpers-migration-1.6
  - [`64d9ac583791`](https://github.com/openshift/oadp-operator/commit/64d9ac583791aa5dde584ba521a2b0c7f564de89) fix(e2e): pin MCE to stable-2.8, matching the real HCP target env
  - [`5d5b2efbed5b`](https://github.com/openshift/oadp-operator/commit/5d5b2efbed5b600af1c3cc893c6882220a459917) fix(e2e): make MCE channel pin conditional on cluster OCP version
  - [`7f38a33cecc2`](https://github.com/openshift/oadp-operator/commit/7f38a33cecc2791210324012a0094105868e2f87) fix(e2e): bound diagnostics context, redact logged errors and log lines
  - [`542412f1e1fa`](https://github.com/openshift/oadp-operator/commit/542412f1e1fa91c194eaaf1903e7c55d18a3ddc9) Merge pull request #2412 from openshift-cherrypick-robot/cherry-pick-2406-to-oadp-1.6
  - [`a272dc44bcb0`](https://github.com/openshift/oadp-operator/commit/a272dc44bcb0631d5d49b9ecc04f7a8ae5ec4786) e2e: add cacert tests using in-cluster minio with TLS
  - [`e1cceda7f270`](https://github.com/openshift/oadp-operator/commit/e1cceda7f27090b07bc44f715cf29043e653afeb) Merge pull request #2422 from openshift-cherrypick-robot/cherry-pick-2395-to-oadp-1.6
  - [`580520d03362`](https://github.com/openshift/oadp-operator/commit/580520d033622703c3ab862fed67e556277d032b) fix(e2e): TEST_VIRT excludes kdm specs, split-job support
  - [`cb3554a76996`](https://github.com/openshift/oadp-operator/commit/cb3554a76996b17ad0f12cbcd6708e9baebb719d) fix(e2e): distinguish unset vs explicit TEST_VIRT_KDM=false
  - [`7d620e1d141e`](https://github.com/openshift/oadp-operator/commit/7d620e1d141e2b77f121bed4e706824d2932bfb5) Merge pull request #2424 from openshift-cherrypick-robot/cherry-pick-2423-to-oadp-1.6
  - [`61d429ffab31`](https://github.com/openshift/oadp-operator/commit/61d429ffab31189e5f91de2d5ced2915952d35d5) feat: Add NetworkPolicy support for OADP operands (OADP-6074)
  - [`ceb7cd2acb65`](https://github.com/openshift/oadp-operator/commit/ceb7cd2acb6532c8fe008bd6b1691f3ac759d575) test(networkpolicy): add comprehensive unit tests for NetworkPolicy reconciliation
  - [`068f9891cd16`](https://github.com/openshift/oadp-operator/commit/068f9891cd16ec646bd229a30d6ca8902b9770fc) fix(networkpolicy): add NetworkPolicy for OADP operator pod itself
  - [`729cf442339d`](https://github.com/openshift/oadp-operator/commit/729cf442339d8b151f4fd2555923826c45323037) fix(networkpolicy): add NetworkPolicies for CLI and VMDP server pods
  - [`973599361437`](https://github.com/openshift/oadp-operator/commit/973599361437b04afb172ae224c2ce2d9dea5112) fix(networkpolicy): gate reconcile logs/events on actual op result
  - [`1554a6f66dfe`](https://github.com/openshift/oadp-operator/commit/1554a6f66dfe2ea9c86a45afe0bb5f873acbb035) Harden NetworkPolicy egress and cover Velero mover/maintenance pods
  - [`e1756dbd8912`](https://github.com/openshift/oadp-operator/commit/e1756dbd8912b256ff27680c56da57de8cd4911c) fix: remove unused revive nolint directive in isNodeAgentCMRequired
  - [`6b299b56d1f6`](https://github.com/openshift/oadp-operator/commit/6b299b56d1f628547acee1d40985fab698fcb9f1) fix: allow kubelet health-probe port and scope repo-maintenance CM to node-agent
  - [`b07d83fd49c4`](https://github.com/openshift/oadp-operator/commit/b07d83fd49c4b728e360747ba3f9e4aa601435a8) fix: scope operator/velero metrics ingress to monitoring namespace, assert IsNotFound in NP tests
  - [`8c7846f191ba`](https://github.com/openshift/oadp-operator/commit/8c7846f191ba2dd9a32361bae90fe5cf470aa8cf) test: allow ingress to cacert e2e minio fixture under default-deny NetworkPolicy
  - [`1052322010a2`](https://github.com/openshift/oadp-operator/commit/1052322010a26c9f4bf231adf0c5a3b52f38afba) fix: allow unrestricted egress for operator pod NetworkPolicy
  - [`61e909ed00b1`](https://github.com/openshift/oadp-operator/commit/61e909ed00b1f30887e8dde356abb4fe634fc3f6) fix: retry NetworkPolicy reconcile on AlreadyExists to avoid DPA reconcile stalls
  - [`a128af0fa1ed`](https://github.com/openshift/oadp-operator/commit/a128af0fa1ed3101f975a7815036ace1b2013ea1) fix: reconcile default-deny NetworkPolicy last, after all allow-NPs
  - [`bf57a0608169`](https://github.com/openshift/oadp-operator/commit/bf57a06081693e2a89f17f89394e533460f1beeb) fix: add NetworkPolicy for KubeVirt datamover's dynamically-spawned pods
  - [`259f8345b293`](https://github.com/openshift/oadp-operator/commit/259f8345b293495ccc617bf0579c24b9ed9c3e47) Merge pull request #2426 from openshift-cherrypick-robot/cherry-pick-2405-to-oadp-1.6
  - [`c8f9b61b1b1e`](https://github.com/openshift/oadp-operator/commit/c8f9b61b1b1e9e82853504a0660b6110a877219e) test: unpend two kdm restore PIts, fixing bugs found via live e2e validation
  - [`9c07107fde8b`](https://github.com/openshift/oadp-operator/commit/9c07107fde8b8263a17ee3d821ab3fcdea435a7c) test: unit test FilterLogLinesContaining/CheckIfFlakeOccurred with real kdm-controller log data
  - [`654850e9894e`](https://github.com/openshift/oadp-operator/commit/654850e9894ea0435b233ef7dd0521be515bca55) docs: record name-bearing status of each flake pattern for CheckIfFlakeOccurred
  - [`ce314578fcae`](https://github.com/openshift/oadp-operator/commit/ce314578fcae53bd3ef8af0d83d023c0f5abdbc8) test: temporarily override kdm-controller image with a fix build for two unmerged upstream PRs
  - [`2ce4aa9f8422`](https://github.com/openshift/oadp-operator/commit/2ce4aa9f842219e098a0daef84cc8926e2802abb) test: remove #208/#212 flake patterns, now fixed and confirmed live
  - [`50c80695a4dc`](https://github.com/openshift/oadp-operator/commit/50c80695a4dc65fc2cd57bb6321465f2ef8275e4) fix: don't fail must-gather check on the expected unsupportedOverrides warning
  - [`1d036c266bf8`](https://github.com/openshift/oadp-operator/commit/1d036c266bf855c156643d7e3bdc152bbd898d07) test: bump kdm-controller override to combined-208-212v2-test
  - [`4d5897ad1de6`](https://github.com/openshift/oadp-operator/commit/4d5897ad1de66cb98c4d415b81500ddb1d27c9f9) test: bump kdm-controller override to combined-208-212v3-test
  - [`0777f1e429ee`](https://github.com/openshift/oadp-operator/commit/0777f1e429eef37910da1d9f957e0f352df9e8b3) fix: also detect VMB-never-gets-any-condition as the CNV-85377/#18949 flake
  - [`b32b10d082b5`](https://github.com/openshift/oadp-operator/commit/b32b10d082b52a91b321eba442eef7f8292f6d4d) fix: send HCO spec.featureGates in its real array shape, not an object
  - [`814f9439a6b2`](https://github.com/openshift/oadp-operator/commit/814f9439a6b2ced2c6a47298fb46d76db820e1cb) Revert "fix: send HCO spec.featureGates in its real array shape, not an object"
  - [`10a5d613e2b5`](https://github.com/openshift/oadp-operator/commit/10a5d613e2b5f7b83a005e4dc3a2d622c23909fe) fix: prefer HCO v1 API over v1beta1, avoiding its conversion webhook
  - [`a030c9ccf7fc`](https://github.com/openshift/oadp-operator/commit/a030c9ccf7fca320d6bd87bb2479d95a3838c981) fix: clear stuck VMB finalizers in shared deleteNamespace, not just virt's own path
  - [`2f7ec4cf64f4`](https://github.com/openshift/oadp-operator/commit/2f7ec4cf64f4da26a023232efe4bb3f73a308028) test: remove kdm-controller image override, upstream fixes merged
  - [`e39e6deae2ed`](https://github.com/openshift/oadp-operator/commit/e39e6deae2ed6be9e408d346c5727d87d57f3b4f) fix: make kdm restore checksum verification actually run (#2421 item 1)
  - [`65e6118098ca`](https://github.com/openshift/oadp-operator/commit/65e6118098ca7f518205852da8e625c76a300bb4) UPSTREAM: <drop>: Updating go modules
  - [`c93c9c5cd6d4`](https://github.com/openshift/oadp-operator/commit/c93c9c5cd6d4cdf68500f530038488cad1623a14) UPSTREAM: <drop>: update Velero CRDs @ oadp-1.6
  - [`78b88a7ab0ee`](https://github.com/openshift/oadp-operator/commit/78b88a7ab0ee64fb2166abf87c87cae7b20428f4) UPSTREAM: <drop>: make bundle update
  - [`13fdb5ee57af`](https://github.com/openshift/oadp-operator/commit/13fdb5ee57af23a53ce58f6fa26abc84cba8bc12) Merge pull request #2427 from openshift-cherrypick-robot/cherry-pick-2404-to-oadp-1.6
  - [`ee4817829080`](https://github.com/openshift/oadp-operator/commit/ee4817829080c47d7328e47d69d9e96788a5347e) fix: allow VMFR NetworkPolicy egress to BSL endpoints
  - [`d55672681547`](https://github.com/openshift/oadp-operator/commit/d556726815478188a031b5043be63b0894af073d) Merge pull request #2432 from openshift-cherrypick-robot/cherry-pick-2430-to-oadp-1.6
  - [`bbd94e2895e1`](https://github.com/openshift/oadp-operator/commit/bbd94e2895e186314af97820ca75c7361d02e5bc) Merge pull request #2428 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9bb8423aba58` → `2561b5f76121`
  - [`25402b620981`](https://github.com/openshift/velero/commit/25402b6209817369f26d906b0a9147d7113eba23) [1.18] Deprecate inactive maintained packages (#9912)
  - [`89e8642d3d92`](https://github.com/openshift/velero/commit/89e8642d3d921aae36cc26f2b59c959c1ecf4420) Fix PodVolumeBackup metadata loss on fs-backup timeout (#9995)
  - [`ef2eb6f78a41`](https://github.com/openshift/velero/commit/ef2eb6f78a41ec9b7e0ff1ba61003679527a0d79) Fix changelog filename for cherry-pick PR #9999
  - [`2fcac2285bf2`](https://github.com/openshift/velero/commit/2fcac2285bf2fe15d76be4a16089f007fccadfe8) Merge pull request #9999 from shubham-pampattiwar/cherry-pick-9995-release-1.18
  - [`a5d55474cc24`](https://github.com/openshift/velero/commit/a5d55474cc24c8f330111c8aa8017efb386b735c) Add maintainers as code owners (#9998) (#10002)
  - [`81f7a2457259`](https://github.com/openshift/velero/commit/81f7a2457259b575ef973b73889fe059c56f2286) Merge pull request #9783 from adam-jian-zhang/backup-filter-design
  - [`0fd77fd04c00`](https://github.com/openshift/velero/commit/0fd77fd04c009551e6efa2983e0e8cae1668b5fb) Merge pull request #9821 from adam-jian-zhang/enhance-backup-filters-interface
  - [`38a2ebf175bf`](https://github.com/openshift/velero/commit/38a2ebf175bfaaa39d17ad5be76c0fc3e6cafa3d) Merge pull request #9840 from adam-jian-zhang/legacy_filters_incompatibility_validation
  - [`fe7a7456f601`](https://github.com/openshift/velero/commit/fe7a7456f601acb52947b2fb16ae297941d7a256) Merge pull request #9847 from adam-jian-zhang/cluster-scoped-filter-policy-validation
  - [`385ac961e5c2`](https://github.com/openshift/velero/commit/385ac961e5c2a21960aaa82030669aaf9d4ff836) Merge pull request #9848 from adam-jian-zhang/namespaced-filter-policies-validation
  - [`837c085ea47d`](https://github.com/openshift/velero/commit/837c085ea47da9f284d9fe85f5502f3f2a65413e) Merge pull request #9880 from adam-jian-zhang/backup-filters-core
  - [`78647768c444`](https://github.com/openshift/velero/commit/78647768c4442f5e5c226e119d367777d21d9046) Merge pull request #9881 from adam-jian-zhang/backup-filters-cli
  - [`0af087c19a17`](https://github.com/openshift/velero/commit/0af087c19a17bdf973515589831af3b4ee7b678c) Merge pull request #9908 from adam-jian-zhang/cache-ns-filter-lookup
  - [`72b2fb2dc06d`](https://github.com/openshift/velero/commit/72b2fb2dc06d420a37fa9ba85ccd2eabd6237768) add change logs
  - [`8e6fb316a2ed`](https://github.com/openshift/velero/commit/8e6fb316a2edfcc1cfe6bc9ea1b8e31afa857cee) Merge pull request #10011 from adam-jian-zhang/fine-grained-backup-filters-for-1.18
  - [`2190f8795027`](https://github.com/openshift/velero/commit/2190f8795027a176dbb905842f98078860a24f31) docs(volume-policy): propose PVC volume mode and access mode criteria
  - [`97a0375a8d2e`](https://github.com/openshift/velero/commit/97a0375a8d2efda7ca412f9589f8bcb048b9d3a2) feat(resourcepolicies): support PVC volume mode and access mode matching
  - [`9cc2a4979192`](https://github.com/openshift/velero/commit/9cc2a4979192954d9e12a739a9c17e1e393a9024) Design for global volume policies
  - [`f28850e11734`](https://github.com/openshift/velero/commit/f28850e11734aca38a2d642ef3c9017963790410) feat(backup): add global backup volume policies
  - [`5675a744d9a4`](https://github.com/openshift/velero/commit/5675a744d9a4deeeeb4043bf431dfd0ca36da351) Merge pull request #10012 from chlins/cp/global-policy
  - [`3ecec1fd820a`](https://github.com/openshift/velero/commit/3ecec1fd820ae344ec1dc92347a263059579e1f2) restore filter enhancement (#9924)
  - [`6e3f613904db`](https://github.com/openshift/velero/commit/6e3f613904dbe0c8d08eec0ef8f89cdd17825d7f) Merge pull request #9939 from adam-jian-zhang/resource_policy_for_restore
  - [`6b34d9bf95fc`](https://github.com/openshift/velero/commit/6b34d9bf95fc7d41bca83477c8cac20f581d6c77) Merge pull request #9946 from adam-jian-zhang/restore_filters_via_resource_policy
  - [`e3bfce3697db`](https://github.com/openshift/velero/commit/e3bfce3697dbce61e686e57f0746effa0da12e35) add cli for create/view restore resource policies (#9966)
  - [`fdc22a921724`](https://github.com/openshift/velero/commit/fdc22a9217240cb0d0719a7f3df12014c9b247f3) Merge pull request #9989 from adam-jian-zhang/fix-globalExcludes-lookup
  - [`042f49005dd0`](https://github.com/openshift/velero/commit/042f49005dd027af99c2817511f4e8f24e419c2f) consolidated change logs
  - [`99a8590b17ce`](https://github.com/openshift/velero/commit/99a8590b17ceff6e5005fceb237b400656d76f7b) Merge pull request #10015 from adam-jian-zhang/fine-grained-restore-filters-for-1.18
  - [`16f0df492a18`](https://github.com/openshift/velero/commit/16f0df492a18f30d9d13908fb935842db55b4f67) issue 9997: cancel ongoing PVB on timeout (#10039)
  - [`202778a386cc`](https://github.com/openshift/velero/commit/202778a386cc8fa0c1f56ce4a97b0b1644fd1550) Prioritize exact namespace match in restore (#10033)
  - [`893000a36984`](https://github.com/openshift/velero/commit/893000a36984455b931bf37e30f4219b69044c69) update changelog id to match PR
  - [`bf0ad2949de0`](https://github.com/openshift/velero/commit/bf0ad2949de0c8a7f6ca9276406eaa0518498193) Merge pull request #10052 from adam-jian-zhang/prioritize-exact-ns-match-for-1.18
  - [`ad0f74ee9dee`](https://github.com/openshift/velero/commit/ad0f74ee9deed646c150e8acf0c2ee5dbbe9f0c5) [Cherry-pick]Set based label selectors for 1.18 (#10072)
  - [`8b761803ff3e`](https://github.com/openshift/velero/commit/8b761803ff3e743bcc14f7d5657585eb817bb9ff) [Cherry-Pick] RIA MustInclude annotation and VSC fix for 1.18 (#10101)
  - [`101496d5a3bd`](https://github.com/openshift/velero/commit/101496d5a3bd9c573fdc3c2ef9499a82f620ae0a) add documentation for fine-grained restore filters
  - [`e41322700993`](https://github.com/openshift/velero/commit/e41322700993a777e1eb1d836038641d9f28fa40) Merge pull request #10164 from adam-jian-zhang/restore-filters-guide-for-1.18
  - [`4e19118e04d1`](https://github.com/openshift/velero/commit/4e19118e04d167703e66ed8462e1b0a7d12c1633) 1.18: Backport #10047: Fix restore-wait init container ignoring pod-level securityContext (#10224)
  - [`843a3b4696ee`](https://github.com/openshift/velero/commit/843a3b4696ee6de07ada00d36df455d954349903) Backport typo fixes from #10192 (#10222)
  - [`636be631a47d`](https://github.com/openshift/velero/commit/636be631a47db220c783d8283c96026dd8aebccd) Backport #10250: fix pvr deadlock
  - [`d469d8112541`](https://github.com/openshift/velero/commit/d469d81125418e88afee1103f67c0faf39bb9735) Add changelog for release 10263
  - [`2454335c80a4`](https://github.com/openshift/velero/commit/2454335c80a4a5df3353c9a8b00ea724e302a77b) Merge pull request #10263 from velero-io/copilot/backport-10250
  - [`3872b039bb30`](https://github.com/openshift/velero/commit/3872b039bb3083b716143254b50b523b046916ef) Remove PVC and PV inclusion check during creating PVR.
  - [`ffe6cffe3769`](https://github.com/openshift/velero/commit/ffe6cffe376907fcbcd001dc5ef89dba3ecf7c02) Merge pull request #10319 from blackpiglet/jxun/1.18_remove_pvc_pv_check_for_pvr_creation
  - [`7922bb33c24d`](https://github.com/openshift/velero/commit/7922bb33c24de2d198cb5bcb66626cd645fac48f) Support copying namespace-scoped secrets/configmaps for backup and restore PVC provisioning
  - [`cda5aab24dd6`](https://github.com/openshift/velero/commit/cda5aab24dd6011107015b2e3c71edf9256040ad) Merge pull request #10335 from shubham-pampattiwar/cherry-pick/9920-release-1.18
  - [`25a2a449cb46`](https://github.com/openshift/velero/commit/25a2a449cb4672a1eb3cb45eb4854e9207c7eba9) Only sync finished backups from object storage (#10347)
  - [`61a4cdd09cf3`](https://github.com/openshift/velero/commit/61a4cdd09cf3e91373acaf88e4df1e7dc28e831f) fix repo connection contest of the two repositories with the same storage type
  - [`301ed14dbdec`](https://github.com/openshift/velero/commit/301ed14dbdec217947ef94e0181cc53498e4c535) Fix e2e kind matrix misparsing pre-release node tags (#10359) (#10378)
  - [`27453d2dc504`](https://github.com/openshift/velero/commit/27453d2dc504e4f8a15aa7d369a5d4091083b15c) Merge branch 'release-1.18' into release-1.18
  - [`b6c763badfe8`](https://github.com/openshift/velero/commit/b6c763badfe8a6c470501b72c9d3ec10bb70a7d4) Merge pull request #10377 from Lyndon-Li/release-1.18
  - [`ec1a1d7d1895`](https://github.com/openshift/velero/commit/ec1a1d7d18956c93ade5fbfda3d524a33c176765) Avoid io.ReadAll in buildFinalTarball() (#10311) (#10387)
  - [`651e74097719`](https://github.com/openshift/velero/commit/651e740977196e3ba148b3fe55c9f70f4a87c2a2) Avoid duplicated InitContainer names generated in velero install CLI.
  - [`882d409195f7`](https://github.com/openshift/velero/commit/882d409195f759dcf2f89887312e632d981c0e6e) Merge pull request #10396 from blackpiglet/jxun/1.18_resolve_duplicate_initCotainer_name
  - [`3cd1a6947e94`](https://github.com/openshift/velero/commit/3cd1a6947e94f1c6c6af64d9574328f17633d4c3) fix log format string mismatches that produce wrong or mangled output (#10370)
  - [`827c6e3bcd2a`](https://github.com/openshift/velero/commit/827c6e3bcd2abddbdb99b94ab6ad1466d3d1d539) Create changelog entry for release 10392-samay43
  - [`7770a0884e0b`](https://github.com/openshift/velero/commit/7770a0884e0bdc423b405717c9528de6be2436d7) [cherry-pick release-1.18] Fast-fail backup when built-in data mover has no running node-agent (#10360)
  - [`a171687dd75e`](https://github.com/openshift/velero/commit/a171687dd75e2ebc81562b946a164c442d8110ad) fix node agent rediness check issue
  - [`e21fd918c471`](https://github.com/openshift/velero/commit/e21fd918c47145ce5047dcbcde335123fcf41515) chore(deps): bump golang.org/x libs to fix CVEs (release-1.18)
  - [`ba3d50ff7abe`](https://github.com/openshift/velero/commit/ba3d50ff7abe2b616d507b953b8a91d85f5808e9) Merge pull request #10405 from Joeavaikath/backport-10397-release-1.18
  - [`793f4d62d6b4`](https://github.com/openshift/velero/commit/793f4d62d6b41a3f3815d716653a3f44071ee57a) Merge branch 'release-1.18' into cherry-pick/10402-release-1.18
  - [`8ee1cf013789`](https://github.com/openshift/velero/commit/8ee1cf0137897de8626072acdcfbbe0bb2a71fe5) Merge pull request #10408 from Joeavaikath/cherry-pick/10402-release-1.18
  - [`3e55988c5663`](https://github.com/openshift/velero/commit/3e55988c566330dae0cbe3c3613475b729eb3b84) Fix LoadAffinity mutation accumulating OS node selector terms (#10342)
  - [`cd5f8064a6d7`](https://github.com/openshift/velero/commit/cd5f8064a6d781fc6c63c7e0b499aceb41b97ad7) Apply remaining changes
  - [`46cd67c8a279`](https://github.com/openshift/velero/commit/46cd67c8a2792b7f5051d59299dd308a885e9916) Add new changelog for unreleased updates
  - [`3f4415d16f1f`](https://github.com/openshift/velero/commit/3f4415d16f1fb508d8e016c1120bdee0d71c9274) Fix go.sum: restore checksum entries needed by go.mod
  - [`2b49e8e0ce4f`](https://github.com/openshift/velero/commit/2b49e8e0ce4f82236bd608cf10ebfbb57ec904d7) Validate kind node tags before adding to e2e test matrix (#10407)
  - [`cedd89affff3`](https://github.com/openshift/velero/commit/cedd89affff3c8f400bee23ab644db459c308937) Merge branch 'release-1.18' into copilot/backport-10342
  - [`02dd30a9009d`](https://github.com/openshift/velero/commit/02dd30a9009d71c11a15ecf5e6c7072bc9dc266b) Merge pull request #10348 from velero-io/copilot/backport-10342
  - [`79f6249110f9`](https://github.com/openshift/velero/commit/79f6249110f9b776787f3ff646c878ca058b0245) Bump google.golang.org/grpc to v1.82.1 to fix CVE
  - [`2b8da49df1d2`](https://github.com/openshift/velero/commit/2b8da49df1d2703e9d0a0872f6a90c0f99326f42) Bump dependencies in restic patch to fix CVEs
  - [`32db61415442`](https://github.com/openshift/velero/commit/32db61415442670fd915e4ef2d53c3a8b8d3a9d4) Bump base images and Go version to fix CVEs
  - [`69dbce1fea5b`](https://github.com/openshift/velero/commit/69dbce1fea5be8430b32486aad7849fee6cf5bdd) Delete Requeue from ctrl.Result, because Requeue is deprecated by controller-runtime.
  - [`438942cc55e3`](https://github.com/openshift/velero/commit/438942cc55e35bb2f18aebbc8ae535fbd53e35c3) Merge pull request #10420 from blackpiglet/jxun/fix_cves_for_1.18.3
  - [`c205acd54b34`](https://github.com/openshift/velero/commit/c205acd54b3473298e11e5acf513a76245abbd0f) Merge branch 'release-1.18' into backport-10370-to-release-1.18
  - [`e2610c78607f`](https://github.com/openshift/velero/commit/e2610c78607f8ae13d7cef0fdac7656af8309ad4) Merge pull request #10392 from velero-io/backport-10370-to-release-1.18
  - [`ddbd646eb715`](https://github.com/openshift/velero/commit/ddbd646eb715659b9898d64011a5d0764901a7c6) [Backport release-1.18] fix(restore_finalizer): bound WaitRestoreExecHook poll with resourceT… (#10394)
  - [`b521c555cd7c`](https://github.com/openshift/velero/commit/b521c555cd7c8b11176aa773402e978866bb0bee) 1.18: #9795: Skip DeleteSnapshot when ProviderSnapshotID is empty (#10381)
  - [`3f70a01dfad8`](https://github.com/openshift/velero/commit/3f70a01dfad81505c5f204a2d58601d70a045955) add 1.18.3 changelog
  - [`6e8f61c35f5c`](https://github.com/openshift/velero/commit/6e8f61c35f5cecd388f395c0dcd51456270a621a) Merge pull request #10450 from Lyndon-Li/release-1.18
  - [`846df4162cc1`](https://github.com/openshift/velero/commit/846df4162cc155affe1f1edf55f8d8ae3c4d323d) merge upstream/v1.18.3-rc.1 into oadp-1.6
  - [`4f799e20b7c8`](https://github.com/openshift/velero/commit/4f799e20b7c839900cb45c59df00bf20c663105b) skip subresource in resource discovery (#6688)
  - [`e939ea032aad`](https://github.com/openshift/velero/commit/e939ea032aadeff5b0bfff4e512264fedc5c6d77) fix issue 6753
  - [`ae185bc5f05d`](https://github.com/openshift/velero/commit/ae185bc5f05da51b4413f94c3b3126e1ed597410) Update restore controller logic for restore deletion (#6761)
  - [`64515804ab18`](https://github.com/openshift/velero/commit/64515804ab18a6744249018d8e9d84d23d717c53) Fix #6752: add namespace exclude check.
  - [`1ef1a6a1213a`](https://github.com/openshift/velero/commit/1ef1a6a1213a69ede8f77ae400196bb1a9f7815b) add csi snapshot data movement doc
  - [`573521db54f1`](https://github.com/openshift/velero/commit/573521db54f140a163762ded050f69c274001cd3) Modify changelogs for v1.12
  - [`f410c0ac69f3`](https://github.com/openshift/velero/commit/f410c0ac69f3a238243db74ed706a3663f1b6d80) issue 6786:always delete VSC regardless of the deletion policy
  - [`f6ceaa63885a`](https://github.com/openshift/velero/commit/f6ceaa63885a7a8dcaf659f8d946ff25450c5953) issue: move plugin depdending podvolume functions to util pkg
  - [`88bebc8d379a`](https://github.com/openshift/velero/commit/88bebc8d379a2b562c7bb356cab0f1fcdae17690) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`5bb097f05a75`](https://github.com/openshift/velero/commit/5bb097f05a75b1b57693591584e7eb6b2ffb055c) changelog
  - [`e933a512fc68`](https://github.com/openshift/velero/commit/e933a512fc6874f87f0b65dbf160be4464729df8) Add support for block volumes (#6680) (#6897)
  - [`e37b0bab1170`](https://github.com/openshift/velero/commit/e37b0bab1170c32675bb07228e5d0de5b3ad21b4) Replace the base image with paketobuildpacks image
  - [`0679fb893587`](https://github.com/openshift/velero/commit/0679fb8935874e207c97eb29ecc09d3bc17dd638) issue 6734: spread backup pod evenly
  - [`dc3d6da9d591`](https://github.com/openshift/velero/commit/dc3d6da9d59134cae06d3b94fa9d7502cc8dfd82) Add doc links for new features to release note
  - [`7cb083f0e08c`](https://github.com/openshift/velero/commit/7cb083f0e08cefd4035daf6d9f6e78425b9e91ff) fix issue 6647
  - [`28fbac5f1442`](https://github.com/openshift/velero/commit/28fbac5f1442709464599d7d6a4b76d384f76d50) Perf improvements for existing resource restore
  - [`0b3e1b7952d2`](https://github.com/openshift/velero/commit/0b3e1b7952d27743208e3722370d05a19ff3f140) issue #6807: Retry failed create when using generateName
  - [`f5ff437cf35e`](https://github.com/openshift/velero/commit/f5ff437cf35e240726486ed1fc425dea7ca4c86a) Import auth provider plugins
  - [`5db9b590cdac`](https://github.com/openshift/velero/commit/5db9b590cdacf74fa82a98f9417f8df400c08a73) Add v1.12.1 changelog
  - [`1906282f3adf`](https://github.com/openshift/velero/commit/1906282f3adfd3a66d8ddd043dec00d52f6eec5d) Make Windows build skip BlockMode code.
  - [`eba44afb68b5`](https://github.com/openshift/velero/commit/eba44afb68b546d0707cc864c8a41181286ab3cf) udmrepo use region specified in BSL when s3URL is empty
  - [`ff86de1b1255`](https://github.com/openshift/velero/commit/ff86de1b1255fc87bf928fb3752f31943ae15f56) Change v1.12.1 changelog
  - [`9a61120b2643`](https://github.com/openshift/velero/commit/9a61120b2643c7bfdb16041bcbf0ff5504d76dd2) Dockerfile.ubi/travis local files
  - [`0beeed1e0e36`](https://github.com/openshift/velero/commit/0beeed1e0e361c7104965d64983c8b52a7c5fff7) Add BZ + Publish automation to repo (#82)
  - [`8c0a15ff0bfa`](https://github.com/openshift/velero/commit/8c0a15ff0bfa1c7b43cc2859eb9d9c64250bde41) remove dependabot config from fork
  - [`afe54eca8895`](https://github.com/openshift/velero/commit/afe54eca88955dd84eb689c557bacdfd879351fc) Create Makefile.prow
  - [`a4a4af60b6cc`](https://github.com/openshift/velero/commit/a4a4af60b6cc50c1c7122ebe87f1b2429054deae) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00bf21e6391c`](https://github.com/openshift/velero/commit/00bf21e6391c243ec428027be201fbfab3e54789) build velero-helper binary for datamover pod
  - [`2f8659949827`](https://github.com/openshift/velero/commit/2f865994982748773c7b9ad9a15c0174c541f2a8) restore: Use warning when Create IsAlreadyExist and Get error
  - [`5b50d0963660`](https://github.com/openshift/velero/commit/5b50d0963660893ffc987ee9dcd760fac4469c60) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`ff826ba4bdac`](https://github.com/openshift/velero/commit/ff826ba4bdac7851872dfacd6be044cab6a30a55) use ubi9-latest to build
  - [`3af55368e614`](https://github.com/openshift/velero/commit/3af55368e6145afd4748db6827acaee46ac07f7b) OADP-4225: add tzdata to Dockerfile.ubi
  - [`2296e451c921`](https://github.com/openshift/velero/commit/2296e451c921d30af94e8a0e45a57368f1f4bf4d) fix: CI (#316)
  - [`d6feb7924219`](https://github.com/openshift/velero/commit/d6feb7924219e1b5e0c50edd0687362322510794) fix: ARM images (#332)
  - [`a4d399a38133`](https://github.com/openshift/velero/commit/a4d399a381332b8f0854157ca2f6944f11acfdc5) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`aa7c099e2f8e`](https://github.com/openshift/velero/commit/aa7c099e2f8e0190141fdcf42ec0a9a51350a327) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`c61c30472b32`](https://github.com/openshift/velero/commit/c61c30472b32c03b413ae14e5ea54045dcf8032c) Downstream only: Rework of Makefile and incusion of lint
  - [`2faddaa89e13`](https://github.com/openshift/velero/commit/2faddaa89e13f2c17094732c265dd109b11f53de) Downstream only - fix lint error in downtream change (#343)
  - [`6276c9439732`](https://github.com/openshift/velero/commit/6276c9439732e5e2a0509ef52b7dd0d86328a63b) run oadp-operator e2e test from the velero repo (#353)
  - [`537ce584ec4a`](https://github.com/openshift/velero/commit/537ce584ec4a9bec170bdda9d488f417faaa61a5) DS Owners
  - [`47f62a845e50`](https://github.com/openshift/velero/commit/47f62a845e507d6d04b9a94526577e3724d784b4) updated controller-gen version
  - [`d0ecccdc3eb9`](https://github.com/openshift/velero/commit/d0ecccdc3eb99ef2c9667dfb074b67f90b406f8b) Include velero-restore-helper binary in velero image (#374)
  - [`8321bec1543d`](https://github.com/openshift/velero/commit/8321bec1543d629ac7abfc89f71d15e92003d0d8) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c64bf69998ee`](https://github.com/openshift/velero/commit/c64bf69998ee20835a37a29747686ef885f03659) UPSTREAM: <drop>: Updating go modules
  - [`f01efa0f15f2`](https://github.com/openshift/velero/commit/f01efa0f15f2e848b97638e89824f5b6c609971c) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`7c093fd4fe63`](https://github.com/openshift/velero/commit/7c093fd4fe631f7a639eb232bdba0bfe6c65082c) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`8ec31affabd3`](https://github.com/openshift/velero/commit/8ec31affabd3e88bd4ca5fe94855302473c1b4ec) UPSTREAM: <drop>: Updating go modules
  - [`d92b606e2f7e`](https://github.com/openshift/velero/commit/d92b606e2f7e28d2d33ce195d6aa37c3d8f2682b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`1e30d2e00bbe`](https://github.com/openshift/velero/commit/1e30d2e00bbe9049caabb7d5f624949bc45599be) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`80a1780dde89`](https://github.com/openshift/velero/commit/80a1780dde892df189d8f610e138c90c9be50355) add konflux.Dockerfile to oadp-1.6
  - [`137ccafca377`](https://github.com/openshift/velero/commit/137ccafca377198e24ada548b93d4a40fbcb2ee1) update velero version to 1.18.0
  - [`423ccac15def`](https://github.com/openshift/velero/commit/423ccac15defefc255ba0ec0c3465a65acdb9516) UPSTREAM: <drop>: Updating go modules
  - [`4cb562b5db7d`](https://github.com/openshift/velero/commit/4cb562b5db7d3c7a9acd785147f6bca27c89bf76) UPSTREAM: <drop>: Updating go modules
  - [`800ebada7dce`](https://github.com/openshift/velero/commit/800ebada7dcee6dd96d060fb97bc3f6e3b358598) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`8718d5c29860`](https://github.com/openshift/velero/commit/8718d5c29860abe54daf806afd9fbcb268b5bed6) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`11a3a1489e14`](https://github.com/openshift/velero/commit/11a3a1489e14791dd84aa2db0151baa9262e6a62) UPSTREAM: <drop>: Updating go modules
  - [`1fc20f97906d`](https://github.com/openshift/velero/commit/1fc20f97906df6a58f36d5a21fa787eeeb2b4f6d) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`baa4ccf1f466`](https://github.com/openshift/velero/commit/baa4ccf1f466e6948b76c7b58188fb460e206c8d) UPSTREAM: <drop>: Updating go modules
  - [`be1b724fa8e5`](https://github.com/openshift/velero/commit/be1b724fa8e52dc9750fb426e6681a342cf5889e) Fix CSI snapshot rate limiter context deadline errors
  - [`e45814ecd2df`](https://github.com/openshift/velero/commit/e45814ecd2df0f92ae7c014210e4984266582955) Fix backup performance regression with includedNamespaces ["*"]
  - [`728f593fdc87`](https://github.com/openshift/velero/commit/728f593fdc8735ebf2aadabfe05b5665a7b27f41) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`98462de607c0`](https://github.com/openshift/velero/commit/98462de607c0b4bf6542b99323bc685e0b0785b1) UPSTREAM: <drop>: Updating go modules
  - [`35781315dd26`](https://github.com/openshift/velero/commit/35781315dd267e5fc30feff2114d8791a182e789) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`980a388da2a6`](https://github.com/openshift/velero/commit/980a388da2a6547c3db354df29ca6c6dcaaee203) Fail fast when golangci-lint version extraction returns empty
  - [`acde06a17cdd`](https://github.com/openshift/velero/commit/acde06a17cddcfe52278fdd29622de3f0525e569) Add joeavaikath to OWNERS
  - [`7d0f2772bc19`](https://github.com/openshift/velero/commit/7d0f2772bc19b82b7eebee26b9a23bf2d18c001f) UPSTREAM: <drop>: Updating go modules
  - [`907daa5e1a4e`](https://github.com/openshift/velero/commit/907daa5e1a4e7438e2df1bfa712a28789692e717) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`c31f1bf40dce`](https://github.com/openshift/velero/commit/c31f1bf40dcea9ac9df7d5dcf2052051724cde04) Remove inactive users from OWNERS
  - [`90fd50e77645`](https://github.com/openshift/velero/commit/90fd50e77645f3db5b138287957a808fff125ef0) UPSTREAM: <drop>: Updating go modules
  - [`c11541905fba`](https://github.com/openshift/velero/commit/c11541905fbaacb2ea09d377fd60ee777868ad6e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`0de4a93fd501`](https://github.com/openshift/velero/commit/0de4a93fd5012d64b38494655e6b64c12b4aab02) ci: gate changelog check to upstream repo on oadp-1.6
  - [`298af6d7dcd0`](https://github.com/openshift/velero/commit/298af6d7dcd0936b16fe637b0833e6e9b5854a4d) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`1b8173e68720`](https://github.com/openshift/velero/commit/1b8173e687204d123f5ca2fd205bd32903284186) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f761217094a2d50e9c41989837b7a933a1) Merge pull request #551 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `7af7b5bbf269` → `b14808e23fba`
  - [`3e6da257d7da`](https://github.com/migtools/kubevirt-datamover-controller/commit/3e6da257d7daa0c87edc42c775ec8e209305c8f7) fix: work PVC must be ReadWriteOnce, not the target's AccessModes
  - [`2568352099be`](https://github.com/migtools/kubevirt-datamover-controller/commit/2568352099be72a25e4b212f85c2d3f79ea5265a) test: pin ensureWorkPVC forcing ReadWriteOnce regardless of target AccessModes
  - [`cdcbb668c879`](https://github.com/migtools/kubevirt-datamover-controller/commit/cdcbb668c87977377471cd4015bc5f6d76592ba2) test: pin that a same-restore-name incomplete sibling still blocks the VM flip
  - [`3fd10b9a5802`](https://github.com/migtools/kubevirt-datamover-controller/commit/3fd10b9a5802881a9fbbef7d38bfa4c7d926515d) fix: honor matchLabels selector on restore target PVC instead of failing
  - [`252c5673bdb2`](https://github.com/migtools/kubevirt-datamover-controller/commit/252c5673bdb2c69dd12157ed43b92940d238a3ea) Merge pull request #203 from openshift-cherrypick-robot/cherry-pick-200-to-oadp-1.6
  - [`cddaecb15486`](https://github.com/migtools/kubevirt-datamover-controller/commit/cddaecb1548675f8289f7097a77a45b7329bc8bf) Merge pull request #204 from openshift-cherrypick-robot/cherry-pick-199-to-oadp-1.6
  - [`a1a1d3e3a6c4`](https://github.com/migtools/kubevirt-datamover-controller/commit/a1a1d3e3a6c4b22f2cac03d86baff3621aaffd56) Merge pull request #202 from openshift-cherrypick-robot/cherry-pick-197-to-oadp-1.6
  - [`68e785f3ec34`](https://github.com/migtools/kubevirt-datamover-controller/commit/68e785f3ec34d612e7110121e1698d5b2dfc4286) fix: merge-patch expected-backup-type annotation instead of retrying Update
  - [`dbe044bbe150`](https://github.com/migtools/kubevirt-datamover-controller/commit/dbe044bbe150be30c68ff199025953198572da12) test: assert exact expected-backup-type value, not just non-empty
  - [`bb9ab431a823`](https://github.com/migtools/kubevirt-datamover-controller/commit/bb9ab431a82329fde17e7c8b15e8d526bba45155) refactor: use client.MergeFrom instead of hand-built merge-patch JSON
  - [`959e8d04ac03`](https://github.com/migtools/kubevirt-datamover-controller/commit/959e8d04ac03d8a16550e5edbea714a292e550fe) build: retry go mod download on transient proxy.golang.org errors
  - [`d2dbd717afee`](https://github.com/migtools/kubevirt-datamover-controller/commit/d2dbd717afee12a0e34ccab8db4d26fac4c43b83) fix: recognize VirtualMachineBackup's renamed Complete condition
  - [`a4430bd70f63`](https://github.com/migtools/kubevirt-datamover-controller/commit/a4430bd70f63d6b5b61c53882de3a53a9fd8d1e4) fix: retry VMB creation instead of waiting forever for cache visibility
  - [`cd1153b15aa8`](https://github.com/migtools/kubevirt-datamover-controller/commit/cd1153b15aa84fadca3a84beb1cfa7fa270bd4d3) fix: refresh VMB status via uncached read before evaluating it
  - [`e04da72f4df0`](https://github.com/migtools/kubevirt-datamover-controller/commit/e04da72f4df026ca4dfdf1a6c3b7763f4bf7abe7) debug: log VMB status-refresh outcome on both branches
  - [`7eef9e0114e3`](https://github.com/migtools/kubevirt-datamover-controller/commit/7eef9e0114e3b937d2661153afaa96e11c86095a) Merge pull request #214 from openshift-cherrypick-robot/cherry-pick-207-to-oadp-1.6
  - [`88a3fc857427`](https://github.com/migtools/kubevirt-datamover-controller/commit/88a3fc8574273a99c4a482a7050719444c0b2a15) Merge pull request #216 from openshift-cherrypick-robot/cherry-pick-212-to-oadp-1.6
  - [`8907df45cb0c`](https://github.com/migtools/kubevirt-datamover-controller/commit/8907df45cb0cfe23c09e6438bba2a2be2c59f165) Merge pull request #215 from openshift-cherrypick-robot/cherry-pick-208-to-oadp-1.6
  - [`0b6fa78cf882`](https://github.com/migtools/kubevirt-datamover-controller/commit/0b6fa78cf8827e7a1b6012758791e54f164a4045) [oadp-1.6] add qemu-img dependency and update container labels
  - [`673e3dfeaf36`](https://github.com/migtools/kubevirt-datamover-controller/commit/673e3dfeaf36871ce9b1adf42150c0851a8039ef) Use datadownload.spec.TargetVolume.Namespace for VM lookup When restoring a VM to a different namespace (namespace mapping), restoreVMRunStateIfAllSiblingsCompleted now correctly looks up the VM in dd.Spec.TargetVolume.Namespace instead of the original source namespace. Falls back to vmRef.Namespace when TargetVolume.Namespace is empty. Adds unit tests for both namespace mapping and fallback scenarios.
  - [`c42f2e30a896`](https://github.com/migtools/kubevirt-datamover-controller/commit/c42f2e30a8965cb334be5df40024078c8789708d) Merge pull request #220 from PrasadJoshi12/dep
  - [`b7554b32d41b`](https://github.com/migtools/kubevirt-datamover-controller/commit/b7554b32d41bb16796cf7cf1298e36b7cb4a9933) UPSTREAM: <drop>: Updating go modules
  - [`4d3903ae4508`](https://github.com/migtools/kubevirt-datamover-controller/commit/4d3903ae450851a5bbb23a9b09b9f1cef309d1ef) Merge pull request #224 from openshift-cherrypick-robot/cherry-pick-223-to-oadp-1.6
  - [`50ee298b7afd`](https://github.com/migtools/kubevirt-datamover-controller/commit/50ee298b7afda0b67126d5a4a1cea70f72301e1e) Merge branch 'oadp-1.6' into rebase-bot-oadp-1.6
  - [`b14808e23fba`](https://github.com/migtools/kubevirt-datamover-controller/commit/b14808e23fba760966644dbda1d09e018b8e2ddf) Merge pull request #225 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9bb8423aba58` → `2561b5f76121`
  - [`25402b620981`](https://github.com/openshift/velero/commit/25402b6209817369f26d906b0a9147d7113eba23) [1.18] Deprecate inactive maintained packages (#9912)
  - [`89e8642d3d92`](https://github.com/openshift/velero/commit/89e8642d3d921aae36cc26f2b59c959c1ecf4420) Fix PodVolumeBackup metadata loss on fs-backup timeout (#9995)
  - [`ef2eb6f78a41`](https://github.com/openshift/velero/commit/ef2eb6f78a41ec9b7e0ff1ba61003679527a0d79) Fix changelog filename for cherry-pick PR #9999
  - [`2fcac2285bf2`](https://github.com/openshift/velero/commit/2fcac2285bf2fe15d76be4a16089f007fccadfe8) Merge pull request #9999 from shubham-pampattiwar/cherry-pick-9995-release-1.18
  - [`a5d55474cc24`](https://github.com/openshift/velero/commit/a5d55474cc24c8f330111c8aa8017efb386b735c) Add maintainers as code owners (#9998) (#10002)
  - [`81f7a2457259`](https://github.com/openshift/velero/commit/81f7a2457259b575ef973b73889fe059c56f2286) Merge pull request #9783 from adam-jian-zhang/backup-filter-design
  - [`0fd77fd04c00`](https://github.com/openshift/velero/commit/0fd77fd04c009551e6efa2983e0e8cae1668b5fb) Merge pull request #9821 from adam-jian-zhang/enhance-backup-filters-interface
  - [`38a2ebf175bf`](https://github.com/openshift/velero/commit/38a2ebf175bfaaa39d17ad5be76c0fc3e6cafa3d) Merge pull request #9840 from adam-jian-zhang/legacy_filters_incompatibility_validation
  - [`fe7a7456f601`](https://github.com/openshift/velero/commit/fe7a7456f601acb52947b2fb16ae297941d7a256) Merge pull request #9847 from adam-jian-zhang/cluster-scoped-filter-policy-validation
  - [`385ac961e5c2`](https://github.com/openshift/velero/commit/385ac961e5c2a21960aaa82030669aaf9d4ff836) Merge pull request #9848 from adam-jian-zhang/namespaced-filter-policies-validation
  - [`837c085ea47d`](https://github.com/openshift/velero/commit/837c085ea47da9f284d9fe85f5502f3f2a65413e) Merge pull request #9880 from adam-jian-zhang/backup-filters-core
  - [`78647768c444`](https://github.com/openshift/velero/commit/78647768c4442f5e5c226e119d367777d21d9046) Merge pull request #9881 from adam-jian-zhang/backup-filters-cli
  - [`0af087c19a17`](https://github.com/openshift/velero/commit/0af087c19a17bdf973515589831af3b4ee7b678c) Merge pull request #9908 from adam-jian-zhang/cache-ns-filter-lookup
  - [`72b2fb2dc06d`](https://github.com/openshift/velero/commit/72b2fb2dc06d420a37fa9ba85ccd2eabd6237768) add change logs
  - [`8e6fb316a2ed`](https://github.com/openshift/velero/commit/8e6fb316a2edfcc1cfe6bc9ea1b8e31afa857cee) Merge pull request #10011 from adam-jian-zhang/fine-grained-backup-filters-for-1.18
  - [`2190f8795027`](https://github.com/openshift/velero/commit/2190f8795027a176dbb905842f98078860a24f31) docs(volume-policy): propose PVC volume mode and access mode criteria
  - [`97a0375a8d2e`](https://github.com/openshift/velero/commit/97a0375a8d2efda7ca412f9589f8bcb048b9d3a2) feat(resourcepolicies): support PVC volume mode and access mode matching
  - [`9cc2a4979192`](https://github.com/openshift/velero/commit/9cc2a4979192954d9e12a739a9c17e1e393a9024) Design for global volume policies
  - [`f28850e11734`](https://github.com/openshift/velero/commit/f28850e11734aca38a2d642ef3c9017963790410) feat(backup): add global backup volume policies
  - [`5675a744d9a4`](https://github.com/openshift/velero/commit/5675a744d9a4deeeeb4043bf431dfd0ca36da351) Merge pull request #10012 from chlins/cp/global-policy
  - [`3ecec1fd820a`](https://github.com/openshift/velero/commit/3ecec1fd820ae344ec1dc92347a263059579e1f2) restore filter enhancement (#9924)
  - [`6e3f613904db`](https://github.com/openshift/velero/commit/6e3f613904dbe0c8d08eec0ef8f89cdd17825d7f) Merge pull request #9939 from adam-jian-zhang/resource_policy_for_restore
  - [`6b34d9bf95fc`](https://github.com/openshift/velero/commit/6b34d9bf95fc7d41bca83477c8cac20f581d6c77) Merge pull request #9946 from adam-jian-zhang/restore_filters_via_resource_policy
  - [`e3bfce3697db`](https://github.com/openshift/velero/commit/e3bfce3697dbce61e686e57f0746effa0da12e35) add cli for create/view restore resource policies (#9966)
  - [`fdc22a921724`](https://github.com/openshift/velero/commit/fdc22a9217240cb0d0719a7f3df12014c9b247f3) Merge pull request #9989 from adam-jian-zhang/fix-globalExcludes-lookup
  - [`042f49005dd0`](https://github.com/openshift/velero/commit/042f49005dd027af99c2817511f4e8f24e419c2f) consolidated change logs
  - [`99a8590b17ce`](https://github.com/openshift/velero/commit/99a8590b17ceff6e5005fceb237b400656d76f7b) Merge pull request #10015 from adam-jian-zhang/fine-grained-restore-filters-for-1.18
  - [`16f0df492a18`](https://github.com/openshift/velero/commit/16f0df492a18f30d9d13908fb935842db55b4f67) issue 9997: cancel ongoing PVB on timeout (#10039)
  - [`202778a386cc`](https://github.com/openshift/velero/commit/202778a386cc8fa0c1f56ce4a97b0b1644fd1550) Prioritize exact namespace match in restore (#10033)
  - [`893000a36984`](https://github.com/openshift/velero/commit/893000a36984455b931bf37e30f4219b69044c69) update changelog id to match PR
  - [`bf0ad2949de0`](https://github.com/openshift/velero/commit/bf0ad2949de0c8a7f6ca9276406eaa0518498193) Merge pull request #10052 from adam-jian-zhang/prioritize-exact-ns-match-for-1.18
  - [`ad0f74ee9dee`](https://github.com/openshift/velero/commit/ad0f74ee9deed646c150e8acf0c2ee5dbbe9f0c5) [Cherry-pick]Set based label selectors for 1.18 (#10072)
  - [`8b761803ff3e`](https://github.com/openshift/velero/commit/8b761803ff3e743bcc14f7d5657585eb817bb9ff) [Cherry-Pick] RIA MustInclude annotation and VSC fix for 1.18 (#10101)
  - [`101496d5a3bd`](https://github.com/openshift/velero/commit/101496d5a3bd9c573fdc3c2ef9499a82f620ae0a) add documentation for fine-grained restore filters
  - [`e41322700993`](https://github.com/openshift/velero/commit/e41322700993a777e1eb1d836038641d9f28fa40) Merge pull request #10164 from adam-jian-zhang/restore-filters-guide-for-1.18
  - [`4e19118e04d1`](https://github.com/openshift/velero/commit/4e19118e04d167703e66ed8462e1b0a7d12c1633) 1.18: Backport #10047: Fix restore-wait init container ignoring pod-level securityContext (#10224)
  - [`843a3b4696ee`](https://github.com/openshift/velero/commit/843a3b4696ee6de07ada00d36df455d954349903) Backport typo fixes from #10192 (#10222)
  - [`636be631a47d`](https://github.com/openshift/velero/commit/636be631a47db220c783d8283c96026dd8aebccd) Backport #10250: fix pvr deadlock
  - [`d469d8112541`](https://github.com/openshift/velero/commit/d469d81125418e88afee1103f67c0faf39bb9735) Add changelog for release 10263
  - [`2454335c80a4`](https://github.com/openshift/velero/commit/2454335c80a4a5df3353c9a8b00ea724e302a77b) Merge pull request #10263 from velero-io/copilot/backport-10250
  - [`3872b039bb30`](https://github.com/openshift/velero/commit/3872b039bb3083b716143254b50b523b046916ef) Remove PVC and PV inclusion check during creating PVR.
  - [`ffe6cffe3769`](https://github.com/openshift/velero/commit/ffe6cffe376907fcbcd001dc5ef89dba3ecf7c02) Merge pull request #10319 from blackpiglet/jxun/1.18_remove_pvc_pv_check_for_pvr_creation
  - [`7922bb33c24d`](https://github.com/openshift/velero/commit/7922bb33c24de2d198cb5bcb66626cd645fac48f) Support copying namespace-scoped secrets/configmaps for backup and restore PVC provisioning
  - [`cda5aab24dd6`](https://github.com/openshift/velero/commit/cda5aab24dd6011107015b2e3c71edf9256040ad) Merge pull request #10335 from shubham-pampattiwar/cherry-pick/9920-release-1.18
  - [`25a2a449cb46`](https://github.com/openshift/velero/commit/25a2a449cb4672a1eb3cb45eb4854e9207c7eba9) Only sync finished backups from object storage (#10347)
  - [`61a4cdd09cf3`](https://github.com/openshift/velero/commit/61a4cdd09cf3e91373acaf88e4df1e7dc28e831f) fix repo connection contest of the two repositories with the same storage type
  - [`301ed14dbdec`](https://github.com/openshift/velero/commit/301ed14dbdec217947ef94e0181cc53498e4c535) Fix e2e kind matrix misparsing pre-release node tags (#10359) (#10378)
  - [`27453d2dc504`](https://github.com/openshift/velero/commit/27453d2dc504e4f8a15aa7d369a5d4091083b15c) Merge branch 'release-1.18' into release-1.18
  - [`b6c763badfe8`](https://github.com/openshift/velero/commit/b6c763badfe8a6c470501b72c9d3ec10bb70a7d4) Merge pull request #10377 from Lyndon-Li/release-1.18
  - [`ec1a1d7d1895`](https://github.com/openshift/velero/commit/ec1a1d7d18956c93ade5fbfda3d524a33c176765) Avoid io.ReadAll in buildFinalTarball() (#10311) (#10387)
  - [`651e74097719`](https://github.com/openshift/velero/commit/651e740977196e3ba148b3fe55c9f70f4a87c2a2) Avoid duplicated InitContainer names generated in velero install CLI.
  - [`882d409195f7`](https://github.com/openshift/velero/commit/882d409195f759dcf2f89887312e632d981c0e6e) Merge pull request #10396 from blackpiglet/jxun/1.18_resolve_duplicate_initCotainer_name
  - [`3cd1a6947e94`](https://github.com/openshift/velero/commit/3cd1a6947e94f1c6c6af64d9574328f17633d4c3) fix log format string mismatches that produce wrong or mangled output (#10370)
  - [`827c6e3bcd2a`](https://github.com/openshift/velero/commit/827c6e3bcd2abddbdb99b94ab6ad1466d3d1d539) Create changelog entry for release 10392-samay43
  - [`7770a0884e0b`](https://github.com/openshift/velero/commit/7770a0884e0bdc423b405717c9528de6be2436d7) [cherry-pick release-1.18] Fast-fail backup when built-in data mover has no running node-agent (#10360)
  - [`a171687dd75e`](https://github.com/openshift/velero/commit/a171687dd75e2ebc81562b946a164c442d8110ad) fix node agent rediness check issue
  - [`e21fd918c471`](https://github.com/openshift/velero/commit/e21fd918c47145ce5047dcbcde335123fcf41515) chore(deps): bump golang.org/x libs to fix CVEs (release-1.18)
  - [`ba3d50ff7abe`](https://github.com/openshift/velero/commit/ba3d50ff7abe2b616d507b953b8a91d85f5808e9) Merge pull request #10405 from Joeavaikath/backport-10397-release-1.18
  - [`793f4d62d6b4`](https://github.com/openshift/velero/commit/793f4d62d6b41a3f3815d716653a3f44071ee57a) Merge branch 'release-1.18' into cherry-pick/10402-release-1.18
  - [`8ee1cf013789`](https://github.com/openshift/velero/commit/8ee1cf0137897de8626072acdcfbbe0bb2a71fe5) Merge pull request #10408 from Joeavaikath/cherry-pick/10402-release-1.18
  - [`3e55988c5663`](https://github.com/openshift/velero/commit/3e55988c566330dae0cbe3c3613475b729eb3b84) Fix LoadAffinity mutation accumulating OS node selector terms (#10342)
  - [`cd5f8064a6d7`](https://github.com/openshift/velero/commit/cd5f8064a6d781fc6c63c7e0b499aceb41b97ad7) Apply remaining changes
  - [`46cd67c8a279`](https://github.com/openshift/velero/commit/46cd67c8a2792b7f5051d59299dd308a885e9916) Add new changelog for unreleased updates
  - [`3f4415d16f1f`](https://github.com/openshift/velero/commit/3f4415d16f1fb508d8e016c1120bdee0d71c9274) Fix go.sum: restore checksum entries needed by go.mod
  - [`2b49e8e0ce4f`](https://github.com/openshift/velero/commit/2b49e8e0ce4f82236bd608cf10ebfbb57ec904d7) Validate kind node tags before adding to e2e test matrix (#10407)
  - [`cedd89affff3`](https://github.com/openshift/velero/commit/cedd89affff3c8f400bee23ab644db459c308937) Merge branch 'release-1.18' into copilot/backport-10342
  - [`02dd30a9009d`](https://github.com/openshift/velero/commit/02dd30a9009d71c11a15ecf5e6c7072bc9dc266b) Merge pull request #10348 from velero-io/copilot/backport-10342
  - [`79f6249110f9`](https://github.com/openshift/velero/commit/79f6249110f9b776787f3ff646c878ca058b0245) Bump google.golang.org/grpc to v1.82.1 to fix CVE
  - [`2b8da49df1d2`](https://github.com/openshift/velero/commit/2b8da49df1d2703e9d0a0872f6a90c0f99326f42) Bump dependencies in restic patch to fix CVEs
  - [`32db61415442`](https://github.com/openshift/velero/commit/32db61415442670fd915e4ef2d53c3a8b8d3a9d4) Bump base images and Go version to fix CVEs
  - [`69dbce1fea5b`](https://github.com/openshift/velero/commit/69dbce1fea5be8430b32486aad7849fee6cf5bdd) Delete Requeue from ctrl.Result, because Requeue is deprecated by controller-runtime.
  - [`438942cc55e3`](https://github.com/openshift/velero/commit/438942cc55e35bb2f18aebbc8ae535fbd53e35c3) Merge pull request #10420 from blackpiglet/jxun/fix_cves_for_1.18.3
  - [`c205acd54b34`](https://github.com/openshift/velero/commit/c205acd54b3473298e11e5acf513a76245abbd0f) Merge branch 'release-1.18' into backport-10370-to-release-1.18
  - [`e2610c78607f`](https://github.com/openshift/velero/commit/e2610c78607f8ae13d7cef0fdac7656af8309ad4) Merge pull request #10392 from velero-io/backport-10370-to-release-1.18
  - [`ddbd646eb715`](https://github.com/openshift/velero/commit/ddbd646eb715659b9898d64011a5d0764901a7c6) [Backport release-1.18] fix(restore_finalizer): bound WaitRestoreExecHook poll with resourceT… (#10394)
  - [`b521c555cd7c`](https://github.com/openshift/velero/commit/b521c555cd7c8b11176aa773402e978866bb0bee) 1.18: #9795: Skip DeleteSnapshot when ProviderSnapshotID is empty (#10381)
  - [`3f70a01dfad8`](https://github.com/openshift/velero/commit/3f70a01dfad81505c5f204a2d58601d70a045955) add 1.18.3 changelog
  - [`6e8f61c35f5c`](https://github.com/openshift/velero/commit/6e8f61c35f5cecd388f395c0dcd51456270a621a) Merge pull request #10450 from Lyndon-Li/release-1.18
  - [`846df4162cc1`](https://github.com/openshift/velero/commit/846df4162cc155affe1f1edf55f8d8ae3c4d323d) merge upstream/v1.18.3-rc.1 into oadp-1.6
  - [`4f799e20b7c8`](https://github.com/openshift/velero/commit/4f799e20b7c839900cb45c59df00bf20c663105b) skip subresource in resource discovery (#6688)
  - [`e939ea032aad`](https://github.com/openshift/velero/commit/e939ea032aadeff5b0bfff4e512264fedc5c6d77) fix issue 6753
  - [`ae185bc5f05d`](https://github.com/openshift/velero/commit/ae185bc5f05da51b4413f94c3b3126e1ed597410) Update restore controller logic for restore deletion (#6761)
  - [`64515804ab18`](https://github.com/openshift/velero/commit/64515804ab18a6744249018d8e9d84d23d717c53) Fix #6752: add namespace exclude check.
  - [`1ef1a6a1213a`](https://github.com/openshift/velero/commit/1ef1a6a1213a69ede8f77ae400196bb1a9f7815b) add csi snapshot data movement doc
  - [`573521db54f1`](https://github.com/openshift/velero/commit/573521db54f140a163762ded050f69c274001cd3) Modify changelogs for v1.12
  - [`f410c0ac69f3`](https://github.com/openshift/velero/commit/f410c0ac69f3a238243db74ed706a3663f1b6d80) issue 6786:always delete VSC regardless of the deletion policy
  - [`f6ceaa63885a`](https://github.com/openshift/velero/commit/f6ceaa63885a7a8dcaf659f8d946ff25450c5953) issue: move plugin depdending podvolume functions to util pkg
  - [`88bebc8d379a`](https://github.com/openshift/velero/commit/88bebc8d379a2b562c7bb356cab0f1fcdae17690) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`5bb097f05a75`](https://github.com/openshift/velero/commit/5bb097f05a75b1b57693591584e7eb6b2ffb055c) changelog
  - [`e933a512fc68`](https://github.com/openshift/velero/commit/e933a512fc6874f87f0b65dbf160be4464729df8) Add support for block volumes (#6680) (#6897)
  - [`e37b0bab1170`](https://github.com/openshift/velero/commit/e37b0bab1170c32675bb07228e5d0de5b3ad21b4) Replace the base image with paketobuildpacks image
  - [`0679fb893587`](https://github.com/openshift/velero/commit/0679fb8935874e207c97eb29ecc09d3bc17dd638) issue 6734: spread backup pod evenly
  - [`dc3d6da9d591`](https://github.com/openshift/velero/commit/dc3d6da9d59134cae06d3b94fa9d7502cc8dfd82) Add doc links for new features to release note
  - [`7cb083f0e08c`](https://github.com/openshift/velero/commit/7cb083f0e08cefd4035daf6d9f6e78425b9e91ff) fix issue 6647
  - [`28fbac5f1442`](https://github.com/openshift/velero/commit/28fbac5f1442709464599d7d6a4b76d384f76d50) Perf improvements for existing resource restore
  - [`0b3e1b7952d2`](https://github.com/openshift/velero/commit/0b3e1b7952d27743208e3722370d05a19ff3f140) issue #6807: Retry failed create when using generateName
  - [`f5ff437cf35e`](https://github.com/openshift/velero/commit/f5ff437cf35e240726486ed1fc425dea7ca4c86a) Import auth provider plugins
  - [`5db9b590cdac`](https://github.com/openshift/velero/commit/5db9b590cdacf74fa82a98f9417f8df400c08a73) Add v1.12.1 changelog
  - [`1906282f3adf`](https://github.com/openshift/velero/commit/1906282f3adfd3a66d8ddd043dec00d52f6eec5d) Make Windows build skip BlockMode code.
  - [`eba44afb68b5`](https://github.com/openshift/velero/commit/eba44afb68b546d0707cc864c8a41181286ab3cf) udmrepo use region specified in BSL when s3URL is empty
  - [`ff86de1b1255`](https://github.com/openshift/velero/commit/ff86de1b1255fc87bf928fb3752f31943ae15f56) Change v1.12.1 changelog
  - [`9a61120b2643`](https://github.com/openshift/velero/commit/9a61120b2643c7bfdb16041bcbf0ff5504d76dd2) Dockerfile.ubi/travis local files
  - [`0beeed1e0e36`](https://github.com/openshift/velero/commit/0beeed1e0e361c7104965d64983c8b52a7c5fff7) Add BZ + Publish automation to repo (#82)
  - [`8c0a15ff0bfa`](https://github.com/openshift/velero/commit/8c0a15ff0bfa1c7b43cc2859eb9d9c64250bde41) remove dependabot config from fork
  - [`afe54eca8895`](https://github.com/openshift/velero/commit/afe54eca88955dd84eb689c557bacdfd879351fc) Create Makefile.prow
  - [`a4a4af60b6cc`](https://github.com/openshift/velero/commit/a4a4af60b6cc50c1c7122ebe87f1b2429054deae) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`00bf21e6391c`](https://github.com/openshift/velero/commit/00bf21e6391c243ec428027be201fbfab3e54789) build velero-helper binary for datamover pod
  - [`2f8659949827`](https://github.com/openshift/velero/commit/2f865994982748773c7b9ad9a15c0174c541f2a8) restore: Use warning when Create IsAlreadyExist and Get error
  - [`5b50d0963660`](https://github.com/openshift/velero/commit/5b50d0963660893ffc987ee9dcd760fac4469c60) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`ff826ba4bdac`](https://github.com/openshift/velero/commit/ff826ba4bdac7851872dfacd6be044cab6a30a55) use ubi9-latest to build
  - [`3af55368e614`](https://github.com/openshift/velero/commit/3af55368e6145afd4748db6827acaee46ac07f7b) OADP-4225: add tzdata to Dockerfile.ubi
  - [`2296e451c921`](https://github.com/openshift/velero/commit/2296e451c921d30af94e8a0e45a57368f1f4bf4d) fix: CI (#316)
  - [`d6feb7924219`](https://github.com/openshift/velero/commit/d6feb7924219e1b5e0c50edd0687362322510794) fix: ARM images (#332)
  - [`a4d399a38133`](https://github.com/openshift/velero/commit/a4d399a381332b8f0854157ca2f6944f11acfdc5) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`aa7c099e2f8e`](https://github.com/openshift/velero/commit/aa7c099e2f8e0190141fdcf42ec0a9a51350a327) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`c61c30472b32`](https://github.com/openshift/velero/commit/c61c30472b32c03b413ae14e5ea54045dcf8032c) Downstream only: Rework of Makefile and incusion of lint
  - [`2faddaa89e13`](https://github.com/openshift/velero/commit/2faddaa89e13f2c17094732c265dd109b11f53de) Downstream only - fix lint error in downtream change (#343)
  - [`6276c9439732`](https://github.com/openshift/velero/commit/6276c9439732e5e2a0509ef52b7dd0d86328a63b) run oadp-operator e2e test from the velero repo (#353)
  - [`537ce584ec4a`](https://github.com/openshift/velero/commit/537ce584ec4a9bec170bdda9d488f417faaa61a5) DS Owners
  - [`47f62a845e50`](https://github.com/openshift/velero/commit/47f62a845e507d6d04b9a94526577e3724d784b4) updated controller-gen version
  - [`d0ecccdc3eb9`](https://github.com/openshift/velero/commit/d0ecccdc3eb99ef2c9667dfb074b67f90b406f8b) Include velero-restore-helper binary in velero image (#374)
  - [`8321bec1543d`](https://github.com/openshift/velero/commit/8321bec1543d629ac7abfc89f71d15e92003d0d8) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`c64bf69998ee`](https://github.com/openshift/velero/commit/c64bf69998ee20835a37a29747686ef885f03659) UPSTREAM: <drop>: Updating go modules
  - [`f01efa0f15f2`](https://github.com/openshift/velero/commit/f01efa0f15f2e848b97638e89824f5b6c609971c) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`7c093fd4fe63`](https://github.com/openshift/velero/commit/7c093fd4fe631f7a639eb232bdba0bfe6c65082c) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`8ec31affabd3`](https://github.com/openshift/velero/commit/8ec31affabd3e88bd4ca5fe94855302473c1b4ec) UPSTREAM: <drop>: Updating go modules
  - [`d92b606e2f7e`](https://github.com/openshift/velero/commit/d92b606e2f7e28d2d33ce195d6aa37c3d8f2682b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`1e30d2e00bbe`](https://github.com/openshift/velero/commit/1e30d2e00bbe9049caabb7d5f624949bc45599be) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`80a1780dde89`](https://github.com/openshift/velero/commit/80a1780dde892df189d8f610e138c90c9be50355) add konflux.Dockerfile to oadp-1.6
  - [`137ccafca377`](https://github.com/openshift/velero/commit/137ccafca377198e24ada548b93d4a40fbcb2ee1) update velero version to 1.18.0
  - [`423ccac15def`](https://github.com/openshift/velero/commit/423ccac15defefc255ba0ec0c3465a65acdb9516) UPSTREAM: <drop>: Updating go modules
  - [`4cb562b5db7d`](https://github.com/openshift/velero/commit/4cb562b5db7d3c7a9acd785147f6bca27c89bf76) UPSTREAM: <drop>: Updating go modules
  - [`800ebada7dce`](https://github.com/openshift/velero/commit/800ebada7dcee6dd96d060fb97bc3f6e3b358598) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`8718d5c29860`](https://github.com/openshift/velero/commit/8718d5c29860abe54daf806afd9fbcb268b5bed6) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`11a3a1489e14`](https://github.com/openshift/velero/commit/11a3a1489e14791dd84aa2db0151baa9262e6a62) UPSTREAM: <drop>: Updating go modules
  - [`1fc20f97906d`](https://github.com/openshift/velero/commit/1fc20f97906df6a58f36d5a21fa787eeeb2b4f6d) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`baa4ccf1f466`](https://github.com/openshift/velero/commit/baa4ccf1f466e6948b76c7b58188fb460e206c8d) UPSTREAM: <drop>: Updating go modules
  - [`be1b724fa8e5`](https://github.com/openshift/velero/commit/be1b724fa8e52dc9750fb426e6681a342cf5889e) Fix CSI snapshot rate limiter context deadline errors
  - [`e45814ecd2df`](https://github.com/openshift/velero/commit/e45814ecd2df0f92ae7c014210e4984266582955) Fix backup performance regression with includedNamespaces ["*"]
  - [`728f593fdc87`](https://github.com/openshift/velero/commit/728f593fdc8735ebf2aadabfe05b5665a7b27f41) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`98462de607c0`](https://github.com/openshift/velero/commit/98462de607c0b4bf6542b99323bc685e0b0785b1) UPSTREAM: <drop>: Updating go modules
  - [`35781315dd26`](https://github.com/openshift/velero/commit/35781315dd267e5fc30feff2114d8791a182e789) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`980a388da2a6`](https://github.com/openshift/velero/commit/980a388da2a6547c3db354df29ca6c6dcaaee203) Fail fast when golangci-lint version extraction returns empty
  - [`acde06a17cdd`](https://github.com/openshift/velero/commit/acde06a17cddcfe52278fdd29622de3f0525e569) Add joeavaikath to OWNERS
  - [`7d0f2772bc19`](https://github.com/openshift/velero/commit/7d0f2772bc19b82b7eebee26b9a23bf2d18c001f) UPSTREAM: <drop>: Updating go modules
  - [`907daa5e1a4e`](https://github.com/openshift/velero/commit/907daa5e1a4e7438e2df1bfa712a28789692e717) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`c31f1bf40dce`](https://github.com/openshift/velero/commit/c31f1bf40dcea9ac9df7d5dcf2052051724cde04) Remove inactive users from OWNERS
  - [`90fd50e77645`](https://github.com/openshift/velero/commit/90fd50e77645f3db5b138287957a808fff125ef0) UPSTREAM: <drop>: Updating go modules
  - [`c11541905fba`](https://github.com/openshift/velero/commit/c11541905fbaacb2ea09d377fd60ee777868ad6e) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`0de4a93fd501`](https://github.com/openshift/velero/commit/0de4a93fd5012d64b38494655e6b64c12b4aab02) ci: gate changelog check to upstream repo on oadp-1.6
  - [`298af6d7dcd0`](https://github.com/openshift/velero/commit/298af6d7dcd0936b16fe637b0833e6e9b5854a4d) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`1b8173e68720`](https://github.com/openshift/velero/commit/1b8173e687204d123f5ca2fd205bd32903284186) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`2561b5f76121`](https://github.com/openshift/velero/commit/2561b5f761217094a2d50e9c41989837b7a933a1) Merge pull request #551 from oadp-rebasebot/rebase-bot-oadp-1.6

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
