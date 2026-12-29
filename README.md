# TIMEFALL

**When Time Collapses.**

TIMEFALL is a browser-based time-manipulation tower-defense prototype. It currently runs as a single static page and does not require a build step or external libraries.

## Run

Open index.html in a modern browser, or publish the repository with GitHub Pages:

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the main branch and /(root), then save.
4. Open the Pages URL shown by GitHub.

## Included in prototype 0.1

- Five starting Pulsars: Basic, Acceleration, Reverse, Freeze, and Collapse.
- Automatic targeting and firing during each wave.
- Time effects are distinct:
  - **Basic:** directly reduces an enemy's remaining time.
  - **Acceleration:** makes the enemy's time flow faster for a short period.
  - **Reverse:** rewinds enemy progress and fires only once at each enemy.
  - **Freeze:** stops enemy movement briefly while its time continues to flow.
  - **Collapse:** deals HP damage only; a Collapse finishing hit grants 1.5× rewards.
- Core durability, wave progression, enemy levels, hit requirements, and residue.
- Required hits per enemy: ceil(wave² / 5 + 13).
- Residue damage event every five waves: residue² + 5, before reductions from research.
- One connected, fixed-node research tree. Nodes unlock through their parent node and can be upgraded up to ten levels.
- Global attack damage and global firing-interval research. Each level of firing-interval research reduces the interval by 0.005 seconds.
- Local browser save for resources, research, and record statistics.

## Prototype notes

The current build is a first playable foundation. Enemy balance, research costs, wave scaling, residue categories, Pulsar fusion, and final art are still subject to design iteration. Pulsar fusion has intentionally not been implemented yet because the exact stage-gain and consumption rules have not been finalized.

Progress is stored in the browser's local storage on the device being used.
