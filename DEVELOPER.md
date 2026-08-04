# Developer notes — haos-ovos-skills

🚧 Un-deferred with a narrower scope than the original idea. This describes the plan, not
finished code.

## What this is

A HAOS Supervisor add-on wrapping `ovos_skill_manager` (OSM) behind a small HTTP API, so
[ha-ovos-integration](https://github.com/andlo/ha-ovos-integration) can install, list, and
remove skills without needing Docker access from HA Core (which it architecturally doesn't
have — see that repo's `DEVELOPER.md` for why config subentries + a called API replaced the
original `docker.sock`-orchestration idea entirely).

**Explicitly out of scope**: making skills respond to voice queries. That requires a bridge
into OVOS's messagebus/HiveMind that doesn't exist yet — this add-on only makes skills
installable and configurable, not functional. See the README's "What changed from the
original deferral" for the full reasoning.

## API surface (draft, not yet implemented)

- `GET /skills` — list installed skills (id, name, version, enabled)
- `GET /catalog` — proxy the official `skills.json` feed from
  [OVOS-skills-store](https://github.com/OpenVoiceOS/OVOS-skills-store). Confirmed via the
  GitHub API (not estimated): **36 skills** as of this writing — genuinely dropdown-sized for
  a config subentry flow. (There's also a much larger ~900-skill scraped catalog, "Andlo's
  skill list," referenced in OSM's own docs — out of scope for the dropdown UI; worth
  revisiting only if the curated store ever feels too small.)
- `POST /skills/{skill_id}/install` — pip-install via OSM, return success/failure
- `DELETE /skills/{skill_id}` — uninstall
- `GET /skills/{skill_id}/settingsmeta` — proxy the skill's `settingsmeta.json`, source for
  the subentry's own config fields on the integration side
- `PUT /skills/{skill_id}/settings` — write updated settings back (skill-specific
  `settings.json`, not the shared `/share/mycroft/mycroft.conf`)

## Relationship to the other repos

- [ha-ovos-integration](https://github.com/andlo/ha-ovos-integration) — calls this API from
  config subentry flows; see its `DEVELOPER.md` for the subentry design.
- [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) — the Wyoming/persona add-ons
  this repo doesn't touch; skills installed here don't automatically become reachable from
  Assist (see "explicitly out of scope" above).
