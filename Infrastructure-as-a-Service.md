Top Level Public Wiki: [[feralcoder shared|Home]]<br>
Top level for IAAS, networking, compute, and storage hardware [[Feralcoder IT|IT]]<br>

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

#### Openstack On Openstack
I'm using Stein which seems to have most mature OOO offering.<br>
[[IAAS: Openstack Stein]]<br>

#### Server Platform
[[Openstack Undercloud (under construction)|IAAS: Openstack Undercloud Servers]] - Undercloud and non-pool hosts - lower power / reliability / management requirements.<br>
[[Openstack Overcloud (under construction)|IAAS: Openstack Overcloud Servers]] - The Full Monty.

### PHYSICAL
[[Cooling|Servers: Cooling]]<br>
[[Mini Cabinets|Servers: Mini Cabinets]]<br>
[[Storage Chassis|Servers: External Storage Chassis]]<br>
