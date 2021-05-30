## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Living Room Data Center|Servers: Living Room Data Center]]<br>


## HOWTO Do It Yourself
[[Kolla-Ansible OpenStack Deployment|IT: Kolla-Ansible OpenStack Deployment]]<br>
[[HOWTO: Install Kolla-Ansible|IT: HOWTO: Install Kolla-Ansible]]<br>
[[HOWTO: Setup Docker Registries For OpenStack|IT: HOWTO: Setup Docker Registries For OpenStack]]<br>
[[HOWTO: Kolla-Ansible Container Management|IT: HOWTO: Kolla-Ansible Container Management]]<br>
[[HOWTO: Setup Octavia LBAAS|IT: HOWTO: Setup Octavia LBAAS]]<br>
[[HOWTO: Install Ceph|IT: HOWTO: Install Ceph]]<br>

## IAAS Mission / Requirements
Design a generally useful DIY reference architecture which is suitable to any environment.

**Hardware Requirements**:
- Enterprise-grade hardware WRT containerization, virtualization, and OOB support;
- Silent without much extra modification;
- Core dense primarily, memory expansive secondarily;

**Service Requirements**:
- Resiliant Storage: Resistant to drive failures, node failures, and bit rot (ie block-level checksums);
- Multi-Tenant resource provisioning;
- Ability to provision VM's, Containers, and Bare Metal;
- Container-Level Orchestration
- LBAAS

**Network Requirements**:
- Isolation, Aggregation, Resiliancy
- Tenant network tunneling (VXLAN, GRE, etc)
- DVR (distributed virtual routing)
- Service-Grade Load Balancing

Implicit in "generally useful" is "to anybody".  This build should sit in the sweet spot where prices have fallen considerably to age, yet performance is still much greater than all of the cheaper options.  In 2020 [[Ivy Bridge Xeon|Servers: Ivy Bridge]] is the clear winner in this regard, and sits at an inflection before Intel became more strategic with core counts.

## The Technology
I'm deploying OpenStack Victoria, on top of Ceph Nautilus, on top of HPE Proliant servers and blades, and ProCurve networking.<br>

**Ceph** offers OpenStack some huge operational benefits:
- images and volumes are fragmented across ceph OSD nodes
    - high performance access
    - transparent redundancy
    - management and scalability
- Bluestore on-disk storage
    - Massively more efficient than blocks-on-filesystem storage (Filestore)
    - Ground-up storage design to support distributed block fs operations
    - Block-level checksums for automatic detection of bit-rot
    - Allows for erasure-encoding on any type of storage pool - think "cluster RAID X+Y"
- Robust authentication built into the storage layer
    - Could potentially serve multiple stacks with different requirements and data privilege
    - Auth lives with data, for granular control and architectural security segmentation
- Robust regional clustering in the storage layer
    - Data replication / offlining with other ceph clusters, eg for active-standby configuration, or production / oversubscribed infrastructure separation
    - Regional mirroring supported in radosgw for multi-site clustering, allowing site-distributed stacks to share a storage layer

**OpenStack** is an open-ended cloud offering:
- **Octavia** LBAAS - Service-grade load balancing, including SSL termination, redundant VIP units with failover, L7 application logic, and rich protocol/port monitoring.  Load balancers live alongside compute instances for massive scalability.
- **Magnum** container cluster orchestration - Deploy Kubernetes, Mesos, and Swarm clusters from script.
- **Manila** File Store - Provision file system units with all the benefits of a Ceph backend.
- **MultiTenancy** - Share the stack across many isolated users.
- Network Insanity - As much as you can imagine, my head asplode.

**HPE Gear**:
- **Management**: ILO destroys IPMI.  Even ILO2.  I have scripts to switch boot drives, repartition and dump images, switch back, and orchestrate the whole fleet through full wipe-and-rebuilds.  I could not do this with IPMI alone.
- **Reliability**: The hardware build quality is the best I've seen.  Maintenance rarely involves a screwdriver.
- **Support**: Most "support-contract-required" tools are available for "free", somewhere.  The HPE support site has modern updates for some very old hardware. There are helpful HPE support employees in forums who don't obstruct the DIY no-contract crowd.
- **Blades**: Rock.  2x10Gbit VirtualConnect ports per blade.  Each VC port offers 4 'virtual NICs' per NIC chip, physical to the OS, with distinct pipelines and buffers.  Up to 6x VC ports per blade with mezzanine expansion cards, up to 24 interfaces for the OS, each up to 10Gbps, and each with configurable rate for bandwidth isolation guarantees.  And all without cables.
- **Blade Network Options**: Traditional CISCO network modules exist for the enclosure, for when advanced traditional networking is required, such as trunk ports with native VLANs to hosts.  VirtualConnect ports in blades operate with these modules, but without the x4 port expansion.  Blades can connect to VC modules and traditional network modules at the same time on different network cards.

## My Platform
### Software
#### OpenStack (via Kolla-Ansible)
I'm using OpenStack Victoria on CentOS 8.  I've already specifically tried and given up on MAAS and especially Ubuntu, as well as the OpenStack on OpenStack installer.<br>

[[IT: Kolla-Ansible OpenStack Deployment]]<br>
[[IT: HOWTO: Install Kolla-Ansible]]<br>

#### Ceph (via Ceph-Ansible)
Ceph Nautilus is my backend for all storage, and every OpenStack compute server is also a Ceph OSD (Hyper-Converged Infrastructure, or HCI).

In addition to providing block-level checksumming, Ceph now provides erasure coding, so redundancy can be implemented via parity instead of wholesale duplication.  For example, previously N+2 redundancy in storage meant +200% volume usage.  Now it can be achieved, for example, with 8+2 fragment+parity configuration, at +25% volume usage.  While the latter may _seem_ less reliable, it's actually more, because the items of redundancy are so much smaller and failure exposure per redundancy unit is greatly reduced.  This is achieved at the cost of CPU cycles, which are in natural abundance on pure storage nodes...

[[IT: HOWTO: Install Ceph]]<br>

### Versions
Ceph
- Nautilus
- Octopus: can deploy ceph:octopus fine, but client containers can only use nautilus libs

CentOS
- 8, stream8 --> Nautilus ceph client libraries in OpenStack
    - DNF: centos-release-openstack-wallaby --> centos-release-ceph-nautilus
    - DNF: centos-release-openstack-victoria --> centos-release-ceph-nautilus

Kolla
- stable/wallaby: NOK with nautilus libs; Cannot force build with octopus libraries
- stable/victoria: OK with nautilus libs; Cannot force build with octopus libraries

Kolla-Ansible
- stable/wallaby: NOK with nautilus libs; Cannot force build with octopus libraries
- stable/victoria: OK with nautilus libs; Cannot force build with octopus libraries

OpenStack
- Victoria: came of age during nautilus - USE NAUTILUS
- Wallaby: Needs Octopus, Can't have Octopus.  DON'T USE
    - Manila 12.0.0: ceph driver has Octopus conventions (ie 'mon-mgr' target)


##### Bottom Line
(Assuming I use CentOS 8):<br>
Wallaby not an option - Wallaby:Manila needs Octopus, but can't be built with Octopus client libs.<br>
Victoria:Nautilus is my only option.

##### Asked On #openstack-manila IRC
<pre>
-feralcoder- I'm having an issue with Manila in Wallaby on CentOS stream8.  It seems manila 12 was written against ceph octopus client code, but CentOS stream8's wallaby yum repo requires the ceph-nautilus repo.
-feralcoder- The specific problem I encountered is in drivers/cephfs/driver.py:
-feralcoder- def rados_command(rados_client, prefix=None, args=None, json_obj=False, target=('mon-mgr', )):
-feralcoder- The target 'mon-mgr' isn't valid in ceph_argparse.py's send_command from nautilus, it was added in octopus.
-feralcoder- Looking at the code, it seems like I can just change the target to 'mgr' and make this one call work with nautilus client code.  But I'm reluctant, not knowing what other dragons lurk elsewhere.
-feralcoder- Can somebody say whether manila 12 has other, harder octopus dependencies?
-feralcoder- Working around the yum dependency wallaby-->nautilus to using octopus isn't much of an option for me, because I'm using kolla to build my containers.  Unless somebody can mention a fix with some assurance it'll work...
</pre>

### Hardware
I'm doing this in my [[Living Room Data Center|Servers: Living Room Data Center]].<br>

[[IT: OpenStack Servers]]<br>
Initially I had planned to use lower-criticality systems for my admin hosts, but even there encountered disk and RAM reliability liabilities.  Now, every OpenStack component lives on some form of HPE Proliant server.

[[bl460c Gen6 Blade|Servers: HP Proliant BL460c Gen6]]: Westmere-based, control nodes.<br>
[[bl460c Gen8 Blade|Servers: HP Proliant BL460c Gen8]]: Ivy-Bridge-based, primary control nodes.<br>
[[dl380p Gen8|Servers: HP Proliant DL380p Gen8]]: Ivy-Bridge-based, compute and storage nodes.<br>


#### Microarchitecture
[[Ivy Bridge|Servers: Ivy Bridge]] - So much cores!<br>
I chose Ivy Bridge for compute and storage nodes because that was one of the last chip lines from Intel which offered very core-dense configurations in "lower-end" server CPUS - dual socket configurations.<br>

[[Westmere|Servers: Nehalem Westmere EP]] - Low power hyperthreading.<br>
I'm using Westmere for control nodes because they have lower power options than Ivy Bridge, and can populate my [[HP blade enclosure|Servers: Blade Enclosure]] very cheaply.<br>

#### Physical Infrastructure
[[Mini Cabinets|Servers: Mini Cabinets]]<br>
[[c7000 Blade Enclosure|Servers: Blade Enclosure]]<br>

