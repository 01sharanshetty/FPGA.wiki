## What is Vivado?

Vivado is a powerful and widely used tool for designing, synthesizing, simulating, and implementing digital circuits on FPGA.

## Advantage: 

a)It has System Verilog

b)Automatically checks for the Syntax

 the syntax is correct so it is showing green square . If the Syntax is wrong then there will be a red square 

<img src="https://user-images.githubusercontent.com/126846557/229414820-c5edcb53-6157-4343-8027-78cc5bb6f913.png">


c)You can create block design
 
 [Click here for tutorials](https://github.com/01sharanshetty/FPGA/wiki/Let's-Learn-Vivado#how-to-create-a-block-design)


d) This is a new version and some of the device families that are supported by Vivado are Spartan 7,Artix-7,Kintex-7,Virtex-7,UltraScale,Zynq-7000 

e) Vivado supports a variety of System on Chip (SoC) for example Zynq-7000, UltraScale+ MPSoC,Versal ACAP

Steps:

1.First Install vivado.

2.Click on create project


<img src="https://user-images.githubusercontent.com/126846557/228423868-cbc26d7b-4425-4fe9-8f4d-9e1b46b8cde9.png">

3.
<img src="https://user-images.githubusercontent.com/126846557/228428852-1031458e-f54b-4d12-8ee7-6be3c2f86142.png">

4. In the project wizard, specify the project name, location, and select the desired project settings

<img src="https://user-images.githubusercontent.com/126846557/228428897-09ccbb2c-96b1-4ba1-9ce3-df3cae7eec14.png">

5. Select "RTL Project" and click "Next". RTL project because you will be able to add sources, create block designs in IP integrator, generate IP, run RTL analysis, synthesis, implementation, design planning and analysis.

<img src="https://user-images.githubusercontent.com/126846557/228428921-49c995a9-aab7-4809-acaa-26a342bafacd.png">

6.  In the "Add Sources" screen, if you already have the code then click on add files if not click on create file. We will click "Create File" to create a new design source file.

Choose the desired file type for your design, such as VHDL or Verilog, and click "Next"


<img src="https://user-images.githubusercontent.com/126846557/228429135-49f9283b-c5aa-4231-b75b-3bd2950e3aa9.png">

7.  click "Create File" to create a new constraints file.

<img src="https://user-images.githubusercontent.com/126846557/228429297-221ffb75-aa2b-46ec-bbaf-f346a9f7f9c8.png">

8. Click on family and choose one according to your reqirements.

<img src="https://user-images.githubusercontent.com/126846557/228429293-81bf4f4f-74c6-4686-acd3-fae4a13dc633.png">

9. 
<img src="https://user-images.githubusercontent.com/126846557/228429292-d2d53cd8-4490-48c4-a46e-3bc4726adf6e.png">

10.Specify the Board your Working on
<img src="https://user-images.githubusercontent.com/126846557/228457748-d276a9d8-fe4b-4c65-a2f7-2bb7caa32c90.png">

11.
<img src="https://user-images.githubusercontent.com/126846557/228457974-fc5547d5-a711-4b20-b1ef-54e5a49c6c85.png">

12.
<img src="https://user-images.githubusercontent.com/126846557/229416076-c469f506-e7d5-4720-9b42-633a61542877.png">

13.In Vivado, a constraint file (also known as a "XDC file") is a file that contains timing, placement, and routing constraints for a particular FPGA design. These constraints are used to guide the Vivado tools during synthesis, implementation, and bitstream generation to ensure that the design meets timing requirements and is placed and routed optimally.

Design Source is where you write your code ( verilog , VHDL, system verilog)

Simulation Source is where you write testbench.

<img src="https://user-images.githubusercontent.com/126846557/228459685-4eb399a2-9f2c-4243-9208-736b9567aa74.png">

14.
<img src="https://user-images.githubusercontent.com/126846557/228460254-c9d2bf29-05ac-4755-b5b7-f65f2c7556de.png">

15.
<img src="https://user-images.githubusercontent.com/126846557/228460504-d1160bcd-1753-4d69-a628-53baaf77a3a9.png">

16.
<img src="https://user-images.githubusercontent.com/126846557/228461014-991219ff-907c-4b2e-ac35-e6e4e5464c6b.png">

17.
<img src="https://user-images.githubusercontent.com/126846557/228461482-3028312b-a52e-4529-b226-445e6a689766.png">

18. If you want you can initialize your input here.

<img src="https://user-images.githubusercontent.com/126846557/228461869-c87da8a4-d777-4eb9-b149-7f75a4c68028.png">

19.
<img src="https://user-images.githubusercontent.com/126846557/228498628-c43bf68b-7c4a-44cd-ac50-3eab7624d7f8.png">

20.
<img src="https://user-images.githubusercontent.com/126846557/228434486-2934f25b-8522-43b7-b7e2-b11c7ac87427.png">

21.
<img src="https://user-images.githubusercontent.com/126846557/228499208-f7d69514-6cf4-4d99-a770-016e8f6e34e7.png">

22.
<img src="https://user-images.githubusercontent.com/126846557/228429263-eba894a1-186e-477f-82ac-586b85862ab8.png">

23.Since we did not add testbench we will give values to A and B.

<img src="https://user-images.githubusercontent.com/126846557/228430581-7474192a-6081-43a0-a338-c8cf42a570b4.png">

24.
<img src="https://user-images.githubusercontent.com/126846557/228430577-98c33e36-b2dc-4e9e-b190-8b705b0533df.png">

25.
<img src="https://user-images.githubusercontent.com/126846557/228430571-d39ee0be-7b86-4838-aaf0-b51952137251.png">

26.
<img src="https://user-images.githubusercontent.com/126846557/228429261-b94880fa-7bdc-49dc-a059-b547b43db714.png">


27. We will add testbench file now

<img src="https://user-images.githubusercontent.com/126846557/229416076-c469f506-e7d5-4720-9b42-633a61542877.png">

28.

<img src="https://user-images.githubusercontent.com/126846557/228430567-bc249ce5-d491-43b4-94a5-a0a28ba1e7ad.png">

29.
<img src="https://user-images.githubusercontent.com/126846557/228430558-0ffded12-1154-42e9-90c8-8febafce0c2e.png">

30.
<img src="https://user-images.githubusercontent.com/126846557/228430556-8304dc66-029b-44e9-b9d6-8c6e032a4730.png">

31.  Write your testbench here
<img src="https://user-images.githubusercontent.com/126846557/228509222-20c7debb-4124-4e5e-8d58-c4ae6dbbf2ce.png">


32.
<img src="https://user-images.githubusercontent.com/126846557/228430551-cada0451-161c-4e47-8a34-8ad2213c9b93.png">

33.
<img src="https://user-images.githubusercontent.com/126846557/228430547-e7c5bdab-0ab8-4d22-85d5-867be4f6bf6c.png">

34.
<img src="https://user-images.githubusercontent.com/126846557/228430544-ccfb4628-6b86-4738-b48c-e99d3563661f.png">

35.
<img src="https://user-images.githubusercontent.com/126846557/228430540-03f58799-57f6-4b20-a7ee-4f36ec37889d.png">

36.
<img src="https://user-images.githubusercontent.com/126846557/228430538-6b4507a7-f436-421d-974d-b39429824d61.png">

37. Click on drop down and select schematic 

<img src="https://user-images.githubusercontent.com/126846557/229688227-a65efdcb-322c-42e6-991e-42029bf07f35.png">


38.
<img src="https://user-images.githubusercontent.com/126846557/228430532-ba25fc96-bade-42ca-8586-907aec5f192d.png">

39.
<img src="https://user-images.githubusercontent.com/126846557/228429257-d6297a9f-8f90-4d43-b8c6-3ca97b4775c0.png">

### Reference:

https://www.youtube.com/watch?v=bw7umthnRYw

## How to create a block design??
1. Click on the "Create Block Diagram" button to launch the Block Diagram Editor.

<img src="https://user-images.githubusercontent.com/126846557/229492547-f2b4714a-44f4-4453-93ff-b18450b5bf06.png">

2. Name your design

<img src="https://user-images.githubusercontent.com/126846557/229492573-0f7ab4b8-df7f-4bed-8ab6-413c37b3258c.png">

3. To add a block, click on the "+ Module" button
<img src="https://user-images.githubusercontent.com/126846557/229492604-4a5e4d1f-23d3-4f0e-96e9-7ba34849cf5c.png">

4. Select the desired block from the list. For example we will select Adder/Subtractor

<img src="https://user-images.githubusercontent.com/126846557/229493676-6c28a612-da68-41af-b759-15d5828f863d.png">

5. If you want to change the input width , click on the block name which is above the block.

<img src="https://user-images.githubusercontent.com/126846557/229493698-683c3f63-8a28-46d4-9229-5830a11b4964.png">

6. To change the input type and input width press Manual (it will shift from auto to manual) you can set the input width of your choice.   

<img src="https://user-images.githubusercontent.com/126846557/229494064-5352f0db-e527-4d96-9da3-d53ab790628d.png">

7. We will be adding unsigned numbers(you can add signed numbers as well).

<img src="https://user-images.githubusercontent.com/126846557/229494074-6b61e666-2a37-4353-ae48-5bf39c4b8e7d.png">

8. Here we have taken 32 bit input 

<img src="https://user-images.githubusercontent.com/126846557/229494077-563f3689-fb49-4cb2-9912-9198ef1c3996.png">

9.
<img src="https://user-images.githubusercontent.com/126846557/229494080-b4b082a1-e3bd-457f-8325-aa40ae52205e.png">























