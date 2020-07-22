Top Level Public Wiki: [[feralcoder shared|Home]]<br>
[[Infrastructure as a Service]]<br>


### Where Used
[[IAAS: Openstack Undercloud Servers]]<br>
[[IAAS: Openstack Overcloud Servers]]

### I Avoided Servers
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