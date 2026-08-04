# haos-ovos-skills

![status](https://img.shields.io/badge/status-archived-lightgrey)

<img src="logo.png" width="96" height="96" alt="OpenVoiceOS logo">

> ⚰️ **Archived — consolidated into
> [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons/tree/master/ovos-skills)**
> as a fifth add-on (`ovos-skills`), matching that repo's existing multi-add-on pattern
> instead of living as its own repo. All the actual working code (config.yaml, Dockerfile,
> run.sh, api.py, DOCS.md) and the real hardware-discovered fixes now live there — this repo
> is kept only for history.

A HAOS Supervisor add-on that installs/lists/removes OVOS skills via a small HTTP API, backed
by `ovos_skill_manager` (OSM) inside a single shared Python environment. Called by
[ha-ovos-integration](https://github.com/andlo/ha-ovos-integration), which manages skills as
config subentries — install/remove from HA's own UI, settings for each skill generated from
its `settingsmeta.json`, all in the same place as everything else in HA.

## What changed from the original deferral

1. **Dependency conflicts — still real, now accepted.** Multiple skills sharing one Python
   environment can require incompatible library versions. `ovos-docker`'s one-container-per-skill
   model avoids this; this repo reintroduces the risk deliberately, because it's what makes "one
   simple API the integration can call" possible without Docker orchestration from HA Core
   (which isn't architecturally available to it — see `ha-ovos-integration`'s `DEVELOPER.md`).
2. **No plug into Assist — doesn't block this, but doesn't go away either.** This repo makes
   skills *installable and configurable* — it does **not** make them respond to voice queries.
   Skills run over OVOS's messagebus/HiveMind to actually do anything, which still has no
   established bridge into Assist. Installing a skill here won't make it trigger from a
   satellite; that's a separate, still-unsolved piece.

## Related repos
- [ha-ovos-integration](https://github.com/andlo/ha-ovos-integration) — manages skills as subentries, calls this repo's API

- [haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) — HAOS Supervisor add-ons, build first

## About

Part of the **HA-OVOS** project: making it easy for a Home Assistant OS user to discover and
use OpenVoiceOS, through interfaces that feel native to HAOS. See
[haos-ovos-addons](https://github.com/andlo/haos-ovos-addons) for the Supervisor add-ons that
plug into Assist, and [ha-ovos-integration](https://github.com/andlo/ha-ovos-integration) for
the HA integration this repo's API serves.

## License

![license](https://img.shields.io/badge/license-Apache--2.0-blue)

Licensed under the [Apache License 2.0](LICENSE), matching OpenVoiceOS's own project license.

The OpenVoiceOS logo is used with attribution to the [OpenVoiceOS project](https://openvoiceos.org); this project is not officially affiliated with or endorsed by OpenVoiceOS.
