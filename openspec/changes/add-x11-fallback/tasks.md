## 1. Bar

- [x] 1.1 Backend detection before the layer-shell preload; `KEYBAR_BACKEND` override; GTK forced to X11
- [x] 1.2 Move the layer-shell setup into `setup_layer_shell`, unchanged
- [x] 1.3 `X11Dock` (ctypes libX11): dock type, state, desktop, input hint, move/resize, struts
- [x] 1.4 `setup_x11_window`: undecorated, monitor width, place on map and on margin changes
- [x] 1.5 Visibility from Onboard `Visible` (PropertiesChanged, NameOwnerChanged)
- [x] 1.6 Bottom margin from Onboard's dock height; follow its gsettings
- [x] 1.7 Tested on Plasma X11 (ThinkPad Yoga 370, Onboard 1.4.3): bar above the docked keyboard, shows/hides with it, tap keeps focus in Konsole and the key lands there

## 2. Docs

- [x] 2.1 Compatibility table, README, installation (Onboard settings and `QT_ACCESSIBILITY=1` for X11), CHANGELOG
