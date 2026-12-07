# Santa Shreds

A snowboarding game in a single HTML file. Santa rides 3 km from the start hut down to the village on Christmas Eve:
carve, jump, spin and grab, pick up presents, survive the tree run and the cliff, and reach the lights before midnight.

**Play it:** open https://rjlever-12.github.io/santa-shreds/santa-shreds.html in Google Chrome, or download `santa-shreds.html` and open it locally. No install, no server, no network: the whole game,
its 3D world, music and sound effects live in that one file (3.9 MB). Click once or press a key to enable sound.

## Controls
- **Title:** RIDE (Enter) · WATCH (sit back and let the autopilot ride with a film camera) · SETTINGS · CONTROLS (`?` anywhere)
- **Riding:** A / D or ← / → carve · W tuck · S brake · Space jump · Shift grab · Q / E spin in the air
- **Camera:** C and Shift+C cycle chase, helmet, board, side, drone and director views · F photo mode (free-fly, pause, PNG save)
- **Other:** Esc pause · M mute · H hide HUD · R ride again on the results card
- **Gamepad:** left stick carves, A jumps (hold), X grabs (hold), bumpers switch settings tabs, Start pauses

## What is in the world
Procedural terrain with a 3 km designed line (kickers, rollers, a gully, a lake, the cliff), a forest of 120,000 trees with full-detail
trees near you and impostors in the distance, cascaded sun shadows, sky with time of day (dawn to night), weather from clear to blizzard,
snow that keeps your tracks, a hamlet and a finish village with lit cabins, reindeer, stalls and strings of bulbs, a rag-doll wipeout and
get-up, a director camera that cuts like a film, a photo mode, a benchmark, and a settings panel with quality presets.

## Requirements
Google Chrome (current desktop version) on a computer with a GPU that supports WebGL2 with float render targets. A mid-range GPU
(RTX 3060 class) runs the High preset at 60 fps at 1080p; the quality presets step down for weaker machines. Not tested on Firefox,
Safari or phones.

## How it was made
The game was built in one session by a hybrid of models: a swarm of 19 local Qwen4 instances wrote most of the UI, HUD, audio and
settings modules and about 40 tests under an automated gate (static checks, simulation probes, headless-browser screenshots and a
regression suite), and Claude Opus 5.5 agents, coordinated by Claude Fable 5.1, wrote the rendering core, terrain, forest, character,
cameras, director and the remaining tests where the swarm fell short, then verified everything on a real GPU. 157 work cards, 82
modules, 14 hours wall clock. Numbers and per-file authorship are in the project repository.

## Known issues
- Frame time p99 is 18 ms against a 16.7 ms target at 60 Hz (about 1 % of frames miss a refresh).
- Trees close to a raised camera (drone, free cam) can look stripy.
- Older snow tracks are lost if the browser resets the graphics context.

## Credits and licence
Sound clips from Freesound under CC0 and CC BY 3.0; see [CREDITS.md](CREDITS.md). The game itself is released under the MIT licence ([LICENSE](LICENSE)). Play it online: https://rjlever-12.github.io/santa-shreds/santa-shreds.html
