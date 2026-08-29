# Getting Started

## Before installing

GNOME Widget Panel currently supports GNOME Shell 46–50 and is alpha software. Check your GNOME version in **Settings → System → About**, and pick the matching plugin version from the [support matrix](https://github.com/mpashka/gnome-widget-panel/blob/main/CHANGELOG.md).

## Install

**[⬇ Download the latest release](https://github.com/mpashka/gnome-widget-panel/releases/latest)**

### Option 1 — from the GNOME Extensions store

The store listing is still under review, so this route may not be available to you yet.

1. Open the [extension page on extensions.gnome.org](https://extensions.gnome.org/extension/10381/gnome-widget-panel/) in a browser that has the GNOME Shell browser integration installed.
2. Toggle the switch on the page to install and enable the extension.

Alternatively, search for "GNOME Widget Panel" in the **Extension Manager** app and install it from there.

### Option 2 — from the release zip

This works today and needs no browser integration.

1. Download `gnome-widget-panel@mpashka.github.com.shell-extension.zip` from the [latest release](https://github.com/mpashka/gnome-widget-panel/releases/latest).
2. Install it:

   ```bash
   gnome-extensions install --force ~/Downloads/gnome-widget-panel@mpashka.github.com.shell-extension.zip
   ```

3. **Log out and back in.** GNOME Shell caches an extension's code for the lifetime of the session, so a freshly installed extension only becomes loadable after a new login. (On X11, <kbd>Alt</kbd>+<kbd>F2</kbd> → `r` is enough; on Wayland it is not.)
4. Enable it:

   ```bash
   gnome-extensions enable gnome-widget-panel@mpashka.github.com
   ```

   or switch it on in the **Extensions** / **Extension Manager** app.

### Option 3 — from source

For development, or to run the newest unreleased code, clone the repository and run `./install.sh`; see the [README](https://github.com/mpashka/gnome-widget-panel#readme) and the [developer workflow](https://github.com/mpashka/gnome-widget-panel/blob/main/docs/process/development.md).

## Set up your panel

Open the settings with the gear button next to the extension in **Extensions** / **Extension Manager**, or run:

```bash
gnome-extensions prefs gnome-widget-panel@mpashka.github.com
```

Everything lives on one screen and applies to the running panel immediately.

![The settings window](https://raw.githubusercontent.com/wiki/mpashka/gnome-widget-panel/images/settings.png)

1. Add, remove, reorder (drag the handle) or disable widgets. Changes appear immediately.
2. Give a widget its own settings with its gear button — icon, label, colours, width, update interval or tooltip, depending on the widget.
3. Under **Panel layout**, choose where the panel snaps and whether it is a horizontal bar or a vertical strip.
4. Under **Main panel (top bar)**, choose:
   - **Visible** — leave GNOME's top bar unchanged. This is the default.
   - **Auto hide** — hide it until you reach the top edge or open Overview.
   - **Hidden** — keep it hidden.
5. Start with **Auto hide** if you want more space while keeping easy access to the original top bar.

The default panel contains GNOME Action, Applications, Places, Keyboard layout, App notifications, CPU load, AI agent usage, Clock and System status.

## Move and collapse the panel

The six-dot handle at the start of the panel is its grip:

- **Drag** it to move the panel anywhere on screen.
- **Right-click** it for the panel menu — Collapse/Expand, settings, release notes, the store page, and the bug and feature forms.
- **Middle-click** it to toggle the indicator drawer.

Choosing **Collapse** hides every widget and leaves only the handle, which keeps its menu so you can **Expand** again. The collapsed state is remembered across restarts.

![The collapsed panel](https://raw.githubusercontent.com/wiki/mpashka/gnome-widget-panel/images/panel-collapsed.png)

For the AI workflow, continue to [Using the AI widgets](AI-Agent-Workflow).

## Need help?

This is early software. When reporting a problem, include your GNOME version, panel configuration, and a screenshot or short screencast.

[Report a problem](https://github.com/mpashka/gnome-widget-panel/issues/new/choose)
