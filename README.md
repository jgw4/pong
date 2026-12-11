# About This Project

This repository contains an in-progress 1:1 reverse-engineering of the original SYGYZY "PONG" Revision E arcade game PCB released in 1972, in both appearance and function. This replica board is accurate, to the trace, to the original board, preserving all "mistakes" found on the original board that affect gameplay. 

A series of schematics exist natively in KiCad based on a schematic created previously by Dan Boris (see [PongSchematic.pdf](./doc/PongSchematic.pdf)), which itself was based off an original set of hand-drawn Atari schematics. This schematic will ultimately be reconciled against a trace-by-trace rebuild of the board from a scanned desoldered board, with the board traces being treated as the definitive connection. Many errors in the contemporary schematics were discovered using this method, and the full list is described below in the [Errata Section](#fixed-schematic-errata).


My hope is that this can serve as:
1) a teaching tool for others who want to learn TTL logic
2) a diagnostic tool for those with existing pong boards
3) a source document for hobbyists that maybe want to create or modify the original board for themselves
4) a source for history and/or preservationist-minded people to appreciate the pong board digitally within a modern EDA, as PONG is considered a historically significant video game, and an impressive example of analog computing. With PONG games becoming rarer, older, and more in disrepair with each passing year, knowledge and information about the boards tend to become lost.

There are a few very useful documentation pieces out there, such as a 106-page dissection of the game by Dr. Hugo R. Holden, which I have mirrored within /doc/ in this repository.

# About the board

## Physical

* Dimensions: 15550x8660 mils excluding edge connector
* Mounting hole dimensions: 15000x8000 mils (best estimate from scan)
* DIP socket spacing: 1350x850 mils
* Closest Board Font: Routed Gothic
* Edge connector:156 mil pitch 22 position, both sides

## Components

* Fun fact: this board was design to accept both axial Thruhole and radial chassis-mount 8000UF filter capacitors for the DC power supply. My assumption is this was done to source the cheapest one regardless of form factor. On the pcb file the Chassis mount is linked to the schematic while the Thruhole is placed as a board only file

## Additional Features

* Includes period accurate DIP solderpads, including skinny and fat for solder trace clearance
* DIP solderpad dimensions
    * fat - 70mil wide x125 mil tall, 30mil hole
    * skinny - 50 mil wide, x125 mil tall
* Optional soldermask and silkscreen layers for ease of assembly and protection.
* EBOM for ease of sourcing parts

# Modifying/ Manufacturing with the PCB file

## Modifying 
The pcb file relies on the "Routed Gothic" ttf. please install before using.
the tracks are partially created with the plugin "round tracks".

## Manufacturing

If you are so inclined to manufacture this PCB for yourself, there are a few things you should consider:

* For max historical accuracy, refrain from sending the silkscreen or soldermask files to the manufacturer. The original boards can appear green, but I think that was actually the bare board material color most used at the time. Modern boards are often beige/ off-white before the soldermask is applied. You could modify the board to apply a soldermask to all traces and graphics to mimic the original color scheme but I am not sure how that will turn out in practice.
* the silkscreen layer I have created in this file was meant to mimic the lettering and symbol styles seen on similar computer boards of the era. I understand however many may find it against the spirit of pong modding to apply a soldermask since it makes it much harder to solder to traces. however if you are looking for a cycle-accurate, long-lasting reproduction I would reccomend the soldermask and silkscreen too, if you are a newbie.
* there are some open questions in regards to what appropriate substitutions can be made regarding TTL chips on the board. Pong was built with quite a bit more sensitivity than usual to cycle timings than other systems. I am nowhere near an authority on this, but chatGPT tells me some are ok and some are not. Dr Hugo Holden mentions specifically in his paper than an NE555N NMOS timer must be used, and not a CMOS 555, to make this work correctly. below is what ChatGPT spit out:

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

* H1C pins 9 and 10 are switched, 9 should be connected to vreset (original atari schematic is correct)
* C5 pin mapping should be: 7-A,1-B,2-C,6-D (noted by lakeside arcade)
* G1B pins 5 and 6 are switched, 6 should be /HVID and 5 should be /VVID (original atari schematic is correct)
* C1D PINS 12 and 13 are switched, 12 should be ATTRACT and 13 should be SC (original atari schematic is correct)
* Global net label for VPOS256 was missing between pins 15 of A3 and pin 5 of E2B on sheet "VBALLCNTR" (original schematic showed this connection)
* Connection for net "VPOS16" was missing between A3 pin 14 and C3 pin 2 on sheet "VBALLCNTR"(original schematic showed this connection)
* Connection for net "VPOS32" was missing between A3 pin 13 and C3 pin 4 on sheet "VBALLCNTR" (original schematic showed this connection)
* Renamed net on "SOUND" between C2A pin 6 and C3A pin 1 as "HIT SOUND" from "HIT SOUND EN". removed net label "HIT SOUND" from pin 3 of C3A. this was done to enforce like nets
* A2A was erroneously labeled as H2A on sheet "VBALLCTRL" on the 2007 revision of the schematic.
* some pin mappings between A3 and B3 were incorrect. pins 1 should connect together to +3v, and A3 pin 10 connect with B3 pin 7 to +5V
* F5A pins 2 and 3 are switched, pin 2 should be "R" and 3 should be the "MISSED" net (original schematic showed this connection)
* Added global net label "R" between H3B pin 8 and H4B pin 5 (original schematic showed this connection)
* Added global net label "L" between H3B pin 8 and H4D pin 13 (original schematic showed this connection)
* Renamed net "CLK" as "CLOCK" to clarify they are the same net
* Renamed nets "V RESET", "H RESET", "/V RESET", "/H RESET" to same without spaces for DRC consistency.
* on Paddle2 Pins 8,11 on A8 were mismapped to A7 pins 4,5. A8 pin 8 maps to A7 pin 5, relabeled as C2, A8p11 maps to A7p4 and relabeled as D2. the original schematic is correct but it is hard to read.
* on Paddle1 pins 9,10, and 12 of A7 were mismapped to pins 9,12+1,and 8 respectively. they have been corrected to match the original schematic
* G5A had pin 1 and 2 connections and net labels swapped for pins 1 and 2, 1 should be "4V" and "2" should be "VBLANKING" 
* Renamed G7 pin 10 net from "~HBLANK" to "/HBLANKING" to indicate like nets
* In progress: reworked the depiction of the power network to be more clear. created pullup network "P/U" instead of the older style resistor symbol with arrow
* Connected B5 pin 10 to the pullup network. original schematic showed this connection.
* connected pins 3 and 11 of F2 to the pullup net. pins were not notated on any schematic but traces show them connected to the net.
* connected pin 10 of UC8 to the pullup net, after /SRST.
* connected pins 1 of A3 and B3 to the pullup net instead of 5V
* added E7 pins 10 and 13 to the pullup net. this was not on any schematic but was present on the traces.
* E7 pins 1 and 4 are not connected. only pin 1 is connected to the pullup network. pin 4 is unconnected.
* B7 pins 4 and 5 were swapped, 4 should connect to /HSYNC net.
* The 8000UF capacitor was not marked as polarized. this has been corrected
* Transistors were either mislabeled or not appropriate for board. should be 2N3904 and 2N3906 transistors
* Q1 symbol mas mirrored, pins mislabeled. pin 1= emitter
* G3 pins 4 and 5 were swapped, 4 should go to pin 6 of F3
* HBALLCTRL net label between H4Bpin6 and H4C pin 9 was erroneously labeled "Bb", should be "Ba"
* "H5" pins 4 and 5 were swapped, H5p5 should connect to G5p6
* Added missing "SRST" net label on "SCORECNTR" by pin 13
* E4p10 removed "COMP SYNC" net label and connected the sum resistor R5 directly to the pin
* Placed a "STOP G" net label between pin 3 of B2 and pin 9 of E4
* Renamed net "HBLANK" to "HBLANKING" to enforce like nets for DRC
* net label between B9 pin 5 and ground was "19", should be "14"
* pin 5 outs on A9 and B9 555 timers showed the capacitor as part of the "14" and "18" nets. in fact they are behind the resistors
* B5 pin8 should be part of net "SERVE", not pin 9
* B5 pin9 should be a part of net "/SERVE"
* Schematics did not show a connection between F4 pin 5 and g4 pin 5. establlished an unknown net to connect them, and removed a capacitor symbol that appears duplicated
* Pin 3 or E7 was mistakenly tied to the "CLOCK" net. it should be in the "HRESET" net
* made some general reduction in wires by increasing use of global net labels
* A3 and B3 pins 1 were shown all going to the pullup/5v, they actually belong to separate nets


# Plan/Progress

I have been working on this board on and off as other projects in my life come and go. If you have interest in this project, such as contributing information about the board, furthering the project, or whatever else, feel free to submit a PR or reach out.

## Front of Board Progress
![progress front](./img/progressfront.png)

## Back of Board Progress
![progress back](./img/progressback.png)

## Roadmap

Below is the roadmap to see this project to completion, based on my guess of how things will proceed:

1. Initial Schematic drawing - DONE
2. PCB Border and component layout - 100% Complete
3. Initial tracerouting front - 100% Complete
4. Initial tracerouting back - 100% Complete
5. Initial DRC check - 100% Complete
6. Second Schematic editing pass - 100% Complete
7. Second DRC check - 100% Complete
8. Dimensional checks (mils grid compliance, edge connector sizing, H/V alignment of vias) - 0% Completed
9. DIP Solderpad resizing/matching to reference - 100% complete
10. other component footprint creation
11. Trace path final sizing arcing, angling, corner squaring - 0% Complete
12. Final DRC check - 0% Complete
13. First prototype - 0% Complete
14. ???
15. Profit?

## Future Plans

Stay tuned for future info on "pongprobe", a diagnostic tool I would like to design that plugs into the edge connector of the pong board and provides diagnostic information to the user about faults on the board, to make troubleshooting easier.

I would also like to create "pong2", a modernized version of PONG that utilizes the newer, power efficient ttls and perhaps less of them in a smaller package, while correcting all the errors.
