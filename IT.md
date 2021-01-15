## Up Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>



## [[Infrastructure as a Service]]

Spoiler alert: I went with Openstack-On-Openstack, Stein release.  Resource pools on HP ProLiant.  Undercloud was on HP EliteDesk, but also went to Proliant, for memory / storage integrity requirements.  Yeah, went there, hardcore.<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>


## [[Server Cabinets|Servers: Mini Cabinets]]
For the above.  But, maybe, also, for the below.

## [[Storage Servers|Servers: Storage]]<br>
It has taken a long time to arrive at a build that's reliable and high quality.  My performance requirements are lax enough that I can use old workstation-grade servers.  HP Z600 towers provide just enough ECC RAM to run ZFS, and just enough core count.  The rest is about reliability - case quality, power supply, fans, etc, which HP delivers.   HP.

I'm also working on standardizing a silent storage server build for the cabinets.  This would be a hardware spec, to hopefully do both:
* Run FreeNAS ZFS to replace / support current Z600's
* Run as storage servers in OpenStack deployment

I believe this can be done with my current hardware, once the OS cluster is operating.

## [[Servers: Cooling]]
I've been forced to use enterprise servers ([[Servers: HP Proliant DL380p Gen8]]).<br>
I need to really work to move heat out of that system, because those 2u fans are screamers.

## [[Sabertooth X79 BIOS Update]]