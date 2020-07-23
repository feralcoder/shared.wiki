## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>

#### Private
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>

## Related
[[IAAS: Openstack Overcloud Servers]]


## Server Platform
[[HP Z600|Servers: HP Z600]] - The old pro.  ECC, great case, can be quieted.<br>
~~[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]~~ - A beefy, fragile workaround.<br>
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - But for real, yo.<br>



### PERSONAL, NOT INFRA
I can afford to lose all of my other "infrastructure" systems (looking at you [[IAAS: Openstack Pool Servers]]), I cannot afford to lose this storage.

While this storage might be exposed to my IAAS services, there should be no dependency in either direction.

### FreeNAS ZFS
Based on Free BSD this is the real ZFS.

I might also build ZFS on CentOS / Ubuntu down the road.  While those would be spun from IAAS, they would then need to stand alone.

### Truly Bulletproof
I only build on ECC-RAM-based systems.

### Hardware Profile
The current iteration is on HP Z600 machines.<br>
I might also soon include the Ivy Bridge servers being spec'd for [[Openstack Pool Servers (under construction)|IAAS: Openstack Pool Servers]].

### [[External Storage Chassis (under construction)|Servers: External Storage Chassis]]
I keep my server heads light, with only a perc controller to support externally attached drives.  I could put internal drives into these servers, but by keeping heat and power to a minimum I can drive down noise on the proprietary HP fans.  Additionally, it's easier to use front fans and filters if there are no internal disks to maintain.

### Instances
loki<br>
thor<br>
thehulk