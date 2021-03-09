#### Up-Links
Top Level Public Wiki: [[feralcoder shared|Home]]<br>
[[IT: My Private Cloud]]<br>
[[feralcoder IT|IT]]<br>
[[IT: Openstack Servers]]<br>


#### Related
[[Servers: SkyLake KabyLake]]
[[Servers: Nehalem Westmere EP]]

# Where Used
[[IT: Openstack Servers]] (compute, ceph nodes)<br>
[[Servers: HP Proliant DL380p Gen8]]<br>
~~[[Servers: Supermicro X9DRx-xx]]~~ (hack boxes, not approved for infrastructure)<br>

# WHY IVY BRIDGE
https://en.wikipedia.org/wiki/Ivy_Bridge_(microarchitecture)
- Intel 'made a mistake' with Ivy Bridge and gave away too many cores for too cheap, in low-end models.
- Ivy Bridge released ~2013, and now sits in the sweet spot where price has already dropped steeply and performance is still competitive.
- AMD was never a consideration.<br>

# CPU OPTIONS
I'm using only sub-100W CPU's in my own builds to drive down noise and power...
<pre>
MODEL cores watts memspeed passmarkCPU passmarkThread

E5-2618Lv2 50w NOT AVAILABLE FOR SALE?

E5-2630L 6c 60w 1333 5435 (1163)

E5-2630Lv2 6c 60w 1600 10380 (1570)
E5-2650Lv2 10c 70w 1600 9880 (1127)
E5-2650v2 8c 95w 1866 13233 (1722)
E5-2658v2 10c 95w 1866 13667 (1502)

Dual E5-2630Lv2 6c 60w 1600 15935 (1607)
Dual E5-2650Lv2 10c 70w 1600 13788 (1051)
Dual E5-2650v2 8c 95w 1866 18814 (1686)
Dual E5-2658v2 10c 95w 1866 18901 (1487)

HOT
E5-2690v2 10c 130w xxx 13226 (1769)
Dual E5-2690v2 10c 130w xxx 22110 (1756)
</pre>
This platform has a lot of headroom if I start feeling a little Texan, up to ~150W / socket.<br>

# MY BUILDS
QUIETEST (Very Few Fast Cores): SINGLE E5-2630Lv2 6c 60w 1600 10380 (1570)<br>
QUIET (Few Fast Cores): Dual E5-2630Lv2 6c 60w 1600 15935 (1607)<br>
BASELINE (Very Many Slow Cores): Dual E5-2650Lv2 10c 70w 1600 13788 (1051)<br>
FASTER (Many Faster Cores): Dual E5-2650v2 8c 95w 1866 18814 (1686)<br>
FASTEST (Very Many Fast Cores): Dual E5-2658v2 10c 95w 1866 18901 (1487)<br>
HOT FASTEST (Very Many Fastest Cores): Dual E5-2690v2 10c 130w xxx 22110 (1756)<br>
