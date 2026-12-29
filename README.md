# omarchy-osk

A native, theme-aware **Quickshell** on-screen keyboard plugin for **Omarchy** (`bar-widget` hosted directly inside Omarchy's Quickshell process — no extra daemon).

![omarchy-osk demo](screenshots/demo.gif)

## Screenshots

| Floating Circle (Active) | Auto-Tucked (After 4s Idle) |
| --- | --- |
| ![Floating circle active](screenshots/01-fab-active.png) | ![Floating circle tucked](screenshots/02-fab-tucked.png) |

| Keyboard Open | Sticky `Super` Active |
| --- | --- |
| ![Keyboard open](screenshots/03-keyboard-open.png) | ![Sticky Super active](screenshots/04-keyboard-super.png) |

| With Terminal (`foot`) | Always On Top of Overlays (`omarchy-menu`) |
| --- | --- |
| ![Keyboard with terminal](screenshots/05-keyboard-terminal.png) | ![Keyboard above omarchy-menu](screenshots/06-keyboard-menu.png) |

## Features
- **Follows Omarchy themes live:** Uses `qs.Commons.Color` and `qs.Commons.Style` tokens (`Color.popups.*`, `Color.accent`, `Color.urgent`, `Style.fontFamily`, `Style.cornerRadius`), so switching themes recolors the keyboard and launch button immediately.
- **Draggable floating launch circle:** Renders a small circle (`󰌌`) that can be dragged anywhere on screen (position saved across restarts/rotations), auto-dims after 4s idle (and tucks into the left/right edge when parked there), and **automatically hides** while the keyboard is open.
- **Always on top:** Runs on `WlrLayer.Overlay` (above all normal, floating, and fullscreen windows) and watches Hyprland `openlayer` events to auto-raise above newly opened overlays (`omarchy-menu`, notifications, OSD, clipboard, etc.).
- **Built-in close button & IPC:** Sleek `✕` in the top-right corner, the top-bar toggle icon, and `omarchy-shell osk {show,hide,toggle}`.
- **Overlay resize signal:** Writes `<height> <output>` (e.g. `336 DSI-1`) when open — or `0` when hidden — to `$XDG_RUNTIME_DIR/omarchy-osk-height` so floating menus (`Menu.qml`, `Clipboard.qml`, `Emojis.qml`) shrink and re-center above the keyboard only on the active display.
- **Full tablet layout:** `Esc`, **`F1`–`F12`**, `Del`, numbers/shifted symbols, full QWERTY, `Tab`, `Caps`, `Enter`, sticky `Shift`/`Ctrl`/`Alt`/`Super` modifiers, `Space`, and arrow keys.
- **Real evdev input (works with all shortcuts):** Uses `ydotool` (`/dev/uinput`) with real Linux keycodes so `Super+K`, `Super+Return`, `Super+Space`, `Ctrl+C`, `Alt+Tab`, and `F1–F12` behave identically to a physical USB keyboard.

## Requirements
- Omarchy shell (`quickshell`)
- `ydotool` + `ydotoold` running (user in `input` group with `/dev/uinput` access)

```bash
sudo pacman -S --needed ydotool
echo 'KERNEL=="uinput", GROUP="input", MODE="0660", OPTIONS+="static_node=uinput"' | sudo tee /etc/udev/rules.d/80-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger /dev/uinput
systemctl --user enable --now ydotoold.service
```

## Install
```bash
git clone https://github.com/elytraVIII/omarchy-osk.git ~/.config/omarchy/plugins/pipa.osk
omarchy-shell shell rescanPlugins
omarchy-plugin-enable pipa.osk --section right
```

## Notes
- Uses `onPressed` on keys for snappy touch responsiveness.
- One-shot sticky modifiers (`Shift`, `Ctrl`, `Alt`, `Super`) highlight in your theme's accent color and auto-release after the next key tap.

## Thanks & Credits

- **[omacom/omarchy](https://github.com/omacom/omarchy)** — Omarchy shell, plugin API, and `qs.Commons` theme tokens
- **[Quickshell](https://quickshell.outfoxxed.me/)** — QML Wayland shell framework powering `PanelWindow`, `WlrLayershell`, and IPC
- **[Hyprland](https://hyprland.org/)** — Wayland compositor and `openlayer` events used for auto-raise
- **[ydotool](https://github.com/ReimuNotMoe/ydotool)** — `/dev/uinput` evdev input injection so shortcuts match a real USB keyboard
- **[maakiopus/pipa-alarm](https://github.com/maakiopus/pipa-alarm)** & **[pipa-mainline](https://github.com/pipa-mainline)** — Xiaomi Pad 6 (`pipa`) Linux bring-up where `omarchy-osk` was built and tested
