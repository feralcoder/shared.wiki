### Top Level: [[feralcoder shared|Home]]

### MISSION / REQUIREMENTS
Design a generally useful DIY reference architecture which is suitable to any environment.  To do this it must be:
- Enterprise-grade hardware WRT containerization, virtualization, and OOB support;
- Silent without much extra modification;
- Core dense primarily, memory expansive secondarily;

Implicit in "generally useful" is "to anybody".  This build should sit in the sweet spot where prices have fallen considerably to age, yet performance is still much greater than all of the cheaper options.  In 2020 Ivy Bridge Xeon is the clear winner in this regard.

Also to be "generally useful" the server units must be ready to connect to external SAS chassis.  A 'very nice' in this bucket would be to build ZFS hosts from MAAS / Terraform / Openstack to operate arrays from FreeNAS.


### DESIGN DECISIONS

#### Microarchitecture
I chose Ivy Bridge because that was one of the last chip lines from Intel which offered very core-dense configurations in "lower-end" server CPUS - dual socket configurations.

[[Ivy Bridge|Servers: Ivy Bridge]] - So much cores!<br>

#### Server Platform
[[Supermicro X9DRx-xx|Servers: Supermicro X9DRx-xx]] - This was a mistake.<br>
[[HP Proliant DL380p Gen8|Servers: HP Proliant DL380p Gen8]] - Like a bull in ballerina slippers.<br>

### STORAGE
No internal storage on the Proliants' i420 controllers, in the interest of minimal power and maximal quietude.

The HP's do have an SD card on Mobo, that might be fun.

Each server will have a SAS controller, a perc H310 in HBA mode unless more bandwidth is required.

All storage will be externally enclosed and powered, see below.  Each enclosure has, at least, one of the following SAS expanders:
- Chenbro shittiest
- Chenbro equal or lesser shittiest
- Intel something sometimes shitty
- ???


### PHYSICAL
[[Cooling|Servers: Cooling]]<br>
[[Enclosures|Servers: Racks]]<br>
[[Storage Chassis|Servers: Storage Chassis]]