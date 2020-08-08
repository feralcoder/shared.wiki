## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IAAS|https://github.com/feralcoder/workstation/wiki/feralcoder-IAAS]]<br>



<br><br>

## Basics
Maintenance and Service Guide<br>
http://h20628.www2.hp.com/km-ext/kmcsdirect/emr_na-c03254241-11.pdf

#### Server Upgrade for 2x E5-2XXXv2 CPUs
Process: https://support.hpe.com/hpesc/public/docDisplay?docId=c03911173<br>
Boot Image: https://downloads.hpe.com/pub/softlib2/software1/cd/p355461430/v96920/hp-ivb_update-1.80-2.iso

<br><br>

## Server Onboarding Checklist
#### Very First
- clear RBSU nvram: switch 6 run a while...
- set up ILO: F8
- update server for 2x v2 CPU (above)

#### Update Firmwares
See firmware update section below.

EITHER, boot a management OS:
- via temporarily installed OS on drives (Centos7)
- via internal USB stick from manhattan
- via USB boot, OOO commission, etc...

OR, boot-update from ILO remote media:
- may not work for all updates...

THEN Update These:
- BIOS
- Storage Controller (p420i, usually...)
- Power Management
- ILO 4
- Network FlexLOM (one of many)
- (optional) SAS Expander

#### Finish Setup
- clear RBSU nvram again
- set up RBSU: UTC time, boot (CD, USB, NIC, HD)
- set up arrays: F5<br>
  Firmware SSA may not work...  See below for remote-media SSA boot.
#### Hardware Standard
- native storage: p420i 2GB cache
- more storage: Dell Perc h310, crossflashed to LSI 9211-8i
#### Try This Stuff
- upgrade storage controller
- upgrade storage expander
- upgrade ilo
- upgrade 4-port GBE
- upgrade 2-port 10GBE
- upgrade power management

<br><br>



## Firmware Updates
[[Servers: HP Proliant DL380p Gen8 Firmware and Utilities]]<br>
[[Servers: HP Proliant DL380p Gen8 Servers System Update Status]]


<br><br>

## ILO 4
Can this be real?  HTML5 Console in ILO 2.70?<br>
https://www.storagereview.com/news/hpe-releases-ilo-4-2-70-firmware-update

#### ILO Advanced
Get a trial license, if needed:<br>
https://www.hpe.com/us/en/resources/integrated-systems/ilo-advanced-trial.html?parentPage=/us/en/products/servers/integrated-lights-out-ilo<br>
3N7NH- RLQYR- N95JD- WPVJH- HMLYW

#### Old ILO Problems?
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_357c87ee9b054ad7a631d9eaba


<br><br>

## HPE Smart Storage Administrator
Required for any real storage management, including selection of boot priority.

Download: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_024fe3a9a125415c80dc674685<br>
User Guide: https://support.hpe.com/hpesc/public/docDisplay?docId=c03909334<br>

Download, unzip, and host the iso somewhere, like maybe:<br>
http://192.168.1.82:8080/share/ssaoffline-3.10-3.0-x86_signed/ssaoffline-3.10-3.0.iso<br>