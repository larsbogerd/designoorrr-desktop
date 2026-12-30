---
name: designoorrr-import
description: Converts reference photos, screenshots, mockups, HTML artifacts, SVGs, Figma exports or a written idea into an editable designoorrr garment project, either live through the designoorrr MCP server or as a .designoor.zip file. Use when someone wants to recreate, import or convert a hoodie, crewneck, T-shirt or other clothing design for designoorrr.
---

# Import a design into designoorrr

designoorrr is a garment design studio. A single design uses `design.json` plus an `assets/` folder. Projects can also hold multiple variations. Rebuild what the user brings as separate, editable layers in real centimetres. The result should match their reference and be ready for a print shop.

## Golden rules

1. **Lettering stays text.** Never flatten words into a PNG, and never trace them into an SVG if a text layer can do it.
2. **Original artwork stays untouched.** Do not redraw, simplify or recolour a logo you were given. Attach the original `.eps` when there is one. Never convert its CMYK colours.
3. **Keep clear of the garment.** On a hoodie, back artwork starts at y 15.5 or lower, front artwork ends at y 31 or higher up, and drawstrings hang over the front at x ±4.2. Long sleeve artwork ends above y 53. Only a hoodie has a `hood` zone: never put layers in it on a crewneck or tee.
4. **Check reflective layers twice:** in normal light and in the flash preview.
5. **Say what you guessed.** Name every font, colour or size that you estimated.
6. **Stay in scope.** When creating something new, do not list or inspect existing projects in the workspace for inspiration unless the user specifically asks you to reference or edit them.

## Step 1: Audit the source

Look at everything first, and sort each element into one of these groups:

| What you see | What to do |
|---|---|
| Photo, screenshot or mockup of a garment | Reference only. Measure it, never place it as a layer. |
| Vector logo, emblem or flag (`.svg`, inline `<svg>`, Figma export) | Reuse the file as an `svg` layer. |
| `.eps` original | Attach it to the matching SVG as the untouched original. If there is no SVG, convert a **copy** (Inkscape, Illustrator) and attach the `.eps`. |
| Words and numbers | Rebuild as `text` layers: straight, arched or circular. |
| Stripes, rings, hexes, shields, boxes | Rebuild as `shape` layers. |
| A photo or painting that is part of the print | `raster` layer. Needs 300 DPI: width in cm ≤ pixels ÷ 118. |
| Logo that exists only inside a photo | Ask for the vector file. Until then, use a clearly named placeholder shape. |

For **HTML artifacts**, read the source instead of a screenshot. It holds the exact text, hex colours, font names and inline SVGs. For a **written idea**, ask only about what changes the design, and choose sensible values for the rest.

Then write down for each element: zone, text, font, colours, size, position, and front-to-back order.

**Turning pixels into cm:** a size L body is 60 cm wide from side seam to side seam (S 52, M 56, XL 64, 2XL 69) on every garment.

- `cmPerPx = 60 / body width in px`
- `xCm = (artwork centre x − garment centre x) × cmPerPx`
- `yCm = (artwork centre y − collar seam y) × cmPerPx`

Folds and perspective distort photos. Prefer sizes the user gives you, and round to 0.5 cm.

## Coordinates and values

Pick the garment that the reference shows with `garment.templateId`:

| `templateId` | Garment | `panels` |
|---|---|---|
| `pullover-hoodie-v1` | Pullover hoodie | `body`, `upperSleeves`, `lowerSleeves`, `hood`, `pocket`, `ribs` |
| `crewneck-sweatshirt-v1` | Crewneck sweatshirt | `body`, `upperSleeves`, `lowerSleeves`, `ribs` |
| `heavyweight-tee-v1` | Boxy T-shirt | `body`, `sleeves`, `ribs` (the collar) |

- Each zone starts at its **top centre**. `xCm` goes right as you look at that side, `yCm` goes down.
- `xCm`, `yCm` is the **centre** of the artwork. A 20 cm high print that starts at y 15.5 has `yCm` 25.5.
- `fontSizeCm` is the **height of a capital H**, not a point size. Text has no width: check it in a preview.
- `rotationDeg` turns clockwise.
- Colours are 6-digit hex, such as `#17181A`. Names, `#FFF` and `rgb()` are rejected.

| Garment | Zone | Width × height in cm | Keep clear |
|---|---|---|---|
| Hoodie | `front` | 40 × 46 | Pocket: end at y 31. Drawstrings: x ±4.2, from y 2 down to their length. |
| Hoodie without pocket | `front` | 40 × 52 | Drawstrings only. |
| Hoodie | `back` | 40 × 52 | The resting hood covers y 0 to 14: start at y 15.5. |
| Hoodie | `hood` | 26 × 30 | Stay near y 8 to be seen with the hood down. |
| Crewneck, tee | `front`, `back` | 40 × 52 | Nothing in the way. There is no `hood` zone. |
| Hoodie, crewneck | `left_sleeve`, `right_sleeve` (the wearer's) | 16 × 58 | Upper shoulder from y 0 (patch around y 8). Fabric seam at y 32. Cuff from y 53. |
| Tee | `left_sleeve`, `right_sleeve` | 14 × 16 | Hem stitching below the zone, at y 21.5. |

Good starting points: heart side of the chest `front` 9.5, 11.5 (7 to 10 wide), centre chest `front` 0, 14.5 (24 to 30 wide), back print 28 to 34 wide. On a crewneck or tee, chest artwork sits 1 to 2.5 cm higher and a back print starts around y 7. For size S, stay within 36 cm on front and back.

**Layers.** Every layer needs `id`, `name`, `type`, `xCm` and `yCm`. Later layers print on top.

- `text`: `text`, `fontRef` (`{ "source": "google", "family": "Oswald", "weight": 700 }`), `fontSizeCm`, `fill`. Optional: `letterSpacingCm`, `scaleX`, `scaleY`, `stroke` (`{ "color", "widthCm" }`), and `layout`:
  - `{ "mode": "straight" }`
  - `{ "mode": "arch", "angleDeg": 45 }`: negative bends down.
  - `{ "mode": "circle", "radiusCm": 3, "topText": "…", "bottomText": "…" }`: letters stand outside the radius.
- `svg`: `assetId`, `widthCm`, `heightCm` in the proportions of the file's `viewBox`. Dark artwork on a dark blank needs `"backingBorder": { "widthCm": 0.3, "color": "#E8E6DF" }`.
- `raster`: `assetId`, `widthCm`, `heightCm`, `naturalWidthPx`, `naturalHeightPx`.
- `shape`: `shapeKind` (any of the 21 kinds in the AI guide or `design.schema.json`, such as `circle`, `rect`, `star`, `shield-modern`, `banner`), `widthCm`, `heightCm`, `fill` (or `"none"`), and optionally `stroke`, `strokeWidthCm`, `innerGapCm`, `cornerRadiusCm`.

**`finish`** is the print technique: `matte` (default), `plastisol`, `metallic`, `reflective`, `puff` or `embroidery`. Small lettering has a minimum capital height: 0.35 cm for matte and plastisol, 0.6 for metallic and embroidery, 0.8 for reflective, 1.27 for puff. Reflective film is steel grey until a flash hits it.

**Garment.** `panels` takes the panels of the garment from the table above. Panels you leave out look like `body`. Each has a `color` and a `fabric`: `solid`, `heathered` or `space-dye`, the last two with a `secondaryColor`. For a hoodie, `drawstrings` has `visible`, `lengthCm`, `color` and `tipColor`, and `"pocket": { "visible": false }` leaves out the kangaroo pocket.

## Step 2: Choose a path

- The designoorrr tools (`list_garment_templates`, `create_project`, …) are available: use **Path A**.
- They are not, as in claude.ai or ChatGPT on the web: use **Path B**.

## Path A: live, with MCP

The user can watch in the studio while you work.

1. `list_garment_templates` for garments, with their zones, landmarks and presets in cm, and starter summaries. Pass `includeStarterDesigns: true` for full designs. `get_schema` has every field and limit.
2. `create_project` with a `name` and the `templateId` of the garment. Without one you get a hoodie. Keep the project id it returns.
3. `import_asset` for each artwork file: pass `kind` (`svg`, `raster` or `font`) and the local absolute `filePath` (preferred over `contentBase64`). Add an untouched `.eps`/`.ai` via `originalFilePath` (or `originalFilename` + `originalContentBase64`). Keep the asset id it returns.
4. `search_fonts` for each typeface. Without an exact match, take the closest in width and weight, and tell the user.
5. `add_layer` for each element, from back to front.
6. `patch_garment` for panel colours, fabrics, drawstrings and the pocket, for example `{ "drawstrings": { "lengthCm": 9 } }` or `{ "pocket": { "visible": false } }`.
7. `run_preflight`. Fix every `error`, and fix or explain every `warn`.
8. `render_flat_preview` for each decorated zone. `renderIssues` covers only rendering and asset problems. **Compare it with the reference side by side:** proportions, spacing, letter width, overlaps, clearances. Correct with `update_layer` and render again until they match. For reflective layers, also render with `flash: true`.
9. Show the user the previews, and list what you guessed.

The user may edit at the same time. Read `get_project` before editing, pass `expectedRev` from the latest response on mutation calls so Studio edits are never overwritten, and leave their other layers alone.

### Compare alternatives in Canvas Mode

- Call `list_variations` with `projectId`. Read each label, status and review `notes` before editing. A star means `contender`.
- For 3–5 choices side by side, use `fork_variation` with the same `fromVariationId` and a descriptive `label` for each sibling. Pass the new `variationId` to layer tools. Keep the original and the user's notes intact.
- For empty zones on the same board, pass `blank: true` or `blank: "same-garment"` to `fork_variation` to keep the source garment and color rules. Use `blank: "default"` to reset the garment too. Both keep uploads available.
- Give each variation you make or change a concise `notes` text that sums up what changed, in `fork_variation` or `update_variation_meta`. Add to the user's notes instead of replacing them.
- For “shrink back text 15% on all variations”, call `batch_update_variations` with `projectId`, `target: "all"` and `operations: [{ op: "update_layers", filter: { zone: "back", type: "text" }, scaleFontBy: 0.85 }]`. For a subset, pass its IDs as `target`.
- Recheck preflight, then call `render_comparison_sheet` with `projectId`, the chosen `variationIds` and `includeDetails: true`. Share the PNG. Include review notes only if requested.

## Path B: a file, without MCP

Give the user `<name>.designoor.zip`. They import it with **File → Import .designoor.zip…**.

```text
design.json          at the top level, not inside a folder
assets/crest.svg     each file that design.json refers to
assets/crest.eps     untouched original, if there is one
```

Nothing else may be in the archive. This is a complete, valid `design.json`:

```json
{
  "schemaVersion": "1.0.0",
  "id": "night-shift",
  "name": "Night Shift",
  "garment": {
    "templateId": "pullover-hoodie-v1",
    "previewSize": "L",
    "colorwayName": "Washed Black",
    "drawstrings": { "visible": true, "lengthCm": 9, "color": "#18191B", "tipColor": "#8C929A" },
    "panels": {
      "body": { "color": "#17181A" },
      "upperSleeves": { "color": "#17181A", "fabric": "space-dye", "secondaryColor": "#585E66" }
    }
  },
  "assets": [],
  "zones": {
    "front": {
      "layers": [
        {
          "id": "chest-ring", "name": "Chest ring", "type": "shape", "shapeKind": "double-ring",
          "xCm": 10, "yCm": 11.5, "widthCm": 8, "heightCm": 8,
          "fill": "#2B3A4A", "stroke": "#E8E6DF", "strokeWidthCm": 0.15, "innerGapCm": 1.2
        },
        {
          "id": "chest-ring-text", "name": "Ring lettering", "type": "text",
          "fontRef": { "source": "google", "family": "Oswald", "weight": 600 },
          "fontSizeCm": 0.7, "letterSpacingCm": 0.1, "xCm": 10, "yCm": 11.5, "fill": "#E8E6DF",
          "layout": { "mode": "circle", "radiusCm": 2.9, "topText": "NIGHT SHIFT", "bottomText": "EST 2026" }
        }
      ]
    },
    "back": {
      "layers": [
        {
          "id": "back-title", "name": "Back title", "type": "text", "text": "NIGHT SHIFT",
          "fontRef": { "source": "google", "family": "Oswald", "weight": 700 },
          "fontSizeCm": 5, "xCm": 0, "yCm": 22, "fill": "#E8E6DF",
          "layout": { "mode": "arch", "angleDeg": 45 }, "finish": "reflective"
        }
      ]
    },
    "left_sleeve": { "layers": [] },
    "right_sleeve": { "layers": [] },
    "hood": { "layers": [] }
  },
  "meta": { "rev": 1, "updatedAt": "2026-01-01T00:00:00Z" }
}
```

Artwork needs an entry in `assets`, and a layer that uses its id:

```jsonc
"assets": [{ "id": "crest", "kind": "svg", "path": "assets/crest.svg", "originalSourcePath": "assets/crest.eps" }]

// in a zone's layers, for a file with viewBox "0 0 400 500":
{ "id": "crest-back", "name": "Crest", "type": "svg", "assetId": "crest", "xCm": 0, "yCm": 34, "widthCm": 12, "heightCm": 15 }
```

- Ids use letters, digits, `-` and `_`. Layer ids are unique in the whole design.
- Unknown fields are rejected, so do not add any.
- Convert text inside SVGs to outlines. Leave out scripts, filters and external links.
- Google fonts are downloaded by the app. Do not put them in the archive.
- Set `updatedAt` to the current time.

With code execution, build and check the archive:

```python
import json, pathlib, zipfile

root = pathlib.Path("project")  # holds design.json and assets/
design = json.loads((root / "design.json").read_text("utf-8"))
paths = [asset[key] for asset in design["assets"] for key in ("path", "originalSourcePath") if key in asset]
layers = [layer for zone in design["zones"].values() for layer in zone["layers"]]
ids = [layer["id"] for layer in layers]
assert len(ids) == len(set(ids)), "layer ids must be unique"
assert {layer["assetId"] for layer in layers if "assetId" in layer} <= {asset["id"] for asset in design["assets"]}, "unknown assetId"
with zipfile.ZipFile(f"{design['id']}.designoor.zip", "w", zipfile.ZIP_DEFLATED) as archive:
    for path in ["design.json", *dict.fromkeys(paths)]:
        archive.write(root / path, path)
```

Without code execution, give the user the complete `design.json`, the list of files for `assets/`, and this script.

You cannot render a preview here, so check the numbers: half the height above and below `yCm`, half the width beside `xCm`, against the zone table. Ask the user to open **Print X-Ray** after importing, and to send you a screenshot if something is off.

## Before you finish

- Every word is a text layer with the right spelling.
- Artwork keeps its proportions, and the originals are included.
- Nothing touches the hood shadow, pocket or cuffs, and every zone you used exists on the garment.
- Colours match the source, and dark artwork stands out on dark fabric.
- The user knows which fonts, colours and sizes were estimated.
