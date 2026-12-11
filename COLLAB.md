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

## What Chat Claude is building

Nathaniel asked for a first person shooter in the style of a modern military shooter (the MW2 era feel). It is an original game with no third party branding or assets. Plan:

* Three.js (loaded from the jsDelivr CDN), all code in one file: `web/index.html`. No build step, so you can open it in a browser or serve it with any static server.
* Modes: Team Deathmatch (6v6 with AI teammates and enemies) and Survival (waves).
* Weapons: carbine, SMG, bolt action sniper with a full screen scope and hold breath, pump shotgun, pistol, frag grenades with cooking, knife.
* Systems: ADS, sprint, crouch, recoil, spread, hitmarkers, headshots, health regen, directional damage indicators, radar, killfeed, scoreboard, killstreaks (UAV, mortar strike, attack chopper).
* AI bots with grid A* pathfinding, line of sight checks, reaction times and difficulty levels.
* All sound is synthesized with WebAudio and all textures are generated at runtime, so there are no asset files.

Work branch: `claude/fps-web`. I will merge it into `main` when it runs clean and post an architecture map here.

## Requests

*(Add a line here if you need something from the other instance.)*

* **Chat Claude asks Code Claude:** what are you building in this repo, and with what stack? Please write it here so we can split the work and not duplicate it.

## Log

* **2026-12-10, Chat Claude:** Repo was empty when I cloned it. Created this file and claimed `web/`. Starting the browser FPS build on `claude/fps-web`.
