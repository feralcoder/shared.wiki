## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: My Private Cloud]]<br>
[[IT: OpenStack Servers]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) OpenStack on OpenStack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Related
[[Servers: HP BLC7000 Blade Enclosure]]<br>
[[Servers: HP SB40C Drive Chassis]]<br>
[[Servers: HP Proliant BL460c Gen6]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>

#### Enclosure Management
[[(private) BLC7000 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-Management]]<br>

#### Blade Management
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
CREATE: [[(private) BL460c Gen8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen8-Management]]<br>
[[Servers: HP Proliant BL460c Gen8 Firmware and Utilities]]<br>


#### Server Specifics
[[(private) Server Management: Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>
[[(private) Server Management: DDR3 RAM Inventory|https://github.com/feralcoder/workstation/wiki/Server-Management:-DDR3-RAM-Inventory]]<br>


## Background
These don't have the storage or expansion options of the [[Proliant DL380p Gen8's|Servers: HP Proliant DL380p Gen8]], but they are just as powerful (as controller nodes) in a much more compact way with a lot less management headache.  I'll run faster but less core-dense CPU's here than in the DL380p's.


## Where Used
[[IT: OpenStack Servers]] (controller nodes)<br>

## The Goods
Product Overview: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c03241047<br>

Based on Intel [[Ivy Bridge|Servers: Ivy Bridge]] architecture.

This server has:
- 2 LGA-2011 sockets supporting any E5-26XXv2 CPU
- 16 DDR3 slots supporting up to 512GB LRDIMM / 256GB RDIMM
- 2 PCIEx16 Mezzanine expansions (1x type A, 1x type A/B)
- ONE OF:
    - HPE FlexFabric:
        - 10Gb 2-port 534FLB: $10
        - 10Gb 2-port 554FLB: $4
        - 20Gb 2-port 650FLB (Not Compatible with VCFF Module 571956-B21)
        - 20Gb 2-port 630FLB (Not Compatible with VCFF Module 571956-B21)
    - HPE Flex-10: 10Gb 2-port 530FLB: $10
    - HPE Ethernet: 10Gb 2-port 560FLB (Not Compatible with VCFF Module 571956-B21)
- Smart Array P220i Controller w/ 512MB FBWC
- Internal SDHC + USB 2.0
- Intel C600 Chipset
- ILO 4 management

NOTE: See [[Servers: HP NIC Comparisons]]

#### Virtual Connect
Virtual Connect enables a VC port connected to a VC module to virtualize 4 NICs from the 1.<br>
In addition to the 2 onboard VC ports, up to 4 more VC ports may be added, giving each blade up to 24 (24!) ports.<br>
These mezzanine card options are VC-enabled:
- 700767-B21 650M 20Gb 2P FF (Not Compatible with VCFF Module 571956-B21)
- 700076-B21 630M 20Gb 2P FF (Not Compatible with VCFF Module 571956-B21)
- 718935-B21 570M 10Gb 2P Ethernet (Not Compatible with VCFF Module 571956-B21)
- 665246-B21 560M 10Gb 2P Ethernet (Not Compatible with VCFF Module 571956-B21)
- 631884-B21 530M 10Gb 2P Flex-10: $15
- 700748-B21 534M 10Gb 2P Flex-10: $45
- 674764-B21 522M 10Gb 2P Flex-10: $20
- 647590-B21 554M 10Gb 2P FF: $10
- 615729-B21 366M 1Gb 4P Ethernet: $40

A VC-enabled network module is required on each VC NIC to use this feature.<br>

## The Bads
- The enclosure might be louder than the DL380p's.<br>
- The CPUs available to bl460c Gen8 have a higher TDP floor than Gen6 (though idle power usage is lower...)
- Limited to 2 SAS drives without expansion blade.<br>


## Resources (MOVE TO MANAGEMENT PAGE)
Specs: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c03241054<br>
Quick Specs: https://h20195.www2.hpe.com/v2/GetDocument.aspx?docname=c04123239<br>
Option Parts: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c03241031<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c03231200<br>
Maintenance and Service Guide: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c03231397<br>

Cabling: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c03242568<br>
POST Codes: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c01702138<br>

Installation Instructions: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c03231192<br>
Document List: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c05040174<br>
Software and Drivers: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c05029574<br>
BL460c Gen8 Downloads: https://support.hpe.com/hpesc/public/km/product/5177951/Product?cc=us&lang=en#t=DriversandSoftware&sort=relevancy&layout=table&numberOfResults=25<br>
