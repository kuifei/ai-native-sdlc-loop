# Three ways to use the loop

These scenarios illustrate what to check. Actual results come from the target repository.

### FAST · Shopping cart bug

“Removing the last item leaves the old subtotal on screen. Fix it.”

Add one item through the cart interface and remove it. Observe the empty cart and displayed subtotal together. Trace the stale value, fix its source, and rerun the same interaction. Report the observed subtotal and the regression test result.

### STANDARD · Todo app feature

“Add a filter that shows only completed todos.”

Agree on how the filter behaves when no items match. Use a list with one open and one completed item. Check the initial list, enable the filter, then mark the remaining visible item incomplete. Verify the empty state and that switching back restores both items. Keep persistence and unrelated list changes outside the feature unless requested.

### STEWARD · Existing PR with failing CI

“Investigate the failing date test on PR #42. You may push a fix to its branch.”

Read the failing assertion and check the head SHA. If timezone conversion is implicated, run the same test with the CI timezone and a fixed date near midnight. After a verified fix, push to the authorized branch and inspect CI for the new SHA. Report the job outcome and any open review. Merge requires its own authorization.
