Renders player health as an infill over the player, similar to CS:GO.

## ConVars
* <a name="ce_infills_enable">`ce_infills_enable`</a>: Enables player infills.
* <a name="ce_infills_additive">`ce_infills_additive`</a>: Switches between additive and alpha blending. Additive rendering can preserve more detail of the underlying player, but will be less visible as the underlying colors become brighter.
* <a name="ce_infills_hurt_red">`ce_infills_hurt_red`</a>: RGBA color for infill of red players who are injured.
* <a name="ce_infills_hurt_blue">`ce_infills_hurt_blue`</a>: RGBA color for infill of blue players who are injured.
* <a name="ce_infills_buffed_red">`ce_infills_buffed_red`</a>: RGBA color for infill of red players who are overhealed.
* <a name="ce_infills_buffed_blue">`ce_infills_buffed_blue`</a>: RGBA color for infill of blue players who are overhealed.

The flickering/fading effect may be better understood by playing with https://www.desmos.com/calculator/0o2lr0ta15.
* <a name="ce_infills_flicker_hertz">`ce_infills_flicker_hertz`</a>: Frequency of the on-hurt flicker.
* <a name="ce_infills_flicker_intensity">`ce_infills_flicker_intensity`</a>: Intensity of the on-hurt flicker.
* <a name="ce_infills_flicker_after_hurt_time">`ce_infills_flicker_after_hurt_time`</a>: Amount of time over which to perform the flickering function.
* <a name="ce_infills_flicker_after_hurt_bias">`ce_infills_flicker_after_hurt_bias`</a>: Bias of the flickering intensity function.
* <a name="ce_infills_fade_after_hurt_time">`ce_infills_fade_after_hurt_time`</a>: Amount of time over which to perform the fading function.
* <a name="ce_infills_fade_after_hurt_bias">`ce_infills_fade_after_hurt_bias`</a>: Bias of the fading function.

## ConCommands
* <a name="ce_infills_test">`ce_infills_test`</a>: Causes all "time since last hurt" counters to be reset, triggering any flickers/fades again. This is useful for fine-tuning flicker/fade effects on local servers with bots.
