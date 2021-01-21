## Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Servers: Supermicro X9DRx xx]]<br>


#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>



Moved From: https://github.com/feralcoder/workstation/wiki/Supermicro-X9DRH-Memory-Shopping)


# RAM
https://www.supermicro.com/support/resources/mem.cfm<br>
TLDR: LRDIMM's REQUIRED to fully populate these boards.  Diff't matches for each board!!!

### SUPERMICRO X9 MOTHERBOARDS SPECIFICALLY:
<b>X9DRD-LF</b>:<br>
https://www.supermicro.com/products/motherboard/Xeon/C600/X9DRD-LF.cfm<br>
https://www.supermicro.com/manuals/motherboard/C606_602/MNL-1488.pdf<br>
<pre>  E-ATX (10.3 x 13 / 26.2 x 33)
  NARROW ILM
  1x16 PCI-E 3.0

  Compatible 32GB LRDIMMs: (max x8)
    1600 1.35V    MEM-DR332L-SL04-LR16	Samsung	M386B4G70DM0-YK04	Samsung	K4B8G0446D-MYK0
*    1866 1.5V     MEM-DR332L-HL01-LR18	Hynix	HMT84GL7AMR4C-RD MC	Hynix	H5TQ8G43AMR
    1866 1.5V     MEM-DR332L-SL02-LR18	Samsung	M386B4G70DM0-CMA4	Samsung	K4B8G0446D-MCMA
    1866 1.5V                           Micron	MT72JSZS4G72LZ-1G9E2C3CE	Micron</pre>



<b>X9DRH-7F</b>:<br>
https://www.supermicro.com/products/motherboard/Xeon/C600/X9DRH-7F.cfm<br>
https://www.supermicro.com/manuals/motherboard/C606_602/MNL-1306.pdf<br>
<pre>
  E-ATX (12.1 x 13 / 30.7 x 33.2)
  NARROW ILM
  1x16 PCI-E 3.0
  6x8 PCI-E 3.0


  Compatible 32GB LRDIMMs: (max x16)
    1333 1.35V    MEM-DR332L-SL01-LR13	Samsung	M386B4G70BM0-YH90	Samsung	K4B8G0446B-MYH9
                                    	Micron	MT72KSZS4G72LZ-1G4D1A5	Micron	-	-	4	RoHS	Low Profile
*    1600 1.35V    MEM-DR332L-SL03-LR16	Samsung	M386B4G70DM0-YK03	Samsung	K4B8G0446D-MYK0
    1600 1.35V    MEM-DR332L-SL04-LR16	Samsung	M386B4G70DM0-YK04	Samsung	K4B8G0446D-MYK0
    1866 1.5V     MEM-DR332L-HL01-LR18	Hynix	HMT84GL7AMR4C-RD MC	Hynix	H5TQ8G43AMR
    1866 1.5V     MEM-DR332L-SL02-LR18	Samsung	M386B4G70DM0-CMA4	Samsung	K4B8G0446D-MCMA
</pre>


<b>X9DRL-3F</b>:<br>
https://www.supermicro.com/products/motherboard/Xeon/C600/X9DRL-3F.cfm<br>
https://www.supermicro.com/manuals/motherboard/C606_602/MNL-1298.pdf
<pre>
  ATX (12 x 10 / 30.48 x 25.4)
  SQUARE ILM
  3x8 PCI-E 3.0
  1x4 PCI-E 2.0, 1x1 PCI-E 2.0
  1x PCI

  Compatible 32GB LRDIMMs: (max x8)
    1600 1.35V    MEM-DR332L-SL04-LR16	Samsung	M386B4G70DM0-YK04	Samsung	K4B8G0446D-MYK0
</pre>

<b>X9DRL-IF</b>:<br>
https://www.supermicro.com/products/motherboard/Xeon/C600/X9DRL-iF.cfm<br>
https://www.supermicro.com/manuals/motherboard/C606_602/MNL-1298.pdf<br>
<pre>
  ATX (12 x 10 / 30.48 x 25.4)
  SQUARE ILM
  3x8 PCI-E 3.0
  1x4 PCI-E 2.0, 1x1 PCI-E 2.0
  1x PCI

  Compatible 32GB LRDIMMs: (max x8)
    1600 1.35V    MEM-DR332L-SL04-LR16	Samsung	M386B4G70DM0-YK04	Samsung	K4B8G0446D-MYK0
</pre>



# Shopping

Memory guide for X9 DP MoBos:<br/>
https://www.supermicro.com/support/resources/memory/X9_DP_memory_config_socket_R.pdf<br>
https://www.supermicro.com/support/resources/mem.cfm<br>
TLDR: LRDIMM's REQUIRED to fully populate these boards.  Diff't matches for each board!!!


Bowman: X9DRH-7H:<br/>
16 Slots
Max (Octal Rank LRDIMM DDR3): 64GBx16 = 512GB<br/>
64GB(1024GB) >= $400($6400)<br/>
32GB(512GB) = $40($640)

32: $66 (MT72KSZS4G72LZ-1G4D1A5)<br/>
https://www.allhdd.com/memory/pc3-10600/32gb/micron-mt72kszs4g72lz-1g4d1a5-nbp/<br/>
32: $50 (M386B4G70BM0-YH90, M386B4G70DM0-YK03)<br/>
https://www.ebay.com/itm/M386B4G70BM0-YH90Q-Samsung-32GB-4Rx4-DDR3-PC3L-10600L-1333MHz-LV-LR-MEMORY-RAM/293170267787?hash=item44424f468b:g:KEEAAOSwM~ddknGj<br/>
32: $40: https://www.ebay.com/itm/HP-Samsung-32GB-4Rx4-PC3L-10600L-DDR3-1333-ECC-REG-Server-RAM-M386B4G70BM0-YH90/143412048220?hash=item216406315c:g:R~oAAOSwSNddpcqc<br/>