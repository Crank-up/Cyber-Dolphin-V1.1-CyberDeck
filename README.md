For this project, you’ll need the following components:

Raspberry Pi Zero W or Zero 2

M5Stack CardKB keyboard

Waveshare Model H 3.2" IPS HDMI display

Pimoroni LiPo Amigo

Adafruit PowerBoost 1000C

2000 mAh LiPo battery

Low-profile female headers (1×6, 1×5, and 2×20 pin).
Note: From testing, soldering these directly provides a more solid and durable mounting method.

Qwiic connector

470 µF aluminum capacitor

Custom HDMI ribbon cable (Mini to Standard, 15 cm, from Aliexpress)

Right-angle Micro‑USB to USB‑C cable (15 cm, from Aliexpress)

Miscellaneous M2.5 screws and standoffs
Standoffs should be 9 mm if using standard Pi headers, or 7 mm if using short ones (based on my measurements).

Revisions for future iterations:

Add an on/off switch. This might seem minor, but currently I’m using an external switch between the battery and the LiPo Amigo. Integrating this into the PCB design would make it cleaner.

Include an external USB port on the side for added utility. (There are plenty of available pins on the Pi Zero for this.)

Consider moving from a modular design to a more permanent one. While modularity is great for a first iteration, long-term reliability requires more secure mounting.

The Waveshare display includes pogo pins for power. Adding dedicated power pads on the PCB would eliminate the need for a separate power cable, resulting in a tidier setup. (I didn’t have the display when I designed the PCB.)

The PCB width can be reduced by approximately 4 mm; the dimensions I used were slightly larger than the actual size of the CardKB.
