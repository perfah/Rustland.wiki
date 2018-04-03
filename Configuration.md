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
Ctrl-T = "/usr/bin/terminator"
Ctrl-Space = "/usr/bin/dmenu_run"

[layout]
root_tag = "root"
focused_tag = "focused"
jumper_tag = "jumper"
grid_tag = "grid"
workspace_columns = 3
workspaces = ["upper_left", "upper_mid", "upper_right", "mid_left", "mid_mid", "mid_right", "bottom_left", "bottom_mid", "bottom_right"]

[layout.monitor_resolution]
w = 640
h = 480
```

### Keyboard layout

In order to override the default keyboard layout you need to set the environmental variable XKB_DEFAULT_LAYOUT. You could for instance use the following for Swedish keyboard layout: 

> XKB_DEFAULT_LAYOUT=se ./rustland 
