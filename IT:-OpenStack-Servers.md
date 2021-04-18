## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: My Private Cloud]]<br>
[[Living Room Data Center|Servers: Living Room Data Center]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) OpenStack on OpenStack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>
[[(private) Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>

#### Networking
[[(private) OpenStack Networks|https://github.com/feralcoder/workstation/wiki/OpenStack-Networks]]<br>
[[(private) feralcoder Network|https://github.com/feralcoder/workstation/wiki/feralcoder-Network]]<br>
[[(private) Network: HP ProCurve 2910al|https://github.com/feralcoder/workstation/wiki/Network:-HP-Procurve-2910al]]<br>

## All HP All Day
Because Dell sucks and Supermicro is trash.

#### Proliant DL380p G8
For the resource nodes and undercloud.<br>
For now, the controllers live here, also.<br>
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]]<br>
[[(private) HP Proliant DL380p Gen8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management:-dl380p-Gen8-Management]]<br>
[[HP Proliant DL380p Gen8 Firmware and Utilities|Servers: HP Proliant DL380p Gen8 Firmware and Utilities]]<br>

#### Proliant BL460c G6 Blades
For the secondary controller nodes.<br>
[[HP Proliant BL460c Gen6|Servers: HP Proliant BL460c Gen6]]<br>
[[(private) HP Proliant BL460c G6 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen6-Management]]<br>
[[HP Proliant BL460c Gen6 Firmware and Utilities|Servers: HP Proliant bl460c Gen6 Firmware and Utilities]]<br>

#### Proliant BL460c G8 Blades
For the primary controller nodes.<br>
[[HP Proliant BL460c Gen8|Servers: HP Proliant BL460c Gen8]]<br>
[[(private) HP Proliant BL460c G8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen8-Management]]<br>
[[HP Proliant BL460c Gen8 Firmware and Utilities|Servers: HP Proliant bl460c Gen8 Firmware and Utilities]]<br>

#### BLC7000 Blade Enclosure
This is where the Blades live.<br>
[[HP BLC7000 Blade Enclosure|Servers: Blade Enclosure]]<br>
[[HP BLC7000 Blade Enclosure Specs|Servers: HP BLC7000 Blade Enclosure]]<br>
[[(private) HP BLC7000 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-Management]]<br>
[[HP BLC7000 Firmware and Utilities|Servers: HP BLC7000 Firmware and Utilities]]<br>


## Standardized Design
#### Compute Nodes
All compute servers use the same Flex-LOM module and NIC expansions, with identical cabinet cabling.<br>
All have same SAS controller in same slot on same riser: a [[perc H310|IT: perc H310]] crossflashed into HBA mode.<br>

 [[(private) perc H310|https://github.com/feralcoder/workstation/wiki/LSI-SAS-Controller-Specs]] [[(private) crossflashed|https://github.com/feralcoder/workstation/wiki/Perc-Crossflash]] into HBA mode.<br>

#### Controller Nodes
Currently the same as compute nodes, but will be moving to [[Proliant BL460c Gen6|Servers: HP Proliant BL460c Gen6]] blades.

#### Server Platforms
Currently all [[Proliant DL380p Gen8's|Servers: HP Proliant DL380p Gen8]], and soon also [[Proliant BL460c Gen6|Servers: HP Proliant BL460c Gen6]] blades.  I also tried:<br>

~~[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]~~ - This was a mistake, Supermicro is a total fraud.  All other misrepresentations and failures aside, the physical build quality on their "server" boards is lower than on any home-grade crap I've ever used.  For example, wafer-thin VGA ports snap and die when cats step on cables.

#### Undercloud Server Design
[[Proliant DL380p Gen8's|Servers: HP Proliant DL380p Gen8]]

The first solution ([[HP Elitedesk 800 G3|Servers: HP Elitedesk 800 G3]]) was insufficient - I started getting corruption, most likely due to memory, but possibly disk.

A Proliant server solves all problems and more, at the cost of noise.


## Storage
Only HP drives will be attached to the Proliants' i410/i420 controllers, in the interest of quietude.  These will be kept to a minimum, in the interest of power.

EDIT - The Seagate 3TB ST3000NM0023 and 6TB STXXXXXXXX seems to be noise-neutral in the Proliants, WRT fans.

Each dl380p server has a SAS controller on the PCI-E riser, a [[perc h310|IT: perc H310]] crossflashed into HBA mode.<br>

## Physical Infrastructure
### [[Server Cabinets|Servers: Mini Cabinets]]
Sealed with front fans for positive pressure.  Filtered air for non-degrading cooling.  Exhaust vented with barrel fan for improved cooling.
### [[HP BLC7000 Blade Enclosure|Servers: Blade Enclosure]]<br>
This beast is the best bang-for-buck I've ever seen in IT.  The networking power and ease of management alone justify the learning curve and noise management issues.
