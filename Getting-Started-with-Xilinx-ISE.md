After successful installation of Xilinx ISE open your terminal and source the settings64.sh file

**source /opt/Xilinx/14.7/ISE_DS/settings64.sh**

This command is followed by **ise**

The above steps are for Linux users. Windows users can simply double click on the ISE icon.

![ezgif com-video-to-gif](https://user-images.githubusercontent.com/107136628/228452235-bb382f45-b4cd-41e4-ac19-1e642b97d039.gif)

Now **Project navigator** will open. This is how it looks.

![Screenshot from 2023-04-01 19-51-39 (1)](https://user-images.githubusercontent.com/107136628/229294990-73dfcfcf-a293-4212-9a7d-980a1b5b73b5.png)

Next step is to close any projects that are open.
To close Project in the toolbar go to **File>Close Project**.

![ezgif com-resize (1)](https://user-images.githubusercontent.com/107136628/229355510-ab6fc339-fd6e-4fd7-9318-f8be9ea30a24.gif)

Let us now start by Creating a new Project!
Go to **File>New Project**.
A new window will open fill in the name of the project and select the desired location. Under top level source type select HDL.
Next project settings will open up, select the following settings for it.

* Evaluation Development Board - **None Specified**
* Product Category- **All**
* Family- **Spartan 6**
* Device- **XC6SLX9**
* Package- **TQG144**
* Synthesis Tool- **XST (Verilog/VHDL)**
* Simulator- **iSim (VHDL/Verilog)**
* Preferred Language- **Verilog**

![ezgif com-resize (2)](https://user-images.githubusercontent.com/107136628/229356401-e8f622e1-4d19-4fb5-8419-327ede2ff467.gif)

Next step is to add the source file. Go to **Project>Add source> select the desired file.**
You can also create your own source file by creating one.

![ezgif com-resize (3)](https://user-images.githubusercontent.com/107136628/229360549-b7e74e9e-1330-4362-abc6-9d970c6fa9a7.gif)

Next Step is Synthesize.
**Double click on Synthesize XST.**

![image](https://user-images.githubusercontent.com/107136628/229360956-1c6b01bc-d241-4212-b1be-0cf1d33bd25e.png)

Next step is to check the RTL schematic. **Double Click on View RTL Schematic.**

![image](https://user-images.githubusercontent.com/107136628/229361584-e03eefb5-11b6-4596-a74d-648b74cdbf85.png)

This will show the RTL schematic. The RTL schematic is as follows.

![image](https://user-images.githubusercontent.com/107136628/229361674-9aa1c943-fe9b-4e3a-b671-160dbd0cc495.png)

Next step is to check the Technology schematic. **Double Click on View Technology Schematic.**

![image](https://user-images.githubusercontent.com/107136628/229362009-06600309-8cac-4649-b165-e64540317c50.png)
This will show the Technology Schematic. It looks as follows.

![image](https://user-images.githubusercontent.com/107136628/229362061-68b0a171-c9ed-4e2b-b58f-fac8b39865a7.png)

**Double Clicking on the LUT** in the Schematic will give details such as the Schematic, Equation, Truth table and K-Map of the Look Up Table(LUT).

![image](https://user-images.githubusercontent.com/107136628/229362195-3554d40a-9687-4aed-a284-e41bb7fc745a.png)
![image](https://user-images.githubusercontent.com/107136628/229362213-7e566c4d-3bb5-417c-8894-a38812bfc853.png)
![image](https://user-images.githubusercontent.com/107136628/229362231-9e4cabaa-cff9-4ba2-ac36-f3fe64fef7a1.png)
![image](https://user-images.githubusercontent.com/107136628/229362242-3f054b2b-0eb3-490d-91ca-2e408f3799ec.png)

Next step is Check Syntax. **Double Click on Check Syntax**.

![image](https://user-images.githubusercontent.com/107136628/229362315-8a240f8a-6cb5-4ae2-bc51-c05fafff869a.png)

After Check syntax is Successful **double click on Generate Post-Synthesis Simulation Model**.

![Screenshot from 2023-04-02 20-50-46](https://user-images.githubusercontent.com/107136628/229362464-ec63dd88-c97b-4477-8bb4-da1a7ae4257c.png)

Adding a Stimulus Block
Go to **Project>Add Source> Select the testbench file**.

![ezgif com-resize (4)](https://user-images.githubusercontent.com/107136628/229362737-89ba228c-2c7f-498e-a4e6-47b1f4d0529d.gif)

Select the View to Simulation.

![image](https://user-images.githubusercontent.com/107136628/229362797-cb75514a-2020-4340-8ce1-8f7abd0a006f.png)

**Double Click on Behavioral Check Syntax.**

![Screenshot from 2023-04-02 20-59-48](https://user-images.githubusercontent.com/107136628/229362925-4b485be1-b869-4ca5-99f0-33852f9d19bf.png)

After Behavioral Check Syntax is completed successfully. **Double Click on Simulate Behavioral Model.**

![image](https://user-images.githubusercontent.com/107136628/229363022-c85c8ec6-05b0-4fe1-be8a-e21efe138ce3.png)

This will open up a new window called **I-Simulator**.

![image](https://user-images.githubusercontent.com/107136628/229363100-cd1f52c5-039c-4b75-b611-62b4c6dd346d.png)

Verify the logic using the waveform.

![image](https://user-images.githubusercontent.com/107136628/229363194-ed943799-ffa2-4537-a878-005f9a1b05f1.png)

Now remove the TestBench file by right clicking on it and then Remove.

![image](https://user-images.githubusercontent.com/107136628/229363360-ccf644af-b060-4a58-aee0-5e7561d94274.png)


Now add the UCF file. ** Project>Add source> select the ucf file.**

![ezgif com-resize (5)](https://user-images.githubusercontent.com/107136628/229363840-fea67fe1-89dd-40fd-a77b-715ffd361c4d.gif)


**Double click on Implement design.**

![image](https://user-images.githubusercontent.com/107136628/229363599-b5d35f75-7a5d-4722-81e5-35379ee707b0.png)

Once Implement Design is done **Double click on Generate programming file.**

![image](https://user-images.githubusercontent.com/107136628/229363943-68f8096c-7374-4b98-b024-eba0e9819c58.png)

Next step is to configure the device. **Expand Configure Target Device** and **double click on Manage Configuration Project (iMPACT).**

![image](https://user-images.githubusercontent.com/107136628/229364040-d043053a-1872-4621-87a7-ecd06f3b9543.png)

This will open up a new window called **iMPACT**

![image](https://user-images.githubusercontent.com/107136628/229364079-0ea1253a-3738-4bbb-be4d-df21f1ffcf12.png)

**Double click on Boundary scan**.

![boundaryscan](https://user-images.githubusercontent.com/107136628/229412261-18e8cd9d-045f-47d9-9903-262417fe69b4.jpg)

**Right click and select Initialize Chain** . This can be done using **Ctrl+I** as well.

![initiate-chain](https://user-images.githubusercontent.com/107136628/229412694-74d5c520-076a-4139-868e-b566bd79087e.jpg)

Now select the bitstream file. This will have an **extension .bit** and will be in the project directory.

![bitfile](https://user-images.githubusercontent.com/107136628/229413685-76d01682-10aa-4514-9129-dfe7ef71495e.jpg)

Now a new window will pop up asking "Do you want to attach an SPI or BPI PROM to this device?" **Click on No** here.

![flash](https://user-images.githubusercontent.com/107136628/229414052-077fadcc-8cd7-4f50-9084-708af83267d9.jpg)

Now a new pop up will open named Device Programming Properties. **Click on Ok**.

![verify](https://user-images.githubusercontent.com/107136628/229414453-c3661667-2925-40fa-8929-44c3d98480b1.jpg)

Once the previous step is done **Right click and select Program**.

![program](https://user-images.githubusercontent.com/107136628/229414673-1578cb94-6dd0-466a-beaa-865de65601b8.jpg)

You should now receive a "**Program Succeeded**" message as below. 

![ucess](https://user-images.githubusercontent.com/107136628/229415151-f800f419-929d-44b1-b702-a9ccfe265cfb.jpg)















