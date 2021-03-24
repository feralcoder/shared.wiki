#### Up-Links
Top Level Public Wiki: [[feralcoder shared|Home]]<br>
[[feralcoder IT|IT]]<br>

## [[LilMatrixMisfit]]
Tutorials and intros, and other data useful to a certain type...<br>
[[LilMatrixMisfit: Getting Started With Linux]]<br>
[[LilMatrixMisfit: Hardware Testing]]<br>
[[LilMatrixMisfit: Start Coding]]<br>
[[Servers: SkyLake KabyLake]]<br>

## Notes on Buying Used
Low power chips age better than hot chips.<br>
Generally: People sell low power chips because they want faster.  People sell high power chips because they become buggy.<br>
Overclockable chips are a giant liability - overclockers aren't known for being cautious with heat.<br>
NEVER buy used PC components from an eBay seller with < 99.5% reputation.<br>

## MSI Support
Download firmware, check RAM compatibility, etc...<br>
https://www.msi.com/Motherboard/support/Z170A-KRAIT-GAMING.html#support-cpu<br>
Manual: https://download.msi.com/archive/mnu_exe/E7984v2.0.zip<br>
Utilities: https://www.msi.com/Motherboard/support/Z170A-KRAIT-GAMING.html#down-driver&Win10%2064<br>

## SkyLake or KabyLake?
[[Servers: SkyLake KabyLake]]<br>
<br>
KabyLake comes with HD630 graphics over SkyLake's HD530.  If you're running a gaming rig, you'll bring your own graphics, so that difference isn't very meaningful.<br>

KabyLake does squeeze out faster cycles, at a high price premium for the top chips in each line.<br>

This motherboard does not run KabyLake by default, but Kaby is 100% supported afte a BIOS upgrade.

### Upgrade the BIOS
Details here: https://forums.tomshardware.com/threads/will-my-z170a-motherboard-support-kaby-lake-processors.3107431/<br>
Version A.B released on 2016-10-18 is required for Kaby Lake processors.<br>
Version A.F comes with numerous compatibility improvements:<br>
https://download.msi.com/bos_exe/mb/7984vAF.zip

## Memory
While the SkyLake / KabyLake family support both DDR3 / DDR4 DIMMs, this motherboard only supports DDR4.  The fastest RAM these CPU's support, by default, are:<br>
- SkyLake: DDR4-2133 1.2 V<br>
- KabyLake: DDR4-2400 1.2 V<br>

This MSI board does support faster RAM, and it sounds trivial, by the forum posts.  I'm unsure how linearly these faster speeds translate to faster operation.<br>

Current used RAM prices (2021-03-09) are way up since Covid.  Average minimum eBay prices for a 2133MHz DDR4 stick are:
- 16GB: $55 (HARD TO FIND COMPATIBLE STICKS)
- 8GB: $30
- 4GB: $20

Add up to 20% for speeds up to 2666MHz.


## Overclocking
To support CPU overclocking you need a processor ending in "K".<br>
This mobo's BIOS comes with XMP, so memory overclocking is also possible.<br>

Do not attempt either without an abundance of cooling!  You should also find your temperature sensors in Windows and keep an eye on them until you have a good sense of the heat baseline under different operating conditions.<br>
