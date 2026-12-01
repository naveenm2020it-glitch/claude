# Changelog

## r3 (this release)

Rules version `r3`. Forward-test records store the rules version that produced them.

### Fixes
- Typical defence rate for each signal now uses only earlier sessions (it previously used the whole window, including later days).
- Signals are judged only on strikes that can form a zone, so a signal is no longer dropped silently.
- A signal is ACTIVE only if the lower confidence bound of its defence rate, corrected for testing 5 signals, clears the typical rate. Minimum fired days raised from 6 to 8.
- Zones are single-strike. Two strikes 50 points apart already span 50 points before the cushion, so the old merge rule could never apply. Neighbouring writing is reported as corroboration in the zone explanation.
- Forward-test predictions are saved once (first write wins). Re-running an old date can no longer change its record.
- Each prediction records the date it was saved. Only predictions saved before the session they predicted count as evidence; others are shown as backfilled.
- Actual next-session ranges are stored with each prediction, so the forward record keeps growing after the 22-session window moves on.

### Additions
- Nearest support and resistance to the NIFTY close, shown at the top of the Overview tab.
- Plain-language verdicts and break levels (`Narrator`), shared by the screen and the report.
- Plain-text report export (Share button).
- Four-tab interface: Overview, Zones, Evidence, Record.

### Tests
- 15 engine tests (JVM) and one end-to-end pipeline smoke test on synthetic data.
