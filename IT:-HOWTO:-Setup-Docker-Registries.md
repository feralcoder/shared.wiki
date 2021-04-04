## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: Kolla-Ansible OpenStack Deployment]]<br>

## HOWTOS
[[IT: HOWTO: Install Kolla-Ansible]]<br>
[[IT: HOWTO: Install Ceph]]<br>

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

