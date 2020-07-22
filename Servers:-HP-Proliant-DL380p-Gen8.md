### PUBLIC LINKS
Top Level Public Wiki: [[feralcoder shared|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>

### PRIVATE LINKS
[[Top Level Private Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[Private Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>

### WHERE USED
[[OpenStack On OpenStack]]<br>
[[IAAS: Openstack Overcloud Servers]]<br>
[[IAAS: Openstack UnderCloud Servers]]




### Where Used
[[IAAS: Openstack Undercloud Servers]]<br>
[[IAAS: Openstack Overcloud Servers]]

### I Avoided Servers At Home
Because they're loud AF.

### But
Here we are.

### The Goods
Based on [[Ivy Bridge|Servers: Ivy Bridge]].

This server (the DL380p g8) has:
- 2 LGA-2011 sockets supporting any E5-26XXv2 CPU
- 24 DDR3 slots supporting up to 3TB LRDIMMs
- 2 PCI risers each supporting (2x1? + 1x8?) PCI-E
- 4 GB eth ports
- ILO 4
The 128GB LRDIMMs are 10X the price of 64GB, so my max is 1.5TB @ ~$1K.

### Resources
Software Downloads:<br>
https://support.hpe.com/hpesc/public/km/product/5194969/Product?cc=us&lang=en#t=DriversandSoftware&sort=relevancy&layout=table&numberOfResults=25

### Noise
Yes they're loud.  But they're also quiet.  When I run lowest-CPU power and no drives, these are quiet enough for a closet in a home office.  This configuration is consistent with my reach goal to standardize external SAS connectivity - I'm ready for this now with perc h310 SAS controllers flashed into HBA mode.

#### DIY Mod Cooling
If I have to quiet these down more, I can run them open-case with my modified narrow-ILM CPU coolers.  The server racks they live in will have forced air in the front and sealed air tunnels around the servers.  I should be able to remove the stock hot-swap fans which can make so much noise.  Add a fiberglass air shroud for fun and learning.


### DOCS
Maintenance and Service Guide:<br>
http://h20628.www2.hp.com/km-ext/kmcsdirect/emr_na-c03254241-11.pdf

### ILO ADVANCED
Get a trial license, if needed:<br>
https://www.hpe.com/us/en/resources/integrated-systems/ilo-advanced-trial.html?parentPage=/us/en/products/servers/integrated-lights-out-ilo<br>
3N7NH- RLQYR- N95JD- WPVJH- HMLYW

### Server Upgrade for E5-2XXXv2 CPUs
https://support.hpe.com/hpesc/public/docDisplay?docId=c03911173<br>
https://downloads.hpe.com/pub/softlib2/software1/cd/p355461430/v96920/hp-ivb_update-1.80-2.iso
