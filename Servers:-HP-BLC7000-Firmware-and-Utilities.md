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
[[(private) Server Management: BLC7000 Management|https://github.com/feralcoder/workstation/wiki/Server-Management:-BLC7000-Management]]<br>

#### Related
[[Servers: HP Proliant BL460c Gen6 Firmware and Utilities]]<br>
[[Servers: HP Proliant DL380p Gen8 Firmware and Utilities]]<br>

# Server Update Status
[[(private) Server Management: BLC7000 System Update Status|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-System-Update-Status]]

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

# Utilities

## Smart Update Manager
HPE Smart Update Manager can be found in the [[(private) HPE Service Pack for ProLiant (SPP)|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-SPP-Versions]].<br>
This utility can be used to remotely deploy all other enclosure module firmwares.<br>

## Virtual Connect Support Utility
This tool can be used to remotely upgrade firmware for VC modules.<br>
Latest Version: 1.15.0 (2019-12-17)<br>
Support Utility v1.15.0: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_fda9781b5df64f20aa0feb7324#tab3<br>
Support Utility User Guide v1.15.0: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=a00094030en_us<br>

# Firmware
## Onboard Administrator
Current Version: 4.96 (2020-10-05)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_361e4960991440bf9477444e42<br>
Filename: firmware-oa-4.96-1.1.x86_64.rpm<br>
SHA-256: 962545f29b31431670f2053f2f9ca00ccacf3f483e41401bc00d18b372867aa4<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c00705292<br>
CLI User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00069672en_us<br>

### Firmware Installation
Installation can be done in one of three ways:
- As a standalone component that can be used to script the deployment of the Onboard Administrator firmware
- Via the HPE Smart Update Manager found on [[(private) HPE Service Pack for ProLiant (SPP)|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-SPP-Versions]]
- Firmware extracted from the component can be deployed using the web-based user interface for the Onboard Administrator

#### To install via the standalone component:
This SCEXE component is a self-extracting executable. The SCEXE file unpacks itself, flashes the firmware on the HPE BladeSystem c-Class Onboard Administrator, and cleans up.

Download the SCEXE file to a server which is on the same network as the Onboard Administrator to be updated.<br>

Run the following command:
<pre>
sh cpxxxxxx.scexe -target <netAddress> -user <username> -passwd <password> [-s[ilent]] [-f[orce]] [-logdir <path>]

    -target <netAddress>          The netAddress parameter is the IP address or DNS name of the OA to target. This should be the Active OA if two OA’s are in an enclosure. There is a space between the -target and the netAddress parameter.
    -user <username>              The username is the userid to use when attempting to login to the OA. There is a space between the -user and the username parameter.
    -passwd <password>           The password is the password for the userid to login to the OA. There is a space between the -passwd and the password parameter.
    -s[ilent]                               The silent option will silently install the firmware, if needed.
    -f[orce]                               The force option will cause the OA Flash utility to either downgrade the existing firmware or reinstall the same version of firmware on the target OA.
    -logdir <path>                     This optional parameter is used to redirect the output from the OA flash utility to a different directory than the default location of /var/hp/log/<netAddress>. The redirected location is <path>/hp/log/<netAddress>.
</pre>

The return codes are:
- 0 Success
- 1 Reserved
- 2 Upgrade is not needed because firmware version is current
- 3 Upgrade is not needed because newer firmware version is present
- 4 Target not found
- 5 User terminated session
- 6 Incorrect parameter
- 7 General failure

#### To install via Smart Update Manager:
Obtain the latest version of the SPP.
Place the SPP on a USB key using the HPE USB Key Utility.
Place this component in the directory, /packages on the USB key.
Place the USB key in a system which is on the same network as the Onboard Administrator to be updated.
Launch hpsum from /packages.
Follow the GUI to install the firmware on the Onboard Adminstrator.
Installation Notes for using the firmware extracted from the component

Extract the firmware binary out of the component.
Place the firmware image file onto a system on the same network as the HPE BladeSystem c-Class Onboard Administrator.
Log in to the Onboard Administrator's web-based user interface as an administrator. Firmware Update is available under the Active Onboard Administrator category. You may select the firmware image by entering a path to the file in the "Local File" field or by clicking on the "Browse" button to locate the firmware image on the local machine, a mapped drive, or a network share.
Click "Upload" to begin the firmware update process.
The user guide for the Onboard Administrator is located here.
The user guide for the Onboard Administrator command line interface is located here.









Firmware Installation
<pre>
sh cpxxxxxx.scexe -target <netAddress> -user <username> -passwd <password> [-s[ilent]] [-f[orce]] [-logdir <path>]
</pre>



## Virtual Connect
Current Version: 4.85 (2020-07-22)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_509893f2521f4f4595773fa96f#tab3<br>
Filename: firmware-vceth-4.85-1.1.x86_64.rpm<br>
SHA-256: 4a15e0a68515fcdc5ddca53e1d627aadc4a13fe8fcb2233839dc74a95c7d3855<br>
Setup and Installation Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00102212en_us<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00102211en_us<br>
Firmware Upgrade Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c02885443<br>
Support Utility v1.9.1: https://support.hpe.com/hpesc/public/docDisplay?docId=c03926582<br>

### Firmware Installation
Installation can be done in one of two ways:
- Via the HPE Smart Update Manager found on [[(private) HPE Service Pack for ProLiant (SPP)|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-SPP-Versions]]
- Via the Virtual Connect Support Utility for Virtual Connect modules.

#### Smart Update Manager and SPP:
- Extract the contents of the SPP ISO, locate the directory, /usb, and run the hpusbkey.exe file.
- Place the SPP on a USB key using the USB Key Utility
- Place this version of the Virtual Connect firmware component in the directory, /hp/swpackages on the USB key.
- Place the USB key in a system which is on the same network as the HPE BladeSystem c-Class Virtual Connect module to be updated.
- Run “launch_hpsum.bat/launch_hpsum.sh” on the SPP from the USB key to launch the Smart Update Manager.
- Follow the GUI to install the firmware on the Virtual Connect module.

#### Virtual Connect Support Utility:
- Extract the firmware binary out of the component.
- Place the firmware image file onto a system on the same network as the HPE BladeSystem c-Class Virtual Connect module.
- Start the Virtual Connect Support Utility and deploy the firmware.












