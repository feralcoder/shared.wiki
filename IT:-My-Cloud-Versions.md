## Up Links
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Living Room Data Center|Servers: Living Room Data Center]]<br>
[[IT: My Private Cloud]]<br>
[[IT: Kolla Ansible OpenStack Deployment]]<br>


## HOWTO Do It Yourself
[[Kolla-Ansible OpenStack Deployment|IT: Kolla-Ansible OpenStack Deployment]]<br>
[[HOWTO: Install Kolla-Ansible|IT: HOWTO: Install Kolla-Ansible]]<br>
[[HOWTO: Setup Docker Registries For OpenStack|IT: HOWTO: Setup Docker Registries For OpenStack]]<br>
[[HOWTO: Kolla-Ansible Container Management|IT: HOWTO: Kolla-Ansible Container Management]]<br>
[[HOWTO: Setup Octavia LBAAS|IT: HOWTO: Setup Octavia LBAAS]]<br>
[[HOWTO: Install Ceph|IT: HOWTO: Install Ceph]]<br>


### Component Versioning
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


### Bottom Line
(Assuming I use CentOS 8):<br>
Wallaby not an option - Wallaby:Manila needs Octopus, but can't be built with Octopus client libs.<br>
Victoria:Nautilus is my only option.

### Asked On #openstack-manila IRC
<pre>
-feralcoder- I'm having an issue with Manila in Wallaby on CentOS stream8.  It seems manila 12 was written against ceph octopus client code, but CentOS stream8's wallaby yum repo requires the ceph-nautilus repo.
-feralcoder- The specific problem I encountered is in drivers/cephfs/driver.py:
-feralcoder- def rados_command(rados_client, prefix=None, args=None, json_obj=False, target=('mon-mgr', )):
-feralcoder- The target 'mon-mgr' isn't valid in ceph_argparse.py's send_command from nautilus, it was added in octopus.
-feralcoder- Looking at the code, it seems like I can just change the target to 'mgr' and make this one call work with nautilus client code.  But I'm reluctant, not knowing what other dragons lurk elsewhere.
-feralcoder- Can somebody say whether manila 12 has other, harder octopus dependencies?
-feralcoder- Working around the yum dependency wallaby-->nautilus to using octopus isn't much of an option for me, because I'm using kolla to build my containers.  Unless somebody can mention a fix with some assurance it'll work...
</pre>
