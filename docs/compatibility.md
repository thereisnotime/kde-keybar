# Compatibility

kde-keybar is built for KDE Plasma 6 on Wayland (KWin) and works alongside Plasma Keyboard, Qt
Virtual Keyboard, and Maliit.

| Environment | Works? | Notes |
|---|---|---|
| KDE Plasma 6 / Wayland (KWin) | Full | Layer-shell, auto-show with the keyboard, and injection. The primary target. |
| wlroots compositors (sway, Hyprland, river, ...) | Partial | Layer-shell and ydotool work. The auto-show hook is KDE-specific, so set `visibility: "always"`. |
| GNOME (Mutter) | No | Mutter does not implement `wlr-layer-shell`, so there is nowhere to anchor the bar. See the roadmap. |
| KDE Plasma 6 / X11 | Yes, with Onboard | An X11 dock window instead of layer-shell; shows and hides with Onboard and sits on top of it. See [X11](#x11). |

## Companion on-screen keyboard

kde-keybar is not a full keyboard: it provides the control keys the built-in ones can't send. Pair
it with any KWin on-screen keyboard for text entry:

- **Plasma Keyboard** (`plasma-keyboard`) is the stock default and the most stable choice.
- **Maliit** (`maliit-keyboard`) is what we run, because its QML layout is easy to customize (font
  size, extra rows, symbols). Note that on current Fedora it can crash on the Wayland "surrounding
  text" event; kde-keybar is unaffected by that since it doesn't depend on the keyboard.

Select one under System Settings, Keyboard, Virtual Keyboard. kde-keybar shows above whichever you
pick.

## X11

On X11 there is no layer-shell and KWin has no virtual keyboard (Maliit as the X11 input method
even blocks the session start), so the bar works with **Onboard** there:

- The bar is an X11 dock window: above other windows, on all desktops, out of the taskbar, and
  never focused (a tap leaves the focus in the window you are typing in). It places itself,
  since GTK4 can't position windows on X11.
- It shows and hides with Onboard (`org.onboard.Onboard`, `Visible` on D-Bus), and when
  Onboard is docked at the bottom it sits right on top of it, following Onboard's dock height.
- `dock` reserves space with `_NET_WM_STRUT`. X11 struts count from the screen edge, so `"bar"`
  and `"keyboard"` both reserve the band from the top of the bar down.
- The X11 backend is picked when `XDG_SESSION_TYPE=x11` (or there is a `DISPLAY` but no
  `WAYLAND_DISPLAY`). `KEYBAR_BACKEND=x11` or `wayland` forces one. The service's
  `GDK_BACKEND=wayland` is overridden on X11.

Onboard setup (pop up on text focus, docked at the bottom) is in
[installation](installation.md#x11-with-onboard).

## Non-KDE compositors

On wlroots compositors (sway, Hyprland) the two core pieces still work: ydotool injection and the
layer-shell window. The auto-show hook is KDE-specific, though, because it listens on KWin's
`org.kde.kwin.VirtualKeyboard` D-Bus interface. On those compositors set `visibility` to `"always"`
(or run with `KEYBAR_ALWAYS=1`) and place the bar yourself.
