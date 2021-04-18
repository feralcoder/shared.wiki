## Up Links
#### Public
[[feralcoder public Home|Home]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>


# [[My Private Cloud|IT: My Private Cloud]]
My cloud will be OpenStack.  The installer is a system of its own, with many competitors.<br>
I'm using Kolla-Ansible to deploy my stack, after other false starts.<br>

Nitty gritty installation details, and how to do it yourself:<br>
[[IT: Kolla-Ansible Openstack Deployment]]<br>


## Cloud Physical
I'm doing this in my [[Living Room Data Center|Servers: Living Room Data Center]].<br>

### [[IT: OpenStack Servers]]<br>
All HP, all day.  Proliant [[DL380p G8|Servers: HP Proliant DL380p Gen8]] 2u servers ([[Ivy Bridge|Servers: Ivy Bridge]]), [[BL460c G6|Servers: HP Proliant BL460c Gen6]] blades ([[Nehalem Westmere-EP|Servers: Nehalem Westmere-EP]]), and [[BL460c G8|Servers: HP Proliant BL460c Gen8]] blades ([[Ivy Bridge|Servers: Ivy Bridge]]).

### [[Server Cabinets|Servers: Mini Cabinets]]
Built around Proliant servers and ProCurve networking.  Sealed with front fans for positive pressure.  Filtered air for non-degrading cooling.  Exhaust vented with barrel fan for improved cooling.

### [[Blade Enclosure|Servers: HP BLC7000 Blade Enclosure]]
This thing is amazing for reducing cable madness and unifying management.  At the cost of noise and some hardware optionality.  Perfect for running OpenStack network and controller nodes.



# [[Fileservers|Servers: Fileservers]]<br>
Not OpenStack storage, but personal fileservers.  ZFS (FreeNAS (FreeBSD)).

It has taken some iterations to arrive at a build that's reliable and high quality.  My performance requirements are lax enough that I can use old workstation-grade servers.  HP Z600 towers provide just enough ECC RAM to run ZFS, and just enough core count.

The rest is about reliability - case quality, power supply, fans, etc, which HP delivers.   HP FTW, again.



# [[Servers: Cooling]]
I've been forced to use enterprise servers ([[Servers: HP Proliant DL380p Gen8]]).<br>
I need to really work to move heat out of that system, because those 2u fans are screamers.

# [[Sabertooth X79|Servers: Sabertooth X79 BIOS Update]]
A monster enthusiast-class consumer-grade motherboard, using the same CPU architecture as my OpenStack compute nodes.

# [[LilMatrixMisfit]]<br>
I believe the misfits are our future.  Teach them well and let them smash the oligarchy.<br>
[[LilMatrixMisfit: Getting Started With Linux]]<br>
[[LilMatrixMisfit: Start Coding]]<br>
[[LilMatrixMisfit: MSI Z170A Gaming Rig]]<br>

