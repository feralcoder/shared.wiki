## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>
[[(private) OOO Server Details|https://github.com/feralcoder/workstation/wiki/OOO-Server-Details]]<br>

#### Networking
[[(private) OOO Networks|https://github.com/feralcoder/workstation/wiki/OOO-Networks]]<br>
[[(private) feralcoder Network|https://github.com/feralcoder/workstation/wiki/feralcoder-Network]]<br>
[[(private) Network: HP ProCurve 2910al|https://github.com/feralcoder/workstation/wiki/Network:-HP-Procurve-2910al]]<br>

## Proliant DL380p G8
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]].  Every OpenStack server is some form of this, in the end.<br>
[[HP Proliant DL380p Gen8 Management|Servers: HP Proliant DL380p Gen8 Management]]<br>
[[HP Proliant DL380p Gen8 Firmware and Utilities|Servers: HP Proliant DL380p Gen8 Firmware and Utilities]]<br>

## DELETE?
[[HP Proliant DL380p Gen8 Servers System Update Status|Servers: HP Proliant DL380p Gen8 Servers System Update Status]]<br>


## Standardized Design
All servers use the same Flex-LOM module and NIC expansions, with identical cabinet cabling (*undercloud special and doc'd).<br>
All have same SAS controller in same slot on same riser: a [[(private) perc H310|https://github.com/feralcoder/workstation/wiki/LSI-SAS-Controller-Specs]] [[(private) crossflashed|https://github.com/feralcoder/workstation/wiki/Perc-Crossflash]] into HBA mode.<br>

#### Overcloud Server Design
Currently all [[Proliant DL380p Gen8's|Servers: HP Proliant DL380p Gen8]], I also tried:<br>

~~[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]~~ - This was a mistake, Supermicro is a total fraud.  All other misrepresentations and failures aside, the physical build quality on their "server" boards is lower than on any home-grade crap I've ever used.  EG, VGA ports snap and die when cats step on cables.

#### Undercloud Server Design
Currently all [[Proliant DL380p Gen8's|Servers: HP Proliant DL380p Gen8]]

The first solution ([[HP Elitedesk 800 G3|Servers: HP Elitedesk 800 G3]]) was insufficient - I started getting corruption, most likely due to memory, but possibly disk.

A Proliant server solves all problems and more, at the cost of noise.


## Storage
Only HP drives will be attached to the Proliants' i420 controllers, in the interest of quietude.  These will be kept to a minimum, in the interest of power.

EDIT - The Seagate 3TB ST3000NM0023 seems to be noise-neutral in the Proliants, WRT fans.  Similar 6TB drives available, will test.

Each server has a SAS controller on the PCI-E riser, a [[(private) perc H310|https://github.com/feralcoder/workstation/wiki/LSI-SAS-Controller-Specs]] [[(private) crossflashed|https://github.com/feralcoder/workstation/wiki/Perc-Crossflash]] into HBA mode.<br>
[[Servers: External Storage Chassis]]<br>



## Server Details
[[(private) OOO Server Details|https://github.com/feralcoder/workstation/wiki/OOO-Server-Details]]<br>
[[(private) Proliant dl380p G8 System Update Status|https://github.com/feralcoder/workstation/wiki/OOO-dl380p-G8-System-Update-Status]]<br>
[[(private) dl380p G8 RAM Inventory|https://github.com/feralcoder/workstation/wiki/OOO-dl380p-G8-RAM-Inventory]]<br>

manhattan (x.x.x.202):<br>
lawnmowerman (x.x.x.204):<br>
bowman (x.x.x.206):<br>
neo (x.x.x.208):<br>
kerrigan (x.x.x.214):<br>
