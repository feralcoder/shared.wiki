## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>
[[Servers: HP BLC7000 Blade Enclosure]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
[[(private) Server Management: dl380p Gen8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management:-dl380p-Gen8-Management]]<br>

#### Related
[[Servers: HP Proliant BL460c Gen6 Firmware and Utilities]]<br>
[[Servers: HP Proliant DL380p Gen8 Firmware and Utilities]]<br>

# Server Update Status
[[(private) Server Management: dl380p G8 System Update Status|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-dl380p-G8-System-Update-Status]]

# Upstream Resources


# Basics

# Docs
Setup and Installation Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c00698286

Maintenance and Service Guide<br>
https://internal.support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=emr_na-c03275586<br>

Document List<br>
https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=a00027697en_us<br>
Option Parts<br>
https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=emr_na-c01735882<br>
Spare Parts<br>
https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=emr_na-c00804504<br>

Cisco Catalyst 3020 (WS-CBS3020-HBQ) Setup Guide<br>
https://www.cisco.com/c/en/us/td/docs/switches/blades/3020/hardware/quick/guide/3020GSG2.html<br>
Cisco Catalyst 3020 Installation Guide<br>
https://www.manualslib.com/download/28096/Cisco-Ie-3000-Series.html<br>
Cisco Catalyst 3020 Configuration Manual<br>
https://www.manualslib.com/manual/414324/Cisco-3020-Cisco-Catalyst-Blade-Switch.html<br>
Cisco Catalyst 3020 Command Reference<br>
https://www.manualslib.com/manual/414334/Cisco-3020-Cisco-Catalyst-Blade-Switch.html<br>

Cisco Catalyst 3020 HP BladeSystem Integrated Manager for Linux<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_5c563ac395d4447096b578494e#tab-history<br>
Cisco Catalyst 3020 Firmware Upgrade v15.02.SE11 (ONLY WINDOWS!!)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_39438d879f584f4dbebaeb8a4b
Cisco Catalyst 3020 Management Utilities for Linux v12.2(25)SEF1 (2006-08-21)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_fc5bd85dd27f45508a3e4460ab#tab-history<br>

Virtual Connect v4.85 Setup and Installation Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=a00102212en_us<br>
Virtual Connect for c-Class BladeSystem UserGuide Version 4.85<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=a00102211en_us<br>
Virtual Connect Manager v4.85 CLI User Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=a00102213en_us<br>
Virtual Connect Firmware Upgrade Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c02885443<br>

Virtual Connect Support Utility v1.9.1<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c03926582<br>

Virtual Connect Multi-Enclosure Stacking Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c02102153<br>

Virtual Connect Flex-10 Migration Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=a00094341en_us<br>
Virtual Connect Gigabit Migration Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c03885329<br>

#### Cookbooks
Virtual Connect 1Gb Ethernet Cookbook<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c01990371<br>
HP Virtual Connect FlexFabric Cookbook<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c02616817<br>
Virtual Connect FCoE Cookbook<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c03808925<br>
Virtual Connect Fiber Channel Cookbook<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c01702940<br>
Virtual Connect iSCSI Cookbook<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c02533991<br>



#### OTHER COMPONENTS, NOT MINE

1:10Gb BL-c Switch Application Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c01055391<br>
1:10Gb BL-c Switch Installation Instructions<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c01055384<br>

10Gb BL-c Switch Application Guide<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c01096673<br>
10Gb BL-c Switch Installation Instructions<br>
https://support.hpe.com/hpesc/public/docDisplay?docId=c01096507<br>




## Checklist
#### Very First
#### Update Firmwares
See firmware update section below to update these:
- HP Online Administrator
- Blade Firmwares
- VC Firmwares


## FETCH THESE
HPE Smart Update Manager found on HPE Service Pack for ProLiant (SPP)

## Firmware
### Onboard Administrator
Current Version: 4.96 (2020-10-05)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_361e4960991440bf9477444e42<br>
Filename: firmware-oa-4.96-1.1.x86_64.rpm<br>
SHA-256: 962545f29b31431670f2053f2f9ca00ccacf3f483e41401bc00d18b372867aa4<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c00705292<br>
CLI User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00069672en_us<br>

Firmware Installation
<pre>
sh cpxxxxxx.scexe -target <netAddress> -user <username> -passwd <password> [-s[ilent]] [-f[orce]] [-logdir <path>]
</pre>

### Virtual Connect Fabrics

Current Version: 4.85 (2020-07-22)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_509893f2521f4f4595773fa96f#tab3<br>
Filename: firmware-vceth-4.85-1.1.x86_64.rpm<br>
SHA-256: 4a15e0a68515fcdc5ddca53e1d627aadc4a13fe8fcb2233839dc74a95c7d3855<br>
Setup and Installation Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00102212en_us<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00102211en_us<br>
Firmware Upgrade Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c02885443<br>
Support Utility v1.9.1: https://support.hpe.com/hpesc/public/docDisplay?docId=c03926582<br>



#### Firmware Installation
Installation can be done in one of two ways:
- In conjunction with the Smart Update Manager found on the SPP, the component can be used to deploy the firmware to the HPE BladeSystem c-Class Virtual Connect module.
- Firmware extracted from the component can be deployed using the Virtual Connect Support Utility for the HPE BladeSystem c-Class Virtual Connect modules.

Smart Update Manager and SPP:
- Extract the contents of the SPP ISO, locate the directory, /usb, and run the hpusbkey.exe file.
- Place the SPP on a USB key using the USB Key Utility
- Place this version of the Virtual Connect firmware component in the directory, /hp/swpackages on the USB key.
- Place the USB key in a system which is on the same network as the HPE BladeSystem c-Class Virtual Connect module to be updated.
- Run “launch_hpsum.bat/launch_hpsum.sh” on the SPP from the USB key to launch the Smart Update Manager.
- Follow the GUI to install the firmware on the Virtual Connect module.

Virtual Connect Support Utility:
- Extract the firmware binary out of the component.
- Place the firmware image file onto a system on the same network as the HPE BladeSystem c-Class Virtual Connect module.
- Start the Virtual Connect Support Utility and deploy the firmware.












