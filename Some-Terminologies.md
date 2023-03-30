

# Logic cells

* An FPGA contains a large number of logic cells. 
* Each logic cell
can be configured to implement a certain set of functions.
* Each logic cell has a fixed number of inputs and outputs.
### Logic cells used in FPGAs are of two types
1. Multiplexer based logic cells (e.g. Actel FPGAs)
2. Memory based logic cells (e.g. Xilinx FPGAs)

## 1. Multiplexer Based Logic Cells

A multiplexer-based logic module is typically composed of a tree of 2-to-1 MUXes

<img src="https://user-images.githubusercontent.com/126483491/228762361-2e6deebe-efa4-40a1-bce2-30156581816a.png" height="300" width="700" >

## 2. Memory Based Logic Cells

* A memory based logic cell is also called look-up table (LUT) based logic cell
* A lookup table (LUT) is a digital circuit that can be used to implement any Boolean function in FPGA design.
* D flip-flops can be included in LUT based logic cells to implement sequential circuits.

![image](https://user-images.githubusercontent.com/126483491/228763693-46479ac1-7e68-49e3-be3d-8e0ab8254e8f.png)


# Block RAM

* Block RAMs (or BRAM) stands for Block Random Access Memory
* Block RAMs are used for storing large amounts of data inside of your FPGA
* There are four commonly identified components on an FPGA datasheet. They are:
  1. Flip-Flops
  2. Look-Up Tables
  3. Block RAM
  4. Digital Signal Processors (DSPs)
* Block RAM is one of them
* Usually the bigger and more expensive the FPGA, the more Block RAM it will have on it
* Each FPGA has a different amount of Block RAM, so depending on our application we may need more or less Block RAM. 





