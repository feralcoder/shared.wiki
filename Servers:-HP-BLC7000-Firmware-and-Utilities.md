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

#### Server Update Status
[[(private) Server Management: BLC7000 System Update Status|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-System-Update-Status]]




# Utilities

## Smart Update Manager
HPE Smart Update Manager can be found in the [[(private) HPE Service Pack for ProLiant (SPP)|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-SPP-Versions]].<br>
This utility can be used to remotely deploy all other enclosure module firmwares.<br>

## Virtual Connect Support Utility
This tool can be used to remotely upgrade firmware for VC modules.<br>
Latest Version: 1.15.0 (2019-12-17)<br>
Support Utility v1.15.0: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_fda9781b5df64f20aa0feb7324#tab3<br>
Support Utility User Guide v1.15.0: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=a00094030en_us<br>

## HP System Insight Manager
This tool can be used to remotely upgrade firmware on Cisco network modules.<br>
Latest Version: 7.6<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c05330372<br>

For linux, v7.6: https://myenterpriselicense.hpe.com/cwp-ui/download/swd/product/details/HPSIM-Linux-7.x<br>
SHA-256: b7e742855d68d63eb2d8b4ee08f41719fc5015b16bf717afa04746ada87897c7<br>
Installation and Configuration Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c05330369<br>

For windows, v7.6: https://myenterpriselicense.hpe.com/cwp-ui/download/swd/product/details/HPSIM-Win-7.x<br>
SHA-256: 1a89aa1dbb7fea02806dfff83ca3843fe0cd2e45dbf0ffeec8fdd5773e566b27<br>
Installation and Configuration Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c05330370<br>

## HP BladeSystem Integrated Manager<br>
This utility can be used to manage Cisco network modules.<br>
Latest Version: 3.3 (2008-05-19)<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c00850029<br>
Install HP System Insight Manager first.<br>


For Linux:
Filename: BSIM-LINUX-3.3.tar<br>
SHA-256: d4590826d13aa238f21172a973c50e7d50df442520afc406c118dce700284fa3<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_5c563ac395d4447096b578494e<br>

For Windows:
Filename: BSIM-WIN-3.3.exe<br>
SHA-256: cffe96f3e2a779da353bccfce031144cdbcf30993f6a62d0cd08dfa2b307ea27<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_f241da84988e48409349a5a6df<br>


## Cisco Catalyst 3020 Management Utilities for Linux
Latest Version: v12.2(25)SEF1 (2006-08-21)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_fc5bd85dd27f45508a3e4460ab#tab-history<br>
Filename: SP33015.tgz<br>
SHA-256: 83589e36e3fce2837956859ae1f040bd9d2776e5e7f73ed2d77a293b9dc41425<br>

Extract.  Refer to README for installation instructions.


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

    -target <netAddress>        The netAddress parameter is the IP address or DNS name of the OA to target. This should be the Active OA if two OA’s are in an enclosure. There is a space between the -target and the netAddress parameter.
    -user <username>          The username is the userid to use when attempting to login to the OA. There is a space between the -user and the username parameter.
    -passwd <password>        The password is the password for the userid to login to the OA. There is a space between the -passwd and the password parameter.
    -s[ilent]       The silent option will silently install the firmware, if needed.
    -f[orce]        The force option will cause the OA Flash utility to either downgrade the existing firmware or reinstall the same version of firmware on the target OA.
    -logdir <path>        This optional parameter is used to redirect the output from the OA flash utility to a different directory than the default location of /var/hp/log/<netAddress>. The redirected location is <path>/hp/log/<netAddress>.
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
- Obtain the latest version of the SPP.
- Place the SPP on a USB key using the HPE USB Key Utility.
- Place this component in the directory, /packages on the USB key.
- Place the USB key in a system which is on the same network as the Onboard Administrator to be updated.
- Launch hpsum from /packages.
- Follow the GUI to install the firmware on the Onboard Adminstrator.

#### To install via Onboard Administrator web GUI:
- Extract the firmware binary out of the component.
- Place the firmware image file onto a system on the same network as the HPE BladeSystem c-Class Onboard Administrator.
- Firmware Update is available under the Web GUI's Active Onboard Administrator category.
- Select and upload the firmware image by entering a path to the file, which may be on the local machine, a mapped drive, or a network share.



## Virtual Connect
Current Version: 4.85 (2020-07-22)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_509893f2521f4f4595773fa96f#tab3<br>
Filename: firmware-vceth-4.85-1.1.x86_64.rpm<br>
SHA-256: 4a15e0a68515fcdc5ddca53e1d627aadc4a13fe8fcb2233839dc74a95c7d3855<br>
Setup and Installation Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00102212en_us<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=a00102211en_us<br>
Firmware Upgrade Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c02885443<br>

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



## Cisco Catalyst 3020 Gigabit Switch Module
Cisco Catalyst 3020 Firmware Upgrade v15.02.SE11 (ONLY WINDOWS!!)<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_39438d879f584f4dbebaeb8a4b<br>
Filename: cp037162.exe<br>
SHA-256: 1bdd952b8d0429db05dc5e6949ace4d99532d2e26df75ed6d70035d5b6fa9230<br>

### Firmware Installation
- Execute self extracting archive.
- Place the firmware image file (*.tar) on a TFTP server that is network-accessible from the switch you wish to update.
- Use the switch's command line interface (CLI) to update the firmware.