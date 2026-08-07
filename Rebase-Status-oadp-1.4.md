# OADP Rebase Status: oadp-1.4

_Generated 2026-08-07 19:35 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**0/11 repos ready (0%)** | 11 errors | 49 warnings

### :white_check_mark: No open CVE fix PRs


## :construction: Wave 1 — Independent Dependencies (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | ❌ | ⚠️ err | — | ⚠️ err | ⚠️ err | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

**kopia**
- :warning: API error: GitHub API /repos/migtools/kopia/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/kopia
- :warning: API error: GitHub API /repos/migtools/kopia/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/migtools/kopia/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/migtools/kopia/contents/go.mod?ref=oadp-1.4 returned 403

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero?tab=tags) | — |

**velero**
- :warning: API error: GitHub API /repos/openshift/velero/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/velero
- :warning: API error: GitHub API /repos/openshift/velero/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero returned 403
- :warning: API error: GitHub API /repos/openshift/velero/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero/contents/go.mod?ref=oadp-1.4 returned 403

## :construction: Wave 3 — Plugins and Operator (0/6)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | — |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | — |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | — |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | — |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | — |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-08-07](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | — |

**kubevirt-velero-plugin**
- :warning: API error: GitHub API /repos/migtools/kubevirt-velero-plugin/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/kubevirt-velero-plugin
- :warning: API error: GitHub API /repos/migtools/kubevirt-velero-plugin/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/kubevirt-velero-plugin returned 403
- :warning: API error: GitHub API /repos/migtools/kubevirt-velero-plugin/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/migtools/kubevirt-velero-plugin/contents/go.mod?ref=oadp-1.4 returned 403

**oadp-operator**
- :warning: API error: GitHub API /repos/openshift/oadp-operator/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/oadp-operator
- :warning: API error: GitHub API /repos/openshift/oadp-operator/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/oadp-operator returned 403
- :warning: API error: GitHub API /repos/openshift/oadp-operator/contents/go.mod?ref=oadp-1.4 returned 403

**velero-plugin-for-aws**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-aws/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/velero-plugin-for-aws
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-aws/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-aws returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-aws/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero-plugin-for-aws/contents/go.mod?ref=oadp-1.4 returned 403

**velero-plugin-for-legacy-aws**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-legacy-aws/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/velero-plugin-for-legacy-aws
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-legacy-aws/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-legacy-aws returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-legacy-aws/contents/go.mod?ref=oadp-1.4 returned 403

**velero-plugin-for-microsoft-azure**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/velero-plugin-for-microsoft-azure
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-microsoft-azure returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/contents/go.mod?ref=oadp-1.4 returned 403

**velero-plugin-for-gcp**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-gcp/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/velero-plugin-for-gcp
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-gcp/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-gcp returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-gcp/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero-plugin-for-gcp/contents/go.mod?ref=oadp-1.4 returned 403

## :construction: Wave 4 — Downstream Controllers (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | — |

**openshift-velero-plugin**
- :warning: API error: GitHub API /repos/openshift/openshift-velero-plugin/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/openshift-velero-plugin
- :warning: API error: GitHub API /repos/openshift/openshift-velero-plugin/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/openshift-velero-plugin returned 403
- :warning: API error: GitHub API /repos/openshift/openshift-velero-plugin/contents/go.mod?ref=oadp-1.4 returned 403

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | — |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-08-07](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | — |

**oadp-must-gather**
- :warning: API error: GitHub API /repos/openshift/oadp-must-gather/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/oadp-must-gather
- :warning: API error: GitHub API /repos/openshift/oadp-must-gather/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/oadp-must-gather returned 403
- :warning: API error: GitHub API /repos/openshift/oadp-must-gather/contents/go.mod?ref=oadp-1.4 returned 403

**oadp-cli**
- :warning: API error: GitHub API /repos/migtools/oadp-cli/pulls?state=open&base=oadp-1.4&per_page=100 returned 403
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/oadp-cli
- :warning: API error: GitHub API /repos/migtools/oadp-cli/contents/go.mod?ref=oadp-1.4 returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/oadp-cli returned 403
- :warning: API error: GitHub API /repos/migtools/oadp-cli/contents/go.mod?ref=oadp-1.4 returned 403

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
