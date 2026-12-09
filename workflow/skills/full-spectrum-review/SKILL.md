---
name: full-spectrum-review
description: Sweep a committed change with six fresh read-only agents, each hunting one family of bugs, then confirm or refute their candidates with one fresh verifier. Use when the operator asks for a full-spectrum or multi-lens review of a branch, range, PR, or work item; not as a replacement for inner, outer, or delivery gates.
metadata:
  opencode/autoinvoke: true
---

# Full Spectrum Review

A general-purpose review tends to find the same obvious issues every time and
miss whole classes of bugs. This sweep spreads coverage on purpose: six agents
each investigate one bug family from `lenses.md` in depth, then one fresh
verifier confirms or refutes what they found, using disposable probes where
source alone cannot settle a candidate.

It is an optional, advisory sweep. It adds no required stage and does not
replace or satisfy inner, outer, or delivery review. The invoking agent
coordinates and does not judge findings itself unless it acts as the verifier
under Verification.

Use it when the operator selects it for a committed branch, range, PR, or work
item, typically after the required gates or as extra challenger evidence for
`review-pr` or `review-delivery`. Do not use it for specs or uncommitted work,
as a gate, or because another phase thinks more review might help.

## Authorities and scope

Resolve this skill's real package directory first when it was discovered
through a link; relative paths below use that target, not the discovery-link
directory.

Read `../../references/KERNEL.md`, `../../references/WORKFLOW.md`,
`../../references/REVIEW.md`, and `../../references/TESTING.md`, plus
repository instructions and the adapter. Resolve profiles through
`../../HOST.local.md` when present; load `../../references/FRONTEND.md` only
for UI scope. Stop if an applicable authority is unavailable.

The operator's selection authorizes a bounded fan-out for each named target:
one agent per selected lens and one verifier, each launched once, plus one
recovery launch per unavailable agent under `REVIEW.md`. Subscription usage
needs no further approval; metered usage needs its spend bound first. Another
phase cannot select this skill on the operator's behalf, and a re-run needs a
new operator selection. Anything beyond that stays gated by `KERNEL.md`.

## Inputs

- **Target id:** a short slug that names the output folder, such as `pr123`.
- **Checkout, base, and tip:** freeze them before dispatch. For a local branch,
  use a clean committed tip and the base from repository instructions, or an
  explicitly selected range. For a PR, read its base and head SHAs with
  read-only commands and follow `review-pr`'s checkout rule: the coordinator
  alone makes the head readable in the clean checkout or a review worktree it
  owns. Every agent reviews the same `git diff <merge-base>...<tip>`.
- **Goal:** a file holding the raw goal and acceptance, such as the PR
  description and linked issue acceptance, or the work item's ask and
  acceptance. Leave out prior review findings and verdicts.

Keep source, repository, and tracker state read-only throughout. Default to all
six lenses; the operator may select a subset or add one. A repository may add
lenses through its adapter or review guidance; include them only when the
operator or adapter selects them.

Run one target at a time on a machine. A target already runs six agents in
parallel and then a verifier that runs tests; overlapping targets overload a
workstation. Queue further targets. The driver refuses to launch while another
target holds its lock; the operator may give a run its own `FSR_LOCK` path to
run targets concurrently on a machine that can carry them.

## Profiles and routes

Resolve one profile for the lens agents and the verifier: a current-session
operator choice, then a full-spectrum preference in `HOST.local.md`, otherwise
the invoking host's profile. Resolve it to an exact host, model, and effort
through the adapter's catalog, and launch through a capability that host
supports:

- **Native route:** the profile belongs to the invoking host, and that host can
  launch isolated agents with the profile's model and effort, as
  `HOST.local.md` records.
- **CLI route:** a Codex profile otherwise, for example from Claude Code, or
  from Codex when native subagents are unavailable or headless work is
  requested. Use this skill's `scripts/run.sh all` from a shell that can run the
  Codex CLI with network access.
- **Other CLI:** a profile on another host gets the prepared prompts through
  that host's fresh-context CLI shape in `HOST.local.md`.

If no route can launch the selected profile, report that limitation instead of
substituting another profile.

The CLI route freezes and checks the target, writes each prompt, launches the
lens agents in parallel in Codex's `read-only` sandbox, then one verifier in
`workspace-write` so its probes can run, and records each thread id, final
report, and exit status. Pass the profile's model and effort with `-m` and
`-e`; the script never falls back to the CLI's default model. A target takes
several minutes or more, so run it as a background command where the host
supports one. `scripts/run.sh -h` lists the options, including `-o` for the
output folder and `-l` for lens selection.

When the operator selects more than one configured profile, alternate them
across lenses; differing models often notice different things. The verifier
keeps the single resolved profile. On the CLI route, pass the lens profiles
with `-L "host:model:effort ..."` (host `codex` or `claude`), assigned
round-robin in lens order; Claude lenses run through `HOST.local.md`'s Claude
CLI shape with read-only tools only. Without `-L`, every lens uses `-m` and
`-e` on Codex. Relaunch a lens with its original profile from `run.log`, passed
through `-L`.

For the native route, `scripts/run.sh lenses -p` writes one
`lens-<n>.prompt.md` per lens and launches nothing. Give each prompt to one
fresh agent with no inherited conversation history; the prompt is the whole
payload. Save each final report as `lens-<n>.md` in the output folder. Then
`scripts/run.sh verify -p` writes `verifier.prompt.md` from those reports;
launch the verifier the same way and save its report as `REPORT.md`. The
prompts carry the read-only rules; the verifier needs a context that can run
disposable checks. If a native agent's isolation cannot be confirmed, use a CLI
process instead.

## Lens agents

Each lens agent starts fresh, with no planning, implementation, prior-review,
or other-lens history. Its prompt carries the frozen target, the goal path,
resolved authority paths, `risk-grid.md` without its Action section, and the
`lenses.md` preamble with only its own section. It reads the whole diff, opens the changed files its lens
can reach, and traces past the diff into callers, consumers, data, and
configuration. It stays inside its lens, noting at most a one-line pointer for
anything critical outside it. It may run narrow read-only checks under
`KERNEL.md`, follows the repository's sensitive-data rules, and does not read
existing PR comments or bot reviews.

Each returns, without a verdict:

- **Candidates:** `path:line | trigger (concrete input or state) | consequence |
  evidence (ran, traced, or inferred) | likelihood and impact`, rated with the
  level names in this skill's `risk-grid.md`. The verifier scores them.
- **Checked and clear:** the lens prompts it applied and found clean, one line
  each.
- **Unproven:** material mechanisms it could not confirm, with the cheapest
  check that would settle each.
- **Questions:** `path:line | question | why it matters`, unrated, for a prompt
  the lens raises as a question for the operator or author, such as whether the
  change is worth building as built.

## Verification

Collect every lens report on the unchanged tip. Then launch one fresh verifier
with no author or lens conversation history. It receives the frozen target,
goal, authority paths, and every candidate, unproven item, and question with
the lens that raised it.

The verifier merges duplicates, then tries to refute each candidate at the real
boundary: reach the trigger from a supported entry point, check guards
elsewhere, and run the narrowest decisive check when source alone cannot settle
it. Disposable probes are what make its findings trustworthy; it prefers one to
tracing alone when the probe is cheap. Probes stay untracked and are removed,
leaving the checkout clean at the tip.

`REVIEW.md`'s candidate admission rules are the first filter, so pre-existing
unrelated defects, speculation, authorized behavior, and preference drop out.
The verifier then scores each surviving finding on `risk-grid.md`: its
likelihood in normal production use and its impact give a score from 1 to 10,
which sets the recommended action.

- **7–10:** blocking.
- **4–6:** fix if cheap, otherwise document.
- **1–3:** note, or document as an accepted trade-off.

Three kinds of finding block whatever their score: Critical impact that is at
least Unlikely, unmet acceptance, and an unauthorized contract or scope change.
A question for the operator or author, such as whether the change is worth
building as built, gets no score; the verifier carries each lens question
through after the scored findings with the action `discuss`, unless it turns
out to be a defect or an unauthorized scope change. A residual item that
`REVIEW.md` holds on (acceptance or tracked policy requires the proof, or merge
would accept an unmitigated fail-open material risk) also gets no score; the
verifier lists it under Proof with the action `hold`.

When the conversation already has that independence, such as a coworker PR
with no authorship history here, it may act as the verifier instead of
launching one; `scripts/run.sh verify -p` still assembles the lens reports.

## Output

The output folder defaults to
`${TMPDIR:-/tmp}/full-spectrum-review/<id>-<first 12 of tip>`. Pass `-o` to keep
it with the work item's evidence, and the same `-o` to every stage. It holds
`GOAL.md`, `lens-<n>.prompt.md`, `lens-<n>.md`, `verifier.prompt.md`, and
`REPORT.md`, plus the CLI route's `*.jsonl`, `*.stderr`, `*.thread`, and
`run.log`. These are scratch under `PLANNING.md`; keep the findings, target,
and profile in the existing evidence owner.

`REPORT.md` contains:

1. **Target:** base, tip, lenses run, and any agent that was unavailable.
2. **Findings:** blocking findings first, then highest grid score, as
   `[score likelihood×impact] path:line | lens | issue | trigger | impact | fix |
   action`, or `none found`. The score is the grid's 1–10 value and the levels
   are its names, for example `[7 Possible×Major]`. The action is `blocking`,
   `fix if cheap`, or `note`; read it from the action column, since an override
   can block a low score.
   Questions follow as `[question] path:line | lens | question | trigger |
   impact | options | discuss`.
3. **Refuted:** each dropped candidate with a one-line reason, so false
   positives stay visible.
4. **Proof:** checks run with their results, then residual proof with the exact
   check and owner, with the action `hold` on any item `REVIEW.md` holds on.
5. **Lens coverage:** one line per lens noting what it cleared.

The CLI route always checks the checkout after the verifier, even when no
report came back, and appends that state to `REPORT.md`. It exits non-zero
when a lens or the verifier returned nothing (relaunch that lens once with
`lenses -l <n>`, then run `verify`) or when the verifier left the checkout
dirty or moved HEAD. Inspect a dirty checkout and remove only the run's own
probe files. After a native verifier, check `git status` yourself.

## Using the result

The report is challenger evidence, never a verdict. Its actions are
recommendations; the owner of the consuming review validates and calibrates
every item.

- **`review-pr`:** the lead reads the report after its own blind discovery, as
  it reads challenger reports, then validates each item at the real boundary
  and assigns the merge action. A verifier probe can serve as the falsifying
  check when it is decisive. The sweep adds to that skill's challenger topology
  and does not replace it.
- **`review-delivery`:** give the report to the delivery lead after the blind
  reports on the unchanged candidate are collected. The lead owns the verdict.
- **Own-work gates:** the sweep never satisfies inner, outer, or delivery
  review. Do not show it to any reviewer's initial blind pass. Return confirmed
  findings to the change's author; fixes follow the ordinary own-work route
  back to the same reviewers.

Apply any operator finding-calibration preference before presenting findings.
The operator may select a re-run of the lenses a fix touches.

When a later review by a teammate or tool catches a bug class this sweep missed,
propose to the operator an entry in the repository's curated review lessons or
a new prompt for the matching lens in `lenses.md`.

## Cost

- Seven fresh agent runs per target by default (six lenses and the verifier),
  at the selected effort, plus the verifier's focused tests.
- At xhigh effort a target takes about ten minutes, longer under load.
- Six parallel agents and a test-running verifier load a workstation heavily,
  which is why targets run one at a time.

## Credit

Adapted from Bryan Walsh's `full-spectrum-review` skill (shared Nov 3, 2026)
and risk grid (Oct 15, 2026). `lenses.md` is his text except one added lens 6
prompt; `risk-grid.md` is his text. The CLI runner, routes, verifier probe and
post-check rules were added here.
