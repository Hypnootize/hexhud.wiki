# HOW TO CONVERT IMAGES INTO .VTF FILES

TF2 requires textures to be `.VTF` files in order for the game to read and use them, to convert your image:

- [Download VTF Edit](https://gamebanana.com/tools/10059)
- Click on `File` > `Import`, or `CTRL + I`
- You can keep most settings default, but make sure to set the version to `7.0` under the advanced tab:

![](https://i.imgur.com/zGDtR5U.png)

- Once the image is imported click on `File` > `Save As` to save your image as `.VTF`

# MAIN MENU BACKGROUND

![menu_bg](https://github.com/user-attachments/assets/d61c997b-a31e-4eb7-b5a6-2413348d5082)

If you wish to change the default background with a custom one here are the main needed steps:

* Convert the image you want to use as background into a `.VTF`, like explained above
* Make two copies of the `.VTF` and call them `background_upward` and `background_upward_widescreen`
* Navigate to the `HExHUD/materials` folder and open the `console` folder
* Paste your `background_upward` and `background_upward_widescreen` vtfs inside the `console` folder to replace the pre-existing ones

Last navigate to `resource/scheme/colors_hex.res` look for `"Main_Menu_Background"` and set it's color to `0 0 0 0` in orderd to remove the current background.

You should now be able to lanch the game and see the new background in the main menu!

# LOADING SCREEN BACKGROUND

![loading](https://github.com/user-attachments/assets/22cc8c1c-e4a4-494b-96c9-e8f1e8c51292)

The loading screen is located in `HExHUD/Resource/UI/StatSummary.res`, this file is pre setup the enable users to easily swap the background but it will still require a couple of manual steps:

- First convert the image you wish to use as background to a `.VTF` file like explained above
- Once you have the `.VTF` file of your image make sure to call it `loading_bg` and place it inside `HExHUD\Materials\VGUI\Replay\Thumbnails\Misc`
- Last open `HExHUD/Resource/UI/StatSummary.res` look for `"Custom_Background"` and set the `"visible"` value to `"1"`

You should now be able to see your custom background in the loading screen panel!

# REMOVING THE HEXAGON CORNERS

If you don't like the hexagons in each corner or if they don't really fit with your custom background you can opt to remove them!

Inside each file that features them you can find a `#base` line at the start, it will usually look something like this:

![path](https://github.com/user-attachments/assets/c0e3b3d9-14c9-45f2-99c2-18690a8f1c0b)

Simply delete the full line to get rid of the hexagons!