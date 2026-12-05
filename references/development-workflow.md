# Development and continuous improvement

### Plan → Code → Test → Fix

1. Start from the user's entry point. Read the repository instructions and find the code and tests that own the behavior. Write the acceptance check in observable terms. For the cart bug, the empty cart must show a zero subtotal immediately after the last removal, including before a page reload.
2. For FAST, capture that failure and make a focused fix. For STANDARD, trace the affected components and resolve choices that change the outcome. For a todo filter, decide whether switching views keeps the current selection and what appears when the last visible item becomes incomplete.
3. Exercise the same path after editing. Choose additional checks based on the diff. A shared subtotal helper calls for checks at its other callers. A UI state bug calls for an interaction check even if the arithmetic unit tests pass. If the change reads persisted data, run the affected user workflow with a representative fixture from an earlier supported format. For example, check how a completed-items filter handles a saved todo that predates the completion field.
4. If the check fails, use its output to distinguish a product defect from a fixture or environment problem. Change one relevant condition and recheck within the per-issue retry budget. If execution is blocked, identify the missing dependency and the behavior that remains unverified.

For an authorized PR delivery, include the acceptance criteria, observed test results, and remaining risks in the handoff. Continue with the [PR stewardship guide](pr-stewardship.md) through the requested stopping point.

### Deliver → Observe → Learn → Improve

Use feedback already available within the task, such as a reopened bug, a review finding, or a recurring CI failure. Identify what allowed the problem through. Prefer a prevention measure close to the cause. For example, if a shared date fixture drifts at midnight, fix the clock in that fixture and run the affected tests across the date boundary. Bring a proposal to the maintainer if prevention would change team policy. Record the outcome in the existing issue, PR, or handoff as authorized.
