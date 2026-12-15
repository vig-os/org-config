---
type: issue
state: open
created: 2026-12-14T22:55:00Z
updated: 2026-12-14T22:55:42Z
author: vig-os-org-config[bot]
author_url: https://github.com/vig-os-org-config[bot]
url: https://github.com/vig-os/org-config/issues/367
comments: 2
labels: drift, critical
assignees: none
milestone: none
projects: none
parent: none
children: none
synced: 2026-12-15T21:19:32.457Z
---

# [Issue 367]: [Drift: repository[name="nvd-mirror"]](https://github.com/vig-os/org-config/issues/367)

<!-- drift-fingerprint: 80744d211f4c3fa4 -->
## Drift detected: `repository[name="nvd-mirror"]`

- **Organization:** `vig-os`
- **Change type:** `change`
- **Last observed:** 2026-12-14 22:55 UTC

The live GitHub state diverges from the committed Otterdog config. This is **issue-only** (ADR-0002): nothing is auto-reverted — a human decides whether to revert the change or adopt it into config, then closes this issue (it also closes automatically once the divergence is resolved).

<details><summary>Plan diff</summary>

```text
  ~ repository[name="nvd-mirror"] {
    ~ dependabot_alerts_enabled = false -> true
  ~ }
```

</details>
---

# [Comment #1]() by [vig-os-org-config[bot]]()

_Posted on December 14, 2026 at 10:55 PM_

Drift still present as of 2026-12-14 22:55 UTC. Refreshed the report above.

---

# [Comment #2]() by [vig-os-org-config[bot]]()

_Posted on December 14, 2026 at 10:55 PM_

Drift still present as of 2026-12-14 22:55 UTC. Refreshed the report above.

