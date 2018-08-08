Welcome to the Kirks  wiki!
***

Changelogs:-
V1.8
***
Enabled Simple Gpu Algorithm
Fixed High Frame Rate option missing in PUBG:P
Enabled UKSM
Enabled sound control for Headphone and Microphone
Added Spectrum Support ( Use it if u need it :P )
Min Freq set to 300 on boot . Change it you want it 
Removed init.d Kirks Script
Added Spectrum Support too! Donwload from Playstore:)
Updated to  4.4.145 tag
Misc Changes
Note:-If u observe frequency not sticking on boot , delete init.qcom.post_boot.sh from vendor/bin
Restore stockboot.img before flashing to avoid conflicts


***

V1.7
Fixed Frequncy stuck issue for few.
Removed Boost functionality
Added Synapse App Support.Flash UKM zip (https://www.androidfilehost.com/?w=files&flid=154993 ) Credits @yarpiin @ak & @apb_axel - for getting this started.
@AndreiLux - for his awesome app Synapse.
Fixed cam not working for MIUI earlier Kirks Version. It should now work with 1.7
Upstreamed to 4.4.142
Added Wakelocks Toggles to be enabled/Diabled from KA/EX/Synapse.
Ships With Kirks Init.d script for default settings ( located  in ssytem/etc/init.d/kirks)
Will Add if missed anything:P

V1.6
Added 19Mhz frequency for GPU . It now idles now 19Mhz
OverClock CPu frequencies
Added Darkness Governor
FIx:-GPU frequency now reported correctly
Added Frandom Support
Disable CRC check
Added NVS hibernation driver(Missed to mention in previous version:P)
Aded suspend driver to fix idle drain (Missed to mention in previous version:P)
Misc changes.



V1.5
Upstreamed to 4.4.138
Added Fysnc toggle support
Added bunch of TCP congestions
Fixed idle drain . Deep sleep should be good now.
Miui10 bootlooop issues should now be fixed
Kcal restting fixed.
Note:-For some users , the kcal value gets reset on screen lock . Try to push Kernel Adiutor to system/priv-app/here or 
use Ex kernel Manager .Users with Ex-Kernel Manager Reported Kcal to be working fine.
Misc Changes.


V1.4
Added adreno idler
Added sdfat support
Added Alucard governor
Added USB fastcharge Support. (Disabled by default)
Added TTL Fixation
Unlocked Frequencies (300Mhz,633Mhz,932Mhz for Big cluster)
Fixed Kernel Version "Unavailable" in About Phone)
Resetting kcal values fixed (Miui) -Test and Report
Misc Changes.


V1.3
Added Governors:Impulse,zzmove,blu_active
Added schedulers:fios,sio etc
Tweaks:Added adreno tweaks
Added:Under the hood fixes and patches
Added support for Miui

V1.2
Upstream to latest caf "LA.UM6.2.r2-03900-sdm660.0"

Merged 4.4.136 tag

Added Boeffla Wakelock Blocker

Fixed Exfat (Now built in kernel module)

V1.1

Decent battery life 
Enable KCAL Color Control
WireGuard Kernel Integration
Hardware intensity control
EXFAT support.
Compiled with Google Tool Chain 4.9
Built on Stable Kernel Source

