## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

## STUFF
## OpenStack Hosts

[[feralcoder OpenStack Hardware]]

#### Other Servers
[[SuperMicro Trash|SUPERMICRO X9 MOTHERBOARDS]]: These were intended to be stack machines, but they are buggy and fragile, and have been problematic to control.<br>


### Networking
[[OOO Networks]]<br>
[[feralcoder Network]]<br>

Implemented on: [[Network: HP ProCurve 2910al]] switches.

<br><br>




## The Servers

manhattan (x.x.x.202):<br>
lawnmowerman (x.x.x.204):<br>
bowman (x.x.x.206):<br>
neo (x.x.x.208):<br>
kerrigan (x.x.x.214):<br>

#### Overcloud Server Platform
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - Like a bull that's also really good at ballet.<br>
~~[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]~~ - This was a mistake.<br>


#### Undercloud Server Platform
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - Like a bull that's also really good at ballet.<br>
~~[[HP Elitedesk 800 G3|Servers: HP Elitedesk 800 G3]]~~ - Corruption.  I need ECC, hardware RAID.<br>


The first solution ([[HP Elitedesk 800 G3|Servers: HP Elitedesk 800 G3]]) was insufficient - I started getting corruption, most likely due to memory, but possibly disk.  Supermicro has ECC RAM, solving the first possibility.  It's [[Ivy Bridge|Servers: Ivy Bridge]].

A Proliant server solves all problems, at the cost of noise.


## Storage
Only HP drives will be attached to the Proliants' i420 controllers, in the interest of quietude.  These will be kept to a minimum, in the interest of power.

Each server has a SAS controller on the PCI-E riser, a perc H310 crossflashed into HBA mode.<br>
[[Servers: External Storage Chassis]]<br>