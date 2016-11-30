When watching an STV or an STV demo, convinces the game that a specified player is the local player. This makes the killfeed highlight kills you participated in.

Without localplayer module:
![](https://puu.sh/szMt7/49097420bf.png)

With localplayer module:
![](https://puu.sh/szMt9/92a428dfe7.png)

## ConVars
* <a name="ce_localplayer_enabled">`ce_localplayer_enabled`</a>: Enables the local player module.
* <a name="ce_localplayer_player">`ce_localplayer_player`</a>: If non-zero, specifies the player entindex to consider as the local player.
* <a name="ce_localplayer_track_spec_target">`ce_localplayer_track_spec_target`</a>: If set to `1`, automatically updates `ce_localplayer_player` to the current player being spectated.

## ConCommands
* <a name="ce_localplayer_set_current_target">`ce_localplayer_set_current_target`</a>: Manually updates `ce_localplayer_player` with the current player being spectated.
