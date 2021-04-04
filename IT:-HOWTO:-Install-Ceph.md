## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: Kolla-Ansible OpenStack Deployment]]<br>

## HOWTOS
[[IT: HOWTO: Install Kolla-Ansible]]<br>
[[IT: HOWTO: Setup Docker Registries]]<br>

## HOWTO
### Preface
My Ceph installation is cool by itself, but it's meant to serve as the storage layer for OpenStack.  As such, this HOWTO is written to be used in conjunction with the [[Kolla-Ansible OpenStack Deployment HOWTO|IT: Kolla-Ansible OpenStack Deployment]].  Some requirements for Ceph won't be listed here because they're already outlined there.  I will try to note and refer, though.

### Prerequisites
#### Docker Registry
The OpenStack HOWTO outlines some issues which necessitate having local Docker regisries, and they apply to the Ceph install also.

There is one difference with ceph-ansible, though, that alleviates some of those problems: the ceph-ansible containers are version-tagged at points in time, so it may be sufficient to use only a pull-thru container cache, if you're only deploying Ceph.

#### Docker vs Podman
CentOS 8 doesn't support Docker CE, and the ceph-ansible maintainers take this to heart.  Ansible scripts categorically assume podman on CentOS 8 systems.  Some modification of upstream scripts is required to usse Docker.  These scripts are updated frequently, so be ready to manage and merge...<br>
[[IT: HOWTO: Ceph-Ansible Diffs For Docker]]

#### OpenStack Overlap
Requiremnts already handled in the OpenStack HOWTO include, at least: users, python, ansible, venvs, firewall, sshpass, podman/buildah removal, network bond setup...

I'm using the stack user for both kolla-ansible and ceph-ansible deployments.

#### Inventory
I'm deploying 3 monitor / manager nodes and 5 OSD's.  I'm also deploying Rados Gateway, MetaData Server (for CephFS), and Grafana with Prometheus.

My inventory file (~/CODE/ceph/ceph-ansible/hosts) looks like:
<pre>
[mons]
strange-api        ansible_user=stack ansible_become=true
merlin-api         ansible_user=stack ansible_become=true
gandalf-api        ansible_user=stack ansible_become=true

[osds]
kerrigan-api        ansible_user=stack ansible_become=true
neo-api             ansible_user=stack ansible_become=true
bowman-api          ansible_user=stack ansible_become=true
lawnmowerman-api    ansible_user=stack ansible_become=true
manhattan-api       ansible_user=stack ansible_become=true

[grafana-server]
strange-api        ansible_user=stack ansible_become=true

[mgrs]
strange-api        ansible_user=stack ansible_become=true
merlin-api         ansible_user=stack ansible_become=true
gandalf-api        ansible_user=stack ansible_become=true

[rgws]
strange-api        ansible_user=stack ansible_become=true
merlin-api         ansible_user=stack ansible_become=true
gandalf-api        ansible_user=stack ansible_become=true

[mdss]
strange-api        ansible_user=stack ansible_become=true
merlin-api         ansible_user=stack ansible_become=true
gandalf-api        ansible_user=stack ansible_become=true

[clients]
kerrigan-api        ansible_user=stack ansible_become=true
neo-api             ansible_user=stack ansible_become=true
bowman-api          ansible_user=stack ansible_become=true
lawnmowerman-api    ansible_user=stack ansible_become=true
manhattan-api       ansible_user=stack ansible_become=true
strange-api        ansible_user=stack ansible_become=true
merlin-api         ansible_user=stack ansible_become=true
gandalf-api        ansible_user=stack ansible_become=true
dumbledore         ansible_user=stack ansible_become=true
</pre>

#### Other Ceph Configs
  cp $CEPH_FILE_DIR/ceph-all.yml $CEPH_CHECKOUT_DIR/group_vars/all.yml
  cp $CEPH_FILE_DIR/ceph-site.yml $CEPH_CHECKOUT_DIR/site.yml
  cp $CEPH_FILE_DIR/ceph-mons.yml $CEPH_CHECKOUT_DIR/group_vars/mons.yml
  cp $CEPH_FILE_DIR/ceph-site-docker.yml $CEPH_CHECKOUT_DIR/site-docker.yml

#### Ceph-Ansible Hacks
  cp $CEPH_FILE_DIR/ceph-fetch_image.yml $CEPH_CHECKOUT_DIR/roles/ceph-container-common/tasks/fetch_image.yml
  cp $CEPH_FILE_DIR/ceph-container_binary.yml $CEPH_CHECKOUT_DIR/roles/ceph-facts/tasks/container_binary.yml
  cp $CEPH_FILE_DIR/ceph-docker-prerequisites.yml $CEPH_CHECKOUT_DIR/roles/ceph-container-engine/tasks/pre_requisites/prerequisites.yml

#### OSDs ($CEPH_CHECKOUT_DIR/group_vars/osds.yml)
Right now I've got a single OSD volume in each OSD server.  Each OSD volume consists of a spinning data drive, and an SSD db drive.  It's also possible to specify a WAL drive, but it will default to the DB drive if not provided.  Recommendations I've seen are 4% DB to DATA sizing - I'm doing 240GB vs 4TB, 6%.

I'm using Bluestore, because, duh.  Elimination of the unnecessary filesystem intermediate layer is huge.  And the addition of block-level checksumming is an entirely different category of data reliability.

I'm using LVM OSD's for one reason: predictable device identification.  The other way would be to specify the raw devices, but even my Proliant servers don't give me 100% reliable device naming, and udev still doesn't support renaming the block devices.
<pre>
osd_scenario: lvm
osd_objectstore: bluestore
dmcrypt: false
#devices: []
lvm_volumes:
  - data: OSD_1_data
    data_vg: OSD_1_data
    db: OSD_1_db
    db_vg: OSD_1_db
</pre>
In addition to using LVM for reliable drive identification, I'm also putting the LVM into a gpt partition, rather on the raw disk.  I do this so that my OSD management scripts can easily identify my OSD devices by partition name.

To prepare these devices, I run on each OSD server:
<pre>
# ASSUME BLANK DRIVES
DATA_VG=OSD_1_data   DATA_DEV=/dev/sdX
DB_VG=OSD_1_db       DB_DEV=/dev/sdY

parted --script $DATA_DEV mklabel gpt mkpart primary 1MiB 100% name 1 $DATA_VG set 1 lvm on
pvcreate -y ${DATA_DEV}1; vgcreate -y $VG ${DATA_DEV}1; lvcreate -y -n $DATA_VG -l 100%FREE $VG

parted --script $DB_DEV mklabel gpt mkpart primary 1MiB 100% name 1 $DB_VG 1 lvm on
pvcreate -y ${DB_DEV}1; vgcreate -y $VG ${DB_DEV}1; lvcreate -y -n $DB_VG -l 100%FREE $VG
</pre>

It can be problemating reusing drives, which may already be interracting with the OS.  For example, existing LVM state will already be loaded and activated, even if you haven't done anything with the drives.  It's advised to wipe them before doing the above step.  DD followed by reboot will do the trick.  Or, if you're reinstalling a system with existing OSD's, do this:
<pre>
for VG in $DATA_VG $DB_VG; do
  lvremove -y $VG
  vgremove -y $VG
done
for DEV in $DATA_DEV $DB_DEV; do
  pvremove -y ${DEV}1
  dd bs=1M count=1024 conv=sync if=/dev/zero of=${DEV}1
done
</pre>

## PreDeploy
CEPH_DOCKER_VERSION=master-86da1a4-nautilus-centos-7
VERSION=4.0 # Nautilus
cd $CODE_DIR
git clone https://github.com/ceph/ceph-ansible.git
cd ceph-ansible
git checkout stable-$VERSION
pip install -U pip
pip install -r requirements.txt

## Deploy
ansible-playbook $CEPH_CHECKOUT_DIR/site-docker.yml -i $INVENTORY -e container_package_name=docker-ce

## Ceph / OpenStack Integration
Kolla-Ansible does not immediately install on Ceph, as I've got them configured.

#### Configure /etc/kolla/globals.yml


