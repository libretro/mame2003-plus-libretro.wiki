# Troubleshooting and Logging

## Initial steps

### Disable Rewind
Placeholder

## Logging

### What are logs? Why are they so important?
libretro cores like mame2003-plus are designed to run on many different combinations of hardware, operating system, and content. It is not possible for a volunteer-based open source project to test all possible combinations.

The answer to this dilemma involves "logs", which open source software use to record essential information about your system and its function that other users and volunteers need in order to help troubleshoot problems and improve compatibility.

### Posting Logs in forums and Github
Often log files are lengthy which make them difficult to read when they're pasted directly into a post on the forums or github. If your log file is more than six or seven lines long, you will be asked to post a link to it instead.

One free and straightforward system for posting and sharing logs is [Github Gist](https://gist.github.com/). You can paste the contents of a log file, or the log file itself, into the Gist website. After you log has been added to the Gist, press the `Create Public Gist` button to create a shareable link.

### RetroArch Logs
Please refer to the doc [Generating RetroArch Logs](https://buildbot.libretro.com/.docs/guides/generating-retroarch-logs/) for details on using RetroArch GUI and commandline options to generate logs.

### RetroPie Logs
[Use RetroPie's Runcommand system](https://github.com/RetroPie/RetroPie-Setup/wiki/runcommand) to instruct RetroArch to direct the mame2003-plus log to the file `/dev/shm/runcommand.log`. You will then need to consult the RetroPie docs in order to access that file to paste into a Gist.