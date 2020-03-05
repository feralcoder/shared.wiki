### Top Level: [[feralcoder shared|Home]]

<pre>
, but avoided rack-mount servers for noise reasons.  These actually run fairly quietly when driven at lowest power.  They use the narrow ILM CPU cooler form factor which I already hacked out for the SuperMicros - if/when lower noise is desired I might run the cases open and put my own large FF coolers on.  Est 4U required?
</pre>



### MISSION / REQUIREMENTS
Design a generally useful DIY reference architecture which is suitable to any environment.  To do this it must be:
- Enterprise-grade hardware WRT containerization, virtualization, and OOB support;
- Silent without much extra modification;
- Core dense primarily, memory expansive secondarily;

Implicit in "generally useful" is "to anybody".  This build should sit in the sweet spot where prices have fallen considerably to age, yet performance is still much greater than all of the cheaper options.  In 2020 Ivy Bridge Xeon is the clear winner in this regard.

Also to be "generally useful" the server units must be ready to connect to external SAS chassis.  A 'very nice' in this bucket would be to build ZFS hosts from MAAS / Terraform / Openstack to operate arrays from FreeNAS.

### DESIGN DECISIONS

#### Microarchitecture
I chose Ivy Bridge because that was the last chip line from Intel which offered very core-dense configurations in "lower-end" server CPUS - dual socket configurations.  An example of this sweet spot: the next chip family, Haswell, only offered this level of density in quad-socket-capable CPUs, some priced in tens of $K's at release.  The dual-socket-class Ivy Bridges released at a couple $K.

[[Servers: Ivy Bridge]] - So much cores!<br>

#### SERVER PLATFORM
[[Servers: Supermicro X9DRx-xx]] - This was a mistake.<br>


#### My Second Try: Proliant Gen8
My first in this line is a 380p.  It runs quietly enough without modification, at low power, and I'm considering running this open-case with LFF CPU coolers.

[[Servers: HP Proliant DL380p Gen8]] - Like a bull in ballerina slippers.<br>


### COOLING
Cooling has been a driving concern from the beginning.  One reason to use Supermicro was my perception that it would allow the use of standard PC cases, which would allow large and quiet fans.

The reality has been that while the MoBo FF is home-standard, the CPU ILM's are still datacenter-standard, and getting quiet coolers has been hard.  Some of the large FF coolers simply cannot be made to fit, due to memory clearance issues.  Once a suitable radiator is found, the mounting brackets must be custom-made for the narrow ILM, or if wide ILM some cutting may be required.

[[Servers: Cooling]]
