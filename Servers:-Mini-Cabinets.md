Top Level Public Wiki: [[feralcoder shared|Home]]<br>
Top level for IAAS, networking, compute, and storage hardware [[Feralcoder IT|IT]]<br>

### [[Infrastructure as a Service]] (under construction)
A bunch of HP gear supporting my openstack will live within.<br>
[[IAAS: Openstack Pool Servers]] (under construction)<br>
[[IAAS: Openstack Controllers]] (under construction)

### [[Storage Servers (under construction)|Servers: Storage]]
I may eventually house ZFS storage servers and their external enclosures within.<br>
[[External Storage Chassis (under construction)|Servers: External Storage]]<br>

### [[CABINETS REQUIRED (under construction)|Servers: Mini Cabinets]]
Now that we're committed to datacenter servers, the only way to do this is with mini cabinets.  It brings many advantages, but has a setup hump...<br>

### [[AIR FLOW (under construction)|Servers: Cooling]]
These servers are loud by nature.  My house is dusty, greasy, and hairy, both fluffy and coarse.  Those machines, with their high speed and small fans and sinks, are perfect accumulators for grime blockage, decreasing their efficiency and increasing their speed and noise.  So my solution needs to accomplish a few main things:
* filter all air into the system;
* assist airflow to decrease required operating speed of the server fans;
* the above basically require control of airflow, in terms of blocking and tunneling;

Going DC-grade gives us everything else we want.  Noise is the only consideration now.  The chosen cabinets will be sealed with 6 120mm fans on the front.  All air passage through the cabinet will be sealed and directed through wind tunnels.  The Proliant servers will slide in and out of these sealed tunnels, and drive arrays will fit in them tightly.

Immediately, this arrangement will result in cooler and quieter operation on all devices.

Additionally it will allow for open-case operation of the Proliant servers, usage of my custom narrow-ILM LFF CPU coolers, and removal of the array of small, loud hotplug system fans. I think this will work on the first try, and silently enough (in the closet), without any further modifications.

### NETWORK
Deliver 3 physical BCD's to the racks:
- IPMI - 192.168.1.X / 24 - orange
- IAAS - 192.168.127.X / 24 - yellow
- Services - 10.X.X.X / 8 - white (VLANS)
No need for managed switches yet, personally...

### POWER

### VENTING
All venting on the cabinets will be sealed, save for the bottom rear exit in the bottom rack.  The cabinet stack will sit on a venting platform, with internal or external fan and hose to outside.

### JERKY DRYING RACK
Warmed, filtered air.  A hundred fans.  What technology wants is sometimes very clear.

