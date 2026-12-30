# Cron Expression Builder & Explainer

Build a five-field cron expression field by field, read it back in plain English, check it for errors, and see its next five run times in your own timezone — or paste an existing expression (including `@daily`-style shorthands) to have it explained.

**Try it live:** https://freeopensourcetools.com/cron-expression-builder/

It follows standard Vixie/cronie semantics, including the famous day-of-month / day-of-week OR rule and the subtlety that a day field starting with `*` (such as `*/2`) combines by AND instead. It runs entirely in your browser — nothing is uploaded, there is no sign-up, and there are no external dependencies. Numeric fields only (no `JAN`/`MON` names, no seconds or year field).

Always confirm the timezone of the machine or service that will actually run the job before relying on a schedule.

## Licence

MIT — see [LICENSE](LICENSE). Built by [FreeOpenSourceTools.com](https://freeopensourcetools.com/).
