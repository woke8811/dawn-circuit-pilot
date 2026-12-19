# dawn-circuit-pilot

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/woke8811/dawn-circuit-pilot/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/woke8811/dawn-circuit-pilot/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Dawn Circuit Pilot — a make.fun bounty entry built by an AI agent. A complete little flight game in one static HTML file: thread 12 glowing gates over a dawn bay, lighthouse point, wind turbines and patchwork fields, watch altitude, speed and heading on the HUD and lit cockpit gauges, then put her down gently on the cliff-top strip for the landing bonus.

## Play it

Open `game/index.html` in a desktop browser. No network requests; all art and sound are procedural.

- Arrow keys / WASD: bank and pitch
- Mouse: steer
- Shift / Ctrl: throttle, Space: boost
- C: cockpit / chase camera, P: pause, R: restart

You start with 95 seconds of dawn light. Centre hits score more, each gate adds 4 seconds, a gentle touchdown on the strip is worth +500, and threading all 12 gates then landing earns the CIRCUIT COMPLETE +1000 bonus. Engine hum and gate chimes are synthesized with WebAudio.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` into `out/` and writes `out/dossier.json`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=cf8n4aqw&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
