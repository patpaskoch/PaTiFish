# Changelog

Format: `## [Unreleased]` / `## [x.y.z] - YYYY-MM-DD` with Added, Changed, Fixed, Removed, Known Issues.
### Fixed
- After `/reload` the pole no longer goes on by itself (owner 2026-11-29): PaTiSuite restoring "Fish on" is not a
  click, so for a few seconds after loading Fish on/off only shows or hides the bar and swaps no gear.
### Changed
- `/pfish diagnose` also lists every event of the last 6 seconds before the cast ends, repeats included (owner
  2026-11-29: the first list shows each event once, so a repeated event at the bite could hide; no new event type came
  between the cast and the reel).

## [Unreleased] — 0.1.0
### Added
- New addon PaTiFish (owner wish 2026-11-20): a simple fishing helper. One click = one action, nothing automatic.
- Minimap button (drag it anywhere with the right mouse button, or Shift + left button, held): one click puts the fishing pole on (the weapons in your hands are remembered), the next one puts
  those weapons back on. Bar button "Weapons" does the same back.
- Bar (bottom centre, movable, shown while the pole is in your hands): fishing skill, lure time left, a cast bar,
  buttons Cast, Weapons, Reel in and Lure (your best lure onto the pole). Key bindings for Cast, Lure and the
  minimap button (Key Bindings > PaTiFish).
- Catch list: everything you fished so far with its count (kept per character). Its own window at the left screen
  edge (movable), open by default while the bar shows; its red circle, the ••• menu "Catches" or `/pfish catches`
  hides it.
- Arrow keys while the pole is in your hands (setting, default on): up = cast, right = lure, down = reel in
  ("Interact with Target"), left = weapons back (owner 2026-11-25). Temporary bindings only, gone when the weapons
  are back; walking with the arrows is not possible meanwhile. An arrow key the player bound to "Interact with
  Target" stays free (it reels in).
- Bar layout (owner 2026-11-25): "Cast" on top, below three buttons as the keys lie: Weapons ←, Reel in ↓ (shows the
  key only, a click does nothing), Lure →; each arrow right in front of its name. No "Catches" button any more.
- Louder splash while fishing: effects 100 %, music and ambience off; your volumes come back 15 s after the last cast
  (and on the next login if the game closed while fishing).
- The frame flashes in the last 3 seconds of a cast. Hint for WoW's "Interact with Target" key; setting for "Soft
  interact" so that key finds the bobber.
- The cast-ending alarm also appears in PaTiAlerts (owner 2026-11-21): a yellow row "Fishing cast ends – cast
  again" with the seconds left, gone when the cast ends. Same setting as the flashing frame; only if PaTiAlerts is
  installed.
- `/pfish diagnose`: lists the events of one cast, to find out whether this client reports the bite.
### Fixed
- "Fish" in PaTiSuite (and `/pfish`) did nothing without the pole in your hands, and PaTiSuite then wrongly said
  "not possible in combat" (owner 2026-11-29). "Fish" on (PaTiSuite or `/pfish`) now puts the pole from your bags on
  and shows the bar; "Fish" off puts your remembered weapons back on and hides it — like the Weapons button, out of
  combat only. Without any pole the bar still opens; its left button then reads "Pole on".
- A fishing pole in the bags was not found (owner 2026-11-20): known poles are recognised by item ID too, and the bags
  are read again when the mouse is over the button.
### Known Issues
- WoW sends no event when a fish bites (as far as known): no flash on the bite itself; catching stays your click.
