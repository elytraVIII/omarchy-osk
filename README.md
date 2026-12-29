# omarchy-osk

A native, theme-aware **Quickshell** on-screen keyboard plugin for **Omarchy** (`bar-widget` hosted directly inside Omarchy's Quickshell process — no extra daemon).

## Features
- **Follows Omarchy themes live:** Uses `qs.Commons.Color` and `qs.Commons.Style` tokens (`Color.popups.*`, `Color.accent`, `Color.urgent`, `Style.fontFamily`, `Style.cornerRadius`), so switching themes recolors the keyboard and launch button immediately.
- **Floating launch circle:** Renders a small circle (`󰌌`) on the right edge of the screen that launches the keyboard, and **automatically hides** while the keyboard is open.
- **Built-in close buttons:** `✕` in the top-right corner and `Hide` in the bottom-right corner, plus the top-bar toggle icon.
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
