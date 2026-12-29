# TIMEFALL

**When Time Collapses.**

TIMEFALL is a browser-based time-manipulation tower-defense prototype. It runs as a static page and does not require a build step.

## Run

Open index.html in a modern browser, or enable GitHub Pages:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select main and /(root), then save.
4. Open the Pages URL shown by GitHub.

## Lobby and account

- The app opens at the TIMEFALL lobby. Choose **솔로 모드 / 전투 시작** to enter a run.
- The lobby includes profile status, resource summaries, mission and research shortcuts, and links to research and battle records.
- Login uses the same Supabase project and the same username-to-internal-email convention as Fusion Chess. Existing Fusion Chess account IDs and passwords can be used here.
- The login uses Supabase Auth email/password methods. The synthetic email address is generated from the entered username; no real email address is requested.
- New registrations need the same Supabase Auth email-confirmation setting used by the Fusion Chess username-based flow. If signup returns no session, check that project setting in the Supabase dashboard.
- The authenticated profile name is read from the shared profiles table when available, with Auth user metadata as a fallback.
- Run progress and research are currently saved in this browser's local storage. Login is shared, but cross-device cloud save for TIMEFALL progress has not been added.

## Solo gameplay

- **Solo mode only:** there is no AI opponent, simulated teammate, or second-side Pulsar board. All 30 deployment spaces belong to the single player.
- **7 × 7 H-shaped board:** the central horizontal corridor and both outer vertical corridors form the enemy route. All other cells are deployment spaces. The board has 30 spaces in total.
- **Random summoning:** all five Pulsar types are available. Each summon costs 50 in-match energy and places a random Pulsar in an empty space. Summoning remains available during a wave.
- **Placement:** move a Pulsar to an empty deployment space. A Pulsar automatically targets enemies within its range.
- **Visible projectiles:** each shot animates from the Pulsar's board position to its target.
- **Fusion:** select 2–4 Pulsars. The resulting Pulsar type is selected randomly from the types used as ingredients.
- **Fusion stage rule (temporary prototype rule):** the resulting stage is the highest ingredient stage plus the number of consumed Pulsars minus one, capped at stage 10.
- **Distinct Pulsars:**
  - Basic reduces an enemy's remaining time.
  - Acceleration makes the enemy's time flow faster temporarily.
  - Reverse rewinds enemy progress and can fire only once at each enemy.
  - Freeze stops movement while the enemy's time continues to flow.
  - Collapse deals HP damage only; a Collapse finishing hit grants 1.5× rewards.
- **Waves, core durability, enemy levels, hit requirements, and residue:** required hits per enemy are ceil(wave² / 5 + 13). Every five waves, residue damage is based on residue² + 5, before research reductions.
- **Unified research tree:** one fixed connected tree includes global attack damage, global firing interval (-0.005 seconds per level), Pulsar-specific upgrades, and economy research. Each research node can be upgraded up to 10 levels.

## Prototype status

Online co-op matchmaking, PvP, cloud-synced TIMEFALL progression, final art, and balance tuning are not implemented yet.
