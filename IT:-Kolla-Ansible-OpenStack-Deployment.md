## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>


## [[IT: My Private Cloud]]<br>
I'm building on enterprise servers and network, with an entirely production mindset.  As much as is possible in my living room.  I've hijacked 240V power from the kitchen stove for this, with redundant power from 2 other house circuits.

## History
#### Abandoned: OpenStack On OpenStack
I started with OOO before turning to Kolla-Ansible to manage my deployment.  OOO uses a template system to drive Puppet, to drive Ansible, to build an Undercloud, to build the Overcloud.  There are compelling reasons to want to drive via templates, or to start with a minimal stack Undercloud, then use that to bootstrap the full OpenStack Overcloud.  But the problems were way too many, and the upstream breakages came way too frequently.  These weren't 'Cliff Problems', because frequently I'd lose days hacking around something only to discover that problem resolved a week later in the upstream code.  OOO was also too difficult to troubleshoot, as the Ansible, Puppet, and Kolla systems were driven by a whole extra layer of templating and command output management.

As the Kolla-Ansible project members point out and I wholeheartedly agree with in this case, it's folley to try to simplify deployment of a complicated system of systems by using that same system to deploy itself.

I learned a bit about OpenStack in the months I spent working with OOO.  But most of my lessons were around how to work with OOO itself - worthless experience after abandoning this approach.

#### Kolla-Ansible Is The Way
I spent months working through OOO without ever deploying a working stack.  I spent days on Kolla-Ansible before I had a working stack.  It's not perfect, it's just as dynamic as the OOO project, with upstream breakages and documentation gaps, but resolving these is so much more straightforward.  I continue to layer increasing complexity, so I continue rebuilding and working through issues.  This blog post captures a point-in-time that is _nearly_ production-worthy.  Most notably I'm missing LBAAS, Octavia, and that deserves a whole post of its own.

Kolla is both a container lifecycle management system, and a community building tools around that system.  Generally, Kolla takes upstream OpenStack code and builds Docker images from that.  You can use Kolla-Ansible to pull these built containers to your system, or you can use Kolla to build custom versions for yourself.  You can then use Kolla-Ansible to manage the lifecycle of your stack, and use Kolla directly for deeper control of container configurations.

#### The Future: More Kolla
Currently I'm building my server and network environment before starting the Kolla-Ansible deployment.  The larger Kolla project also maintains Koyobe (Kolla-on-Bifrost).  Bifrost is a baremetal and network provisioning system, and given my good experience with Kolla-Ansible, I expect Koyobe to be a good way to provision from scratch.

#### Right Now
I'm deploying OpenStack Victoria, on top of Ceph Nautilus.<br>


## My Infrastructure
#### Local Docker Registries
It's highly advisable to set up a local Docker pull-thru registry, so you're only pulling each container once, however many hosts you deploy to, and however many times you redeploy.

I've got reasons to build my own Kolla containers, so I need a local Docker registry to push them to.  Even without custom containers, you'd benefit from setting up a local Docker Registry to push to:
- Kolla containers are only versioned by OpenStack release, ie 'victoria', 'ussuri', etc.
- Kolla maintainers push updates daily.
- Kolla-Ansible plus Docker has no mechanism to pull what's in the pull-thru registry without checking upstream for updates.

To achieve "version-pinning", I do something like this:
- Use kolla-ansible to pull the default kolla/*:victoria images
    - This can be configured to automatically pull source and build local containers, too.
- I iterate over all images in my pull-thru cache:
    - Retag each to my local repo, with a datestamped tag, eg: http://192.168.127.220/feralcoder/centos-binary-haproxy/feralcoder-20210403
    - Push to my local registry
- I reconfigure kolla-ansible to use my local registry with my pinned version
    - Build
    - Build
    - Build

Since you can't push packages to a pull-thru registry, you'll need 2 Docker registries to do version pinning.<br>
Here is my docker registry setup process: [[IT: Docker Registries]].

#### Custom Containers
I build custom containers, for a few reasons:<br>
- Binary containers don't always come ready to support other optional components.
    - The horizon dashboard isn't built with templates to support the magnum container manager, leaving you with CLI but no GUI control on your Kubernetes clusters.
- It's nice to have the code local to investigate things.
- I still don't have Octavia running, and I believe the fix will involve some customization of the Octavia container.

#### Ceph
Kolla-Ansible used to also deploy Ceph.  This is no longer the case.<br>
I'm using ceph-ansible to deploy ceph.  There are some mismatced configurations to resolve before this layering works.

#### Network
I'm using a NIC per network to achieve isolation.  Since my servers have differently named interfaces (combination of dl380p G8's, bl460c G6's, and bl460c G8's), I've created consistently named bonds on every server.  Each bond has only one NIC in it, but it gives me a single naming scheme to deploy onto.

## HOWTO
### Pre Install Requirements
#### Hostnames
Your API network must be configured on all hosts.  In addition, your hostname must resolve to this IP.  This creates a problem if you access the hosts from a different network, like the Control Plane, and their names point to this other network.
For Example: My hosts all have names pointing to their ControlPlane IPs on 192.168.127.X.  They are all configured this way in /etc/hosts.  I need for this naming scheme to continue, because I boot these hosts to an administrative partition which isn't configured on the API Network, and I expect them to still be able to reach each other in this state.  But the kolla-ansible installer looks up each host's hostname and checks that it resolves to its own IP on the API Network.  

To deal with this, I change each host's own hostname to xxx-api.feralcoder.org before installation, and all hosts have each others' api names in /etc/hosts also.  

<pre>
/etc/hosts:
...
172.17.0.218      yoda-api.feralcoder.org yoda-api
192.168.127.218   yoda.feralcoder.org yoda
172.17.0.220      dumbledore-api.feralcoder.org dumbledore-api
192.168.127.220   dumbledore.feralcoder.org dumbledore
172.17.0.222      luke-api.feralcoder.org luke-api
192.168.127.222   luke.feralcoder.org luke
172.17.0.224      ben-api.feralcoder.org ben-api
192.168.127.224   ben.feralcoder.org ben
...
</pre>

Be aware that on CentOS 8 hostname changes don't stick the way they used to - it's not sufficient to run 'hostname xxx.yyy.zzz' or edit /etc/hostname anymore.  Now you must run "hostnamectl set-hostname xxx.yyy.zzz".
<pre>
hostnamectl set-hostname merlin-api.feralcoder.org
</pre>

#### Inventory
My setup has hosts configured like this in inventory:<br>

<pre>
[control]
strange-api         ansible_user=stack ansible_password=s3cr3t ansible_become=true
...

[compute]
kerrigan-api        ansible_user=stack ansible_password=s3cr3t ansible_become=true
...

[deployment]
localhost           ansible_connection=local become=true
</pre>

I have 3 control nodes for HA, and 5 compute nodes.  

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

### Install Prerequisites
On your ansible controller, set up your deployment environment:
<pre>
sudo dnf -y install python3-devel libffi-devel gcc openssl-devel python3-libselinux
mkdir -p ~/CODE/venvs/kolla-ansible
python3 -m venv ~/CODE/venvs/kolla-ansible
source ~/CODE/venvs/kolla-ansible/bin/activate 
pip install -U pip
pip install 'ansible=2.9'

pip install kolla-ansible
sudo mkdir -p /etc/kolla
sudo chown $USER:$USER /etc/kolla
cp -r ~/CODE/venvs/kolla-ansible/share/kolla-ansible/etc_examples/kolla/* /etc/kolla

# Install sshpass for ansible to use
sudo dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
sudo dnf -y install sshpass
sudo dnf config-manager --set-disabled epel-modular epel

# Place your customized globals.yml file in /etc/kolla (see below for my own details)
</pre>

### Ansible Configuration
Set up /etc/ansible/ansible.cfg, or ~/ansible.cfg
<pre>
[defaults]
host_key_checking=False
pipelining=True
forks=10
</pre>

#### Docker vs Podman
I had problems with podman, so I'm using docker.  The problem is, kolla-ansible assumes podman for CentOS 8, and some local mods on kolla-ansible code is needed.

On all stack hosts run:
<pre>
sudo dnf -y erase buildah podman
</pre>

#### Place Octavia Certs


#### Install Ceph



### Installation
Random passwords can be generated by running kolla-genpwd.  Then, passwords may be set as desired by editing /etc/...

</pre>
kolla-genpwd
</pre>

