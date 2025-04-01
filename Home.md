The most basic installation is:

* Download latest release
* Extract both files then run hal-sc-manager.sh (you DO NOT have to run as sudo, but if you want to you can for system-wide play script install)
* It will launch the RSI Launcher Installer, click through then close the installer **without** running RSI Launcher. 
* Finally run hal-sc-play from a terminal or through a shortcut. 

**Note: once logged into RSI Launcher, change game install to something that looks like:**

    `Z:\path\to\prefix\star-citizen\drive_c\Program Files\Roberts Space Industries`

**This is needed for proper downloads.**

***

Additionally you can run `hal-sc-play --wineprefix [CUSTOM_PREFIX_DIRECTORY]` if you already have RSI installed but want to use the hal-sc-play script. Not recommended though.

***

To update: run `hal-sc-manager --update` and it will grab the latest play script from GitHub.