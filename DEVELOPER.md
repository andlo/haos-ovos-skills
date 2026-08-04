# Developer notes — haos-ovos-skills

🚧 Un-deferred with a narrower scope than the original idea. This describes the plan, not
finished code.

## What this is

A HAOS Supervisor add-on wrapping `ovos-core`'s own **`SkillsStore`** (`ovos_core.skill_installer`)
behind a small HTTP API, so [ha-ovos-integration](https://github.com/andlo/ha-ovos-integration)
can install, list, and remove skills without needing Docker access from HA Core (which it
architecturally doesn't have — see that repo's `DEVELOPER.md` for why config subentries + a
called API replaced the original `docker.sock`-orchestration idea entirely).

**Not `ovos_skill_manager` (OSM)** — its own README states *"ovos-core version 0.0.8 is the
last version of ovos-core to implement OSM"* and recommends plain pip installs instead. The
actual current mechanism, confirmed by reading `ovos-core`'s real source
(`ovos_core/skill_installer.py` on the `dev` branch), is `SkillsStore`: a class already built
into `ovos-core` that listens on OVOS's own messagebus for `ovos.skills.install` /
`ovos.skills.uninstall` events and does the pip work itself — protected-package checks
(can't uninstall `ovos-core` etc.), a constraints file for version pinning, `uv` support if
present. We don't reimplement any of that; we bridge HTTP to it.

It also ships a **standalone launch mode** (`launch_standalone()`) — `SkillsStore` doesn't
need a full running assistant, just a connection to an OVOS messagebus. That's what makes
this a genuinely small add-on: a lightweight internal `ovos-messagebus` server, `SkillsStore`
connected to it, and our own HTTP API as a second client on that same internal bus —
translating HTTP calls into bus messages and back. The bus never leaves the container.

**Explicitly out of scope**: making skills respond to voice queries. That requires a bridge
into OVOS's messagebus/HiveMind that doesn't exist yet — this add-on only makes skills
installable and configurable, not functional. See the README's "What changed from the
original deferral" for the full reasoning.

## How install actually works (from reading the real source)

- **Install**: `POST /skills/install {"url": "https://github.com/..."}` → emit
  `ovos.skills.install` with `{"url": ...}` on the bus → `SkillsStore` validates the URL is a
  real, OVOS-compatible GitHub repo, then runs `pip install git+{url}` → wait for
  `ovos.skills.install.complete`/`.failed` → return HTTP 200/500 accordingly. The catalog's
  `source` field (a GitHub URL) is what we pass here — not `package_name`.
- **Uninstall**: `DELETE /skills/{skill_id}` → emit `ovos.skills.uninstall` with
  `{"skill": skill_id}` → `SkillsStore` converts dots to dashes itself
  (`skill-x.author` → `skill-x-author`) and pip-uninstalls, refusing protected packages.
- **Config gate**: `SkillsStore` only acts if `allow_pip` is true in its config section
  (`skills.installer.allow_pip` in `mycroft.conf`) — needs to be set explicitly in this
  add-on's own `mycroft.conf`, off by default for safety upstream.
- **Container caveat, straight from the source comments**: `SkillsStore` itself warns when
  running inside a container that pip may fail on a read-only filesystem — needs a genuinely
  writable layer for site-packages, not something to assume works by default.

## API surface (draft, not yet implemented)

- `GET /skills` — list installed skills. **Open detail**: no finalized mechanism yet for
  enumerating what's installed — likely scanning installed pip packages by naming convention
  or entry-point group, not yet confirmed against real source the way install/uninstall was.
- `GET /catalog` — proxy the official `skills.json` feed from
  [OVOS-skills-store](https://github.com/OpenVoiceOS/OVOS-skills-store). Confirmed via the
  GitHub API (not estimated): **36 skills** as of this writing — genuinely dropdown-sized for
  a config subentry flow. (There's also a much larger ~900-skill scraped catalog, "Andlo's
  skill list," referenced in OSM's own docs — out of scope for the dropdown UI; worth
  revisiting only if the curated store ever feels too small.)
- `POST /skills/install` — bridges to `ovos.skills.install`, body `{"url": "..."}`
- `DELETE /skills/{skill_id}` — bridges to `ovos.skills.uninstall`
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
