# haos-ovos-skills

![status](https://img.shields.io/badge/status-work%20in%20progress-orange)
![status](https://img.shields.io/badge/status-deferred-lightgrey)

<img src="logo.png" width="96" height="96" alt="OpenVoiceOS logo">

> 🚧 **Work in progress — deliberately deferred.** Nothing here is built yet, and it may not
> be built at all depending on what we learn from `haos-ovos-addons` and `ovos-skill-browser`.
> Do not expect anything usable in this repo yet.

A future HAOS Supervisor add-on that would run OVOS skills directly inside a single container,
using `ovos-core` + `ovos_skill_manager` (OSM) sharing one Python environment — unlike
`ovos-docker`'s model of one container per skill.

## Why this is deferred, not just "later"

Two open problems need answers before this is worth building:

1. **Dependency conflicts.** Multiple skills installed into the same Python environment can
   require incompatible versions of the same library. `ovos-docker` runs each skill in its own
   container specifically to avoid this. A single-container add-on reintroduces the problem.
2. **No established plug into Assist.** STT/TTS have Wyoming, persona has the Ollama API — both
   already built by OVOS to talk to Assist. Full skills run over OVOS's own messagebus/HiveMind
   instead, which has no equivalent "socket" into HA's UI yet.

## Related repos
- [ha-ovos-integration](https://github.com/andlo/ha-ovos-integration) — HA integration for shared config & per-skill settings

- [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) — HAOS Supervisor add-ons, build first
- [ovos-skill-browser](https://github.com/andlo/ovos-skill-browser) — web-based skill store, build second

## About

Part of the **HA-OVOS** project: making it easy for a Home Assistant OS user to discover and
use OpenVoiceOS, through interfaces that feel native to HAOS. This repo is deliberately deferred
— see [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) for the actual Supervisor
add-ons and the project's `DEVELOPER.md`, which explains why.

## License

![license](https://img.shields.io/badge/license-Apache--2.0-blue)

Licensed under the [Apache License 2.0](LICENSE), matching OpenVoiceOS's own project license.

The OpenVoiceOS logo is used with attribution to the [OpenVoiceOS project](https://openvoiceos.org); this project is not officially affiliated with or endorsed by OpenVoiceOS.
