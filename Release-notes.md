### 2020-04-08
Jumper T12 support has been added.
### 2020-04-07
In the F5J program, the following logical switch has been changed from:
<br><code>
L24	a>x	Motor	00:00:29	---	---	---
</code>
to:
<code>
L24	a=x	Motor	00:00:30	---	---	---
</code><br>
The issue is that if someone accidentally disables or deletes the special function that resets the motor timer between flights, and the motor is restarted when the motor timer is >= 30 sec., then the motor will not shut off again!! **Therefore, I suggest that you also make that change to your existing F5J models, so you hopefully never encounter that.**

### 2020-04-04
* The Lua scripts have been refactored to better support the growing number of radio models. The new scripts will generally work with the existing models, but all of the Lua scripts should be replaced, to avoid having old and new scripts mixed together.
* If you copy the new scripts to your SD card by overwriting instead of deleting the existing scripts, then you will have to manually delete the script `/SCRIPTS/TELEMETRY/JF3K/SK4.lua`, as it is not replaced, and will cause an error if left in place.
* Key (button) inputs have been "standardized" across different radio models. As a consequence, some keys have changed.
* There is a new on-screen help function, showing which keys do what. It is active when the first menu is opened, and can be toggled with the MENU key (SHIFT key on Xlite).
* There is a new Flaperon Alignment script for the F3K program, allowing you to set end points and make common curve adjustment with the throttle trim, in addition to the existing alignment with the aileron trim. Now you can set up flaperons in one menu, instead of going back and forth between Alignment and Channel Configuration to set end points. Start with the end points, and then the center point. To use the new alignment script with an old model setup, you have to add the following Special Function (you may copy and modify SF14):
` L43 - Adjust GV8:Aux (TrmT) `
* Finally, I have made a three-part video on how to setup a new plane with the F3K program:
1. [Channel Configuration](https://youtu.be/jjedsOoY6gs)
1. [Flaperon Setup](https://youtu.be/q-HaNRglSJ4)
1. [The Rest](https://youtu.be/fA9GMYDGCUk)