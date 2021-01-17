






# ILO 2
Ouch.  

### Setup
Initial setup can be done in 3 ways:
- Via ILO IP override from Onboard Administrator GUI, _maybe_
    - This will work if ILO is set to DHCP
    - This won't work if ILO is set to static IP
    - Does not allow for Login / Password change (DBL CHECK THIS)
- Via "connect server X" command in OA CLI
- Via KVM connection

### Setup Via Local CLI
SSH into ILO 2, or connect via Onboard Administrator CLI with "connect server X"
- Change password: "set /map1/accounts1/admin password=hpinvent"
- Add user: "create /map1/accounts1 username=xxx password=yyyyyyyy group=admin,config,oemhp_vm,oemhp_rc,oemhp_power"
- Disable DHCP (ILO will reset): "set map1/dhcpendpt1 EnabledState=no"
- Set IP (ILO will reset): "set map1/enetport1/lanendpt1/ipendpt1 IPv4Address=192.168.1.213 SubnetMask=255.255.255.0"
- Set System Name (ILO will reset): "set map1/enetport1 SystemName=merlin"



### Web UI
ILO 2 doesn't support TLS > 1.0.  Chrome disables TLS=1.0, and other browsers need massageing.

Use Firefox < v80
- open about:config
- set security.tls.version.min=1
- set security.tls.version.fallback-limit=1
- add ILO IP to insecure hosts: security.tls.insecure_fallback_hosts=192.168.1.213

Use IE (v1909 works)
- Click Settings icon
    - Enter Compatibility View Settings
    - Add local ILO address to compatibility list
- Log in to ILO
- Start Integrated Remote Console
    - Accept extension installations
- To enable function keys disable protected mode:
    - From control panel search for "group policy", open
    - Click through to Protected Mode configuration
        - COMPUTER CONFIGURATION > POLICIES > ADMNISTRATIVE TEMPLATES > WINDOWS COMPONENTS > INTERNET EXPLORER > INTERNET CONTROL PANEL > SECURITY PAGE > INTERNET ZONE
        - Enable "TURN ON PROTECTED MODE" (yes, do this to disable...)
        - Disable "PROTECTED MODE"
    - Repeat for INTRANET ZONE
    - Click Settings icon, select Internet Options
        - Open Security tab
        - Uncheck "Enable protected mode"
    - Restart IE

### ILO Advanced License
60-day key: 34T6L-4C9PX-X8D9C-GYD26-8SQWM

### Upgrade Firmware
Latest Version: 2.33<br>
Filename: hp-firmware-ilo2-2.33-1.1.i386.rpm or CP035238.scexe<br>
Download: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_01a3e5da76764ad896b364b31c<br>

This can be done a few ways:
- via CLI on linux server
- via Web UI
    - Download CP035238.scexe on Windows
    - Extract scexe using 7-zip
    - Extract the scexe_tmp file again
    - Find ilo2_233.bin file within
    - In the ILO WebUI go to Administration tab
    - Browse to the firmware binary, send to ILO, wait.



### Running IRC Console


#### Integrated Remote Console
UNTESTED ON ILO 2.<br>
This requires IE / Edge.<br>
In security settings for each ILO IP, unblock popups and insecure content.<br>
When opening IRC, the app file will prompt for an app to run it.  Select IE / Edge again.<br>
It works!  For ILO 4.<br>

#### IRC in Chrome:<br>
Install IETab and ClickOnce<br>
ClickOnce requires .NET 3.5<br>
(and still no luck)<br>

#### Try Sea Monkey, Pale Moon...<br>
As seen here... https://www.reddit.com/r/homelab/comments/ew75tn/i_dont_know_if_anyone_is_interested_but_i_got_a/<br>

#### Testing on IE on XP on Hyper-V
IE doesn't work.  Can't download Firefox...<br>
[[(private) Windows XP VM|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Windows-XP-VM]]<br>

#### Standalone Remote Console
This isn't supposed to work for ILO 2, but worth a try...<br>
This works for ILO 3, 4, and 5: https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_bc8e3ffa59904ec3b505d9964d<br>