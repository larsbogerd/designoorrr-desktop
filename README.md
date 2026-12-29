<div align="center">

<img src="./docs/icon.png" alt="Designoorrr icon" width="88" height="88">

<h1>Designoorrr</h1>

Design hoodies locally in real centimetres, preview them in 3D, and export print-ready files.

**[Download for Windows](https://github.com/larsbogerd/designoorrr-desktop/releases/latest)**

<img src="./docs/screenshot.png" alt="Designoorrr Canvas Mode comparing four hoodie variations side by side">

</div>

- Place text, SVG artwork, images, and badges in real centimetres on the front, back, sleeves, and hood.
- Compare variations side by side in Canvas Mode, swap with `Alt+[` / `Alt+]`, and export contact sheets as PNG.
- Preview on a 3D hoodie with reflective Camera Flash, `.glb` export, and optional Blender Cycles renders.
- Connect an AI assistant over MCP, or import mockups from any AI chat, and export print packs with outlined EPS/PDF and a spec sheet.

<p align="center">
  <img src="./docs/studio-3d.png" alt="Designoorrr 3D Studio previewing a pullover hoodie">
</p>

## Install

| System | File | Updates |
|---|---|---|
| Windows (x64) | `Designoorrr-Setup-*.exe` | Automatic via GitHub Releases |
| Windows (x64) | `Designoorrr-*-portable.exe` | Notifies when a new version is out; replace the file yourself |

No Node.js or extra runtime is needed. Designs are saved locally in `Documents\designoorrr\projects`. You can change this folder in **File â†’ Settings & Updatesâ€¦**.

<details>
<summary>Windows SmartScreen and portable notes</summary>

1. Download the installer or portable `.exe` from the [latest release](https://github.com/larsbogerd/designoorrr-desktop/releases/latest).
2. Because the app is not code-signed yet, Windows SmartScreen may show a warning. If you downloaded it from this release page, select **More info** and then **Run anyway**.
3. The installer installs for your Windows account only and does not ask for administrator permission. The portable `.exe` uses the same projects and settings folder.

</details>

## Optional tools

The 2D editor, Canvas Mode, live 3D preview, Google Fonts, PNG export, and `.glb` export work right away.

Two optional tools can be added inside **Setup & Tools** (opens on first launch, or from **File â†’ Setup & Toolsâ€¦**):

| Tool | Adds | Download |
|---|---|---|
| [Inkscape](https://inkscape.org) 1.4 | Print packs (outlined EPS, PDF, visual spec sheet) | 93 MB |
| [Blender](https://www.blender.org) 5.x | Cycles studio renders (GPU OptiX/CUDA or CPU) | 387 MB |

Selecting **Download & install** downloads the official portable archive, checks its SHA-256 hash, and unpacks it inside Designoorrr's data folder. Existing system installs are detected automatically, or you can pick an `.exe` path manually.

## AI assistant & MCP

Designoorrr works with any AI app that supports MCP:

1. Open **File â†’ Setup & Toolsâ€¦** and expand **Connect an AI Assistant**.
2. Select **Copy setup prompt** and paste it into your AI app.
3. Your agent connects and loads the built-in design guide (`get_design_guide`).

Without MCP, open **File â†’ Import from AIâ€¦** to convert a screenshot, photo, SVG, or HTML mockup:

- **CLI agents (`skills.sh`):**

  ```sh
  npx skills use "https://github.com/larsbogerd/designoorrr-desktop" --skill "designoorrr-import"
  ```

- **Web chats (Claude.ai, ChatGPT):** copy the prompt to generate a `.designoor.zip` file, then open it with **File â†’ Import .designoor.zipâ€¦**.

<details>
<summary>Keyboard shortcuts</summary>

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New design |
| `Ctrl+S` | Save now |
| `Alt+[` / `Alt+]` | Previous or next variation (skips archived) |
| `Ctrl+Z` / `Ctrl+Shift+Z` or `Ctrl+Y` | Undo / redo |
| `Ctrl+D` | Duplicate layer |
| `Delete` / `Backspace` | Delete layer |
| `Arrow keys` (`Shift` for 1 cm) | Nudge 1 mm / 1 cm |
| `Escape` | Deselect |
| `Scroll` (`Shift` for horizontal) | Zoom / pan sideways |
| `Space` + drag or middle mouse | Pan |
| `Shift` while dragging | Move straight |
| `Shift` while rotating | Snap to 15Â° steps |
| `Ctrl` while dragging or rotating | Bypass snapping |
| `Alt` while resizing | Resize from center |

</details>

## License

Copyright Â© 2026 Lars Bogerd. All rights reserved. See [LICENSE](./LICENSE).

Designoorrr is free to download and use for personal and commercial garment design. You own the designs, artwork, renders, and print files you make. Optional Inkscape and Blender downloads are third-party programs under their own GNU General Public Licenses (GPL).
