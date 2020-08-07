## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>
[[(private) Proliant Storage Management|https://github.com/feralcoder/workstation/wiki/OOO:-Proliant-Storage-Management]]<br>


## Background
#### I Avoided Enterprise Servers At Home
Because they're loud AF.

#### But
Here we are.

## Where Used
[[IAAS: Openstack Undercloud Servers]]<br>
[[IAAS: Openstack Overcloud Servers]]<br>
[[Servers: External Storage Chassis]] - Gutted and hacked, use for drive cages and backplanes?<br>


## The Goods
Based on [[Ivy Bridge|Servers: Ivy Bridge]].

This server (the DL380p g8) has:
- 2 LGA-2011 sockets supporting any E5-26XXv2 CPU
- 24 DDR3 slots supporting up to 3TB LRDIMMs
- 2 PCI risers each supporting (2x1? + 1x8?) PCI-E
- 4 GB eth ports
- ILO 4

The 64GB LRDIMMs are 10X the price of 32GB, so my practical max is 768GB @ $1K in 2019, or $2K in 2020.<br>

## The Bads
#### Noise
Yes they're loud.  But they're also quiet, as far as datacenter servers go.  Still not quiet enough.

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

## ISSUE: ILO PROBLEMS?
Old Ilo versions (eg update 2.20) may misbehave and disallow access.  They require a USB upgrade, since virtual media is hosed, since the Ilo port is hosed.

https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_357c87ee9b054ad7a631d9eaba

NOPE: USB booting and other booting, as well as POST handoff to 420i SSA fail quietly.


## Firmware Updates

[[Servers: HP Proliant DL380p Gen8 Firmware and Utilities]]

#### ILO

## Docs And Links
Maintenance and Service Guide:<br>
http://h20628.www2.hp.com/km-ext/kmcsdirect/emr_na-c03254241-11.pdf


#### ILO Advanced
Get a trial license, if needed:<br>
https://www.hpe.com/us/en/resources/integrated-systems/ilo-advanced-trial.html?parentPage=/us/en/products/servers/integrated-lights-out-ilo<br>
3N7NH- RLQYR- N95JD- WPVJH- HMLYW

#### Server Upgrade for E5-2XXXv2 CPUs
https://support.hpe.com/hpesc/public/docDisplay?docId=c03911173<br>
https://downloads.hpe.com/pub/softlib2/software1/cd/p355461430/v96920/hp-ivb_update-1.80-2.iso

#### HPE Smart Storage Administrator
Required for any real storage management, including selection of boot priority.

Download: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_024fe3a9a125415c80dc674685<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c03909334<br>
Download, unzip, and host the iso somewhere, like maybe:<br>
http://192.168.1.82:8080/share/ssaoffline-3.10-3.0-x86_signed/ssaoffline-3.10-3.0.iso<br>