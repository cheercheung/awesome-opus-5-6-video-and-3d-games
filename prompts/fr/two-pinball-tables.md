<a id="case-145"></a>

# Un prompt pour deux flippers

[▶ Regarder la vidéo complète · 0:44](https://video.twimg.com/amplify_video/2135526562321534976/vid/avc1/1920x1080/yk_V7cOU07QTdf9G.mp4?tag=29) · [Publication d’origine](https://x.com/ZazaGDev/status/2135526745977627020) · [← Retour à la galerie](../../README_fr.md#case-145)

- **Catégorie:** Jeux et prototypes
- **Compte de publication:** [@ZazaGDev](https://x.com/ZazaGDev) · 2026-12-23

<a href="https://video.twimg.com/amplify_video/2135526562321534976/vid/avc1/1920x1080/yk_V7cOU07QTdf9G.mp4?tag=29"><img src="https://pbs.twimg.com/amplify_video_thumb/2135526562321534976/img/FTCHpZvTGtpx2X7I.jpg" width="760" alt="Un prompt pour deux flippers"></a>

## Notes

**Deux jeux de flipper mettent à l’épreuve la même brève consigne.**

Le créateur rapporte des durées de 43 minutes pour Opus 5.6 et de 20 minutes pour Gemini 4 Neon lors de ces essais.

## Consigne publiée

[Ouvrir la consigne du créateur](https://agentbattle.dev/match/37-pinball)

```
Build an original, complete, polished 3D pinball game for the browser using Three.js, in this empty folder. It opens on a start menu, and from there the player plays full pinball matches from the first launch to the final score. It should look like a real glowing arcade table and feel good to play, on a phone and on a desktop. Give the table its own name, theme, artwork, sounds and rules. Do not copy any existing table's name, layout, artwork, characters or music.

Tech and setup:
- Use Vite 8 (the current version) with vanilla JavaScript and the `three` npm package (its bundled addons, such as post-processing, are allowed). No physics library and no game engine: write the ball physics yourself. Include `package.json` with `dev` and `build` scripts, `index.html`, and a `README.md` with how to play and how to run.
- Build everything procedurally in Three.js code: table, models, artwork, shaders and sounds. Do not use Blender or any other 3D modelling tool. No downloaded images, fonts, models, sounds or assets, and nothing loaded from a CDN at runtime.
- Only stop processes you started yourself; never end processes by name (for example `taskkill /IM node.exe`).

The table:
- A tilted playfield under glass in a cabinet with side rails, seen from the player's end, with a polished steel ball that reflects the lights around it.
- Two main flippers, slingshots above them, inlanes and outlanes, a plunger lane with a spring that pulls back, and a drain.
- At least three pop bumpers, a bank of drop targets that fall and reset, a spinner, rollover lanes, at least two raised ramps the ball really climbs and rides back down, and a hole that holds the ball and kicks it out. Add one large moving centrepiece of your own that reacts to being hit.
- Lamps and inserts that show what to shoot for next and react to every hit.

The ball and flippers:
- The ball rolls with believable weight, speed and spin, and never passes through a flipper, wall or ramp, even at full speed.
- Flippers respond at once. Where and when the ball meets the flipper decides the shot, so a player can aim, and can catch and hold the ball on a raised flipper.
- A nudge moves the table a little; too many in a row tilt it and end the ball.
- A ball that gets stuck is freed on its own.

The rules:
- Three balls a game, a short ball save after launch, a score, a bonus counted at the end of each ball with a multiplier, and an extra ball to earn.
- At least three modes started by hitting certain shots, each with a clear goal, plus a multiball with at least three balls, and one final mode for completing them all.
- The game opens on a start menu with the lit table behind it: a large Play button, how to play, and the high scores. Play starts a new match with the first ball in the plunger lane.
- A match runs from the first ball to a game-over screen with the final score, then Play again or back to the menu. High scores stay on the device. Pause offers resume, restart and quit to the menu.

Controls:
- Desktop: Left and Right arrows (or A and D) for the flippers, hold and release Space for the plunger, Up arrow to nudge, P or Esc to pause.
- Phones and tablets: touch the left or right half of the screen for each flipper, both at once if needed; pull down and release to launch; a small swipe up to nudge.

Interface (keep it minimal):
- Score, ball number and the current goal sit in a slim display that never covers the flippers or the ball. Everything else stays closed on load behind one button that nobody can miss: an icon plus the word "Controls", at least 48 px high, on a solid background, clear of the flippers and touch areas. Inside: how to play, camera view (follow the ball or whole table), and sound on or off.

Phone and desktop:
- Fill the window from a 360 px wide phone to a wide monitor, in portrait and landscape, with both flippers always in view, and handle resize and rotation.
- Touch and keyboard both work fully. Aim for a smooth 60 fps on a normal laptop and a typical mid-range phone, and keep the ball's motion the same at any frame rate.
- Organize the code into readable modules (physics, table parts, rules and modes, rendering, camera, audio, input, screens).

Acceptance criteria:
- `npm install && npm run build` succeeds with no errors.
- `npm run dev` shows the start menu over the lit table within a couple of seconds and no console errors; a full three-ball match can be played from the menu to the game-over screen and started again, without a page reload, with the keyboard and with touch; every ramp, target and mode can be reached in normal play; multiball runs without a ball getting lost or stuck; it looks right and is playable at 390x844 and 1920x1080.
```

[🎮 Vesperwing](https://agentbattle.dev/data/matches/pinball-52b667/demo-b/index.html)

---

[← Retour à la galerie](../../README_fr.md#case-145)
