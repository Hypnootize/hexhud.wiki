![](https://raw.githubusercontent.com/Hypnootize/hexhud/screenshots/71_Colors_Customization.png)

HExHUD features different color presets that can be applied from the customization menu, you can click on each color preview to quickly apply the custom color to the desired area.

If you have some experience on HUD editing and you would like to swap some colors around you can do so from the `hexhud\resource\ui\customizations\colors` folder, here you will find all color presets!

_Note: All color changes will require a game restart to take effect!_

## EDITING COLORS DIRECTLY FROM THE .RES FILE

In the chance that the color you are looking for isn't part of the presets, you can opt to edit the colors directly from both `hexhud/resource/scheme/colors.res` and `color_hex.res`, in these files you can find a long list of color aliases which can be modified at your pleasure by editing the `R(Red) G(Green) B(Blu) A(Alpha)` code attached to each color name!

NOTE: The colors that were previously applied from the customization menu will have priority over this file, any edit made to these colors won't be shown unless the previously applied colors are reset. To reset the colors simply run the `hex_color_reset` alias in console first.