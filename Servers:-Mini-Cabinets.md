#### Up-Links
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>

### Related
[[Living Room Data Center|Servers: Living Room Data Center]]<br>
[[My Private Cloud|IT: My Private Cloud]]<br>
[[Server Cabinets|Servers: Mini Cabinets]]<br>
[[Blade Enclosure|Servers: Blade Enclosure]]<br>
[[OpenStack Servers|IT: OpenStack Servers]]<br>

## Cabinets Required
Now that I'm committed to datacenter servers, the only way to do this is with mini cabinets.  It brings many advantages, but has a setup hump...<br>

Cabinets are required for other things.  The choice of datacenter servers brings a lot of noise, which will need to be managed in the following ways.

#### Air Flow
This cabinet filters, controls, and pressurizes air, very quietly.  This goes a long way to quiet the servers internal fans, and keep them clean and quiet over the long run.

The cabinets are sealed, with 6 120mm fans on the front.  All air passage through the cabinet is sealed and directed through the servers.

#### Power
All servers and network gear are on redundant power.  The primary circuit is run from my kitchen stove.  The backup circuit is the kitchen appliance circuit, which only draws if the primary fails.  I could survive a failure of either circuit, but I have a lot of headroom on the 240V stove circuit.

I've chosen the lowest power CPUs available, at 65W each.


## Network
This is the hairiest part of the cabinet logistics.  Without serious cable management, there would be no way to slide servers in and out without cables getting chopped up between servers and rails.  Every network change is an ordeal.

Better to overprovision ahead of time, then manage everything logically.  Which is what I did, but I'm already using all of the provisioned networks - 7 per server.

The network gear is HPE ProCurve, also with redundant power.


## Future Work

#### Jerky Drying Rack
Warmed, filtered air.  A hundred fans.  What technology wants is sometimes very clear.

