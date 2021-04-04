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
#### Docker vs Podman
CentOS 8 doesn't support Docker CE, and the ceph-ansible maintainers take this to heart.  Ansible scripts categorically assume podman on CentOS 8 systems.  Some modification of upstream scripts is required to usse Docker.  These scripts are updated frequently, so be ready to manage and merge...<br>
[[IT: HOWTO: Ceph-Ansible Diffs For Docker]]
