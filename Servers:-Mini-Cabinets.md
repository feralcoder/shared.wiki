## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>

## Tasking
#### Openstack
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>
[[IAAS: Openstack Undercloud Servers]]<br>
[[IAAS: Openstack Overcloud Servers]]

#### ZFS Storage
[[Servers: Storage]]<br>
I may eventually house ZFS storage servers and their external enclosures within.<br>
[[External Storage Chassis (under construction)|Servers: External Storage Chassis]]<br>

## Cabinets Required
Now that we're committed to datacenter servers, the only way to do this is with mini cabinets.  It brings many advantages, but has a setup hump...<br>

Cabinets are required for other things.  The choice of datacenter servers brings a lot of noise, which will need to be managed in the following ways.

#### AIR FLOW
This cabinet filters, controls, and pressurizes air, nearly silently.  This goes a long way to address most of my [[cooling (under construction)|Servers: Cooling]] issues.

The chosen cabinets are sealed with 6 120mm fans on the front.  All air passage through the cabinet will be sealed and directed through wind tunnels.  The Proliant servers will slide in and out of these sealed tunnels, and drive arrays will fit in them tightly.

Immediately, this arrangement will result in cooler and quieter operation on all devices.

Additionally it will allow for open-case operation of the Proliant servers, usage of my custom narrow-ILM LFF CPU coolers, and removal of the array of small, loud hotplug system fans. I think this will work on the first try, and silently enough (in the closet), without any further modifications.

#### POWER
Insufficient.  Problematic.

#### VENTING
All venting on the cabinets is sealed, save for the bottom rear exit in the bottom rack.  The cabinet stack sits on a venting platform, with venting hose and barrel fan to outside.



#### NETWORK
Deliver 3 physical BCD's to the racks:
- IPMI - 192.168.1.X / 24 - orange
- IAAS - 192.168.127.X / 24 - yellow
- Services - 10.X.X.X / 8 - white (VLANS)
No need for managed switches yet, personally...


### JERKY DRYING RACK
Warmed, filtered air.  A hundred fans.  What technology wants is sometimes very clear.

