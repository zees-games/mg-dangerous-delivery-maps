![Dangerous Delivery Maps banner](https://raw.githubusercontent.com/zees-games/mg-dangerous-delivery-maps/main/docs/banner.png)

Mountain roads for [mg-dangerous-delivery](https://github.com/zees-games/mg-dangerous-delivery). Each mountain has one road, generated from a community map. Only the road's shape is used; no geometry, textures or models of the original are shipped.

## Download / Getting started

This is a content pack for a GameSpice game, not a standalone download. Install [Godot 4.7](https://godotengine.org/download), then let [gs-bootstrap](https://github.com/gamespice-platform/bootstrap) clone the game and link this pack into it:

```bash
git clone https://github.com/gamespice-platform/bootstrap.git
cd gs-bootstrap
./bootstrap.sh
```

A ready-to-play bundle is not available yet; it is planned with the games' next release.

## What's in it

| What | Count | Which |
| --- | --- | --- |
| Maps (`provides.json`) | 3 | Fork, Boreas, Southside |

## Using it

A server mounts the pack with `maps: add: gamemann/mg-dangerous-delivery-maps`. `routes/` holds each route (`dd_<map>.json`) and its map (`<map>.json`); the game sorts them by `kind`. `tools/publish.sh` publishes the pack.

The routes are made by `adapters/mg-dangerous-delivery/bsp_route.py` in gs-map-convert. The game's `headless_passable` test walks every road here.

## Quality and ongoing improvement

The models, textures, animations, sounds and maps in this pack are improved automatically and recursively by AI agents. [Nightly](https://github.com/gamemann/nightly) keeps a board of improvement items. Agents pick up an item, make the change, render fresh frames and check them with a visual judge. Judge findings become new items, and the loop repeats until the result is production quality. Improvements ship as new pack versions, and the screenshots in this README are re-shot each time. Some assets are still low quality today.

## Status

This repository is still a big work in progress and in active development. A lot already works, but it is not ready for general release or use yet: expect rough edges, crashes and breaking changes. No dates are promised.

- Maps are imported and converted progressively, so some are rough (geometry, textures, entities) and quality keeps improving; see the quality note above.
- It is meant for games built on GameSpice (see [gs-bootstrap](https://github.com/gamespice-platform/bootstrap)) and is one part of a very large codebase: many addons and many games, which is a big part of why things take time to finish and polish.
- Report problems on the [issue tracker](https://github.com/zees-games/mg-dangerous-delivery-maps/issues).

## Credits

| Map | Author | Source | Licence |
| --- | --- | --- | --- |
| `gm_fork` | Blueberry_pie | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=326332456) | none stated |
| `gm_boreas` | Blueberry_pie | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1572373847) | none stated |
| `rp_southside` | Fishke | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2010286798) | none stated |

The authors are credited here, in [licence.json](licence.json) and in each document's `author` field.

If you made one of these maps and want it removed, open an issue at <https://github.com/zees-games/mg-dangerous-delivery-maps/issues> and it goes.

Everything else is MIT, see [LICENSE](LICENSE).
