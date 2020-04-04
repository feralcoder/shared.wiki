### [[Resource Pool Servers]]

### COOLING CONSIDERATIONS
Cooling has been a driving concern from the beginning.  I want the possibility of running a silent machine, and generally for all machines to run quietly.  One reason to use ~~[[Supermicro (sucks)|Servers: Supermicro X9DRx-xx]]~~ was my perception that it would allow the use of standard PC cases, which would allow large and quiet fans all over...

### CPU COOLERS
The reality has been that while the Supermicro motherboard form factor is home-standard, the CPU ILM's are still datacenter-standard, and getting quiet coolers has been hard.  Some of the large coolers simply cannot be made to fit, due to memory clearance issues.  Once a suitable radiator model was found, I still had to cut fins away to clear the memory.  The mounting brackets also had to be custom-made from scratch for the narrow ILM.

My subsequent pivot to [[HP DL380p's|Servers: HP Proliant DL380p Gen8]] precludes use of these silent coolers, at least without modification...

### CASE COOLING
From the factory with 2x95W CPUs installed, the [[DL380p|Servers: HP Proliant DL380p Gen8]] is very loud on boot, and then reasonably quiet once idling in the OS, but far from silent.  Of course cooling is 100% adequate.

My hope is that I can engineer the cooling in their cabinets so that their own chassis fans can be removed.  This might involve a custom cover shroud to accommodate my silent CPU coolers.  I believe this would requires disabling all graceful heat recoveries, and would resort to abrupt over-temp shutdown.  It would be SI. LENT.

### CABINET AS CASE
[[Mini Cabinets|Servers: Mini Cabinets]]<br>

I've found one of the most important things to do to guarantee quietest operation is to keep everything clean.  The only way to do that is with positive pressure of filtered air.  This is easiest to achieve now by sealing, venting, and filtering at the cabinet level.

Each cabinet will have its own redundant power for fans.  All air flow around servers will be blocked.  The only ingress will be via fans and filters on the front door.  The only egress will be via floor vent, through sealed exhaust port, and potentially fan-vented via exhaust hose.
