<a id="case-591"></a>

# Eine Riesenschnecke in der Wüste

[▶ Vollständiges Video ansehen · 0:29](https://video.twimg.com/amplify_video/2136941858752536576/vid/avc1/1280x720/gBtmuwBgMjKBHxfR.mp4?tag=29) · [Originalbeitrag](https://x.com/pradeepXkapoor/status/2137028197757989183) · [← Zurück zur Galerie](../../README_de.md#case-591)

- **Kategorie:** Video und Animation
- **Veröffentlichendes Konto:** [@pradeepXkapoor](https://x.com/pradeepXkapoor) · 2026-12-27

<a href="https://video.twimg.com/amplify_video/2136941858752536576/vid/avc1/1280x720/gBtmuwBgMjKBHxfR.mp4?tag=29"><img src="https://pbs.twimg.com/amplify_video_thumb/2136941858752536576/img/0kmfSub4kzogR27-.jpg" width="760" alt="Eine Riesenschnecke in der Wüste"></a>

## Hinweise

**Eine Figur im blauen Umhang durchquert neben einer Riesenschnecke eine farbenfrohe Landschaft.**

Laut Künstler stammt die Animation von Opus 5.6 und der Ton von einem ChatGPT-Audiomodell. Der zitierte Prompt bezieht sich auf den Wüstenfilm.

## Veröffentlichter Prompt

[Prompt der Quelle öffnen](https://x.com/pradeepXkapoor/status/2137028199435677804)

```
You are the director, animator and sound designer of one short film. The style and quality bar below are binding. It must have surreal visuals, vivid colours, absolutely detailed, event rich, "S tier only".

FILM: "THE DESERT THAT REMEMBERS THE SEA" (about 26 s, 1080p60, with sound)
Premise: a small nomad wrapped in a long cobalt-blue cloak crosses blazing orange dunes, leading a giant snail that carries a whole home on its shell (balcony, chimney, lamps, plants, washing). In this desert the sea never quite left: jellyfish drift in the hot air, coral grows as trees, and sand behaves like water when it is touched.
Palette: burning tangerine, apricot and hot-pink sand with magenta and violet shade, cyan and mint sea life, cobalt cloak as the accent. Hard late sun with very long, beautiful shadows. Shadows tell their own story: some belong to creatures that are not there (a whale's shadow passes over the dunes with nothing above it).
World: wind-rippled dunes with crisp crests, spindrift, coral groves in pink and turquoise, anemones that shut when stepped near, half-buried ship ribs, anchors, amphorae, giant shells used as shelters, starfish, hermit crabs living in teapots, footprints and the snail's glistening trail that stay behind them, translucent jellyfish with light passing through on to the sand.
Suggested chain of events (improve it, keep cause and effect): blurred coral in the foreground; nomad and snail enter, cloak snapping in the wind, footprints forming; a step makes rings spread through the sand like water; small sand-fish leap from the crest and dive back in with splashes of sand; a jellyfish settles on the snail's chimney and is shooed off with a broom by an inhabitant of the house; the shadow of a whale slides over them, they look up: nothing; the nomad finds a conch half buried, brushes it off, puts it to an ear, then blows it; one deep note; every grain of sand hums into patterns (Chladni figures); THE TURN: the dunes begin to move as waves, great slow swells of sand roll and break in golden foam, colour floods from the horn outward from orange to deep turquoise as the sand remembers it is water, coral blooms, shoals pour out of the dunes, and the invisible whale fills in from its shadow upward and breaches over them in a tremendous arc with a wave of sand turning to water in the light; the snail's house unfurls a sail and it floats; then the note fades, the sea sinks back to still sand with a new pattern of ripples, a single small fish left in a puddle; the nomad cups it in both hands and carries it on; last beat rhymes with the opening.
Camera: long side-on and high tracking shots that use the long shadows as composition, then a low-to-high swing under the breach.

Style
- A hand-painted miniature world seen from above through a real lens, with one tiny traveller, surreal events and vivid colour. Made in code (three.js), rendered offline at 1920x1080, 60 fps, with sound.
- High three-quarter camera, long lens (field of view 14 to 26 degrees), miniature depth: soft foreground objects drift past close to the lens, the traveller is pin sharp.
- Paint, not plastic. Shade is a COLOUR (cobalt, violet, teal), never grey or black. Light is warm. Two clear families: lit and shade.
- One small traveller whose clothing is the strongest accent in the frame. Hats, hoods and umbrellas hide the face; the acting is in the body.
- Layered life: at any moment 5 or more things are alive at different scales and speeds.

How it is drawn
- Every surface has brush strokes that stay fixed to it, also when it moves. A painterly filter then gathers fine detail into dabs, with paper grain on top.
- Lens blur and motion blur are real: average many renders per frame, spread over the lens and over the shutter time.
- Everything is a function of time, so any frame can be drawn on its own: no accumulated state, no unseeded randomness. Bake simulations in advance.

The bar (S tier). A film that misses any of these is not finished
1. Any paused frame is a poster. Clear focal point, three depth layers, big value shapes that read at thumbnail size, a limited palette with one accent. No empty areas, no bare planes, no visible primitives (a bare sphere, cone or box reads as programmer art: bevel, taper, layer, notch, paint it).
2. Detail at three scales everywhere the lens is sharp: silhouette, form, and small touches (stitching, moss, ropes, crumbs, chipped paint, tiny footprints, reflections, shadows of things off screen).
3. Event rich. Something new and surprising begins every 2-3 seconds, each caused by the one before, growing to one jaw-dropping turn near 65-80 %, then a last beat that rhymes with the opening. Plus at least 8 small "nobody will notice" details; list them with times.
4. Surreal but physical. The impossible thing obeys weight, contact, wake, splash and shadow.
5. Motion flows. Never move, stop, next move. Overlap actions, carry velocity through poses, add follow-through, uneven timing, constant small life. But give actions room to land; no frantic speed, no fast blinking. The camera never stops dead and never jerks. Feet do not slide; contacts hold; parts do not pass through each other.
6. Real acting. The traveller notices, hesitates, reaches, stumbles, looks up. Legs, arms, cloth and carried things all respond, with IK for contacts.
7. Sound made for the picture: ambience, foley on every visible event, and a small tender score that lifts at the turn. No clipping, no clicks, real variation. Sound and picture read the same event times, so they cannot drift.

How to work
1. Write a brief plan: timeline with exact times, camera path, palette hexes, the 8+ hidden details. Put event times in one file, used by both the picture and the sound. Prove the sand first (dune heightfield shared by JS for contact and GLSL for display, ripples, crest glow, ring waves, sand-to-water colour front) in stills.
2. Block everything roughly and check the whole timeline as a contact sheet and a preview before detailing. Fix story, scale and camera now.
3. Detail, light and animate in passes. After each pass look at full-size frames as well as sheets, and at closely spaced frames (0.1 s apart) of every important action. Judge harshly against the bar: name the three weakest things in the film and fix them. Do at least five such rounds. Do not settle for the first version that works.
4. Make the score and sound effects; check peaks, clicks and sync numerically.
5. Render the final film at 48 samples a frame and join it with the sound. Then check the FINAL file and look at it, including sections at full size. If anything falls below the bar, fix it and render again.
Report back: the length, the event timeline, the hidden details, and honestly what is still weakest.
```

---

[← Zurück zur Galerie](../../README_de.md#case-591)
