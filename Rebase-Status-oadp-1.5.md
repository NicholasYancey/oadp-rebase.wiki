# OADP Rebase Status: oadp-1.5

_Generated 2026-07-22 22:57 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**1/13 repos ready (7%)** | 12 errors

### :construction: Velero Tag Alignment

6/10 repos at or after `v1.16.2` (`a60808256d36`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`db545c8e2387`](https://github.com/openshift/velero/commit/db545c8e2387) | :x: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`8fbcf3a8da11`](https://github.com/openshift/velero/commit/8fbcf3a8da11) | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`db545c8e2387`](https://github.com/openshift/velero/commit/db545c8e2387) | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`db545c8e2387`](https://github.com/openshift/velero/commit/db545c8e2387) | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e) | :white_check_mark: |


### :shield: Open CVE Fix PRs (1)

| Repo | PR | Opened |
| --- | --- | --- |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [#2295 Fix CVE-2026-34986](https://github.com/openshift/oadp-operator/pull/2295) | 2026-07-13 |


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.19.0-velero.1](https://github.com/project-velero/kopia/tree/v0.19.0-velero.1) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.5/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.16.2](https://github.com/velero-io/velero/tree/v1.16.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | ✅ | [2026-07-22](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.5/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `84facc5965e3` → `a89770bdd70e`
  - [`1936bbada264`](https://github.com/migtools/kopia/commit/1936bbada2646896a8203b1a048016ad0df6c83e) fix cve's for 1.5.8
  - [`0b8e2ce6467d`](https://github.com/migtools/kopia/commit/0b8e2ce6467d41fbb48cb7510769038f5d7523bf) screw ur checks
  - [`a89770bdd70e`](https://github.com/migtools/kopia/commit/a89770bdd70e4b8070a54b7f9ebd56e6fc313990) Merge pull request #25 from migtools/oadp158cve

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.8.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.8.0) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5) | — | ❌ | [1.23.6](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | ✅ | ✅ | [2026-07-22](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5) | [#283](https://github.com/openshift/hypershift-oadp-plugin/pull/283) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-07-22](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5) | [#2295](https://github.com/openshift/oadp-operator/pull/2295) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/1 | — | [2026-07-22](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-07-22](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-07-22](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5) | [#139](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/139) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-07-22](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5) | [#135](https://github.com/openshift/velero-plugin-for-gcp/pull/135) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-07-22](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :x: branch rebase-bot-oadp-1.5 not found in oadp-rebasebot/kubevirt-velero-plugin

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `8fbcf3a8da11` → `c9cfd6421c45`
  - [`a8ce0fe3a458`](https://github.com/openshift/velero/commit/a8ce0fe3a458378eb71c18e76552b805c142b901) Add BSL status check for backup/restore operations.
  - [`5d0293a5c86a`](https://github.com/openshift/velero/commit/5d0293a5c86a6fe8c9e9a9ed5265407c55543ccc) Prep for Konflux (#385)
  - [`924d1fb321fb`](https://github.com/openshift/velero/commit/924d1fb321fb28928938404b654933a3c4f5a2d1) Red Hat Konflux update oadp-velero-oadp-1-5 (#386)
  - [`5c888b671ed1`](https://github.com/openshift/velero/commit/5c888b671ed1d3e5b4bd93473563ba2942b1fe0f) Konflux: multiarch, tags, labels (#402)
  - [`8aeb8a2e70ab`](https://github.com/openshift/velero/commit/8aeb8a2e70ab620c2efc3af73dd402bd24a13d8e) Merge pull request #9010 from blackpiglet/7785_1.16
  - [`0ced7e039293`](https://github.com/openshift/velero/commit/0ced7e0392936bf1a5623f56e7eed1b1b9350886) Red Hat Konflux update oadp-velero-oadp-1-5 (#411)
  - [`c454727b5ead`](https://github.com/openshift/velero/commit/c454727b5ead47def65daddc7aa23ba53af88280) chore(deps): update konflux references (#394)
  - [`5fd266b48d09`](https://github.com/openshift/velero/commit/5fd266b48d098614e8dba36a285b65fc79a09341) chore(deps): update konflux references (#413)
  - [`c5900973e7ec`](https://github.com/openshift/velero/commit/c5900973e7ecd1b3b725b2ff0ca1e0d3be9fbaf6) add velero release to the velero container tags (#424)
  - [`3415f39a7690`](https://github.com/openshift/velero/commit/3415f39a76907b28373f30600645bceca1b1e728) Bump golang to v1.23.10 to fix CVEs for 1.16.2 release (#9058)
  - [`6709a8a24b69`](https://github.com/openshift/velero/commit/6709a8a24b69d36f92b098d0c8536a301453197e) Allow for proper tracking of multiple hooks per container
  - [`1017d7aa6ab5`](https://github.com/openshift/velero/commit/1017d7aa6ab5d5b34b8ff7989a18ed09386a2576) Merge pull request #9060 from sseago/multiple-hook-tracking-1.16
  - [`043005c7a489`](https://github.com/openshift/velero/commit/043005c7a489333ec73eac8f19280ef292a5811c) Mounted cloud credentials should not be world-readable (#8919) (#9094)
  - [`fd9f3fe79f3f`](https://github.com/openshift/velero/commit/fd9f3fe79f3f05f0f32bd0da5567f4bbc59fd52e) issue 9077: don't block backup deletion on list VS error (#9101)
  - [`8f51c1c08c6f`](https://github.com/openshift/velero/commit/8f51c1c08c6fb457b196c8fee7658cec2f9bb86c) Fix missing defaultVolumesToFsBackup flag output in Velero describe backup cmd (#9056)
  - [`78fd58fb43f9`](https://github.com/openshift/velero/commit/78fd58fb43f9f34aea8bc4fcb7d12fde38ccfcef) Update Backup describe string for DefaultVolumesToFSBackup flag (#9105)
  - [`8adfd8d0b105`](https://github.com/openshift/velero/commit/8adfd8d0b105c7b07f377876e638af7b4c348dc7) Merge pull request #9103 from shubham-pampattiwar/fix-backup-desc-cp
  - [`0fc7e2f98a4d`](https://github.com/openshift/velero/commit/0fc7e2f98a4d0bd14eefe0b9ef5bea72ced14c71) Add imagePullSecrets inheritance for VGDP pod and maintenance job. (#9102)
  - [`189a5b283644`](https://github.com/openshift/velero/commit/189a5b283644c06a01bd997206b5ea1d8d2c40cb) Bump Golang, Ubuntu, and golang.org/x/oauth2 to fix CVEs. (#9104)
  - [`cc2dc02cbc75`](https://github.com/openshift/velero/commit/cc2dc02cbc757a51f00177ae66f018e449ed6b88) 1.16.2 changelog
  - [`5ae1caef9d0a`](https://github.com/openshift/velero/commit/5ae1caef9d0a9532e6f953b2d856b0768895b6ac) Merge pull request #9107 from Lyndon-Li/release-1.16
  - [`befd9d4b5188`](https://github.com/openshift/velero/commit/befd9d4b518845dd5cff0f474a0a43aaef3c1b06) Bump the Velero and plugin image versions for the upgrade and migration tests.
  - [`a60808256d36`](https://github.com/openshift/velero/commit/a60808256d36a77a42e1ebc160ee8117477a83fa) Merge pull request #9108 from blackpiglet/bump_e2e_upgrade_versions
  - [`7119bd8b1450`](https://github.com/openshift/velero/commit/7119bd8b145072e4870a97f2739fbc24833415e2) oadp-1.5: Update Konflux references (#430)
  - [`7cbc3312c8ba`](https://github.com/openshift/velero/commit/7cbc3312c8ba36a53e57193a88137f6ee3b5c185) merge upstream/v1.16.2 into fix-oadp-1.5
  - [`b694f77f13ea`](https://github.com/openshift/velero/commit/b694f77f13eae8c3f2f5bbd7a5521b60d5b5db56) skip subresource in resource discovery (#6688)
  - [`ed84f9b10d2a`](https://github.com/openshift/velero/commit/ed84f9b10d2ad36c538df5a8ad3b62320f62d1f3) fix issue 6753
  - [`0aa3848b1d72`](https://github.com/openshift/velero/commit/0aa3848b1d721f12a5840f862b6b6683c268325d) Update restore controller logic for restore deletion (#6761)
  - [`3e19813d9481`](https://github.com/openshift/velero/commit/3e19813d9481af6f21a1b3d067346966e4d38aa8) Fix #6752: add namespace exclude check.
  - [`0ca5308ab9d9`](https://github.com/openshift/velero/commit/0ca5308ab9d92d677d474a152d6601e1034ab2d7) add csi snapshot data movement doc
  - [`4db9a6156c87`](https://github.com/openshift/velero/commit/4db9a6156c87c171738765c6e9d50f7853e62825) Modify changelogs for v1.12
  - [`467891307b62`](https://github.com/openshift/velero/commit/467891307b62fc513eeb956ede585cb04d03c36b) issue 6786:always delete VSC regardless of the deletion policy
  - [`7d7329fce3db`](https://github.com/openshift/velero/commit/7d7329fce3db77aeacaad3bc5e7ab5108578efc0) issue: move plugin depdending podvolume functions to util pkg
  - [`9295ba0eac5a`](https://github.com/openshift/velero/commit/9295ba0eac5adfe7c0da5beb31995f4cd1d53c62) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`f9f69a140a61`](https://github.com/openshift/velero/commit/f9f69a140a61430d6df923ca83d25c250cb85202) changelog
  - [`98b1bebf6edd`](https://github.com/openshift/velero/commit/98b1bebf6edd8c3e330f164f4ec71cd995a22bbf) Add support for block volumes (#6680) (#6897)
  - [`17bba59a9a9e`](https://github.com/openshift/velero/commit/17bba59a9a9eac45105e6b50429f514c0c88d1c1) Replace the base image with paketobuildpacks image
  - [`93ffff642e7b`](https://github.com/openshift/velero/commit/93ffff642e7b55b4978eead734e9f206a1845ba5) issue 6734: spread backup pod evenly
  - [`ed66727aff1e`](https://github.com/openshift/velero/commit/ed66727aff1e74ebbfadcd3391bbb2bb369c0716) Add doc links for new features to release note
  - [`a9df15aa638b`](https://github.com/openshift/velero/commit/a9df15aa638bee5ed09dd562cbb415bcfebeb14c) fix issue 6647
  - [`a5ecddf19279`](https://github.com/openshift/velero/commit/a5ecddf192795f7ead83955d9a83ffbf89a0d2bb) Perf improvements for existing resource restore
  - [`634085582a64`](https://github.com/openshift/velero/commit/634085582a64381ea315b32ac3d7e86f38333e2c) issue #6807: Retry failed create when using generateName
  - [`98676df74ec8`](https://github.com/openshift/velero/commit/98676df74ec8e0a74ee3f6e0eca119418b967d77) Import auth provider plugins
  - [`7cd934ff6577`](https://github.com/openshift/velero/commit/7cd934ff6577a075fdff7b587244e24207b47fce) Add v1.12.1 changelog
  - [`e635571f31c7`](https://github.com/openshift/velero/commit/e635571f31c7a2c0cd6ed5064fff1dcdb0a16fc1) Make Windows build skip BlockMode code.
  - [`332318ced79d`](https://github.com/openshift/velero/commit/332318ced79d67ba231e29077d10d9a1e3184bed) udmrepo use region specified in BSL when s3URL is empty
  - [`81e9cc4ec265`](https://github.com/openshift/velero/commit/81e9cc4ec26504615882f372188920f82074fb2c) Change v1.12.1 changelog
  - [`8b511d04f7e8`](https://github.com/openshift/velero/commit/8b511d04f7e85ed113abcd4df607d71404e1d697) Dockerfile.ubi/travis local files
  - [`db6e9fe27621`](https://github.com/openshift/velero/commit/db6e9fe276210bffcce1566adcb753021bd28eb5) Add BZ + Publish automation to repo (#82)
  - [`b639f50eca6f`](https://github.com/openshift/velero/commit/b639f50eca6f5004e11cdeb5c73f6233522ee13b) remove dependabot config from fork
  - [`7eba8d0196e0`](https://github.com/openshift/velero/commit/7eba8d0196e0f8c5fbe1c74d3d738069f78c7927) Create Makefile.prow
  - [`a5f6e956b98f`](https://github.com/openshift/velero/commit/a5f6e956b98f11433dbf8a2ab5a8d2aef866cd39) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`ee182606288b`](https://github.com/openshift/velero/commit/ee182606288bd3c8ccc66db80dd83d1e602602df) build velero-helper binary for datamover pod
  - [`5643db73671b`](https://github.com/openshift/velero/commit/5643db73671b0a447d483024014365186743080a) restore: Use warning when Create IsAlreadyExist and Get error
  - [`d8df33d337db`](https://github.com/openshift/velero/commit/d8df33d337dbb139b6c3e02bccb86692ad53d9c0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`094ca43551de`](https://github.com/openshift/velero/commit/094ca43551decb3f6b39eb4ac9e2b91370d3031b) use ubi9-latest to build
  - [`fc6fec156a10`](https://github.com/openshift/velero/commit/fc6fec156a1060a59a1cc25ee3cb0d744780c514) OADP-4225: add tzdata to Dockerfile.ubi
  - [`36ca505b27e5`](https://github.com/openshift/velero/commit/36ca505b27e533c56660ae37df70fc9323672aac) fix: CI (#316)
  - [`76e9e3c1ee43`](https://github.com/openshift/velero/commit/76e9e3c1ee433259843543ee62679d0923937056) fix: ARM images (#332)
  - [`6187a849276e`](https://github.com/openshift/velero/commit/6187a849276ec535898303068c14b5c53f7920e9) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7a92b948e096`](https://github.com/openshift/velero/commit/7a92b948e096c77ac89b9c4fdb039dc082650088) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`e6e0fdf2947e`](https://github.com/openshift/velero/commit/e6e0fdf2947e47bc883650799073fbeebc2fd355) Downstream only: Rework of Makefile and incusion of lint
  - [`b19d7221c173`](https://github.com/openshift/velero/commit/b19d7221c1731d6f530a6c42a5da343fd969310f) Downstream only - fix lint error in downtream change (#343)
  - [`940c17f80f2d`](https://github.com/openshift/velero/commit/940c17f80f2dc3b4e02627646ac17b6151e6e6b9) run oadp-operator e2e test from the velero repo (#353)
  - [`1683ba0636e3`](https://github.com/openshift/velero/commit/1683ba0636e308d50e4db8734945dbd31873365e) DS Owners
  - [`96868531aaf9`](https://github.com/openshift/velero/commit/96868531aaf92379f3ed5c16114470fbf9c22c02) updated controller-gen version
  - [`399e525dbdd7`](https://github.com/openshift/velero/commit/399e525dbdd773954a9a91ae516ec37f6800f153) Include velero-restore-helper binary in velero image (#375)
  - [`7f0c21259e97`](https://github.com/openshift/velero/commit/7f0c21259e979edfa106bae47f9b908e67399e88) OADP-5952: downstream only, update error message disableFsBackup (#380)
  - [`f6ad198d39ef`](https://github.com/openshift/velero/commit/f6ad198d39ef8fe043f70c4fe73c77ab3aa8817a) Summary of Changes: (#381)
  - [`04a2e7dc7d34`](https://github.com/openshift/velero/commit/04a2e7dc7d3479a7bbabf0fea08046d362433388) Prep for Konflux (#385)
  - [`596b279c40fa`](https://github.com/openshift/velero/commit/596b279c40fa80468a3a38c14f444c7c68b3e21d) Red Hat Konflux update oadp-velero-oadp-1-5 (#386)
  - [`b5cf5de68517`](https://github.com/openshift/velero/commit/b5cf5de68517c0e0bd5b7b277cfb6d78dadeb4d5) Konflux: multiarch, tags, labels (#402)
  - [`509341fd46a2`](https://github.com/openshift/velero/commit/509341fd46a23a5e0cb81a7d41ccee2802948647) Red Hat Konflux update oadp-velero-oadp-1-5 (#411)
  - [`5caaeb562989`](https://github.com/openshift/velero/commit/5caaeb56298940e76ea2e9503fe251d65b44a235) chore(deps): update konflux references (#394)
  - [`cc88b16b5560`](https://github.com/openshift/velero/commit/cc88b16b5560321f8e7e0b330ebd0b4e0be70c6d) chore(deps): update konflux references (#413)
  - [`589160fcf5ca`](https://github.com/openshift/velero/commit/589160fcf5caeb39ad7e8a68f6fda4b72d602be5) add velero release to the velero container tags (#424)
  - [`34286465c608`](https://github.com/openshift/velero/commit/34286465c6082778ff77117d7923df7eb754021e) oadp-1.5: Update Konflux references (#430)
  - [`c33d9900a859`](https://github.com/openshift/velero/commit/c33d9900a859568a30c3c8846ce1c6c11fe14153) UPSTREAM: <drop>: Updating go modules
  - [`5c46ff76b8c8`](https://github.com/openshift/velero/commit/5c46ff76b8c8a40eeb151bf2bdae92575ea45afb) UPSTREAM: <drop>: update restic @ 80230f042 (branch oadp-1.5)
  - [`639372e040a8`](https://github.com/openshift/velero/commit/639372e040a843dfa3b4be3d3ee96d4a202684e9) Red Hat Konflux purge oadp-velero-oadp-1-5
  - [`bbc9cafb73aa`](https://github.com/openshift/velero/commit/bbc9cafb73aa4bd4610b7ce2b8fa0d650fbc02c5) Merge pull request #444 from openshift/konflux-purge-oadp-velero-oadp-1-5
  - [`f2ff1fb0848b`](https://github.com/openshift/velero/commit/f2ff1fb0848b68a0e09471301d965df87addfd3c) oadp-1.5: Prepare for ART Konflux builds
  - [`bb16c8444fc0`](https://github.com/openshift/velero/commit/bb16c8444fc08548bd6d09a7d7fde519eb969e3b) Merge pull request #449 from rayfordj/konflux/1.5/art
  - [`06673d9eae19`](https://github.com/openshift/velero/commit/06673d9eae191bf4b2f6de21ae2cda1659b0323a) Konflux: ART: Add LABEL(s)
  - [`fbab83cfc995`](https://github.com/openshift/velero/commit/fbab83cfc9956b7b6c30a6e3fa5c4557e8341602) Merge pull request #455 from rayfordj/konflux/1-5/add-labels
  - [`64a8085193ac`](https://github.com/openshift/velero/commit/64a8085193ac3f447c4d7b6247009852ecda057e) Fix DBR stuck when CSI snapshot no longer exists in cloud provider (#9581)
  - [`f4703227e216`](https://github.com/openshift/velero/commit/f4703227e216ac32df677a6b45d3644bd5f35fe0) Merge pull request #482 from shubham-pampattiwar/cherry-pick-fix-dbr-stuck-oadp-1.5
  - [`f46e9e920c91`](https://github.com/openshift/velero/commit/f46e9e920c91296bc0b60e2567474de7ec9e8bff) Fix CVEs: bump Go to 1.25.8 and update x/crypto, x/net
  - [`1b8c9c4464d0`](https://github.com/openshift/velero/commit/1b8c9c4464d0952450411e6ff9039619e8bf8083) Merge pull request #486 from kaovilai/fix-cves-oadp-1.5
  - [`efadfcda8aeb`](https://github.com/openshift/velero/commit/efadfcda8aeb1dc3fe65abaed1c974546464c9f8) UPSTREAM: <drop>: Drop coverprofile, update golangci-lint to v2.5.0, fix envtest
  - [`4a64bb965df6`](https://github.com/openshift/velero/commit/4a64bb965df62a689904e84ea9f966286c5a0321) UPSTREAM: <drop>: Migrate golangci config to v2, auto-fix lint issues
  - [`bfdc0798a128`](https://github.com/openshift/velero/commit/bfdc0798a1287d887dac596da4735edc381f4863) UPSTREAM: <drop>: Fix non-constant format string in Logf, exclude restic from goimports
  - [`fcae58f310c7`](https://github.com/openshift/velero/commit/fcae58f310c70c994879f8a5bf612a8be4a0872d) Merge pull request #501 from kaovilai/drop-coverprofile-update-lint-envtest-oadp-1.5
  - [`20fd5d5e6fc7`](https://github.com/openshift/velero/commit/20fd5d5e6fc775c6a6b69b8212df80c76229b6ae) refactor: Optimize VSC handle readiness polling for VSS backups
  - [`6f601f62e897`](https://github.com/openshift/velero/commit/6f601f62e8973974437eb7e398924debc426bd0b) feat: Implement early frequent polling for CSI snapshots
  - [`a55bc1d7baec`](https://github.com/openshift/velero/commit/a55bc1d7baec5d58e2f5a543ef3e7cf32448e6aa) updated for 1.5 imports
  - [`e8ffd8d87b42`](https://github.com/openshift/velero/commit/e8ffd8d87b428fdef1f28ab10146c3fdeca6759a) Merge pull request #499 from sseago/vss-1.5
  - [`ce5749d1d0b6`](https://github.com/openshift/velero/commit/ce5749d1d0b6d992593cdbb3d35bbe6f42b682cd) Fix CSI snapshot rate limiter context deadline errors
  - [`87a03c3d2c32`](https://github.com/openshift/velero/commit/87a03c3d2c321d55893c08afdb8b1925dd9c81f3) Merge pull request #510 from openshift-cherrypick-robot/cherry-pick-509-to-oadp-1.5
  - [`fb616606db26`](https://github.com/openshift/velero/commit/fb616606db260ad97731eeb64f7dcb65144f6ebc) cve's for oadp-1.5.8
  - [`a1e36dc7c69e`](https://github.com/openshift/velero/commit/a1e36dc7c69ee73a57794a122348b6fdc546a49f) Merge pull request #513 from weshayutin/oadp158cve
  - [`d64d4912dd10`](https://github.com/openshift/velero/commit/d64d4912dd10f60bab184c0ea25b0c8a68a0c030) OADP-8125: CVE-2026-39821
  - [`2e869274a6bf`](https://github.com/openshift/velero/commit/2e869274a6bff5fa1fac374049c459b5cbd2b6d6) Update restic submodule to fix CVE-2026-33186
  - [`32d5b30ce83e`](https://github.com/openshift/velero/commit/32d5b30ce83e313f1b5fb4f6e029cc963f69c44f) Merge pull request #515 from weshayutin/update-retic-submod
  - [`dd06e0f56019`](https://github.com/openshift/velero/commit/dd06e0f560193d9cbe44301e57ca7f262e896d91) Merge pull request #514 from weshayutin/CVE-2026-39821
  - [`cae369e850c8`](https://github.com/openshift/velero/commit/cae369e850c8a93f88330086ba38b1050cbf5665) UPSTREAM: <drop>: Updating go modules
  - [`6e809b8d9ee7`](https://github.com/openshift/velero/commit/6e809b8d9ee79bf8d3a715d09d4b29ea301a8921) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`e9c89e4985d0`](https://github.com/openshift/velero/commit/e9c89e4985d0c43fc60ec6e212de53aa7ab138b2) Merge pull request #476 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`15d0a5b1bf9e`](https://github.com/openshift/velero/commit/15d0a5b1bf9eb45e419c6616ed5fc46901df4c61) Add joeavaikath to OWNERS
  - [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e753c7f7bab0aa0433ce9e3b5469f) Merge pull request #532 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `04e8f00c613a` → `c9cfd6421c45`
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `c9cfd6421c45`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `c9cfd6421c45`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `db545c8e2387` → `c9cfd6421c45`
  - [`a8ce0fe3a458`](https://github.com/openshift/velero/commit/a8ce0fe3a458378eb71c18e76552b805c142b901) Add BSL status check for backup/restore operations.
  - [`8aeb8a2e70ab`](https://github.com/openshift/velero/commit/8aeb8a2e70ab620c2efc3af73dd402bd24a13d8e) Merge pull request #9010 from blackpiglet/7785_1.16
  - [`3415f39a7690`](https://github.com/openshift/velero/commit/3415f39a76907b28373f30600645bceca1b1e728) Bump golang to v1.23.10 to fix CVEs for 1.16.2 release (#9058)
  - [`6709a8a24b69`](https://github.com/openshift/velero/commit/6709a8a24b69d36f92b098d0c8536a301453197e) Allow for proper tracking of multiple hooks per container
  - [`1017d7aa6ab5`](https://github.com/openshift/velero/commit/1017d7aa6ab5d5b34b8ff7989a18ed09386a2576) Merge pull request #9060 from sseago/multiple-hook-tracking-1.16
  - [`043005c7a489`](https://github.com/openshift/velero/commit/043005c7a489333ec73eac8f19280ef292a5811c) Mounted cloud credentials should not be world-readable (#8919) (#9094)
  - [`fd9f3fe79f3f`](https://github.com/openshift/velero/commit/fd9f3fe79f3f05f0f32bd0da5567f4bbc59fd52e) issue 9077: don't block backup deletion on list VS error (#9101)
  - [`8f51c1c08c6f`](https://github.com/openshift/velero/commit/8f51c1c08c6fb457b196c8fee7658cec2f9bb86c) Fix missing defaultVolumesToFsBackup flag output in Velero describe backup cmd (#9056)
  - [`78fd58fb43f9`](https://github.com/openshift/velero/commit/78fd58fb43f9f34aea8bc4fcb7d12fde38ccfcef) Update Backup describe string for DefaultVolumesToFSBackup flag (#9105)
  - [`8adfd8d0b105`](https://github.com/openshift/velero/commit/8adfd8d0b105c7b07f377876e638af7b4c348dc7) Merge pull request #9103 from shubham-pampattiwar/fix-backup-desc-cp
  - [`0fc7e2f98a4d`](https://github.com/openshift/velero/commit/0fc7e2f98a4d0bd14eefe0b9ef5bea72ced14c71) Add imagePullSecrets inheritance for VGDP pod and maintenance job. (#9102)
  - [`189a5b283644`](https://github.com/openshift/velero/commit/189a5b283644c06a01bd997206b5ea1d8d2c40cb) Bump Golang, Ubuntu, and golang.org/x/oauth2 to fix CVEs. (#9104)
  - [`cc2dc02cbc75`](https://github.com/openshift/velero/commit/cc2dc02cbc757a51f00177ae66f018e449ed6b88) 1.16.2 changelog
  - [`5ae1caef9d0a`](https://github.com/openshift/velero/commit/5ae1caef9d0a9532e6f953b2d856b0768895b6ac) Merge pull request #9107 from Lyndon-Li/release-1.16
  - [`befd9d4b5188`](https://github.com/openshift/velero/commit/befd9d4b518845dd5cff0f474a0a43aaef3c1b06) Bump the Velero and plugin image versions for the upgrade and migration tests.
  - [`a60808256d36`](https://github.com/openshift/velero/commit/a60808256d36a77a42e1ebc160ee8117477a83fa) Merge pull request #9108 from blackpiglet/bump_e2e_upgrade_versions
  - [`7cbc3312c8ba`](https://github.com/openshift/velero/commit/7cbc3312c8ba36a53e57193a88137f6ee3b5c185) merge upstream/v1.16.2 into fix-oadp-1.5
  - [`b694f77f13ea`](https://github.com/openshift/velero/commit/b694f77f13eae8c3f2f5bbd7a5521b60d5b5db56) skip subresource in resource discovery (#6688)
  - [`ed84f9b10d2a`](https://github.com/openshift/velero/commit/ed84f9b10d2ad36c538df5a8ad3b62320f62d1f3) fix issue 6753
  - [`0aa3848b1d72`](https://github.com/openshift/velero/commit/0aa3848b1d721f12a5840f862b6b6683c268325d) Update restore controller logic for restore deletion (#6761)
  - [`3e19813d9481`](https://github.com/openshift/velero/commit/3e19813d9481af6f21a1b3d067346966e4d38aa8) Fix #6752: add namespace exclude check.
  - [`0ca5308ab9d9`](https://github.com/openshift/velero/commit/0ca5308ab9d92d677d474a152d6601e1034ab2d7) add csi snapshot data movement doc
  - [`4db9a6156c87`](https://github.com/openshift/velero/commit/4db9a6156c87c171738765c6e9d50f7853e62825) Modify changelogs for v1.12
  - [`467891307b62`](https://github.com/openshift/velero/commit/467891307b62fc513eeb956ede585cb04d03c36b) issue 6786:always delete VSC regardless of the deletion policy
  - [`7d7329fce3db`](https://github.com/openshift/velero/commit/7d7329fce3db77aeacaad3bc5e7ab5108578efc0) issue: move plugin depdending podvolume functions to util pkg
  - [`9295ba0eac5a`](https://github.com/openshift/velero/commit/9295ba0eac5adfe7c0da5beb31995f4cd1d53c62) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`f9f69a140a61`](https://github.com/openshift/velero/commit/f9f69a140a61430d6df923ca83d25c250cb85202) changelog
  - [`98b1bebf6edd`](https://github.com/openshift/velero/commit/98b1bebf6edd8c3e330f164f4ec71cd995a22bbf) Add support for block volumes (#6680) (#6897)
  - [`17bba59a9a9e`](https://github.com/openshift/velero/commit/17bba59a9a9eac45105e6b50429f514c0c88d1c1) Replace the base image with paketobuildpacks image
  - [`93ffff642e7b`](https://github.com/openshift/velero/commit/93ffff642e7b55b4978eead734e9f206a1845ba5) issue 6734: spread backup pod evenly
  - [`ed66727aff1e`](https://github.com/openshift/velero/commit/ed66727aff1e74ebbfadcd3391bbb2bb369c0716) Add doc links for new features to release note
  - [`a9df15aa638b`](https://github.com/openshift/velero/commit/a9df15aa638bee5ed09dd562cbb415bcfebeb14c) fix issue 6647
  - [`a5ecddf19279`](https://github.com/openshift/velero/commit/a5ecddf192795f7ead83955d9a83ffbf89a0d2bb) Perf improvements for existing resource restore
  - [`634085582a64`](https://github.com/openshift/velero/commit/634085582a64381ea315b32ac3d7e86f38333e2c) issue #6807: Retry failed create when using generateName
  - [`98676df74ec8`](https://github.com/openshift/velero/commit/98676df74ec8e0a74ee3f6e0eca119418b967d77) Import auth provider plugins
  - [`7cd934ff6577`](https://github.com/openshift/velero/commit/7cd934ff6577a075fdff7b587244e24207b47fce) Add v1.12.1 changelog
  - [`e635571f31c7`](https://github.com/openshift/velero/commit/e635571f31c7a2c0cd6ed5064fff1dcdb0a16fc1) Make Windows build skip BlockMode code.
  - [`332318ced79d`](https://github.com/openshift/velero/commit/332318ced79d67ba231e29077d10d9a1e3184bed) udmrepo use region specified in BSL when s3URL is empty
  - [`81e9cc4ec265`](https://github.com/openshift/velero/commit/81e9cc4ec26504615882f372188920f82074fb2c) Change v1.12.1 changelog
  - [`8b511d04f7e8`](https://github.com/openshift/velero/commit/8b511d04f7e85ed113abcd4df607d71404e1d697) Dockerfile.ubi/travis local files
  - [`db6e9fe27621`](https://github.com/openshift/velero/commit/db6e9fe276210bffcce1566adcb753021bd28eb5) Add BZ + Publish automation to repo (#82)
  - [`b639f50eca6f`](https://github.com/openshift/velero/commit/b639f50eca6f5004e11cdeb5c73f6233522ee13b) remove dependabot config from fork
  - [`7eba8d0196e0`](https://github.com/openshift/velero/commit/7eba8d0196e0f8c5fbe1c74d3d738069f78c7927) Create Makefile.prow
  - [`a5f6e956b98f`](https://github.com/openshift/velero/commit/a5f6e956b98f11433dbf8a2ab5a8d2aef866cd39) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`ee182606288b`](https://github.com/openshift/velero/commit/ee182606288bd3c8ccc66db80dd83d1e602602df) build velero-helper binary for datamover pod
  - [`5643db73671b`](https://github.com/openshift/velero/commit/5643db73671b0a447d483024014365186743080a) restore: Use warning when Create IsAlreadyExist and Get error
  - [`d8df33d337db`](https://github.com/openshift/velero/commit/d8df33d337dbb139b6c3e02bccb86692ad53d9c0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`094ca43551de`](https://github.com/openshift/velero/commit/094ca43551decb3f6b39eb4ac9e2b91370d3031b) use ubi9-latest to build
  - [`fc6fec156a10`](https://github.com/openshift/velero/commit/fc6fec156a1060a59a1cc25ee3cb0d744780c514) OADP-4225: add tzdata to Dockerfile.ubi
  - [`36ca505b27e5`](https://github.com/openshift/velero/commit/36ca505b27e533c56660ae37df70fc9323672aac) fix: CI (#316)
  - [`76e9e3c1ee43`](https://github.com/openshift/velero/commit/76e9e3c1ee433259843543ee62679d0923937056) fix: ARM images (#332)
  - [`6187a849276e`](https://github.com/openshift/velero/commit/6187a849276ec535898303068c14b5c53f7920e9) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7a92b948e096`](https://github.com/openshift/velero/commit/7a92b948e096c77ac89b9c4fdb039dc082650088) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`e6e0fdf2947e`](https://github.com/openshift/velero/commit/e6e0fdf2947e47bc883650799073fbeebc2fd355) Downstream only: Rework of Makefile and incusion of lint
  - [`b19d7221c173`](https://github.com/openshift/velero/commit/b19d7221c1731d6f530a6c42a5da343fd969310f) Downstream only - fix lint error in downtream change (#343)
  - [`940c17f80f2d`](https://github.com/openshift/velero/commit/940c17f80f2dc3b4e02627646ac17b6151e6e6b9) run oadp-operator e2e test from the velero repo (#353)
  - [`1683ba0636e3`](https://github.com/openshift/velero/commit/1683ba0636e308d50e4db8734945dbd31873365e) DS Owners
  - [`96868531aaf9`](https://github.com/openshift/velero/commit/96868531aaf92379f3ed5c16114470fbf9c22c02) updated controller-gen version
  - [`399e525dbdd7`](https://github.com/openshift/velero/commit/399e525dbdd773954a9a91ae516ec37f6800f153) Include velero-restore-helper binary in velero image (#375)
  - [`7f0c21259e97`](https://github.com/openshift/velero/commit/7f0c21259e979edfa106bae47f9b908e67399e88) OADP-5952: downstream only, update error message disableFsBackup (#380)
  - [`f6ad198d39ef`](https://github.com/openshift/velero/commit/f6ad198d39ef8fe043f70c4fe73c77ab3aa8817a) Summary of Changes: (#381)
  - [`04a2e7dc7d34`](https://github.com/openshift/velero/commit/04a2e7dc7d3479a7bbabf0fea08046d362433388) Prep for Konflux (#385)
  - [`596b279c40fa`](https://github.com/openshift/velero/commit/596b279c40fa80468a3a38c14f444c7c68b3e21d) Red Hat Konflux update oadp-velero-oadp-1-5 (#386)
  - [`b5cf5de68517`](https://github.com/openshift/velero/commit/b5cf5de68517c0e0bd5b7b277cfb6d78dadeb4d5) Konflux: multiarch, tags, labels (#402)
  - [`509341fd46a2`](https://github.com/openshift/velero/commit/509341fd46a23a5e0cb81a7d41ccee2802948647) Red Hat Konflux update oadp-velero-oadp-1-5 (#411)
  - [`5caaeb562989`](https://github.com/openshift/velero/commit/5caaeb56298940e76ea2e9503fe251d65b44a235) chore(deps): update konflux references (#394)
  - [`cc88b16b5560`](https://github.com/openshift/velero/commit/cc88b16b5560321f8e7e0b330ebd0b4e0be70c6d) chore(deps): update konflux references (#413)
  - [`589160fcf5ca`](https://github.com/openshift/velero/commit/589160fcf5caeb39ad7e8a68f6fda4b72d602be5) add velero release to the velero container tags (#424)
  - [`34286465c608`](https://github.com/openshift/velero/commit/34286465c6082778ff77117d7923df7eb754021e) oadp-1.5: Update Konflux references (#430)
  - [`c33d9900a859`](https://github.com/openshift/velero/commit/c33d9900a859568a30c3c8846ce1c6c11fe14153) UPSTREAM: <drop>: Updating go modules
  - [`5c46ff76b8c8`](https://github.com/openshift/velero/commit/5c46ff76b8c8a40eeb151bf2bdae92575ea45afb) UPSTREAM: <drop>: update restic @ 80230f042 (branch oadp-1.5)
  - [`639372e040a8`](https://github.com/openshift/velero/commit/639372e040a843dfa3b4be3d3ee96d4a202684e9) Red Hat Konflux purge oadp-velero-oadp-1-5
  - [`bbc9cafb73aa`](https://github.com/openshift/velero/commit/bbc9cafb73aa4bd4610b7ce2b8fa0d650fbc02c5) Merge pull request #444 from openshift/konflux-purge-oadp-velero-oadp-1-5
  - [`f2ff1fb0848b`](https://github.com/openshift/velero/commit/f2ff1fb0848b68a0e09471301d965df87addfd3c) oadp-1.5: Prepare for ART Konflux builds
  - [`bb16c8444fc0`](https://github.com/openshift/velero/commit/bb16c8444fc08548bd6d09a7d7fde519eb969e3b) Merge pull request #449 from rayfordj/konflux/1.5/art
  - [`06673d9eae19`](https://github.com/openshift/velero/commit/06673d9eae191bf4b2f6de21ae2cda1659b0323a) Konflux: ART: Add LABEL(s)
  - [`fbab83cfc995`](https://github.com/openshift/velero/commit/fbab83cfc9956b7b6c30a6e3fa5c4557e8341602) Merge pull request #455 from rayfordj/konflux/1-5/add-labels
  - [`64a8085193ac`](https://github.com/openshift/velero/commit/64a8085193ac3f447c4d7b6247009852ecda057e) Fix DBR stuck when CSI snapshot no longer exists in cloud provider (#9581)
  - [`f4703227e216`](https://github.com/openshift/velero/commit/f4703227e216ac32df677a6b45d3644bd5f35fe0) Merge pull request #482 from shubham-pampattiwar/cherry-pick-fix-dbr-stuck-oadp-1.5
  - [`f46e9e920c91`](https://github.com/openshift/velero/commit/f46e9e920c91296bc0b60e2567474de7ec9e8bff) Fix CVEs: bump Go to 1.25.8 and update x/crypto, x/net
  - [`1b8c9c4464d0`](https://github.com/openshift/velero/commit/1b8c9c4464d0952450411e6ff9039619e8bf8083) Merge pull request #486 from kaovilai/fix-cves-oadp-1.5
  - [`efadfcda8aeb`](https://github.com/openshift/velero/commit/efadfcda8aeb1dc3fe65abaed1c974546464c9f8) UPSTREAM: <drop>: Drop coverprofile, update golangci-lint to v2.5.0, fix envtest
  - [`4a64bb965df6`](https://github.com/openshift/velero/commit/4a64bb965df62a689904e84ea9f966286c5a0321) UPSTREAM: <drop>: Migrate golangci config to v2, auto-fix lint issues
  - [`bfdc0798a128`](https://github.com/openshift/velero/commit/bfdc0798a1287d887dac596da4735edc381f4863) UPSTREAM: <drop>: Fix non-constant format string in Logf, exclude restic from goimports
  - [`fcae58f310c7`](https://github.com/openshift/velero/commit/fcae58f310c70c994879f8a5bf612a8be4a0872d) Merge pull request #501 from kaovilai/drop-coverprofile-update-lint-envtest-oadp-1.5
  - [`20fd5d5e6fc7`](https://github.com/openshift/velero/commit/20fd5d5e6fc775c6a6b69b8212df80c76229b6ae) refactor: Optimize VSC handle readiness polling for VSS backups
  - [`6f601f62e897`](https://github.com/openshift/velero/commit/6f601f62e8973974437eb7e398924debc426bd0b) feat: Implement early frequent polling for CSI snapshots
  - [`a55bc1d7baec`](https://github.com/openshift/velero/commit/a55bc1d7baec5d58e2f5a543ef3e7cf32448e6aa) updated for 1.5 imports
  - [`e8ffd8d87b42`](https://github.com/openshift/velero/commit/e8ffd8d87b428fdef1f28ab10146c3fdeca6759a) Merge pull request #499 from sseago/vss-1.5
  - [`ce5749d1d0b6`](https://github.com/openshift/velero/commit/ce5749d1d0b6d992593cdbb3d35bbe6f42b682cd) Fix CSI snapshot rate limiter context deadline errors
  - [`87a03c3d2c32`](https://github.com/openshift/velero/commit/87a03c3d2c321d55893c08afdb8b1925dd9c81f3) Merge pull request #510 from openshift-cherrypick-robot/cherry-pick-509-to-oadp-1.5
  - [`fb616606db26`](https://github.com/openshift/velero/commit/fb616606db260ad97731eeb64f7dcb65144f6ebc) cve's for oadp-1.5.8
  - [`a1e36dc7c69e`](https://github.com/openshift/velero/commit/a1e36dc7c69ee73a57794a122348b6fdc546a49f) Merge pull request #513 from weshayutin/oadp158cve
  - [`d64d4912dd10`](https://github.com/openshift/velero/commit/d64d4912dd10f60bab184c0ea25b0c8a68a0c030) OADP-8125: CVE-2026-39821
  - [`2e869274a6bf`](https://github.com/openshift/velero/commit/2e869274a6bff5fa1fac374049c459b5cbd2b6d6) Update restic submodule to fix CVE-2026-33186
  - [`32d5b30ce83e`](https://github.com/openshift/velero/commit/32d5b30ce83e313f1b5fb4f6e029cc963f69c44f) Merge pull request #515 from weshayutin/update-retic-submod
  - [`dd06e0f56019`](https://github.com/openshift/velero/commit/dd06e0f560193d9cbe44301e57ca7f262e896d91) Merge pull request #514 from weshayutin/CVE-2026-39821
  - [`cae369e850c8`](https://github.com/openshift/velero/commit/cae369e850c8a93f88330086ba38b1050cbf5665) UPSTREAM: <drop>: Updating go modules
  - [`6e809b8d9ee7`](https://github.com/openshift/velero/commit/6e809b8d9ee79bf8d3a715d09d4b29ea301a8921) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`e9c89e4985d0`](https://github.com/openshift/velero/commit/e9c89e4985d0c43fc60ec6e212de53aa7ab138b2) Merge pull request #476 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`15d0a5b1bf9e`](https://github.com/openshift/velero/commit/15d0a5b1bf9eb45e419c6616ed5fc46901df4c61) Add joeavaikath to OWNERS
  - [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e753c7f7bab0aa0433ce9e3b5469f) Merge pull request #532 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `db545c8e2387` → `c9cfd6421c45`
  - [`a8ce0fe3a458`](https://github.com/openshift/velero/commit/a8ce0fe3a458378eb71c18e76552b805c142b901) Add BSL status check for backup/restore operations.
  - [`8aeb8a2e70ab`](https://github.com/openshift/velero/commit/8aeb8a2e70ab620c2efc3af73dd402bd24a13d8e) Merge pull request #9010 from blackpiglet/7785_1.16
  - [`3415f39a7690`](https://github.com/openshift/velero/commit/3415f39a76907b28373f30600645bceca1b1e728) Bump golang to v1.23.10 to fix CVEs for 1.16.2 release (#9058)
  - [`6709a8a24b69`](https://github.com/openshift/velero/commit/6709a8a24b69d36f92b098d0c8536a301453197e) Allow for proper tracking of multiple hooks per container
  - [`1017d7aa6ab5`](https://github.com/openshift/velero/commit/1017d7aa6ab5d5b34b8ff7989a18ed09386a2576) Merge pull request #9060 from sseago/multiple-hook-tracking-1.16
  - [`043005c7a489`](https://github.com/openshift/velero/commit/043005c7a489333ec73eac8f19280ef292a5811c) Mounted cloud credentials should not be world-readable (#8919) (#9094)
  - [`fd9f3fe79f3f`](https://github.com/openshift/velero/commit/fd9f3fe79f3f05f0f32bd0da5567f4bbc59fd52e) issue 9077: don't block backup deletion on list VS error (#9101)
  - [`8f51c1c08c6f`](https://github.com/openshift/velero/commit/8f51c1c08c6fb457b196c8fee7658cec2f9bb86c) Fix missing defaultVolumesToFsBackup flag output in Velero describe backup cmd (#9056)
  - [`78fd58fb43f9`](https://github.com/openshift/velero/commit/78fd58fb43f9f34aea8bc4fcb7d12fde38ccfcef) Update Backup describe string for DefaultVolumesToFSBackup flag (#9105)
  - [`8adfd8d0b105`](https://github.com/openshift/velero/commit/8adfd8d0b105c7b07f377876e638af7b4c348dc7) Merge pull request #9103 from shubham-pampattiwar/fix-backup-desc-cp
  - [`0fc7e2f98a4d`](https://github.com/openshift/velero/commit/0fc7e2f98a4d0bd14eefe0b9ef5bea72ced14c71) Add imagePullSecrets inheritance for VGDP pod and maintenance job. (#9102)
  - [`189a5b283644`](https://github.com/openshift/velero/commit/189a5b283644c06a01bd997206b5ea1d8d2c40cb) Bump Golang, Ubuntu, and golang.org/x/oauth2 to fix CVEs. (#9104)
  - [`cc2dc02cbc75`](https://github.com/openshift/velero/commit/cc2dc02cbc757a51f00177ae66f018e449ed6b88) 1.16.2 changelog
  - [`5ae1caef9d0a`](https://github.com/openshift/velero/commit/5ae1caef9d0a9532e6f953b2d856b0768895b6ac) Merge pull request #9107 from Lyndon-Li/release-1.16
  - [`befd9d4b5188`](https://github.com/openshift/velero/commit/befd9d4b518845dd5cff0f474a0a43aaef3c1b06) Bump the Velero and plugin image versions for the upgrade and migration tests.
  - [`a60808256d36`](https://github.com/openshift/velero/commit/a60808256d36a77a42e1ebc160ee8117477a83fa) Merge pull request #9108 from blackpiglet/bump_e2e_upgrade_versions
  - [`7cbc3312c8ba`](https://github.com/openshift/velero/commit/7cbc3312c8ba36a53e57193a88137f6ee3b5c185) merge upstream/v1.16.2 into fix-oadp-1.5
  - [`b694f77f13ea`](https://github.com/openshift/velero/commit/b694f77f13eae8c3f2f5bbd7a5521b60d5b5db56) skip subresource in resource discovery (#6688)
  - [`ed84f9b10d2a`](https://github.com/openshift/velero/commit/ed84f9b10d2ad36c538df5a8ad3b62320f62d1f3) fix issue 6753
  - [`0aa3848b1d72`](https://github.com/openshift/velero/commit/0aa3848b1d721f12a5840f862b6b6683c268325d) Update restore controller logic for restore deletion (#6761)
  - [`3e19813d9481`](https://github.com/openshift/velero/commit/3e19813d9481af6f21a1b3d067346966e4d38aa8) Fix #6752: add namespace exclude check.
  - [`0ca5308ab9d9`](https://github.com/openshift/velero/commit/0ca5308ab9d92d677d474a152d6601e1034ab2d7) add csi snapshot data movement doc
  - [`4db9a6156c87`](https://github.com/openshift/velero/commit/4db9a6156c87c171738765c6e9d50f7853e62825) Modify changelogs for v1.12
  - [`467891307b62`](https://github.com/openshift/velero/commit/467891307b62fc513eeb956ede585cb04d03c36b) issue 6786:always delete VSC regardless of the deletion policy
  - [`7d7329fce3db`](https://github.com/openshift/velero/commit/7d7329fce3db77aeacaad3bc5e7ab5108578efc0) issue: move plugin depdending podvolume functions to util pkg
  - [`9295ba0eac5a`](https://github.com/openshift/velero/commit/9295ba0eac5adfe7c0da5beb31995f4cd1d53c62) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`f9f69a140a61`](https://github.com/openshift/velero/commit/f9f69a140a61430d6df923ca83d25c250cb85202) changelog
  - [`98b1bebf6edd`](https://github.com/openshift/velero/commit/98b1bebf6edd8c3e330f164f4ec71cd995a22bbf) Add support for block volumes (#6680) (#6897)
  - [`17bba59a9a9e`](https://github.com/openshift/velero/commit/17bba59a9a9eac45105e6b50429f514c0c88d1c1) Replace the base image with paketobuildpacks image
  - [`93ffff642e7b`](https://github.com/openshift/velero/commit/93ffff642e7b55b4978eead734e9f206a1845ba5) issue 6734: spread backup pod evenly
  - [`ed66727aff1e`](https://github.com/openshift/velero/commit/ed66727aff1e74ebbfadcd3391bbb2bb369c0716) Add doc links for new features to release note
  - [`a9df15aa638b`](https://github.com/openshift/velero/commit/a9df15aa638bee5ed09dd562cbb415bcfebeb14c) fix issue 6647
  - [`a5ecddf19279`](https://github.com/openshift/velero/commit/a5ecddf192795f7ead83955d9a83ffbf89a0d2bb) Perf improvements for existing resource restore
  - [`634085582a64`](https://github.com/openshift/velero/commit/634085582a64381ea315b32ac3d7e86f38333e2c) issue #6807: Retry failed create when using generateName
  - [`98676df74ec8`](https://github.com/openshift/velero/commit/98676df74ec8e0a74ee3f6e0eca119418b967d77) Import auth provider plugins
  - [`7cd934ff6577`](https://github.com/openshift/velero/commit/7cd934ff6577a075fdff7b587244e24207b47fce) Add v1.12.1 changelog
  - [`e635571f31c7`](https://github.com/openshift/velero/commit/e635571f31c7a2c0cd6ed5064fff1dcdb0a16fc1) Make Windows build skip BlockMode code.
  - [`332318ced79d`](https://github.com/openshift/velero/commit/332318ced79d67ba231e29077d10d9a1e3184bed) udmrepo use region specified in BSL when s3URL is empty
  - [`81e9cc4ec265`](https://github.com/openshift/velero/commit/81e9cc4ec26504615882f372188920f82074fb2c) Change v1.12.1 changelog
  - [`8b511d04f7e8`](https://github.com/openshift/velero/commit/8b511d04f7e85ed113abcd4df607d71404e1d697) Dockerfile.ubi/travis local files
  - [`db6e9fe27621`](https://github.com/openshift/velero/commit/db6e9fe276210bffcce1566adcb753021bd28eb5) Add BZ + Publish automation to repo (#82)
  - [`b639f50eca6f`](https://github.com/openshift/velero/commit/b639f50eca6f5004e11cdeb5c73f6233522ee13b) remove dependabot config from fork
  - [`7eba8d0196e0`](https://github.com/openshift/velero/commit/7eba8d0196e0f8c5fbe1c74d3d738069f78c7927) Create Makefile.prow
  - [`a5f6e956b98f`](https://github.com/openshift/velero/commit/a5f6e956b98f11433dbf8a2ab5a8d2aef866cd39) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`ee182606288b`](https://github.com/openshift/velero/commit/ee182606288bd3c8ccc66db80dd83d1e602602df) build velero-helper binary for datamover pod
  - [`5643db73671b`](https://github.com/openshift/velero/commit/5643db73671b0a447d483024014365186743080a) restore: Use warning when Create IsAlreadyExist and Get error
  - [`d8df33d337db`](https://github.com/openshift/velero/commit/d8df33d337dbb139b6c3e02bccb86692ad53d9c0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`094ca43551de`](https://github.com/openshift/velero/commit/094ca43551decb3f6b39eb4ac9e2b91370d3031b) use ubi9-latest to build
  - [`fc6fec156a10`](https://github.com/openshift/velero/commit/fc6fec156a1060a59a1cc25ee3cb0d744780c514) OADP-4225: add tzdata to Dockerfile.ubi
  - [`36ca505b27e5`](https://github.com/openshift/velero/commit/36ca505b27e533c56660ae37df70fc9323672aac) fix: CI (#316)
  - [`76e9e3c1ee43`](https://github.com/openshift/velero/commit/76e9e3c1ee433259843543ee62679d0923937056) fix: ARM images (#332)
  - [`6187a849276e`](https://github.com/openshift/velero/commit/6187a849276ec535898303068c14b5c53f7920e9) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7a92b948e096`](https://github.com/openshift/velero/commit/7a92b948e096c77ac89b9c4fdb039dc082650088) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`e6e0fdf2947e`](https://github.com/openshift/velero/commit/e6e0fdf2947e47bc883650799073fbeebc2fd355) Downstream only: Rework of Makefile and incusion of lint
  - [`b19d7221c173`](https://github.com/openshift/velero/commit/b19d7221c1731d6f530a6c42a5da343fd969310f) Downstream only - fix lint error in downtream change (#343)
  - [`940c17f80f2d`](https://github.com/openshift/velero/commit/940c17f80f2dc3b4e02627646ac17b6151e6e6b9) run oadp-operator e2e test from the velero repo (#353)
  - [`1683ba0636e3`](https://github.com/openshift/velero/commit/1683ba0636e308d50e4db8734945dbd31873365e) DS Owners
  - [`96868531aaf9`](https://github.com/openshift/velero/commit/96868531aaf92379f3ed5c16114470fbf9c22c02) updated controller-gen version
  - [`399e525dbdd7`](https://github.com/openshift/velero/commit/399e525dbdd773954a9a91ae516ec37f6800f153) Include velero-restore-helper binary in velero image (#375)
  - [`7f0c21259e97`](https://github.com/openshift/velero/commit/7f0c21259e979edfa106bae47f9b908e67399e88) OADP-5952: downstream only, update error message disableFsBackup (#380)
  - [`f6ad198d39ef`](https://github.com/openshift/velero/commit/f6ad198d39ef8fe043f70c4fe73c77ab3aa8817a) Summary of Changes: (#381)
  - [`04a2e7dc7d34`](https://github.com/openshift/velero/commit/04a2e7dc7d3479a7bbabf0fea08046d362433388) Prep for Konflux (#385)
  - [`596b279c40fa`](https://github.com/openshift/velero/commit/596b279c40fa80468a3a38c14f444c7c68b3e21d) Red Hat Konflux update oadp-velero-oadp-1-5 (#386)
  - [`b5cf5de68517`](https://github.com/openshift/velero/commit/b5cf5de68517c0e0bd5b7b277cfb6d78dadeb4d5) Konflux: multiarch, tags, labels (#402)
  - [`509341fd46a2`](https://github.com/openshift/velero/commit/509341fd46a23a5e0cb81a7d41ccee2802948647) Red Hat Konflux update oadp-velero-oadp-1-5 (#411)
  - [`5caaeb562989`](https://github.com/openshift/velero/commit/5caaeb56298940e76ea2e9503fe251d65b44a235) chore(deps): update konflux references (#394)
  - [`cc88b16b5560`](https://github.com/openshift/velero/commit/cc88b16b5560321f8e7e0b330ebd0b4e0be70c6d) chore(deps): update konflux references (#413)
  - [`589160fcf5ca`](https://github.com/openshift/velero/commit/589160fcf5caeb39ad7e8a68f6fda4b72d602be5) add velero release to the velero container tags (#424)
  - [`34286465c608`](https://github.com/openshift/velero/commit/34286465c6082778ff77117d7923df7eb754021e) oadp-1.5: Update Konflux references (#430)
  - [`c33d9900a859`](https://github.com/openshift/velero/commit/c33d9900a859568a30c3c8846ce1c6c11fe14153) UPSTREAM: <drop>: Updating go modules
  - [`5c46ff76b8c8`](https://github.com/openshift/velero/commit/5c46ff76b8c8a40eeb151bf2bdae92575ea45afb) UPSTREAM: <drop>: update restic @ 80230f042 (branch oadp-1.5)
  - [`639372e040a8`](https://github.com/openshift/velero/commit/639372e040a843dfa3b4be3d3ee96d4a202684e9) Red Hat Konflux purge oadp-velero-oadp-1-5
  - [`bbc9cafb73aa`](https://github.com/openshift/velero/commit/bbc9cafb73aa4bd4610b7ce2b8fa0d650fbc02c5) Merge pull request #444 from openshift/konflux-purge-oadp-velero-oadp-1-5
  - [`f2ff1fb0848b`](https://github.com/openshift/velero/commit/f2ff1fb0848b68a0e09471301d965df87addfd3c) oadp-1.5: Prepare for ART Konflux builds
  - [`bb16c8444fc0`](https://github.com/openshift/velero/commit/bb16c8444fc08548bd6d09a7d7fde519eb969e3b) Merge pull request #449 from rayfordj/konflux/1.5/art
  - [`06673d9eae19`](https://github.com/openshift/velero/commit/06673d9eae191bf4b2f6de21ae2cda1659b0323a) Konflux: ART: Add LABEL(s)
  - [`fbab83cfc995`](https://github.com/openshift/velero/commit/fbab83cfc9956b7b6c30a6e3fa5c4557e8341602) Merge pull request #455 from rayfordj/konflux/1-5/add-labels
  - [`64a8085193ac`](https://github.com/openshift/velero/commit/64a8085193ac3f447c4d7b6247009852ecda057e) Fix DBR stuck when CSI snapshot no longer exists in cloud provider (#9581)
  - [`f4703227e216`](https://github.com/openshift/velero/commit/f4703227e216ac32df677a6b45d3644bd5f35fe0) Merge pull request #482 from shubham-pampattiwar/cherry-pick-fix-dbr-stuck-oadp-1.5
  - [`f46e9e920c91`](https://github.com/openshift/velero/commit/f46e9e920c91296bc0b60e2567474de7ec9e8bff) Fix CVEs: bump Go to 1.25.8 and update x/crypto, x/net
  - [`1b8c9c4464d0`](https://github.com/openshift/velero/commit/1b8c9c4464d0952450411e6ff9039619e8bf8083) Merge pull request #486 from kaovilai/fix-cves-oadp-1.5
  - [`efadfcda8aeb`](https://github.com/openshift/velero/commit/efadfcda8aeb1dc3fe65abaed1c974546464c9f8) UPSTREAM: <drop>: Drop coverprofile, update golangci-lint to v2.5.0, fix envtest
  - [`4a64bb965df6`](https://github.com/openshift/velero/commit/4a64bb965df62a689904e84ea9f966286c5a0321) UPSTREAM: <drop>: Migrate golangci config to v2, auto-fix lint issues
  - [`bfdc0798a128`](https://github.com/openshift/velero/commit/bfdc0798a1287d887dac596da4735edc381f4863) UPSTREAM: <drop>: Fix non-constant format string in Logf, exclude restic from goimports
  - [`fcae58f310c7`](https://github.com/openshift/velero/commit/fcae58f310c70c994879f8a5bf612a8be4a0872d) Merge pull request #501 from kaovilai/drop-coverprofile-update-lint-envtest-oadp-1.5
  - [`20fd5d5e6fc7`](https://github.com/openshift/velero/commit/20fd5d5e6fc775c6a6b69b8212df80c76229b6ae) refactor: Optimize VSC handle readiness polling for VSS backups
  - [`6f601f62e897`](https://github.com/openshift/velero/commit/6f601f62e8973974437eb7e398924debc426bd0b) feat: Implement early frequent polling for CSI snapshots
  - [`a55bc1d7baec`](https://github.com/openshift/velero/commit/a55bc1d7baec5d58e2f5a543ef3e7cf32448e6aa) updated for 1.5 imports
  - [`e8ffd8d87b42`](https://github.com/openshift/velero/commit/e8ffd8d87b428fdef1f28ab10146c3fdeca6759a) Merge pull request #499 from sseago/vss-1.5
  - [`ce5749d1d0b6`](https://github.com/openshift/velero/commit/ce5749d1d0b6d992593cdbb3d35bbe6f42b682cd) Fix CSI snapshot rate limiter context deadline errors
  - [`87a03c3d2c32`](https://github.com/openshift/velero/commit/87a03c3d2c321d55893c08afdb8b1925dd9c81f3) Merge pull request #510 from openshift-cherrypick-robot/cherry-pick-509-to-oadp-1.5
  - [`fb616606db26`](https://github.com/openshift/velero/commit/fb616606db260ad97731eeb64f7dcb65144f6ebc) cve's for oadp-1.5.8
  - [`a1e36dc7c69e`](https://github.com/openshift/velero/commit/a1e36dc7c69ee73a57794a122348b6fdc546a49f) Merge pull request #513 from weshayutin/oadp158cve
  - [`d64d4912dd10`](https://github.com/openshift/velero/commit/d64d4912dd10f60bab184c0ea25b0c8a68a0c030) OADP-8125: CVE-2026-39821
  - [`2e869274a6bf`](https://github.com/openshift/velero/commit/2e869274a6bff5fa1fac374049c459b5cbd2b6d6) Update restic submodule to fix CVE-2026-33186
  - [`32d5b30ce83e`](https://github.com/openshift/velero/commit/32d5b30ce83e313f1b5fb4f6e029cc963f69c44f) Merge pull request #515 from weshayutin/update-retic-submod
  - [`dd06e0f56019`](https://github.com/openshift/velero/commit/dd06e0f560193d9cbe44301e57ca7f262e896d91) Merge pull request #514 from weshayutin/CVE-2026-39821
  - [`cae369e850c8`](https://github.com/openshift/velero/commit/cae369e850c8a93f88330086ba38b1050cbf5665) UPSTREAM: <drop>: Updating go modules
  - [`6e809b8d9ee7`](https://github.com/openshift/velero/commit/6e809b8d9ee79bf8d3a715d09d4b29ea301a8921) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`e9c89e4985d0`](https://github.com/openshift/velero/commit/e9c89e4985d0c43fc60ec6e212de53aa7ab138b2) Merge pull request #476 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`15d0a5b1bf9e`](https://github.com/openshift/velero/commit/15d0a5b1bf9eb45e419c6616ed5fc46901df4c61) Add joeavaikath to OWNERS
  - [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e753c7f7bab0aa0433ce9e3b5469f) Merge pull request #532 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5) | [#355](https://github.com/migtools/oadp-non-admin/pull/355) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.5) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-07-22](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/2 | — | [2026-07-22](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `d5a424bd6488` → `641634153bc3`
  - [`2c10bb87dc47`](https://github.com/openshift/oadp-operator/commit/2c10bb87dc474e763539e86201bbdcbfe0a728ac) [oadp-1.5] OADP-6500: allow nonadmin.enabled.false (#1912)
  - [`7c035f49f104`](https://github.com/openshift/oadp-operator/commit/7c035f49f10420d258d6439350e389a9137f33c9) Use proper ConfigMap for the repository maintenance job (#1917)
  - [`98bf4f93a16f`](https://github.com/openshift/oadp-operator/commit/98bf4f93a16f101d430e8cb31c474933a7b2c439) Fix DPT Azure Authentication with Velero BSL Secret Format (#1920)
  - [`ef852c8f7a35`](https://github.com/openshift/oadp-operator/commit/ef852c8f7a355441c7f53355c0a77b4a50a60f19) [oadp-1.5] OADP-6235: Add CaCert support for DPT (#1919)
  - [`85bba0ab8855`](https://github.com/openshift/oadp-operator/commit/85bba0ab8855d3d660adebd69ad6c3b572127272) OADP-3307: Add Azure and GCP CloudStorage API provider implementations (#1918)
  - [`08a2db80133a`](https://github.com/openshift/oadp-operator/commit/08a2db80133a1ea7a72e0356fd8e4dbf3de26976) Add deprecation warning for PodAnnotations field (OADP-6454) (#1923)
  - [`9fb4c91f5e3b`](https://github.com/openshift/oadp-operator/commit/9fb4c91f5e3b34b5938a4c9aa6a2f8f85eb6a5ed) OADP-1.5: Makefile: ensure the various versions are very visible (#1929)
  - [`de85c5f807f9`](https://github.com/openshift/oadp-operator/commit/de85c5f807f97a86c632e09f119f42d34ec91294) Update CSV for 1.5.1 (#1935)
  - [`7eaf65fe5f01`](https://github.com/openshift/oadp-operator/commit/7eaf65fe5f016e49d26aa7d3bb45c97dcdeb033c) Red Hat Konflux purge oadp-bundle-oadp-1-5 (#1938)
  - [`1533b1491395`](https://github.com/openshift/oadp-operator/commit/1533b1491395ae14c96e448de8efb0138e9fe8d0) Red Hat Konflux purge oadp-operator-oadp-1-5 (#1939)
  - [`7df77b0fd5bd`](https://github.com/openshift/oadp-operator/commit/7df77b0fd5bd17ccc2f4d6628afca01e1c351fdc) oadp-1.5: Prepare for ART Konflux builds (#1940)
  - [`6195bd0b6c6d`](https://github.com/openshift/oadp-operator/commit/6195bd0b6c6de078f0b50b333ef9284edfe9393a) OADP-641: Add AWS_CA_BUNDLE support for custom CA certificates in BackupStorageLocations (#1943)
  - [`1d0b40b2ed49`](https://github.com/openshift/oadp-operator/commit/1d0b40b2ed49bae0dd34d3bf0d9c66505cf6d983) oadp-1.5: Update konflux.Dockerfile FROM (#1944)
  - [`e215e7e1c610`](https://github.com/openshift/oadp-operator/commit/e215e7e1c6101152c253711a260df71805f09d6f) [oadp-1.5] OADP-6652: Fix unnecessary secret updates and logging in STS flow (#1945)
  - [`ae03c8d64976`](https://github.com/openshift/oadp-operator/commit/ae03c8d649765f565c01b3e92ffe5c90aaabda42) [oadp-1.5] OADP-6653: CloudStorage exponential backoff by removing RequeueAfter (#1951)
  - [`003ce1977fb5`](https://github.com/openshift/oadp-operator/commit/003ce1977fb59733b11b04d5864441eee5f5a941) [oadp-1.5] OADP-6669: Use CloudStorage creationSecret and config as fallback for BSL (#1954)
  - [`f95bdd55eb4f`](https://github.com/openshift/oadp-operator/commit/f95bdd55eb4fd49652e538e2e046aa7838c8f5ee) IndexError: list index out of range (#1958)
  - [`7b9ba340fc1d`](https://github.com/openshift/oadp-operator/commit/7b9ba340fc1d5a8a6c70817fab885d1279fbfa8a) Konflux: Add art.yaml and image-references (#1955)
  - [`38ddb55068b1`](https://github.com/openshift/oadp-operator/commit/38ddb55068b1dc9aad14c13c5c697b730ca6876d) Konflux: 1.5: ART updates (#1962)
  - [`7f0ad66cd0ba`](https://github.com/openshift/oadp-operator/commit/7f0ad66cd0ba9f01cb47cccab1f5ee97be99d100) Bump 1.5.1 -> 1.5.2 (#1964)
  - [`dcead30c4543`](https://github.com/openshift/oadp-operator/commit/dcead30c4543f4fb63f0c27ae361ddc44600f6cf) oadp-1.5: OADP-6765: feat(bsl): concatenate all CA certificates from BSLs and include system defaults (#1969)
  - [`8a66aba00d09`](https://github.com/openshift/oadp-operator/commit/8a66aba00d09bd2f270a34fb81c1562bb26ca0e4) Add: operators.openshift.io/must-gather-image (#1965)
  - [`c1f59ebf9f4b`](https://github.com/openshift/oadp-operator/commit/c1f59ebf9f4b9236d7adeba46ce87cba1af614fa) Konflux: ART: Update currentCSV value (#1979)
  - [`b4b41ada473d`](https://github.com/openshift/oadp-operator/commit/b4b41ada473dc312ed56ee2d54a7c4fe291dec01) Konflux: ART: Add LABEL(s) (#1983)
  - [`a552796df527`](https://github.com/openshift/oadp-operator/commit/a552796df5276af86704543c736666dd9059af68) UPSTREAM: <drop>: Updating go modules (#1987)
  - [`cf4e9a5b880c`](https://github.com/openshift/oadp-operator/commit/cf4e9a5b880ccdf8567dda31e949c075df54ac11) UPSTREAM: <carry>: Disable Mongo tests (#2011)
  - [`d10639fd3bbb`](https://github.com/openshift/oadp-operator/commit/d10639fd3bbbb786c84f4ed301a74d4ce63cd1f8) e2e: mongo is back to play (#2014)
  - [`6ad97532f3c7`](https://github.com/openshift/oadp-operator/commit/6ad97532f3c764f181a29a61eab2dbcc7fd48d95) UPSTREAM: <drop>: Updating go modules (#2008)
  - [`4158e96c0569`](https://github.com/openshift/oadp-operator/commit/4158e96c056993cd3d8a4d997532b10f6e2bad57) Bump version from 1.5.3 to 1.5.4 (#2020)
  - [`0b75017e3e94`](https://github.com/openshift/oadp-operator/commit/0b75017e3e94b17a1dbb048f063a889825ff83f3) Fix S3 bucket region unit tests by adding mocking support (#2052) (#2071)
  - [`26be5d47f737`](https://github.com/openshift/oadp-operator/commit/26be5d47f7375ca8f64c29b627010a83426dd98d) golang lint ci v2 oadp 1.5 (#2070)
  - [`e185d8eea674`](https://github.com/openshift/oadp-operator/commit/e185d8eea67480d954a3ce414c4a3332c77ba950) Fix IBU delay on SNO by waiting for CRDs and disabling leader election (#2085)
  - [`4a891fa6b413`](https://github.com/openshift/oadp-operator/commit/4a891fa6b4137abd601f09f6f01ad36d04cb28c8) oadp-1.5.5 is the current 1.5 version (#2102)
  - [`5520b16ab3fc`](https://github.com/openshift/oadp-operator/commit/5520b16ab3fc9f75280c729125ff39b2a97b8ba8) Replace operator-sdk run bundle with catalog-based OLM deployment (#2106)
  - [`745e1b4bb8b9`](https://github.com/openshift/oadp-operator/commit/745e1b4bb8b95d4b26e15f39d66621e581114c5d) fix(controller): prevent NodeAgent restarts from ESO metadata updates
  - [`20528f2e079c`](https://github.com/openshift/oadp-operator/commit/20528f2e079c3472366d886f36b8159684279f5f) Merge pull request #2113 from openshift-cherrypick-robot/cherry-pick-1999-to-oadp-1.5
  - [`0418f9191f93`](https://github.com/openshift/oadp-operator/commit/0418f9191f937d7ee5a65f86e31c302918a2c9e6) OADP-7565,OADP-7570,OADP-7573: Bump Go toolchain to 1.25.8 and fix x/* CVEs
  - [`895deb96c347`](https://github.com/openshift/oadp-operator/commit/895deb96c34748425ce3148ed65d16584476819b) fix(e2e): ignore
  - [`a4c7de906528`](https://github.com/openshift/oadp-operator/commit/a4c7de906528b222a4727e05502ac3a4650e152b) Full flake text
  - [`bdb3608aa0bb`](https://github.com/openshift/oadp-operator/commit/bdb3608aa0bb943312caf1b4085a0f45f779ba0b) Merge pull request #2128 from Joeavaikath/hcp-skip-flake
  - [`d14775990520`](https://github.com/openshift/oadp-operator/commit/d14775990520295673d3c281d18379f4ecc50153) update oadp builds to oadp-1.5.6 (#2124)
  - [`d72d66344315`](https://github.com/openshift/oadp-operator/commit/d72d66344315282d590108ccf1bd8d764d013fec) Merge pull request #2121 from kaovilai/cve-fix-oadp-1.5
  - [`f7ca7902ccd6`](https://github.com/openshift/oadp-operator/commit/f7ca7902ccd6e4b884a7b81325803f4740400f6b) OADP-7882: add dpa config to disable early csi polling interval
  - [`b113603a86d5`](https://github.com/openshift/oadp-operator/commit/b113603a86d5a3f9f806d5c69198d6ac8a8a45ff) Merge pull request #2186 from openshift-cherrypick-robot/cherry-pick-2181-to-oadp-1.5
  - [`86016a4d2d1b`](https://github.com/openshift/oadp-operator/commit/86016a4d2d1b09b2edcedea5fc0f268dde5be1a4) update oadp builds to oadp-1.5.7
  - [`bf63156fc966`](https://github.com/openshift/oadp-operator/commit/bf63156fc966d01efc71adac183e2402ae144072) Merge pull request #2201 from weshayutin/wesoadp157
  - [`ec209d69e4f0`](https://github.com/openshift/oadp-operator/commit/ec209d69e4f0a58279ba0e5ebc43db4df47f5abe) OADP-7017: fix DPA error when podConfig has no nodeSelector with loadAffinity (#2164)
  - [`fbd48a3d9270`](https://github.com/openshift/oadp-operator/commit/fbd48a3d927061ec788918ed474e37b7efbb4abf) disable early frequent polling by default
  - [`af1022d8214c`](https://github.com/openshift/oadp-operator/commit/af1022d8214c8db2dc85d371a41089ceab9227ba) disable early frequent polling by default
  - [`74dc6405ede5`](https://github.com/openshift/oadp-operator/commit/74dc6405ede5d351e7fd556d628fcd7fb25e10c1) Merge pull request #2220 from openshift-cherrypick-robot/cherry-pick-2213-to-oadp-1.5
  - [`f1543b44c69c`](https://github.com/openshift/oadp-operator/commit/f1543b44c69cfd6ec6a56c8c0e434e8cd0d7a349) Merge pull request #2223 from openshift-cherrypick-robot/cherry-pick-2219-to-oadp-1.5
  - [`65f7b6741f3b`](https://github.com/openshift/oadp-operator/commit/65f7b6741f3ba271c4475b44defa775b6a801f72) Update hypershift image ref
  - [`583af1785e61`](https://github.com/openshift/oadp-operator/commit/583af1785e61d1e983af80cba73103847158f7a2) 1.5
  - [`f9b1144e24c4`](https://github.com/openshift/oadp-operator/commit/f9b1144e24c4707577cdf112f9ee72744d243ccb) Update references in all places
  - [`1c106642ae3b`](https://github.com/openshift/oadp-operator/commit/1c106642ae3be0de976efcf5acfceb49a86e90bb) Merge pull request #2237 from Joeavaikath/update-hypershift-ref
  - [`0a9a9e314e9e`](https://github.com/openshift/oadp-operator/commit/0a9a9e314e9e354217127a5d6dcae981b4984cb8) Add ConsoleCLIDownload for oadp-cli (#1997)
  - [`0a54ec8623b4`](https://github.com/openshift/oadp-operator/commit/0a54ec8623b45645f273121fc03490877707fa02) OADP-7868: Skip CLI/VMDP download setup when Console CRD is absent
  - [`368c878ed3ef`](https://github.com/openshift/oadp-operator/commit/368c878ed3ef7e2efaf515be7a6611ec5855f13d) Move check to main.go
  - [`9bece3383b17`](https://github.com/openshift/oadp-operator/commit/9bece3383b1744ac60ba21ffeae65c65bf5b3d94) Pin CLI download fallback image and clarify WATCH_NAMESPACE skip
  - [`73790ee10c77`](https://github.com/openshift/oadp-operator/commit/73790ee10c77d9591d786a24eea18fa8ea1fe831) Merge pull request #2239 from NicholasYancey/backport-cli-download-1.5
  - [`b49db9377e4c`](https://github.com/openshift/oadp-operator/commit/b49db9377e4c1b95092e38aaa695b38083aaab69) Add e2e backup and restore test suite for oadp-cli (#1835)
  - [`4ba971b3c0d3`](https://github.com/openshift/oadp-operator/commit/4ba971b3c0d348641d2be32d1ec1c5682b9f7c34) ci change to avoid interactive prompt (#1899)
  - [`27dff105689d`](https://github.com/openshift/oadp-operator/commit/27dff105689d8133138245c8a8e3dc2cffc1c796) Add timeout and retry to CLI log/describe commands in e2e tests (#2049)
  - [`b19bf509b7a2`](https://github.com/openshift/oadp-operator/commit/b19bf509b7a2cd56dafcfc8625755f3389bf3f11) Backport CLI e2e tests to oadp-1.5
  - [`9e969743b7fc`](https://github.com/openshift/oadp-operator/commit/9e969743b7fc25962ea4ed6a86bdaea42c633aff) Fix CLI E2E tests missing ReadyToStart backup/restore phase (#2129)
  - [`c3492ee7d192`](https://github.com/openshift/oadp-operator/commit/c3492ee7d192186ac900424d81d26991e71c5882) Use string literals for Queued/ReadyToStart backup phases on 1.5
  - [`1e40492e27c9`](https://github.com/openshift/oadp-operator/commit/1e40492e27c9a7d5963cc08c270f143581bd8965) Merge pull request #2240 from NicholasYancey/backport-cli-e2e-1.5
  - [`1682f29d6394`](https://github.com/openshift/oadp-operator/commit/1682f29d63949832ec7790f7e29937970cc63d58) inspiration #2007
  - [`e86dabb4a488`](https://github.com/openshift/oadp-operator/commit/e86dabb4a488397a1847beae16259d05701956f4) Merge pull request #2243 from weshayutin/nuke_must_gather15
  - [`987418899edb`](https://github.com/openshift/oadp-operator/commit/987418899edbf21a62019d65fef23226e4ea9d0e) Add oadp-cli-binaries-rhel9 to image refs for oadp-1.5
  - [`65713a140e2a`](https://github.com/openshift/oadp-operator/commit/65713a140e2a25495a291ce999c818fd3638e860) update oadp builds to oadp-1.5.8
  - [`ba750a922c3d`](https://github.com/openshift/oadp-operator/commit/ba750a922c3dce0cc19043af43b129ec0b349e8e) Merge pull request #2247 from NicholasYancey/oadp-1.5-cli-binaries-image-ref
  - [`f45845573285`](https://github.com/openshift/oadp-operator/commit/f45845573285c02dfd217c8243b5d29efb394b63) Merge pull request #2248 from openshift/wesoadp158
  - [`dc51fe3e99c1`](https://github.com/openshift/oadp-operator/commit/dc51fe3e99c1ea903e789b5f1df19729a449d3c3) Add joeavaikath to OWNERS
  - [`aaebc43eb134`](https://github.com/openshift/oadp-operator/commit/aaebc43eb134393338194f52b80bad1d207fa977) Merge pull request #2270 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`181c14d72fe9`](https://github.com/openshift/oadp-operator/commit/181c14d72fe99c57c89f1c25a6842129e4caab29) UPSTREAM: <drop>: Updating go modules (#2116)
  - [`20cb317cb4d8`](https://github.com/openshift/oadp-operator/commit/20cb317cb4d814bac5a954c2a7c103f0c7c1f6bb) UPSTREAM: <drop>: Updating go modules
  - [`8b31db9e5f3f`](https://github.com/openshift/oadp-operator/commit/8b31db9e5f3ffb3802a767f6e2f775311a27d432) Merge pull request #2278 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `db545c8e2387` → `c9cfd6421c45`
  - [`a8ce0fe3a458`](https://github.com/openshift/velero/commit/a8ce0fe3a458378eb71c18e76552b805c142b901) Add BSL status check for backup/restore operations.
  - [`8aeb8a2e70ab`](https://github.com/openshift/velero/commit/8aeb8a2e70ab620c2efc3af73dd402bd24a13d8e) Merge pull request #9010 from blackpiglet/7785_1.16
  - [`3415f39a7690`](https://github.com/openshift/velero/commit/3415f39a76907b28373f30600645bceca1b1e728) Bump golang to v1.23.10 to fix CVEs for 1.16.2 release (#9058)
  - [`6709a8a24b69`](https://github.com/openshift/velero/commit/6709a8a24b69d36f92b098d0c8536a301453197e) Allow for proper tracking of multiple hooks per container
  - [`1017d7aa6ab5`](https://github.com/openshift/velero/commit/1017d7aa6ab5d5b34b8ff7989a18ed09386a2576) Merge pull request #9060 from sseago/multiple-hook-tracking-1.16
  - [`043005c7a489`](https://github.com/openshift/velero/commit/043005c7a489333ec73eac8f19280ef292a5811c) Mounted cloud credentials should not be world-readable (#8919) (#9094)
  - [`fd9f3fe79f3f`](https://github.com/openshift/velero/commit/fd9f3fe79f3f05f0f32bd0da5567f4bbc59fd52e) issue 9077: don't block backup deletion on list VS error (#9101)
  - [`8f51c1c08c6f`](https://github.com/openshift/velero/commit/8f51c1c08c6fb457b196c8fee7658cec2f9bb86c) Fix missing defaultVolumesToFsBackup flag output in Velero describe backup cmd (#9056)
  - [`78fd58fb43f9`](https://github.com/openshift/velero/commit/78fd58fb43f9f34aea8bc4fcb7d12fde38ccfcef) Update Backup describe string for DefaultVolumesToFSBackup flag (#9105)
  - [`8adfd8d0b105`](https://github.com/openshift/velero/commit/8adfd8d0b105c7b07f377876e638af7b4c348dc7) Merge pull request #9103 from shubham-pampattiwar/fix-backup-desc-cp
  - [`0fc7e2f98a4d`](https://github.com/openshift/velero/commit/0fc7e2f98a4d0bd14eefe0b9ef5bea72ced14c71) Add imagePullSecrets inheritance for VGDP pod and maintenance job. (#9102)
  - [`189a5b283644`](https://github.com/openshift/velero/commit/189a5b283644c06a01bd997206b5ea1d8d2c40cb) Bump Golang, Ubuntu, and golang.org/x/oauth2 to fix CVEs. (#9104)
  - [`cc2dc02cbc75`](https://github.com/openshift/velero/commit/cc2dc02cbc757a51f00177ae66f018e449ed6b88) 1.16.2 changelog
  - [`5ae1caef9d0a`](https://github.com/openshift/velero/commit/5ae1caef9d0a9532e6f953b2d856b0768895b6ac) Merge pull request #9107 from Lyndon-Li/release-1.16
  - [`befd9d4b5188`](https://github.com/openshift/velero/commit/befd9d4b518845dd5cff0f474a0a43aaef3c1b06) Bump the Velero and plugin image versions for the upgrade and migration tests.
  - [`a60808256d36`](https://github.com/openshift/velero/commit/a60808256d36a77a42e1ebc160ee8117477a83fa) Merge pull request #9108 from blackpiglet/bump_e2e_upgrade_versions
  - [`7cbc3312c8ba`](https://github.com/openshift/velero/commit/7cbc3312c8ba36a53e57193a88137f6ee3b5c185) merge upstream/v1.16.2 into fix-oadp-1.5
  - [`b694f77f13ea`](https://github.com/openshift/velero/commit/b694f77f13eae8c3f2f5bbd7a5521b60d5b5db56) skip subresource in resource discovery (#6688)
  - [`ed84f9b10d2a`](https://github.com/openshift/velero/commit/ed84f9b10d2ad36c538df5a8ad3b62320f62d1f3) fix issue 6753
  - [`0aa3848b1d72`](https://github.com/openshift/velero/commit/0aa3848b1d721f12a5840f862b6b6683c268325d) Update restore controller logic for restore deletion (#6761)
  - [`3e19813d9481`](https://github.com/openshift/velero/commit/3e19813d9481af6f21a1b3d067346966e4d38aa8) Fix #6752: add namespace exclude check.
  - [`0ca5308ab9d9`](https://github.com/openshift/velero/commit/0ca5308ab9d92d677d474a152d6601e1034ab2d7) add csi snapshot data movement doc
  - [`4db9a6156c87`](https://github.com/openshift/velero/commit/4db9a6156c87c171738765c6e9d50f7853e62825) Modify changelogs for v1.12
  - [`467891307b62`](https://github.com/openshift/velero/commit/467891307b62fc513eeb956ede585cb04d03c36b) issue 6786:always delete VSC regardless of the deletion policy
  - [`7d7329fce3db`](https://github.com/openshift/velero/commit/7d7329fce3db77aeacaad3bc5e7ab5108578efc0) issue: move plugin depdending podvolume functions to util pkg
  - [`9295ba0eac5a`](https://github.com/openshift/velero/commit/9295ba0eac5adfe7c0da5beb31995f4cd1d53c62) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`f9f69a140a61`](https://github.com/openshift/velero/commit/f9f69a140a61430d6df923ca83d25c250cb85202) changelog
  - [`98b1bebf6edd`](https://github.com/openshift/velero/commit/98b1bebf6edd8c3e330f164f4ec71cd995a22bbf) Add support for block volumes (#6680) (#6897)
  - [`17bba59a9a9e`](https://github.com/openshift/velero/commit/17bba59a9a9eac45105e6b50429f514c0c88d1c1) Replace the base image with paketobuildpacks image
  - [`93ffff642e7b`](https://github.com/openshift/velero/commit/93ffff642e7b55b4978eead734e9f206a1845ba5) issue 6734: spread backup pod evenly
  - [`ed66727aff1e`](https://github.com/openshift/velero/commit/ed66727aff1e74ebbfadcd3391bbb2bb369c0716) Add doc links for new features to release note
  - [`a9df15aa638b`](https://github.com/openshift/velero/commit/a9df15aa638bee5ed09dd562cbb415bcfebeb14c) fix issue 6647
  - [`a5ecddf19279`](https://github.com/openshift/velero/commit/a5ecddf192795f7ead83955d9a83ffbf89a0d2bb) Perf improvements for existing resource restore
  - [`634085582a64`](https://github.com/openshift/velero/commit/634085582a64381ea315b32ac3d7e86f38333e2c) issue #6807: Retry failed create when using generateName
  - [`98676df74ec8`](https://github.com/openshift/velero/commit/98676df74ec8e0a74ee3f6e0eca119418b967d77) Import auth provider plugins
  - [`7cd934ff6577`](https://github.com/openshift/velero/commit/7cd934ff6577a075fdff7b587244e24207b47fce) Add v1.12.1 changelog
  - [`e635571f31c7`](https://github.com/openshift/velero/commit/e635571f31c7a2c0cd6ed5064fff1dcdb0a16fc1) Make Windows build skip BlockMode code.
  - [`332318ced79d`](https://github.com/openshift/velero/commit/332318ced79d67ba231e29077d10d9a1e3184bed) udmrepo use region specified in BSL when s3URL is empty
  - [`81e9cc4ec265`](https://github.com/openshift/velero/commit/81e9cc4ec26504615882f372188920f82074fb2c) Change v1.12.1 changelog
  - [`8b511d04f7e8`](https://github.com/openshift/velero/commit/8b511d04f7e85ed113abcd4df607d71404e1d697) Dockerfile.ubi/travis local files
  - [`db6e9fe27621`](https://github.com/openshift/velero/commit/db6e9fe276210bffcce1566adcb753021bd28eb5) Add BZ + Publish automation to repo (#82)
  - [`b639f50eca6f`](https://github.com/openshift/velero/commit/b639f50eca6f5004e11cdeb5c73f6233522ee13b) remove dependabot config from fork
  - [`7eba8d0196e0`](https://github.com/openshift/velero/commit/7eba8d0196e0f8c5fbe1c74d3d738069f78c7927) Create Makefile.prow
  - [`a5f6e956b98f`](https://github.com/openshift/velero/commit/a5f6e956b98f11433dbf8a2ab5a8d2aef866cd39) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`ee182606288b`](https://github.com/openshift/velero/commit/ee182606288bd3c8ccc66db80dd83d1e602602df) build velero-helper binary for datamover pod
  - [`5643db73671b`](https://github.com/openshift/velero/commit/5643db73671b0a447d483024014365186743080a) restore: Use warning when Create IsAlreadyExist and Get error
  - [`d8df33d337db`](https://github.com/openshift/velero/commit/d8df33d337dbb139b6c3e02bccb86692ad53d9c0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`094ca43551de`](https://github.com/openshift/velero/commit/094ca43551decb3f6b39eb4ac9e2b91370d3031b) use ubi9-latest to build
  - [`fc6fec156a10`](https://github.com/openshift/velero/commit/fc6fec156a1060a59a1cc25ee3cb0d744780c514) OADP-4225: add tzdata to Dockerfile.ubi
  - [`36ca505b27e5`](https://github.com/openshift/velero/commit/36ca505b27e533c56660ae37df70fc9323672aac) fix: CI (#316)
  - [`76e9e3c1ee43`](https://github.com/openshift/velero/commit/76e9e3c1ee433259843543ee62679d0923937056) fix: ARM images (#332)
  - [`6187a849276e`](https://github.com/openshift/velero/commit/6187a849276ec535898303068c14b5c53f7920e9) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`7a92b948e096`](https://github.com/openshift/velero/commit/7a92b948e096c77ac89b9c4fdb039dc082650088) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`e6e0fdf2947e`](https://github.com/openshift/velero/commit/e6e0fdf2947e47bc883650799073fbeebc2fd355) Downstream only: Rework of Makefile and incusion of lint
  - [`b19d7221c173`](https://github.com/openshift/velero/commit/b19d7221c1731d6f530a6c42a5da343fd969310f) Downstream only - fix lint error in downtream change (#343)
  - [`940c17f80f2d`](https://github.com/openshift/velero/commit/940c17f80f2dc3b4e02627646ac17b6151e6e6b9) run oadp-operator e2e test from the velero repo (#353)
  - [`1683ba0636e3`](https://github.com/openshift/velero/commit/1683ba0636e308d50e4db8734945dbd31873365e) DS Owners
  - [`96868531aaf9`](https://github.com/openshift/velero/commit/96868531aaf92379f3ed5c16114470fbf9c22c02) updated controller-gen version
  - [`399e525dbdd7`](https://github.com/openshift/velero/commit/399e525dbdd773954a9a91ae516ec37f6800f153) Include velero-restore-helper binary in velero image (#375)
  - [`7f0c21259e97`](https://github.com/openshift/velero/commit/7f0c21259e979edfa106bae47f9b908e67399e88) OADP-5952: downstream only, update error message disableFsBackup (#380)
  - [`f6ad198d39ef`](https://github.com/openshift/velero/commit/f6ad198d39ef8fe043f70c4fe73c77ab3aa8817a) Summary of Changes: (#381)
  - [`04a2e7dc7d34`](https://github.com/openshift/velero/commit/04a2e7dc7d3479a7bbabf0fea08046d362433388) Prep for Konflux (#385)
  - [`596b279c40fa`](https://github.com/openshift/velero/commit/596b279c40fa80468a3a38c14f444c7c68b3e21d) Red Hat Konflux update oadp-velero-oadp-1-5 (#386)
  - [`b5cf5de68517`](https://github.com/openshift/velero/commit/b5cf5de68517c0e0bd5b7b277cfb6d78dadeb4d5) Konflux: multiarch, tags, labels (#402)
  - [`509341fd46a2`](https://github.com/openshift/velero/commit/509341fd46a23a5e0cb81a7d41ccee2802948647) Red Hat Konflux update oadp-velero-oadp-1-5 (#411)
  - [`5caaeb562989`](https://github.com/openshift/velero/commit/5caaeb56298940e76ea2e9503fe251d65b44a235) chore(deps): update konflux references (#394)
  - [`cc88b16b5560`](https://github.com/openshift/velero/commit/cc88b16b5560321f8e7e0b330ebd0b4e0be70c6d) chore(deps): update konflux references (#413)
  - [`589160fcf5ca`](https://github.com/openshift/velero/commit/589160fcf5caeb39ad7e8a68f6fda4b72d602be5) add velero release to the velero container tags (#424)
  - [`34286465c608`](https://github.com/openshift/velero/commit/34286465c6082778ff77117d7923df7eb754021e) oadp-1.5: Update Konflux references (#430)
  - [`c33d9900a859`](https://github.com/openshift/velero/commit/c33d9900a859568a30c3c8846ce1c6c11fe14153) UPSTREAM: <drop>: Updating go modules
  - [`5c46ff76b8c8`](https://github.com/openshift/velero/commit/5c46ff76b8c8a40eeb151bf2bdae92575ea45afb) UPSTREAM: <drop>: update restic @ 80230f042 (branch oadp-1.5)
  - [`639372e040a8`](https://github.com/openshift/velero/commit/639372e040a843dfa3b4be3d3ee96d4a202684e9) Red Hat Konflux purge oadp-velero-oadp-1-5
  - [`bbc9cafb73aa`](https://github.com/openshift/velero/commit/bbc9cafb73aa4bd4610b7ce2b8fa0d650fbc02c5) Merge pull request #444 from openshift/konflux-purge-oadp-velero-oadp-1-5
  - [`f2ff1fb0848b`](https://github.com/openshift/velero/commit/f2ff1fb0848b68a0e09471301d965df87addfd3c) oadp-1.5: Prepare for ART Konflux builds
  - [`bb16c8444fc0`](https://github.com/openshift/velero/commit/bb16c8444fc08548bd6d09a7d7fde519eb969e3b) Merge pull request #449 from rayfordj/konflux/1.5/art
  - [`06673d9eae19`](https://github.com/openshift/velero/commit/06673d9eae191bf4b2f6de21ae2cda1659b0323a) Konflux: ART: Add LABEL(s)
  - [`fbab83cfc995`](https://github.com/openshift/velero/commit/fbab83cfc9956b7b6c30a6e3fa5c4557e8341602) Merge pull request #455 from rayfordj/konflux/1-5/add-labels
  - [`64a8085193ac`](https://github.com/openshift/velero/commit/64a8085193ac3f447c4d7b6247009852ecda057e) Fix DBR stuck when CSI snapshot no longer exists in cloud provider (#9581)
  - [`f4703227e216`](https://github.com/openshift/velero/commit/f4703227e216ac32df677a6b45d3644bd5f35fe0) Merge pull request #482 from shubham-pampattiwar/cherry-pick-fix-dbr-stuck-oadp-1.5
  - [`f46e9e920c91`](https://github.com/openshift/velero/commit/f46e9e920c91296bc0b60e2567474de7ec9e8bff) Fix CVEs: bump Go to 1.25.8 and update x/crypto, x/net
  - [`1b8c9c4464d0`](https://github.com/openshift/velero/commit/1b8c9c4464d0952450411e6ff9039619e8bf8083) Merge pull request #486 from kaovilai/fix-cves-oadp-1.5
  - [`efadfcda8aeb`](https://github.com/openshift/velero/commit/efadfcda8aeb1dc3fe65abaed1c974546464c9f8) UPSTREAM: <drop>: Drop coverprofile, update golangci-lint to v2.5.0, fix envtest
  - [`4a64bb965df6`](https://github.com/openshift/velero/commit/4a64bb965df62a689904e84ea9f966286c5a0321) UPSTREAM: <drop>: Migrate golangci config to v2, auto-fix lint issues
  - [`bfdc0798a128`](https://github.com/openshift/velero/commit/bfdc0798a1287d887dac596da4735edc381f4863) UPSTREAM: <drop>: Fix non-constant format string in Logf, exclude restic from goimports
  - [`fcae58f310c7`](https://github.com/openshift/velero/commit/fcae58f310c70c994879f8a5bf612a8be4a0872d) Merge pull request #501 from kaovilai/drop-coverprofile-update-lint-envtest-oadp-1.5
  - [`20fd5d5e6fc7`](https://github.com/openshift/velero/commit/20fd5d5e6fc775c6a6b69b8212df80c76229b6ae) refactor: Optimize VSC handle readiness polling for VSS backups
  - [`6f601f62e897`](https://github.com/openshift/velero/commit/6f601f62e8973974437eb7e398924debc426bd0b) feat: Implement early frequent polling for CSI snapshots
  - [`a55bc1d7baec`](https://github.com/openshift/velero/commit/a55bc1d7baec5d58e2f5a543ef3e7cf32448e6aa) updated for 1.5 imports
  - [`e8ffd8d87b42`](https://github.com/openshift/velero/commit/e8ffd8d87b428fdef1f28ab10146c3fdeca6759a) Merge pull request #499 from sseago/vss-1.5
  - [`ce5749d1d0b6`](https://github.com/openshift/velero/commit/ce5749d1d0b6d992593cdbb3d35bbe6f42b682cd) Fix CSI snapshot rate limiter context deadline errors
  - [`87a03c3d2c32`](https://github.com/openshift/velero/commit/87a03c3d2c321d55893c08afdb8b1925dd9c81f3) Merge pull request #510 from openshift-cherrypick-robot/cherry-pick-509-to-oadp-1.5
  - [`fb616606db26`](https://github.com/openshift/velero/commit/fb616606db260ad97731eeb64f7dcb65144f6ebc) cve's for oadp-1.5.8
  - [`a1e36dc7c69e`](https://github.com/openshift/velero/commit/a1e36dc7c69ee73a57794a122348b6fdc546a49f) Merge pull request #513 from weshayutin/oadp158cve
  - [`d64d4912dd10`](https://github.com/openshift/velero/commit/d64d4912dd10f60bab184c0ea25b0c8a68a0c030) OADP-8125: CVE-2026-39821
  - [`2e869274a6bf`](https://github.com/openshift/velero/commit/2e869274a6bff5fa1fac374049c459b5cbd2b6d6) Update restic submodule to fix CVE-2026-33186
  - [`32d5b30ce83e`](https://github.com/openshift/velero/commit/32d5b30ce83e313f1b5fb4f6e029cc963f69c44f) Merge pull request #515 from weshayutin/update-retic-submod
  - [`dd06e0f56019`](https://github.com/openshift/velero/commit/dd06e0f560193d9cbe44301e57ca7f262e896d91) Merge pull request #514 from weshayutin/CVE-2026-39821
  - [`cae369e850c8`](https://github.com/openshift/velero/commit/cae369e850c8a93f88330086ba38b1050cbf5665) UPSTREAM: <drop>: Updating go modules
  - [`6e809b8d9ee7`](https://github.com/openshift/velero/commit/6e809b8d9ee79bf8d3a715d09d4b29ea301a8921) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`e9c89e4985d0`](https://github.com/openshift/velero/commit/e9c89e4985d0c43fc60ec6e212de53aa7ab138b2) Merge pull request #476 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`15d0a5b1bf9e`](https://github.com/openshift/velero/commit/15d0a5b1bf9eb45e419c6616ed5fc46901df4c61) Add joeavaikath to OWNERS
  - [`d673230b813e`](https://github.com/openshift/velero/commit/d673230b813e753c7f7bab0aa0433ce9e3b5469f) Merge pull request #532 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `d5a424bd6488` → `641634153bc3`
  - [`2c10bb87dc47`](https://github.com/openshift/oadp-operator/commit/2c10bb87dc474e763539e86201bbdcbfe0a728ac) [oadp-1.5] OADP-6500: allow nonadmin.enabled.false (#1912)
  - [`7c035f49f104`](https://github.com/openshift/oadp-operator/commit/7c035f49f10420d258d6439350e389a9137f33c9) Use proper ConfigMap for the repository maintenance job (#1917)
  - [`98bf4f93a16f`](https://github.com/openshift/oadp-operator/commit/98bf4f93a16f101d430e8cb31c474933a7b2c439) Fix DPT Azure Authentication with Velero BSL Secret Format (#1920)
  - [`ef852c8f7a35`](https://github.com/openshift/oadp-operator/commit/ef852c8f7a355441c7f53355c0a77b4a50a60f19) [oadp-1.5] OADP-6235: Add CaCert support for DPT (#1919)
  - [`85bba0ab8855`](https://github.com/openshift/oadp-operator/commit/85bba0ab8855d3d660adebd69ad6c3b572127272) OADP-3307: Add Azure and GCP CloudStorage API provider implementations (#1918)
  - [`08a2db80133a`](https://github.com/openshift/oadp-operator/commit/08a2db80133a1ea7a72e0356fd8e4dbf3de26976) Add deprecation warning for PodAnnotations field (OADP-6454) (#1923)
  - [`9fb4c91f5e3b`](https://github.com/openshift/oadp-operator/commit/9fb4c91f5e3b34b5938a4c9aa6a2f8f85eb6a5ed) OADP-1.5: Makefile: ensure the various versions are very visible (#1929)
  - [`de85c5f807f9`](https://github.com/openshift/oadp-operator/commit/de85c5f807f97a86c632e09f119f42d34ec91294) Update CSV for 1.5.1 (#1935)
  - [`7eaf65fe5f01`](https://github.com/openshift/oadp-operator/commit/7eaf65fe5f016e49d26aa7d3bb45c97dcdeb033c) Red Hat Konflux purge oadp-bundle-oadp-1-5 (#1938)
  - [`1533b1491395`](https://github.com/openshift/oadp-operator/commit/1533b1491395ae14c96e448de8efb0138e9fe8d0) Red Hat Konflux purge oadp-operator-oadp-1-5 (#1939)
  - [`7df77b0fd5bd`](https://github.com/openshift/oadp-operator/commit/7df77b0fd5bd17ccc2f4d6628afca01e1c351fdc) oadp-1.5: Prepare for ART Konflux builds (#1940)
  - [`6195bd0b6c6d`](https://github.com/openshift/oadp-operator/commit/6195bd0b6c6de078f0b50b333ef9284edfe9393a) OADP-641: Add AWS_CA_BUNDLE support for custom CA certificates in BackupStorageLocations (#1943)
  - [`1d0b40b2ed49`](https://github.com/openshift/oadp-operator/commit/1d0b40b2ed49bae0dd34d3bf0d9c66505cf6d983) oadp-1.5: Update konflux.Dockerfile FROM (#1944)
  - [`e215e7e1c610`](https://github.com/openshift/oadp-operator/commit/e215e7e1c6101152c253711a260df71805f09d6f) [oadp-1.5] OADP-6652: Fix unnecessary secret updates and logging in STS flow (#1945)
  - [`ae03c8d64976`](https://github.com/openshift/oadp-operator/commit/ae03c8d649765f565c01b3e92ffe5c90aaabda42) [oadp-1.5] OADP-6653: CloudStorage exponential backoff by removing RequeueAfter (#1951)
  - [`003ce1977fb5`](https://github.com/openshift/oadp-operator/commit/003ce1977fb59733b11b04d5864441eee5f5a941) [oadp-1.5] OADP-6669: Use CloudStorage creationSecret and config as fallback for BSL (#1954)
  - [`f95bdd55eb4f`](https://github.com/openshift/oadp-operator/commit/f95bdd55eb4fd49652e538e2e046aa7838c8f5ee) IndexError: list index out of range (#1958)
  - [`7b9ba340fc1d`](https://github.com/openshift/oadp-operator/commit/7b9ba340fc1d5a8a6c70817fab885d1279fbfa8a) Konflux: Add art.yaml and image-references (#1955)
  - [`38ddb55068b1`](https://github.com/openshift/oadp-operator/commit/38ddb55068b1dc9aad14c13c5c697b730ca6876d) Konflux: 1.5: ART updates (#1962)
  - [`7f0ad66cd0ba`](https://github.com/openshift/oadp-operator/commit/7f0ad66cd0ba9f01cb47cccab1f5ee97be99d100) Bump 1.5.1 -> 1.5.2 (#1964)
  - [`dcead30c4543`](https://github.com/openshift/oadp-operator/commit/dcead30c4543f4fb63f0c27ae361ddc44600f6cf) oadp-1.5: OADP-6765: feat(bsl): concatenate all CA certificates from BSLs and include system defaults (#1969)
  - [`8a66aba00d09`](https://github.com/openshift/oadp-operator/commit/8a66aba00d09bd2f270a34fb81c1562bb26ca0e4) Add: operators.openshift.io/must-gather-image (#1965)
  - [`c1f59ebf9f4b`](https://github.com/openshift/oadp-operator/commit/c1f59ebf9f4b9236d7adeba46ce87cba1af614fa) Konflux: ART: Update currentCSV value (#1979)
  - [`b4b41ada473d`](https://github.com/openshift/oadp-operator/commit/b4b41ada473dc312ed56ee2d54a7c4fe291dec01) Konflux: ART: Add LABEL(s) (#1983)
  - [`a552796df527`](https://github.com/openshift/oadp-operator/commit/a552796df5276af86704543c736666dd9059af68) UPSTREAM: <drop>: Updating go modules (#1987)
  - [`cf4e9a5b880c`](https://github.com/openshift/oadp-operator/commit/cf4e9a5b880ccdf8567dda31e949c075df54ac11) UPSTREAM: <carry>: Disable Mongo tests (#2011)
  - [`d10639fd3bbb`](https://github.com/openshift/oadp-operator/commit/d10639fd3bbbb786c84f4ed301a74d4ce63cd1f8) e2e: mongo is back to play (#2014)
  - [`6ad97532f3c7`](https://github.com/openshift/oadp-operator/commit/6ad97532f3c764f181a29a61eab2dbcc7fd48d95) UPSTREAM: <drop>: Updating go modules (#2008)
  - [`4158e96c0569`](https://github.com/openshift/oadp-operator/commit/4158e96c056993cd3d8a4d997532b10f6e2bad57) Bump version from 1.5.3 to 1.5.4 (#2020)
  - [`0b75017e3e94`](https://github.com/openshift/oadp-operator/commit/0b75017e3e94b17a1dbb048f063a889825ff83f3) Fix S3 bucket region unit tests by adding mocking support (#2052) (#2071)
  - [`26be5d47f737`](https://github.com/openshift/oadp-operator/commit/26be5d47f7375ca8f64c29b627010a83426dd98d) golang lint ci v2 oadp 1.5 (#2070)
  - [`e185d8eea674`](https://github.com/openshift/oadp-operator/commit/e185d8eea67480d954a3ce414c4a3332c77ba950) Fix IBU delay on SNO by waiting for CRDs and disabling leader election (#2085)
  - [`4a891fa6b413`](https://github.com/openshift/oadp-operator/commit/4a891fa6b4137abd601f09f6f01ad36d04cb28c8) oadp-1.5.5 is the current 1.5 version (#2102)
  - [`5520b16ab3fc`](https://github.com/openshift/oadp-operator/commit/5520b16ab3fc9f75280c729125ff39b2a97b8ba8) Replace operator-sdk run bundle with catalog-based OLM deployment (#2106)
  - [`745e1b4bb8b9`](https://github.com/openshift/oadp-operator/commit/745e1b4bb8b95d4b26e15f39d66621e581114c5d) fix(controller): prevent NodeAgent restarts from ESO metadata updates
  - [`20528f2e079c`](https://github.com/openshift/oadp-operator/commit/20528f2e079c3472366d886f36b8159684279f5f) Merge pull request #2113 from openshift-cherrypick-robot/cherry-pick-1999-to-oadp-1.5
  - [`0418f9191f93`](https://github.com/openshift/oadp-operator/commit/0418f9191f937d7ee5a65f86e31c302918a2c9e6) OADP-7565,OADP-7570,OADP-7573: Bump Go toolchain to 1.25.8 and fix x/* CVEs
  - [`895deb96c347`](https://github.com/openshift/oadp-operator/commit/895deb96c34748425ce3148ed65d16584476819b) fix(e2e): ignore
  - [`a4c7de906528`](https://github.com/openshift/oadp-operator/commit/a4c7de906528b222a4727e05502ac3a4650e152b) Full flake text
  - [`bdb3608aa0bb`](https://github.com/openshift/oadp-operator/commit/bdb3608aa0bb943312caf1b4085a0f45f779ba0b) Merge pull request #2128 from Joeavaikath/hcp-skip-flake
  - [`d14775990520`](https://github.com/openshift/oadp-operator/commit/d14775990520295673d3c281d18379f4ecc50153) update oadp builds to oadp-1.5.6 (#2124)
  - [`d72d66344315`](https://github.com/openshift/oadp-operator/commit/d72d66344315282d590108ccf1bd8d764d013fec) Merge pull request #2121 from kaovilai/cve-fix-oadp-1.5
  - [`f7ca7902ccd6`](https://github.com/openshift/oadp-operator/commit/f7ca7902ccd6e4b884a7b81325803f4740400f6b) OADP-7882: add dpa config to disable early csi polling interval
  - [`b113603a86d5`](https://github.com/openshift/oadp-operator/commit/b113603a86d5a3f9f806d5c69198d6ac8a8a45ff) Merge pull request #2186 from openshift-cherrypick-robot/cherry-pick-2181-to-oadp-1.5
  - [`86016a4d2d1b`](https://github.com/openshift/oadp-operator/commit/86016a4d2d1b09b2edcedea5fc0f268dde5be1a4) update oadp builds to oadp-1.5.7
  - [`bf63156fc966`](https://github.com/openshift/oadp-operator/commit/bf63156fc966d01efc71adac183e2402ae144072) Merge pull request #2201 from weshayutin/wesoadp157
  - [`ec209d69e4f0`](https://github.com/openshift/oadp-operator/commit/ec209d69e4f0a58279ba0e5ebc43db4df47f5abe) OADP-7017: fix DPA error when podConfig has no nodeSelector with loadAffinity (#2164)
  - [`fbd48a3d9270`](https://github.com/openshift/oadp-operator/commit/fbd48a3d927061ec788918ed474e37b7efbb4abf) disable early frequent polling by default
  - [`af1022d8214c`](https://github.com/openshift/oadp-operator/commit/af1022d8214c8db2dc85d371a41089ceab9227ba) disable early frequent polling by default
  - [`74dc6405ede5`](https://github.com/openshift/oadp-operator/commit/74dc6405ede5d351e7fd556d628fcd7fb25e10c1) Merge pull request #2220 from openshift-cherrypick-robot/cherry-pick-2213-to-oadp-1.5
  - [`f1543b44c69c`](https://github.com/openshift/oadp-operator/commit/f1543b44c69cfd6ec6a56c8c0e434e8cd0d7a349) Merge pull request #2223 from openshift-cherrypick-robot/cherry-pick-2219-to-oadp-1.5
  - [`65f7b6741f3b`](https://github.com/openshift/oadp-operator/commit/65f7b6741f3ba271c4475b44defa775b6a801f72) Update hypershift image ref
  - [`583af1785e61`](https://github.com/openshift/oadp-operator/commit/583af1785e61d1e983af80cba73103847158f7a2) 1.5
  - [`f9b1144e24c4`](https://github.com/openshift/oadp-operator/commit/f9b1144e24c4707577cdf112f9ee72744d243ccb) Update references in all places
  - [`1c106642ae3b`](https://github.com/openshift/oadp-operator/commit/1c106642ae3be0de976efcf5acfceb49a86e90bb) Merge pull request #2237 from Joeavaikath/update-hypershift-ref
  - [`0a9a9e314e9e`](https://github.com/openshift/oadp-operator/commit/0a9a9e314e9e354217127a5d6dcae981b4984cb8) Add ConsoleCLIDownload for oadp-cli (#1997)
  - [`0a54ec8623b4`](https://github.com/openshift/oadp-operator/commit/0a54ec8623b45645f273121fc03490877707fa02) OADP-7868: Skip CLI/VMDP download setup when Console CRD is absent
  - [`368c878ed3ef`](https://github.com/openshift/oadp-operator/commit/368c878ed3ef7e2efaf515be7a6611ec5855f13d) Move check to main.go
  - [`9bece3383b17`](https://github.com/openshift/oadp-operator/commit/9bece3383b1744ac60ba21ffeae65c65bf5b3d94) Pin CLI download fallback image and clarify WATCH_NAMESPACE skip
  - [`73790ee10c77`](https://github.com/openshift/oadp-operator/commit/73790ee10c77d9591d786a24eea18fa8ea1fe831) Merge pull request #2239 from NicholasYancey/backport-cli-download-1.5
  - [`b49db9377e4c`](https://github.com/openshift/oadp-operator/commit/b49db9377e4c1b95092e38aaa695b38083aaab69) Add e2e backup and restore test suite for oadp-cli (#1835)
  - [`4ba971b3c0d3`](https://github.com/openshift/oadp-operator/commit/4ba971b3c0d348641d2be32d1ec1c5682b9f7c34) ci change to avoid interactive prompt (#1899)
  - [`27dff105689d`](https://github.com/openshift/oadp-operator/commit/27dff105689d8133138245c8a8e3dc2cffc1c796) Add timeout and retry to CLI log/describe commands in e2e tests (#2049)
  - [`b19bf509b7a2`](https://github.com/openshift/oadp-operator/commit/b19bf509b7a2cd56dafcfc8625755f3389bf3f11) Backport CLI e2e tests to oadp-1.5
  - [`9e969743b7fc`](https://github.com/openshift/oadp-operator/commit/9e969743b7fc25962ea4ed6a86bdaea42c633aff) Fix CLI E2E tests missing ReadyToStart backup/restore phase (#2129)
  - [`c3492ee7d192`](https://github.com/openshift/oadp-operator/commit/c3492ee7d192186ac900424d81d26991e71c5882) Use string literals for Queued/ReadyToStart backup phases on 1.5
  - [`1e40492e27c9`](https://github.com/openshift/oadp-operator/commit/1e40492e27c9a7d5963cc08c270f143581bd8965) Merge pull request #2240 from NicholasYancey/backport-cli-e2e-1.5
  - [`1682f29d6394`](https://github.com/openshift/oadp-operator/commit/1682f29d63949832ec7790f7e29937970cc63d58) inspiration #2007
  - [`e86dabb4a488`](https://github.com/openshift/oadp-operator/commit/e86dabb4a488397a1847beae16259d05701956f4) Merge pull request #2243 from weshayutin/nuke_must_gather15
  - [`987418899edb`](https://github.com/openshift/oadp-operator/commit/987418899edbf21a62019d65fef23226e4ea9d0e) Add oadp-cli-binaries-rhel9 to image refs for oadp-1.5
  - [`65713a140e2a`](https://github.com/openshift/oadp-operator/commit/65713a140e2a25495a291ce999c818fd3638e860) update oadp builds to oadp-1.5.8
  - [`ba750a922c3d`](https://github.com/openshift/oadp-operator/commit/ba750a922c3dce0cc19043af43b129ec0b349e8e) Merge pull request #2247 from NicholasYancey/oadp-1.5-cli-binaries-image-ref
  - [`f45845573285`](https://github.com/openshift/oadp-operator/commit/f45845573285c02dfd217c8243b5d29efb394b63) Merge pull request #2248 from openshift/wesoadp158
  - [`dc51fe3e99c1`](https://github.com/openshift/oadp-operator/commit/dc51fe3e99c1ea903e789b5f1df19729a449d3c3) Add joeavaikath to OWNERS
  - [`aaebc43eb134`](https://github.com/openshift/oadp-operator/commit/aaebc43eb134393338194f52b80bad1d207fa977) Merge pull request #2270 from Joeavaikath/owners-add-joeavaikath-oadp-1.5
  - [`181c14d72fe9`](https://github.com/openshift/oadp-operator/commit/181c14d72fe99c57c89f1c25a6842129e4caab29) UPSTREAM: <drop>: Updating go modules (#2116)
  - [`20cb317cb4d8`](https://github.com/openshift/oadp-operator/commit/20cb317cb4d814bac5a954c2a7c103f0c7c1f6bb) UPSTREAM: <drop>: Updating go modules
  - [`8b31db9e5f3f`](https://github.com/openshift/oadp-operator/commit/8b31db9e5f3ffb3802a767f6e2f775311a27d432) Merge pull request #2278 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `c9cfd6421c45`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 2/6 | — | [2026-07-22](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.5) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | — | [2026-07-22](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `8b31db9e5f3f` → `641634153bc3`
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `c9cfd6421c45`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `84facc5965e3` → `a89770bdd70e`
  - [`1936bbada264`](https://github.com/migtools/kopia/commit/1936bbada2646896a8203b1a048016ad0df6c83e) fix cve's for 1.5.8
  - [`0b8e2ce6467d`](https://github.com/migtools/kopia/commit/0b8e2ce6467d41fbb48cb7510769038f5d7523bf) screw ur checks
  - [`a89770bdd70e`](https://github.com/migtools/kopia/commit/a89770bdd70e4b8070a54b7f9ebd56e6fc313990) Merge pull request #25 from migtools/oadp158cve
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `c9cfd6421c45`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `8b31db9e5f3f` → `641634153bc3`
  - [`66579d63076d`](https://github.com/openshift/oadp-operator/commit/66579d63076dfe0a0a96230267eda25bc2af4952) UPSTREAM: <drop>: Updating go modules
  - [`02c34c5b9b5e`](https://github.com/openshift/oadp-operator/commit/02c34c5b9b5e60ad1739168a328b0631c00e06ce) Merge pull request #2301 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`2d949793c167`](https://github.com/openshift/oadp-operator/commit/2d949793c16791da360fd5a13773d3323c24a671) add readiness probes to CLI download server
  - [`09cf1b765f08`](https://github.com/openshift/oadp-operator/commit/09cf1b765f0861c7ea032131f895fe0392596f04) Added service accounts for CLI download server
  - [`1112f45e2dbd`](https://github.com/openshift/oadp-operator/commit/1112f45e2dbd353c6fcf6b5e896cc8eb7c3ae884) Potential fix for pull request finding
  - [`b79512097838`](https://github.com/openshift/oadp-operator/commit/b79512097838767f921f9a11bd5d774caa4c319a) pin CLI server fallback image to oadp-1.5 tag
  - [`641634153bc3`](https://github.com/openshift/oadp-operator/commit/641634153bc3e55028a74196b7e47acf74d90164) Merge pull request #2309 from NicholasYancey/backport-probes-sa-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `d673230b813e` → `c9cfd6421c45`
  - [`8afc61b4cf35`](https://github.com/openshift/velero/commit/8afc61b4cf352f141d27291c23190684062bf26e) UPSTREAM: <drop>: Updating go modules
  - [`d5e66c7ed438`](https://github.com/openshift/velero/commit/d5e66c7ed438af4914a5c21bc681e19a41ce4309) UPSTREAM: <drop>: update restic @ 34ec6f236 (branch oadp-1.5)
  - [`04e8f00c613a`](https://github.com/openshift/velero/commit/04e8f00c613a79a3e808f90bfdfb8589c3d6ef1f) Merge pull request #541 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`98482fdb5175`](https://github.com/openshift/velero/commit/98482fdb5175b176377819233254239a51aa6e0f) Fix CVE-2026-34986
  - [`c9cfd6421c45`](https://github.com/openshift/velero/commit/c9cfd6421c452aefd3c69d8171db0fc4382a964b) Merge pull request #544 from oadp-rebasebot/cve-fix/oadp-1.5/20260713-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `84facc5965e3` → `a89770bdd70e`
  - [`1936bbada264`](https://github.com/migtools/kopia/commit/1936bbada2646896a8203b1a048016ad0df6c83e) fix cve's for 1.5.8
  - [`0b8e2ce6467d`](https://github.com/migtools/kopia/commit/0b8e2ce6467d41fbb48cb7510769038f5d7523bf) screw ur checks
  - [`a89770bdd70e`](https://github.com/migtools/kopia/commit/a89770bdd70e4b8070a54b7f9ebd56e6fc313990) Merge pull request #25 from migtools/oadp158cve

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
