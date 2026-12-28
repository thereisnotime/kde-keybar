## Context

On Wayland the bar is a layer-shell surface (anchored, no keyboard focus, optional exclusive
zone) and shows while `org.kde.kwin.VirtualKeyboard.visible` is true. KWin on X11 has neither
layer-shell nor a virtual keyboard: Maliit as the X11 input method even blocks the session start.
Onboard is the X11 on-screen keyboard that works there, auto-shows on text focus over AT-SPI and
publishes its state on D-Bus.

## Goals / Non-Goals

**Goals:** the same bar, same config, same key injection, on Plasma X11, sitting on top of
Onboard and never taking focus.

**Non-Goals:** GNOME/Mutter on Wayland (still no layer-shell), making Maliit work on X11,
replacing Onboard's look.

## Decisions

- **Backend choice at import time.** The layer-shell library has to be preloaded before GTK is
  imported, so the decision can't wait for a display connection. `XDG_SESSION_TYPE` decides,
  with `DISPLAY`/`WAYLAND_DISPLAY` as the fallback and `KEYBAR_BACKEND` to force either.
- **libX11 through ctypes, not python-xlib.** Keeps the tool a single file with no new package.
  Only six calls are needed (InternAtom, ChangeProperty, DeleteProperty, MoveResizeWindow,
  DisplayHeight, Flush), on a separate connection; window properties are server-side, so that
  works on GTK's window.
- **Dock window type + input hint false.** KWin never activates docks and honours WM_HINTS
  input = False; GTK rewrites WM_HINTS on map, so the hint is set again on every placement.
- **We place the window.** GTK4 has no move API on X11. The window gets the monitor width from
  GTK (default size) and is moved/resized on every map and when the margin changes; a second
  pass after 150 ms catches the final height after the first layout.
- **Onboard for visibility and height.** `Visible` comes with PropertiesChanged; the dock height
  is in gsettings, so no X window lookups are needed. If Onboard isn't running the bar shows,
  like the Wayland path does when KWin can't be asked.

## Risks / Trade-offs

- Struts are edge-based on X11, so `dock: "bar"` reserves the keyboard band too. Documented.
- Onboard docked at another edge, or floating, gives no height; the bar falls back to the
  `keyboard_height_fraction` estimate or `margin_px`.
- Scaling: positions use `get_scale_factor()`; Onboard's dock height is taken as logical px.
