Top Level Public Wiki: [[feralcoder shared|Home]]<br>
One Level Up: [[Infrastructure as a Service]]<br>
[[IAAS: Openstack Pool Servers]]

# Controller Hardware
The controllers have relaxed requirements from the [[IAAS: Openstack Pool Servers]].  They don't need the same level of OOB management, and they don't need nearly as many cores or as much RAM.

As such, I've spec'd HP Elitedesk 800 G3 for this task, for these reasons:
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