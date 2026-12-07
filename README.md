# Venge.io Game Assets Archive - K!7
(Just a note: I've scraped the latest venge.io assets. Things might change with future updates, but I'll push new commits here whenever the game gets updated. Since we all know the game doesn't receive updates on a regular basis, this should work fine for now.)

Archived asset repository for [venge.io](https://venge.io) modders.
## Overview
- **Total downloadable assets:** 2620
- **Original Config:** [`config.json`](./config.json)
- **Asset Index Manifest:** [`assets_index.json`](./assets_index.json)

## Directory Structure & How It's Used

- `files/assets/<asset_id>/<version>/<filename>` - Mirrors the PlayCanvas server layout directly. Assets are fetched straight from these paths for live previews, texture/audio editing, and building Resource Swapper mod packages.
- `assets_index.json` - JSON mapping of Asset ID -> Name -> Type -> Path -> Live URL -> Size, used to index and search assets quickly without parsing the full config.
- `config.json` - Full PlayCanvas asset and material registry, used to resolve model-to-texture mappings, materials, and scene references.

