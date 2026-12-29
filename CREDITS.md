# Credits
- Farmhouse, trench, field kit and all painted sheets (public/world/farm*, trench*, public/men/men-*, held-*, public/kit): made for this game by
  the scripts in tools/ (farm.py, trench.py, kit/field.py, bake/*.py). No photographs, scans or downloaded textures went into them.
- Menu type: **EB Garamond**, © 2017 The EB Garamond Project Authors, **SIL Open Font License 1.1** (<https://github.com/octaviopardo/EBGaramond12>); the Latin part, as served by Google Fonts. The licence ships beside it (`public/fonts/OFL.txt`).
- The cover (`public/title`): our own wolf, crater and soldier, drawn by `tools/cover/` (wolf.py, ground.py, shoot.mjs, then pack.py) and inked as it plays.
- People: the body, head and hand meshes, shape targets and skin weights are from **MakeHuman**'s bundled assets,
  released under **CC0 1.0** (<https://github.com/makehumancommunity/makehuman>, see its LICENSE.ASSETS.md).
  Our build scripts (tools/men*.py, tools/gun_hands.py) read them as data; none of MakeHuman's program code is used or shipped.
- Near faces (`public/men/*-gnm*`, high detail only): baked from **GNM Head 3.0** (Generative aNthropometric Model), Copyright 2026 Google LLC,
  **Apache License 2.0**, <https://github.com/google/GNM>; changed: made-up faces drawn from the model, reshaped, fitted, reduced and painted here.
  No real person's likeness. The licence ships beside them (`public/men/GNM-LICENSE.txt`). Hats, hair and beards are our own.
- Guns (Spencer carbine model 1860 and Colt Navy model 1851, from their published measurements), clothes and kit: made for this game.
- Crowd bodies and direction sheet: derivatives of the same CC0 MakeHuman body and original kit above; rank animation, paint and optional hat/beard geometry made here. No additional downloads.
- How the men move (`public/men/motion.bin`, made by `tools/motion/bake.py`). Only movement was taken, no body, no texture:
  - Recorded from real people: **CMU Graphics Lab Motion Capture Database**, <http://mocap.cs.cmu.edu>, whose terms allow use in
    research and commercial projects and ask for this line: *The data used in this project was obtained from mocap.cs.cmu.edu.
    The database was created with funding from NSF EIA-0196217.* BVH conversion by Bruce Hahne, fetched from
    <https://github.com/una-dinosauria/cmu-mocap>. Takes: 02_01, 09_01, 20_06, 22_12, 77_19, 90_16, 90_18, 104_13, 111_03, 127_25,
    139_02, 139_09, 140_01, 140_04, 140_06, 140_08.
  - Animated by hand: **Quaternius**, Universal Animation Library 1 and 2 (Standard), **CC0 1.0**,
    <https://opengameart.org/content/universal-animation-library> and <https://opengameart.org/content/universal-animation-library-2>.
    Clips: Crouch_Idle_Loop, OverhandThrow, ClimbUp_1m_RM, Death01, Hit_Knockback.
- Grenade in the hand and bayonet: made for this game, in code.
- Sounds: recordings by the people below, cut, layered and mixed for this game by `tools/sound/build.py` (balls going by, shells falling and the ringing ear are made in code; the music is written here and played by the sampled orchestra).
  - Guns: **The Free Firearm Sound Library** by Ben Jaszczak and others, CC0 1.0 (<https://opengameart.org/content/the-free-firearm-sound-library>); **Gunshots** by kurt, CC0 1.0 (<https://opengameart.org/content/gunshots>).
  - Cannon, battle and the word of command: **National Park Service**, Natural Sounds and Night Skies Division, public domain (<https://www.nps.gov/subjects/sound/sounds-cannon.htm>, <https://www.nps.gov/subjects/sound/sounds-battle.htm>, <https://www.nps.gov/subjects/sound/sounds-musket.htm>; terms: <https://www.nps.gov/subjects/sound/gallery.htm>).
  - Men's voices: **Male Grunt/Yelling sounds** by HaelDB, CC0 1.0 (<https://opengameart.org/content/male-gruntyelling-sounds>).
  - Boots, mud, blows, wood, stone, metal, beasts, thunder, all CC0 1.0: <https://opengameart.org/content/fantozzis-footsteps-grasssand-stone>, <https://opengameart.org/content/25-cc0-mud-sfx>, <https://opengameart.org/content/37-hitspunches>, <https://opengameart.org/content/100-cc0-sfx-2>, <https://opengameart.org/content/80-cc0-creature-sfx>, <https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud>.
  - Orchestra: **VSCO 2 Community Edition** by Versilian Studios, CC0 1.0 (<https://github.com/sgossner/VSCO-2-CE>).
- Flags (`public/flags`, `public/world/flags.bin`): painted and reckoned here by `tools/flags/art.js` and `tools/flags/cloth.mjs`; no picture of a surviving flag was copied. What they are drawn after: `docs/history/flags.md`.

To rebuild: clone the repository above somewhere outside this one, then
`MH=<clone>/makehuman/data blender -b -P tools/gun_hands.py` (after `gun_spencer.py` and `gun_colt.py`; likewise `men.py`). For the held things run `python3 tools/bake/held.py folds` before the hands and `python3 tools/bake/held.py 2048` after, all with one `BAKE` folder.

To rebuild the near faces: fetch the two files named in `tools/gnm/fit.json` (it holds their exact revision and checksums) into one folder, then
`GNM=<folder> uv run --with numpy --with scipy --with pillow python tools/gnm_head.py`. Do it again whenever `big`, `lean`, `old` or `haines` is rebuilt:
a head made for another body is turned away and he keeps his plain face.

To rebuild the places: `blender -b --factory-startup -P tools/farm.py` (and `tools/trench.py`), then `python3 tools/bake/farm.py`
(and `trench.py`, `men.py`, `held.py`; they need numpy, scipy and pillow). Walls and cuts are read from src/sector/cover.ts: run both again when it changes.
