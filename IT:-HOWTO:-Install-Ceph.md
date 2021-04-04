## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: Kolla-Ansible OpenStack Deployment]]<br>

## HOWTOS
[[IT: HOWTO: Install Kolla-Ansible]]<br>
[[IT: HOWTO: Setup Docker Registries]]<br>

## HOWTO
### blah
#### blah

#### Users
Before installation I add a stack user on every host and grant passwordless sudo and keyless ssh from my ansible controller node to the stack user others.  The ansible controller uses my own user name, and it's this user's keypair I use for passwordless access to the stack user across the fleet.
<pre>
ADMIN_KEY=`cat ~/.ssh/id_rsa.pub`
ssh root@yoda "echo 'stack ALL=(root) NOPASSWD:ALL' > /etc/sudoers.d/stack"
ssh stack@yoda "ssh-keygen -P '' -t rsa -f ~/.ssh/id_rsa"
ssh stack@yoda "echo '$ADMIN_KEY' >> ~/.ssh/authorized_keys && chmod 644 ~/.ssh/authorized_keys"
</pre>

#### Network
##### Asymmetric Routing
If you're building with network isolation then it's possible you'll run into asymmetric routing issues.  CentOS 8, by default, drops return packets if they egress a different interface than ingress.

For example: All your stack networks live on the same switch, and your switch has IP's on multiple of those networks.  If that switch does your routing then it may send directly to any of your stack's networks.  Let's say you connect from your desktop machine, on a network completely disconnected from the stack, to an interface on the control plane.  If the default route for your stack hosts isn't via a gateway on the control plane network, then return packets will ingress on control plane and egress on a different interface.

One way to avoid this would be to make sure your switch only has a router IP on one subnet, the same which the stack hosts use for their default route.

Another way would be to set up routing rules on the router to send traffic only via one subnet, even if directly connected to the destination network.  This assumes you've got enterprise-grade network gear.

Another way is to turn off reverse path filter on all hosts:
<pre>
sed -i 's/.*net.ipv4.conf.all.rp_filter.*/net.ipv4.conf.all.rp_filter=0/g' /etc/sysctl.conf   ||   echo net.ipv4.conf.all.rp_filter=0 >> /etc/sysctl.conf
</pre>



##### Bonds
I create bonds on my interfaces to enable consistent naming across the nodes.  This allows me to have a simple globals.yml to drive kolla-ansible:
<pre>
network_interface: "bond1"
neutron_external_interface: "bond2"
api_interface: "bond3"
storage_interface: "bond4"
swift_storage_interface: "bond4"
tunnel_interface: "bond6"
</pre>
Notice there's no bond5.  This is my storage management network, and isn't seen by kolla-ansible.  It is referenced in my ceph-ansible configs.

Modprobe must be configured to load bonding module for these bonds:
<pre>
# cat  /etc/modprobe.d/bond.conf

alias bond1 bonding
options bond1 mode=balance-rr
alias bond2 bonding
options bond2 mode=balance-rr
alias bond3 bonding
options bond3 mode=balance-rr
alias bond4 bonding
options bond4 mode=balance-rr
alias bond5 bonding
options bond5 mode=balance-rr
alias bond6 bonding
options bond6 mode=balance-rr
</pre>

My bond setup on each host looks something like this:
<pre>
# cd /etc/sysconfig/network-scripts && cat ifcfg-bond1 ifcfg-ens5f0

BONDING_MASTER=yes
BONDING_OPTS='mode=0 miimon=100'
BOOTPROTO=none
BROWSER_ONLY=no
DEFROUTE=yes
DEVICE=bond1
DNS1=8.8.8.8
GATEWAY=192.168.127.241
IPADDR=192.168.127.214
IPV4_FAILURE_FATAL=no
NAME=bond1
ONBOOT=yes
PREFIX=24
PROXY_METHOD=none
TYPE=BOND
UUID=6d0a6acc-b984-4c2d-b4df-ab23d479413a

BOOTPROTO=none
DEVICE=ens5f0
MASTER=bond5
NAME=ens5f0
ONBOOT=yes
SLAVE=yes
TYPE=Ethernet
</pre>

To activate each bond, run:
<pre>
ifdown ens5f0
ifup bond1
</pre>

##### Disable Firewall
Before you go to production, you really should figure out exactly which allowances you need and configure them in your firewall.

Until I do that, I'm doing this on all stack hosts:
<pre>
systemctl disable firewalld
systemctl stop firewalld
</pre>

