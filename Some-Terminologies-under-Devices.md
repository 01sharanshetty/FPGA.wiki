
![FPGA-Architecture](https://user-images.githubusercontent.com/126483491/229416492-f2554647-f5d7-41fc-9652-9530e58195ea.png)

<img src="https://user-images.githubusercontent.com/102989131/229052848-0dff8a74-905c-4da9-8972-408737b45278.png" height=500, width=500>

![image](https://user-images.githubusercontent.com/126483491/229416358-77c02217-eb0b-499f-ba1f-dcf1e217438f.png)

* Each CLB has 2 slices
* These two slices do not have direct connections to each other, and each slice is organized as a column

![image](https://user-images.githubusercontent.com/126483491/229470335-5ec3bb75-4d3e-484b-bf38-6261fc597598.png)



# Logic cells

* An FPGA contains a large number of logic cells. 
* Each logic cell
can be configured to implement a certain set of functions.
* Each logic cell has a fixed number of inputs and outputs.
 Memory Based Logic Cells

* A memory based logic cell is also called look-up table (LUT) based logic cell
* A lookup table (LUT) is a digital circuit that can be used to implement any Boolean function in FPGA design.
* D flip-flops can be included in LUT based logic cells to implement sequential circuits.

![image](https://user-images.githubusercontent.com/126483491/228763693-46479ac1-7e68-49e3-be3d-8e0ab8254e8f.png)


## Difference between CLBs and Logic cells

|     CLB     |    Logic cells    |
|------------ | ----------------- |
|1. A configurable logic block (CLB) is a basic building block of an FPGA that can be configured to implement any desired digital logic function.            |1. A logic cell, on the other hand, is a fundamental element within a CLB that performs a specific logic function. |
|2. A CLB is a larger, more complex structure that typically contains multiple logic cells |2. A logic cell is a basic building block within a CLB|

A configurable logic block (CLB) is a basic building block of an FPGA that can be configured to implement any desired digital logic function. A CLB typically consists of a group of configurable logic cells along with other associated components such as multiplexers and routing resources.

A logic cell, on the other hand, is a fundamental element within a CLB that performs a specific logic function.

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


## Different BRAM Configurations

### 1. Single Port BRAM Configuration

The Single Port Block RAM configuration is useful when there is just one interface that needs to retrieve data. This is the simplest configuration
One example would be storing Read-Only Data that is written to a fixed value when the FPGA is programmed.

![image](https://user-images.githubusercontent.com/126483491/228814246-0b55b6e3-9dce-4e5e-8323-431155cbc238.png)



### 2. Dual Port BRAM Configuration

The Dual Port Block RAM (or DPRAM) configuration behaves exactly the same way as the single port configuration, except you have another port available for reading and writing data. Both Port A and Port B behave exactly the same. Port A can perform a read on Address 0 on the same clock cycle that Port B is writing to address 200. Therefore a DPRAM is able to perform a write on one address while reading from a completely different address.

![image](https://user-images.githubusercontent.com/126483491/228814158-02699513-f434-4c68-852b-2b9bdb3636c6.png)


### 3. FIFO BRAM Configuration

FIFO means First In First Out and they are used all over the place in FPGA design. Any time you need to buffer some data between two interfaces you’ll use a FIFO. Or if you want to cross clock domains, or if you want to buffer a row of image data and manipulate it, or if you want to send data off-chip to a DDR memory, these all require the use of a Block RAM FIFO.

![image](https://user-images.githubusercontent.com/126483491/228819205-03de837f-66b2-4642-b9f3-cf199ff06181.png)

# DSP slices (Digital Signal Processing slices)

* DSP slices (Digital Signal Processing slices) are specialized hardware blocks found in FPGAs (Field Programmable Gate Arrays) that are designed to perform digital signal processing operations.
* DSP slices are composed of configurable arithmetic logic units (ALUs) that can be programmed to perform complex math operations such as multiplication, addition, subtraction, and division on digital signals.
* DSP slices are often used in applications that require digital signal processing, such as video and audio processing, wireless communication, radar, and medical imaging. They can also be used to implement other functions that require complex arithmetic operations, such as encryption and decryption.
* The number of DSP slices available in an FPGA varies depending on the specific device, and the number of slices required for a particular application will depend on the complexity of the processing required.

Each slice in Spartan-6 consists of four 6-input Look-Up Tables (LUTs) and eight flip-flops. 

![image](https://user-images.githubusercontent.com/126483491/229474754-8108051f-6fca-4664-8ebe-3b1f74edd32b.png)


6-input LUT can be two 5-input LUTs with common inputs

![image](https://user-images.githubusercontent.com/126483491/229477141-cdb74793-49e2-4e1e-9fda-1bda0b8ae117.png)

![image](https://user-images.githubusercontent.com/126483491/229479312-6c7924f1-6f68-4689-9ba9-9b923a1bd1aa.png)


|SLICEM|SLICEL|SLICEX|
|------|------|------|
|      |      |      |
|      |      |      |


#  I/O Pins

I/O (input/output) pins refer to the physical pins on the device that can be configured to either input or output digital signals. These pins are used to interface with external devices and are a critical component in any digital design.

# Clock management
Clock management in the Spartan-6 FPGA refers to the set of features and resources that are used to manage clock signals in a design.

### Some of the key clock management resources in the Spartan-6 include:

* **Digital Clock Managers (DCMs):** DCMs are used to generate and clean up clock signals. They can be used to adjust the phase and frequency of a clock signal, as well as to multiply or divide its frequency.

![image](https://user-images.githubusercontent.com/126483491/229482567-102fb953-a7e3-43da-833b-1212db25eb33.png)


* **Phase-Locked Loops (PLLs):** PLLs are used to generate stable, high-quality clock signals. They can be used to generate a wide range of frequencies, and they can be programmed to tolerate variations in temperature, voltage, and other environmental factors.

* Input Delay Blocks (IDELAYs): IDELAYs are used to adjust the phase of incoming clock signals in order to meet timing requirements. They can be used to align multiple clock domains or compensate for skew between different parts of the design.

* Output Delay Blocks (ODELAYs): ODELAYs are used to adjust the phase of outgoing clock signals in order to meet timing requirements. They can be used to align clock signals with data signals or compensate for delay through the design.

![image](https://user-images.githubusercontent.com/126483491/229488774-ec7f55fe-2599-4b19-b5ba-4f97415bb237.png)




# Power Management

The Spartan-6 FPGA includes a range of power management features, including clock gating, power gating, and dynamic voltage scaling. These features allow the device to reduce power consumption when certain parts of the design are not being used or when the device is operating at a lower performance level.

* **Clock gating:** Clock gating is a technique used to reduce power consumption in digital circuits by disabling the clock signal to parts of the circuit that are not currently being used. In clock gating, a control signal is used to enable or disable the clock signal to specific parts of the circuit. By disabling the clock signal to unused parts of the circuit, the power consumption of the circuit is reduced.

![image](https://user-images.githubusercontent.com/126483491/229484835-94757e67-cd93-4063-832a-7ee435b8574a.png)


* **Power gating:**  Power gating is a power management technique used to reduce power consumption by selectively shutting down power to parts of the FPGA that are not currently being used. The power gating feature in Spartan-6 FPGAs is implemented using a power gate transistor that is added to the power supply path of the circuit. When a logic slice, block RAM, or DSP slice is not in use, the power gate transistor is turned off, cutting off the power supply to that part of the circuit.

![image](https://user-images.githubusercontent.com/126483491/229486282-9af1fbf5-d326-45fa-abfd-8be1644d4753.png)


* **Dynamic voltage scaling:** Dynamic voltage scaling (DVS) is a power management technique used in Spartan-6 FPGAs to adjust the voltage supply to the FPGA in real-time, based on the operational requirements of the design. By reducing the supply voltage to the FPGA during periods of low activity, designers can significantly reduce the power consumption of the FPGA.

In Spartan-6 FPGAs, dynamic voltage scaling is implemented using a voltage regulator that can adjust the supply voltage to the FPGA in real-time. The voltage regulator is typically controlled by a feedback loop that monitors the activity level of the FPGA and adjusts the supply voltage accordingly.

