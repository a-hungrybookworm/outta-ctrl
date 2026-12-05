
# Outta-Ctrl

A custom 64-key tactile mechanical keyboard designed from scratch - including a custom PCB, case, firmware, and even keycaps. 

<img width="1377" height="540" alt="Header_image" src="https://github.com/user-attachments/assets/9b48e887-3c2d-4cf5-8812-c64728dcfff7" />

## Features
* Custom PCB & layout
* 3D designed sandwich-mount case
* Custom RMK firmware
* Tactile MX-compatible switches
* Screw-in stabilisers
* Custom keycaps

## Components 
* Custom PCB
* 3D-printed case
* Tactile Gateron switches
* 1N4148 diodes
* Raspberry Pi Pico 
* Clear screw-in stabilizers
* Blank white (soon-to-be-doodled-on) keycaps

## Design Process
Initially, I planned the 64-key layout for my keyboard, and decided which components I would use. 

I then designed the PCB in KiCAD. I initially figured out which libraries/ footprints to use, connected them to form the keyboard matrix (row-to-col) and finally arranged the components and routed the traces.

Next, I learnt how to 3D model in Onshape, while simultaneously modelling the [case](https://cad.onshape.com/documents/6f7a7e00666188f7ad4cf98b/w/f1435142402e02a68e5f24dd/e/d5e9a1b6849998dde5a38184). I used a sandwich mount for its simplicity, but ended up removing the top (above the plate) to cut costs, and split the case as it was too big for the bed size. 

Finally, I wrote the RMK firmware, which I will flash to my Pi Pico to control the keyboard.

## Why I built it
I've been fascinated by understanding how most everyday objects work, and when I saw a HackClub programme offering to teach me how to build one of them, a keyboard, I was thrilled. Finally, I had the opportunity to learn how to design keyboard PCBs, model their cases, write their custom firmware, and deeply understand how these devices function.

## Challenges
While designing the keyboard, I found several tasks challenging, such as
* understanding the specifications and limitations of the different components
* accounting for all the specific holes and features of the components while designing the 3D models
* finding footprints/ 3D models for my components
* finding keycaps for my design size

## What I learnt
I started this ambitious project with no experience at all, and only a list of tutorials (credit to [Keeb](keeb.hackclub.com)). Now, I've learnt so much, including (sequentially) - 
* how Github repositories function 
* how to write in Markdown, and how to write a readme
* how to design a PCB in KiCAD
* the matrix layout/schematic required for keyboard PCBs
* how to use Onshape for 3D designing
* the different keyboard mounting styles, and parts of a case
* what keyboard firmware does, and how to write it
* about different keyboard components, and their functions

## Images 

__Schematic__:

<img width="1292" height="706" alt="Schematic" src="https://github.com/user-attachments/assets/95da6ae8-050a-4e0c-8f9e-c86b718c7220" />


__Routed PCB__: 

 <img width="1219" height="444" alt="Routed" src="https://github.com/user-attachments/assets/b0076d37-0862-4ace-8045-c0773ef839b3" />

**3D Models:**


 __Plate__:

<img width="1354" height="545" alt="Plate" src="https://github.com/user-attachments/assets/b8aab294-1011-464b-ab19-800f72fbe7cd" />

 __Base__:
 
<img width="1450" height="650.5" alt="case" src="https://github.com/user-attachments/assets/69fceaee-b74b-4ead-9659-bacdc523283c" />

__Assembly__:

(without all keycaps/ stabs)

<img width="1302" height="552" alt="Assembly" src="https://github.com/user-attachments/assets/de8ac19b-dd45-41ae-b490-16fe86362277" />

# Bill of Materials (BOM)

| SI No. | Name | Notes | Quantity | Price / Unit (INR) | Shipping (INR) | Total (INR) | Running Total (INR) | Price/Unit (USD) | Total (USD) | Running Total (USD) | Link | Vendor |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 1 | Gateron G Pro 3.0 Brown Tactile Switches (Pack of 10) | MX-compatible Switches | 7 | 190 | 0 | 1330 | 1330 | 2.02 | 14.15 | 14.15 | [Switch](https://stackskb.com/store/gateron-g-pro-3-0-brown-ks-9-tactile-switch-pack-of-10/) | StacksKB |
| 2 | PCB (manufactured by Robu) | Manufactured by Robu | 5 | 1066.60 | 0 | 5333 | 6663 | 11.35 | 56.73 | 70.88 | [PCB_Robu](https://github.com/a-hungrybookworm/outta-ctrl/blob/main/BOM/PCB_Quote.png) | Robu |
| 3 | Durock Clear Screw-In Stabilizers V2 | Screw-in stabilisers | 1 | 1650 | 0 | 1650 | 8313 | 17.55 | 17.55 | 88.44 | [Stabs](https://stackskb.com/store/durock-clear-screw-in-stabilizers-v2/) | StacksKB |
| 4 | 1N4148 Diodes | Keyboard matrix | 65 | 1.07 | 49 | 118.55 | 8431.55 | 0.01 | 1.26 | 89.70 | [Diodes](https://robu.in/product/1n4148-1w-zener-diode-pack-of-50/) | Robu |
| 5 | Raspberry Pi Pico | MCU | 1 | 422 | 0 | 422 | 8853.55 | 4.49 | 4.49 | 94.19 | [Pico](https://robu.in/product/raspberry-pi-pico/) | Robu |
| 6 | Brass Threaded Inserts | M3x6mm | 8 | 2.80 | 0 | 22.40 | 8875.95 | 0.03 | 0.24 | 94.43 | [Heat Set Insert](https://onlyscrews.in/products/m3-x-6mm-brass-threaded-inserts?variant=49418769203513) | OnlyScrews |
| 7 | M3 X 10mm Phillips Pan head Screw | M3x10mm, shipping includes taxes | 8 | 0.66 | 73.98 | 79.26 | 8955.21 | 0.01 | 0.84 | 95.27 | [Screws](https://onlyscrews.in/products/m3-x-10mm-phillips-pan-head-mild-steel-with-zinc-blue-plating-screw-dia-3mm-length-10mm?variant=52636241887545) | OnlyScrews |
| 8 | Blank White Cherry Profile Keycaps | For later customization | 1 | 1000 | 0 | 1000 | 9955.21 | 10.64 | 10.64 | 105.91 | [Keycaps](https://stackskb.com/store/stackspbt-blank-white-cherry-profile-keycaps-113-key/) | StacksKB |
| 9 | 7u Spacebar | Custom key | 1 | 300 | 0 | 300 | 10255.21 | 3.19 | 3.19 | 109.10 | [Spacebar](https://curiositycaps.in/products/7u-spacebar-replacement-key) | CuriosityCaps |
| 10 | 3D Print | Case! | 1 | 1333.86 | 100 | 1433.86 | 11689.07 | 14.19 | 15.25 | 124.35 | [3DP_Quote](https://github.com/a-hungrybookworm/outta-ctrl/blob/main/BOM/3D_Printing_Quote.png) | Printing Legion |
|  | **Total (with shipping)** |  |  |  |  |  | **11689.07** |  |  | **124.35** |  |  |

**Exchange rate used:** ₹94 ≈ $1  
**Grand total:** ₹11,689.07 / **$124.35**

## Credits
This project was made possible through open-source hardware and design resources, and continuous support from the mechanical keyboard community. A special thank-you to the Hackclub YSWS Keeb, for inspiring me to take up this project, guiding me along the way, and most importantly, funding this project.
