# Credits
- People: the body, head and hand meshes, shape targets and skin weights are from **MakeHuman**'s bundled assets,
  released under **CC0 1.0** (<https://github.com/makehumancommunity/makehuman>, see its LICENSE.ASSETS.md).
  Our build scripts (tools/men*.py, tools/gun_hands.py) read them as data; none of MakeHuman's program code is used or shipped.
- Guns (Spencer carbine model 1860 and Colt Navy model 1851, from their published measurements), clothes and kit: made for this game.
- Crowd bodies and direction sheet: derivatives of the same CC0 MakeHuman body and original kit above; rank animation, paint and optional hat/beard geometry made here. No additional downloads.

To rebuild: clone the repository above somewhere outside this one, then
`MH=<clone>/makehuman/data blender -b -P tools/gun_hands.py` (after `gun_spencer.py` and `gun_colt.py`; likewise `men.py`).
