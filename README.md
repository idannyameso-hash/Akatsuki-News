# Akatsuki News — KWGT Widget Preset

An aged Japanese-newspaper collage widget for Android, built with [Kustom Widget Maker (KWGT)](https://kustom.rocks/store). Aged parchment, ink-black blocks, red Akatsuki clouds, RSS-driven headlines.

- **Format:** KWGT preset (`.kwgt`)
- **Size:** 4×8 (aspect ratio 1:2), 250 × 500 dp design grid
- **Style:** flat shapes, no gradients/glow/drop shadows — distressed print feel

![preview](preview/preset_thumb_portrait.jpg)

## Install

1. Copy `Akatsuki_News.kwgt` to your phone (e.g. `/Download`).
2. Add a KWGT widget to your home screen and tap it to open the editor.
3. Open the ☰ menu → **Load preset** → **Import** → select `Akatsuki_News.kwgt`.
4. Pick **AkatsukiNews** from the list, then **Save**.
5. Resize the widget to **4×8** and disable any launcher padding.

## Customize

| Setting | Where | Default |
|---|---|---|
| RSS feed | Globals → `feed_url` | `https://www.japantimes.co.jp/feed/` |
| Colors | Globals → `c_paper` / `c_ink` / `c_red` / `c_rule` | `#CFC2A8` / `#1C1A17` / `#A32A2E` / `#1C1A17` @35% |
| Headlines | auto from `feed_url` (entries 0–3) | refresh every 30 min |
| Tap headline | opens that entry's link | — |
| Tap masthead 暁 | force feed refresh (`TEXT_UPDATE`) | — |

All layer colors are bound to the three palette globals, so editing them recolors the whole widget.

## Layout (13 layers, bottom → top)

1. Parchment base, corner radius 6, 2 dp ink border
2. Black side strip (54 dp)
3. Vertical 忍の意志 (26 dp)
4. Vertical date 東京 · `<date>` (11 dp, uppercased)
5. Akatsuki cloud, top-right (partly off-canvas)
6. Masthead 暁 / NEWS / DAILY EDITION
7. Double rule (2 dp + 0.5 dp)
8. Headline 01 (featured, red index, max 3 lines)
9. Headlines 02–04 (red indices, max 2 lines, 1 dp rules)
10. Quote panel — vertical 夢は、終わらない (15 dp)
11. Broken-ring 暁 seal (bottom-right, red)
12. Akatsuki cloud, bottom-left (partly off-canvas)
13. Paper-grain texture (22%)

## Repository contents

```
Akatsuki_News.kwgt          # the importable preset
preview/                    # portrait + landscape thumbnails
build/                      # source used to (re)package the preset
  preset.json               # full preset definition (globals + 27 modules)
  fonts/NotoSerifJP-Black.otf
  bitmaps/                  # cloud, seal ring, paper grain (hashed names)
```

## Notes

- RSS uses the documented Kustom form `$wg(gv(feed_url), rss, N, title|link)$`.
- The bundled font is a subset of **Noto Serif JP Black** (SIL Open Font License 1.1).
- Layer count is 27 modules (under the recommended 40 cap); no heavy bitmaps.
