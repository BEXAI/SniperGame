# Sniper Game: Operation Dustline

A first person military shooter that runs in the browser. Everything is in `index.html`: the map, the guns, the AI, the sound and the UI. There are no downloads and no build step.

## Play it

Open `index.html` in Chrome, Edge or Firefox. If your browser blocks it when opened as a file, serve the folder instead:

```bash
cd SniperGame/web
python3 -m http.server 8000
```

Then go to http://localhost:8000 in your browser. Click **DEPLOY** and click the game once to capture the mouse.

## Controls

| Action | Key |
| --- | --- |
| Move | W A S D |
| Fire / aim down sights | Left / right mouse |
| Sprint / hold breath while scoped | Shift |
| Jump / crouch | Space / C |
| Reload | R |
| Switch weapon / scope zoom | 1, 2, Q or mouse wheel |
| Frag grenade (hold to cook) | G |
| Knife | V or F |
| Use killstreak | 4 |
| Scoreboard / pause | Tab / Esc or P |

## Modes

* **Team Deathmatch:** you and 5 AI teammates against 6 AI enemies. First team to 50 kills wins, or whoever leads after 10 minutes.
* **Survival:** endless waves that get bigger and more accurate. You have one life. Clearing a wave refills your health and ammo.

## Killstreaks

Kills in a row without dying earn: **UAV Recon** (3), **Mortar Strike** (5, lands where you aim) and **Attack Chopper** (7).

Requires a desktop browser with WebGL and a mouse. All game content is original.
