# TIMEFALL

**When Time Collapses.**

TIMEFALL is a browser-based time-manipulation tower-defense prototype. It runs as a static web page and does not need a build step or external libraries.

## Run

Open index.html in a modern browser, or enable GitHub Pages:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select main and /(root), then save.
4. Open the Pages URL shown by GitHub.

## Prototype gameplay

- **Lobby first:** the game opens to the TIMEFALL lobby. Press **전투 시작** to enter the battle.
- **One-screen battle:** the battle HUD, H-shaped route board, deployment actions, and wave controls are arranged to fit a single viewport, including mobile layouts.
- **7 × 7 H-shaped route board:** X cells are enemy paths and O cells are deployment spaces. There are 30 deployment spaces in two 5-by-3 regions.
- **Two opposing route directions:** enemies enter from the upper-left or lower-left, cross the centre route, and leave at the lower-right or upper-right.
- **Random summoning:** all five Pulsar types are unlocked from the start. Each summon costs 50 in-match energy and creates a random Pulsar in an available slot.
- **Unit placement:** move a Pulsar to an empty deployment space. Each Pulsar automatically targets enemies within its attack range.
- **Visible projectiles:** attacks animate from the Pulsar's position to the target enemy.
- **Fusion:** select 2–4 Pulsars. The result is randomly selected from the Pulsar types used as ingredients.
- **Fusion stage rule (temporary prototype rule):** resulting stage is the highest ingredient stage plus the number of consumed Pulsars minus one, capped at stage 10. This remains a test value.
- **Distinct Pulsars:**
  - Basic reduces an enemy's remaining time.
  - Acceleration makes an enemy's time flow faster temporarily.
  - Reverse rewinds enemy progress and can fire only once at each enemy.
  - Freeze stops movement while the enemy's time continues to flow.
  - Collapse deals HP damage only; a Collapse finishing hit grants 1.5× rewards.
- **AI co-op practice:** an optional simulated teammate periodically supports the most advanced enemy. This is local practice support, not online multiplayer.
- **Waves, core durability, enemy levels, hit requirements, and residue:** required hits per enemy are ceil(wave² / 5 + 13). Every five waves, residue damage is based on residue² + 5, before research reductions.
- **Unified research tree:** one fixed connected tree includes global attack damage, global firing interval (-0.005 seconds per level), Pulsar-specific upgrades, and economy research. Research nodes can be upgraded up to 10 levels.
- Local browser storage saves research resources and record statistics on the current device.

## Prototype status

This is an early playable foundation. Online co-op matchmaking and shared multiplayer state are not implemented. Enemy balance, fusion stage progression, final art, and wave tuning remain subject to iteration.

Progress is stored in the browser's local storage on the device being used.
