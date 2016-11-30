Automatically switches spectator targets when an specific event occurs.

Currently, the module only supports switching to the killer when your current spectator target is killed. Both `ce_cameraautoswitch_enabled` and `ce_cameraautoswitch_killer` must be enabled for this effect.

## ConVars
* `ce_cameraautoswitch_enabled`: Enables the autoswitching system.
* `ce_cameraautoswitch_killer`: Enables automatically switching to the killer when your current spectator target is killed. `ce_cameraautoswitch_enabled` must be enabled for this cvar to have any effect.
* `ce_cameraautoswitch_killer_delay`: Delay before switching to the killer after your current spectator target is killed. If you are spectating a different player when the delay is over, the queued automatic switch will be cancelled.