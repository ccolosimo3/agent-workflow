# Agent Workflow V2

Agent Workflow V2 is a portable, risk-proportionate coding workflow for Codex,
Claude, Cursor, and OpenCode. It keeps one shared set of planning, testing, and
review authorities while letting each user choose their hosts, models, and outer
review policy.

The package is installed once at a stable user-level path and exposed through
each host's skill or command discovery. Users may keep it on-demand or add one
persistent kernel route for always-on use. Repository adapters keep project
facts separate from the portable workflow.

## Workflow

```text
plan -> explore/spike when needed -> spec -> spec review
     -> implementation -> implementation review -> complete
```

Planning and implementation normally continue in the same task for a bounded
item; broader programs can delegate execution. Inner review is part of formal
spec and implementation completion and always starts fresh. Outer review is
configurable as `broad`, `selective` (default), or `by-request`. Coworker PR review
uses `review-pr` and the same canonical review authority with human-facing calibration.

Use `review-delivery` for an explicitly selected review of a complete integrated
delivery, with risk-selected independent challenge. It reuses the same review
standards and leaves ordinary inner/outer gates intact; it adds no required stage.

Use `full-spectrum-review` for an operator-selected, advisory multi-lens sweep of
a committed change; it never replaces inner, outer, or delivery review.

## Package

- `references/` — portable kernel, workflow, planning, testing, and review
  authorities, plus the optional completion-receipt contract;
- `skills/` — natural-language workflow entrypoints, internal review controls,
  compact advisory guidance, and focused explanation utilities;
- `templates/` — user host and repository adapters plus PR-body shape;
- `docs/SETUP.md` — installation, host configuration, and uninstall guidance.
- `THIRD_PARTY_NOTICES.md` — attribution for adapted third-party guidance.

Skills resolve shared files relative to this package. Keep one canonical local
checkout and expose its skills through links or configured discovery paths rather
than maintaining copied folders.

Completion receipts are disabled by default and require explicit opt-in to a
private user-level store. When enabled, eligible terminal work projects its
existing completion evidence into a small local self-report with attributed
completed reviews; later outcomes use annotations. Receipts never certify or
block work. See `references/RECEIPTS.md`.

Clear ordinary language can select the matching user-facing workflow entrypoint,
while setup and review-control skills remain explicit/internal. The
`typescript-engineering`, `technical-writing`, `blast-radius`, `how`, `why`, and
`show-me` may be selected automatically when their narrow descriptions match.
`bro` and `align` are explicit operator utilities. Use `align` to check the agent's
understanding of your goal, underlying problem, and material assumptions.
Skill discovery cannot manufacture operator intent, expand scope, chain phases,
grant authority, or claim fresh-context independence.

## Start

1. Put this package at one stable path; the default is
   `~/.agents/workflow`.
2. Ask an existing agent to read `skills/setup-workflow/SKILL.md` by path and run
   its read-only capability and collision audit.
3. Setup briefly explains the workflow and proposes settings using your current
   confirmed host/model profile: `on-demand` for a trial or `always-on` for daily
   use, with `selective` outer review after inner approval. Answer only missing
   choices; advanced options can wait and existing preferences are preserved.
4. Review and approve setup's exact activation, discovery, adapter, and
   replacement preview.
5. Let setup verify automatic advisory and user-facing discovery, control-plane
   entrypoints that owning phases can invoke by name but description matching
   cannot select, and shared references without a model call, plus
   the persistent kernel only in always-on mode; then add a short repository
   adapter from `templates/repo-adapter.md` if wanted.
6. Open a fresh session and request the wanted work naturally or invoke its
   entrypoint explicitly.

See [setup and uninstall](docs/SETUP.md) for host-specific details.

An approved replacement cutover points host discovery only to the canonical
installation. Superseded workflow registrations do not remain active after the
operator validates and finalizes cutover.

Switching modes changes only V2-owned persistent kernel routes and the matching
activation/kernel records in `HOST.local.md`. The package, explicit entrypoints,
other preferences, and repository setup remain in place.
