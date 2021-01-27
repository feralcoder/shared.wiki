## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: My Private Cloud]]<br>
[[IT: Openstack Servers]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Related
[[Servers: HP Proliant BL460c Gen6]]<br>
[[Servers: HP Proliant BL460c Gen8]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>
[[Servers: HP BLC7000 Blade Enclosure]]<br>

#### Enclosure Management
[[(private) BLC7000 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-BLC7000-Management]]<br>
[[Servers: HP BLC7000 Firmware and Utilities]]<br>

#### Blade Management
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
[[(private) BL460c Gen6 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen6-Management]]<br>
[[(private) BL460c Gen8 Management|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen8-Management]]<br>
[[(private) Server Management: Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>

## Where Used
[[Dumbledore (undercloud blade)|https://github.com/feralcoder/workstation/wiki/OOO:-Undercloud-Server]]<br>

## The Goods
Product Overview: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c00910769<br>
Quick Specs: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c04140242<br>
Configuration and Utilities: https://support.hpe.com/hpesc/public/docDisplay?docLocale=en_US&docId=c00948884<br>

Includes SmartArray P400 controller with 256 MB battery-backed write cache.<br>

## Firmware Update
### Storage Controllers p410i

#### This procedure doesn't work in CentOS 8
- Login as root.
- Place the Smart Component in a temporary directory.
- Execute the Smart Component: ./CP017698.scexe
- Follow the directions.
- Reboot.

#### Do the upgrade in RHEL6 instead...
Firmware: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_7e4ae58f0d9c42f6a3d47b587c<br>
Version: 7.24 (2012-09-04)<br>
Filename:  CP017698.scexe<br>

  Extract CP017698.scexe, then extract inner file (using 7-Zip works).<br>
  Copy this directory tree to a USB key.<br>

  Install RH6 onto host (maybe on key?).<br>
  Boot into RH6, install 32-bit glibc: "yum install -y glibc.i686 libstdc++.i686"<br>
  Mount USB with hp-firmware-smartarray-14ef73e580-6.64-2.i386.rpm file.<br>
  CD to directory with RPM.<br>

Reference: https://serverfault.com/questions/912858/how-can-i-update-the-smartarray-p410i-firmware-on-a-dl360g6-the-usual-method-vi<br>
  <pre>
    mkdir smartarray-upgrade
    cp CP017698 smartarray-upgrade
    cd smartarray-upgrade/CP017698/
    ./hpsetup
  </pre>
  
YES!!!
