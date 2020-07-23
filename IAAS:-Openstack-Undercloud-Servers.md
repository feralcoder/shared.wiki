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
~~[[HP Elitedesk 800 G3|Servers: HP Elitedesk 800 G3]]~~ - Corruption.  I need ECC, hardware RAID.<br>
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - Like a bull that's also really good at ballet.<br>

### Temporary Server - ~~[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]~~
I'm using an abominable SuperMicro to get by.  The shortcomings don't matter in this moment:
- Reliability: short term need
- IPMI problems: undercloud doesn't need management
- Limited Network / Cards: undercloud needs are minimal
- Memory problems: I own mobo and sticks, already proven

The first solution ([[HP Elitedesk 800 G3|Servers: HP Elitedesk 800 G3]]) was insufficient - I started getting corruption, most likely due to memory, but possibly disk.  Supermicro has ECC RAM, solving the first possibility.  It's [[Ivy Bridge|Servers: Ivy Bridge]].

A Proliant server solves all problems, at the cost of noise.

### Future Correct Hardware- [[HP Proliant DL380p G8|Servers: HP Proliant DL380p Gen8]]
ECC RAM plus hardware RAID1 should settle this reliability problem.  Based on [[Ivy Bridge|Servers: Ivy Bridge]].

### Wrong 'Server' - [[HP Elitedesk 800 G3|Servers: HP Elitedesk 800 G3]]
The controllers have relaxed requirements from the [[IAAS: Openstack Overcloud Servers]].  They don't need the same level of OOB management, and they don't need nearly as many cores or as much RAM.  But the reliability difference has been a major issue, and the management, too.

As such, I've spec'd HP Elitedesk 800 G3 for this task, for these reasons:
- Designed for low power, based on Kaby Lake
- Small form factor, minimal video onboard
- Excellent case design

Other details:
- NON-ECC RAM: not appropriate for storage nodes, some controller elements may even be risky...
- ONE NIC: And Intel miltu-port cards don't work.  Need i250-T1 single-port cards, exactly.
- 4 PCI-E slots.  All 4 for NICs?
- 64GB Max RAM: 4x16GB DDR4

CPU Options:
- i5-7500T: 35W TDP


## Storage
Only HP drives will be attached to the Proliants' i420 controllers, in the interest of quietude.  These will be kept to a minimum, in the interest of power.

Each server has a SAS controller on the PCI-E riser a perc H310 crossflashed into HBA mode.<br>
[[Servers: External Storage Chassis]] - These might also be Proliant chassis.  All hail HP.<br>

# Server Platforms