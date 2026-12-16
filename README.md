# Lantern Deep — Ember Vale

An original anime-style 3D action RPG in a single HTML file, built during
OpenGame Game Jam #1 (18 Nov – 18 Dec 2026) for the RPG track.
(The earlier 2D roguelike version is preserved at git tag `v1.1-2d`.)

The vale's lanterns have gone dark. As Luma, keeper of the last lantern,
explore the bright meadows of Ember Vale, master fire, water and
lightning, trigger elemental reactions, and wake the Elder Stone Warden
at the north gate.

## Play

Open `index.html` in a desktop browser. No build step and no network
calls: Three.js is inlined, all geometry is procedural, all sound is
synthesized with WebAudio.

- **WASD / arrows** move · **drag mouse** orbit camera · **wheel** zoom
- **Click / F** elemental bolt · **right-click / E** skill burst
- **1 / 2 / 3** fire / water / lightning · **Shift** dash · **Space** jump
- **M** mute

## The loop

Three waves guard the vale: elemental slimes, stone golems, then the
Elder Stone Warden boss (telegraphed slam, spread shots, enrage).
Hitting an enemy carrying a different element triggers a reaction —
Vaporize, Overcharge (AoE) or Electrocharge (chain). Collect XP gems,
level up, and relight the vale. Fainting returns you to the shrine path
with full HP.

## Disclosure

Built with AI assistance (Muse) under the submitter's direction during
the jam window, as the jam rules allow. All characters, world and code
are original and generated in-code; no external assets. Three.js (MIT)
is inlined for offline play.
