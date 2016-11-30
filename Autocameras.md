## ConVars

## ConCommands
* <a name="ce_autocamera_create">`ce_autocamera_create`</a>: Usage: `ce_autocamera_create <name>`. Outputs an autocamera definition to console that can be copy and pasted into an autocamera definitions file.
* <a name="ce_autocamera_goto">`ce_autocamera_goto'</a>: Usage: `ce_autocamera_goto <name>`. Teleports the camera to the specified autocamera.
* <a name="ce_autocamera_cycle">`ce_autocamera_cycle`</a>: Usage: `ce_autocamera_cycle <next/prev>`. Cycles forwards or backwards logically through the available autocameras. The behavior is as follows:
    * If already spectating from the position of an autocamera, progress forwards/backwards through the autocameras based on file order.
    * If our current position doesn't match any autocamera definintions, try to find the nearest/furthest autocamera that has line of sight (LOS) to our current position.
    * If no autocameras have LOS to our current position, find the nearest/furthest autocamera with our current position in its view frustum.
    * If our position is not in any autocamera's view frustum, find the nearest/furthest autocamera to our current position.
* <a name="ce_autocamera_reload_config">`ce_autocamera_reload_config`</a>: Reloads the autocamera definitions file (located in /tf/addons/castingessentials/autocameras/<mapname>.vdf)
* <a name="ce_autocamera_show_cameras">`ce_autocamera_show_cameras`</a>: Draws a debug overlay showing all autocameras on the map. If value is >= 2, draws autocamera frustums as well.