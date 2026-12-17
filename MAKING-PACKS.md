# Making art packs for Quasar

An art pack adds **icons** to Quasar's map icon picker, a **map style**, or both. A pack is a
folder of PNG pictures and one small description file. It holds no code, fonts or vector
graphics, which is why anyone can install one safely.

The quickest way to learn is to copy a working pack. The **Roads & Trade** example pack has every
part described here: eight icons and a style with its own terrain pictures.

## The folder

```
my-pack/
  quasar-pack.json      what the pack is and what it contains
  icons/
    <id>.png            one picture per icon
  symbols/
    <id>.png            pictures a style scatters over terrain (only if your style uses some)
```

Every other file is ignored: Quasar never reads it. So a README, a license and preview images can
sit beside the pack.

Share a pack in any of three ways:

- **A zip file** of the folder. The pack may sit at the top of the zip, or inside one folder in
  it.
- **The folder itself**: useful while you make the pack.
- **A public GitHub repository**, with the pack at the top level of its default branch. People
  install it from the repository's link (`https://github.com/<owner>/<repo>`). When you push
  changes, they get the new version from **Check for updates**.

## quasar-pack.json

```json
{
  "format": 1,
  "id": "roads-and-trade",
  "name": "Roads & Trade",
  "version": "1.0.0",
  "author": "Your name",
  "license": "CC-BY-4.0",
  "description": "One or two sentences on what's inside.",
  "icons": [
    { "id": "inn", "name": "Coaching inn" },
    { "id": "windmill", "name": "Windmill" }
  ],
  "style": { "name": "Old road atlas", "base": "inked" }
}
```

| Field | Rules |
| --- | --- |
| `format` | Always `1`. |
| `id` | 1 to 40 lowercase letters, digits and dashes (`roads-and-trade`). It must not start or end with a dash, and it can't be `inked` or `flat`. Keep it the same in every version: Quasar uses it to tell a new version of your pack from a different pack. |
| `name` | Up to 80 characters. |
| `version` | Numbers with dots: `1`, `1.2`, `1.2.0`. |
| `author` | Up to 120 characters. |
| `license` | Up to 120 characters. Name a real license, so people know what they may do with your art. |
| `description` | Optional, up to 500 characters. |
| `icons` | Optional, up to 300. Each has an `id` (same rules as the pack id; it is also the file name `icons/<id>.png`) and a `name` of up to 60 characters, shown in the picker. |
| `style` | Optional; see below. |

A pack needs `icons`, a `style`, or both. Any field not listed here is an error, so check your
spelling. Text is shown as plain text: invisible and control characters are removed.

## Icon pictures

- **PNG or WebP.** Quasar redraws every picture as a fresh PNG when it installs the pack.
  Anything else (JPEG, SVG, GIF) is refused.
- **At most 512 pixels on the long side**, at least 8, and at most 1 MB each.
- **Transparent background.** The icon stands on the map.
- **Square, with the ground a sixth of the way up.** Quasar draws a picture in a square 1.44 icon
  units on a side. It centres the picture on the map point and puts the bottom edge 0.26 units
  below it. So in a 512 x 512 picture, the point where your icon meets the ground is at x = 256,
  y = 427. The space below that is for a soft ground shadow.
- **Size by rank.** One icon unit is the height of a big icon such as a city or castle. Quasar's
  own icons are about 0.95 to 1.05 units tall for the biggest places, 0.75 to 0.9 for a town,
  0.55 to 0.7 for a village and 0.4 to 0.5 for a farmstead. Draw yours to the same scale and they
  sit naturally beside the built-in icons; in a 512-pixel picture one unit is 356 pixels.
- A picture that isn't square is scaled to fit the square, its bottom edge on the same line.

To match the inked atlas, light comes from the upper left, the shadow falls to the lower right,
and outlines are dark brown ink (`rgb(58, 44, 30)`), heaviest around the whole icon.

## Map styles

A style takes one of Quasar's built-in styles as its **base**, then changes its colours and,
if you like, the pictures scattered over each kind of terrain.

```json
"style": {
  "name": "Old road atlas",
  "base": "inked",
  "paper": [232, 219, 188],
  "coast": [84, 60, 40],
  "terrain": {
    "grassland": { "colour": [200, 201, 152], "symbols": ["hedgerow-a", "hedgerow-b"], "spacing": 1.15, "size": 0.44 },
    "forest": { "colour": [166, 176, 124] }
  },
  "roads": [170, 58, 40],
  "rivers": [72, 112, 140],
  "borders": [118, 62, 92],
  "labels": [60, 40, 26],
  "waterLabels": [50, 82, 100]
}
```

| Field | What it does |
| --- | --- |
| `name` | Shown in the map style switch, up to 60 characters. |
| `base` | `inked` (watercolour and ink on parchment) or `flat` (clean flat colour). The base decides how the ground is laid, how paths and labels are drawn (and in which fonts), and how the built-in icons look. |
| `paper` | The colour of unpainted ground. |
| `coast` | The colour of coastlines. |
| `terrain` | Per terrain: `grassland`, `farmland`, `forest`, `jungle`, `hills`, `mountains`, `desert`, `badlands`, `swamp`, `snow`, `shallows`, `sea`, `ocean`. Leave a terrain out to keep the base's look. |
| `roads`, `rivers`, `borders` | Path colours. Streams take the river colour; trails stay as dashed ink lines. |
| `labels`, `waterLabels` | Label colours on land and on water. |

Colours are `[red, green, blue]`, each 0 to 255. Every field except `name` and `base` is optional.

For each terrain:

- `colour` is the terrain's wash.
- `symbols` lists up to 12 picture ids from `symbols/`. When given, they replace the base's
  symbols on that terrain (its trees, tufts or peaks). Quasar picks one at random for each spot,
  the same one every time, so list a picture twice as often to make it twice as common.
- `spacing` (0.4 to 3) sets how far apart the pictures stand. 1 is about the distance between a
  forest's trees in the base style.
- `size` (0.3 to 2.5) sets how tall each picture is drawn, in the same unit.

A style may use at most 120 symbol pictures in all.

## Symbol pictures

- PNG or WebP, **at most 256 pixels** on the long side, transparent background, 1 MB at most.
- Quasar stands each picture on its spot at **82% of its height** from the top: draw the ground
  line there. Anything below it hangs just under the spot (a shadow, the near edge of a field).
- The picture's height is drawn as the terrain's `size`. So with `size` 0.44 and a 112-pixel tall
  picture, one spacing unit is 112 / 0.44 = 255 pixels of your picture. Draw at that scale and
  your symbols match the base's line weights.

## Limits

| | |
| --- | --- |
| Icons | 300 a pack |
| Symbol pictures | 120 a pack, 12 a terrain |
| Each picture | 1 MB; icons 512 px, symbols 256 px on the long side |
| A whole pack | 20 MB |
| A zip file | 40 MB, 2,000 entries |
| A GitHub repository | 50 MB, public only |
| Packs in one campaign | 10 |

## Checking your pack

Install it from its folder: in Quasar, open a map, press **Draw**, then **Packs…**, then
**From a folder…**. Quasar reads everything before installing and tells you exactly what's wrong
if something is (a missing picture, a misspelled field, a picture too big). Nothing is installed
until you confirm. Installing again with the same `id` replaces the old version.

## How packs travel

When a GM adds a pack to a campaign, Quasar copies it into the campaign, so everyone at the table
sees the same icons and styles, and campaigns synced through GitHub carry their packs with them.
If a pack is removed from a campaign, its icons show as placeholders and maps in its style draw in
the inked atlas until it is added back. Nothing is lost.
