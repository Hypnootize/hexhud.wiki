# SPECTATOR HUD STYLE

HExHUD features two types of spectator HUD designs:

- Health Bars OFF
- Hurt health bar only
- Hurt and Buff health bar

![Spectator](https://github.com/user-attachments/assets/9f4201cd-4446-40da-8904-eb57b72c542f)

You can easily switch between the three from the in-game customization menu.

## RESOLUTION FIXES
Due to how the health bars work they will also need to be adapted to each resolution. The most common resolution can be directly selected in the customization menu, however, if yours isn't available, you can manually adapt it. I'd recommend selecting the closest option to your resolution in the customization menu then opening the file responsible for the selected option. For example if you select `1280x720` you will want to navigate to `hexhud\resource\ui\customizations\spectator` and open the `spectatortournament_1280x720.res`. Inside the file simply adjust the `"HealthBonusPosAdj"` value until the bar length corresponds to the actual player health!