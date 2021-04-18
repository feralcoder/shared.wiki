## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Living Room Data Center|Servers: Living Room Data Center]]<br>
[[IT: My Private Cloud]]<br>
[[IT: OpenStack Servers]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) OpenStack on OpenStack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Related
[[Servers: HP Proliant BL460c Gen6]]<br>
[[Servers: HP Proliant BL460c Gen8]]<br>
[[Servers: HP SB40C Drive Chassis]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>

#### Enclosure Management
[[(private) BLC7000 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-Management]]<br>
[[Servers: HP BLC7000 Firmware and Utilities]]<br>

#### Blade Management
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
[[(private) BL460c Gen6 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen6-Management]]<br>
[[(private) BL460c Gen8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen8-Management]]<br>
[[(private) Server Management: Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>




## Background
I need multiple controllers for HA.  But they don't all need to be beefcake 2u servers.<br>
I don't want to build more rack cabinets for this.<br>
This enclosure can house a combination of old and new blades: older, same, and newer than the compute servers.<br>


## Where Used
[[IT: OpenStack Servers]]<br>
I'm planning to move the controller nodes onto [[BL460c Gen6 Blades|Servers: HP Proliant BL460c Gen6]]

## General Details
This unit houses 16 "half-height" units, which include most of the servers built for it.  All of my blades are half-height.  Each HH blade has 2 onboard SAS drives.  These blades use proprietary mezzanine cards for PCIe expansion, with up to 2 mezzanines per HH blade.

Extra drives and traditional PCIe cards can be added via half-height expansion units.  One such being the [[HP SB40C Drive Chassis|Servers: HP SB40C Drive Chassis]], which provides an array of up to 6 2.5" SAS drives to an adjacent server blade.
