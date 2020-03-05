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

I chose poorly, to start.  I went with the SuperMicro X9DRx-xx line of boards.  The specs are great, when they work they're great, but here is why I will never use SuperMicro again:<br>
- Fragile hardware.  More fragile than any home PC board. Believe.<br>
- Memory compatibility stupidity.  Every board is super specific about its compatible memory list, and 'nearly identical' is sure to not work.
- Memory insanity - to fill all slots you need LRDIMMs, but only a couple are listed for each MoBo.
- Dishonest memory claims - Even if you get the correct memory, it may not work.
- Memory inconsistency - every mobo in the family is different WRT which memory they claim to and actually support.

Some examples:
- All of the boards have wafer-thin CPU jacks, which snap with the tiniest leverage.  I broke one, immediately learned my lesson, and then very carefully broke another.  After that the machine won't start.  I was planning to replace these, like with solder and cut cables, but I'm just moving off this platform.
- Since you need LRDIMM's to use the largest DIMMs, and also to use any of the 2nd CPU memory slots on some of these boards, and since those LRDIMM's don't actually work as advertised, start by cutting your max memory in half twice.  I only found one board on which I could theoretically max the memory, and I chose to go with half-max LRDIMMs there (512GB vs 1TB).  On one of my more constrained boards I'm maxed at 128GB vs advertised 512GB.

#### My Second Try: Proliant Gen8
My first in this line is a 380p.  It runs quietly enough without modification, at low power, and I'm considering running this open-case with LFF CPU coolers.

[[Servers: HP Proliant DL380p Gen8]] - Like a bull in ballerina slippers.<br>


### COOLING
Cooling has been a driving concern from the beginning.  One reason to use Supermicro was my perception that it would allow the use of standard PC cases, which would allow large and quiet fans.

The reality has been that while the MoBo FF is home-standard, the CPU ILM's are still datacenter-standard, and getting quiet coolers has been hard.  Some of the large FF coolers simply cannot be made to fit, due to memory clearance issues.  Once a suitable radiator is found, the mounting brackets must be custom-made for the narrow ILM, or if wide ILM some cutting may be required.

[[Servers: Cooling]]
