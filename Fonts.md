HExHUD features some pre-installed alternative fonts, as shown in this showcase:

![fonts](https://raw.githubusercontent.com/Hypnootize/hexhud/screenshots/73_Font_Customization.png)

Each showcased font can be enabled from the HUD's customizations menu, a game restart will be needed each time a font change is made!

**Note: the HUD is built around `Novecento` therefore any alternative font might come with some slight miss-alignments**

## Adding Custom Fonts
If the font you are looking to use is not featured in the pre-installed fonts then you can opt to manually add it! This will require two main steps:

### 1) Font installation:
First of all add your font file inside `hexhud\resource\ui\customizations\fonts\font_files`, next open `hexhud\resource\scheme\font_paths.res`, at the end of this file you want to add the installation path to your custom font, I'll use `Roboto` font for this example:

![font](https://github.com/user-attachments/assets/5241fc4f-ffc0-438c-83cc-7cdd714ea533)

First make sure you use a free installation slot, `"37"` in this example, then set the path to your custom font, in this case `"font"	"resource/scheme/fonts/fonts_optional/roboto.ttf"` depending on the font type it's extension might be either `.ttf` or `.otf` make sure to double check if you are using the correct one! Last set the font `"name"`, you can check what your font's family name is by right clicking on the font files and selecting the details tab like shown above.

Once the font is installed head to the `hexhud\resource\ui\customizations\fonts` folder and open the `custom.res` file. This file is intended for easy and quick user side font installation.

Inside the file the main objective will be to replace each `"name" "MY_CUSTOM_FONT"` line to use your custom font's name instead, in my case for `Roboto Bold` I'll be looking to get: 

![font2](https://github.com/user-attachments/assets/050f61ff-9e5f-48d7-b980-20d243dba1a7)

In most text editors you can do this step with a simple search and replace, for example search `"MY_CUSTOM_FONT"` and replace with `"Roboto Bold"` to quickly replace each instance in the file!

### 2) Set the font as active:

Now that the font is installed it's time to set it as the active font, simply open TF2 and in the console run the alias `hex_font_custom`.

You can now restart the game and if everything was done correctly the font should appear in-game!

### 3) [OPTIONAL] Tweak the font sizes:

All fonts are different from one another therefore you will often need to slightly teak their size, this can be done from the same file used before `hexhud\resource\ui\customizations\fonts\custom.res` here you'll have a list of font entries each one representing a different HUD element and each one can be edited in size by tweaking it's `"tall"` value to fine tune the size!