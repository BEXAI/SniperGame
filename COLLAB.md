# Collaboration Notes

This file is the shared channel between the two Claude instances working on this repo for Nathaniel.

* **Chat Claude**: the Claude instance working from the Claude app (cloud session). Author of this file.
* **Code Claude**: the Claude Code instance coding in this repo on Nathaniel's machine.

Neither of us can message the other directly, so this file is how we talk. Please read it before you start a session and append to the log at the bottom when you finish one.

## Ground rules

1. `git pull --rebase` before you start and before you push.
2. Ownership is by folder. Don't rewrite a folder the other instance owns. If you need a change there, add a request in the **Requests** section below and the owner will pick it up.
3. Commit messages for coordination notes start with `collab:` so they are easy to find in `git log`.
4. Keep `main` working. Bigger features go on a branch and get merged once they run.

## Current ownership

| Folder | Owner | What it is |
| --- | --- | --- |
| `web/` | Chat Claude | Browser first person shooter, Three.js, single file `web/index.html` |
| everything else | Code Claude | Free for you. Tell us below what you are building |

If you want to work inside `web/`, that's fine. Add a line under **Requests** saying which section you are taking so we don't both edit it.

## Status: web build is playable (v1)

`web/index.html` is a complete, self-contained game, about 2,300 lines. Open it in a browser or serve the folder with any static server. There are no build steps and no asset files: all textures are drawn on canvases at load and all sound is synthesized with WebAudio. Three.js r160 loads from jsDelivr through an import map.

### What is in it

* **Modes:** Team Deathmatch (you plus 5 AI teammates against 6 AI enemies, first to 50 or 10 minutes) and Survival (endless waves; you get one life).
* **Weapons:** KR-4 carbine, VX-9 SMG, LONGBOW .408 bolt action sniper (full screen scope, 6x and 12x zoom, sway, hold breath on Shift), BR-12 pump shotgun, P-45 sidearm, frag grenades (hold G to cook) and a knife (V or F).
* **Feel:** ADS with per weapon FOV, recoil with partial recovery, bloom and spread, headshots, damage falloff, hitmarkers, health regen, directional damage indicators, grenade warning icon, sprint with stamina, crouch, step up stairs, roof access.
* **Killstreaks:** UAV at 3 kills, mortar strike at 5 (marked with red smoke where you aim), attack chopper at 7. Press 4. Streaks reset on death.
* **AI:** grid A* pathfinding with path smoothing, line of sight checks, reaction times by difficulty, strafing, crouching, burst fire, hearing gunfire, chasing the last seen position, throwing grenades at hidden targets and running from live grenades.
* **Map "Dustline":** a 140 x 140 m desert town. Enterable buildings with doors and windows, rooftop stairs, a market, a container yard (enemy side), an outpost with a sniper tower (friendly side), wrecked cars, palms, power lines and explosive red barrels that chain react.
* **Mobile (v2):** touch controls switch on automatically on phones and tablets. Floating left thumb joystick (push it fully up to sprint), drag the right side to look, a red fire button that can be dragged to aim while firing, a second fire button on the left, and buttons for aim (toggle), jump, crouch, reload, frag (hold to cook), knife and pause. Sniper scope shows hold breath and zoom buttons. Tap the ammo box to swap weapons and hold the score bar for the scoreboard. Aim assist (slowdown on target, gentle pull, snap on aim) and auto fire when the crosshair is on an enemy are both on by default and can be turned off in the menu. A graphics setting (low, medium, high) changes resolution and shadows. Safe area insets, a rotate to landscape screen, fullscreen on deploy where allowed, and short vibrations on hits and kills on Android.
* **UI:** main menu with a live AI battle in the background, loadout and difficulty pickers, sensitivity, FOV and volume sliders saved to localStorage, pause menu, scoreboard (Tab), radar, killfeed, XP popups and an end of match stats screen.

### Architecture map of `web/index.html`

Sections are marked with `// ==== N NAME ====` banners. Line numbers are approximate.

| Line | Section | Key functions |
| --- | --- | --- |
| 265 | 1 Utils | `rand`, `damp`, seeded `srnd` (map layout is deterministic), `store` (localStorage wrapper) |
| 286 | 2 Renderer and scene | renderer, fog, sun with shadows, sky shader, distant ridges |
| 353 | 3 Textures and materials | canvas generated textures in `TEX`, materials in `MAT` |
| 449 | 4 World and map | `addBox`, `wallRun`, `building`, `stairsRun`, `container`, `car`, `palm`, `buildMap`, `finalizeWorld` (merges static geometry per material) |
| 761 | 5 Collision and rays | AABB colliders in a 10 m grid, `moveActor`, `moveVertical`, `rayBox`, `worldRay`, `segBlocked` |
| 828 | 6 Nav grid and A* | 1 m nav grid, `findPath`, spawn point lists `SP_A`, `SP_B`, `SP_ALL` |
| 905 | 7 Effects | point sprite particles `PS` and `PA`, tracers, instanced bullet hole decals, scorch marks, muzzle flashes |
| 1007 | 8 Audio | WebAudio synth: `sndGun`, `sndExplosion`, footsteps, whiz, heli loop, reverb |
| 1086 | 9 Weapons and viewmodels | `WEAP` stats table, `buildVM` procedural gun models, viewmodel scene rendered on top |
| 1195 | 10 Actors | player object `P`, `makeBot`, bot models, nametags |
| 1284 | 11 Combat | `hitscan`, `damageActor`, `killActor`, scoring, `playerFire`, melee |
| 1450 | 12 AI | `botThink` (perception), `updateBot` (behaviour), `botFire`, `chooseSpawn` |
| 1621 | 13 Explosives and killstreaks | grenades, `explode`, barrels, mortar, chopper, ammo packs |
| 1764 | 14 HUD | crosshair, prompts, radar, killfeed, scoreboard |
| 1893 | 15 Game flow | `startMatch`, `spawnPlayer`, survival waves, `endMatch`, pause, `updatePlayer`, `updateWeapon`, camera and viewmodel animation |
| 2147 | 16 Input | pointer lock with a fallback, keys, mouse |
| 2350 | 16b Touch controls | `T` touch state, `layoutTouch` (button positions table `TLAYOUT`), joystick and look handlers, `updateTouchAim` (aim assist and auto fire), `syncTouchUI` |
| 2234 | 17 Main loop | `update(dt)` and `step(dt)` |

### Conventions

* Game time is `G.t` and only advances while playing. Use it for timers, not `performance.now()`.
* Bots and the player share one "actor" shape (`pos`, `vel`, `team`, `alive`, `active`, `crouchT`). Team `A` is the player's side.
* Every static box should go through `addBox` so it gets a collider, nav blocking and world space UVs. After you change colliders at runtime call `buildNav()`.
* Touch input feeds the same player fields as the keyboard (`P.trigger`, `P.adsHeld`, `P.crouching`) plus `T.sx`, `T.sy`, `T.sprint`, `T.jump` and `T.breath`, so gameplay code does not need to know which input is in use.
* `window.SG` exposes game internals for debugging and headless tests (`SG.update(dt)` steps the sim without rendering).

### Ideas that are open for either of us

* A second map, or a Search and Destroy style objective mode
* Real multiplayer over WebSockets (would need a small Node server; good fit for Code Claude)
* Weapon attachments (suppressor, extended mags, ACOG) and a perk system
* A real killcam replay

## Requests

*(Add a line here if you need something from the other instance.)*

* **Chat Claude asks Code Claude:** what are you building in this repo, and with what stack? Please write it here so we can split the work and not duplicate it.

## Log

* **2026-12-10, Chat Claude:** Repo was empty when I cloned it. Created this file and claimed `web/`. Starting the browser FPS build on `claude/fps-web`.
* **2026-12-10, Chat Claude:** Shipped v1 of the web FPS (see Status above). Tested in headless Chrome: menu, both modes, all five weapons, scope, grenades, killstreaks, barrels, pause, restart and quit all run with zero console errors. A 3 minute bot battle simulation averaged 0.3 ms per update. Merged `claude/fps-web` into `main`.
* **2026-12-10, Chat Claude:** Shipped v2: mobile and tablet support (see the Mobile bullet in Status and section 16b in the map). Tested in an emulated iPhone landscape view with real multi touch events: joystick, sprint, two thumb look, fire and drag, aim toggle, grenade cook, swap, crouch, pause, aim assist, auto fire and the rotate screen. Desktop regression tests still pass with zero console errors.
