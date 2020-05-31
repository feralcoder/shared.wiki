### IMPORTANCE 
Some of my servers are loud by nature.  All of them can be loud under load.   Anything I can do to increase efficiency goes a long way toward keeping them quiet.

Furthermore, all my cooling requirements implicitly require filtering.  My air is greasy, dusty, and full of hair, both fluffy and coarse.  This accumulates quickly and degrades coolers in an increasing feedback of speed and blockage.  Every single system gets filters and fans in front.

My [[mini cabinets (under construction)|Servers: Mini Cabinets]] each have redundant arrays of fans and filters up front, and they take it to another level. All incidental ingress/egress is sealed, and exhaust is pressurized via a silent, or potentially powerful and still quiet, blower.



### COOLING CONSIDERATIONS
Cooling has been a driving concern from the beginning, for everything.  I want the possibility of running a silent machine, and generally for all machines to run quietly.  One reason to use ~~[[Supermicro (sucks)|Servers: Supermicro X9DRx-xx]]~~ for enterprise boards was my perception that it would allow the use of standard PC cases, which would allow large and quiet fans all over...


### CUSTOM CPU COOLERS FOR OPENSTACK
The [[Xeons|Servers: Ivy Bridge]] in the [[Openstack pool servers (under construction)|IAAS: Openstack Pool Servers]], by my selection, are all between 65W and 90W.  I currently run them in [[HP ProLiant Servers|Servers: HP ProLiant]], with stock cooling.  They're sometimes very loud, but can be made "quiet enough" for a home office closet with time-appropriate usage.  They can be made even quieter with the fans and venting of the [[Mini Cabinets (under construction)|Servers: Mini Cabinets]] they live in.

I built custom coolers for the Supermicro motherboard, which is DC ILM, but home case form factor. the CPU ILM's are still datacenter-standard, and getting quiet coolers has been hard.  Some of the large coolers simply cannot be made to fit, due to memory clearance issues.  Once a suitable radiator model was found, I still had to cut fins away to clear the memory.  The mounting brackets also had to be custom-made from scratch for the narrow ILM.

My subsequent pivot to [[HP DL380p's|Servers: HP Proliant DL380p Gen8]] precludes use of these silent coolers, at least without modification of the HP cases.

### CASE COOLING
From the factory with 2x95W CPUs installed, the [[DL380p|Servers: HP Proliant DL380p Gen8]] is very loud on boot, and then reasonably quiet once idling in the OS, but far from silent.  Of course cooling is 100% adequate.

My hope is that I can engineer the cooling in their cabinets so that their own chassis fans can be removed.  This might involve a custom cover shroud to accommodate my silent CPU coolers.  I believe this would requires disabling all graceful heat recoveries, and would resort to abrupt over-temp shutdown.  It would be SI. LENT.

### CABINET AS CASE
[[Mini Cabinets|Servers: Mini Cabinets]]<br>

I've found one of the most important things to do to guarantee quietest operation is to keep everything clean.  The only way to do that is with positive pressure of filtered air.  This is easiest to achieve now by sealing, venting, and filtering at the cabinet level.

Each cabinet will have its own redundant power for fans.  All air flow around servers will be blocked.  The only ingress will be via fans and filters on the front door.  The only egress will be via floor vent, through sealed exhaust port, and potentially fan-vented via exhaust hose.
