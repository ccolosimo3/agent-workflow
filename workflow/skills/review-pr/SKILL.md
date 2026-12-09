---
name: review-pr
description: Review someone else's pull request through evidence-first discovery, proportionate independent challenge, and human-facing action calibration. Use for coworker PR review; not for the operator's own implementation gate.
metadata:
  opencode/autoinvoke: true
---

# Review PR

Run the review in this conversation. The invoking agent is the lead reviewer;
independent helpers challenge evidence but do not own the verdict or final message.
Keep the invoking host, model, and reasoning/effort for the lead and all helpers
unless the operator explicitly selects otherwise. Helpers inherit the profile,
not the lead's conversation history.

## Authorities

Resolve this skill’s real package directory first when it was discovered through a link; relative paths below use that target, not the discovery-link directory.

Read `../../references/KERNEL.md`, `../../references/WORKFLOW.md`,
`../../references/REVIEW.md`, and `../../references/TESTING.md`; load
`../../references/FRONTEND.md` only for UI scope. Then read repository
instructions and the applicable repo adapter. Stop if an authority is missing.

## Freeze and map

Keep GitHub read-only. Inspect the linked issue and PR claims, checks, automated
review exclusions, and exact base/head SHAs, but defer existing comment content
until independent discovery finishes. Use the clean repository-root checkout by
default; create a review worktree only when existing work or incompatible tooling
requires it. Never stash, reset, or clean user work. Freeze the base/head SHAs and
their merge-base before local proof. Review the effective merge-base-to-head
change (`git diff <base-sha>...<head-sha>`), not the accumulated per-commit patch
series or a direct comparison of diverged branch tips. Reconcile the changed-file
set and relevant hunks with GitHub's current PR files/diff view. If sources
disagree, check for moved refs or incomplete diff output and disclose any
unresolved coverage; do not silently combine incompatible ranges.

Map the behavior before/after, acceptance, material risk surfaces, changed tests,
and affected producer/consumer, contract, state/lifecycle, migration,
deployment/CI, and rollout seams. Choose the smallest review topology that fits:

- **Compact:** one cohesive low-risk behavior with no material contract,
  auth/security, persistence/migration, lifecycle/concurrency, cross-system,
  deployment-topology, or shared tooling boundary. Review directly.
- **Standard:** any non-compact cohesive PR. Use one blind challenger.
- **Large:** at least two independent material risk surfaces that need different
  traces. Use one blind challenger and only the bounded specialists justified by
  that map, never more than three helpers total.

File count alone selects nothing. If compact eligibility is uncertain, use
standard.

## Discover and challenge

The lead applies `REVIEW.md`'s required investigation, shared audits, candidate
admission, and severity rules to the entire frozen diff. Open every changed file
around each change, trace affected consumers, and run only risk-selected proof.

For standard/large work, give the fresh challenger only the checkout, frozen
range, raw ask/acceptance, authority paths, and any one assigned command. Do not
expose lead candidates, clean conclusions, or prior comments. Ask it to return:

```text
Risk map and paths traced
Candidates: scenario | PR relevance | consequence | evidence/counterevidence
Important claims still needing proof
Material verified-clean conclusions
Residual checks
```

Specialists receive one bounded independent question, not the whole PR or a
shared seam. The lead alone owns checkout changes, GitHub reads, services,
dependencies, broad gates, candidate validation, and final synthesis. Unassigned
helpers stay read-only and do not issue verdicts or severity.

If the host cannot create or resume the required challenger, continue the lead
review, disclose the degraded topology, and do not claim challenger convergence.
Do not abandon useful code/history evidence or repeatedly retry the same missing
capability.

After blind discovery, give the same challenger the combined candidates and
important clean conclusions. Ask it to refute blockers and material clean claims
at the actual operation boundary, challenge one potentially missed seam, and name
the narrowest decisive proof for disagreements. Reconcile
against the code, history, and real boundary; agreement is not evidence. Continue
only while an exchange changes a material candidate, counterexample, or proof.
One unchanged exchange establishes convergence.

When the operator has selected a `full-spectrum-review` sweep for this PR,
read its report as extra challenger evidence only after the lead's own blind
discovery, and validate and calibrate every item. It does not count toward the
helper cap.

Before raising a material defect that would change the recommendation, run the
smallest practical local check that could falsify it, even when source tracing
looks conclusive; reuse existing decisive evidence. Keep any new proof disposable
and untracked, state the discriminating expected outcome before running it, and
compare base and tip when causality matters. If no practical local check can
settle the finding or the check needs gated access, keep the supported finding
and state any material remaining uncertainty and what would settle it. Do not
modify tracked code or dependencies, prototype a fix, or rerun broad verification
for reassurance.

Then read existing comments and each relevant review thread in full, including
replies, deduplicate them, recheck the live PR base/head and effective diff, and
review any change that can invalidate evidence. Treat each prior finding as
fixed in code, still open, or settled by an authorized decision accepting or
deferring its scope or risk. Thread resolution alone proves no fix. Unchanged
code alone does not reopen a settled item; reopen it only for a change affecting
it, an applicable requirement the decision cannot waive, or new material
evidence such as a concrete counterexample to the decision's premise, and
explain why. Do not repeat a broad pass without new evidence, a changed tip, or
a named unanswered question.

## Calibrate for the operator

Discovery and `REVIEW.md` severity stay as strict as own-work review; severity
alone does not choose the merge action here. After evidence converges, calibrate
each action to the supported trigger, frequency and exposure, relevance to the
reviewed range or unmet acceptance, and consequence in supported configurations,
including recovery and aggregate impact at realistic scale. A confirmed defect
alone does not justify blocking. Infrequent defects with low practical
consequences should normally be suggestions or omitted when acceptance and
applicable authority are satisfied. Rare triggers can still justify blocking
when consequences are serious; a credible risk needs a supported path to harm,
not merely an imaginable one. A reproduced intermediate failure or synthetic
counterexample alone does not settle product reachability or merge action. When
revising an action, distinguish new evidence from a changed risk judgment. Assign
each surviving item one action:

- **Request changes:** confirmed defect with meaningful practical harm; unmet
  acceptance or required policy; credible material security, permission, data,
  migration, contract, or deployment risk; or required proof whose absence leaves
  a credible material regression surface.
- **Discuss:** product, intent, or team-policy ambiguity that changes the merge
  decision; state the exact question and both outcomes.
- **Suggestion:** objective non-blocking improvement, including a confirmed
  infrequent, low-consequence defect, when acceptance and applicable authority
  are satisfied. State a real defect plainly, with its trigger and consequence.
- **Nit:** introduced, objective, low-consequence detail without behavioral or
  contract impact.
- **Reject privately:** stale, duplicate, pre-existing, unsupported,
  speculative, authorized, or personal-preference candidates.

Missing ideal tests are not automatically blocking. Name the durable regression
and consequence, credit equivalent existing or practical manual proof, and ask
for only the smallest proportionate coverage. Never downgrade a confirmed
material defect merely for diplomacy.

Return a concise review with a recommendation (`approve`, `comment`, `request
changes`, or `hold for <answer/proof>`), actionable findings ordered by merge
action, verification actually performed, and material remaining proof or decisions.
For each requested change, explain the supported trigger, practical consequence,
relevance to the reviewed range, decisive evidence and limits, and smallest
required outcome. Summarize verification by behavior and actual boundary; this
review is the verification record, so give any exact commands the repository
requires in that summary. Name the smallest remaining check that could change
the recommendation; keep required post-merge proof explicit. Include rejected
candidates only when needed to explain the recommendation or reconcile prior
feedback; otherwise omit them unless requested.

Do not post, approve, request changes, comment, commit, push, or patch the
author's branch without a separate operator request and approval.
