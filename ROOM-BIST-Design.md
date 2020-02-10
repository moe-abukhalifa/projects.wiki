# Headlines

This project is part of the master program lecture Test of Integrated Circuit (TIC).

The main target of this project is to implement a ROM BIST with three main parts: 
1. LFSR (Linear Shift Register) for the generation of the address at the ROM input.
2. MISR (Multiple-Input Signature Register) for the generation of the signature at the BIST output.
3. BISTCON (BIST Controller) as a simple combination of the state machine and counter to define the BIST sequence.
* The structure is presented in the figure below: 
![BIST TOp](https://raw.githubusercontent.com/moe-abukhalifa/projects/master/BIAT%20ROM%20TOP%20FIG.PNG)
* VHDL codes and test benches for LFSR8, BISTCON, and ROM1K are given during the lectures. 
### The main tasks are:
1. Organize the working library.
2. Generate **MAKE FILES** and **TCL FILES** to ease the workflow. 
3. Generate the VHDL codes for MISR32, BIST and BIST ROM TOP.
