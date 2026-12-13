# Building from source

The addon in the repository is ready to drop into `garrysmod/addons/`. It was generated from frame folders by the `gmod-sprite-npc` command of [modwright](https://github.com/m4bwav/modwright), an agent plugin for modding PC games. modwright writes the shared nextbot base, one entity file per zombie, the spawn menu entries and `addon.json` from a JSON spec.

`tools/make_images.py` builds the banner, logo and gallery images from the cut-out stills, and `tools/make_wiki.py` writes these wiki pages from `tools/zombies.json`.
