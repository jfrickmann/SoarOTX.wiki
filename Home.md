<!--
SoarOTX is a package of sailplane models for OpenTX transmitters. It provides Lua scripts for timing and score keeping, graphing of log data (e.g. altitude graphs), and model configuration. FrSky Taranis and Jumper T12 transmitters are supported, but Horus and Jumper T16 are not currently supported, due to lack of support for interactive Lua scripts. The following models are available:

1. F3K - Discus Launch Glider (DLG) with flaperons. 
1. F3K Traditional - DLG without some [special features](../wiki/3.-Using-the-SoarOTX-models#f3k-model) of the above.
1. F3K RE - DLG with only rudder and elevator.
1. F5K - DLG-like electric glider for the new multi-task competition format. I do not have this kind of plane myself, and I have not yet had any flight test reports from anyone. So if you try it out, please let me know!
1. F3J - Thermal duration gliders with flaps and ailerons, launched by a winch or hi-start.
1. F5J - Electric thermal duration gliders with flaps and ailerons.
1. F3RES - Gliders with rudder, elevator, and spoilers, launched with a hi-start.

Please read this Wiki carefully, and if you have any questions afterwards, feel free to ask me at my threads on RCGroups ([F3K](https://www.rcgroups.com/forums/showthread.php?2578134-F3K-program-for-Taranis-QX7-and-X9D-with-scripts-for-score-keeping-and-graphing), [F5J](https://www.rcgroups.com/forums/showthread.php?3061554-F5J-program-for-Taranis-QX7-and-X9D-with-Lua-scripts) or [F3-RES](https://www.rcgroups.com/forums/showthread.php?3158853-F3RES-program-for-Taranis), or on the [SoarOTX Facebook page](https://www.facebook.com/SoarOTX).

---
-->
<p align="center">
<img src="https://github.com/jfrickmann/SoarOTX/blob/master/wiki/media/Lua-girl.jpg" >
</p>

SoarOTX is a family of radio programs for sailplanes. The package also includes a number of Lua script telemetry screens for timing and score keeping, browsing saved scores, graphing of telemetry data (e.g. altitude graphs), and model setup and configuration.

The [F3K](https://github.com/jfrickmann/SoarOTX/wiki/F3K-Program), [F3J](https://github.com/jfrickmann/SoarOTX/wiki/F3J-Program), [F5J](https://github.com/jfrickmann/SoarOTX/wiki/F5J-Program), and [F3RES](https://github.com/jfrickmann/SoarOTX/wiki/F3RES-Program) programs offer the full set of features, but require firmware with some special options enabled. Therefore, please follow the [installation instructions](https://github.com/jfrickmann/SoarOTX/wiki/Installation) carefully!

You can finde the guide for graphing of telemetry data [here](https://github.com/jfrickmann/SoarOTX/wiki/Graphing-of-Telemetry-Data).

The [F3K Simple and F3K RE programs](https://github.com/jfrickmann/SoarOTX/wiki/F3K-Simple-and-F3K-RE-Programs) only have the score keeping screen, and the mixes are more simple and conventional. 

Please see [this guide](https://github.com/jfrickmann/SoarOTX/wiki/Score-Keeping-for-Third-Party-Model-Definitions), if you want to add the timing and score keeping screen to a your own model.

So far, FrSky Taranis QX7, X9D, X9D+, X9lite, and Xlite transmitters are supported. Since switches vary between radio models, I have had to reassign some of them. To reassign your own switches, please go to the logical switches menu on your radio, and refer to the tables under Model Setup for the respective models. 

Horus transmitters can unfortunately not be supported at this time, because they lack the ability to use keys with Lua scripts. This is a design decision made by the OpenTX team, and outside my control. Sorry!