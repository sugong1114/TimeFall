# TIMEFALL

**When Time Collapses.**

TIMEFALL is a browser-based time-manipulation tower-defense prototype. It runs as a static page and does not require a build step.

## Run

Open index.html in a modern browser, or enable GitHub Pages:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select main and /(root), then save.
4. Open the Pages URL shown by GitHub.

## Portrait-first lobby

- The main menu is designed around a vertical/mobile layout.
- The top bar contains the shared-account profile, gold (the existing time-shard balance), diamonds (display-only placeholder), and research currency.
- The five bottom tabs are **Shop, Deck, Battle, Research, and Social**.
- The lobby previews all five initially unlocked Pulsars and a support-character slot.
- Solo mode is playable. Co-op and Arena/PvP are shown as coming soon until real online matchmaking is implemented. No AI teammate or AI opponent is used.
- The menu includes account access, sound-setting placeholders, coupon status, and a development notice. Sound, coupon redemption, and the related online systems are not active yet.

## Account

- Login uses the same Supabase project and username-to-internal-email convention as Fusion Chess. Existing Fusion Chess account IDs and passwords can be used here.
- The login uses Supabase Auth email/password methods. The synthetic email address is generated from the entered username; no real email address is requested.
- New registrations need the same Supabase Auth email-confirmation setting used by the Fusion Chess username-based flow. If signup returns no session, check that project setting in the Supabase dashboard.
- The authenticated profile name is read from the shared profiles table when available, with Auth user metadata as a fallback.
- Run progress and research are currently saved in this browser's local storage. Login is shared, but cross-device cloud save for TIMEFALL progress has not been added.

## Solo gameplay

- **7 × 4 solo board:** the entire top row (7 cells) and the left/right cells of the three rows beneath it form the enemy route. The route occupies 13 cells and leaves exactly 15 deployment spaces in the middle five columns of those three rows. No X or plus symbols are printed on the board; route and placement cells are shown by their tile styling.
- **Random summoning:** all five Pulsar types are available. Each summon costs 50 in-match energy and places a random Pulsar in an empty deployment space. Summoning remains available during a wave.
- **Placement:** move a Pulsar to an empty deployment space. A Pulsar automatically targets enemies within its range.
- **Visible projectiles:** each shot animates from the Pulsar's board position to its target.
- **Drag-to-fuse:** dragging a Pulsar onto another Pulsar fuses them only when both are the same type and same stage. A drop onto an empty deployment space does nothing; normal repositioning is disabled.
- **Fusion result:** each successful fusion consumes exactly two Pulsars of the same type and stage, creates one Pulsar in the target space, increases the stage by one, and randomly transforms it into one of the other four Pulsar types (never the same type). Fusion is capped at stage 10. Dragging onto an empty space never moves a Pulsar.
- **Distinct Pulsars:**
  - Basic reduces an enemy's remaining time.
  - Acceleration makes the enemy's time flow faster temporarily.
  - Reverse rewinds enemy progress and can fire only once at each enemy.
  - Freeze stops movement while the enemy's time continues to flow.
  - Collapse deals HP damage only; a Collapse finishing hit grants 1.5× rewards.
- **Waves, core durability, enemy levels, hit requirements, and residue:** required hits per enemy are ceil(wave² / 5 + 13). Every five waves, residue damage is based on residue² + 5, before research reductions.
- **Unified research tree:** one fixed connected tree includes global attack damage, global firing interval (-0.005 seconds per level), Pulsar-specific upgrades, and economy research. Each research node can be upgraded up to 10 levels.

## Prototype status

Real online co-op matchmaking, Arena/PvP matchmaking, friends/room codes, shop transactions, support characters, audio, coupon redemption, cloud-synced TIMEFALL progression, final art, and balance tuning are not implemented yet.
