# Manhattan — Marvel

A pixel-art map of Manhattan with scenes from the Marvel films and series drawn into it. Drag it, zoom it, and find the Avengers on Park Avenue.

**Open the map: <https://oscarcarrotluo.github.io/pixel-marvel/>**

[![Park Avenue](preview.png)](https://oscarcarrotluo.github.io/pixel-marvel/)

## How to use it

- Pick a folder tab to travel to a place. The open tab moves to another scene every 8 seconds; click it again to move on at once.
- Drag the picture to look around. Use the mouse wheel or pinch to zoom. The scenes start changing again 40 seconds after you stop.
- Click the large title to open the [scene atlas](https://oscarcarrotluo.github.io/pixel-marvel/atlas.html), where you can search by film, series, character or place and jump back to the map. The atlas is in Chinese and contains spoilers.
- The first visit downloads about 20 MB, which the browser then caches. Each new neighbourhood loads its own data when you reach it.

## Run it on your computer

The page needs a web server, so opening the file directly will not work. In this folder, run:

```
python -m http.server 8000
```

Then open <http://localhost:8000/>.

## Files

| Path | Contents |
| --- | --- |
| `index.html` | The folder tabs and frame |
| `map/` | The map page, the Marvel scenes and their distant views |
| `city/` | The base map of Manhattan: distant tiles, drawing engine and city data |
| `atlas.html`, `pictures/`, `places/` | The scene atlas and its pictures |
| `credits.html` | Sources and licences (in Chinese) |

Close views are drawn in your browser. Distant views use tiles drawn in advance. This repository holds the finished page, so there is no build step.

## Rights

This is a non-commercial fan work. It is not affiliated with or endorsed by Marvel, Disney, Sony Pictures or any other rights holder. Characters, titles and trademarks belong to their respective owners. Everything was drawn for this map, with no film footage or stills.

The original artwork, drawing engine and other original parts are all rights reserved. The map contains data © OpenStreetMap contributors, and the map data in `city/detail` is available under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See [sources and licences](https://oscarcarrotluo.github.io/pixel-marvel/credits.html) for all other data, artwork and fonts.
