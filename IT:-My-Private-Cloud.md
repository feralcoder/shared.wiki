## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>



## IAAS Mission / Requirements
Design a generally useful DIY reference architecture which is suitable to any environment.  To do this it must be:
- Enterprise-grade hardware WRT containerization, virtualization, and OOB support;
- Silent without much extra modification;
- Core dense primarily, memory expansive secondarily;
- Extra-Credit: extend same priorities to include SAS expansion / chassis specs;

Implicit in "generally useful" is "to anybody".  This build should sit in the sweet spot where prices have fallen considerably to age, yet performance is still much greater than all of the cheaper options.  In 2020 [[Ivy Bridge Xeon|Servers: Ivy Bridge]] is the clear winner in this regard, and sits at an inflection before Intel became more strategic with core counts.

Also to be "generally useful" the server units must be ready to be reliable stand-alone storage units.  A reach goal is to build ZFS hosts from IAAS to inter-operate arrays from FreeNAS.


## Design Decisions
#### OpenStack On OpenStack
I'm using Stein and Ussuri releases of OOO on CentOS 8.  I've already specifically tried and given up on MAAS and especially Ubuntu.<br>
[[(private) OpenStack on OpenStack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Microarchitecture
[[Ivy Bridge|Servers: Ivy Bridge]] - So much cores!<br>
I chose Ivy Bridge for compute and storage nodes because that was one of the last chip lines from Intel which offered very core-dense configurations in "lower-end" server CPUS - dual socket configurations.<br>

[[Westmere|Servers: Nehalem Westmere EP]] - Low power hyperthreading.<br>
I'm using Westmere for control nodes because they have lower power options than Ivy Bridge, and can populate my [[HP blade enclosure|Servers: HP BLC7000 Blade Enclosure]] very cheaply.<br>


#### Server Platform
[[IT: OpenStack Servers]]<br>
Initially I had planned to use lower-criticality systems for my undercloud, but even there encountered disk and RAM reliability liabilities.  Now, every OpenStack component lives on some form of HPE Proliant server.

[[bl460c Gen6 Blade|Servers: HP Proliant BL460c Gen6]]: Westmere-based, control nodes.<br>
[[bl460c Gen8 Blade|Servers: HP Proliant BL460c Gen8]]: Ivy-Bridge-based, primary control nodes.<br>
[[dl380p Gen8|Servers: HP Proliant DL380p Gen8]]: Ivy-Bridge-based, compute and storage nodes.<br>

Undercloud currently resides on a dl380p G8, but would be more suited to live on a bl460c G6 with a storage blade.


## Physical
[[Mini Cabinets|Servers: Mini Cabinets]]<br>
[[c7000 Blade Enclosure|Servers: HP BLC7000 Blade Enclosure]]<br>
[[Cooling|Servers: Cooling]]<br>

