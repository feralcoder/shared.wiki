#### Up-Links
Top Level Public Wiki: [[feralcoder shared|Home]]<br>
[[IT: My Private Cloud]]<br>
[[feralcoder IT|IT]]<br>
[[IT: OpenStack Servers]]<br>


#### Related
[[Servers: SkyLake KabyLake]]
[[Servers: Ivy Bridge]]

# Where Used
[[IT: OpenStack Servers]] (controller nodes)<br>
[[Servers: HP Proliant BL460c Gen6]]<br>

# WHY Westmere
https://en.wikipedia.org/wiki/Westmere_(microarchitecture)
- Nehalem (and Westmere) allow much lower TDP CPU's than Sandy Bridge and Ivy Bridge (40W vs 60W).
- Die shrink of Nehalem, which reintroduced hyperthreading.

# CPU OPTIONS
I'm using only sub-60W CPU's in my own builds to drive down noise and power...<br>
This is adequate (I hope) for controller nodes.<br>
<pre>
MODEL cores watts memspeed passmarkCPU passmarkThread

L5630 6c 40w 1333 2836 (1031)
L5640 6c 60w 1333 4841 (1155)

DUAL L5630 4c 40w 1333 6450 (964)
DUAL L5640 6c 60w 1333 8586 (1206)
</pre>
