# GTA 6 Secrets Map

An interactive, mobile-friendly map of the secrets in Grand Theft Auto VI: money spots, safe codes, heists, collectibles and step-by-step guides for the hidden adventures.

**[Open the map](https://knifur.github.io/Gta6-karta/)**

The map interface is in Swedish.

![The map on desktop](docs/screenshot-desktop.webp)

## Features

- **18 guided adventures** that take you through each step in order, with directions for every stop
- **25 checklists** covering unique cars, SCOOP containers, rare animals to hunt, safes and their codes, hidden cash, bank and store robberies, jewelry heists, gang operations, cocaine flamingos, collector cards, ATMs, unique weapons, luxury watches, gold doubloons, meteorites, shipwrecks, buried treasure, tattoo magazines, easter eggs and where to sell your loot
- **More than 2,500 marked locations**, plus over 1,000 store and building names that appear as you zoom in
- **Progress saved in your browser**, so completed steps stay crossed out the next time you visit
- **Built for phones** with a bottom sheet you can drag, plus light and dark themes
- **No ads, no tracking and no accounts**; it is a plain static site

<img src="docs/screenshot-mobile.webp" alt="The map on a phone" width="320">

## Run locally

The site is plain HTML, CSS and JavaScript with no build step. Serve the folder with any static web server, for example `python -m http.server 8000`, then open http://localhost:8000. Opening index.html directly from disk will not load the map tiles in most browsers.

## Project structure

- `index.html`: page, styles and map logic
- `data/map-data.js`: adventures, labels and places
- `assets/`: Leaflet and the overview map image
- `tiles/`: detail map tiles (2048 px, WebP)
- `version.txt`: build id; open pages offer a reload when it changes

## Credits

- Map data and base map tiles: [Open GTA 6 Map](https://github.com/fbritoferreira/gta6) by fbritoferreira, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cropped and combined for this map.
- Substation positions adapted from LibertyCity.
- Map engine: [Leaflet](https://leafletjs.com) 1.9.4, BSD 2-Clause License. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Disclaimer

This is an unofficial fan project. It is not affiliated with, endorsed by or connected to Rockstar Games or Take-Two Interactive. Grand Theft Auto and GTA are trademarks of Take-Two Interactive Software, Inc. The game's map art and related names belong to their respective owners.

## License

The code in this repository is released under the [MIT License](LICENSE). Map imagery and place data keep their original licenses listed under Credits.
