# Credits
- People: the body, head and hand meshes, shape targets and skin weights are from **MakeHuman**'s bundled assets,
  released under **CC0 1.0** (<https://github.com/makehumancommunity/makehuman>, see its LICENSE.ASSETS.md).
  Our build scripts (tools/men*.py) read them as data; none of MakeHuman's program code is used or shipped.
- Rifle (Springfield Model 1861, from its published measurements), clothes and kit: made for this game.
- Crowd bodies and direction sheet: derivatives of the same CC0 MakeHuman body and original kit above; rank animation, paint and optional hat/beard geometry made here. No additional downloads.

To rebuild: clone the repository above somewhere outside this one, then
`MH=<clone>/makehuman/data blender -b -P tools/men_hands.py` (and likewise `men_rifle.py`, `men.py`).
