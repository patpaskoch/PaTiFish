# AGENTS.md — PaTiFish

**Read the suite rules first: [`../../PaTiAdmin/AGENTS.md`](../../PaTiAdmin/AGENTS.md).** They apply here in full.
Addon facts: `../../PaTiAdmin/docs/ARCHITECTURE.md` · open issues: `../../PaTiAdmin/docs/FOLLOW_UPS.md`.

## This addon
- Purpose: a simple fishing helper (owner 2026-11-20). **One click = exactly one action.** It never casts, reels in,
  equips or applies anything by itself; WoW does not tell an addon when a fish bites, and catching it stays the
  player's click (or WoW's own "Interact with Target" key).
- Files: `Logic.lua` (settings, migration, lures, skill, cast timing, sound plan, weapon swap; pure, tested) ·
  `PaTiFish.lua` (adapters for skill, bags, weapons, cast, CVars; window, secure buttons, settings, commands,
  events) · `Bindings.xml` (optional keys for the buttons; never bound by the addon) · `Locales/` · `Shared/`
  (PaTiShared, synced — never edit).
- Secure buttons (changed only out of combat): `PaTiFishCast` (type spell, Fishing), `PaTiFishLure` (macro
  `/use item:<lure>` + `/use 16`), `PaTiFishGear` (macro `/equip` the pole, or the saved weapons back).
- Arrow keys (owner-approved 2026-11-20, exception to the "never bind keys" rule): while the pole is in the hand,
  `SetOverrideBindingClick` on the bar binds Up = `PaTiFishCast`, Right = `PaTiFishLure`, Left = `PaTiFishGear`;
  `SetOverrideBinding` binds Down = `INTERACTTARGET` (reel in). Override bindings only (never saved, no
  SaveBindings), set and cleared out of combat, cleared when the pole leaves the hand, the bar is hidden or the
  setting is off.
- Bar visibility: shown while the pole is in the hand. The player's "Fish" on/off (`/pfish`, PaTiSuite; owner
  2026-11-29) also swaps gear like the Weapons button (`Logic.SwapForBar`, `EquipItemByName`, out of combat only):
  on = the bag pole, off = the saved weapons back. Without any pole the bar opens anyway ("Pole on" button). A pole
  change resets both hide and show.
- Bar (owner 2026-11-25): Cast on top, below three buttons as the keys lie — Weapons ← · Reel in ↓ · Lure →, each
  arrow right in front of its name. "Reel in" is display only (tooltip; no addon button can interact). No Catches
  button: the list is toggled from the ••• menu or `/pfish catches`.
- PaTiAlerts (owner 2026-11-21): the cast-ending alarm (same moment and setting as the flashing frame) is sent as
  one WARNING row via `PaTiAlertsAPI.Sync("PaTiFish", list)` — only if PaTiAlerts exists (PaTiAdmin AGENTS.md §3),
  synced only when the row changes, cleared when the cast ends; never in test mode.
- Sound: while fishing (setting "Louder splash") effects go to 100 %, music and ambience to 0; the player's values are
  saved in `DB.soundBackup` first and restored 15 s after the last cast and on the next login.
- SavedVariables: `PaTiFishDB` (per character), schema 1 — see `Logic.DEFAULTS`; plus `soundBackup` (cvar → string)
  and `weapons` ({ main, off } item IDs from before the pole). Any shape change: bump `Logic.SCHEMA`, add a migration
  step and a test.
- Slash commands: `/pfish`, `/patifish`. Test mode with example data.

## Checks
`bash ../../PaTiAdmin/tools/check.sh .` before every commit. Manual WoW tests: `INGAME_TESTING.md`.
