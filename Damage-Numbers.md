# DAMAGE NUMBERS

## DAMAGE NUMBERS STYLES

![](https://raw.githubusercontent.com/Hypnootize/hexhud/screenshots/74_Damage_Customization.png)

From the in-game customization menu you can easily select which damage size and which character edge you want to play with, outlined numbers or dropshadow!

### DAMAGE COLOR

![Damage Color](https://github.com/user-attachments/assets/5afd45a9-509b-451b-9b40-e3281aa4f075)

HExHUD currently features 13 different present colors for damage numbers. If the color shade you are looking for isn't present in the menu you can choose to manually edit the color by using the following commands in console:

`hud_combattext_red`

`hud_combattext_green`

`hud_combattext_blue`

along each one of these commands you can add a value between `0` and `255`

for example `hud_combattext_red 255; hud_combattext_green 255; hud_combattext_blue 255` will result in white damage numbers

### Extra Commands

`hud_combattext` can be used to enable and disable the floating damage numbers

`hud_combattext_batching` when set to `1` stacks up the damage done in a certain window, very useful for classes like pyro where instead of showing many damage values it will only show the sum of all the damage done in a set time frame

`hud_combattext_batching_window` can be used to control the time frame in which `hud_combattext_batching` is active, can go from `0.1` to `2` seconds

### DAMAGE TRANSPARENCY

![damage_transparency](https://github.com/user-attachments/assets/141cae44-fc63-4e6a-932f-e4cb9780e6e6)

You can also opt to adjust the damage transparency, it can be manually tweaked from `"Resource/UI/HudDamageAccount_HEx.res"` and it can go from `"255"` being fully solid to `"0"` fully transparent.

## HEALING NUMBERS
The number color for positive damage (for example when you hit an arrow as medic) can be changed from `hexhud\resourece\scheme\colors_hex.res` under `"Heal Numbers"`