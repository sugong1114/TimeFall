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

- **5 × 3 Pulsar board:** 15 slots across three enemy lanes. Each board row defends the matching lane.
- **Random summoning:** all five Pulsar types are unlocked from the start. Each summon costs 50 in-match energy and creates a random type in an available slot.
- **Unit placement:** move a Pulsar to an empty slot to rebalance lane coverage.
- **Fusion:** select 2–4 Pulsars. The result is randomly selected from the Pulsar types used as ingredients.
- **Fusion stage rule (temporary prototype rule):** resulting stage is the highest ingredient stage plus the number of consumed Pulsars minus one, capped at stage 10. This is a test value and can be adjusted.
- **Distinct Pulsars:**
  - Basic reduces an enemy's remaining time.
  - Acceleration makes an enemy's time flow faster temporarily.
  - Reverse rewinds enemy progress and can fire only once at each enemy.
  - Freeze stops movement while the enemy's time continues to flow.
  - Collapse deals HP damage only; a Collapse finishing hit grants 1.5× rewards.
- **Three lanes:** a Pulsar attacks enemies on its own board row, so the player must spread coverage across lanes.
- **AI co-op practice:** an optional simulated teammate periodically supports the most advanced enemy. This is local practice support, not online multiplayer.
- **Waves, core durability, enemy levels, hit requirements, and residue:** required hits per enemy are ceil(wave² / 5 + 13). Every five waves, residue damage is based on residue² + 5, before research reductions.
- **Unified research tree:** one fixed connected tree includes global attack damage, global firing interval (-0.005 seconds per level), Pulsar-specific upgrades, and economy research. Research nodes can be upgraded up to 10 levels.
- Local browser storage saves research resources and record statistics on the current device.

## Prototype status

This is an early playable foundation. Online co-op matchmaking, shared multiplayer state, final art, and balance tuning are not implemented yet. Fusion's stage increase is explicitly a temporary test rule until the final formula is confirmed.

Progress is stored in the browser's local storage on the device being used.
