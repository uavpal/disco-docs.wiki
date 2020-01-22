Replacing (or supplementing) your stock battery with a larger capacity battery can extend the flight time from 45 minutes to well over two hours with Li-Ion cells<ref>[https://www.youtube.com/watch?v=tWWhD1Ld-Xk Louis Mcnair: 150 minute flight on YouTube]</ref>. On the bottom of this page you can find some general information about batteries.
==Requirements== 
* 11.1V, but the CHUCK (and motor) can take more. 
** The motor is reported to drop in power around 9.5V: loosing height when turning, slow climbing.
** The motor/ESC cuts out at 9.0V<ref>according to 'jc fa' on slack; video proof: https://www.youtube.com/watch?v=YVNAgieJl9k</ref> 
* 16A power requirement during take-off<ref>https://youtu.be/2i0zmSclT8g</ref>; when cruising the current draw should be ~3.5A<ref>calculated from capacity devided by flight time https://github.com/uavpal/disco-docs/issues/14</ref>
** the label on the Disco says 30A
* balanced (the battery sits about in the middle, but too heavy or too much to a side makes your Disco unstable/quirky/inefficient)
** people have been using batteries of up to 900 grams, but it will impact flight (and landing...)
* dimensions: 3.4" wide, 1.7" long; the stock battery is 1.2" high but there's room for more.
** you can cut out a bit of foam, but the servo wires run close to the battery
** there's a bit of spare height available as-is
* XT60 connector


==Stock equipment==
* a 2.7Ah battery
** '45 minutes runtime'
** 10C
** 3.4 x 1.2 x 1.7 inches<ref>https://www.dronethusiast.com/parrot-disco-fpv-accessories/</ref> (86mm * 30mm * 4.32mm)
** 185g (6.5 ounches)
* a balance charger 
* the SkyController 2 has a 7.4 V, 2.7 Ah battery<ref>[http://www.techinsights.com/reports-and-subscriptions/open-market-reports/Report-Profile/?ReportKey=11539 TechInsights: Deep Dive Teardown of the Parrot Disco FPV - Drone]</ref>, charged with the same balance charger as the Disco's battery

==Popular LiPo battery upgrades==
* Turingy/Multistar is Hobbyking's own brand; a bit larger than the stock battery, so *carefully* cut out a bit of space in the width of the Disco
* Battery packs sold on eBay and Aliexpress often have poor quality

Also check the pre-built Li-Ions packs below.
==(DIY) 18650 battery packs==
* Some fly 3S2P cells made of 18650 cells. Those cells are cheap and relatively light.
* Some criticism exists about their reliability<ref>https://www.rcgroups.com/forums/showpost.php?s=698f68a404429deff8bd0a8c61545523&p=39822551&postcount=2940</ref>
* modern 18650 cells exist that supply 30A, so in theory a 3S1P would suffice.
* A 18650 cell is shorter (65mm) than the battery compartment (87mm) and two are thinner (2*18=36mm) than the 43mm space, but three cells (3*18mm) are too heigh.
* Li-Ion cells have a sharper voltage drop, so configuring the CHUCK (battery table) is paramount. Notice the voltage requirement for the motor.

==Software configuration of custom batteries==
When using custom batteries "you do also have to update a voltage table in the disco to get a proper % remaining reading with these packs as the Disco does not measure current but uses a voltage under load to determine how much is remaining."

This is most likely only needed with 18650 and LiHV batteries that have a different voltage (drop) than standard 11.1V LiPo packs.

You need to [[manipulating CHUCK firmware|configure the C.H.U.C.K flight computer]] by modifying /etc/parameters.conf; both 'battery' and 'safety' sections need to be modified according to the battery pack's behaviour. Make note of the hints on [[manipulating CHUCK firmware]]: settings get overwritten on upgrades! <ref>[CrazyPilot's video how-to modify parameters.conf](https://www.youtube.com/watch?v=NbjnA0IQi_8)</ref>
===Reference configuration parameters===
This is just an example that works for some; the numbers you enter might vary from battery to battery (and personal preference/experience/tuning). ''Please [https://github.com/uavpal/disco-docs/issues/1 join the discussion if you're knowledgable]:'' we don't know what the parameters exactly do, and the Li-Ion characteristics aren't well understood by this writer.
<pre>#/////////////////////////////////////////////////////////////
# BATTERY
BATTERY_FILTER_CO_HZ = 1.0
VBAT_MIN = 9.7
VBAT_LOW = 9.8
VBAT_SHUTDOWN = 9.0
BATTERY_PERCENTAGE_TABLE_LENGTH = 15
BATTERY_PERCENTAGE_TABLE_VOLTAGE = 9.05, 9.45, 9.86, 10.09, 10.36, 10.83, 11.14, 11.78, 11.92, 12.01, 12.05, 12.11, 12.15, 12.22, 12.38
BATTERY_PERCENTAGE_TABLE_PERCENTAGE = 0, 5, 10, 15, 25, 45, 55, 79, 84, 88, 91, 94, 96, 98, 100
</pre><pre>
#/////////////////////////////////////////////////////////////
# PREFLIGHT
PREFLIGHT_BATTERY_LOW_LEVEL = 10
#/////////////////////////////////////////////////////////////
</pre><pre># SAFETY
SAFETY_GROUND_PROXIMITY_CHECK_ENABLED = true
# Battery voltage below which a warning is emitted.
SAFETY_LOW_BATTERY_VOLTAGE = 9.8
# Battery voltage below which a critical failure is reported.
SAFETY_CRITICAL_BATTERY_VOLTAGE = 9.6
# Battery voltage above which a EMPTY BAT failure is cancelled
SAFETY_UNCRITICAL_BATTERY_VOLTAGE = 10.3
# Battery voltage below which a warning is emitted.
SAFETY_LOW_BATTERY_PERCENT = 10
#Battery voltage below which a critical alert is emitted.
SAFETY_CRITICAL_BATTERY_PERCENT = 0</pre>

===General instructions for DIY battery packs:===
* http://www.instructables.com/id/DIY-Battery-Pack-for-Quadcopter-recycling-18650-ce/
* https://www.youtube.com/watch?v=L6mOPb81Ais
* https://hackaday.io/project/46436-3-cell-rc-battery-pack-made-with-18650-batteries
* [http://scriptasylum.com/rc_speed/lipo.html wiring scheme generator for RC packs] - versatile

==Battery basics==
* 3000mAh is 3Ah, meaning the '[https://en.wikipedia.org/wiki/Ampere_hour Amp hour]' capacity: a 3Ah battery can provide a stream of 3 Ampere for 1 hour or 1 Ampere for 3 hours.
* 1 C means "can discharge (supply it's full capacity to the drone) in one hour". So a 3Ah battery that is 10C, can give 3*10=30A of continuous power. A 2.5Ah battery that is 20C, could give 2.5*20=50A.
** there is a difference in continuous C, peak C, and charging C.

* the term 'LiPo pack' is commonly used for flat battery packs common in RC and thin laptops
** the term 'LiIon" or "Li-Ion" is commonly used for round cells, like the ubiquitous '18650' that looks like a fat penlite - found in Tesla's, vapers, older laptops.
* normal cells deliver 3.7V and are charged at 4.2V.
** "LiHV" cells run at 3.8V; some Multistar batteries are LiHV
** some cells still deliver 3.6V, but are rare
* 3S means three in series, so 3.7V*3=11.1V, or 3.8V*3=11.4V
* 3S2P means three in series, but two parallel, to double the power
* (LiFePo4 can safely be ignored)

* because the battery pack consists of three cells, each cell has to be balanced while charging: hence, you need a balance charger.

* "RC Airplane (How to...) - LiPo (Li-Po) Batteries Basics and Tips" https://www.youtube.com/watch?v=nRMwOMlA2M4&feature=youtu.be

===Popular 18650 cells for RC flying===
* As a general rule, higher storage capacity cells have lower current discharge rate. You need at least 16A discharge rate for the pack, which in a "2P" pack means minimum 8A per cell. A "3P" pack can make do with 6A per cell.
* [https://lygte-info.dk/info/batteryIndex.html Lygte-info] contains capacity measurements for hundreds of different li-ion cells. Set the table to show 3.0V cut-off values and sort on 3A capatity to find the best long-range Disco cell:
* Samsung INR18650-35E 3500mAh produces 3146 mAh @ 3A and 2814 mAh @ 10A.
* Sanyo NCR18650GA 3500mAh produces 3071 mAh @ 3A and 2791 mAh @ 10A.
* Panasonic NCR18650B 3400mah is a cell from a trusted brand with good capacity to weight ratio, but it has a very low discharge capability at <5A. You're better off picking a cell with higher discharge rate.

===21700 cells===
* 21700 cells suit the Disco well. The generally higher discharge rage of 21700 cells also means it is possible to build light-weight 1P (3-cell) battery packs using these cells while still getting a capacity boost compared to the stock battery.
* [https://lygte-info.dk/info/batteryIndex.html Lygte-info] has tests of 21700s too, and these rank highly:
* For 1P packs (3 cells):
  * Samsung INR21700-40T (3647 mAh @ 3A)
  * Sony US21700VTC6A 4000mAh (3492 mAh @ 3A)
* For 2P packs (6 cells):
  * LG 21700 M50 5000mAh (4630 mAh @ 3A)
  * Samsung INR21700-50E 5000mAh (4235 mAh @ 3A)

==Popular pre-built Li-Ion packs==
* [https://www.gettitanpower.com/products/3-5ah-11-1v-60w-endurance Titan 3S appears to be reputable]. One pack could work as they can be discharged at high current, but gets a bit hot. Two packs only fit the Disco when you cut out a part behind the original battery compartment. The shift in centre of gravity is reported to not be an issue.
* FPV-brain.net makes a 3S2P pack that is fitted for the Disco, with a 3d-printed cradle. They're only available on Facebook.
* [https://www.aliexpress.com/item/32944696094.html Kluosi UAV 7000mAh] from AliExpress claim to contain genuine Sanyo NCR18650GA cells. Many products on AliExpress are fake, but a number people have reported these battery packs are the real thing.

<a name="ballpentrick">
==Ballpen Trick==
</a>
[[https://uavpal.com/img/ballpentrick.jpg]]

Use a ballpen and push its tip into the two connectors to widen them.

Third-party as well as the stock battery connector can squeeze CHUCK's XT60 power connectors over time and the connection might become lose. This can lead to sudden power-loss during a flight due to the vibration loosening the battery connector.

👉 It is advised to include this step as part of your pre-flight checks.

==references==
<references />