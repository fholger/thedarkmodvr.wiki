# Installing The Dark Mod VR

## Download the new tdm_installer

The TDM team is currently beta-testing a new installer that can be found in a [forum thread](https://forums.thedarkmod.com/index.php?/topic/20460-new-tdm_installer-and-dev-builds/), or follow these direct download links:

* [Windows version](http://darkmod.taaaki.za.net/zipsync/tdm_installer.exe.zip)
* [Linux version](http://darkmod.taaaki.za.net/zipsync/tdm_installer.linux64.zip)

## Install the VR custom version

Run the installer, select an install directory for TDM. Do *not* use `C:\Program Files` - TDM needs write permissions in the folder it's installed to, so you'll save yourself a lot of trouble if you choose a folder in your home directory or e.g. a separate gaming drive.

In the first step, check the box `Custom version`:

![Install step 1](http://tdm.frydrych.org/tdmvr_install1.png)

The installer will download a list of available versions and manifests. On the next page, select `release209` as the base version and into the `Custom manifest URL` copy the following:

http://tdm.frydrych.org/releases/vr/manifest.iniz

Then click `Next`. You'll have to confirm you want to download this version, then the installer will figure out what it needs to download and present you a summary. Confirm one more time, and the download and installation of The Dark Mod 2.08 along with the VR mod will begin.

![Install step 2](http://tdm.frydrych.org/tdmvr_install2.png)

Linux users will have to make the file `thedarkmodvr.x64` executable. Due to a current shortcoming of the installer, this is not done automatically.

## Updates

If you want to update to a new version, you can run the installer and the above steps again. The installer will then bring your installation up to date.