## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[IT: My Private Cloud]]<br>
[[Servers: HP Proliant BL460c Gen6]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) Server Management|https://github.com/feralcoder/workstation/wiki/Server-Management]]<br>
[[(private) Server Management: bl460c Gen6 Management|https://github.com/feralcoder/workstation/wiki/Server-Management:-bl460c-Gen6-Management]]<br>

#### Related
[[Servers: HP BLC7000 Firmware and Utilities]]<br>
[[Servers: HP Proliant dl380p Gen8 Firmware and Utilities]]<br>

# Server Update Status
[[(private) Server Management: bl460c Gen6 System Update Status|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-bl460c-Gen6-System-Update-Status]]

# Upstream Resources

## Firmware Downloads For RHEL7
https://support.hpe.com/hpesc/public/km/product/5194969/HPE-ProLiant-DL380p-Gen8-Server?ismnp=0&l5oid=5177957#t=DriversandSoftware&sort=relevancy&layout=table&numberOfResults=25&f:@kmswsoftwaretypekey=[swt8000029]&f:@kmswtargetproductenvironmentlatest=[5194969_Red%20Hat%20Enterprise%20Linux%207%20Server]&hpe=1


## Software Downloads For RHEL7
https://support.hpe.com/hpesc/public/km/product/5194969/HPE-ProLiant-DL380p-Gen8-Server?ismnp=0&l5oid=5177957#t=DriversandSoftware&sort=relevancy&numberOfResults=25&f:@kmswsoftwaretypekey=[swt8000078]&f:@kmswtargetproductenvironmentlatest=[5194969_Red%20Hat%20Enterprise%20Linux%207%20Server]




# Do It To It

## All-In-One: Service Pack for Proliant (SPP)
[[(private) SPP Versions|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-SPP-Versions]]<br>

Use Service Pack for ProLiant (SPP) Version 2017.04.0 to update all firmware at once.<br>
This software requires an active license...  Somebody somewhere has an active license right now...<br>
https://www.brainattic.org/download/hpe-spp/2017.04.0/<br>

Host the iso somewhere for mounting via ILO.  Here, done:<br>
http://192.168.1.82:8080/share/proliant_bl460c_Gen6/871795_001_spp-2017.04.0-SPP2017040.2017_0420.14.iso<br>

Firmware can be updated interactively or automatically:
- mount the CD-ROM iso image from ILO virtual media (or burn to disk or USB and boot that way...)
- catch the boot prompt (30s timeout) and select Interactive Firmware Update
    - or let it go to "Automatic" automatically




## Network
#### NC553M
NOTE: Must be run from RHEL 6!<br>

4.2.401.20 - 2014.04.01(29 Apr 2014)<br>
Download: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_1d2356de48e44dbe96b053061a#tab-history<br>
Filename: CP022701.scexe

On target server execute:
<pre>
./firmware-nic-NC553M-CP022701.scexe
</pre>

The update script doesn't output anything if the card is already up to date.  Watch during boot for Emulex version.

## Storage

#### Storage Controllers p410i
Does not reliably upgrade from SPP...<br>
6.64(B) (2015-10-01)<br>
Firmware: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_5e52f965d84f41c2bb65d33b58<br>
Filename: hp-firmware-smartarray-14ef73e580-6.64-2.i386.rpm (6.4 MB)<br>

  Install RH6 onto host (maybe on key?).<br>
  Boot into RH6, install 32-bit glibc: "yum install -y glibc.i686 libstdc++.i686"<br>
  Mount USB with hp-firmware-smartarray-14ef73e580-6.64-2.i386.rpm file.<br>
  CD to directory with RPM.<br>

Reference: https://serverfault.com/questions/912858/how-can-i-update-the-smartarray-p410i-firmware-on-a-dl360g6-the-usual-method-vi<br>
  <pre>
    mkdir smartarray-upgrade
    cp hp-firmware-smartarray-14ef73e580-6.64-2.i386.rpm smartarray-upgrade
    cd smartarray-upgrade
    rpm2cpio hp-firmware-smartarray-14ef73e580-6.64-2.x86_64.rpm | cpio -id
    cd usr/lib/i386-linux-gnu/hp-firmware-smartarray-*/
    ./hpsetup
  </pre>
  
YES!!!


# FROM dl380p page



## Piecemeal Updates

### Intelligent Provisioning ( 1.71 - 2019-02-21 )
When to reinstall this?<br>
After nvram clear, at least.<br>
https://www.storagereview.com/news/hpe-releases-ilo-4-2-70-firmware-update<br>
Download the iso.  Host it somewhere, eg here:<br>
http://192.168.1.82:8080/share/proliant_dl380p/Intelligent_Provisioning/HPIP171.2019_0220.23.iso<br>
Mount it over virtual media, boot it.


### ILO ( 2020-08-07: latest is 2.73-2020-02 )
IS IT REAL?  HTML5 Console in ILO 2.70?<br>
https://www.storagereview.com/news/hpe-releases-ilo-4-2-70-firmware-update

HP Advanced ILO Trial License:<br>
3N7NH- RLQYR- N95JD- WPVJH- HMLYW

Online ROM Flash for Windows:<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_025846b2035b42f7b85512741b

HP Lights-Out Online Config Utility for Windows:<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_87c7db7c668f4fd2b9c92c7d7c

Online ROM Flash for Linux:<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_84b8360ec9734362bab837f82b
<pre>
  [root@manhattan sdb]# rpm -ql firmware-ilo4-2.73-1.1.i386|grep -i 'scexe$'
  /usr/lib/i386-linux-gnu/hp-scexe-compat/CP042663.scexe
  /usr/lib/i386-linux-gnu/scexe-compat/CP042663.scexe
  [root@manhattan sdb]# /usr/lib/i386-linux-gnu/scexe-compat/CP042663.scexe
</pre>
HP Lights-Out Online Config Utility for Linux:<br>
https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_417dfa95f78547169ad939e26c


### BIOS
2.1.0.0 (1 Apr 2016)<br>
Firmware - Online Linux Update: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_f999a22b47af43ca897c0835be<br>
Firmware - USB Key, broken?: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_a300316c0840482a976d843730<br>

<pre>
  [root@manhattan sdb]# rpm -ql firmware-system-p70-2019.05.24-1.1.i386 | grep hpset
  /usr/lib/i386-linux-gnu/firmware-system-p70-2019.05.24-1.1/hpsetup
  [root@manhattan sdb]# /usr/lib/i386-linux-gnu/firmware-system-p70-2019.05.24-1.1/hpsetup
</pre>


### Network
Too many network drivers to list here...<br>
[[Servers: HP Proliant DL380p Gen8 Network Drivers]]

#### 366FLR: 4x 1GB, Intel i350-T4v2
1.11.13 (10 Jan 2017)<br>
Firmware?: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_c4fd6fcbe4fd4390a0f2c915eb&swEnvOid=4176<br>
<pre>
  [root@manhattan sdb]# rpm -ql firmware-nic-intel-1.15.56-1.1.x86_64|grep hps
  /usr/lib/x86_64-linux-gnu/firmware-nic-intel-1.15.56-1.1/hpsetup
  [root@manhattan sdb]# /usr/lib/x86_64-linux-gnu/firmware-nic-intel-1.15.56-1.1/hpsetup
</pre>

#### 331FLR: 4x 1GB, Broadcom BCM5719
2.17.6 (26 Sep 2016)<br>
Firmware: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_5f1856d6d88b42af909bab391e&swEnvOid=4176<br>
<pre>
  [root@manhattan sdb]# rpm -ql hp-firmware-nic-broadcom-2.17.6-1.1.x86_64 | grep hpsetup
  /usr/lib/x86_64-linux-gnu/hp-firmware-nic-broadcom-2.17.6-1.1/.hpsetup
  /usr/lib/x86_64-linux-gnu/hp-firmware-nic-broadcom-2.17.6-1.1/hpsetup
  [root@manhattan sdb]# /usr/lib/x86_64-linux-gnu/hp-firmware-nic-broadcom-2.17.6-1.1/hpsetup
</pre>

#### 533FLR-T: 2x 10GB, FlexFabric, QLogic 57810S (Broadcom nx2 BCM57810)
Deets: https://h20195.www2.hpe.com/v2/gethtml.aspx?docname=c04111383<br>

2.18.44 (24 Oct 2016)<br>
Firmware: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_0de208f0a8444cc9a5ab5352cc&swEnvOid=4176<br>
<pre>
  [root@manhattan sdb]# rpm -ql hp-firmware-nic-qlogic-nx2-2.18.44-1.1.x86_64 | grep hpsetup
  /usr/lib/x86_64-linux-gnu/hp-firmware-nic-qlogic-nx2-2.18.44-1.1/.hpsetup
  /usr/lib/x86_64-linux-gnu/hp-firmware-nic-qlogic-nx2-2.18.44-1.1/hpsetup
  [root@manhattan sdb]# /usr/lib/x86_64-linux-gnu/hp-firmware-nic-qlogic-nx2-2.18.44-1.1/hpsetup
</pre>


#### 561FLR-T: 2x 10GB, HP Ethernet, Intel X540
Deets: https://support.hpe.com/hpesc/public/docDisplay?docId=c03897279&docLocale=en_US

1.11.13 (10 Jan 2017)<br>
Firmware: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_c4fd6fcbe4fd4390a0f2c915eb&swEnvOid=4176<br>
<pre>
  [root@manhattan sdb]# rpm -ql hp-firmware-nic-intel-1.11.13-1.1.x86_64 | grep hpset
  /usr/lib/x86_64-linux-gnu/hp-firmware-nic-intel-1.11.13-1.1/.hpsetup
  /usr/lib/x86_64-linux-gnu/hp-firmware-nic-intel-1.11.13-1.1/hpsetup
  [root@manhattan sdb]# /usr/lib/x86_64-linux-gnu/hp-firmware-nic-intel-1.11.13-1.1/hpsetup
</pre>

#### 560FLR-SFP: 2x 10GB SFP+
Deets: https://support.hpe.com/hpesc/public/docDisplay?docId=emr_na-c03705743#N102B5<br>

1.15.56(27 Sep 2018)<br>
Firmware: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_36c369e15e5b48d1a3daed199c#tab4<br>



### Storage

#### Backplane Expander
3.30(B) (30 Mar 2015)<br>
Firmware: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_cf50ab7b3cfe47888831b05c06&swEnvOid=4176
<pre>
  /usr/lib/x86_64-linux-gnu/hp-scexe-compat/CP025507.scexe
  [root@manhattan sdb]# rpm -ql hp-firmware-smartarray-6bb114f7f5-3.30-2.x86_64 | grep scexe
  /usr/lib/x86_64-linux-gnu/hp-scexe-compat
  /usr/lib/x86_64-linux-gnu/hp-scexe-compat/CP025507.scexe
  [root@manhattan sdb]# /usr/lib/x86_64-linux-gnu/hp-scexe-compat/CP025507.scexe
</pre>

### Power Management
3.3(D) (8 Oct 2015)<br>
Firmware https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_541c76b765e34f25951855293e&swEnvOid=4176
<pre>
  [root@manhattan sdb]# rpm -ql hp-firmware-powerpic-gen8-3.3-4.i386 | grep hpsetup
  /usr/lib/i386-linux-gnu/hp-firmware-powerpic-gen8-3.3-4/.hpsetup
  /usr/lib/i386-linux-gnu/hp-firmware-powerpic-gen8-3.3-4/hpsetup
  [root@manhattan sdb]# /usr/lib/i386-linux-gnu/hp-firmware-powerpic-gen8-3.3-4/hpsetup
</pre>
