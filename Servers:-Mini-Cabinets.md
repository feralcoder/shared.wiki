#### Up-Links
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>

### Related
[[My Private Cloud|IT: My Private Cloud]]<br>
[[Living Room Data Center|Servers: Living Room Data Center]]<br>
[[Blade Enclosure|Servers: Blade Enclosure]]<br>
[[OpenStack Servers|IT: OpenStack Servers]]<br>

# Cabinets Required
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2020-11-21_serverStack_009.jpg">
<IMG WIDTH='25%' ALIGN='LEFT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2020-11-21_serverStack_009.jpg"></A>
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2021-04-18_cabinets_009.JPG">
<IMG WIDTH='25%' ALIGN='RIGHT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2021-04-18_cabinets_009.JPG"></A>

Now that I'm committed to datacenter servers, the only way to do this is with mini cabinets.  My home environment is not chilled, so controlling airflow is crucial to keeping these servers cool.  Noise is a primary concern, so airflow is doubly important, and the sound insulation provided by cabinets is also important.
<BR CLEAR='RIGHT'>
<BR CLEAR='LEFT'>


## Air Flow
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2020-11-21_serverStack_015.jpg">
<IMG WIDTH='35%' ALIGN='RIGHT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2020-11-21_serverStack_015.jpg"></A>

My cabinet pressurizes, controls, and filters air, very quietly.  This goes a long way to quiet the servers' internal fans, and keep them clean and quiet over the long run.

The cabinets are sealed, with 12x 120mm fans on the front.  All air passage through the cabinet is sealed and directed through the servers.

<BR CLEAR='RIGHT'>


<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/fan_boards/2021-01-10_fan_boards_003.JPG">
<IMG WIDTH='49%' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/fan_boards/2021-01-10_fan_boards_003.JPG"></A>
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/fan_boards/2021-01-10_fanBoards_003.jpg">
<IMG WIDTH='49%' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/fan_boards/2021-01-10_fanBoards_003.jpg"></A>



## Noise

<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/noise_cooling/2021-04-18_cabinet_exhaust_001.JPG">
<IMG WIDTH='30%' ALIGN='LEFT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/noise_cooling/2021-04-18_cabinet_exhaust_001.JPG"></A>

<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/noise_cooling/2020-11-05_servers_006.JPG">
<IMG WIDTH='27%' ALIGN='RIGHT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/noise_cooling/2020-11-05_servers_006.JPG"></A>

The cooling efforts above will go a long way to keeping things as quiet as possible.  I've addded an inline barrel fan on the exhaust to move air as quietly as possible, and some sound-dampening foam panels help, too.

<BR CLEAR='RIGHT'>
<BR CLEAR='LEFT'>


## Power

<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/server_power/2021-01-18_powerSplitter_001.jpg">
<IMG WIDTH='25%' ALIGN='LEFT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/server_power/2021-01-18_powerSplitter_001.jpg"></A>
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/server_power/2021-01-18_powerSplitter_004.jpg">
<IMG WIDTH='25%' ALIGN='RIGHT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/server_power/2021-01-18_powerSplitter_004.jpg"></A>
All servers and network gear are on redundant power.  The primary circuit is run from my kitchen stove.  The backup circuit is the kitchen appliance circuit, which only draws if the primary fails.  I could survive a failure of either circuit, but I have a lot of headroom on the 240V stove circuit.

I've chosen the lowest power CPUs available, at 65W each.
<BR CLEAR='RIGHT'>
<BR CLEAR='LEFT'>



# Network

<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/cableArms_2020-08-08_012.jpg">
<IMG WIDTH='25%' ALIGN='LEFT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/cableArms_2020-08-08_012.jpg"></A>
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/2020-09-02_serverStack_003.jpg">
<IMG WIDTH='38%' ALIGN='RIGHT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/2020-09-02_serverStack_003.jpg"></A>

This is the hairiest part of the cabinet logistics.  Without serious cable management, there would be no way to slide servers in and out without cables getting chopped up between servers and rails.  Every network change is an ordeal.

<BR CLEAR='RIGHT'>
<BR CLEAR='LEFT'>


<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/2020-08-30_cabling2_001.jpg">
<IMG WIDTH='25%' ALIGN='LEFT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/2020-08-30_cabling2_001.jpg"></A>
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/2020-09-11_serverStack_008.jpg">
<IMG WIDTH='25%' ALIGN='RIGHT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rackCables/2020-09-11_serverStack_008.jpg"></A>
Better to overprovision ahead of time, then manage everything logically.  Which is what I did, but I'm already using all of the provisioned networks - 7 per server.
<BR CLEAR='RIGHT'>
<BR CLEAR='LEFT'>

The network gear is HPE ProCurve, also with redundant power.

# Future Work

## Jerky Drying Rack
Warmed, filtered air.  A hundred fans.  What technology wants is sometimes very clear.
