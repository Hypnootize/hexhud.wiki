# CROSSHAIRS

![](https://github.com/Hypnootize/hexhud/blob/screenshots/76_Crosshair_Customization.png)

HUD Crosshairs can be enabled and edited directly from HExHUD's Customizations Menu, here the size, style, color and flashing can be adjusted, however there are some extra features not yet implemented in the menu:

## Crosshair Positioning
The HUD Crosshair, once enabled, can be manually repositioned from `HExHUD/Resource/UI/Customizations/Crosshairs/Crosshair_Base.res` by editing the `"xpos"` and `"ypos"` under `"CustomCrosshair"`, it will be set to `"cs-0.5"` by default which I find the best positioning method as it allows the use of decimal values to almost perfectly center the crosshair. For example, you can use values such as `"cs-0.515"`, to move the crosshair pixel by pixel until is perfectly aligned!

# HITMARKERS

![](https://raw.githubusercontent.com/Hypnootize/hexhud/screenshots/77_Hitmarker_Customization.png)

Just like the Crosshairs Hirmarkers can be enabled and edited directly from HExHUD's Customizations Menu, but the positioning needs to be manually adjusted, this can be done from `HExHUD/Resource/UI/Customizations/Crosshairs/Hitmarker_Base.res` by once again adjusting the `"xpos"` and `"ypos"` values.

So far the Customization Menu offers a limited amount of hitmarkers, however it can be manually edited to show any of the crosshair styles in the picture above. To do so inside `Hitmarker_Base.res` edit the `"labelText"` value to feature any of the characters from the crosshair picture, then open the game and run in console the `hex_hitmarker_style_clear` alias to make sure any previous Hirmarker selection is reset.