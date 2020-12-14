## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>
[[IAAS: Openstack Servers]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Related
[[Servers: HP BLC7000 Blade Enclosure]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>







#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Related
[[Servers: HP Proliant BL460c Gen6]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>

#### Enclosure Management
[[(private) BLC7000 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-Management]]<br>
[[Servers: HP BLC7000 Firmware and Utilities]]<br>

#### Blade Management
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
[[(private) BL460c Gen6 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen6-Management]]<br>
[[(private) Server Management: Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>










# FROM DL380p PAGE

#### Management
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
[[(private) Server Management: dl380p Gen8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-dl380p-Gen8-Management]]<br>
[[Servers: HP Proliant DL380p Gen8 Firmware and Utilities]]<br>
[[(private) Server Management: Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>




## Background
I avoided enterprise servers at home, because they're loud AF.

#### But
Here we are.



## Where Used
[[IAAS: Openstack Servers]]<br>
[[Servers: External Storage Chassis]] - Gutted and hacked, use for drive cages and backplanes?<br>

## The Goods
Product Overview: https://support.hpe.com/hpesc/public/docDisplay?docId=emr_na-c03235277<br>

Based on Intel [[Ivy Bridge|Servers: Ivy Bridge]] architecture.

This server (the DL380p g8) has:
- 2 LGA-2011 sockets supporting any E5-26XXv2 CPU
- 24 DDR3 slots supporting up to 3TB LRDIMM RAM
- 2 PCI risers each supporting (2x8 + 1x16) PCI-E
- 4x GB Ethernet OR 2x 10GB Ethernet
- ILO 4 management



## The Bads
#### Noise
Yes they're loud, potentially AF.  But they're also quiet, as far as datacenter servers go.  Still not quiet enough.

The front drive bays, by default, require HP SAS drives - small and expensive.  If we use cheaper options, the fans go to max and scream.  We can add external array storage via HBA-mode perc H310 cards.  This is tested, and required for any large storage expansion.

#### Assisted Cooling Required
We already have:
- sealed cabinets (to develop pressure and vacuum)
- front fans and filters on the cabinets
- rear exhaust barrel fan on cabinet exhaust vent
- 90F cabinet temp trigger to max exhaust pressure and alarm

These make a big difference, but not enough.  More options I'm exploring include:
- sealing air flow around servers within cabinet (required)
- sound-deadening screens

If I have to quiet these servers more, I can run them open-case with my modified narrow-ILM CPU coolers.  I should then be able to remove the stock hot-swap fans which can make so much noise.  Add a fiberglass air shroud for fun, learning, and efficiency.



## Network
FlexLOM options:<br>
- 366FLR: 1 Gbit x4<br>Intel i350-T4v2<br>
- 331FLR: 1 Gbit x4<br>Broadcom BCM5719<br>
- 533FLR-T: 10 Gbit x2<br>FlexFabric, QLogic 57810S<br>
   Broadcom Limited NetXtreme II BCM57810
- 561FLR-T: 10 Gbit x2<br>HP Ethernet, Intel X540<br>



## Memory
Memory pricing is surprisingly dynamic and responsive to uncertainty about our survival:
- In 2018 the 128GB sticks were 10x the price of 64GB
- Since then the top end has dropped faster than the bottom:<br>
Sustained demand drop for the highest-density options.
- In 2020, after Covid-19 all used prices jumped, but much more in the mid-sized sticks:<br>
Sharp demand surge for the cheapest options.

2020 Single-Stick Prices: (ECC DDR3 LRDIMM)
- 128GB: $370
- 64GB: $110
- 32GB: $45

2020 24-Stick MaxOut Cost:
- 3TB: $8880
- 1.5TB: $2640
- .75TB: $1080

