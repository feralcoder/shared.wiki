#### Up-Links
Top Level Public Wiki: [[feralcoder shared|Home]]<br>
[[feralcoder IT|IT]]<br>

## [[LilMatrixMisfit]]
Tutorials and intros, and other data useful to a certain type...<br>
[[LilMatrixMisfit: Getting Started With Linux]]<br>
[[LilMatrixMisfit: Start Coding]]<br>
[[LilMatrixMisfit: MSI Z170A Gaming Rig]]<br>
[[Servers: SkyLake KabyLake]]<br>

## Hardware Testing
#### Phoronix Test Suite
Massive multitude of system tests.  Run from ubuntu / debian.<br>
<pre>
sudo wget http://phoronix-test-suite.com/releases/repo/pts.debian/files/phoronix-test-suite_9.8.0_all.deb
sudo apt install gdebi-core
sudo gdebi phoronix-test-suite_9.8.0_all.deb
phoronix-test-suite
</pre>
https://wiki.ubuntu.com/PhoronixTestSuite

#### Sysbench
Benchmark CPU, memory, and throughput.
<pre>
sudo apt install sysbench
sysbench cpu --threads=2 run
</pre>
https://github.com/akopytov/sysbench#general-command-line-options


#### Stress-ng
Benchmark CPU, memory, IO throughput...
<pre>
sudo apt install stress-ng
stress-ng --cpu 2
</pre>

#### GTKStressTesting
Stress-ng with a GUI.
<pre>
sudo apt install flatpak
sudo apt install gnome-software-plugin-flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
</pre>
RESTART SYSTEM
<pre>
sudo flatpak install flathub com.leinardi.gst
flatpak run com.leinardi.gst
</pre>
