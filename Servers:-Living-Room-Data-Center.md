## Up Links
#### Public
[[feralcoder public Home|Home]]<br>
[[feralcoder IT|IT]]<br>


# WTF
I decided years ago that I needed to build [[My Own Private Cloud|IT: My Private Cloud]], for the experience gained in itself, and so that I could do my own projects on my own hardware.  While most software developers can do their service building in a 3rd party cloud, my work involves clusters, pools, layers of services, and other things which multiply my projects into dozens of cores.  It's not that other software devs aren't needing familiarity with the same kinds of systems, its that their focus is on the code itself, while mine is on the underlying systems and the infrastructure.  Most of my peers can be happy building on a few nodes, in mock-up environments.  The whole point of my work is to learn how to build and manage the full systems, for my peers to use.

I banged my head against the wall for years to get an OpenStack build, never having the time to work through even the hardware problems.  Eventually I quit my job and upgraded to enterprise gear so that I could pull this off.  It only took several months after that.  But now I'm there, and my electricity bill is outrageous.  But it's considerably cheaper than an actual datacenter, and much better experience (and still cheaper) than using a cloud provider.  It's April 2021, and it's starting to get a lot too warm for this - I may move my cabinet and blades out onto the patio for the summer.  Really.

_Update 2024: I did move my cabinet onto the balcony, and the house was still outrageously hot.  I ran a $700 electric bill each of the last few months the stack ran.  I was hired back at LinkedIn in September 2021, I shut down the whole stack very shortly after that, and it's been in darkness since.  100% worth it._


# [[My Private Cloud|IT: My Private Cloud]]
My cloud is OpenStack.  Legit real enterprise-grade OpenStack.  With HA control plane, on a Ceph storage cluster, with real distributed load balancing, isolated multi-nic networking, and all the other service-grade bells and whistles.  This stack could easily support the internal needs of a software engineering org.  With some hardening and more modern hardware it could serve production workloads.

Nitty gritty installation details, and how to do it yourself:<br>
[[Kolla-Ansible Openstack Deployment|IT: Kolla-Ansible Openstack Deployment]]<br>


# Cloud Physical
The cloudy part of my cloud lives on physical servers in my living room.  I've pirated power from my oven's circuit, because that one has 5x more power than the circuit behind most of the outlets in my house.  For redundancy my servers and network gear also use power from 2 other circuits.  I've chosen the lowest power CPUs I could, so the oven circuit actually has lots of headroom all by itself.

### [[Server Cabinets|Servers: Mini Cabinets]]
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2020-11-21%20serverStack%20009.jpg">
<IMG WIDTH='25%' ALIGN='LEFT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/rack/2020-11-21%20serverStack%20009.jpg"></A>
Cat hair and kitchen grease are problems in my house, and huge problems for servers.  All air going into the cabinet is filtered.<br>
<br>

The cabinet is sealed, with front fans for positive pressure.  Exhaust is vented with a barrel fan for improved cooling, allowing the servers to run more quietly.
<BR CLEAR='LEFT'>

### [[Blade Enclosure|Servers: Blade Enclosure]]
<A HREF="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/blades/2021-04-18%20blades%20004.JPG">
<IMG WIDTH='35%' ALIGN='LEFT' SRC="https://feralcoder.global.ssl.fastly.net/feralcoder/wiki_files/IT/blades/2021-04-18%20blades%20004.JPG"></A>
The blade enclosure is a late addition to my infrastructure, and something I should have done a long time ago.  It holds up to 16 server blades, supporting up to 24 network ports per server.<br>
<br>

This thing is amazing for reducing cable madness and unifying management.  At the cost of noise and storage capacity.  The baseline networking, in blades and enclosure, is 10Gbps.
<BR CLEAR='LEFT'>

Most amazing is how cheap the hardware is on eBay - DIY builders don't look for these, so when enterprise users upgrade their hardware, there's very little demand for this used stuff.  Unlike the servers which I populated my cabinet with, which are very popular in garage stacks.



### [[OpenStack Servers|IT: OpenStack Servers]]<br>
I'm using HP Enterprise for everything, from servers through network gear:  
- Proliant [[DL380p G8|Servers: HP Proliant DL380p Gen8]] 2u servers ([[Ivy Bridge CPU|Servers: Ivy Bridge]])
- [[HP BLC7000 Blade Enclosure|Servers: HP BLC7000 Blade Enclosure]]
- [[BL460c G6|Servers: HP Proliant BL460c Gen6]] blades ([[Westmere-EP CPU|Servers: Nehalem Westmere-EP]])
- [[BL460c G8|Servers: HP Proliant BL460c Gen8]] blades ([[Ivy Bridge CPU|Servers: Ivy Bridge]])
- ProCurve 2910AL Switches with 10Gbps trunk modules
