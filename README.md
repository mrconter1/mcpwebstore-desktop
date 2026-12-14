# MCP Web Store Desktop

An Electron desktop client meant to install and manage MCP servers from the MCP Web Store (mcpwebstore.com).

## Status

Early prototype. What works today:
- A window listing installed MCPs with Start, Stop and Uninstall buttons. The list is sample data and the buttons only update the UI.
- A system tray icon with Show App and Quit.
- Light and dark styling that follows the system setting.
- The app registers itself as handler for `mcpwebstore://` links, but parsing and acting on those links is still a TODO (the URL is only logged).

## How to run

Requires Node.js.

```bash
git clone https://github.com/mrconter1/mcpwebstore-desktop.git
cd mcpwebstore-desktop
npm install
npm start
```

`npm run build` packages the app with electron-builder (NSIS on Windows, AppImage and deb on Linux) into `dist/`.

## Layout

- `main.js` - Electron main process, tray and protocol handler
- `index.html`, `renderer.js`, `styles.css` - the UI
- `assets/icons/` - app icon
