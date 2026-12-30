<div align="center">

<img src="./docs/icon.png" alt="Designoorrr icon" width="88" height="88">

<h1>Designoorrr</h1>

Local garment design studio with 3D previews, print-ready exports, and AI support.

**[Download for Windows & macOS](https://github.com/larsbogerd/designoorrr-desktop/releases/latest)**

<img src="./docs/hero.png" alt="Designoorrr — Design in 2D. Preview in 3D. Export for print.">

</div>

- Design across **Pullover Hoodies** (with toggleable kangaroo pocket), **Crewneck Sweatshirts**, and **Heavyweight Tees**, switching garments on the fly while keeping your artwork intact.
- Place text (with double-click inline canvas editing), SVG artwork, raster images, and 21 vector badge shapes across front, back, sleeves, and hood in real physical centimeters.
- Group layers, build asset-capable reusable emblems in the **Emblem Library** (shareable as `.designoor-emblem.zip`), compare designs side by side in **Canvas Mode**, star favorites, use native-style right-click menus, and export PNG contact sheets.
- Preview live in 3D across **S–2XL** proportions with reflective Camera Flash, **Hood down / Hood up** poses, `.glb` export, and cancellable Blender Photo Render stills with live ETA.
- Connect an AI assistant over MCP, or import mockups from any AI chat, and export print packs with outlined EPS/PDF and a visual spec sheet.

<p align="center">
  <img src="./docs/screenshot.png" alt="Designoorrr Canvas Mode comparing Pullover Hoodie, Crewneck Sweatshirt, and Heavyweight Tee designs side by side">
</p>

## Install

| System | File | Updates |
|---|---|---|
| macOS (Apple Silicon) | `Designoorrr-*-arm64.dmg` | Automatic in-app |
| macOS (Apple Silicon) | `Designoorrr-*-arm64.zip` | Direct `.app` archive (automatic in-app once placed in Applications) |
| Windows (x64) | `Designoorrr-Setup-*.exe` | Automatic in-app |
| Windows (x64) | `Designoorrr-*-portable.exe` | Notifies in-app when a new version is out; replace the file yourself |

No Node.js or extra runtime is needed. Projects are saved locally in `Documents/designoorrr/projects`. You can change this folder in **File → Settings & Updates…**.

<details>
<summary>Windows SmartScreen & macOS install notes</summary>

**macOS (Apple Silicon)**
1. Open the `.dmg` and drag **Designoorrr** into **Applications** on first install.
2. From `v0.2.0` onward, Designoorrr opens cleanly with no Gatekeeper warning and installs future updates automatically in-app.
3. If you are upgrading from `v0.1.x`, install `v0.2.0` from the `.dmg` once. All subsequent updates happen automatically inside the app.

**Windows**
1. Download the installer or portable `.exe` from the [latest release](https://github.com/larsbogerd/designoorrr-desktop/releases/latest).
2. Because the Windows build is not code-signed yet, Windows SmartScreen may show a warning. If you downloaded it from this release page, select **More info** and then **Run anyway**.
3. The installer installs for your Windows account only and does not ask for administrator permission. The portable `.exe` uses the same projects and settings folder.

</details>

## Optional tools

The 2D editor, Canvas Mode, live 3D preview, Google Fonts, Emblem Library, PNG export, and `.glb` export work right away.

Two optional tools can be added inside **Setup & Tools** (opens on first launch, or from **File → Setup & Tools…**):

| Tool | Adds | Download (Win / macOS) |
|---|---|---|
| [Inkscape](https://inkscape.org) 1.4 | Print packs (outlined EPS, PDF, visual spec sheet) | 93 MB / 150 MB |
| [Blender](https://www.blender.org) 5.x | Photo Render studio stills (GPU OptiX/CUDA/Metal or CPU) | 387 MB / 330 MB |

Selecting **Download & install** downloads the official archive, checks its SHA-256 hash, and unpacks it inside Designoorrr's data folder. Existing system installs are detected automatically, or you can pick an app or executable path manually.

## AI assistant & MCP

Designoorrr works with any AI app that supports MCP:

1. Open **File → Setup & Tools…** and expand **Connect an AI Assistant**.
2. Select **Copy setup prompt** and paste it into your AI app.
3. Your agent connects and loads the built-in design guide (`get_design_guide`).

Without MCP, open **File → Import from AI…** to convert a screenshot, photo, SVG, or HTML mockup:

- **CLI agents (`skills.sh`):**

  ```sh
  npx skills add https://github.com/larsbogerd/designoorrr-desktop --skill designoorrr-import
  ```

- **Web chats (Claude.ai, ChatGPT):** copy the prompt to generate a `.designoor.zip` file, then open it with **File → Import .designoor.zip…**.

<details>
<summary>Keyboard shortcuts</summary>

On macOS, use `Cmd` for `Ctrl` and `Option` for `Alt`.

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New project |
| `Ctrl+S` | Save now |
| `Alt+[` / `Alt+]` | Previous or next design (skips archived) |
| `Double-click text` | Edit text inline on the 2D canvas |
| `Right-click` | Context menu (layers, canvas, designs, emblems) |
| `Ctrl+Z` / `Ctrl+Shift+Z` or `Ctrl+Y` | Undo / redo |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy, cut, paste layers (across zones) |
| `Ctrl+D` | Duplicate layer |
| `Ctrl+G` / `Ctrl+Shift+G` | Group / ungroup selected layers |
| `[` / `]` | Send backward / bring forward |
| `Delete` / `Backspace` | Delete layer |
| `Arrow keys` (`Shift` for 1 cm) | Nudge 1 mm / 1 cm |
| `Escape` | Deselect |
| `Scroll` (`Shift` for horizontal) | Zoom / pan sideways |
| `Space` + drag or middle mouse | Pan |
| `Shift` while dragging | Move straight |
| `Shift` while rotating | Snap to 15° steps |
| `Ctrl` while dragging or rotating | Bypass snapping |
| `Alt` while resizing | Resize from center |

</details>

## License

Copyright © 2026 Lars Bogerd. All rights reserved. See [LICENSE](./LICENSE).

Designoorrr is free to download and use for personal and commercial garment design. You own the designs, artwork, renders, and print files you make. Optional Inkscape and Blender downloads are third-party programs under their own GNU General Public Licenses (GPL).
