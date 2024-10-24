# Overview
For my final project I will implement a driver to be used with the Avnet MicroZed™ boards to get access to a RAM memory block present on the board. This driver will allow to used that memory block as a dual port shared memory used by both the arm processor and the fpga design.

![Block Diagram](../../../Corso3/week1/disegno.png)

---

# Target Build System
AMD/Xilinx Petalinux 

---

# Hardware Platform
I plan to use the following hardware: Avnet Microzed board with Zynq7010/7020 fpga. 
MicroZed™ is a low-cost SOM that is based on the AMD Xilinx Zynq®-7000 SoC. In addition to the Zynq-7000 SoC, the module contains the common functions and interfaces required to support the core of most SoC designs, including memory, configuration, Ethernet, USB, and clocks. On the bottom side of the module, MicroZed contains two 100-pin I/O headers that provide connection to two I/O banks on the programmable logic (PL) side of the Zynq-7000 SoC device. When plugged onto a user designed baseboard or carrier card, these 100-pin connectors provide connectivity between the Zynq-7000 SoC PL I/Os and the user circuits on the carrier card. MicroZed also includes on-board power regulation that supports 5 V input with an option to support 12 V input.

I plan to create a specific repository for the Xilinx Petalinux Yocto operative system environment and another repository for the software development.

All the board documentation can be found at this address:

https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/microzed

Petalinux Documentation can be found at this address:

https://docs.amd.com/r/en-US/ug1144-petalinux-tools-reference-guide

I plan to source the hardware by myself.

---

# Open Source Projects Used
N/A

---

# Previously Discussed Content
I plan to use some contents covered in previous assignments, lectures, or book sections as a basis for this project. In particular I plan to adapt the aesdchar driver to the needs I have: to get access to a block of SRAM not used as processor memory but present on the Microzed™ board.

---

# New Content
The new content I plan to cover with my assignment is to use the principle of the circular buffer device adapting it to provide the access to a block of RAM present in the board RAM but that has been defined as not usable by the ARM microprocessor. In this way it is possible to create a memory having a double access: by the microprocessor and by the fpga. This allows a fast data transfer between the hardware and the software without the need to use the processor for the control of the data transfer.

---

# Shared Material
No shared material

---

# Source Code Organization

Petalinux Yocto Repository will be hosted at https://github.com/bertac64/final-project-repository-bertac64

Application code will be hosted in a repository at [TBD]

---

## Team project members:

bertac64

---

# Schedule Page
Link to shared schedule wiki page:
https://github.com/cu-ecen-aeld/final-project-bertac64/wiki/Final-Project-Assignment-Schedule
