# About

This repository contains a 1:1 reverse-engineering of the original SYGYZY "PONG" Revision E arcade game PCB released in 1973, identical in both appearance and function. This replica board is accurate, to the trace, to the original board, preserving all "mistakes" that affect gameplay, redrawn entirely in KiCad 10. 

[Schematic PDF](./pong.pdf)

[CSV BOM](./pong.csv)

[Gerbers](./gerbers/)

[Fab Plot](./img/pong-F_Fab.svg)


## Front Copper
![Front Copper](./img/pong-F_Cu.svg)

## Back Copper
![Back Copper](./img/pong-B_Cu.svg)

## Fab Plot
![Fab Plot](./img/pong-F_Fab.svg)

This project is the first that I know of where the Atari schematic has been fully digitized and reconciled with the actual board traces via DRC. This board's schematic can be considered as error-free and definitive as the originals, due to extensive corrections done to a set of segmented schematics first drawn up by one "Dan Boris c. 2006/7, reconciled with the board traces themselves and the original 1-page Atari Schematic. For a full list of changes from Dan's Schematic, see the [Errata Section](#fixed-schematic-errata) below.

The schematics also include complete annotated fixes for all 6 known PONG bugs, as described in Dr. Hugo Holden in his [paper about pong](https://www.worldphaco.com/uploads/LAWN_TENNIS.pdf). these fixes are not incorporated into the circuit, rather annotated separately with graphic lines and dashed boxes.

# Why
My hope is that this can serve as:
1) a teaching tool for others who want to learn TTL logic
2) a diagnostic tool for those with existing pong boards
3) a source document for hobbyists that maybe want to create or modify the original board for themselves
4) a source for history and/or preservationist-minded people to appreciate the pong board digitally within a modern EDA, as PONG is considered a historically significant video game, and an impressive example of analog computing. With PONG games becoming rarer, older, and more in disrepair with each passing year, knowledge and information about the boards tend to become lost.

There are a few very useful documentation pieces out there, such as a 106-page dissection of the game by Dr. Hugo R. Holden, which I have mirrored [here](./doc/LAWN_TENNIS.pdf).

# Board Details

## Physical

* Dimensions: 15550x8660 mils excluding edge connector
* Mounting hole dimensions: 15???x8??? mils (best estimate from scan)
* DIP socket pattern: 1350x850 mils
* Closest Board Font: Routed Gothic
* Edge connector:156 mil pitch 22 position, both sides

## Components

* This board was design to accept 2 different lead spacings of axial thruhole or a radial chassis-mount 8000UF filter capacitor for the DC power supply. My assumption is this was done to source the cheapest one regardless of form factor. On the pcb file the Chassis mount is linked to the schematic while the Thruhole is placed as a board only file with 2 different pad sets

## Additional Features

* Includes period accurate DIP solderpads, including skinny and fat for solder trace clearance
* DIP solderpad dimensions
    * fat - 70mil wide x125 mil tall, 30mil hole
    * skinny - 50 mil wide, x125 mil tall
* Optional soldermask and silkscreen layers for ease of assembly and protection.
* EBOM for ease of sourcing parts

# Modifying/ Manufacturing with the PCB file

## Modifying

The file `pong.kicad_pcb` relies on installing [routed-gothic.ttf](./doc/routed-gothic.ttf). Please install before using.

## Manufacturing

If you are so inclined to manufacture this PCB for yourself, there are a few things you should consider:

* This board has not been previously fabricated from the published gerber files. Any manufacturing you commission is at your own risk and I assume no responsibility for any issues that may arise.
* For max historical accuracy, I have drawn a soldermask over the entire board, so that manufacturers know to exclude the mask everywhere. If you want a soldermask on this board, you should re-export the soldermask layer after deleting the large soldermask zone that occupies most of the board (excluding the edge finger zone)
* The silkscreen layer I have created in this file was meant to mimic the lettering and symbol styles seen on similar computer boards of the era. If you prefer to use it please also remember to re-export the soldermask layer described in the point above.
* There are some open questions in regards to what appropriate substitutions can be made regarding TTL chips on the board. Pong was built with quite a bit more sensitivity than usual to cycle timings than other systems. I am nowhere near an authority on this, but chatGPT tells me some are ok and some are not. Dr Hugo Holden mentions specifically in his paper than an NE555N NMOS timer must be used, and not a CMOS 555, to make this work correctly. below is what ChatGPT spit out:

## Tier 1 - Buy confidently as substitutes

* 74LS00
* 74LS02
* 74LS04
* 74LS10
* 74LS20
* 74LS27
* 74LS30
* 74LS74
* 74LS86
* 74LS153
* 74LS48

## Tier 2 - Good candidates, but validate in the circuit

* 74LS25
* 74LS83A
* 74LS90
* 74LS93
* 74LS161
* 74LS107A

## Tier 3 - Retain the original device type

* NE555N

# Fixed Schematic Errata

Below is my complete list of errata I found while working on this project, for either or both of dan Boris' 16-page schematics in the doc folder.
These errors were found by treating the PCB scan's traces as definitive and checking first for schematic/trace translation mistakes on my end, then if ambiguity remained referencing the original 1 page Atari schematic.

## Errors Fixed
* H1 pins 9 and 10 are switched, 9 should be connected to vreset (original atari schematic is correct)
* C5 pin mapping should be: 7-A,1-B,2-C,6-D (noted by lakeside arcade)
* G1p5 and 6 are switched, 6 should be /HVID and 5 should be /VVID (original atari schematic is correct)
* C1p12 and p13 are switched, 12 should be ATTRACT and 13 should be SC (original atari schematic is correct)
* Global net label for VPOS256 was missing between A3p15 andE2p5 on sheet "VBALLCNTR" (original schematic showed this connection)
* Connection for net "VPOS16" was missing between A3p14 and C3p2 on sheet "VBALLCNTR"(original schematic showed this connection)
* Connection for net "VPOS32" was missing between A3p13 and C3p4 on sheet "VBALLCNTR" (original schematic showed this connection)
* A2A was erroneously labeled as H2A on sheet "VBALLCTRL" on the 2007 revision of the schematic.
* Some pin mappings between A3 and B3 were incorrect. pins 1 should connect together to +3v, and A3 pin 10 connect with B3p7 to +5V
* F5p2 and 3 are switched, p2 should be "R" and 3 should be the "MISSED" net (original schematic showed this connection)
* Added global net label "R" between H3p8 and H4p5 (original schematic showed this connection)
* Added global net label "L" between H3p8 and H4p13 (original schematic showed this connection)
* On Paddle2 A8p8,11 were mismapped to A7p4,5. A8p8 maps to A7p5, relabeled as C2, A8p11 maps to A7p4 and relabeled as D2. the original schematic is correct but it is hard to read.
* On Paddle1 A7p9,10,12 were mismapped to pins 9,12+1,and 8 respectively. they have been corrected to match the original schematic
* G5p1 and G5p2 were swapped, 1 should be "4V" and "2" should be "VBLANKING" 
* Connected B5p10 to the pullup network. Original schematic showed this connection.
* Connected A3p1 and B3p1 to the pullup net instead of +5V
* Added E7p10 and E7p13 to the pullup net. this was not on any schematic but was present on the traces.
* E7p1 and E7p4 are not connected. Only p1 is connected to the pullup network. p4 is unconnected.
* B7p4 & B7p5 were swapped, p4 should connect to /HSYNC net.
* The 8000UF, 250UF, and 5UF 10V capacitors were not marked as polarized.
* Transistors were either mislabeled or not appropriate for board. should be 2N3904 and 2N3906 transistors
* Q1 symbol mas mirrored and pins mislabeled. Pin 1= emitter.
* G3p4 & G3p5 were swapped, p4 should go to F3p6
* HBALLCTRL net label between H4Bpin6 and H4C pin 9 was erroneously labeled "Bb", should be "Ba"
* H5p4 and H5p5 were swapped, H5p5 should connect to G5p6
* Added missing "SRST" net label on "SCORECNTR" by pin 13
* Placed a "STOP G" net label between B2p3 and E4p9
* Net label between B9p5 and ground changed to "14" from "19"
* A9p5 and B9p5 555 timers showed the capacitor as part of the "14" and "18" nets. In fact they are behind the resistors
* B5p8 should be part of net "SERVE", not p9
* B5p9 should be a part of net "/SERVE"
* Schematics did not show a connection between F4 pin 5 and g4 pin 5. establlished an unknown net to connect them, and removed a capacitor symbol that appears duplicated
* E7p3 was mistakenly tied to the "CLOCK" net. it should be in the "HRESET" net
* Video sync resistor 22K was mislabeled, actually 2.2K
* The pull-up resistor network is actually composed of 2 resistors, one left of D9 and one left of B4. I have added another corresponding resistor to the schematic. I also added independent net labels to them and reassigned the appropriate pins, as some ICs are connected only to one or the other

## Clarifications

* Made some general reduction in wires by increasing use of global net labels
* Renamed net "HBLANK" to "HBLANKING" to enforce like nets for DRC
* Renamed G7p10 net from "~HBLANK" to "/HBLANKING" to indicate like nets
* Renamed net "CLK" as "CLOCK" to clarify they are the same net
* Renamed nets "V RESET", "H RESET", "/V RESET", "/H RESET" to same without spaces for DRC consistency.
* Renamed net on "SOUND" between C2p6 and C3p1 as "HIT SOUND" from "HIT SOUND EN". removed net label "HIT SOUND" from C3p3. this was done to enforce like nets
* connected F2p3 and F2p11 to the pullup net. pins were not notated on any schematic but traces show them connected to the net.
* Reworked the depiction of the power network to be more clear. created pullup network "P/U" instead of the older style resistor symbol with arrow
* E4p10 removed "COMP SYNC" net label and connected the sum resistor R5 directly to the pin
* Changed "/" on nets to wrapped ~{} format to show bar over applicable nets

# Plan/Progress

I have been working on this board on and off as other projects in my life come and go. If you have interest in this project, such as contributing information about the board, furthering the project, or whatever else, feel free to submit a PR or reach out.

## Roadmap

Below is the roadmap to see this project to completion, based on my guess of how things will proceed:

1. Initial Schematic drawing - DONE
2. PCB Border and component layout - 100% Complete
3. Initial tracerouting front - 100% Complete
4. Initial tracerouting back - 100% Complete
5. Initial DRC check - 100% Complete
6. Second Schematic editing pass - 100% Complete
7. Second DRC check - 100% Complete
8. Dimensional checks (mils grid compliance, edge connector sizing, H/V alignment of vias) - 90% Completed
9. DIP Solderpad resizing/matching to reference - 100% complete
10. other component footprint creation -100% Complete
11. Trace path final sizing arcing, angling, corner squaring - 50% Complete
12. Final DRC check - 0% Complete
13. First prototype - 0% Complete
14. ???
15. Profit?

## Future Plans

Stay tuned for future info on "pongprobe", a diagnostic tool I would like to design that plugs into the edge connector of the pong board and provides diagnostic information to the user about faults on the board, to make troubleshooting easier.

I would also like to create "pong2", a modernized version of PONG that utilizes the newer, power efficient ttls and perhaps less of them in a smaller package, while correcting all the errors.
