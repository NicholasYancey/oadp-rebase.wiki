# OADP Rebase Status: oadp-1.4

_Generated 2026-08-10 05:22 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/11 repos ready (18%)** | 9 errors

### :white_check_mark: Velero Tag Alignment

All 9 repos pinned at or after `v1.14.0` (`2fc6300f2239`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`21da6ab34f9e`](https://github.com/openshift/velero/commit/21da6ab34f9e) | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`21da6ab34f9e`](https://github.com/openshift/velero/commit/21da6ab34f9e) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`21da6ab34f9e`](https://github.com/openshift/velero/commit/21da6ab34f9e) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-08-10](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-08-10)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-08-10)

## :construction: Wave 3 — Plugins and Operator (0/6)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | [#79](https://github.com/migtools/kubevirt-velero-plugin/pull/79) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-08-10](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-08-10](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | [#155](https://github.com/openshift/velero-plugin-for-aws/pull/155) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-08-10](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | [#69](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/69) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-08-10](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | [#158](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/158) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-08-10](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | [#152](https://github.com/openshift/velero-plugin-for-gcp/pull/152) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-08-10](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `21da6ab34f9e` → `2945c62545ba`
  - [`3dbaacc8867a`](https://github.com/openshift/velero/commit/3dbaacc8867a64d1e4155ae3953fb3e47c8a4464) Fix CI workflows: MinIO image, Go version, linter action, and typos
  - [`b62aabefd8d6`](https://github.com/openshift/velero/commit/b62aabefd8d623b3dd0e17911f16caa0ef694658) Regenerate CRDs and RBAC for controller-gen v0.16.5
  - [`04207216cc7d`](https://github.com/openshift/velero/commit/04207216cc7d52047344fd6cf0e12cda9ad455e6) Remove changelog check workflow from oadp-1.4
  - [`8eb1d27f39ee`](https://github.com/openshift/velero/commit/8eb1d27f39eed52789d6996f314cab3f1f4dc031) Fix remaining CI: remove codecov, debug sleep, and add PLUGINS
  - [`157d637b88cb`](https://github.com/openshift/velero/commit/157d637b88cb1d6fb381c6ddafaf84d7e246b759) Replace inaccessible gcr.io/velero-gcp/busybox with busybox:1.37.0
  - [`41a1a07bd8ba`](https://github.com/openshift/velero/commit/41a1a07bd8ba07da40937a8abfbaebd9d2429745) Bump GitHub Actions to latest major versions
  - [`c291ff770dcf`](https://github.com/openshift/velero/commit/c291ff770dcf2cb070c2fc25d20ae4f4fe4b3ef5) Merge pull request #556 from Joeavaikath/fix-ci-workflows
  - [`4c673d985b77`](https://github.com/openshift/velero/commit/4c673d985b773720e552a2c42ec6422ca24272c6) UPSTREAM: <drop>: Updating go modules
  - [`0015a545a605`](https://github.com/openshift/velero/commit/0015a545a605d29c5c85d812365fa9dad6ef25db) Fix crds-verify-kind: use go-version-file and checkout first
  - [`21173224722e`](https://github.com/openshift/velero/commit/21173224722e04e9ea7aaddbe7ce47349ae73210) Merge pull request #553 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`2e2297d2f86f`](https://github.com/openshift/velero/commit/2e2297d2f86f88ad5fe6ab6340bc80c87b6f8a91) Fix CVE-2026-34986
  - [`abbc6c9095c9`](https://github.com/openshift/velero/commit/abbc6c9095c95cc4eadcb061955fc0fa4c88c4e1) Merge pull request #543 from oadp-rebasebot/cve-fix/oadp-1.4/20260713-1
  - [`71494fd9f415`](https://github.com/openshift/velero/commit/71494fd9f41582d175c2d59da2ccfacb4cdd66b5) Remove inactive users from OWNERS
  - [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb8c5cf1bdbfb9cd2c136da863e1c1) Merge pull request #560 from redhat-chai-bot/remove-inactive-owners-oadp-1.4
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `787b83d5efeb` → `2945c62545ba`
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `d2360cc9d557` → `2945c62545ba`
  - [`12cc772534c0`](https://github.com/openshift/velero/commit/12cc772534c0ac50849505f653ad9d6477fc9f40) UPSTREAM: <drop>: Updating go modules
  - [`21da6ab34f9e`](https://github.com/openshift/velero/commit/21da6ab34f9ef07312c2275ef1b2e0b461191728) Merge pull request #540 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`3dbaacc8867a`](https://github.com/openshift/velero/commit/3dbaacc8867a64d1e4155ae3953fb3e47c8a4464) Fix CI workflows: MinIO image, Go version, linter action, and typos
  - [`b62aabefd8d6`](https://github.com/openshift/velero/commit/b62aabefd8d623b3dd0e17911f16caa0ef694658) Regenerate CRDs and RBAC for controller-gen v0.16.5
  - [`04207216cc7d`](https://github.com/openshift/velero/commit/04207216cc7d52047344fd6cf0e12cda9ad455e6) Remove changelog check workflow from oadp-1.4
  - [`8eb1d27f39ee`](https://github.com/openshift/velero/commit/8eb1d27f39eed52789d6996f314cab3f1f4dc031) Fix remaining CI: remove codecov, debug sleep, and add PLUGINS
  - [`157d637b88cb`](https://github.com/openshift/velero/commit/157d637b88cb1d6fb381c6ddafaf84d7e246b759) Replace inaccessible gcr.io/velero-gcp/busybox with busybox:1.37.0
  - [`41a1a07bd8ba`](https://github.com/openshift/velero/commit/41a1a07bd8ba07da40937a8abfbaebd9d2429745) Bump GitHub Actions to latest major versions
  - [`c291ff770dcf`](https://github.com/openshift/velero/commit/c291ff770dcf2cb070c2fc25d20ae4f4fe4b3ef5) Merge pull request #556 from Joeavaikath/fix-ci-workflows
  - [`4c673d985b77`](https://github.com/openshift/velero/commit/4c673d985b773720e552a2c42ec6422ca24272c6) UPSTREAM: <drop>: Updating go modules
  - [`0015a545a605`](https://github.com/openshift/velero/commit/0015a545a605d29c5c85d812365fa9dad6ef25db) Fix crds-verify-kind: use go-version-file and checkout first
  - [`21173224722e`](https://github.com/openshift/velero/commit/21173224722e04e9ea7aaddbe7ce47349ae73210) Merge pull request #553 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`2e2297d2f86f`](https://github.com/openshift/velero/commit/2e2297d2f86f88ad5fe6ab6340bc80c87b6f8a91) Fix CVE-2026-34986
  - [`abbc6c9095c9`](https://github.com/openshift/velero/commit/abbc6c9095c95cc4eadcb061955fc0fa4c88c4e1) Merge pull request #543 from oadp-rebasebot/cve-fix/oadp-1.4/20260713-1
  - [`71494fd9f415`](https://github.com/openshift/velero/commit/71494fd9f41582d175c2d59da2ccfacb4cdd66b5) Remove inactive users from OWNERS
  - [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb8c5cf1bdbfb9cd2c136da863e1c1) Merge pull request #560 from redhat-chai-bot/remove-inactive-owners-oadp-1.4
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `21da6ab34f9e` → `2945c62545ba`
  - [`3dbaacc8867a`](https://github.com/openshift/velero/commit/3dbaacc8867a64d1e4155ae3953fb3e47c8a4464) Fix CI workflows: MinIO image, Go version, linter action, and typos
  - [`b62aabefd8d6`](https://github.com/openshift/velero/commit/b62aabefd8d623b3dd0e17911f16caa0ef694658) Regenerate CRDs and RBAC for controller-gen v0.16.5
  - [`04207216cc7d`](https://github.com/openshift/velero/commit/04207216cc7d52047344fd6cf0e12cda9ad455e6) Remove changelog check workflow from oadp-1.4
  - [`8eb1d27f39ee`](https://github.com/openshift/velero/commit/8eb1d27f39eed52789d6996f314cab3f1f4dc031) Fix remaining CI: remove codecov, debug sleep, and add PLUGINS
  - [`157d637b88cb`](https://github.com/openshift/velero/commit/157d637b88cb1d6fb381c6ddafaf84d7e246b759) Replace inaccessible gcr.io/velero-gcp/busybox with busybox:1.37.0
  - [`41a1a07bd8ba`](https://github.com/openshift/velero/commit/41a1a07bd8ba07da40937a8abfbaebd9d2429745) Bump GitHub Actions to latest major versions
  - [`c291ff770dcf`](https://github.com/openshift/velero/commit/c291ff770dcf2cb070c2fc25d20ae4f4fe4b3ef5) Merge pull request #556 from Joeavaikath/fix-ci-workflows
  - [`4c673d985b77`](https://github.com/openshift/velero/commit/4c673d985b773720e552a2c42ec6422ca24272c6) UPSTREAM: <drop>: Updating go modules
  - [`0015a545a605`](https://github.com/openshift/velero/commit/0015a545a605d29c5c85d812365fa9dad6ef25db) Fix crds-verify-kind: use go-version-file and checkout first
  - [`21173224722e`](https://github.com/openshift/velero/commit/21173224722e04e9ea7aaddbe7ce47349ae73210) Merge pull request #553 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`2e2297d2f86f`](https://github.com/openshift/velero/commit/2e2297d2f86f88ad5fe6ab6340bc80c87b6f8a91) Fix CVE-2026-34986
  - [`abbc6c9095c9`](https://github.com/openshift/velero/commit/abbc6c9095c95cc4eadcb061955fc0fa4c88c4e1) Merge pull request #543 from oadp-rebasebot/cve-fix/oadp-1.4/20260713-1
  - [`71494fd9f415`](https://github.com/openshift/velero/commit/71494fd9f41582d175c2d59da2ccfacb4cdd66b5) Remove inactive users from OWNERS
  - [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb8c5cf1bdbfb9cd2c136da863e1c1) Merge pull request #560 from redhat-chai-bot/remove-inactive-owners-oadp-1.4
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `21da6ab34f9e` → `2945c62545ba`
  - [`3dbaacc8867a`](https://github.com/openshift/velero/commit/3dbaacc8867a64d1e4155ae3953fb3e47c8a4464) Fix CI workflows: MinIO image, Go version, linter action, and typos
  - [`b62aabefd8d6`](https://github.com/openshift/velero/commit/b62aabefd8d623b3dd0e17911f16caa0ef694658) Regenerate CRDs and RBAC for controller-gen v0.16.5
  - [`04207216cc7d`](https://github.com/openshift/velero/commit/04207216cc7d52047344fd6cf0e12cda9ad455e6) Remove changelog check workflow from oadp-1.4
  - [`8eb1d27f39ee`](https://github.com/openshift/velero/commit/8eb1d27f39eed52789d6996f314cab3f1f4dc031) Fix remaining CI: remove codecov, debug sleep, and add PLUGINS
  - [`157d637b88cb`](https://github.com/openshift/velero/commit/157d637b88cb1d6fb381c6ddafaf84d7e246b759) Replace inaccessible gcr.io/velero-gcp/busybox with busybox:1.37.0
  - [`41a1a07bd8ba`](https://github.com/openshift/velero/commit/41a1a07bd8ba07da40937a8abfbaebd9d2429745) Bump GitHub Actions to latest major versions
  - [`c291ff770dcf`](https://github.com/openshift/velero/commit/c291ff770dcf2cb070c2fc25d20ae4f4fe4b3ef5) Merge pull request #556 from Joeavaikath/fix-ci-workflows
  - [`4c673d985b77`](https://github.com/openshift/velero/commit/4c673d985b773720e552a2c42ec6422ca24272c6) UPSTREAM: <drop>: Updating go modules
  - [`0015a545a605`](https://github.com/openshift/velero/commit/0015a545a605d29c5c85d812365fa9dad6ef25db) Fix crds-verify-kind: use go-version-file and checkout first
  - [`21173224722e`](https://github.com/openshift/velero/commit/21173224722e04e9ea7aaddbe7ce47349ae73210) Merge pull request #553 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`2e2297d2f86f`](https://github.com/openshift/velero/commit/2e2297d2f86f88ad5fe6ab6340bc80c87b6f8a91) Fix CVE-2026-34986
  - [`abbc6c9095c9`](https://github.com/openshift/velero/commit/abbc6c9095c95cc4eadcb061955fc0fa4c88c4e1) Merge pull request #543 from oadp-rebasebot/cve-fix/oadp-1.4/20260713-1
  - [`71494fd9f415`](https://github.com/openshift/velero/commit/71494fd9f41582d175c2d59da2ccfacb4cdd66b5) Remove inactive users from OWNERS
  - [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb8c5cf1bdbfb9cd2c136da863e1c1) Merge pull request #560 from redhat-chai-bot/remove-inactive-owners-oadp-1.4
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `d2360cc9d557` → `2945c62545ba`
  - [`12cc772534c0`](https://github.com/openshift/velero/commit/12cc772534c0ac50849505f653ad9d6477fc9f40) UPSTREAM: <drop>: Updating go modules
  - [`21da6ab34f9e`](https://github.com/openshift/velero/commit/21da6ab34f9ef07312c2275ef1b2e0b461191728) Merge pull request #540 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`3dbaacc8867a`](https://github.com/openshift/velero/commit/3dbaacc8867a64d1e4155ae3953fb3e47c8a4464) Fix CI workflows: MinIO image, Go version, linter action, and typos
  - [`b62aabefd8d6`](https://github.com/openshift/velero/commit/b62aabefd8d623b3dd0e17911f16caa0ef694658) Regenerate CRDs and RBAC for controller-gen v0.16.5
  - [`04207216cc7d`](https://github.com/openshift/velero/commit/04207216cc7d52047344fd6cf0e12cda9ad455e6) Remove changelog check workflow from oadp-1.4
  - [`8eb1d27f39ee`](https://github.com/openshift/velero/commit/8eb1d27f39eed52789d6996f314cab3f1f4dc031) Fix remaining CI: remove codecov, debug sleep, and add PLUGINS
  - [`157d637b88cb`](https://github.com/openshift/velero/commit/157d637b88cb1d6fb381c6ddafaf84d7e246b759) Replace inaccessible gcr.io/velero-gcp/busybox with busybox:1.37.0
  - [`41a1a07bd8ba`](https://github.com/openshift/velero/commit/41a1a07bd8ba07da40937a8abfbaebd9d2429745) Bump GitHub Actions to latest major versions
  - [`c291ff770dcf`](https://github.com/openshift/velero/commit/c291ff770dcf2cb070c2fc25d20ae4f4fe4b3ef5) Merge pull request #556 from Joeavaikath/fix-ci-workflows
  - [`4c673d985b77`](https://github.com/openshift/velero/commit/4c673d985b773720e552a2c42ec6422ca24272c6) UPSTREAM: <drop>: Updating go modules
  - [`0015a545a605`](https://github.com/openshift/velero/commit/0015a545a605d29c5c85d812365fa9dad6ef25db) Fix crds-verify-kind: use go-version-file and checkout first
  - [`21173224722e`](https://github.com/openshift/velero/commit/21173224722e04e9ea7aaddbe7ce47349ae73210) Merge pull request #553 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`2e2297d2f86f`](https://github.com/openshift/velero/commit/2e2297d2f86f88ad5fe6ab6340bc80c87b6f8a91) Fix CVE-2026-34986
  - [`abbc6c9095c9`](https://github.com/openshift/velero/commit/abbc6c9095c95cc4eadcb061955fc0fa4c88c4e1) Merge pull request #543 from oadp-rebasebot/cve-fix/oadp-1.4/20260713-1
  - [`71494fd9f415`](https://github.com/openshift/velero/commit/71494fd9f41582d175c2d59da2ccfacb4cdd66b5) Remove inactive users from OWNERS
  - [`787b83d5efeb`](https://github.com/openshift/velero/commit/787b83d5efeb8c5cf1bdbfb9cd2c136da863e1c1) Merge pull request #560 from redhat-chai-bot/remove-inactive-owners-oadp-1.4
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

## :construction: Wave 4 — Downstream Controllers (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-08-10](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `787b83d5efeb` → `2945c62545ba`
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | [#156](https://github.com/openshift/oadp-must-gather/pull/156) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/6 | — | [2026-08-10](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/2 | — | [2026-08-10](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `0a38a4bfd039` → `42938cefa173`
  - [`a1d8b12d1205`](https://github.com/openshift/oadp-operator/commit/a1d8b12d1205c14030fecfba683dbadaf36283d5) OADP-7829: Fix DPA annotation changes not triggering reconciliation
  - [`b72e8144fdd6`](https://github.com/openshift/oadp-operator/commit/b72e8144fdd67401452a52bae8f3cdec572bbd02) Remove inactive users from OWNERS
  - [`1991a6ebc0f2`](https://github.com/openshift/oadp-operator/commit/1991a6ebc0f24b8dbf2564533505102fcd19b3ff) UPSTREAM: <drop>: Updating go modules
  - [`b5dc3075fb48`](https://github.com/openshift/oadp-operator/commit/b5dc3075fb48dfd6820c188e085dce2be7b76673) Merge pull request #2348 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`ed460aaf1cef`](https://github.com/openshift/oadp-operator/commit/ed460aaf1cef503211dffd4fb5358c072588707b) Merge pull request #2340 from redhat-chai-bot/remove-inactive-owners-oadp-1.4
  - [`42938cefa173`](https://github.com/openshift/oadp-operator/commit/42938cefa173d9c53bd6c1673897ec97fefd7eb5) Merge pull request #2208 from kaovilai/OADP-7829-fix-annotation-reconcile-1.4
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `787b83d5efeb` → `2945c62545ba`
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `787b83d5efeb` → `2945c62545ba`
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

**oadp-cli**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `787b83d5efeb` → `2945c62545ba`
  - [`5ee09103f8cc`](https://github.com/openshift/velero/commit/5ee09103f8cc82ca8efd4c3b46cf7907ec19a8e3) Call WaitGroup.Done() once only when PVB changes to final status the first time to avoid panic
  - [`0104c14f5f31`](https://github.com/openshift/velero/commit/0104c14f5f31b0a53f9adcbafb8825f2864bc18f) Update Go version from 1.22.5 to 1.23.0
  - [`e8d014fd3083`](https://github.com/openshift/velero/commit/e8d014fd3083e3c6383f426240f0879f25d0c86c) Fix WaitGroup handling to avoid panic by calling Done() only when PVB status changes to final for the first time
  - [`6d6a3079d0ff`](https://github.com/openshift/velero/commit/6d6a3079d0ffc265bef3b1d9554fb0c4de233f13) Add unit test for WaitGroup logic in Backupper event handler
  - [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba44c53e698ae014d6bedaf57e7004) Merge pull request #434 from kaovilai/8940-oadp-1.4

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
