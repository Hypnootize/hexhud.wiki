# EXTRA HUD FONTS
![](https://i.imgur.com/pGV3zFZ.png)

With HExHUD is possible to easily change the font to a selected ammount of pre-installed fonts.

NOTE: The extra fonts will only affect a very limited ammount of HUD elements in order to prevent any problem with the HUD functionality. Most notable changes are the Health, Ammo, Ubercharge and Damage!

## HOW TO CHANGE THE FONT
In order to change the font navigate to `hexhud\customizations\alternative fonts.res`, inside this file you can find a list of `#base...` lines where each line represents a different font.

* Choose a font from the screenshot above 
* Remove the double slash `//` from the line representing the choosen font

![](https://i.imgur.com/Ket1ebi.png)
* **IMPORTANT**, Make sure to add the double slash `//` to any other line previously in use

_QUICK EXAMPLE_

If I want the `Quake` font to be active it will look like this:

```
//#base "../resource/scheme/alternative_fonts/avenir.res"				// AVENIR
//#base "../resource/scheme/alternative_fonts/cerbetica.res"			        // CERBETICA
//#base "../resource/scheme/alternative_fonts/lato.res"					// LATO
//#base "../resource/scheme/alternative_fonts/lexend.res"				// LEXEND
//#base "../resource/scheme/alternative_fonts/neutra.res"				// NEUTRA
//#base "../resource/scheme/alternative_fonts/product.res"				// PRODUCT
//#base "../resource/scheme/alternative_fonts/product_bold.res"			        // PRODUCT BOLD
#base "../resource/scheme/alternative_fonts/quake.res"				        // QUAKE
//#base "../resource/scheme/alternative_fonts/renogare.res"				// RENOGARE
//#base "../resource/scheme/alternative_fonts/roboto.res"				// ROBOTO
//#base "../resource/scheme/alternative_fonts/rubik.res"				// RUBIK
//#base "../resource/scheme/alternative_fonts/surface.res"				// SURFACE
//#base "../resource/scheme/alternative_fonts/tf2.res"					// TF2
``` 