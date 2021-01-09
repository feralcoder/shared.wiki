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
[[Servers: HP Proliant BL460c Gen6]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>

#### Enclosure Management
[[(private) BLC7000 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-Management]]<br>

#### Blade Management
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
CREATE: [[(private) BL460c Gen8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen8-Management]]<br>
[[Servers: HP Proliant BL460c Gen8 Firmware and Utilities]]<br>

[[(private) Server Management: Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>






# FROM BLC460C GEN6 PAGE


## Background
These don't have the storage or expansion options of the [[Proliant DL380p Gen8's|Servers: HP Proliant DL380p Gen8]], but they are just as powerful (as controller nodes) in a much more compact way with a lot less management headache.  I'll run less core-dens but faster CPU's than the DL380p's.


## Where Used
[[IAAS: Openstack Servers]] (controller nodes)<br>

## The Goods
Product Overview: https://support.hpe.com/hpesc/public/docDisplay?docId=emr_na-c03235277<br>

Based on Intel [[Nehalem Westmere-EP|Servers: Nehalem Westmere-EP]] architecture.

This server (the BL460c g6) has:
- 2 LGA-1366 sockets supporting any Xeon 5500/5600-series CPU (E5xxx, L5xxx X5xxx)
- 12 DDR3 slots supporting up to 192GB RDIMM RAM
- NC532i Embedded Dual 10Gb Flex-10 Virtual Connect Adapter
    - Virtual Connect: 2 physical NICs may become 8 virtual NICs
    - 2 of the VC NICs may be FCoE or iSCSI
- 2 Mezzanine Slots
- ILO 2 management
- Smart Array P410i
- Internal USB + SD Card slot
- Intel 5500 Chipset
https://h20195.www2.hpe.com/V2/GetPDF.aspx/c04282677.pdf
See: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c01725614

#### Virtual Connect
Virtual Connect enables a VC port connected to a VC module to virtualize 4 NICs from the 1.<br>
In addition to the 2 onboard VC ports, up to 4 more VC ports may be added, giving each blade up to 24 (24!) ports.<br>
These mezzanine card options are VC-enabled:
- NC532m Dual Port 10 GbE Adapter
- NC542m Dual Port Flex-10 10GbE Multifunction Adapter
- NC550m 10GbE 2-port PCIe x8 Flex-10
- NC551m Dual Port FlexFabric 10Gb Converged Network Adapter (1/4 of VC NICs may be storage adapters (FCoE or iSCSI))
- NC553m 10Gb 2-port FlexFabric Adapter (1/4 of VC NICs may be storage adapters (FCoE or iSCSI))

A VC-enabled network module is required on each VC NIC to use this feature.<br>

## The Bads
- The enclosure might be louder than the DL380p's.<br>
- Limited to 2 SAS drives without expansion blade.<br>
- Lower performance per-watt than G8 servers.<br>
- Ilo 2<br>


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