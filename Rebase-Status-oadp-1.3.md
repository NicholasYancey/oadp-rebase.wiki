# OADP Rebase Status: oadp-1.3

_Generated 2026-09-28 18:22 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/10 repos ready (20%)** | 8 errors | 1 warnings

### :white_check_mark: Velero Tag Alignment

All 8 repos pinned at or after `v1.12.4` (`7d8417b2c587`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/velero-plugin-for-csi](https://github.com/openshift/velero-plugin-for-csi) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`49b763b1d6f3`](https://github.com/openshift/velero/commit/49b763b1d6f3) | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.13.0-velero.1](https://github.com/project-velero/kopia/tree/v0.13.0-velero.1) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/migtools/kopia/blob/oadp-1.3/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.4](https://github.com/velero-io/velero/tree/v1.12.4) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | ⚠️ err | ✅ | [2026-09-28](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.3/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.3` (2026-09-28)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.3` (2026-09-28)
- :warning: API error loading .gitmodules: GitHub API /repos/openshift/velero/contents/.gitmodules?ref=oadp-1.3 returned 502

## :construction: Wave 3 — Plugins and Operator (0/6)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.6.2](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.6.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/2 | ✅ | [2026-09-28](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-csi](https://github.com/openshift/velero-plugin-for-csi/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.6.3](https://github.com/vmware-tanzu/velero-plugin-for-csi/tree/v0.6.3) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-csi-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-csi-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-csi/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero-plugin-for-csi/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-csi) | 1/2 | ✅ | [2026-09-28](https://quay.io/repository/konveyor/velero-plugin-for-csi?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/velero-plugin-for-csi/blob/oadp-1.3/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-09-28](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-operator/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-09-28](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-09-28](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-09-28](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

**velero-plugin-for-csi**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

## :construction: Wave 4 — Downstream Controllers (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-09-28](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

## :construction: Wave 5 — Final Dependents (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/6 | — | [2026-09-28](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.3): `5000c2e2a196` → `b62bbe2656a4`
  - [`e1f6ef19d9fa`](https://github.com/openshift/oadp-operator/commit/e1f6ef19d9fa261aa49bad570c9e3cfde17fe424) update go.mod
  - [`c5756737f1e0`](https://github.com/openshift/oadp-operator/commit/c5756737f1e0fca55fa660da877375d0969cebb5) Merge pull request #2303 from weshayutin/oadp-13-modupdate
  - [`0ac8a8f33d8b`](https://github.com/openshift/oadp-operator/commit/0ac8a8f33d8b06f81b5353a4c4cc08900d6e82b6) add readiness probes and service accounts to CLI download server
  - [`117cffed8dd9`](https://github.com/openshift/oadp-operator/commit/117cffed8dd962e3433727ae5298de8ca742e069) Merge pull request #2310 from NicholasYancey/backport-probes-sa-1.3
  - [`76c871f09905`](https://github.com/openshift/oadp-operator/commit/76c871f0990517e6246ab9ea98c53c660e98eddc) Add startup probe to CLI download server
  - [`669f0dfd962c`](https://github.com/openshift/oadp-operator/commit/669f0dfd962ce61a14784706cb4e1d36fedff0bd) Merge pull request #2317 from NicholasYancey/add-startup-probe-1.3
  - [`b81af64fcd38`](https://github.com/openshift/oadp-operator/commit/b81af64fcd38b8ddf0814c004cfa6c700ef048af) reconciling the ServiceAccount
  - [`d911a14ec15c`](https://github.com/openshift/oadp-operator/commit/d911a14ec15c17e78c7c4fda1000b3fca49681de) Merge pull request #2323 from NicholasYancey/backport-service-account-reconcile-1.3
  - [`7694c45160c2`](https://github.com/openshift/oadp-operator/commit/7694c45160c2104c2f60df044cb68e76fa772fb2) Added backfill to startup probe
  - [`14c44e5e84aa`](https://github.com/openshift/oadp-operator/commit/14c44e5e84aadb33b26dc21987cb2e9fa3435bf3) Merge pull request #2326 from NicholasYancey/fix-startup-probe-backfill-1.3
  - [`0643f418fbe4`](https://github.com/openshift/oadp-operator/commit/0643f418fbe48cd873fa8de5cb7368ac8f04a420) Remove inactive users from OWNERS
  - [`b62bbe2656a4`](https://github.com/openshift/oadp-operator/commit/b62bbe2656a4681961a31d4e16c7863ee354cd59) Merge pull request #2339 from redhat-chai-bot/remove-inactive-owners-oadp-1.3
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `49b763b1d6f3` → `87f7d6012474`
  - [`78335d53ffc3`](https://github.com/openshift/velero/commit/78335d53ffc3a6c8e1cc9bd75d95dbde393f1ec3) Remove inactive users from OWNERS
  - [`87f7d6012474`](https://github.com/openshift/velero/commit/87f7d601247495ba91e9c610a7d3465b4712b75f) Merge pull request #559 from redhat-chai-bot/remove-inactive-owners-oadp-1.3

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
