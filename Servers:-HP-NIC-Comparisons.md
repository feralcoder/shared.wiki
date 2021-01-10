## Up-Links
#### Public
[[feralcoder Shared Top Level|Home]]<br>
[[feralcoder IT|IT]]<br>
[[Infrastructure as a Service]]<br>
[[IAAS: Openstack Servers]]<br>

#### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>
[[(private) Openstack on Openstack|https://github.com/feralcoder/workstation/wiki/OpenStack-On-OpenStack]]<br>

#### Related
[[Servers: HP BLC7000 Blade Enclosure]]<br>
[[Servers: HP Proliant BL460c Gen6]]<br>
[[Servers: HP Proliant BL460c Gen8]]<br>
[[Servers: HP Proliant DL380p Gen8]]<br>


## Networking (private)
[[feralcoder Network]]<br>
[[OOO Networks]]<br>
[[Network: HP Procurve 2910al]]<br>
[[Network: HP Procurve Cheatsheet]]<br>

#### Server Specifics
[[(private) Server Management: Server Details|https://github.com/feralcoder/workstation/wiki/Server-Management%3A-Server-Details]]<br>




### 534FLB vs 554FLB vs 530FLB vs 530M (First 2: 10Gb 2P FF; Next 2: 10Gb 2P Flex-10)
Only on 530, 534: nvGRE, vxlan, tunnel offload, npar, sea-of-sensors<br>
ALL: SR-IOV, RSS, teaming,<br>
530: doesn't explicitly list 571956-B21 compatibility, may be limited to 1Gbit<br>
55x seems to support flex* better, explicitly listed compatibility both ways.<br>

### 552M vs NC552M (BOTH 10Gb 2P Flex-10)
552M: not listed in 571956-B21 compatibility
NC552M: Listed as 571956-B21 compatible, but caveat: limited to 1Gb connectivity

### 522M vs NC522M
522M not listed on HP site<br>
NC522M doesn't list compatibility


### NC554M vs NC553M vs 554FLB
NC554M: no firmware found! (554FLB has current firmware)<br>
All: Explicitly lists 571956-B21 compatibility<br>

### NC532M vs NC542M
532 last firmware older than 542 (dxxx vs 2.9.1530-Flex-3.3.500)<br>
532 has more advisories, can't find firmware...