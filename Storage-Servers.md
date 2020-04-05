Top Level Public Wiki: [[feralcoder shared|Home]]<br>

### PERSONAL, NOT INFRA
I can afford to lose all of my other "infrastructure" systems (looking at you [[IAAS Resource Pool Servers]]), I cannot afford to lose this storage.

While this storage might be exposed to my IAAS services, there should be no dependency in either direction.

### FreeNAS ZFS
Based on Free BSD this is the real ZFS.

I might also build ZFS on CentOS / Ubuntu down the road.  While those would be spun from IAAS, they would then need to stand alone.

### Truly Bulletproof
I only build on ECC-RAM-based systems.

### Hardware Profile
The current iteration is on HP Z600 machines.<br>
I might also soon include the Ivy Bridge servers being spec'd for [[IAAS Resource Pool Servers]].

### Instances
loki<br>
thor<br>
thehulk