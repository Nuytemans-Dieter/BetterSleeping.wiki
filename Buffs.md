Check the default config file [by clicking here](https://github.com/Nuytemans-Dieter/BetterSleeping/blob/v3.0.0/src/main/resources/buffs.yml).

This file specifies the potion effects that will be applied to players at certain times.
Any effect [on this page](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) can be used.
Use the value in the field column to specify an effect. This column is marked below.

![Shows the correct column to use](https://i.imgur.com/wrAjQiA.png)

Every effect contains a time and level field. You can specify the time in seconds for which the effect stays active. The level can be specified as well and starts at one. Setting either one of these fields to 0 will disable the effect, the console will warn you on startup.

The level may be an overpowered amount but setting it too high may cause unexpected behavior. A thumb of rule is to keep the level **below 90**.

## Sleeper buffs
All players that slept will get every buff in this list.

It is possible to apply negative effects as well.

## Non sleeper debuffs
Players that did not sleep will get every debuff in this list.

It is possible to apply positive effects as well.