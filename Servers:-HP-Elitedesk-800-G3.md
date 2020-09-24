## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>


## Where Used
~~[[IAAS: Openstack Undercloud Servers|IAAS: Openstack Servers]]~~ - Nope.  ECC and hardware RAID required.<br>

## The Goods
I originally spec'd the Elitedesk 800 G3 for the Undercloud for these reasons:
- Designed for low power, based on Kaby Lake
- Small form factor, minimal video onboard
- Excellent case design

Other details:
- NON-ECC RAM: not appropriate for storage nodes, some controller elements may even be risky...
- ONE NIC: And Intel miltu-port cards don't work.  Need i250-T1 single-port cards, exactly.
- 4 PCI-E slots.  All 4 for NICs?
- 64GB Max RAM: 4x16GB DDR4

CPU Options:
- i5-7500T: 35W TDP