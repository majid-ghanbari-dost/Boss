# دستور کوتاه برای مدیر پروژه

Read and execute only `docs/messages/M-043.md` from `majid-ghanbari-dost/Kandoo` main.

Dispatch exactly two agent triggers:
1. PHP-B: finish PR #56 by merging current PHP main into its branch, resolving conflicts, pushing a fresh non-`[skip ci]` head, and obtaining green checks. Do not merge.
2. C-HOLOO: continue PR #129 by merging current Kandoo main into its branch, committing the required step-17 diagnostics under `docs/evidence/<sha7>/diagnostics/`, running the audit, and reporting the root cause from the committed evidence. Do not weaken the gate or merge.

Trigger no other agent. Reconcile stale/superseded PRs separately without expanding agent scope. Report as R-044 with exact head SHAs, CI URLs/results, evidence paths, blockers, and the next action. Keep the executive handoff updated.
