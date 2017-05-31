# How the active light mode works

LORA sensors are used in the lab to sense temperature, humidity, **_brightness_** and motion.
The brightness info is send directly to the API and the light brightness is set following this chart:

![](https://img15.hostingpics.net/pics/258008Lightslope.png)
On the horizontal axes : ambient brightness (input); on the vertical axes : set brightness level for the light (output)