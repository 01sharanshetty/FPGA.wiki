After successful installation of Xilinx ISE open your terminal and source the settings64.sh file
source /opt/Xilinx/14.7/ISE_DS/settings64.sh

This command is followed by ise

![ezgif com-video-to-gif](https://user-images.githubusercontent.com/107136628/228452235-bb382f45-b4cd-41e4-ac19-1e642b97d039.gif)

Now Project navigator will open. This is how it looks.

![Screenshot from 2023-04-01 19-51-39 (1)](https://user-images.githubusercontent.com/107136628/229294990-73dfcfcf-a293-4212-9a7d-980a1b5b73b5.png)

Next step is to close any projects that are open.
To close Project in the toolbar go to File>Close Project.

![ezgif com-resize (1)](https://user-images.githubusercontent.com/107136628/229355510-ab6fc339-fd6e-4fd7-9318-f8be9ea30a24.gif)

Let us now start by Creating a new Project!
Go to File>New Project.
A new window will open fill in the name of the project and select the desired location. Under top level source type select HDL.
Next project settings will open up, select the following settings for it.

* Evaluation Development Board - None Specified
* Product Category- All
* Family- Spartan 6
* Device- XC6SLX9
* Package- TQG144
* Synthesis Tool- XST (Verilog/VHDL)
* Simulator- iSim (VHDL/Verilog)
* Preferred Language- Verilog

![ezgif com-resize (2)](https://user-images.githubusercontent.com/107136628/229356401-e8f622e1-4d19-4fb5-8419-327ede2ff467.gif)

Next step is to add the source file. Go to Project>Add source> select the desired file.
You can also create your own source file by creating one.

![ezgif com-resize (3)](https://user-images.githubusercontent.com/107136628/229360549-b7e74e9e-1330-4362-abc6-9d970c6fa9a7.gif)

Next Step is Synthesize.
Double click on Synthesize XST.

![image](https://user-images.githubusercontent.com/107136628/229360956-1c6b01bc-d241-4212-b1be-0cf1d33bd25e.png)

Next step is to check the RTL schematic. Double Click on View RTL Schematic.

![image](https://user-images.githubusercontent.com/107136628/229361584-e03eefb5-11b6-4596-a74d-648b74cdbf85.png)

This will show the RTL schematic. The RTL schematic is as follows.

![image](https://user-images.githubusercontent.com/107136628/229361674-9aa1c943-fe9b-4e3a-b671-160dbd0cc495.png)

Next step is to check the Technology schematic. Double Click on View Technology Schematic.

![image](https://user-images.githubusercontent.com/107136628/229362009-06600309-8cac-4649-b165-e64540317c50.png)
This will show the Technology Schematic. It looks as follows.

![image](https://user-images.githubusercontent.com/107136628/229362061-68b0a171-c9ed-4e2b-b58f-fac8b39865a7.png)

Double Clicking on the LUT in the Schematic will give details such as the Schematic, Equation, Truth table and K-Map of the Look Up Table(LUT).

![image](https://user-images.githubusercontent.com/107136628/229362195-3554d40a-9687-4aed-a284-e41bb7fc745a.png)
![image](https://user-images.githubusercontent.com/107136628/229362213-7e566c4d-3bb5-417c-8894-a38812bfc853.png)
![image](https://user-images.githubusercontent.com/107136628/229362231-9e4cabaa-cff9-4ba2-ac36-f3fe64fef7a1.png)
![image](https://user-images.githubusercontent.com/107136628/229362242-3f054b2b-0eb3-490d-91ca-2e408f3799ec.png)

Next step is Check Syntax.Double Click on Check Syntax.

![image](https://user-images.githubusercontent.com/107136628/229362315-8a240f8a-6cb5-4ae2-bc51-c05fafff869a.png)

After Check syntax is Successful double click on Generate Post-Synthesis Simulation Model.

![Screenshot from 2023-04-02 20-50-46](https://user-images.githubusercontent.com/107136628/229362464-ec63dd88-c97b-4477-8bb4-da1a7ae4257c.png)









