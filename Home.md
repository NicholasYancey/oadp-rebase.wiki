# OADP Rebase Status

[**Rebase Dashboard**](https://oadp-rebasebot.github.io/oadp-rebase/rebase-dashboard/) | [**Dependency Graph**](https://oadp-rebasebot.github.io/oadp-rebase/rebase-dag/) | _Updated automatically by [rebase-status-wiki workflow](https://github.com/oadp-rebasebot/oadp-rebase/actions/workflows/rebase-status-wiki.yaml)_

## [oadp-1.6](Rebase-Status-oadp-1.6)

3/18 repos ready (16%) | 15 error(s)

:white_check_mark: Velero `v1.18.2-rc.2` — all 14 repos aligned

:white_check_mark: No open CVE fix PRs

> Latest PR: [velero #551](https://github.com/openshift/velero/pull/551) Wave 2 · **today**

- :construction: [Wave 2 — Velero Integration (0/1)](Rebase-Status-oadp-1.6#construction-wave-2--velero-integration-01)
- :construction: [Wave 3 — Plugins and Operator (0/7)](Rebase-Status-oadp-1.6#construction-wave-3--plugins-and-operator-07)
- :construction: [Wave 4 — Downstream Controllers (0/4)](Rebase-Status-oadp-1.6#construction-wave-4--downstream-controllers-04)
- :construction: [Wave 5 — Final Dependents (0/3)](Rebase-Status-oadp-1.6#construction-wave-5--final-dependents-03)

**Open rebase PRs:**

- [velero #551](https://github.com/openshift/velero/pull/551) — Wave 2 (2026-07-14)
- [oadp-must-gather #146](https://github.com/openshift/oadp-must-gather/pull/146) — Wave 5 (2026-07-14)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.6*
3/18 repos ready (16%) | 15 error(s)
:white_check_mark: Velero v1.18.2-rc.2 — all 14 repos aligned
:white_check_mark: No open CVE fix PRs

:construction: Waves needing attention:
  • Wave 2 — Velero Integration (0/1)
  • Wave 3 — Plugins and Operator (0/7)
  • Wave 4 — Downstream Controllers (0/4)
  • Wave 5 — Final Dependents (0/3)

:memo: Open rebase PRs:
  • velero #551 — Wave 2 (2026-07-14)
    https://github.com/openshift/velero/pull/551
  • oadp-must-gather #146 — Wave 5 (2026-07-14)
    https://github.com/openshift/oadp-must-gather/pull/146

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.6
```

</details>

## [oadp-1.5](Rebase-Status-oadp-1.5)

1/13 repos ready (7%) | 14 error(s)

:construction: Velero `v1.16.2` — 6/10 repos aligned ([details](Rebase-Status-oadp-1.5#velero-tag-alignment))

:shield: 2 open CVE fix PR(s) — [details](Rebase-Status-oadp-1.5#shield-open-cve-fix-prs-2)

> Latest PR: [oadp-operator #2295](https://github.com/openshift/oadp-operator/pull/2295) Wave 3 · **1 day ago**

- :construction: [Wave 2 — Velero Integration (0/1)](Rebase-Status-oadp-1.5#construction-wave-2--velero-integration-01)
- :construction: [Wave 3 — Plugins and Operator (0/7)](Rebase-Status-oadp-1.5#construction-wave-3--plugins-and-operator-07)
- :construction: [Wave 4 — Downstream Controllers (0/2)](Rebase-Status-oadp-1.5#construction-wave-4--downstream-controllers-02)
- :construction: [Wave 5 — Final Dependents (0/2)](Rebase-Status-oadp-1.5#construction-wave-5--final-dependents-02)

**Open rebase PRs:**

- [velero #544](https://github.com/openshift/velero/pull/544) — Wave 2 (2026-07-13)
- [hypershift-oadp-plugin #283](https://github.com/openshift/hypershift-oadp-plugin/pull/283) — Wave 3 (2026-06-30)
- [oadp-operator #2295](https://github.com/openshift/oadp-operator/pull/2295) — Wave 3 (2026-07-13)
- [velero-plugin-for-microsoft-azure #139](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/139) — Wave 3 (2026-06-30)
- [velero-plugin-for-gcp #135](https://github.com/openshift/velero-plugin-for-gcp/pull/135) — Wave 3 (2026-06-30)
- [oadp-non-admin #355](https://github.com/migtools/oadp-non-admin/pull/355) — Wave 4 (2026-06-30)
- [openshift-velero-plugin #428](https://github.com/openshift/openshift-velero-plugin/pull/428) — Wave 4 (2026-07-02)
- [oadp-must-gather #132](https://github.com/openshift/oadp-must-gather/pull/132) — Wave 5 (2026-07-06)
- [oadp-cli #228](https://github.com/migtools/oadp-cli/pull/228) — Wave 5 (2026-07-07)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.5*
1/13 repos ready (7%) | 14 error(s)
:construction: Velero v1.16.2 — 6/10 repos aligned
:shield: 2 open CVE fix PR(s)
  • openshift/velero #544 — Fix CVE-2026-34986
    https://github.com/openshift/velero/pull/544
  • openshift/oadp-operator #2295 — Fix CVE-2026-34986
    https://github.com/openshift/oadp-operator/pull/2295

:construction: Waves needing attention:
  • Wave 2 — Velero Integration (0/1)
  • Wave 3 — Plugins and Operator (0/7)
  • Wave 4 — Downstream Controllers (0/2)
  • Wave 5 — Final Dependents (0/2)

:memo: Open rebase PRs:
  • velero #544 — Wave 2 (2026-07-13)
    https://github.com/openshift/velero/pull/544
  • hypershift-oadp-plugin #283 — Wave 3 (2026-06-30)
    https://github.com/openshift/hypershift-oadp-plugin/pull/283
  • oadp-operator #2295 — Wave 3 (2026-07-13)
    https://github.com/openshift/oadp-operator/pull/2295
  • velero-plugin-for-microsoft-azure #139 — Wave 3 (2026-06-30)
    https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/139
  • velero-plugin-for-gcp #135 — Wave 3 (2026-06-30)
    https://github.com/openshift/velero-plugin-for-gcp/pull/135
  • oadp-non-admin #355 — Wave 4 (2026-06-30)
    https://github.com/migtools/oadp-non-admin/pull/355
  • openshift-velero-plugin #428 — Wave 4 (2026-07-02)
    https://github.com/openshift/openshift-velero-plugin/pull/428
  • oadp-must-gather #132 — Wave 5 (2026-07-06)
    https://github.com/openshift/oadp-must-gather/pull/132
  • oadp-cli #228 — Wave 5 (2026-07-07)
    https://github.com/migtools/oadp-cli/pull/228

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.5
```

</details>

## [oadp-1.4](Rebase-Status-oadp-1.4)

4/11 repos ready (36%) | 9 error(s) | 1 warning(s)

:white_check_mark: Velero `v1.14.0` — all 7 repos aligned

:shield: 4 open CVE fix PR(s) — [details](Rebase-Status-oadp-1.4#shield-open-cve-fix-prs-4)

> Latest PR: [oadp-must-gather #143](https://github.com/openshift/oadp-must-gather/pull/143) Wave 5 · **1 day ago**

- :construction: [Wave 3 — Plugins and Operator (1/6)](Rebase-Status-oadp-1.4#construction-wave-3--plugins-and-operator-16)
- :construction: [Wave 5 — Final Dependents (0/2)](Rebase-Status-oadp-1.4#construction-wave-5--final-dependents-02)

**Open rebase PRs:**

- [kopia #40](https://github.com/migtools/kopia/pull/40) — Wave 1 (2026-07-13)
- [velero #543](https://github.com/openshift/velero/pull/543) — Wave 2 (2026-07-13)
- [oadp-operator #2277](https://github.com/openshift/oadp-operator/pull/2277) — Wave 3 (2026-07-02)
- [velero-plugin-for-aws #155](https://github.com/openshift/velero-plugin-for-aws/pull/155) — Wave 3 (2026-07-08)
- [velero-plugin-for-gcp #153](https://github.com/openshift/velero-plugin-for-gcp/pull/153) — Wave 3 (2026-07-13)
- [oadp-must-gather #143](https://github.com/openshift/oadp-must-gather/pull/143) — Wave 5 (2026-07-13)
- [oadp-cli #227](https://github.com/migtools/oadp-cli/pull/227) — Wave 5 (2026-07-07)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.4*
4/11 repos ready (36%) | 9 error(s) | 1 warning(s)
:white_check_mark: Velero v1.14.0 — all 7 repos aligned
:shield: 4 open CVE fix PR(s)
  • migtools/kopia #40 — Fix CVE-2026-34986
    https://github.com/migtools/kopia/pull/40
  • openshift/velero #543 — Fix CVE-2026-34986
    https://github.com/openshift/velero/pull/543
  • openshift/velero-plugin-for-gcp #153 — Fix CVE-2026-29181
    https://github.com/openshift/velero-plugin-for-gcp/pull/153
  • openshift/oadp-must-gather #143 — Fix CVE-2026-29181
    https://github.com/openshift/oadp-must-gather/pull/143

:construction: Waves needing attention:
  • Wave 3 — Plugins and Operator (1/6)
  • Wave 5 — Final Dependents (0/2)

:memo: Open rebase PRs:
  • kopia #40 — Wave 1 (2026-07-13)
    https://github.com/migtools/kopia/pull/40
  • velero #543 — Wave 2 (2026-07-13)
    https://github.com/openshift/velero/pull/543
  • oadp-operator #2277 — Wave 3 (2026-07-02)
    https://github.com/openshift/oadp-operator/pull/2277
  • velero-plugin-for-aws #155 — Wave 3 (2026-07-08)
    https://github.com/openshift/velero-plugin-for-aws/pull/155
  • velero-plugin-for-gcp #153 — Wave 3 (2026-07-13)
    https://github.com/openshift/velero-plugin-for-gcp/pull/153
  • oadp-must-gather #143 — Wave 5 (2026-07-13)
    https://github.com/openshift/oadp-must-gather/pull/143
  • oadp-cli #227 — Wave 5 (2026-07-07)
    https://github.com/migtools/oadp-cli/pull/227

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.4
```

</details>

## [oadp-1.3](Rebase-Status-oadp-1.3)

7/9 repos ready (77%) | 3 error(s)

:white_check_mark: Velero `v1.12.4` — all 7 repos aligned

:shield: 1 open CVE fix PR(s) — [details](Rebase-Status-oadp-1.3#shield-open-cve-fix-prs-1)

> Latest PR: [oadp-must-gather #147](https://github.com/openshift/oadp-must-gather/pull/147) Wave 5 · **today**

- :construction: [Wave 3 — Plugins and Operator (4/5)](Rebase-Status-oadp-1.3#construction-wave-3--plugins-and-operator-45)
- :construction: [Wave 5 — Final Dependents (0/1)](Rebase-Status-oadp-1.3#construction-wave-5--final-dependents-01)

**Open rebase PRs:**

- [openshift-velero-plugin #441](https://github.com/openshift/openshift-velero-plugin/pull/441) — Wave 4 (2026-07-14)
- [oadp-must-gather #147](https://github.com/openshift/oadp-must-gather/pull/147) — Wave 5 (2026-07-14)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.3*
7/9 repos ready (77%) | 3 error(s)
:white_check_mark: Velero v1.12.4 — all 7 repos aligned
:shield: 1 open CVE fix PR(s)
  • openshift/openshift-velero-plugin #441 — Fix 6 CVEs (CVE-2024-41110, CVE-2026-34986, CVE-2025-52881, ...)
    https://github.com/openshift/openshift-velero-plugin/pull/441

:construction: Waves needing attention:
  • Wave 3 — Plugins and Operator (4/5)
  • Wave 5 — Final Dependents (0/1)

:memo: Open rebase PRs:
  • openshift-velero-plugin #441 — Wave 4 (2026-07-14)
    https://github.com/openshift/openshift-velero-plugin/pull/441
  • oadp-must-gather #147 — Wave 5 (2026-07-14)
    https://github.com/openshift/oadp-must-gather/pull/147

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.3
```

</details>

