# What is RetroArch Audio Skew?

[RetrArch includes a setting](https://github.com/libretro/RetroArch/blob/34a75ba6054faf8d9b5f320ccc7cf276902c752d/retroarch.cfg#L308-L310) called `audio_max_timing_skew`.

The audio timing skew feature is helps RetroArch know when to resample the audio when it is making adjustments like resampling NTSC console games that display at rates like 60.0988Hz to sync on displays that run at 60.0Hz.

# Issues with Audio Skew in mame2003-plus
In certain cases, mame2003-plus emulates games that trigger the audio skew because of their native refresh rates.

On one hand, audio skew is part of a very useful system that allows the video emulation to work smoothly for those titles on the wide range of video hardware that is supported by RetroArch. On the other hand, it results in changes to audio that many users find inaccurate or distracting.

# Games with known Audio Skew issues

If the game you are playing is listed below, it is known to have issues with the default `audio_max_timing_skew` setting of `0.05`. For those games you can create a game-specific configuration that lowers the `audio_max_timing_skew` to `0.02` but be aware that you may have less polished video emulation unless your system's native refresh rate is similar to the native refresh rate of the original emulated game.

=========================

