# frontend.yaml – notes / ToDo

## ToDo: update card-mod v3.4.4 → v4.2.1  (added 04.12.2026)
Release notes: https://github.com/thomasloven/lovelace-card-mod/releases
Migration help is on the HA community forum only (GitHub issues are closed).

Checked against this config: no `class:` / `ha-card.<class>` selectors, no `custom:mod-card`,
no active `card_mod` on conditional cards/rows, HA 2026.10.4 ≥ required 2026.2.0. Theme keys
(`card-mod-theme`, `card-mod-root`, `card-mod-view-yaml`, `card-mod-root-yaml`) are still supported.

- [ ] Update card-mod in HACS to v4.2.1
- [ ] Copy the exact resource URL (incl. `?hacstag=…`) from Settings → Dashboards → ⋮ → Resources
      into `extra_module_url` in `frontend.yaml` (v4 requires an EXACT match; a mismatch double-loads
      card-mod → "hui-card already patched" warning in the HA log)
- [ ] Check configuration, then **restart** HA (a reload is not enough when `extra_module_url` changes)
- [ ] Clear browser + Companion app cache
- [ ] Test on desktop and phone:
  - [ ] `custom:stack-in-card` area cards (outer `ha-card { height }`, inner `:host([dark-mode])` backgrounds)
  - [ ] mushroom chips styling (`--chip-*` variables on `ha-card`)
  - [ ] entities-row styling, e.g. `bathroom2_status_card.yaml` (may already be broken on 3.4.4)
  - [ ] the three minimalist themes
- [ ] Rollback if needed: HACS → card-mod → Redownload → pick 3.4.6 (3.4.4 is outdated for current HA)

Note: hacstag changes on every card-mod update, so repeat the `extra_module_url` step after each update.
