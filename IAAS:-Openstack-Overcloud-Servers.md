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
[[IAAS: Openstack Undercloud Servers]]


## Server Platform
~~[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]~~ - This was a mistake.<br>
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - Like a bull that's also really good at ballet.<br>

## Storage
Only HP drives will be attached to the Proliants' i420 controllers, in the interest of quietude.  These will be kept to a minimum, in the interest of power.

Each server has a SAS controller on the PCI-E riser a perc H310 crossflashed into HBA mode.<br>
[[Servers: External Storage Chassis]] - These might also be Proliant chassis.  All hail HP.<br>

All non-HP drive storage is externally enclosed and powered.<br>
Each enclosure has, at least, one of the following SAS expanders:
- Chenbro shitty
- Chenbro equal or lesser shittiest
- IBM expensive and shittiest?
- Dell - Reliable.  What!?
