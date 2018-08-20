## Editing the configuration
Most configuration is in a file called /etc/parameters.conf, on-board the drone.
* [CrazyPilot's YouTube tutorial on editing /etc/parameters.conf](https://www.youtube.com/watch?v=NbjnA0IQi_8)

Some config is in the startup-script, given as startup parameters to the main program: "dragon-prog".

## Setting bitrate/reducing the data usage for video
"I did experiment a bit with limiting disco video streaming bandwidth to FFPro. For persistancy I modded /usr/bin/DragonStarter.sh script and applied -q option to dragon-prog execution line. Normally I would get 2.4Mbit streaming while disco is recording in 1080p. You can go down with 0.8 Mbit steps - ie limiting streaming bandwidth either to 1.6Mbit or 0.8Mbit. One thing to note with dragon-prog -q option - you have to set bandwidth limit a bit ABOVE desired result - otherwise streaming bandwidth starts flipping between lower values. Ie for achieving 0.8Mbit limit you should set dragon-prog -q 1000 - and for 1.6Mbit it should be 1800 (and not 1600). It needs a bit headroom - otherwise bandwidth flipping occurs."
at -q 500, the lag is really noticeable

## USB ports
The right USB-port supports OTG without issues.
> left USB port does not seem to power devices - UNLESS you plug USB hub into it?

The USB-ports are Micro-USB AB; they are a tiny bit larger than micro B, because they are missing the chamfer. They are backwards compatible but feel less tight. This is especially a problem when flying with a Disco4g-modem connected.

Kristian @ slack:
>it is part number 475890001 or 475891001 from molex (identical parts)
>https://www.molex.com/pdm_docs/sd/475890001_sd.pdf
>https://www.molex.com/pdm_docs/sd/475891001_sd.pdf