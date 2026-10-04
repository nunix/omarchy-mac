# MX Anywhere 2 Wheel Tilt Switches Workspaces

The Logitech MX Anywhere 2 horizontal wheel (tilt left/right) can switch Omarchy workspaces through the same wrapping carousel as the three-finger touchpad swipe. It cycles through workspaces that contain windows plus one empty workspace, capped at workspace 5, and wraps at both ends.

This builds on `docs-touchpad-gestures.md`: it reuses `~/.config/hypr/scripts/workspace-carousel`, so install that script first.

## How it works

Hyprland sees the tilt as the `mouse_left` and `mouse_right` bind keys, so no extra daemon, udev rule, or `input` group membership is needed. Omarchy does not bind these keys by default (it only uses `SUPER + mouse_up/mouse_down`).

Do not bind the tilt to `focus({ workspace = "e+1" })` / `"e-1"`. Those only step through workspaces that already exist and do not wrap, so with a single populated workspace the tilt appears to do nothing. The carousel script handles the empty workspace and wrapping.

Binds registered with `o.bind(keys, description, "command")` run the command with `exec_cmd`, which is asynchronous, so the synchronous-`hyprctl` freeze described in the touchpad doc does not apply here.

## Checking that the OS sees the tilt

Reading `/dev/input/event*` needs the `input` group, and `libinput`/`evtest`/`wev` are not installed by default. Hyprland itself is the simplest detector. Add temporary runtime binds that fire notifications (not saved to config, cleared by `hyprctl reload`):

```sh
hyprctl eval 'hl.bind("mouse_left", hl.dsp.exec_cmd("notify-send WHEEL \"tilt LEFT seen\""))'
hyprctl eval 'hl.bind("mouse_right", hl.dsp.exec_cmd("notify-send WHEEL \"tilt RIGHT seen\""))'
```

Tilt the wheel left and right. If both notifications appear, continue. If not, the device sends the tilt as something else (for example a remapped button) and you need the raw events. Run `libinput debug-events` as a user in the `input` group. Then bind whatever key it reports.

Note that `hyprctl keyword` does not work with the Lua config parser. Use `hyprctl eval`.

## Installing the binds

The ready-to-use file lives in `personal/hypr/bindings.lua`. Copy the carousel script and append the binds to your user config:

```sh
mkdir -p ~/.config/hypr/scripts
install -m755 personal/hypr/scripts/workspace-carousel ~/.config/hypr/scripts/workspace-carousel
cat personal/hypr/bindings.lua >> ~/.config/hypr/bindings.lua
hyprctl reload
hyprctl configerrors
```

Verify the binds are registered, then tilt the wheel:

```sh
hyprctl binds | grep -A8 -E "mouse_(left|right)" | grep -E "description|dispatcher"
```

Tilt right goes to the next workspace and tilt left to the previous one. This is the intuitive wheel direction and is deliberately not inverted like the Mac-style touchpad swipe. To match the touchpad instead, swap `left` and `right` in the two binds.

When testing the script from a shell, `hyprctl activeworkspace` can lag the focus change slightly. Wait about a second before reading it.

## Agent prompt

To have a coding agent apply this on a fresh install, give it:

```text
Map the Logitech MX Anywhere 2 horizontal wheel tilt to workspace switching on this Omarchy (Hyprland, Lua config) install. First confirm Hyprland receives the tilt: add temporary runtime binds with `hyprctl eval 'hl.bind("mouse_left", hl.dsp.exec_cmd(...))'` (hyprctl keyword does not work with the Lua parser) that send a notification, and ask me to tilt the wheel; stop and report if nothing arrives. If it works, install personal/hypr/scripts/workspace-carousel (executable) into ~/.config/hypr/scripts/ if missing, and append personal/hypr/bindings.lua to ~/.config/hypr/bindings.lua so mouse_left runs `workspace-carousel left` and mouse_right runs `workspace-carousel right` via o.bind. Do not use focus({ workspace = "e+1" }) or "e-1" (no wrap, no empty workspace). Do not edit /usr/share/omarchy or packaged defaults, and do not add the user to the input group. Run hyprctl reload and hyprctl configerrors, confirm both binds appear in hyprctl binds, and verify the script switches workspaces.
```
