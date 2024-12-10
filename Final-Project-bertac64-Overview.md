# Overview
For my final project I will implement a driver to be used with the Avnet MicroZed™ boards to get access to a RAM memory block present on the board not enabled to be used as microprocessor RAM. This driver will allow to use that memory block as a dual port shared memory used by both the arm processor and the fpga design.

![Block Diagram](./disegno.png)

At the moment the Sprint1 is completed. Sprint1 required the execution of two types of activity: the creation and compilation of a Petalinux (Yocto) project based on the microzed board and the creation of the core of a server software able to create a client server communication. This software will be installed, at the end of the project, in the petalinux source code to be used with the arm processor of the fpga present in the microzed board.

Sprint2 is completed. About the issue 3: the epxcore server program has been modified inplementing commands to interact with the microzed board (FPGA) allowing to rerad and write registers and memory. The program has been compiled and integrated into the petalinux filesystem. About the issue 4: the kernel module has been developed and integrated into the petalinux filesystem. The compiled filesystem has been tested on QEMU showing that both the module and the server application are loaded at the startup.

Filesystem compiled:
![filesystem_compiled](https://github.com/user-attachments/assets/e658ea17-fde2-44b1-9226-7f715ca12cb3)

QEMU boot screenshot:

![qemu_boot](https://github.com/user-attachments/assets/53719473-b647-4ffb-80d8-81660c745c11)

Sprint3 completed. The epxcore server is running properly on the hardware. It is possibler communicate with the board and have access to the memory shared with the fpga to trasfer easily the acquired data to the clients.
Telnet communication with the board:
![telnet](https://github.com/user-attachments/assets/4b1090c5-aa9b-4701-adf4-7cb2a4c13825)

SSH access to the board with check of the "epsmdrv0" device presence:
![ssh](https://github.com/user-attachments/assets/86b8c6b6-270e-4469-af73-bb3a708ab621)

The presence of the device says that the driver is up and works.

This allows to state that the project is completed and that server and driver are runnung successfully.
---

# Target Build System
AMD/Xilinx Petalinux 2023.2. It is a Yocto modified by Xilinx to be used on the FPGA soft processors or on the arm processors integrated in some FPGAs like the Zynq-7000.

---

# Hardware Platform
I plan to use the following hardware: Avnet MicroZed™ board with Zynq7020 fpga. 
MicroZed™ is a low-cost SOM that is based on the AMD Xilinx Zynq®-7000 SoC. In addition to the Zynq-7000 SoC, the module contains the common functions and interfaces required to support the core of most SoC designs, including memory, configuration, Ethernet, USB, and clocks. On the bottom side of the module, MicroZed™ contains two 100-pin I/O headers that provide connection to two I/O banks on the programmable logic (PL) side of the Zynq-7000 SoC device. When plugged onto a user designed baseboard or carrier card, these 100-pin connectors provide connectivity between the Zynq-7000 SoC PL I/Os and the user circuits on the carrier card. MicroZed™ also includes on-board power regulation that supports 5V input with an option to support 12V input.

I plan to use a project repository where to build the Xilinx Petalinux Yocto operative system, the driver and the server software development.

All the board documentation can be found at this address:

https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/microzed

Petalinux Documentation can be found at this address:

https://docs.amd.com/r/en-US/ug1144-petalinux-tools-reference-guide

I plan to source the hardware by myself.

---

# Open Source Projects Used
At the beginning it was not foreseen to use other Open Source Projects than Yocto. Petalinux is not an Open Source project, but it is based on Yocto. Creating the server application I found more useful to use Eclipse 2024 as IDE to write the code and manage the server project.

---

# Previously Discussed Content
I plan to use some contents covered in assignments 6 and 8, and the Linux Device Driver Ed.3 book chapters from 1 to 6 as a basis for this project. In particular I plan to design my driver following the aesdchar driver design adapting it to the needs I have: to get access to a block of DDR3 RAM not used as processor memory RAM but present on the Microzed™ board.

---

# New Content
The new contents I plan to cover with my assignment are:
1. use of linux into fpga integrated microprocessors
2. create a device driver able to provide the access to a block of DDR3 RAM present in the FPGA based board RAM that has been defined as not usable by the ARM microprocessor. In this way it is possible to create a shared block of memory having a double access: by the microprocessor and by the fpga. This allows a fast data sharing between the hardware and the software without the need to use the processor to the control of the data transfer coming from the fpga peripherals.
3. This project allowed me to discover and use the platform devices and drivers. This item was not discussed during the course but it is very interesting.

---

# Shared Material
No shared material

---

# Source Code Organization
The source code organization is the following:

The Petalinux project working folder, named "mzsmd", containing the results of the compilation work, will be hosted at:
https://github.com/bertac64/final-project-repository-bertac64

The application code (server) will be hosted in a specific folder of the final project repository and named "epxcore" hosted at https://github.com/bertac64/final-project-repository-bertac64

---

## Team project members:

bertac64

---

# Schedule Page
Link to shared schedule wiki page:
https://github.com/cu-ecen-aeld/final-project-bertac64/wiki/Final-Project-Assignment-Schedule

Link to the final project schedule page:
https://github.com/users/bertac64/projects/1/views/1
