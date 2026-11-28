# Changelog

## 1.0 - 2026-11-24

First release. Wraps the official [GHunt](https://github.com/mxrch/GHunt) 2.3.4 engine.

- Email -> public Google Account dossier: name, profile/cover photo, Gaia ID, last profile edit, activated Google services, Google Chat/Workspace entity data, Play Games profile, Maps review stats, public Calendar.
- BYOK: runs on the user's own Google session via a supplied token (GHunt Companion export, `oauth2_4/...` or `aas_et/...`). No shared account, by design. Token stored encrypted.
- Auth once per run, reused across all emails. Up to 30 emails per run, comma/newline separated, cleaned and de-duplicated.
- Graceful handling: a run with no token fails with step-by-step how-to (nothing charged); a run with a token but no email looks up the token's own account free as a demo; an invalid/expired token returns a clear message, not a crash. Every dossier section (Maps, Calendar, Play Games) is best-effort so one blocked section never loses the rest.
- Pay-per-event: charged per email looked up, plus a premium only on a hit.
