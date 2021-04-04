## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>



## IAAS Mission / Requirements
Design a generally useful DIY reference architecture which is suitable to any environment.

Hardware Requirements:
- Enterprise-grade hardware WRT containerization, virtualization, and OOB support;
- Silent without much extra modification;
- Core dense primarily, memory expansive secondarily;

Software Requirements:
- Resiliant Storage: Resistant to drive failures, node failures, and bit rot (ie block-level checksums);
- Multi-Tenant resource provisioning;
- Ability to provision VM's, Containers, and Bare Metal;
- Container-Level Orchestration

Network Requirements:
- Isolation, Aggregation, Resiliancy
- Tenant network tunneling (VXLAN, GRE, etc)
- DVR (distributed virtual routing)
- LBAAS

Implicit in "generally useful" is "to anybody".  This build should sit in the sweet spot where prices have fallen considerably to age, yet performance is still much greater than all of the cheaper options.  In 2020 [[Ivy Bridge Xeon|Servers: Ivy Bridge]] is the clear winner in this regard, and sits at an inflection before Intel became more strategic with core counts.

Also to be "generally useful" the server units must be ready to be reliable stand-alone storage units.  A reach goal is to build ZFS hosts from IAAS to inter-operate arrays from FreeNAS.


## Software Platform
#### OpenStack (via Kolla-Ansible)
I'm using OpenStack Victoria on CentOS 8.  I've already specifically tried and given up on MAAS and especially Ubuntu, as well as the OpenStack on OpenStack installer.<br>
[[IT: Kolla-Ansible OpenStack Deployment]]

#### Ceph (via Ceph-Ansible)
Ceph Nautilus is my backend for all storage, and every OpenStack compute server is also a Ceph OSD.

In addition to providing block-level checksumming, Ceph now provides erasure coding, so redundancy can be implemented via parity instead of wholesale duplication.  For example, previously N+2 redundancy in storage meant +200% volume usage.  Now it can be achieved, for example, with 8+2 fragment+parity configuration, at +20% volume usage.


## Server Platform
[[IT: OpenStack Servers]]<br>
Initially I had planned to use lower-criticality systems for for my admin hosts, but even there encountered disk and RAM reliability liabilities.  Now, every OpenStack component lives on some form of HPE Proliant server.

[[bl460c Gen6 Blade|Servers: HP Proliant BL460c Gen6]]: Westmere-based, control nodes.<br>
[[bl460c Gen8 Blade|Servers: HP Proliant BL460c Gen8]]: Ivy-Bridge-based, primary control nodes.<br>
[[dl380p Gen8|Servers: HP Proliant DL380p Gen8]]: Ivy-Bridge-based, compute and storage nodes.<br>


#### Microarchitecture
[[Ivy Bridge|Servers: Ivy Bridge]] - So much cores!<br>
I chose Ivy Bridge for compute and storage nodes because that was one of the last chip lines from Intel which offered very core-dense configurations in "lower-end" server CPUS - dual socket configurations.<br>

[[Westmere|Servers: Nehalem Westmere EP]] - Low power hyperthreading.<br>
I'm using Westmere for control nodes because they have lower power options than Ivy Bridge, and can populate my [[HP blade enclosure|Servers: HP BLC7000 Blade Enclosure]] very cheaply.<br>




## Physical Infrastructure
[[Mini Cabinets|Servers: Mini Cabinets]]<br>
[[c7000 Blade Enclosure|Servers: HP BLC7000 Blade Enclosure]]<br>
[[Cooling|Servers: Cooling]]<br>

