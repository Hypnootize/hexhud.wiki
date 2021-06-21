# TROUBLESHOOT
Quick list of issues and solutions to the most common problems during installation and usage.

## COMMON ISSUES
* The HUD still shows as default after the installation:

   - Make sure you move the HUD to the correct path `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom\hex-master` and inside the `hexhud-master` you want to have: `customizations` `materials` `resource` `scripts` `info.vdf` like shown here:
![](https://i.imgur.com/ILr4A37.png)

   - Make sure you are installing the HUD in the same drive as TF2 is installed.

* The HUD looks different than whats shown in the screenshots:

  - Make sure you don't have multiple HUDs inside the custom folder.

## KNOWN PROBLEMS

* Some of the HUD menus are cut off on the sides

  - Right now HExHUD only supports 16:9 resolutions so any other aspect ratio will suffer this problem!

* When I hover a item in the backpack it overlaps the loadouts menu https://i.imgur.com/xsJi6Eu.png

  - This is the only flaw with the current menu design, there isn't a known way to avoid that sadly!