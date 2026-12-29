<div align="center">

<img src="./docs/icon.png" alt="Designoorrr icon" width="88" height="88">

<h1>Designoorrr</h1>

Local hoodie design studio with 3D previews, print-ready exports, and AI support.

**[Download for Windows & macOS](https://github.com/larsbogerd/designoorrr-desktop/releases/latest)**

<img src="./docs/screenshot.png" alt="Designoorrr Canvas Mode comparing four hoodie variations side by side">

</div>

- Place text, SVG artwork, images, and 21 vector badge shapes on the front, back, sleeves, and hood with exact print sizing.
- Group layers, build reusable emblems, compare variations side by side in Canvas Mode, swap with `Alt+[` / `Alt+]` (`Option+[` / `Option+]`), and export contact sheets as PNG.
- Preview on a 3D hoodie with reflective Camera Flash, `.glb` export, and optional Blender Photo Render stills.
- Connect an AI assistant over MCP, or import mockups from any AI chat, and export print packs with outlined EPS/PDF and a visual spec sheet.

<p align="center">
  <img src="./docs/studio-3d.png" alt="Designoorrr 3D Studio previewing a pullover hoodie">
</p>

## Install

| System | File | Updates |
|---|---|---|
| Windows (x64) | `Designoorrr-Setup-*.exe` | Automatic via GitHub Releases |
| Windows (x64) | `Designoorrr-*-portable.exe` | Notifies when a new version is out; replace the file yourself |
| macOS (Apple Silicon) | `Designoorrr-*-arm64.dmg` | Notifies when a new version is out (drag to Applications) |
| macOS (Apple Silicon) | `Designoorrr-*-arm64.zip` | Direct `.app` archive |

No Node.js or extra runtime is needed. Designs are saved locally in `Documents/designoorrr/projects`. You can change this folder in **File → Settings & Updates…**.

<details>
<summary>Windows SmartScreen & macOS Gatekeeper notes</summary>

**Windows**
1. Download the installer or portable `.exe` from the [latest release](https://github.com/larsbogerd/designoorrr-desktop/releases/latest).
2. Because the app is not code-signed yet, Windows SmartScreen may show a warning. If you downloaded it from this release page, select **More info** and then **Run anyway**.
3. The installer installs for your Windows account only and does not ask for administrator permission. The portable `.exe` uses the same projects and settings folder.

**macOS (Apple Silicon)**
1. Open the `.dmg` and drag **Designoorrr** into **Applications**.
2. Because the app is ad-hoc signed and not notarized yet, macOS may block the first launch. Right-click **Designoorrr** in Applications and choose **Open** (or allow it in **System Settings → Privacy & Security**).

</details>

## Optional tools

The 2D editor, Canvas Mode, live 3D preview, Google Fonts, PNG export, and `.glb` export work right away.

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
| `Ctrl+N` | New design |
| `Ctrl+S` | Save now |
| `Alt+[` / `Alt+]` | Previous or next variation (skips archived) |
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
