# Core options

The first value listed for the core option represents the default. "Restart" indicates that the core must be restarted in order for changes to that option to take effect.

* **Frameskip**: `0|1|2|3|4|5`
* **Input interface**: `retropad|mame_keyboard|simultaneous`
* **RetroPad Layout**: `modern|SNES|MAME classic`
* **Mouse Device**: `mouse|pointer|disabled` - Switch between mouse (e.g. hardware mouse, trackball, etc), pointer (touchpad, touchscreen, lightgun, etc), or disabled. Defaults to `pointer` in iOS.
* **Show Lightgun crosshair**: `enabled|disabled`
* **Display MAME menu** `disabled|enabled`
* **Brightness**: `1.0|0.2|0.3|0.4|0.5|0.6|0.7|0.8|0.9|1.1|1.2|1.3|1.4|1.5|1.6|1.7|1.8|1.9|2.0`
* **Gamma correction**: `1.2|0.5|0.6|0.7|0.8|0.9|1.1|1.2|1.3|1.4|1.5|1.6|1.7|1.8|1.9|2.0`
* **Use Backdrop artwork** (Restart): `disabled|enabled`
* **Specify BIOS region** (Restart): `default|asia|asia-aes|debug|europe|europe_a|japan|japan_a|japan_b|taiwan|us|us_a|uni-bios.10|uni-bios.11|uni-bios.13|uni-bios.20`
* **Share 2 player dial controls across one X/Y device**: `disabled|enabled` - Some dial/spinner hardware are actually one device with one axis for each player. This supports that setup, by invisibly breaking down the normal mouse x/y into two separate inputs.
* **Dual Joystick Mode (Players 1 & 2)**: `disabled|enabled` - Player 1 uses Joysticks 1 & 2, Player 2 uses Joysticks 3 & 4
* **Right Stick to Buttons**: `enabled|disabled` - Invisibly remap the retropad's right analog stick to serve as buttons
* **TATE Mode**: `disabled|enabled` - Enable if rotating display for vertically oriented games (Pac-Man, Galaga, etc). Requires `video_allow_rotate = "false"` cfg setting in RetroArch.
* **EXPERIMENTAL: Vector resolution multiplier**: (Restart) `1|2|3|4|5|6`
* **EXPERIMENTAL: Vector antialias**: `disabled|enabled`
* **Vector translucency**: `enabled|disabled`
* **EXPERIMENTAL: Vector beam width**: `1|2|3|4|5`
* **Vector flicker**: `20|0|10|20|30|40|50|60|70|80|90|100`,
* **Vector intensity**: `1.5|0.5|1|2|2.5|3`
* **EXPERIMENTAL: Skip ROM verification**: (Restart) `disabled|enabled`
* **Sample Rate (KHz)**: `48000|8000|11025|22050|44100` - Change this manually only for specific reasons. The audio sample rate has far-reaching consequences.
* **MK2/MK3 DCS Speedhack**: `enabled|disabled` - Speedhack for the Midway sound hardware used in Mortal Kombat 2, 3 and others. Improves performance in these games.
* **Skip Warnings**: `disabled|enabled`