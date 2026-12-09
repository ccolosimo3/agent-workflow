# Full Spectrum Review Lenses

Your lens section below is your whole assignment. The lists are hunting prompts, not checklists to fill: apply the ones the
changed behavior can reach, follow a lead past the diff, and drop the rest.

Every lens also asks: what would a reviewer with different habits notice here
that a general pass skims over?

## 1. State, data, and concurrency

Find ways the change leaves stored or shared state wrong.

- Partial writes: a multi-step write with no transaction, or a side effect
  (email, payment, queue message) sent before the write that it depends on
  commits.
- Repeat delivery: retries, webhook redelivery, job re-run, or a replayed
  message applying a write twice. Check idempotency keys and unique constraints.
- Races: concurrent requests, workers, or devices touching the same row; read
  then write without a lock or version check; lost updates.
- Client runtime state: effect dependencies and stale closures, effects and
  listeners or timers without cleanup, server/client rendering mismatches, and
  unstable list keys.
- Ordering: events arriving out of order, async work finishing after teardown or
  after a newer write, cleanup running before use.
- Existing data: rows created before this change (nulls, legacy enums, missing
  relations, soft-deleted records), backfills, and migrations on a populated
  table, not an empty test database.
- Caches and derived copies: search indexes, denormalized columns, client
  caches, and memoized values that stay stale after the change.
- Reversal paths: cancel, refund, delete, undo, and rollback leaving orphans or
  double counts.

## 2. Contracts, compatibility, and deploy skew

Find consumers the diff does not show that now break or misread data.

- Changed names, shapes, nullability, enum members, error codes, routes, events,
  and configuration keys, traced to every producer and consumer, including other
  services, generated types, scripts, analytics, and tests.
- Old clients and old servers: mobile builds already installed, cached web
  bundles, and services deployed in a different order than the code assumes.
  Check both directions of version skew during a rollout.
- Serialization: dates and time zones, decimals and money, big integers, empty
  versus missing fields, and the same bytes read by another language or library.
- Unchecked data at boundaries: type casts, `any`, non-null assertions, and
  unvalidated JSON, environment values, or provider responses that let a wrong
  shape through as if it were typed.
- Application configuration read at runtime that is missing in some
  environment; feature flags whose off state was never exercised.
- Generated artifacts and schemas that are stale, hand-edited, or regenerated
  without the consumer change.
- Dependency behavior that differs from what the code assumes at the pinned
  version.

## 3. Security, permissions, and privacy

Find paths where the wrong actor can read or change something, or data leaks.

- Authorization on every entry point, not only the one the feature uses: direct
  IDs in URLs or payloads (IDOR), batch endpoints, background jobs acting on
  user-supplied IDs, admin-only actions reachable from shopper surfaces.
- Tenant, channel, seller, or account scoping missing from a query or cache key.
- Database grants, row-level security, and service-role or elevated clients used
  where a scoped client should be.
- Untrusted input reaching queries, shell, file paths, redirects, HTML, server
  fetches (SSRF), or deserialization.
- Webhooks and callbacks without signature, timestamp, or replay checks.
- Secrets, tokens, and personal data in logs, error reports, analytics events,
  URLs, client bundles, or responses.
- Fail-open defaults: a missing config, provider error, or timeout that grants
  access, skips moderation, or skips a check.
- Abuse: unbounded or unthrottled endpoints, enumeration, and costly operations
  a user can trigger repeatedly.

## 4. Inputs, edges, and arithmetic

Find inputs that the happy-path tests never send.

- Zero, one, many, and the maximum; empty strings, empty arrays, and missing
  optional fields; first and last page; exactly-at-limit values.
- Money: minor units, rounding direction, currency mismatch, tax and discount
  ordering, negative totals, and sums that must reconcile.
- Time: time zones, DST transitions, end-of-month, leap days, server versus
  client clocks, and expiry checked with the wrong inclusive or exclusive bound.
- Text: Unicode, emoji, case and whitespace normalization, very long values, and
  locale formatting.
- Inputs that normalize or group together and lose a distinction that matters
  (two different values that become the same key).
- Off-by-one in loops, pagination, slicing, and ranges.
- UI states: loading, empty, error, partial data, slow network, and screen
  readers, when the change renders anything.

## 5. Failure, operations, and scale

Find what happens when something outside the code misbehaves, and what the
change costs at real volume.

- Dependency failure: provider timeout, 4xx, 5xx, malformed response, and rate
  limiting. Does the code retry safely, give up cleanly, and tell someone?
- Swallowed errors: catch blocks that log and continue, promises not awaited,
  fallbacks that report success while the real work did not happen.
- Batches that fail halfway: is the remainder retried, skipped, or silently lost?
- Observability: whether a production failure here would surface in alerts or
  error reporting with enough context to act on.
- Scheduled and background work: overlap between runs, missed runs, and jobs
  that start before their configuration or migration is in place.
- Performance: N+1 queries, queries without a usable index, unbounded result
  sets, work inside loops, large payloads, and memory held per request.
- CI and deployment: new jobs, environment values, secrets, or build steps that
  exist on one runner and not another; a rollback that the change makes unsafe.

## 6. Intent, omissions, and the unasked

Find what is missing or wrong in meaning, which a line-by-line read misses.

- The change that was not made: a new create path without its update, delete,
  refund, export, or admin counterpart; one platform or service updated and its
  sibling not; a new state that existing switches and filters do not handle.
- Behavior that matches the code's own tests but not the original ask, or that
  changes something observable the ask did not cover.
- Whether this is worth building as built: would a smaller change, a different
  owner, or not building it serve the ask better? Raise it as a question for
  the operator or author, not a defect. Raise it only when you can name the
  smaller or different alternative.
- Real user behavior and what the user then sees: double click, back button,
  refresh mid-flow, two tabs, deep links, an app backgrounded or offline, and
  switching accounts.
- Interaction with other features: the same entity edited elsewhere, existing
  automations, notifications, or reports that now fire, double count, or stop.
- Tests that cannot fail: mocks that return what the code expects, assertions on
  shape instead of behavior, fixtures that skip the real boundary, and deleted
  assertions with no replacement.
- Slips: copy-paste leftovers, inverted conditions, the wrong variable of the
  right type, shadowed names, and dead branches.
- Stale comments, docs, and setup instructions that the change makes false, and
  leftover scaffolding from earlier iterations.
