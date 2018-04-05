### Customization

Tweaking Rustland is as easy as changing the parameters in the file:
> ~/.config/rustland/config.toml

This file is read in accordance with the [TOML-configuration format](https://github.com/toml-lang/toml). By default it will look something like this: 

```toml
[background]
rgb_color = [25, 25, 25]
#wallpaper_path = "<path to image>" #Overrides rgb_color and supports file formats: PNG, JPEG, GIF, BMP, ICO, TIFF, Webp, PNM

[keyboard]
mod_key = "Shift"
meta_view_key = "Tab"

[keyboard.hotkeys]
mod-T = "/usr/bin/terminator"
mod-Space = "/usr/bin/dmenu_run"
VolumeUp="pactl set-sink-volume 0 +5%"
VolumeDown="pactl set-sink-volume 0 -5%"
BrightnessUp="gksu brightnessctl s 50+" 
BrightnessDown="gksu brightnessctl s 50-"

[layout]
root_tag = "root"
focused_tag = "focused"
jumper_tag = "jumper"
grid_tag = "grid"
workspace_columns = 3
workspaces = ["upper_left", "upper_mid", "upper_right", "mid_left", "mid_mid", "mid_right", "bottom_left", "bottom_mid", "bottom_right"]

[layout.monitor_resolution]
w = 1920
h = 1080

```

### Hotkeys

All keycodes that are accepted can be found [here](https://pastebin.com/3nBf8XvQ). For a combination of multiple keycodes separate these with a '-' sign, like this:
> Ctrl-Shift-Space = "/usr/bin/your-hotkey-app"

### Keyboard layout

In order to override the default keyboard layout you need to set the environmental variable XKB_DEFAULT_LAYOUT. You could for instance use the following for Swedish keyboard layout: 

> XKB_DEFAULT_LAYOUT=se ./rustland 
