# Following an open pull request

### Review → CI → Feedback → Fix → Recheck

1. Confirm the PR number, base, head SHA, and authorized actions. Read the diff and unresolved threads. Check which jobs and approvals the repository actually requires.
2. Inspect the first meaningful error in a failed job. Check whether it belongs to the current head. Distinguish a failing assertion from a runner outage or a pending job. A rerun makes sense when evidence points to a transient failure.
3. Compare each review finding with the current diff and acceptance criteria. Fix a confirmed regression. For conflicting requests or a change in product behavior, summarize the choice for the owner. Treat stale feedback as stale only after checking the code.
4. Run the relevant local checks. After an authorized push, refresh the head SHA and follow the required jobs for that revision. A successful run on an older commit cannot establish readiness for a newer one.
5. Hand off the head SHA, local and CI results, open threads, and any owner action. Report whether the PR is ready for review, awaiting CI, blocked, or merged according to what the host shows. Merge and deployment each require authorization.

For a local-only request, finish after the local evidence and identify which remote checks still apply. If following CI is in scope, a pending job calls for checking its status within the agreed window. Reading status does not consume a retry. A corrective attempt or job rerun does. Track at most three retries for the same underlying issue, then report what changed on each attempt and what would unblock it.
