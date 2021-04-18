## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Living Room Data Center|Servers: Living Room Data Center]]<br>
[[IT: My Private Cloud]]<br>

#### Private
[[(private) OpenStack on OpenStack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>

## Principles

#### Personal, Not Infrastructure
That is, irreplaceable, not disposable.  I can afford to lose all of my other "infrastructure" systems (looking at you [[IT: OpenStack Servers]]), I cannot afford to lose this storage.

While this storage might be exposed to my IAAS services, there should be no dependency in either direction.

#### FreeNAS ZFS
Based on Free BSD this is the real ZFS.  Not that wannabe Linux-flavored ZFS.

I might also build ZFS on CentOS down the road.  While those would be spun from OpenStack, they would then need to stand alone.

#### Truly Bulletproof
I only build on ECC-RAM-based systems.

## Hardware
#### [[HP Z600|Servers: HP Z600]] Workstations<br>
These workstations are perfect for the task:
- ECC RAM support (required)
- Dual CPU, 20 (hyperthreaded) core max
- Solid HP build

These must be 100% swap-in replaceable.  Also, noise and power are big issues.<br>
These lead to the following sensibilities:<br>
- Cookie-cutter heads.
- No-hack head build.
- Leanest head build, off-board everything.
- Expect arbitrary off-box expansion.

#### Other Options
~~[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]~~ - A beefy, fragile workaround.<br>
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - But for real, yo.<br>

#### [[perc H310|IT: perc H310]] SAS Controllers<br/>
These should be in IT mode vs RAID, ZFS will do the heavy lifting.<br>

#### External Storage Chassis
I keep my server heads light, with only a perc controller to support externally attached drives.  I could put internal drives into these servers, but by keeping heat and power to a minimum I can drive down noise on the proprietary HP fans.  Additionally, it's easier to use front fans and filters if there are no internal disks to maintain.

## Instances
loki<br>
thor<br>
thehulk


## NOTES
MOVE THESE LINKS FROM PRIVATE WIKI: ([[(private) feralcoder FreeNAS|https://github.com/feralcoder/workstation/wiki/feralcoder-FreeNAS]])<br>

[[NAS Drive Audit]]<br>

[[FreeNAS Build Checklist]]<br>
[[Transmission VPN Setup]]<br>

[[FreeNAS Plugin Placement]]<br>
