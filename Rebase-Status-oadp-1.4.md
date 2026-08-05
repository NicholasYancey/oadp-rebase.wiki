# OADP Rebase Status: oadp-1.4

_Generated 2026-08-05 13:56 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/11 repos ready (36%)** | 7 errors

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
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-08-05](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-08-05)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-08-05)

## :construction: Wave 3 — Plugins and Operator (1/6)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | [#79](https://github.com/migtools/kubevirt-velero-plugin/pull/79) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-08-05](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-08-05](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | [#155](https://github.com/openshift/velero-plugin-for-aws/pull/155) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-08-05](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | [#69](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/69) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-08-05](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | [#158](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/158) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-08-05](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | [#152](https://github.com/openshift/velero-plugin-for-gcp/pull/152) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-08-05](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `21da6ab34f9e` → `787b83d5efeb`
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

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `d2360cc9d557` → `787b83d5efeb`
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

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `21da6ab34f9e` → `787b83d5efeb`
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

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `21da6ab34f9e` → `787b83d5efeb`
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

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `d2360cc9d557` → `787b83d5efeb`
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

## :white_check_mark: Wave 4 — Downstream Controllers (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | — | [2026-08-05](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | [#156](https://github.com/openshift/oadp-must-gather/pull/156) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 5/6 | — | [2026-08-05](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 2/3 | — | [2026-08-05](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `0a38a4bfd039` → `ed460aaf1cef`
  - [`b72e8144fdd6`](https://github.com/openshift/oadp-operator/commit/b72e8144fdd67401452a52bae8f3cdec572bbd02) Remove inactive users from OWNERS
  - [`1991a6ebc0f2`](https://github.com/openshift/oadp-operator/commit/1991a6ebc0f24b8dbf2564533505102fcd19b3ff) UPSTREAM: <drop>: Updating go modules
  - [`b5dc3075fb48`](https://github.com/openshift/oadp-operator/commit/b5dc3075fb48dfd6820c188e085dce2be7b76673) Merge pull request #2348 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`ed460aaf1cef`](https://github.com/openshift/oadp-operator/commit/ed460aaf1cef503211dffd4fb5358c072588707b) Merge pull request #2340 from redhat-chai-bot/remove-inactive-owners-oadp-1.4

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `c10a22a15a36` → `ed460aaf1cef`
  - [`6e9b9a318b4b`](https://github.com/openshift/oadp-operator/commit/6e9b9a318b4bf29d5816474c0eba47740d3991ad) Add joeavaikath to OWNERS
  - [`86d0d3045e26`](https://github.com/openshift/oadp-operator/commit/86d0d3045e26bd8ae9408f89c73bac501b957c68) Merge pull request #2269 from Joeavaikath/owners-add-joeavaikath-oadp-1.4
  - [`5ef1f8628469`](https://github.com/openshift/oadp-operator/commit/5ef1f8628469356dc292b2f30ce9c4a5b8f9ca8b) Remove duplicate legacy controller-gen variable and target
  - [`c6f44732952f`](https://github.com/openshift/oadp-operator/commit/c6f44732952fd0ad564418cbc0b6473caba09ab6) Merge pull request #2276 from Joeavaikath/remove-legacy-controller-gen-oadp-1.4
  - [`ee23fb1df283`](https://github.com/openshift/oadp-operator/commit/ee23fb1df28336bf5325192a1f427ad6cc9f9009) Bump CSV metadata to v1.4.11
  - [`dbc2eda2a8c8`](https://github.com/openshift/oadp-operator/commit/dbc2eda2a8c88f5ac392cd44615a3ecbb9cd77f7) Merge pull request #2281 from Joeavaikath/bump-csv-1.4.11
  - [`e6227bf8bd34`](https://github.com/openshift/oadp-operator/commit/e6227bf8bd3441e7c4170a482ce03a2528759f75) Add e2e backup and restore test suite for oadp-cli (#1835)
  - [`b7f5b439d7bf`](https://github.com/openshift/oadp-operator/commit/b7f5b439d7bf2d1ebb4a7a2be0ee0b09abdf1439) ci change to avoid interactive prompt (#1899)
  - [`368580e99da5`](https://github.com/openshift/oadp-operator/commit/368580e99da5e3fc784c30aeaeb89fcf2821fb18) Add timeout and retry to CLI log/describe commands in e2e tests (#2049)
  - [`18c1fd65d722`](https://github.com/openshift/oadp-operator/commit/18c1fd65d7227f7e0e9ad584312b695a08eb5c99) Fix CLI E2E tests missing ReadyToStart backup/restore phase (#2129)
  - [`21dd6b35443d`](https://github.com/openshift/oadp-operator/commit/21dd6b35443d8014969bdeb7675b4dc7230f6a3a) Cherry picked CLI download controller and console crd from oadp-1.6
  - [`bd58862ee7c8`](https://github.com/openshift/oadp-operator/commit/bd58862ee7c8573574688d1f5985ef1bd4356116) UPSTREAM: <drop>: Updating go modules
  - [`8010f6c8bc8c`](https://github.com/openshift/oadp-operator/commit/8010f6c8bc8c1cec948176e04b742405ea9ce5df) UPSTREAM: <drop>: update Velero CRDs @ oadp-1.4
  - [`89e415b228b3`](https://github.com/openshift/oadp-operator/commit/89e415b228b37b362435d31dc05ee0ce9e7b4dab) UPSTREAM: <drop>: make bundle update
  - [`c3583a8f77c6`](https://github.com/openshift/oadp-operator/commit/c3583a8f77c66fffe91bd12b189e0f3698c7df97) Used string literals and pin oadp-cli to oadp-1.4
  - [`95cd27e5c81b`](https://github.com/openshift/oadp-operator/commit/95cd27e5c81b1b974f1c042f6af7b9a93449988c) make test error fix
  - [`ea03ea87da44`](https://github.com/openshift/oadp-operator/commit/ea03ea87da44659bb44efc6e0acb8d37ff411f8a) Add RELATED_IMAGE, RBAC, and CSV entries for console CLI download
  - [`963b87007013`](https://github.com/openshift/oadp-operator/commit/963b87007013234247d891266e14bf9b4084b5c9) Merge pull request #2292 from NicholasYancey/backport-cli-e2e-1.4
  - [`c695230ace36`](https://github.com/openshift/oadp-operator/commit/c695230ace36a479af88f85924bafac5493faf68) Merge pull request #2291 from NicholasYancey/backport-cli-download-1.4
  - [`c7ee12768bc2`](https://github.com/openshift/oadp-operator/commit/c7ee12768bc2c6d531af76465375cb51454aef21) Added oadp-cli-binaries-rhel9 to bundle/image-references for oadp-1.4
  - [`c5ab72928361`](https://github.com/openshift/oadp-operator/commit/c5ab72928361c09cc6d5b2c4292debe421f1f05b) Merge pull request #2293 from NicholasYancey/image-ref-oadp-1.4
  - [`e334d7d8e133`](https://github.com/openshift/oadp-operator/commit/e334d7d8e133aebe5b6c612b9ae943f5634ddc30) Merge pull request #2277 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`b6fcc2159424`](https://github.com/openshift/oadp-operator/commit/b6fcc2159424b39f0a95d2ec3606036126b6d507) update go.mod
  - [`41280971174a`](https://github.com/openshift/oadp-operator/commit/41280971174a6ef64d4073ba87ca23bd5ea3d03c) Merge pull request #2311 from Joeavaikath/oadp-14-modupdate
  - [`a1eedd666133`](https://github.com/openshift/oadp-operator/commit/a1eedd6661332b9305a3a124d1491ea953f88c7d) add readiness probes to CLI download server (#2312)
  - [`d2351263e6db`](https://github.com/openshift/oadp-operator/commit/d2351263e6db39ec9c4a20c1621f96febd074d23) reconciling the ServiceAccount
  - [`59175fda0f40`](https://github.com/openshift/oadp-operator/commit/59175fda0f400eba8a5e926ece419830ee8e9851) Merge pull request #2322 from NicholasYancey/backport-service-account-reconcile-1.4
  - [`03dafacc63e0`](https://github.com/openshift/oadp-operator/commit/03dafacc63e0de8f7e52a577cc93fc2ea795bcb8) added service probe
  - [`17801ccb5250`](https://github.com/openshift/oadp-operator/commit/17801ccb5250f50322109fc7516ff7423f201b9a) Merge pull request #2325 from NicholasYancey/add-startup-probe-1.4-only
  - [`0e73026efb2e`](https://github.com/openshift/oadp-operator/commit/0e73026efb2e210c488d3f5e15488a631a99da4b) UPSTREAM: <drop>: Updating go modules
  - [`39f7d6bd93de`](https://github.com/openshift/oadp-operator/commit/39f7d6bd93de8459647adeb70e5e3263b94d666b) UPSTREAM: <drop>: update Velero CRDs @ oadp-1.4
  - [`b471b47daec6`](https://github.com/openshift/oadp-operator/commit/b471b47daec6f708fd4ddee49edc13cd96e69f86) UPSTREAM: <drop>: make bundle update
  - [`0a38a4bfd039`](https://github.com/openshift/oadp-operator/commit/0a38a4bfd03920301f81e33b0cd7fa9e522f38ed) Merge pull request #2302 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`b72e8144fdd6`](https://github.com/openshift/oadp-operator/commit/b72e8144fdd67401452a52bae8f3cdec572bbd02) Remove inactive users from OWNERS
  - [`1991a6ebc0f2`](https://github.com/openshift/oadp-operator/commit/1991a6ebc0f24b8dbf2564533505102fcd19b3ff) UPSTREAM: <drop>: Updating go modules
  - [`b5dc3075fb48`](https://github.com/openshift/oadp-operator/commit/b5dc3075fb48dfd6820c188e085dce2be7b76673) Merge pull request #2348 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`ed460aaf1cef`](https://github.com/openshift/oadp-operator/commit/ed460aaf1cef503211dffd4fb5358c072588707b) Merge pull request #2340 from redhat-chai-bot/remove-inactive-owners-oadp-1.4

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
