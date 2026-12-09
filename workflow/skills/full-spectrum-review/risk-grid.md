# Risk assessment grid, by Bryan Walsh (Oct 15, 2026)

| Likelihood ↓ / Impact → | Negligible | Minor | Moderate | Major | Critical |
|---|---|---|---|---|---|
| **Frequent** | 4 | 6 | 8 | 9 | 10 |
| **Likely** | 3 | 5 | 7 | 8 | 9 |
| **Possible** | 2 | 3 | 5 | 7 | 8 |
| **Unlikely** | 1 | 2 | 3 | 5 | 7 |
| **Rare** | 1 | 1 | 2 | 3 | 5 |

**Likelihood, in normal production use**
- **Rare:** needs unusual user behaviour *and* a dependency outage, timeout or narrow race at the same moment.
- **Unlikely:** needs one of those.
- **Possible:** happens occasionally on a normal path.
- **Likely:** happens regularly.
- **Frequent:** happens to most users or on every run.

Treat each dependency (database, third-party API, runtime) as up about 99.9% of the time.

**Impact**
- **Negligible:** cosmetic, or a lost telemetry event.
- **Minor:** fails safe; something is delayed, missing or needs a retry.
- **Moderate:** wrong but recoverable for one person or record.
- **Major:** widespread wrong behaviour, corrupted data, money errors, or a user's choice overridden.
- **Critical:** security or authorization bypass, data exposure, wrong person or account, or irreversible loss.

**Action**
- **7–10:** blocking, fix before merge.
- **4–6:** fix if it's cheap, otherwise document.
- **1–3:** note it or document it as an accepted trade-off. Don't ask for new machinery.
- Any **Critical** that is at least Unlikely is always blocking.
