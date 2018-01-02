The Medigun info module is broken up into two main parts: separated and embedded panels. Whichever one you choose to use (or both), it is recommended to download https://github.com/Wiethoofd/TF2-MedigunInfo. This will give you a starting point for the separated medigun panels, and includes icons for the different mediguns.

# Separated Medigun Panels
Separated panels are free-floating panels with their own "stacking" abilities. Because they are in their own root panel (and other reasons), it is not possible to use PinToSibling to attach them to existing HUD panels. These panels can be configured by editing /tf/resource/ui/MedigunInfo.res.

![Example](https://puu.sh/szQ8z/b93395ce81.png)

## ConVars
* <a name="ce_mediguninfo_enabled">`ce_mediguninfo_enabled`</a>: Enables the Medigun Info module.

## ConCommands
* <a name="ce_mediguninfo_reload_settings">`ce_mediguninfo_reload_settings`</a>: Reloads the configuration file for medigun info panels (from /tf/resource/ui/MedigunInfo.res)

# Embedded Medigun Panels

[[https://github.com/PazerOP/CastingEssentials/blob/gh-pages/images/wiki/mediguninfo/embedded.png|alt=Example]]
