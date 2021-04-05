## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: Kolla-Ansible OpenStack Deployment]]<br>

## HOWTOS
[[IT: HOWTO: Install Kolla-Ansible]]<br>
[[IT: HOWTO: Install Ceph]]<br>

## Local and Pullthru Registries
My Ceph and OpenStack deployment process requires 2 different registry setups:
- Pull-thru Registry, to cache all the upstream containers I use over many hosts and deployments
- Local Registry, which I can push retagged and custom containers to

The local registry allows me to pin container versions where upstream versioning doesn't allow.  For example, Kolla-Ansible containers are versioned only as "Victoria".  I retag these with datestamps and push them locally so that my deployments are predictable and locally sourced.

See [[IT: Kolla Ansible OpenStack Deployment]] for more discussion on the need for local registries.

