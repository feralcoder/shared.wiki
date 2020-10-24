## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>

## Two Meanings
IAAS refers to: 
- My "cloud" resource pool (openstack on openstack)
- My storage and network systems.

This doc refers to the former.

## IAAS Mission / Requirements
Design a generally useful DIY reference architecture which is suitable to any environment.  To do this it must be:
- Enterprise-grade hardware WRT containerization, virtualization, and OOB support;
- Silent without much extra modification;
- Core dense primarily, memory expansive secondarily;
- Extra-Credit: extend same priorities to include SAS expansion / chassis specs;

Implicit in "generally useful" is "to anybody".  This build should sit in the sweet spot where prices have fallen considerably to age, yet performance is still much greater than all of the cheaper options.  In 2020 [[Ivy Bridge Xeon|Servers: Ivy Bridge]] is the clear winner in this regard, and sits at an inflection before Intel became more strategic with core counts.

Also to be "generally useful" the server units must be ready to be reliable stand-alone storage units.  A reach goal is to build ZFS hosts from IAAS to inter-operate arrays from FreeNAS.


## Design Decisions
#### Openstack On Openstack
I'm using Stein which seems to have most mature OOO offering.  I've already specifically tried and given up on MAAS and especially Ubuntu.<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Microarchitecture
I chose Ivy Bridge because that was one of the last chip lines from Intel which offered very core-dense configurations in "lower-end" server CPUS - dual socket configurations.<br>
[[Ivy Bridge|Servers: Ivy Bridge]] - So much cores!<br>

#### Server Platform
[[IAAS Openstack Servers|IAAS: Openstack Overcloud Servers]] - The Full Monty.<br>
[[IAAS Openstack Servers|IAAS: Openstack Undercloud Servers]] - Lower reliability and management requirements?  Haha, no, Monty this, too.<br>


## Physical
[[Cooling|Servers: Cooling]]<br>
[[Mini Cabinets|Servers: Mini Cabinets]]<br>
[[Storage Chassis|Servers: External Storage Chassis]]<br>
