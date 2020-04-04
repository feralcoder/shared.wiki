Top Level Public Wiki: [[feralcoder shared|Home]]<br>

### MISSION / REQUIREMENTS
Design a generally useful DIY reference architecture which is suitable to any environment.  To do this it must be:
- Enterprise-grade hardware WRT containerization, virtualization, and OOB support;
- Silent without much extra modification;
- Core dense primarily, memory expansive secondarily;
- Extra-Credit: extend same priorities to include SAS expansion / chassis specs;

Implicit in "generally useful" is "to anybody".  This build should sit in the sweet spot where prices have fallen considerably to age, yet performance is still much greater than all of the cheaper options.  In 2020 [[Ivy Bridge Xeon|Servers: Ivy Bridge]] is the clear winner in this regard, and sits at an inflection before Intel became more strategic with core counts.

Also to be "generally useful" the server units must be ready to be reliable stand-alone storage units.  A reach goal is to build ZFS hosts from IAAS to inter-operate arrays from FreeNAS.


### DESIGN DECISIONS

#### Microarchitecture
I chose Ivy Bridge because that was one of the last chip lines from Intel which offered very core-dense configurations in "lower-end" server CPUS - dual socket configurations.

[[Ivy Bridge|Servers: Ivy Bridge]] - So much cores!<br>

#### Server Platform
<strikethrough>[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]]</strikethrough> - This was a mistake.<br>
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - Like a bull in ballerina slippers.<br>

### STORAGE
There will be no internal HDD's on the Proliants' i420 controllers, in the interest of minimal power and maximal quietude.  They do have an SD card on MoBo, that might be fun.

Each server has a SAS controller on the PCI-E riser, usually a perc H310 in HBA mode.

All storage is externally enclosed and powered, see below.  Each enclosure has, at least, one of the following SAS expanders:
- Chenbro shittiest
- Chenbro equal or lesser shittiest
- Intel something sometimes shitty
- ???


### PHYSICAL
[[Cooling|Servers: Cooling]]<br>
[[Mini Cabinets|Servers: Mini Cabinets]]<br>
[[Storage Chassis|Servers: Storage Chassis]]<br>
[[IAAS Resource Pool Servers]]<br>