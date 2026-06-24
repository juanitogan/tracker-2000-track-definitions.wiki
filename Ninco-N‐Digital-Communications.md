## A very brief history of N-Digital

Ninco [announced a digital system in 2004](https://web.archive.org/web/20041020022231/http://www.ninco.com:80/docs/digital_new.pdf) to be launched in 2005.  Ten years later, in 2015, Ninco had expected to launch a new wireless digital system called Digital WiCo, but [it was cancelled after development and before launch](https://web.archive.org/web/20150702121954/http://www.slotcar-today.com/en/notices/2015/07/ninco-take-a-step-back-wico-cancelled-4434.php).  This was, effectively, also the end of N-Digital.  Analog WI·CO had appeared in 2012.  In late 2015 the last three analog WI·CO sets appeared, followed by three wired analog sets in early 2016, and that was the end of Ninco 1:32 with no new 1:32 products appearing after that.  Later in 2016, [Ninco shifted to the toy market with 1:43 slot sets](https://nubedejuguetes.wordpress.com/2016/04/18/ninco-da-el-paso-hacia-el-slot-143/), and that is where they stayed (along with their RC products, etc.).


## Powerbase versions

With versions 104 and 105, the powerbase version can be found by holding down any one of the four powerbase buttons (MENU, START, <, >) during powerup. The display will briefly show the version, e.g. 0105, on the top line of the digit display (with all other digits on the display being zeroes).

From 106 on, the version no longer displays on the console. 108 is determined by looking for the new RS-232 data coming from the Mini-DIN-6 OUT port. This is most easily done by hooking up the powerbase to a PC and running the ND Tester tool found here: http://www.pclapcounter.be/nd108tesdownload_and_manual.html.

**104** – Hardware at v1.0. First release. Has a bug with setting Amateur and Pro modes where you could land in one of four throttle ramps (instead of two) depending on what order you set what settings (and, in general, Amateur was really Pro and vice verse). https://www.slotforum.com/threads/ninco-n-digital-race-modes.21538/post-233851  
**105** – Hardware at v2.0. Fixed the Amateur/Pro bug. Stores some settings between power cycles.  
**NOTE:** Opinions vary after this point as to what is what; this is the best I could derive.  
**106** – Hardware at v3.0. No longer shows firmware version (thus, version numbers are now just a guess). The first controller position (the one at 470 ohms) now sets a speed other than 0 (in Amateur mode only, it seems). Also known as version CAR (because no version number is shown before going into CAR-setup mode).  
**107** – Hardware at v3.0. Changed the throttle ramps (more comfortable/discriminating modes between Amateur and Pro). Note that one Spanish source says these were changed in both 106 and 108, and not 107.  
**108** – Hardware at v3.0. Added sending more RS-232 data through the Mini-DIN-6 OUT port. Improved car detection.  
**108** – Hardware at v2.0. Older hardware with updated firmware (likely clearing old stock).

Communications are limited and/or faulty (odd number cars have ~5% error, fuel data reversed, cars must start within 4 secs of each other...) until 108 was released. Older versions send car positions during a race (at each start/finish crossing) as well as \[so it sounds\] race data at the end of the race as you scroll through it on the console. 108 added sending (at each s/f crossing) that car’s controller number, its time since start of race, and its fastest lap time.

https://www.slotforum.com/threads/data-port-out.20899/post-225895  
https://www.slotforum.com/threads/technical-info-about-n-digital-1-08-and-1-07-consoles.50235/post-551632

No version includes any pit data. [I don’t know if anyone has tried hooking up a TTL-to-RS-232 convert to pin 3 to see what it might carry. Looks like sdreu and djlutz did with the BS mods.] See below for hardware hacks for pit data.

There are no known firmware upgrades released to the public... but a British dealer was doing upgrades (somehow) for a while (2013-2016):  
https://pclapcounter.forumotion.com/t1213-upgrade-your-nd-powerbase-to-version-1-08  
https://web.archive.org/web/20140809222358/http://www.slot32.co.uk/acatalog/online_catalogue_Ninco_Digital__104.html  
https://web.archive.org/web/20161019142929/http://slot32.co.uk/acatalog/online_catalogue_Ninco_Digital__104.html

Ninco’s headquarters in Spain was also known to have accepted trade-ins for the latest powerbase for a time (well, at least for 104 to 105).

### Known faults

*   v105 and likely all. A fault has been recently identified (August 2025) in a v105 powerbase—and likely all powerbases. The fault was first identified in a Multilane Sensor (40206) piece—which has no known firmware upgrades—and, thus, likely exists everywhere. The problem in brief: coming to a stop on a powerbase or ML dead strip will generate incorrect data, sometimes crediting other cars or losing data. This is suspected to be true with the pit-lane dead strip as well. It may even be true when merely letting go of the throttle on dead strips. For more details, see the “Multilane Sensor (40206) mod” section.  
      
    The gist of the general advice is to never place a car on the dead strips… anywhere, ever… and to not use controller ports 1 and 2, ever. Reboot often. And record the finish line on video. (If you must run 7 cars, put your most advanced driver and/or most stable car on 2; if you must run 8 cars—bad idea—put your most advanced drivers and/or most stable cars on 1 and 2, and put your weakest driver/car on 3 since 3 is often the recipient of laps from other cars.) Update: Avoid 3 as well if you can.
    
*   v105 (others unknown). PS mode beeps and buzzes when the lead car hits 24 laps. It is believed this is due to the GP-mode (et al) setting of 25 laps and that this is the last-lap signal for the other modes even while in PS mode (three beeps and buzzes). This theory sounds easy to test but is not because once you switch modes, the laps setting resets to 25.
    
*   All (pretty sure). Phantom lane changes (when you change lanes without hitting the button) are a semi-regular occurrence. I has been noticed that spreading the braids into a V shape makes this worse. Far, far worse (like, 80% of the time). So keep your braids straight.
    
*   All (pretty sure). Cars can get deprogrammed/reprogrammed mid race, due to a crash or other event (such as you or someone else stopping on a dead strip). Rare, but it happens. This results in restarting the race… unless you have a spare powerbase to reprogram the car with while your main powerbase is paused (no need for a whole second track: just plug in your spare powerbase \[borrow one of the two plugs in your main powerbase if you need to\], plug a controller into the appropriate spot, set your car on the bit of rail that is not the dead strip, program the car, and move it back to the race track and go).

### Digital throttle

The N-Digital throttle controls speed via [pulse-width modulation](https://en.wikipedia.org/wiki/Pulse-width_modulation) (PWM). RichG measured these pulses with an oscilloscope and found their width to range from 0.5ms to 7.0ms, on an 8.0ms cycle. While much of the later online discussions then used these pulse widths as speed numbers, for this document I am assigning speed numbers as follows (which is, basically, the pulse width times 2) because integers are easier to grok in the long run (trust me, I tried this whole doc both ways):

<table><thead valign="top">
  <tr>
    <th rowspan="2">Speed</th>
    <th rowspan="2">Pulse Width<br>(ms)</th>
    <th colspan="2">Duty Cycle</th>
    <th rowspan="2">Approx Volts<br>(V)</th>
  </tr>
  <tr>
    <th>%</th>
    <th>/</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td>0</td>
    <td>0</td>
    <td>0.00%</td>
    <td>0/0</td>
    <td>0.0V</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0.5</td>
    <td>6.25%</td>
    <td>01/16/25</td>
    <td>0.8V</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>12.50%</td>
    <td>01/08/25</td>
    <td>1.6V</td>
  </tr>
  <tr>
    <td>3</td>
    <td>1.5</td>
    <td>18.75%</td>
    <td>03/16/25</td>
    <td>2.4V</td>
  </tr>
  <tr>
    <td>4</td>
    <td>2</td>
    <td>25.00%</td>
    <td>01/04/25</td>
    <td>3.2V</td>
  </tr>
  <tr>
    <td>5</td>
    <td>2.5</td>
    <td>31.25%</td>
    <td>05/16/25</td>
    <td>4.0V</td>
  </tr>
  <tr>
    <td>6</td>
    <td>3</td>
    <td>37.50%</td>
    <td>03/08/25</td>
    <td>4.8V</td>
  </tr>
  <tr>
    <td>7</td>
    <td>3.5</td>
    <td>43.75%</td>
    <td>07/16/25</td>
    <td>5.6V</td>
  </tr>
  <tr>
    <td>8</td>
    <td>4</td>
    <td>50.00%</td>
    <td>01/02/25</td>
    <td>6.4V</td>
  </tr>
  <tr>
    <td>9</td>
    <td>4.5</td>
    <td>56.25%</td>
    <td>09/16/25</td>
    <td>7.2V</td>
  </tr>
  <tr>
    <td>10</td>
    <td>5</td>
    <td>62.50%</td>
    <td>05/08/25</td>
    <td>8.0V</td>
  </tr>
  <tr>
    <td>11</td>
    <td>5.5</td>
    <td>68.75%</td>
    <td>11/16/25</td>
    <td>8.8V</td>
  </tr>
  <tr>
    <td>12</td>
    <td>6</td>
    <td>75.00%</td>
    <td>03/04/25</td>
    <td>9.6V</td>
  </tr>
  <tr>
    <td>13</td>
    <td>6.5</td>
    <td>81.25%</td>
    <td>13/16</td>
    <td>10.4V</td>
  </tr>
  <tr>
    <td>14</td>
    <td>7</td>
    <td>87.50%</td>
    <td>07/08/25</td>
    <td>11.2V</td>
  </tr>
  <tr>
    <td>15*</td>
    <td>7.5</td>
    <td>93.75%</td>
    <td>15/16</td>
    <td>12.0V</td>
  </tr>
  <tr>
    <td>16*</td>
    <td>8</td>
    <td>100.00%</td>
    <td>1</td>
    <td>12.6V</td>
  </tr>
</tbody></table>

https://www.slotforum.com/threads/pwm-pulse-width-modulation-of-slot-car-motors.21070  
\* Not in use in any powerbase version.

### Throttle ramps

Everything here is in reference to the standard controller and not the 40307 Progressive Controller. The is because the progressive controller is of questionable use (for the 105 at least, and likely all versions). It is of no help in amateur mode and, while it can expose 4 new steps in pro mode, you also lose 4 steps, along with gaining no significant low-end sensitivity (speeds 1-4). Thus, it can be of some use to low-rpm motors... but otherwise you will be better off modding a standard controller to your exact needs... or using a 3rd-party or custom controller that exposes all 14 pro-mode positions.  
https://www.slotforum.com/threads/n40307-progressive-controller.30420/post-325266

\[Side note: The Progressive Controller appears to have the same ramp as the standard controller at it’s minimum setting—and not somewhere in the middle like one would assume (with the exception that it starts out with speeds 0|1|1 instead of 0|0|1).\]

Much has been said about Ninco’s N-Digital throttle ramps. The majority of it, complaints. And those mostly in the form of assuming mistakes and/or incompetence by Ninco (and, indeed, there is something wrong with the 104 having 2 extra accidental modes). And, yet, when I examine the 105’s throttle ramps versus likely design goals, they don’t look nearly as idiotic as the louder complainers claim. While I’m no fan of the throttle ramps either, I tend to agree with one defender of them on the forums that said something to the effect that the 105’s Amateur mode was good for high-RPM motors and Pro mode was good for low-RPM motors (such as RAID cars).

Here’s the gist of what I see:

I see a lot of complaints with little or no detail as to use case. Are you running with or without magnets? Are you running high or low RPM motors? What is the primary radius of the curves in your track (R1...R5)? These things matter when tuning throttle performance and such. And, yet, the complaints poured out with no reference to any of these critical details. Hmm. What were they really whining about, I wonder?

All that aside, when I look at the 105 Amateur ramp versus the N-Digital Master Track kit (40101) with all its R1 curves, it seems pretty apparent that the Amateur ramp targeted that kit. That would make sense, right? Amateur thus gives you a nice ramp up to about the max R1 speed for ready-to-run (R2R) Ninco cars; then it plateaus for a step to help you not overshoot it; then it gives you (as far as I can surmise) a Nitro boost after that for the straights (and/or “wow” effect... because nobody wants their new toy to be slow). After that logic, the Pro mode seems pretty self explanatory for magnet maniacs on wider curves and/or low-RPM stuff.

Given that, I suspect there was plenty of discussion (and testing) at Ninco as to where to top out the Amateur mode. Personally, I wish they had topped the speed in the 8-10 range (instead of 12) as that would have saved me a lot of damage on my cars by people who just gotta gun it all the time, on my early R1-heavy tracks. But, given the suspected need for that “wow” effect out of the box, I get why they chose speed 12 as the max. Thus, in actuality, the only sure mistake here that I can find, given these assumed design goals and limits, is that they should have called Amateur and Pro something else (like Hairpin and Wide—and provided notes in the documentation explaining it better). Albeit, I would also call it a likely-and-preventable early mistake to design for only 2 throttle ramps given the wide range of cars and tracks this system was _obviously_ going to see. It should have been 4 ramps minimum (not unlike the 104’s quirk modes, but saner) and maybe 6 preferred. Finally, limiting the controller to 10 or 11 positions also seems to be a foreseeable fail versus an obvious digital-friendly limit of 16 (or, simply, they could have stuck with traditional analog since these “digital” controllers are still resistance based—and so what if the steps aren’t perfectly perfect—they aren’t anyway) but there could be manufacturing factors here I’m unaware of. This is also something the later-and-more-expensive controller definitely should have overcome—and maybe with a speed limiter rather than a ramp changer if only adding a single knob.

\[Side note: Had it been up to me, given Ninco’s suspected goals, I might have pushed for an Amateur compromise with two plateaus plus the “wow”, resulting in: 0|1|2|3|4|5|5|7|7|12... but doubt it.\]

The known motor speeds by powerbase version (including the 104’s glitch modes):

<table><thead valign="top">
  <tr>
    <th></th>
    <th colspan="9">Speed</th>
  </tr>
  <tr>
    <th rowspan="2">Throttle<br/>position</th>
    <th colspan="3">104</th>
    <th colspan="3">105</th>
    <th colspan="2">107 &amp; 108</th>
    <th>Custom</th>
  </tr>
  <tr>
    <th>“Pro”</th>
    <th>“Pro/Am”<br/>Amateur</th>
    <th>“Amateur”</th>
    <th>“Am/Pro”<br/>Pro</th>
    <th>Amateur</th>
    <th>Pro</th>
    <th></th>
    <th></th>
    <th>Pro</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td>Brake 0*</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td></td>
    <td></td>
    <td>0</td>
  </tr>
  <tr>
    <td>Brake 1*</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td></td>
    <td></td>
    <td>0</td>
  </tr>
  <tr>
    <td>2**</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td></td>
    <td></td>
    <td>1</td>
  </tr>
  <tr>
    <td>3</td>
    <td>2</td>
    <td>2</td>
    <td>4</td>
    <td>4</td>
    <td>2</td>
    <td>4</td>
    <td></td>
    <td></td>
    <td>3</td>
  </tr>
  <tr>
    <td>4</td>
    <td>3</td>
    <td>3</td>
    <td>6</td>
    <td>6</td>
    <td>3</td>
    <td>6</td>
    <td></td>
    <td></td>
    <td>4</td>
  </tr>
  <tr>
    <td>5</td>
    <td>4</td>
    <td>4</td>
    <td>7</td>
    <td>7</td>
    <td>4</td>
    <td>7</td>
    <td></td>
    <td></td>
    <td>5</td>
  </tr>
  <tr>
    <td>6</td>
    <td>5</td>
    <td>5</td>
    <td>9</td>
    <td>9</td>
    <td>5</td>
    <td>9</td>
    <td></td>
    <td></td>
    <td>6</td>
  </tr>
  <tr>
    <td>7</td>
    <td>5</td>
    <td>5</td>
    <td>10</td>
    <td>10</td>
    <td>5</td>
    <td>10</td>
    <td></td>
    <td></td>
    <td>7</td>
  </tr>
  <tr>
    <td>8</td>
    <td>7</td>
    <td>12</td>
    <td>12</td>
    <td>12</td>
    <td>12</td>
    <td>12</td>
    <td></td>
    <td></td>
    <td>8</td>
  </tr>
  <tr>
    <td>9</td>
    <td>9</td>
    <td>12</td>
    <td>12</td>
    <td>13</td>
    <td>12</td>
    <td>13</td>
    <td></td>
    <td></td>
    <td>9</td>
  </tr>
  <tr>
    <td>10</td>
    <td>10</td>
    <td>12</td>
    <td>12</td>
    <td>14</td>
    <td>12</td>
    <td>14</td>
    <td></td>
    <td></td>
    <td>10</td>
  </tr>
  <tr>
    <td>11</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>11</td>
  </tr>
  <tr>
    <td>12</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>12</td>
  </tr>
  <tr>
    <td>13</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>13</td>
  </tr>
  <tr>
    <td>14</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>14</td>
  </tr>
</tbody></table>

https://www.slotforum.com/threads/version-105-throttle-curves.23286/  
\* The brake positions, some have said, send a reverse current to the motor to help stop it.  
\*\* Some consider speed 1 to be intended for coasting since many motors/cars are not responsive enough to start moving from a stop with such small current pulses (0.8V avg). It appears some motors don’t respond at speed 2 either (1.6V) but I find that high-RPM/high-torque motors do indeed respond at speed 2 and need it for R1 corners (meaning modes without speed 2 \[such as the 105’s Pro mode\] are not usable with fast cars on tracks with R1 corners).

#### What speed is the low-fuel penalty speed (in pit-stop mode)?

This is proving hard to answer. I find it to be both 4 and 5 on the 105 depending on car and/or motor (Am and Pro being the same even though Pro does not normally have a speed 5 on the throttle). For example, the cars with a Ninco NC-5 motor have a low-fuel speed of 5, while the car with a TechniToys RX-81 motor drops to 4. I’ve double-checked the results and I’m stumped. Perhaps a chip difference (the NC-5s have an older chip... I believe). Anyhow, speeds 4 or 5 are not much of a discouragement to some higher-RPM cars on R2 tracks, and speed 4 will kill some low-RPM cars (especially on the dead spots).

I know, limiting some cars to 4 and others to 5 makes absolutely no logical sense (unless it tracks average speed and bases it on that—it does take the RX-81 three times longer to get a low-fuel signal) and I wouldn’t believe it if I wasn’t seeing it myself. Even now, I still don’t believe it and suspect I’m missing something. But, in Pro mode, for example, where speed 4 is the lowest speed, the RX-81 drops to that same low speed while the NC-5 drops to a speed a tad higher than it’s lowest (155mph \[speed 5\] instead of 125mph \[speed 4\] in the NC-5’s case). What could I be missing? I need an oscilloscope and a desire to waste a few days chasing it out.

#### Throttle resistors

<img width="600" height="321" alt="image" src="https://github.com/user-attachments/assets/3eaabac6-8f41-4a75-a04c-7aa91001f4f8" />

<img width="319" height="158" alt="image" src="https://github.com/user-attachments/assets/0947d310-bb6c-4149-82fe-4b1aa4e17bae" />

This section is intended to be useful for modding a standard controller (or building a custom controller). The goal would be to replace the resistors with ones that will land you approximately halfway between the values given below.

[https://www.slotforum.com/threads/create-your-own-throttle-profile-by-modifying-the-standard-n-digital-controller.31482/](https://www.slotforum.com/threads/create-your-own-throttle-profile-by-modifying-the-standard-n-digital-controller.31482/)

_Approximate_ minimum resistance values (thresholds) required to trigger next stored speed, in ohms:

<table><thead valign="top">
  <tr>
    <th></th>
    <th colspan="8">Minimum Resistance (ohms)</th>
  </tr>
  <tr>
    <th rowspan="2">Threshold</th>
    <th colspan="2">104<sup>[1]</sup></th>
    <th colspan="2">105<sup>[2]</sup></th>
    <th colspan="2">106<sup>[2]</sup></th>
    <th colspan="2">108<sup>[2]</sup></th>
  </tr>
  <tr>
    <th>Amateur</th>
    <th>Pro</th>
    <th>Amateur</th>
    <th>Pro</th>
    <th>Amateur</th>
    <th>Pro</th>
    <th>Amateur</th>
    <th>Pro</th>
  </tr>
</thead>
<tbody align="right">
  <tr>
    <td align="center">1</td>
    <td>700</td>
    <td>700</td>
    <td>700</td>
    <td>700</td>
    <td>470</td>
    <td>700</td>
    <td>470</td>
    <td>870</td>
  </tr>
  <tr>
    <td align="center">2</td>
    <td>?1300</td>
    <td>1000</td>
    <td>1000</td>
    <td>1000</td>
    <td>1000</td>
    <td>1000</td>
    <td>570</td>
    <td>1000</td>
  </tr>
  <tr>
    <td align="center">3</td>
    <td>?2100</td>
    <td>1300</td>
    <td>1670</td>
    <td>1340</td>
    <td>1640</td>
    <td>1280</td>
    <td>1750</td>
    <td>1270</td>
  </tr>
  <tr>
    <td align="center">4</td>
    <td>2500</td>
    <td>1700</td>
    <td>2500</td>
    <td>1670</td>
    <td>2450</td>
    <td>1640</td>
    <td>3660</td>
    <td>1780</td>
  </tr>
  <tr>
    <td align="center">5</td>
    <td>3600</td>
    <td>2100</td>
    <td>3560</td>
    <td>2050</td>
    <td>3540</td>
    <td>2050</td>
    <td>5650</td>
    <td>2310</td>
  </tr>
  <tr>
    <td align="center">6</td>
    <td>?</td>
    <td>2500</td>
    <td>5250</td>
    <td>2500</td>
    <td>5030</td>
    <td>2450</td>
    <td>7200</td>
    <td>2920</td>
  </tr>
  <tr>
    <td align="center">7</td>
    <td>5900</td>
    <td>3000</td>
    <td>6100</td>
    <td>3000</td>
    <td>5960</td>
    <td>3000</td>
    <td>9100</td>
    <td>3660</td>
  </tr>
  <tr>
    <td align="center">8</td>
    <td></td>
    <td>3600</td>
    <td></td>
    <td>3560</td>
    <td></td>
    <td>3540</td>
    <td></td>
    <td>4540</td>
  </tr>
  <tr>
    <td align="center">9</td>
    <td></td>
    <td>4200</td>
    <td></td>
    <td>4250</td>
    <td></td>
    <td>4250</td>
    <td></td>
    <td>5650</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td></td>
    <td>5000</td>
    <td></td>
    <td>5250</td>
    <td></td>
    <td>5040</td>
    <td></td>
    <td>7120</td>
  </tr>
  <tr>
    <td align="center">11</td>
    <td></td>
    <td>5900</td>
    <td></td>
    <td>6100</td>
    <td></td>
    <td>5960</td>
    <td></td>
    <td>9320</td>
  </tr>
  <tr>
    <td align="center">12</td>
    <td></td>
    <td>7100</td>
    <td></td>
    <td>7500</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">13</td>
    <td></td>
    <td>8500</td>
    <td></td>
    <td>9150</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</tbody></table>

\[1\] https://www.slotforum.com/threads/version-105-throttle-curves.23286/post-252648  
\[2\] [Escoger las resistencias de los mandos para N-D - Slotdigital (new link)](https://www.slotdigital.com/viewtopic.php?f=44&t=7338)  
BTW: I used https://web.archive.org/web/20110803133858/http://www.slotdigital.com/forums/index.php?showforum=9 to find titles for topic numbers to lookup on new site:  
http://www.slotdigital.com/forums/index.php?showtopic=18364 = https://www.slotdigital.com/viewtopic.php?f=44&t=7338  
http://www.slotdigital.com/forums/index.php?showtopic=18160 = https://www.slotdigital.com/viewtopic.php?f=44&t=7317

I was curious, however, of some of the Amateur thresholds in the above table and have derived this table instead to understand it better. The numbers in $\color{Salmon}light \space red$ are where the controller stops are; $\color{Gray}gray$ are the hidden values:

<table><thead valign="top">
  <tr>
    <th></th>
    <th colspan="8">Resistance (ohms)</th>
  </tr>
  <tr>
    <th rowspan="2">Speed</th>
    <th colspan="2">104<sup>[1]</sup></th>
    <th colspan="2">105<sup>[2]</sup></th>
    <th colspan="2">106<sup>[2]</sup><br>speeds unknown**</th>
    <th colspan="2">108<sup>[2]</sup><br>speeds unknown**</th>
  </tr>
  <tr>
    <th>Amateur</th>
    <th>Pro</td>
    <th>Amateur</th>
    <th>Pro</td>
    <th>Amateur</th>
    <th>Pro</td>
    <th>Amateur</th>
    <th>Pro</th>
  </tr>
</thead>
<tbody align="right" valign="top">
  <tr>
    <td align="center">0</td>
    <td>0<br>$\color{Salmon}\{0\}$<br>$\color{Salmon}\{470\}$</td>
    <td>0<br>$\color{Salmon}\{0\}$<br>$\color{Salmon}\{470\}$</td>
    <td>0<br>$\color{Salmon}\{0\}$<br>$\color{Salmon}\{470\}$</td>
    <td>0<br>$\color{Salmon}\{0\}$<br>$\color{Salmon}\{470\}$</td>
    <td>0<br>$\color{Salmon}\{0\}$</td>
    <td>0<br>$\color{Salmon}\{0\}$<br>$\color{Salmon}\{470\}$</td>
    <td>0<br>$\color{Salmon}\{0\}$</td>
    <td>0<br>$\color{Salmon}\{0\}$<br>$\color{Salmon}\{470\}$</td>
  </tr>
  <tr>
    <td align="center">1</td>
    <td>700<br>$\color{Salmon}\{940\}$</td>
    <td>700<br>$\color{Salmon}\{940\}$</td>
    <td>700<br>$\color{Salmon}\{940\}$</td>
    <td>700<br>$\color{Salmon}\{940\}$</td>
    <td>470<br>$\color{Salmon}?\{470\}$<br>$\color{Salmon}\{940\}$</td>
    <td>700<br>$\color{Salmon}\{940\}$</td>
    <td>470<br>$\color{Salmon}?\{470\}$</td>
    <td>870<br>$\color{Salmon}\{940\}$</td>
  </tr>
  <tr>
    <td align="center">2</td>
    <td>1000<br>$\color{Salmon}\{1410\}$</td>
    <td></td>
    <td>1000<br>$\color{Salmon}\{1410\}$</td>
    <td></td>
    <td>1000<br>$\color{Salmon}\{1410\}$</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">3</td>
    <td>1700<br>$\color{Salmon}\{2090\}$</td>
    <td>$\color{Gray}1000$</td>
    <td>1670<br>$\color{Salmon}\{2090\}$</td>
    <td>$\color{Gray}1000$</td>
    <td>1640<br>$\color{Salmon}\{2090\}$</td>
    <td>$\color{Gray}1000$</td>
    <td>570<br>$\color{Salmon}\{940\}$<br>$\color{Salmon}\{1410\}$</td>
    <td>$\color{Gray}1000$</td>
  </tr>
  <tr>
    <td align="center">4</td>
    <td>2500<br>$\color{Salmon}\{2770\}$</td>
    <td>1300<br>$\color{Salmon}\{1410\}$</td>
    <td>2500<br>$\color{Salmon}\{2770\}$</td>
    <td>1340<br>$\color{Salmon}\{1410\}$</td>
    <td>2450<br>$\color{Salmon}\{2770\}$</td>
    <td>1280<br>$\color{Salmon}\{1410\}$</td>
    <td>1750<br>$\color{Salmon}\{2090\}$<br>$\color{Salmon}\{2770\}$</td>
    <td>1270<br>$\color{Salmon}\{1410\}$</td>
  </tr>
  <tr>
    <td align="center">5</td>
    <td>3600<br>$\color{Salmon}\{3770\}$<br>$\color{Salmon}\{4770\}$</td>
    <td>$\color{Gray}1700$</td>
    <td>3560<br>$\color{Salmon}\{3770\}$<br>$\color{Salmon}\{4770\}$</td>
    <td>$\color{Gray}1670$</td>
    <td>3540<br>$\color{Salmon}\{3770\}$<br>$\color{Salmon}\{4770\}$</td>
    <td>$\color{Gray}1640$</td>
    <td>3660<br>$\color{Salmon}\{3770\}$<br>$\color{Salmon}\{4770\}$</td>
    <td></td>
  </tr>
  <tr>
    <td align="center">6</td>
    <td></td>
    <td>2100<br>$\color{Salmon}!\{2090\}$</td>
    <td></td>
    <td>2050<br>$\color{Salmon}\{2090\}$</td>
    <td></td>
    <td>2050<br>$\color{Salmon}\{2090\}$</td>
    <td>5650<br>$\color{Salmon}\{6270\}$</td>
    <td>1780<br>$\color{Salmon}\{2090\}$</td>
  </tr>
  <tr>
    <td align="center">7</td>
    <td></td>
    <td>2500<br>$\color{Salmon}\{2770\}$</td>
    <td></td>
    <td>2500<br>$\color{Salmon}\{2770\}$</td>
    <td></td>
    <td>2450<br>$\color{Salmon}\{2770\}$</td>
    <td>7200<br>$\color{Salmon}\{8470\}$</td>
    <td>2310<br>$\color{Salmon}\{2770\}$</td>
  </tr>
  <tr>
    <td align="center">8</td>
    <td></td>
    <td>$\color{Gray}3000$</td>
    <td></td>
    <td>$\color{Gray}3000$</td>
    <td></td>
    <td>$\color{Gray}3000$</td>
    <td></td>
    <td>$\color{Gray}2920$</td>
  </tr>
  <tr>
    <td align="center">9</td>
    <td></td>
    <td>3600<br>$\color{Salmon}\{3770\}$</td>
    <td></td>
    <td>3560<br>$\color{Salmon}\{3770\}$</td>
    <td></td>
    <td>3540<br>$\color{Salmon}\{3770\}$</td>
    <td></td>
    <td>3660<br>$\color{Salmon}\{3770\}$</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td></td>
    <td>4200<br>$\color{Salmon}\{4770\}$</td>
    <td></td>
    <td>4250<br>$\color{Salmon}\{4770\}$</td>
    <td></td>
    <td>4250<br>$\color{Salmon}\{4770\}$</td>
    <td></td>
    <td>4540<br>$\color{Salmon}\{4770\}$</td>
  </tr>
  <tr>
    <td align="center">11</td>
    <td></td>
    <td>$\color{Gray}5000$</td>
    <td>$\color{Gray}*?5250$</td>
    <td>$\color{Gray}5250$</td>
    <td>$\color{Gray}*?5030$</td>
    <td>$\color{Gray}5040$</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">12</td>
    <td>5900<br>$\color{Salmon}\{6270\}$<br>$\color{Salmon}\{8470\}$<br>$\color{Salmon}\{11770\}$</td>
    <td>5900<br>$\color{Salmon}\{6270\}$</td>
    <td>6100<br>$\color{Salmon}\{6270\}$<br>$\color{Salmon}\{8470\}$<br>$\color{Salmon}\{11770\}$</td>
    <td>6100<br>$\color{Salmon}\{6270\}$</td>
    <td>5960<br>$\color{Salmon}\{6270\}$<br>$\color{Salmon}\{8470\}$<br>$\color{Salmon}\{11770\}$</td>
    <td></td>
    <td>9100<br>$\color{Salmon}\{11770\}$</td>
    <td>5650<br>$\color{Salmon}\{6270\}$</td>
  </tr>
  <tr>
    <td align="center">13</td>
    <td></td>
    <td>7100<br>$\color{Salmon}\{8470\}$</td>
    <td></td>
    <td>7500<br>$\color{Salmon}\{8470\}$</td>
    <td></td>
    <td></td>
    <td></td>
    <td>7120<br>$\color{Salmon}\{8470\}$</td>
  </tr>
  <tr>
    <td align="center">14</td>
    <td></td>
    <td>8500<br>$\color{Salmon}\{11770\}$</td>
    <td></td>
    <td>9150<br>$\color{Salmon}\{11770\}$</td>
    <td></td>
    <td>5960<br>$\color{Salmon}\{6270\}$<br>$\color{Salmon}\{8470\}$<br>$\color{Salmon}\{11770\}$</td>
    <td></td>
    <td>9320<br>$\color{Salmon}\{11770\}$</td>
  </tr>
</tbody></table>

\* The 105 values as reported from HAL in Spain indicate that there may be a hidden speed in Amateur mode at 5250 ohms. Actual speed unknown. Same with the 106 at 5030 ohms.  
\*\* The 106 and 108 speeds are total guesswork. It seems likely I got the 106 correct, but no idea on the 108.  
!!! This table also shows that the 105 may be the best version to use a custom controller with since it exposes the most speeds (but the 108 is best for serial out... but using the ML mod with the 105 is just as good).

Side note: I saw a rumored speed 15 somewhere but haven’t yet seen any solid information about it. I suspect the rumor originates from the theoretical discussion in this post: [https://www.slotforum.com/posts/233483/](https://www.slotforum.com/posts/233483/) —which explains that a speed 16 (full-on power), while possible, is out of reach with current chip programming; but speed 15 (7.5ms), however, would not be, even though not in use.

#### Modding controllers for the 105 powerbase

To put the above table(s) to use, for example, these resistor lineups _should_ work with the 104 and 105 powerbases to create controller steps between the above thresholds. Note that (maddeningly) there is no speed 2 in the Pro mode (which pretty well makes all this useless for fast/high-RPM cars on tracks with R1 corners):

<table><thead valign="top">
  <tr>
    <th colspan="3">Standard 11-position controller (stock)</th>
    <th colspan="3">Standard 11-position controller (slower)</th>
    <th colspan="3">Standard 11-position controller (faster)</th>
    <th colspan="3">Custom 15-position controller</th>
  </tr>
  <tr>
    <th>Target<br>pro speed</th>
    <th>Resistor<br>Ω</th>
    <th>Cumulative<br>Ω</th>
    <th>Target<br>pro speed</th>
    <th>Resistor<br>Ω</th>
    <th>Cumulative<br>Ω</th>
    <th>Target<br>pro speed</th>
    <th>Resistor<br>Ω</th>
    <th>Cumulative<br>Ω</th>
    <th>Target<br>pro speed</th>
    <th>Resistor<br>Ω</th>
    <th>Cumulative<br>Ω</th>
  </tr>
</thead>
<tbody align="right">
  <tr>
    <td align="center">0</td>
    <td>0</td>
    <td>0</td>
    <td align="center">0</td>
    <td>0</td>
    <td>0</td>
    <td align="center">0</td>
    <td>0</td>
    <td>0</td>
    <td align="center">0</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td align="center">0</td>
    <td>470</td>
    <td>470</td>
    <td align="center">1</td>
    <td>820</td>
    <td>820</td>
    <td align="center">1</td>
    <td>820</td>
    <td>820</td>
    <td align="center">0*</td>
    <td>470</td>
    <td>470</td>
  </tr>
  <tr>
    <td align="center">1</td>
    <td>470</td>
    <td>940</td>
    <td align="center">3</td>
    <td>330</td>
    <td>1150</td>
    <td align="center">3</td>
    <td>330</td>
    <td>1150</td>
    <td align="center">1*</td>
    <td>470</td>
    <td>940</td>
  </tr>
  <tr>
    <td align="center">4</td>
    <td>470</td>
    <td>1410</td>
    <td align="center">4</td>
    <td>390</td>
    <td>1540</td>
    <td align="center">4</td>
    <td>390</td>
    <td>1540</td>
    <td align="center">3</td>
    <td>220</td>
    <td>1160</td>
  </tr>
  <tr>
    <td align="center">6</td>
    <td>680</td>
    <td>2090</td>
    <td align="center">5</td>
    <td>390</td>
    <td>1930</td>
    <td align="center">5</td>
    <td>390</td>
    <td>1930</td>
    <td align="center">4</td>
    <td>330</td>
    <td>1490</td>
  </tr>
  <tr>
    <td align="center">7</td>
    <td>680</td>
    <td>2770</td>
    <td align="center">6</td>
    <td>390</td>
    <td>2320</td>
    <td align="center">6</td>
    <td>390</td>
    <td>2320</td>
    <td align="center">5</td>
    <td>390</td>
    <td>1880</td>
  </tr>
  <tr>
    <td align="center">9</td>
    <td>1000</td>
    <td>3770</td>
    <td align="center">7</td>
    <td>390</td>
    <td>2710</td>
    <td align="center">7</td>
    <td>390</td>
    <td>2710</td>
    <td align="center">6</td>
    <td>390</td>
    <td>2270</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td>1000</td>
    <td>4770</td>
    <td align="center">8</td>
    <td>560</td>
    <td>3270</td>
    <td align="center">8</td>
    <td>560</td>
    <td>3270</td>
    <td align="center">7</td>
    <td>470</td>
    <td>2740</td>
  </tr>
  <tr>
    <td align="center">12</td>
    <td>1500</td>
    <td>6270</td>
    <td align="center">9</td>
    <td>560</td>
    <td>3830</td>
    <td align="center">10</td>
    <td>1500</td>
    <td>4770</td>
    <td align="center">8</td>
    <td>560</td>
    <td>3300</td>
  </tr>
  <tr>
    <td align="center">13</td>
    <td>2200</td>
    <td>8470</td>
    <td align="center">10</td>
    <td>820</td>
    <td>4650</td>
    <td align="center">12</td>
    <td>1800</td>
    <td>6570</td>
    <td align="center">9</td>
    <td>680</td>
    <td>3980</td>
  </tr>
  <tr>
    <td align="center">14</td>
    <td>3300</td>
    <td>11770</td>
    <td align="center">12</td>
    <td>1800</td>
    <td>6450</td>
    <td align="center">14</td>
    <td>3300</td>
    <td>9870</td>
    <td align="center">10</td>
    <td>820</td>
    <td>4800</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td align="center">11**</td>
    <td>1000</td>
    <td>5800</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td align="center">12</td>
    <td>1000</td>
    <td>6800</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td align="center">13</td>
    <td>1500</td>
    <td>8300</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td align="center">14</td>
    <td>1800</td>
    <td>10100</td>
  </tr>
</tbody></table>

“slower” as in: No car magnets and/or heavy on R1 curves (i.e. the Master Track kit that fits on a ping pong table).  
“faster” as in: Car magnets, R2 curves and greater, and/or low-rpm motors.  
“fastest” would be, well: Don’t mod the “as is” controller.  
\* Copying the original controller for the first two resistors for whatever reason (even though starting with 270, 680, 330... might make more sense).  
\*\* The 108 has a threshold at 5650 ohms, so speed 11 uses a 1000 (5800) instead of an 820 (5620) to avoid a collision with that (even though, yes, this is intended for the 105 and not the 108... but it doesn’t hurt to think versatile here).

There may be a terribly-creative way to mod the progressive controller to switch between ramps similar to the “slower” and “faster” ones shown above... but I doubt it. That would require careful resistor values closer (above or below, depending) to the various speed thresholds so that they switch with a smaller pot range, a willingness to likely lose some lower speeds, and who knows what else.

No, it seems a far better idea to mod a regular controller with a switch to change the top 2 or 3 resistor values between “slow” and “fast.” Or, maybe instead of a toggle switch, use a momentary switch as a turbo/nitro button (to the “slower” ramp) for speed 14 (with a 3300ohm resistor)... yeah... maybe not as fine an idea as the toggle (for car safety and/or equality), but an idea, and simpler.

Plan B:

Consider skipping speed 1... as I can find no “coasting” effect from it. Cars appear to stop the same no matter how I release the throttle. Need to test this more (update: have tested it more). I suspect speed 1 is just a leftover spec from an early controller design that then developed into some imagined use that no one had the guts to later axe. Yes, I like this idea (~UNTESTED~ TESTED):

<table><thead valign="top">
  <tr>
    <th></th>
    <th colspan="4">Standard 11-position controller<br>(stock; a.k.a. “0012”)</th>
    <th colspan="4">Standard 11-position controller<br>$\color{Blue}\Huge{\textsf{Matt’s “022” mod (winner)}}$</th>
    <th colspan="4">Standard 11-position controller<br>$\color{Salmon}\Huge{\textsf{Matt’s “0222-a” mod}}$</th>
    <th colspan="4">Standard 11-position controller<br>$\color{BrickRed}\Huge{\textsf{Matt’s “0222-b” mod}}$</th>
    <th colspan="4">105<br>thresholds reference</th>
  </tr>
  <tr>
    <th rowspan="2">Circuit<br>board<br>label</th>
    <th rowspan="2">Resistor<br>Ω</th>
    <th rowspan="2">Cumulative<br>Ω</th>
    <th rowspan="2">Am<br>speed</th>
    <th rowspan="2">Pro<br>speed</th>
    <th rowspan="2">Resistor<br>Ω</th>
    <th rowspan="2">Cumulative<br>Ω</th>
    <th rowspan="2">Am<br>speed</th>
    <th rowspan="2">Pro<br>speed</th>
    <th rowspan="2">Resistor<br>Ω</th>
    <th rowspan="2">Cumulative<br>Ω</th>
    <th rowspan="2">Am<br>speed</th>
    <th rowspan="2">Pro<br>speed</th>
    <th rowspan="2">Resistor<br>Ω</th>
    <th rowspan="2">Cumulative<br>Ω</th>
    <th rowspan="2">Am<br>speed</th>
    <th rowspan="2">Pro<br>speed</th>
    <th colspan="2">Amateur</th>
    <th colspan="2">Pro</th>
  </tr>
  <tr>
    <th>Speed</th>
    <th>Ω</th>
    <th>Speed</th>
    <th>Ω</th>
  </tr>
</thead>
<tbody align="right">
  <tr>
    <td></td>
    <td>0</td>
    <td>0</td>
    <td align="center"><b>0</b></td>
    <td align="center"><b>0</b></td>
    <td>0</td>
    <td>0</td>
    <td align="center"><b>0</b></td>
    <td align="center"><b>0</b></td>
    <td>0</td>
    <td>0</td>
    <td align="center"><b>0</b></td>
    <td align="center"><b>0</b></td>
    <td>0</td>
    <td>0</td>
    <td align="center"><b>0</b></td>
    <td align="center"><b>0</b></td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>R100</td>
    <td>470</td>
    <td>470</td>
    <td align="center"><b>0</b></td>
    <td align="center"><b>0</b></td>
    <td>1200</td>
    <td>1200</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>3</b></td>
    <td>1200</td>
    <td>1200</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>3</b></td>
    <td>1200</td>
    <td>1200</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>3</b></td>
    <td>1</td>
    <td>700</td>
    <td>1</td>
    <td>700</td>
  </tr>
  <tr>
    <td>R101</td>
    <td>470</td>
    <td>940</td>
    <td align="center"><b>1</b></td>
    <td align="center"><b>1</b></td>
    <td>330</td>
    <td>1530</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>4</b></td>
    <td>0</td>
    <td>1200</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>3</b></td>
    <td>0</td>
    <td>1200</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>3</b></td>
    <td>2</td>
    <td>1000</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>R102</td>
    <td>470</td>
    <td>1410</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>4</b></td>
    <td>330</td>
    <td>1860</td>
    <td align="center"><b>3</b></td>
    <td align="center"><b>5</b></td>
    <td>330</td>
    <td>1530</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>4</b></td>
    <td>330</td>
    <td>1530</td>
    <td align="center"><b>2</b></td>
    <td align="center"><b>4</b></td>
    <td>3</td>
    <td>1670</td>
    <td>3</td>
    <td>1000</td>
  </tr>
  <tr>
    <td>R103</td>
    <td>680</td>
    <td>2090</td>
    <td align="center"><b>3</b></td>
    <td align="center"><b>6</b></td>
    <td>390</td>
    <td>2250</td>
    <td align="center"><b>3</b></td>
    <td align="center"><b>6</b></td>
    <td>330</td>
    <td>1860</td>
    <td align="center"><b>3</b></td>
    <td align="center"><b>5</b></td>
    <td>330</td>
    <td>1860</td>
    <td align="center"><b>3</b></td>
    <td align="center"><b>5</b></td>
    <td>4</td>
    <td>2500</td>
    <td>4</td>
    <td>1340</td>
  </tr>
  <tr>
    <td>R104</td>
    <td>680</td>
    <td>2770</td>
    <td align="center"><b>4</b></td>
    <td align="center"><b>7</b></td>
    <td>470</td>
    <td>2720</td>
    <td align="center"><b>4</b></td>
    <td align="center"><b>7</b></td>
    <td>390</td>
    <td>2250</td>
    <td align="center"><b>3</b></td>
    <td align="center"><b>6</b></td>
    <td>390</td>
    <td>2250</td>
    <td align="center"><b>3</b></td>
    <td align="center"><b>6</b></td>
    <td>5</td>
    <td>3560</td>
    <td>5</td>
    <td>1670</td>
  </tr>
  <tr>
    <td>R105</td>
    <td>1000</td>
    <td>3770</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>9</b></td>
    <td>560</td>
    <td>3280</td>
    <td align="center"><b>4</b></td>
    <td align="center"><b>8</b></td>
    <td>470</td>
    <td>2720</td>
    <td align="center"><b>4</b></td>
    <td align="center"><b>7</b></td>
    <td>470</td>
    <td>2720</td>
    <td align="center"><b>4</b></td>
    <td align="center"><b>7</b></td>
    <td></td>
    <td></td>
    <td>6</td>
    <td>2050</td>
  </tr>
  <tr>
    <td>R106</td>
    <td>1000</td>
    <td>4770</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>10</b></td>
    <td>680</td>
    <td>3960</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>9</b></td>
    <td>560</td>
    <td>3280</td>
    <td align="center"><b>4</b></td>
    <td align="center"><b>8</b></td>
    <td>560</td>
    <td>3280</td>
    <td align="center"><b>4</b></td>
    <td align="center"><b>8</b></td>
    <td></td>
    <td></td>
    <td>7</td>
    <td>2500</td>
  </tr>
  <tr>
    <td>R107</td>
    <td>1500</td>
    <td>6270</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>12</b></td>
    <td>820</td>
    <td>4780</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>10</b></td>
    <td>1500</td>
    <td>4780</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>10</b></td>
    <td>680</td>
    <td>3960</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>9</b></td>
    <td></td>
    <td></td>
    <td>8</td>
    <td>3000</td>
  </tr>
  <tr>
    <td>R108</td>
    <td>2200</td>
    <td>8470</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>13</b></td>
    <td>2200</td>
    <td>6980</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>12</b></td>
    <td>2200</td>
    <td>6980</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>12</b></td>
    <td>1800</td>
    <td>5760</td>
    <td align="center"><b>5?</b></td>
    <td align="center"><b>11</b></td>
    <td></td>
    <td></td>
    <td>9</td>
    <td>3560</td>
  </tr>
  <tr>
    <td>R109</td>
    <td>3300</td>
    <td>11770</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>14</b></td>
    <td>3300</td>
    <td>10280</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>14</b></td>
    <td>3300</td>
    <td>10280</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>14</b></td>
    <td>5600</td>
    <td>11360</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>14</b></td>
    <td></td>
    <td></td>
    <td>10</td>
    <td>4250</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>-or-</td>
    <td></td>
    <td></td>
    <td></td>
    <td>?</td>
    <td>5250</td>
    <td>11</td>
    <td>5250</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>680</td>
    <td>3960</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>9</b></td>
    <td>12</td>
    <td>6100</td>
    <td>12</td>
    <td>6100</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>820</td>
    <td>4780</td>
    <td align="center"><b>5</b></td>
    <td align="center"><b>10</b></td>
    <td></td>
    <td></td>
    <td>13</td>
    <td>7500</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>6800</td>
    <td>11580</td>
    <td align="center"><b>12</b></td>
    <td align="center"><b>14</b></td>
    <td></td>
    <td></td>
    <td>14</td>
    <td>9150</td>
  </tr>
</tbody></table>

After the “022” mod (formerly called the “223”) I made the “0222-a” mod because I am suspicious I would like a nice flat spot for braking into speed 3 for R1 & R2 corners in pro mode (and am willing to sacrifice speed 9 for it). But, I didn’t like losing the doubling-up of speed 5 in amateur mode, so I then made the “0222-b” mod (where I went for speed 11 instead of 10 partly out of curiosity of what 5760 ohms might trigger in amateur mode \[not that I would be able to tell for sure\]). After a few of us playing with the 0222-b mod for some time with different cars, we were unable to discern a speed between 5 and 12 in amateur mode and are pretty confident one is not there. We did this mostly by checking deslot speeds against various curves. Thus, in the end, I retired the 0222-b mod in favor of 022.

Of note in general here is what the 105 amateur mode teaches us. Which is: You want smooth cornering speeds up to your max cornering speed for whatever your max corner radius is (R2/R3/R4/etc.), then one or more “nitro” speeds for the straights. The speeds in between max-cornering and nitro can be sacrificed first (although still valuable for traffic management and/or braking on the straights).

Work notes:

I first tried bending the resistor leads paper-clip style like an earlier modder. I didn’t/couldn’t/didn’t dare fold them as tight, however, and the resistors at R103 and R104 did not leave enough room for the plastic case post and I had to move them. I also soldered them laying over instead of standing up as that is both easier and less likely to tear the surface-mount pads. Thus, I then bent the rest into G shapes instead as seen in the photos. Also, beware to leave room for the plastic post near R100 as well.

When removing the original resistors, be extra careful to not tear off the pads they are soldered to. I had one pad come off with no more force than I used with all the resistors. If it does happen, the workaround is to solder that lead to the appropriate resistor next to it, when possible (remember, they are wired in series and so they alternate sharing top and bottom connecting traces. For example, here is a 022 mod with the last resistor soldered differently to compensate for the torn pad next to it:

![PXL_20250807_224945273](https://github.com/user-attachments/assets/28fc6d76-51b8-416d-897d-fa764ec98f12)

Speaking of tearing off pads, I’m not convinced these bulkier resistors will not tear them off over time—with controller drops and whatnot. As such, I’m thinking it would be wise to glue them down as well with hot glue or the like. At least along the upper ridge of leads. I have not done so yet—due to constant-ish fiddling—but I expect I will after the first break. That or foam or tape or something secure and non-conductive.


## PC cable

The front of the N-Digital powerbase has a port labeled “OUT” used for RS-232 serial communications. It is a female Mini-DIN-6 connector (the same connector as PS/2 mouse and keyboard ports on a PC).

### What is known about OUT

<img width="120" alt="PS/2 connector diagram" src="https://github.com/user-attachments/assets/ef819adb-998c-43d3-b85e-ab2942530358" />

| Pin | Signal |
| --- | --- |
| 1 | TX |
| 2 | 12V Out |
| 3 | Multilane Ident Signal (unconfirmed) |
| 4 | not connected |
| 5 | GND |
| 6 | RX (unconfirmed, may have another purpose) |

RS-232 configuration settings are 1200 baud, 7-bit ASCII, no parity, 1 start bit, 1 stop bit.

“I have one very strange mystery. I have traced the RX & TX to the Atmel mega16 chip. They as expected connect to pins 9 & 10. However they are the wrong way round. TX data is coming from pin 9 which should be RX. I have checked it several times.”

Source: RichG at https://www.slotforum.com/threads/data-port-out.20899/

### Making an N-Digital-to-PC DB-9 cable

Given that the RX pin has no proven use, and that the 12V and ML pins are not relevant to RS-232, only TX and GND need to be connected (and, usually, housing is connected to housing).

RS-232 pinout:

| Pin | Signal |
| --- | --- |
| 1 | DCD |
| 2 | RX |
| 3 | TX |
| 4 | DTR |
| 5 | GND |
| 6 | DSR |
| 7 | RTS |
| 8 | CTS |
| 9 | RI |

Thus, the DB-9 wiring diagram is:

<img width="98" height="104" alt="image" src="https://github.com/user-attachments/assets/52494ff8-269a-4f25-832d-2ed68dc12271" />
<img width="96" height="96" alt="image" src="https://github.com/user-attachments/assets/0dd4e185-de0d-4fa2-9dce-6f7618109e9b" />

| DIN |     | DB-9 | DB-25 |
| --- | --- | ---- | ----- |
| 1 | ---- | 2 | 3 |
| 5 | ---- | 5 | 7 |
| 6 | ---- | 3 (optional) | 2 (optional) |

Most build custom cables made with new project connectors. I, however, went ultra cheap and harvested some old hardware for the job: and old PS/2 mouse cable and an old RS-232 cable. (Although, it is tempting to also put some old RJ-11 gender changers into the mix so I can use lightweight phone line for the primary length of cable... but I’m too lazy for that right now.)

Could likely use a PS/2 extension cable and hook up RX as well for testing... but cannot sacrifice the one I have (hello AliExpress.com).

Keyboard PS/2 pinout:

| Pin | Signal |
| --- | --- |
| 1 | Data |
| 2 |  |
| 3 | GND |
| 4 | +5V |
| 5 | Clock |
| 6 |  |

Mouse PS/2 pinouts (test your cable first to see which it is):

| Pin | typical | alt and/or splitter | MS serial mouse | HP/Logitech M-S34 |
| --- | --- | --- | --- | --- |
| 1 | Data |  |  | black |
| 2 |  | Data | RX |  |
| 3 | GND | GND | GND | red |
| 4 | +5V | +5V | +5V | orange |
| 5 | Clock |  |  | yellow |
| 6 |  | Clock | TX |  |
| casing |  |  |  | thick black |

### Buying an N-Digital-to-PC USB cable

A forum user by the name of RichG used to sell these. It is not known if he still does (he does not\*). SlotCar-Union.com also used to sell them, but no longer stock it.

http://www.pclapcounter.be/ninco_digital_1_08.html

\* RichG’s signature on SlotForum currently states (Aug2025):  
“Thanks to everyone who has bought cables over the Years. Have now run out of parts and since release of the ARC Powerbase demand has dried up. So that's all folks. Rich”

### Building an N-Digital-to-PC USB cable

RichG left a hint here as to how he programmed the chip inside the USB converter. That is, reversing the polarity of the RX signal (which is likely related, I’m guessing, to what he said earlier about the mixed-up RX and TX pins on the ATmega16 chip in the powerbase):  
https://www.slotforum.com/threads/ninco-digital-w-carrera-pc-unit-cable.69933/post-790806


## Hardware hacks

### Dolmen Interface

Oldest known attempt to interface with Pc Lap Counter. Not much is known about it now.

https://www.slotforum.com/threads/downloaded-pc-lap-counter-4-54.38858/

Dead link: http://pclapcounter.winnerbb.net/ninco-digital-f23/ninco-digital-dolmen-interface-pclc-story-t315.htm

### BS Mod v1

[BS Mod V1 - Slotdigital (old link)](http://www.slotdigital.com/forums/index.php?showtopic=13236)  
[BS Mod V1 - Slotdigital (new link)](https://slotdigital.com/viewtopic.php?f=45&t=5866)

Found the original PDF(s) (I believe) here: https://www.caja-pdf.es/2015/04/09/modnd-tutorial-v1-by-djlutz/

### BS Interface v1.1

[Desarrollo de PCLC para ND - Slotdigital (old link)](http://www.slotdigital.com/forums/index.php?showtopic=14183)  
[Desarrollo de PCLC para ND - Slotdigital (new link)](https://slotdigital.com/viewtopic.php?f=45&t=5845)  
[Interface + Software para ND. - Slotdigital (old link)](http://www.slotdigital.com/forums/index.php?showtopic=14184)  
[Interface + Software para ND. - Slotdigital (new link)](https://slotdigital.com/viewtopic.php?f=45&t=5844)  
[Ninco Digital + PCLC | SlotForum](https://www.slotforum.com/threads/ninco-digital-pclc.39563)

“In this new version, the existing one is not modified, but the second TTL-RS232 converter of the Max233 is used. With the new Output, we will be able to read a second Multilane Sensor and discriminate it through another COM port.”

Thus, v1.1 adds a third COM port for pit in/out data (using the multi-lane-sensor hack as shown below):

<img width="700" alt="BS Interface v1.1 circuit diagram" src="https://github.com/user-attachments/assets/6dfba033-3431-446f-abc9-c253049f31af" />

Pc Lap Counter announced (depressingly... for us 105 owners) the end of its support for BS Mod v1 and BS Interface v1.1 in July 2012:  
https://pclapcounter.forumotion.com/t1054-end-of-the-bs-mod-v1

Perhaps the old versions can still be found and used.

### Multilane Sensor (40206) mod

This mods a multilane (ML) sensor track piece for use with race management software (PCLC or UR) for various purposes (for lap timing/counting and even pit in/out). This leaves the powerbase operational only for sending throttle signals and lane-change signals (and possibly for N-Digital fuel management).

For example, for powerbase fuel management, we set it to PS mode with 5 stops over 20 minutes. We then set UR to a 10-minute race. This forces cars to do 1 or 2 pit stops on our 60-80ft tracks. You can use similar dual-mode (PB/PC) ideas like this to get other haptic feedback features during other types of racing.

Note that the earlier mods to this track piece also included slicing it down the middle to fit into a pit lane (to avoid using two of these pieces there). This mod makes no mention of that and proper pit use with this mod is TBD (see Known Software below). Regardless, I assume the same still applies, and also assume extra lengths of wire and creative problem solving will be needed to make it happen

#### Cons

NOTE: There is a minimum gap of 400ms between cars per COM port. Thus, for example, if two cars hit one of the two sensors on an ML track piece within 400ms of each other, the later car’s time will be pushed back to ~400ms behind the first. Thus, also giving a possibly of cheating the fastest-lap time on their next lap. (This was likely the case with the stock powerbase console as well.) https://www.slotcarillustrated.com/forum/technical/ultimate-racer-3-0-support/34255-ninco-digital-and-ur3#post34255

I noticed occasional bad data with this setup for some players in some races. Typically, one player’s laps would start going to an imaginary player (or two) mid-race, but not every lap, just here and there. Thus, I spent several hours testing the ML sensor trying to get it to glitch. This is what I found:

1.  When crossing the sensor normally, I never witnessed bad data—even after making it glitch by other behavior. This does not mean it cannot glitch this way—only that I have not witnessed it. I fully expect that during a race with several cars running hot, and lots of noise on the rails, that it could still glitch this way. Also, the lane# is always correct, car# glitching or not.
    
2.  Coming to a stop on the sensor’s dead strips is bad. It has also been observed on video that braking across a dead strip can be just as bad on occasion (but not yet known if it is erroring on a full throttle release or what). This will mostly likely result in one of the following scenarios, depending car/controller number:
    
    1.  Car 1 will almost always send data as Car 3 (meaning Car 3 gets the lap… if it does not violate the RMS’ minimum lap-time setting).
    2.  Car 2 will almost always not send any data (meaning the lap is lost).
    3.  Real-world race data (when not using 1 and 2) shows Car 3 is fairly reliable but not as reliable as 4-8.
    4.  Cars 4-8 will almost always send the correct data (meaning their lap gets counted correctly).
    5.  The above rules go out the window, per car, once a car glitches out. See next point. Indeed, on a later test it was observed that a car that could previously glitch would not glitch because I started testing with it set to car 6. Once I set it to Car 1, it glitched immediately.
        
3.  Placing a car on the sensor’s dead strips is VERY bad. This can (but not always) cause a car’s chip (and/or the sensor’s chip) to go into a glitch mode of sending less-predictable data with each stop on the sensor. It will send glitch data at the moment you place it on the sensor, at any later stop on the sensor, and (rarely) when picking it up off the sensor (or pushing it beyond the sensor). Thus, the same data packet is sometimes sent twice in a row depending on the scenario. This “less-predictable data” is (a) _always_ valid car data but not likely for your car, (b) it is _usually_ for another odd-numbered car if yours is odd, or even if yours is even, and (c) can _sometimes_ switch from odd to even and vice versa. Some numbers appear to be more likely than others once this glitch happens (such as car# + 2)… but that is not mapped out well as it is random enough to be deemed not worth the time to try to make sense of it.

    *   Furthermore, it has been later observed that there appears to be some correlation between any poor slotting (such as trying several times to slot), anywhere (on sensors or not), and bad data. This could not be reproduced outside racing conditions and is, thus, still unproven.
    
4.  The Audi TT was entirely immune to glitching (as car 4; somewhat immune as car 1 or 2) unless I assigned another car to the same controller (car 4) and made it glitch first. This is the Scalextric C2506 Audi TT, N-Digital mk4? chip (smaller red plastic case), no lights, ferrite man removed, original motor (no markings). A Ninco Subaru Impreza NC-5 (mk2 chip) also proved nearly immune when it is car 4, as well as when it is car 6, thus, probably not the TT's motor but peculiarities of the chip and/or controller slot.  Yet, when testing some Team Slot cars/motors on 4, with and without ferrite or capacitor quieting, they were just as ready to glitch there as other cars elsewhere (and no better than on 6 or 7, for certain).
    
5.  In addition to the above, a separate-but-similar issue has also been observed during racing. If two cars hit the sensor dead strips at about the same time, in separate lanes (of course), the data packet for one of the cars may be sent twice (~400ms later). Thus far, it has been observed that it is the lane-2 car (left-hand lane) that gets sent twice—not mattering if it is the lead car or not (pushing the other car ~800ms back in total if it was not the lead car). This double-data glitch is especially annoying because it makes the leaderboard unreliable, usually much more often than the other glitches do (unless, of course, you set a minimum lap time of 450ms or higher—see points below as to why or why not do that).

6.  And the glitches don’t end there. There are many other ghosts in the shell. For example, one of our cars, during a race, decided it had no top speed right from the start of the race, and wouldn’t register in the pit for refueling (but did count laps), and (the worst part) would sometimes find the top speed when you let go of the trigger and go flying off the track. Rebooting fixed it. Twilight Zone weird.

7.  Rebooting the track/powerbase resets all things back to normal (points 1 and 2 above)… hinting that it is the sensor’s chip and not the car’s chip that glitches out… except that not all cars glitch out once one glitches out (I’m sure of this)… curious… very curious… should test this one point more sometime.

**Thus:**

*   Never place a car onto a dead strip… any dead strip!.. ever!

*   Improve your reslotting technique to be simple and smooth: one and done.
    
*   Do not use cars/controllers 1 and 2.
    
*   Always reboot between/before important races/heats/whatever.
    
*   Add the Control Tower to the track as a secondary information source in case of ML sensor glitching (and/or always check the powerbase results against your RMS). Beware, however, that the powerbase glitches in the same way as the ML sensor.
    
*   Use the sensor before the powerbase (or wherever it is least likely to be stopped on). Similarly, do not create a possible jump over the sensor.
    
*   Do not set a minimum lap time in your RMS. Instead, expect to always manually reconcile cheater laps (since they will likely belong to another car). Note that UR won’t allow you to set less than 10ms here. On the other hand, the ML sensor won’t send any faster than every 400ms, so 10ms is more than fine.
    
*   Finally, if you really want your best chance at manually fixing data when it goes bad (or need/want to set a minimum lap time for other reasons—such as being fair with fuel management when things glitch), run a serial logger on your computer (such as the free version of SerialMon) to record and timestamp all sensor data as it comes in. Set it to monitor in software mode and point it to your RMS. Keep in mind that even this logging may not allow full data reconstruction if laps for various players cannot be fully determined. Also, the data will be easier to read if you convert TTL to RS232 bytes (explained below). … Or, better yet, record the finish line on video. This will surely allow full reconstruction. Then, if you so choose, you can filter out those annoying (and leaderboard-corrupting) double-data glitches by setting the minimum lap time to 450ms.
    
*   Also, if using an ML sensor for pit in/out, don’t use the ML’s own track piece with the long dead strips, but replace the original pit electronics with the ML electronics so as to use the original pit short dead strip. Find/make a similar solution for pit exit (I plan to use a second pit late piece from a second pit lane kit—well, that or cut my own short dead strip into the ML pieces or some other piece).

Alternatively, convert to Scorpius or oXigen as soon as you can afford it. Or, for less, the creative might be able to hardware adapt a Scalextric ARC (or whatever) unit onto their Ninco track and re-chip everything (including the LCs somehow) (someone mentioned this in theory but I don’t know that it’s ever been done—I would take a hard look at those LCs first). My vote is Scorpius—mainly due to a belief I’ll have a much easier time adding Scorpius’s IR sensors (much like Carrera) to the cars (and track) versus oXigen’s Hall sensors—but there are other reasons such as then minimizing dead spots on LCs, smaller chips for F1 cars, cheaper and easier advanced controllers (but more expensive car chips???), and other advancements. Yeah, okay, oXigen has better market presence (and is open-source) and the slot.it people are reportedly much nicer than the Scorpius owner… but ¯\\\_(ツ)\_/¯. Scorpius is a better product and, well, people are people. The Scorpius owner appears to be nice enough when looking at the Scorpius Facebook page. Of the few who seem to know both systems well, that I’ve read comments from, the majority appear to lean toward Scorpius. A hint from the maker, Rick Field, on how to migrate Ninco to Scorpius: https://www.slotforum.com/threads/ninco-dogital-oxigen-ou-scorpius.194625/#post-2317867. Update: I was told by Rick that the latest Scorpius firmware no longer supports N-Digital protocols -- thus making the Scorpius upgrade path from N-Digital that much harder and may push a few back towards oXigen instead.

**Sidebar:** It has previously been observed that stopping on the pit-lane sensor often causes all other cars to lose power for a few seconds… and/or lead to refuel fails (even while triggering the FUEL indicator on the powerbase—leading to suspicions about refueling other cars). Given what has been observed here about the ML sensor, it would not be surprising to see similar glitching from all sensors (ML, pit, and powerbase \[not sure why LCs would care\]) if they were studied in the same way. In fact, I expect it now (even with LC sensors). Indeed, I tested observation 2 above with the powerbase (v105 but doubt it matters) and it held true; thus, I would expect observation 3 to hold true as well but that one is much harder to test with just the powerbase and tower to see the results with.

**Point of research regarding the TT’s resistance to glitching:** Scalextric uses ferrite men (clips high frequencies and capacitates micro noise), Ninco does not\* (both, digital and not). Why? And, yet, the TT in this test had the ferrite man removed. Furthermore, to take a note from Scorpius’ playbook (which insists on 2 ferrite men per car, before and after chip), placing a ferrite man between braids and chip has not been tested… and needs to be tested. (I did test another car with a ferrite man between chip and motor \[the Scalextric Maserati\] during my first round of testing and it glitched as easy as the other cars. I MAY BE MISTAKEN AND NEED TO CHECK THE MC12 GUTS FOR A FERRITE.)

Update: I jumpered a ferrite man (the one from the TT) into a Ninco Impreza (mk2? chip) and retested it. The results were surprising… and not. Driving across the sensor under power worked fine. Pushing it across, however, sent no data—and, thus, this is **not** a solution if you can’t coast across the sensor and register a lap. Dropping on the sensor similarly produced no data. Pushing to a stop on the sensor, however, weirdly seemed to produce more repeatable data… albeit, bad data; that is, it always registered as Car 2 instead of Car 1 (whereas before it would most commonly glitch to Car 3 and sometime to Car 2 and other cars). Since Car 2 often does not send data, that _may_ be the reason for pushing across sending no data. I did not test other car numbers to test that theory. I’d had enough of the glitches—and enough to know no solution lies here. I suppose there is still a possibility that ferrite men will make Cars 4-8 more reliable if not running Cars 1-3… but I don’t care to test it.

\* To be precise, I’ve only seen a resistor on one side of the motor on earlier Ninco cars (N-Digital era, including N-Digital cars), but have also seen capacitors (no resistor) on later (post-N-Digital) cars. No ferrites.

https://www.slotforum.com/threads/the-making-of-a-ferrite-man.69733/

#### Build it

https://www.slotforum.com/threads/ultimate-racer-and-nincod.48196/post-527933  
https://www.slotcarillustrated.com/forum/technical/ultimate-racer-3-0-support/34255-ninco-digital-and-ur3?p=646172#post646172  
http://www.uracerweb.org/english/help/set-up/hardware/configure-circuit/ninco-ml.html  
https://pclapcounter.forumotion.com/t1154-ninco-digital-connect-multi-lane-sensor-to-the-pc

Bill of materials (BoM):

1.  Ninco N-Digital ML (Multilane Sensor NI40206)
2.  DB-9 female connector

First remove the plastic cover of the ML sensor, then you will find the PCB card:

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/74b908a8-1938-4af8-a012-0b19eff17fd1" />

Original setup:

*   Only the blue wire is connected to the circuit board (TX out), the yellow wire is not connected!
*   On the other side of the cable there is a mono phone jacket, the blue wire is connected to the outside connection, the yellow to the centre connection.

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/b1bbf5d4-7a03-4776-a2ad-b90a47de5e71" />

Modifications:

*   On the board: Solder the yellow wire to the GND (hole next to the TX out)
*   Connector side of the cable: Remove the jacked and solder the bleu wire to pin 2 of the DB-9 connector and solder the yellow wire to pin 5

Put the board back and put back the plastic cover.

Done!.. but not really... if you are unlucky enough to need one of these (many RS232 ports do not):

#### TTL-RS232 converter

The signal coming out of the ML sensor is TTL (Transistor- Transistor Logic) level. Not all PC COM ports accept TTL. In case TTL is not supported it is needed to convert the TTL to RS-323 standard. Best way to do this is by using a Max233 (same function as Max232 but no need for external capacitors, other pinout!!)

Here is a scheme to build your own TTL to RS232 converter. Each chip has got two TTL-to-RS-232 converters. This means that you can connect two ML sensors to this board.

Scheme:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/36539706-bdfd-4e0b-9a16-fd8442e81a91" />

BoM:

*   stripboard, wires
*   MAX233: Maxim MAX233A or equal (attention to pinout)
*   7805: Positive Voltage Regulator 5V
*   C1: Capacitor 220µF
*   C2: Capacitor 1.0 µF
*   DB1/DB2: DB9 male connector(s)
*   DB3/DB4: DB9 female connector(s)

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f5cdecd4-eef3-4c63-b838-1519eeb260d0" />

Alternatively, build one of these:\*

[electronics-diy.com](http://electronics-diy.com/electronic_schematic.php?id=780)  
[zero-soft.com](http://www.zero-soft.com/HW/RS232/)

or buy one of these:\*

[compsys1](http://www.compsys1.com/workbench/On_top_of_the_Bench/Max233_Adapter/max233_adapter.html)  
[tildesign.nl](http://www.tildesign.nl/rs232_ttl_omzetter-10107101P2N)

or something like one of these “TTL RS232” converters from AliExpress:\*

<img width="220" height="220" alt="image" src="https://github.com/user-attachments/assets/f63e3124-7123-48f5-9b24-fad77124156a" />
<img width="220" height="220" alt="image" src="https://github.com/user-attachments/assets/c88d4da4-3da4-4e18-8066-48fe2b5817f0" />

\* **Note:** Nobody has tested these with N-Digital that we know of, so use at your own risk (which applies to everything here, of course)!  
UPDATE: I tried one of these and, while it worked, it passed the same TTL 01.37.39 data packet instead of 50.11.0D. In other words, on my laptop, it worked no different than without it (no TTL converter). Does it need separate power like the hack above?

#### Boards that don’t need the converter

Weirdly, no one on the forums (that I saw) provided any feedback as to who actually needed a TTL-to-RS-232 converter. So, okay, I’ll start it. Here’s my very short list of boards and/or cards that do and don’t need it:

Needs a TTL converter:

Does not need a TTL converter:

*   Dell Inspiron 8000 built-in COM1

Note that even if you do not need a converter, the data will likely look different without it (see Data Formats below). TTL uses 0V for the 0 bit and 3.3-5V for the 1 bit. RS-232 uses -12V for the 0 bit and +12V for the 1 bit. Furthermore, TTL logic is inverted (use the “NOT” operand to get RS232 value) and, from what I’ve seen, bit-shifted to the right by some unknown logic (losing any trailing 0111 bits) by the time it reaches the COM port.

#### TTL-to-USB cable

**WARNING: UNTESTED:** The SBC market (single-board computers) has opened up some other affordable options for working with TTL. Such as this $10 cable:

“USB to TTL Serial Cable - Debug / Console Cable for Raspberry Pi” https://www.adafruit.com/product/954

<img width="220" alt="image" src="https://github.com/user-attachments/assets/fad428a1-9d23-4b69-869d-bc461845f18a" />

Cheaper versions can be found on AliExpress, etc.:

<img width="220" height="220" alt="image" src="https://github.com/user-attachments/assets/7160234b-344c-4dfb-ad55-7d9743077395" />


## Data formats

### Powerbase data

The early powerbases (like the 105, I believe) sent 8 or so different data packets. The primary lap data looks like this (in ASCII):

*   L0001,1F,0F,0F,0F,0F,0F,0F,0F,<CR><NUL>

That being just a lap counter and which car is in which position. Fuel data is also broadcast in 10-second intervals with a similar string of data.

The 108 adds an additional line of data with each lap crossing:

*   D001,0001,000,000 (car#,laps,timestamp,fastest lap time) \[plus a <CR><NUL> I presume\]

How they fit time data in just 3 bytes I have not seen. Perhaps the info I found is sloppy and it is really more bytes.

https://www.slotforum.com/threads/data-port-out.20899/post-225895  
https://www.slotforum.com/threads/technical-info-about-n-digital-1-08-and-1-07-consoles.50235/post-551632

### Multilane Sensor data

Note that even though ML packets are small, it still can’t send data packets any faster than once every ~400ms! Thus, the timing of the second car in a close race will get pushed back up to 400ms. (Meaning, also, that its next lap may be recorded as up to 400ms faster than it really was.)

The multilane sensor sends 3 bytes every time a car crosses one of its strips. An early report showed the data as (in hex):

*   50 11 0D (“P”, lane#|car#, <CR>)
*   https://www.slotforum.com/threads/digital-sensor-track.25621/  
    https://www.slotcarillustrated.com/forum/technical/ultimate-racer-3-0-support/34255-ninco-digital-and-ur3#post34255

But this is what I’m getting (and Ultimate Racer understands this somehow) possibly due to using unconverted TTL:

*   01 xx 39 (<SOH>, xx, “9”) xx = one of:
    *   37 2F, 1B 17, 36 2E, 0D 0B, 35 2D, 1A 16, 34 2C, 06 05
    *   00110111 00101111 00011011 00010111 00110110 00101110 00001101 00001011 00110101 00101101 00011010 00010110 00110100 00101100 00000110 00000101

| Hex | Binary | Lane | Car |
| --- | --- | --- | --- |
| 37 | 00110111 | 1 | 1 |
| 2F | 00101111 | 2 | 1 |
| 1B | 00011011 | 1 | 2 |
| 17 | 00010111 | 2 | 2 |
| 36 | 00110110 | 1 | 3 |
| 2E | 00101110 | 2 | 3 |
| 0D | 00001101 | 1 | 4 |
| 0B | 00001011 | 2 | 4 |
| 35 | 00110101 | 1 | 5 |
| 2D | 00101101 | 2 | 5 |
| 1A | 00011010 | 1 | 6 |
| 16 | 00010110 | 2 | 6 |
| 34 | 00110100 | 1 | 7 |
| 2C | 00101100 | 2 | 7 |
| 06 | 00000110 | 1 | 8 |
| 05 | 00000101 | 2 | 8 |

Ugh. So, okay, there is certainly a pattern there—especially among the odd-numbered cars—but it’s not a pattern that can be described in only 2 or 3 lines of logic. Would be better off just memorizing (hardcoding) each value.

So, um, shift and invert 7 bits:  
\[0\]011 0111 <- \[0\]110 111{0} ! \[0\]001 0001 = 0x11  
\[0\]010 1111 <- \[0\]101 111{0} ! \[0\]010 0001 = 0x21  
\[0\]001 1011 <<- \[0\]110 11{01} ! \[0\]001 0010 = 0x12  
\[0\]000 1101 <<<- \[0\]110 1{011} ! \[0\]001 0100 = 0x14  
\[0\]001 1010 <<- \[0\]110 10{01} ! \[0\]001 0110 = 0x16  
\[0\]000 0110 <<<<- \[0\]110 {0111} ! \[0\]001 1000 = 0x18  
… but why shift in 0111… instead of all zeros???

### Plan B

An easy ideal for both 105 and 108 powerbases—requiring only wiring and no ICs or chips—would be to use two COM ports: one for fuel data from the powerbase, and one for S/F crossings from a modded ML Sensor. I don’t know if any software supports this arrangement... so I might have to mod UR to do it. Then, if desired, mod another ML Sensor for pit in/out on a third COM port (or the second COM port if using the RMS instead of the powerbase to determine fuel).


## Aftermarket hardware

### Francesco “frankiegoes” in Italy

In 2023, Francesco started making his own N-Digital chips as a hobby and selling them for a reasonable price. He can be found on the usual boards and ebay, etc. We’ve used many of his chips and they work as good as any other.

> Hint: For whatever reason (perhaps worried about the extra-but-miniscule 0.08% [voltage drop](https://www.rapidtables.com/calc/wire/voltage-drop-calculator.html) @1amp/15cm) Francesco uses 22awg wire on the power leads, and 24awg on the lights. I find 22awg to be too stiff for 1:32 cars (especially with low-end, coarse-stranded, silicone-coated wire like this—identical to a bundle of cheap stuff I got through AliExpress). Thus, I desolder the guide and light wires and use the 24awg light wires for the guides instead (if not using something even better). Then I use ordinary 30awg wire for the lights. (Hint hint: Even Scorpius uses 24awg for the power leads—and it is rated for 3 amps versus N-Digital’s 0.5 amps \[1.5 amps burst\].)

In 2025, Francesco also came out with his own start/finish line and pit lane with in/out sensors, both connected via USB instead of RS-232, but otherwise looking much like the Multilane Sensor hacks mentioned above (including using an ML piece for pit lane in/out as mentioned above). So, while I can see this eliminating the 400ms timing issue of the original system—assuming he put a faster clock in it—I fail to see it fixing any of the massively-frustrating glitchy data issues that are killing the N-Digital system overall for me. Regardless, it’s nice to see someone trying to keep this alive, and I wish him well.

I believe Francesco has his own RMS as well, but I have yet to look into it.


## Known software

List of software known to support N-Digital:

### Race management systems (RMS)

#### Pc Lap Counter (PCLC)

50 euros.

Requires N-Digital powerbase 108. (Both of mine are 105.) Previous versions only send car positions during a race (and maybe the other data as you scroll through at the end of the race).

Supports the ML Sensor mod to add pit lane in/out to the feature list.

Correction: It says it requires version 108 but the ML Sensor mod should allow its related features to work regardless of powerbase version. Thus, try before you buy if you don’t have a 108.

http://www.pclapcounter.be/

#### Ultimate Racer (UR)

15-20 euros. Illegal **leachware**. Licenses are no joke... but this developer, apparently, thinks they are. You can’t apply an open-source license like this, use it to leach off of others to make your app better and more popular, and then yank the license when it no longer serves your purpose! Thus, I have great hesitations in supporting this otherwise-fine software until this is rectified.

Currently at v3.0.31r1 with a v4 beta released. UR was free as of v1.0. It was then declared open source from v2.0 through v3.0.29r4 (and under [GPL v2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) as of v3.0.25). Then the dev broke the GPL 2 license as of v3.0.30b1 by removing and withholding the source code. Not only wrong and illegal, but totally “Not cool!” to leach off the generosity of others contributing what they thought was open-source labor, both direct and indirect (such as testing and bug reports), then renege on all that by going commercial with it. The dev appears to have tried hard to scrub the older free versions from the net. For example, the old version stored at uptodown.com is now broken—the installer is truncated to 1MB. (https://sourceforge.net/projects/ur30 is also gone, assuming that dead URL was the right one.) According to GPL, as I understand it, it is okay to sell the _compiled_ app (to the annoyance of many), but not okay to yank the source code—current and future versions—once GPL’d. As of October 2025 (or earlier in 2025) the UR website appears to be dead. Many of the old compiles, fortunately, are archived here (but still no source code available anywhere):

https://web.archive.org/web/*/http://www.uracerweb.org/ur30/%2A (missing 3.0.29r4 [listed but not there]... but I later found 3.0.29b4 \[which appears to be the same as r4\] unlinked on the live site, so I added it to archive.org)  
https://web.archive.org/web/*/http://www.uracerweb.org/URProject/%2A  
https://web.archive.org/web/*/http://www.uracer.org/%2A  
https://ultimate-racer.en.uptodown.com/windows/versions (has 3.0.29r4... NOT! -- installer truncated to 1MB which fails on phidget21.dll \[I’ve seen that error in a post by someone else who got suckered by this\])  
http://www.slot-xtreme.de/download/UR3029r4.zip (not found there or archive.org)  
http://www.uracerweb.org/ur30/UR30.htm  
http://www.uracerweb.org/ur30/History.htm

Supports the ML Sensor mod to add discrete lap timing and pit lane in/out to the feature list. Lap timing was added in v3.0.29a5. Pit lane in/out was added in v3.0.29r2 (but I can’t find it... unless it requires a split sensor). Appears to require 1 modded ML Sensor piece for every 2 lanes. Unclear if pit lane in/out can be done with one additional modded ML Sensor split in two, or needs two. (Theoretically, one split in two could work because it sends the lane number with the car number, but don’t know if the software has been written to distinguish that.) The forum and pages that announce ML mod support have been maddeningly unclear about what exactly is needed and where—and continuously ignore those who ask.

Update: UR supports pit lane in/out by triggering the same signal for both in and out (weirdly). Thus, it must be that only a split ML track piece is supported for this (as that is the only way to get two ML signals over one COM port). It appears that UR ignores lane number here as well, so it shouldn’t matter which is in and which is out.

Fuel. UR does not explain how its fuel management works, only how to enable it and how to set specs per car. Testing (via refuel keyboard key \[A,B,C…\]) shows it works as follows. When a car is low on fuel, the OutOfFuel item starts to flash. When a car is out of fuel, that same item is shown and stays on. There is also a FuelLevel item that is a progress bar (rectangle object with colors you \[stupidly\] cannot control: border is 1px black and fill is LaneColor turning white as it empties right-to-left). If you run out of fuel it stops counting laps until you refuel (it can also be set to cut power if you have such a setup) (there is no option to stop counting regardless of refuel). There are audio events for pit in/out. There are per-car audio events for fuel low, refueling, and tank full (might use a speech synth to record these). No system audio events for car 1-8 fuel low, etc., in case you don’t want to record per car. Fuel consumption is adjusted according to lap times (faster=more fuel) but there are no settings for this and it is an annoying black box. Testing shows a fast lap can be many times higher than a very slow lap, and likely linear (i.e. 4x faster = 4x the fuel). It should instead have min/max per lap that it moves between (or min/avg with the max unlimited). Otherwise, wrecking, for example, gives you a big fuel boost (and it does). Curiously, it bases its calculations on the car’s calculated average speed rather than one you set… umm… okay… I guess… not! Track length is a factor, as it is part of calculating speed from a lap time, but I would make it a discrete factor (and likely make it optional).

N-Digital powerbase comms. UR supported some version of the powerbase in beta version 3.0.29b2???? only. I tried it with a 105 powerbase and got nothing. Don’t know why the effort was then dropped. A seller on eBay claimed he used UR with N-Digital without the ML mod—just the Mini-DIN-to-USB cable—but he didn’t give any hints as to how.

Says it supports Windows XP (XP matters because COM and LPT ports are not found on newer machines) through v3.0.31b1 but...

*   v3.0.30r5??? was the last installer that works on XP SP3 32-bit (but the app doesn’t)
*   v3.0.29r3??? (or r4 if you can find it) is the last version of the app that actually runs on XP SP3 32-bit.

http://www.uracerweb.org/english/features/race-manager/index.html

#### Honorable mention (NO N-DIGITAL SUPPORT): Race Coordinator / Race Coordinator Digital

Donationware.

This is another popular option but digital variant does not yet support N-Digital (or ever???). It currently supports 1-3 brands, depending what you read, and where, on it’s web site (Scalextric Sport Digital \[SSD\] with pit, Scorpius Wireless, and Carrera Digital). I’m guessing the developer would be happy to add N-Digital if someone else was willing to do the work (but that’s not likely given how dated it is now—even given my skills and Ninco investment).

https://www.racecoordinator.net/

https://www.racecoordinator.net/rcd.html

### Dashboards

#### DataRace2 for Ninco N-Digital

Basic free tool that’s good for testing 104 and 105 (to 107?) powerbases as is. Includes a debug window to see raw incoming data. Shows the little data it can during the race and then fills out the rest as you scroll through the results on the console (powerbase) at the end of the race. GUI sized for 1024x768 resolution.

https://sourceforge.net/projects/datarace2fornin/

Visual Basic source code found in the trunk folder on SourceForge.

Forum: https://www.slotforum.com/threads/datarace2-software.27457/

Original thread: https://www.slotforum.com/threads/data-race-ninco-computer-software.26187/

### Track layout editors

#### Tracker 2000

Abandonware (since around 2006) but has findable registration keys on the net.  
https://www.slotcarillustrated.com/forum/tracks-layouts/track-layouts-scenery/12548-tracker-2000#post12548

It is a fine track editor (even if the drawing commands for non-track basic geometric objects are frustratingly primitive).

https://web.archive.org/web/20230328152604/https://www.slottrackpro.com/tracker-2000-slot-car-track-design/

Add-ons for later track (like N-Digital) is being collected here:

- https://github.com/juanitogan/tracker-2000-track-definitions

#### Ultimate Racer (UR)

The old versions of this RMS also serve as a free track editor (including N-Digital pieces as of v3.0.28r2, I think).

Add-ons for later track:

- Policar: https://github.com/daniloercoli/policar-track-ur3
