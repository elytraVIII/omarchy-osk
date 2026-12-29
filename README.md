# omarchy-osk

A native, theme-aware **Quickshell** on-screen keyboard plugin for **Omarchy** (`bar-widget` hosted directly inside Omarchy's Quickshell process — no extra daemon).

## Features
- **Follows Omarchy themes live:** Uses `qs.Commons.Color` and `qs.Commons.Style` tokens (`Color.popups.*`, `Color.accent`, `Color.urgent`, `Style.fontFamily`, `Style.cornerRadius`), so switching themes recolors the keyboard and launch button immediately.
- **Floating launch circle:** Renders a small circle (`󰌌`) on the right edge of the screen that launches the keyboard, and **automatically hides** while the keyboard is open.
- **Built-in close buttons:** `✕` in the top-right corner and `Hide` in the bottom-right corner, plus the top-bar toggle icon.
- **Full tablet layout:** `Esc`, **`F1`–`F12`**, `Del`, numbers/shifted symbols, full QWERTY, `Tab`, `Caps`, `Enter`, sticky `Shift`/`Ctrl`/`Alt`/`Super` modifiers, `Space`, and arrow keys.
- **Never steals focus:** Uses `WlrLayershell` with `WlrKeyboardFocus.None` and injects real Wayland keystrokes via `wtype`.

## Requirements
- Omarchy shell (`quickshell`)
- `wtype`

## Install
```bash
git clone https://github.com/elytraVIII/omarchy-osk.git ~/.config/omarchy/plugins/pipa.osk
omarchy-shell shell rescanPlugins
omarchy-plugin-enable pipa.osk --section right
```

## Notes
- Uses `onPressed` on keys for snappy touch responsiveness.
- One-shot sticky modifiers (`Shift`, `Ctrl`, `Alt`, `Super`) highlight in your theme's accent color and auto-release after the next key tap.
