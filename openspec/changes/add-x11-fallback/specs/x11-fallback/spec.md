## Purpose

Run the bar in an X11 session, next to Onboard, with the same config and key injection as on
Wayland.

## ADDED Requirements

### Requirement: Backend detection

The bar SHALL use the X11 backend when `KEYBAR_BACKEND` is `x11`, or when it is not `wayland`
and either `XDG_SESSION_TYPE` is `x11` or `DISPLAY` is set without `WAYLAND_DISPLAY`. In that
case it MUST NOT preload or import gtk4-layer-shell and MUST run GTK on its X11 backend.
Otherwise the Wayland behaviour SHALL be unchanged.

#### Scenario: Plasma X11 session

- **WHEN** the bar starts with `XDG_SESSION_TYPE=x11` and `GDK_BACKEND=wayland` (as the service sets)
- **THEN** it starts on the X11 backend instead of exiting

#### Scenario: Wayland session

- **WHEN** the bar starts with `XDG_SESSION_TYPE=wayland`
- **THEN** it uses layer-shell exactly as before

### Requirement: Dock window

On X11 the bar window SHALL be undecorated, of type `_NET_WM_WINDOW_TYPE_DOCK`, above other
windows, on all desktops, out of the taskbar and pager, with `WM_HINTS` input = False, and
SHALL be placed across the configured monitor at its bottom edge raised by the bottom margin,
or at its top edge for `position: "top"`. Tapping a key MUST NOT move the input focus.

#### Scenario: Tap keeps focus

- **WHEN** a terminal has focus and the bar's Esc is tapped
- **THEN** the terminal keeps focus and receives Esc

#### Scenario: Reserved space

- **WHEN** `dock` is `"bar"`, `"keyboard"` or `true`
- **THEN** the window sets `_NET_WM_STRUT_PARTIAL` covering the band from the bar to the screen edge
- **AND** with `dock` off no strut is set

### Requirement: Follow Onboard

On X11 the bar SHALL be visible while Onboard's `org.onboard.Onboard.Keyboard.Visible` is true
(or `visibility` is `"always"`), SHALL update on its PropertiesChanged signal and when Onboard
starts or quits, and SHALL stay visible when Onboard can't be asked. When Onboard is docked at the
bottom edge, the bottom margin SHALL be its `dock-height` for the current orientation, and the bar
SHALL move when that setting changes.

#### Scenario: Onboard pops up

- **WHEN** Onboard's `Visible` turns true
- **THEN** the bar appears directly above Onboard's docked keyboard

#### Scenario: Onboard hides

- **WHEN** Onboard's `Visible` turns false
- **THEN** the bar hides and resets to its main layer
