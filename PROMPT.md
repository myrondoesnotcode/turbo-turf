# The prompt behind Turbo Turf: World Tour

This is the brief Claude Code (Opus 5.6) built the game from, lightly tidied: notes about my own computer and accounts are removed. Some things changed while building. Play the result: https://myrondoesnotcode.github.io/turbo-turf/

---

Build the complete game. It is a 3D lawn-mowing game for the browser, successor to https://github.com/myrondoesnotcode/turboturf. You mow the world's most famous lawns. It should make people say wow in the first five seconds and "one more lawn" after every level.

## Ground rules
- Make all the decisions, so do not stop for design approvals. Send screenshots at milestones and keep going.
- Spend nothing: no paid services, credits, trials or new accounts.
- Tools: code, Blender (scripted), and CC0 assets from Poly Haven and ambientCG. Record each asset, source and licence in CREDITS.md. For any other download source, ask first.
- Local git commits are fine. Do not create a GitHub repo, push, deploy or publish; I play it first.

## Feel comes first
Mowing must be fun with no goals at all. Weighty handling, a crisp cut edge, flying clippings, an engine that strains in thick grass, a subtle camera response. Prototype this with a box mower and tune it before building content.

## The look
Close to a photograph, with a strong time of day for each place. Physically based materials, soft long shadows, light through the blades, haze, dew, restrained post-processing. No neon green, plastic surfaces, heavy bloom, or generic glass-card menus.

Grass gets the most effort:
- Real instanced blades, varied in height, colour, lean and clumping. No bald ground or visible pop-in.
- Wind gusts travel across it, and blades bend away from the mower.
- A lawn texture stores cut height and mowing direction. Direction leans the blades, so stripes come from the lighting and are never painted on.

## The lawns
Each one needs its own light, sound and one new idea. Suggested tour; change it if you find something better:
1. **Home garden**, golden hour. Teaches the basics without a text wall.
2. **The White House South Lawn**, bright morning. Precision: mow a pattern in front of the fountain, with Marine One's rotor wash flattening the grass.
3. **A grand football stadium**, under floodlights. Perfect stripes before kick-off while the stands fill.
4. **Palace of Versailles**, soft haze. Parterres, hedges and fountains; tight, elegant routes.
5. **Stonehenge**, misty sunrise. Wild tall grass and roaming sheep that eat it.
6. **The Moon**, as the secret last level. Low gravity, a glass dome, Earth overhead.
Real places are simplified but instantly recognisable from the start camera. No real people, team names or logos.

## The game
- Finishes at 98% cut, then the rest clears in a satisfying sweep.
- Up to three stars from time, stripe quality and damage. A clean-line combo rewards long straight passes.
- The bag fills and needs emptying. Hazards suit the place: flowerbeds, sprinklers, gnomes, a dog, sheep.
- Several mowers with truly different handling: push mower, ride-on, and an absurd rocket mower. Stars unlock mowers and lawns; no grind.
- A relaxed Zen mode, with no timer, on every unlocked lawn.
- Finale: engine off, ambience up, camera rises to a drone reveal of the finished stripes, with a before/after image to save.
- A beautiful level select, plus title, pause, restart, settings, mute, reduced motion and saved progress.
- WASD or arrows, mouse look, gamepad, and touch controls that feel designed for phones.
- Original adaptive music and engine sound generated in code. Do not reuse the old MP3; its rights are unknown.
- No driver unless they look convincing.

## Tech
Vite, TypeScript, Three.js with WebGPU and a working WebGL 2 fallback. Read current docs first. Load each lawn on demand; first load under 25 MB. Automatic quality levels. Target 60 fps at 1080p on this Mac while mowing, and 30 fps on a recent phone.

## Build order
1. Grass, light and cutting with a box mower. At least three improvement rounds.
2. Home garden finished to final quality, with the whole game loop. This sets the bar.
3. The White House, then the other lawns one at a time, each fully finished before the next.
4. Mowers, unlocks, Zen mode, music and menus polish.
5. A full playthrough, balance, performance and bug pass.
If something must give, cut a lawn, never the quality of the grass or handling. Say what was cut.

## Check your own work
- Play every level in the browser from start to finish. Automated input can help, but also judge real play.
- For each lawn, screenshot the start view, low across the grass, the cut edge and the drone reveal. Compare with real photos, name the three things that look most fake, and fix them.
- Ask after each level: where did it get boring, unfair or confusing? Fix that.
- Measure frame rate while mowing. Test the WebGL fallback and a phone-size touch view. State plainly what was not tested, such as a physical phone.
- Keep STATUS.md current after each step.

## Done means
One command starts it. Every lawn can be finished, stars and unlocks save, there are no console errors, and the performance figures are measured and reported. Finish with screenshots of every lawn, how to run it, and an honest list of weak spots.
