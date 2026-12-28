## Why

The bar only runs on Wayland: it needs gtk4-layer-shell for its window and KWin's Wayland
virtual keyboard for show/hide. On Plasma X11 the service just exits and restarts in a loop,
so a touchscreen laptop that prefers the X11 session gets no control keys at all. Key injection
goes through ydotool (kernel uinput), which already works on X11, so only the window and the
visibility source are missing.

## What Changes

- Detect an X11 session (`XDG_SESSION_TYPE=x11`, or a `DISPLAY` without `WAYLAND_DISPLAY`;
  `KEYBAR_BACKEND=x11|wayland` overrides) and skip the layer-shell preload and import there.
  GTK is forced onto its X11 backend, so the service's `GDK_BACKEND=wayland` doesn't break it.
- On X11 the bar is a plain GTK4 window turned into an EWMH dock through libX11 (ctypes, no
  new dependency): `_NET_WM_WINDOW_TYPE_DOCK`, above, sticky, skip taskbar/pager, and
  `WM_HINTS` input = False so a tap never takes focus from the window being typed in. It is
  moved to the configured monitor edge itself, since GTK4 can't position windows on X11.
- `dock` reserves space with `_NET_WM_STRUT(_PARTIAL)`. X11 struts count from the screen edge,
  so on X11 "bar" and "keyboard" both reserve the band from the top of the bar down.
- Show/hide follows Onboard (`org.onboard.Onboard`, Keyboard object, `Visible` property),
  the on-screen keyboard that does work on X11 and pops up on text focus. The bar also reacts
  to Onboard starting or quitting.
- The bottom margin uses Onboard's dock height (`org.onboard.window` docked at the bottom,
  `dock-height` for the current orientation) and follows changes to it.
- Wayland behaviour is unchanged; the layer-shell setup moves into its own function as is.

## Capabilities

### New Capabilities

- `x11-fallback`: running the bar in an X11 session next to Onboard.

## Impact

- `kde-keybar`: backend detection, `setup_layer_shell`, `setup_x11_window`, `X11Dock`,
  Onboard visibility and height.
- Docs: compatibility table, README, installation (Onboard settings for X11), CHANGELOG.
- No new dependencies. Needs libX11 (always present on X11) and GTK4's X11 backend.
