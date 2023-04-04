# Introduction

### What are packages in FPGA?
FPGA Package refers to how the FPGA pins are brought outside the FPGA, i.e, the packaging of the FPGA.

Spartan-6 devices are offered in low-cost, space-saving packages that are optimally
designed for the maximum number of user I/Os. Package inductance is minimized as a
result of optimal placement and even distribution as well as an increased number of Power
and GND pins.

All of the **Spartan-6 LX** devices supported in a particular package are **pinout compatible**.

All of the **Spartan-6 LXT** devices supported in a particular package are **pinout compatible**.

The **Spartan-6 LX** devices are **not pin compatible with** the **Spartan-6 LXT** devices.


# Pb-free Packaging
Xilinx offers lead-free devices (Pb-free) that comply with the European Union’s RoHS directive.

The goal of RoHS (Reduction of Hazardous Substances) is to reduce the environmental effect and health impact of electronics. The legislation's primary purpose is to make electronics manufacturing safer at every stage of an electronic device's life cycle.

The RoHS Directive currently restricts the use of ten substances: lead, cadmium, mercury, hexavalent chromium, polybrominated biphenyls (PBB) and polybrominated diphenyl ethers (PBDE), bis(2-ethylhexyl) phthalate (DEHP), butyl benzyl phthalate (BBP), dibutyl phthalate (DBP) and diisobutyl phthalate (DIBP).

The **Pb-free packages include an extra G in the package code**. For example, FTG256 is the Pb-free version of the FT256 package. When referenced together, the G is incorporated as FT(G)256. The **Pb and Pb-free packages are identical in pin-out, size, and thermal characteristics.**

# Packaging used in Spartan 6

## Quad Flat Package

<img src="https://user-images.githubusercontent.com/102989131/229574410-c5e42932-ec21-4dc0-a17f-2d9122d9c5a4.png" height=500, width=700>


**Quad Flat Package (QFP)** is a **gull wing (L-shaped) package** with **leads coming** out of **four sides of the package.**

There are various pin pitches such as 1.0mm, 0.8mm, 0.65mm, 0.5mm, 0.4mm, and 0.3mm. Note that as the pin pitch becomes narrower, the lead pins bend more easily.

The number after QFP indicates the number of pins. For example, QFP44 means a 44-pin QFP.

The "package mounting height", "pin pitch", etc. change depending on the English letter in front of the QFP.

For example, "L" means that the package installation height L is "1.20mm < L ≤ 1.70mm". Therefore, "LQFP" with "L" in front of QFP means QFP with a package installation height of "1.20mm < L ≤ 1.70mm".


### Difference between "SOP" and "QFP"

The package name changes depending on whether the gull wing (L-shaped) leads exit from two sides or four sides of the package.

### Leads coming out of two sides: Small Outline Package (SOP)

<img src="https://user-images.githubusercontent.com/102989131/229580074-5209d27e-0b6a-4525-b053-554364a88c31.png" height=500, width=700>

**Small Outline Package (SOP)** is a **gull wing (L-shaped) package** with **leads coming** out of **two sides of the package.**

The pin pitch of the Small Outline Package (SOP) is **50 mils** (A mil is a measurement that equals one-thousandth of an inch, or 0.001 inch. One mil also equals 0.0254 mm)  that is 1.27mm.

The number after SOP indicates the number of pins. For example, SOP8 means a 8-pin SOP.

The "package mounting height", "pin pitch", etc. change depending on the English letter in front of the SOP.

For example, "L" means that the package installation height L is "1.20mm<L≤1.70mm". Therefore, "LSOP" with "L" in front of SOP means SOP with a package installation height of "1.20mm<L≤1.70mm".

### Difference between "QFP", "QFJ", and "QFN"

### J-shaped lead: Quad Flat J-leaded package (QFJ)

<img src="https://user-images.githubusercontent.com/102989131/229583865-5794ccc1-dade-4f03-abfe-b5af28dd00a0.png" height=500, width=700>


![image](https://user-images.githubusercontent.com/102989131/229583611-77ee00ee-c5da-42aa-acd0-c17249459776.png)

Quad Flat J-leaded package (QFJ) is a J-leaded package with leads coming out of four sides of the package.

Compared to Quad Flat Package (QFP), which has a gull wing (L-shaped) lead shape,** Quad Flat J-leaded package (QFJ), which has a J-shaped lead shape**, has the **advantage of less lead deformation.**

The pin pitch of the Quad Flat J-leaded package (QFJ) is **50 mils** (1.27mm).

Quad Flat J-leaded package (QFJ) has 18 to 84 pins.

The number after QFJ indicates the number of pins. For example, QFJ44 means a 44-pin QFJ.

Also, the "package material" is changed by adding an English letter in front of QFJ.

1. **P-QFJ** (Plastic QFJ) means a QFJ whose **package material is plastic**

2. **C-QFJ** (Ceramic QFJ) means a QFJ whose **package material is Ceramic**

3. **G-QFJ** (Glass sealed ceramic QFJ) means a QFJ whose **package material is Glass sealed ceramic**

4. **PLCC** (Plastic Lead Chip Carrier) is a QFJ whose package material is plastic and corresponds to P-QFJ in JEITA package code

5. **CLCC** (Ceramic Lead Chip Carrier)  is a J-leaded package with package leads coming out of the four sides of the package.


### Electrode pad: Quad Flat Non-leaded package (QFN)

<img src="https://user-images.githubusercontent.com/102989131/229588300-589ad983-39e4-4d9c-ad5c-825628dbdb94.png" height=500, width=700>

**Quad Flat Non-leaded package (QFN) is a package that has no leads but instead has electrode pads as connection terminals. The electrode pads protrude from four sides of the package.**

Since Quad Flat Non-leaded package (QFN) has no leads, the package can be made almost the same size as the chip size.

The "package mounting height", "package material", etc. change depending on the English letter in front of the QFN.

For example, "L" means that the package installation height L is "1.20mm<L≤1.70mm". Therefore, "LQFN" with "L" in front of QFN means QFN with a package installation height of "1.20mm<L≤1.70mm".

 
## Types of QFP

**1.** **Thin Quad Flat Package (TQFP)** is a QFP with a package installation height of 1.00mm < T ≤ 1.20mm.

     Thin Quad Flat Package (TQFP) has about 44 to 120 pins and is used for memory components.

     There are various types of Thin Quad Flat Package (TQFP) pin pitch such as 0.8mm, 0.65mm, 0.5mm, 0.4mm, etc.

**2.** **Plastic QFP (P-QFP)** means a QFP whose package material is Plastic

**3.** **Ceramic QFP (C-QFP)** means a QFP whose package material is Ceramic

**4.** **Glass sealed ceramic QFP (G-QFP)** means a QFP whose package material is Glass sealed ceramic

**5.** **BQFP** means QFP with a Bumper

**6.** **GQFP** means QFP with a Guard ring

**7.** The "F" in front of QFP stands for **Fine pitch**

* When the basic package is BGA or LGA (FBGA or FLGA)

  * Pin pitch is 0.8 mm or less

* When the basic package is QFP (FQFP)

  * Pin pitch is 0.5 mm or less

  **Therefore, Fine-pitch Quad Flat Package (FQFP) means QFP with a pin pitch of 0.5 mm or less**.

**8.** **Low-Profile Quad Flat Package (LQFP)** is a QFP with a package installation height of 1.20mm < L ≤ 1.70mm

**9.** **Very thin Quad Flat Package (VQFP)** is a QFP with a package installation height of 0.80mm < V ≤ 1.00mm

**10.** **Very-Very thin Quad Flat Package (WQFP)** is a QFP with a package installation height of 0.65mm < W ≤ 0.80mm

**11.** **HQFP means a "QFP with Heat sink**. A heat-dissipating surface called a thermal pad is provided on the board mounting side surface

**12.** **HLQFP means a LQFP with Heat sink**. A heat-dissipating surface called a thermal pad is provided on the board mounting side surface

**13.** **HTQFP means a TQFP with Heat sink**. A heat-dissipating surface called a thermal pad is provided on the board mounting side surface



## why packages are square shaped








