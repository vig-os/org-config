---
type: issue
state: open
created: 2026-12-14T22:54:59Z
updated: 2026-12-14T22:55:40Z
author: vig-os-org-config[bot]
author_url: https://github.com/vig-os-org-config[bot]
url: https://github.com/vig-os/org-config/issues/366
comments: 2
labels: drift, critical
assignees: none
milestone: none
projects: none
parent: none
children: none
synced: 2026-12-15T21:19:33.008Z
---

# [Issue 366]: [Drift: repository[name="qx"]](https://github.com/vig-os/org-config/issues/366)

<!-- drift-fingerprint: 3bbd7acae9883199 -->
## Drift detected: `repository[name="qx"]`

- **Organization:** `vig-os`
- **Change type:** `change`
- **Last observed:** 2026-12-14 22:55 UTC

The live GitHub state diverges from the committed Otterdog config. This is **issue-only** (ADR-0002): nothing is auto-reverted — a human decides whether to revert the change or adopt it into config, then closes this issue (it also closes automatically once the divergence is resolved).

<details><summary>Plan diff</summary>

```text
  ~ repository[name="qx"] {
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

