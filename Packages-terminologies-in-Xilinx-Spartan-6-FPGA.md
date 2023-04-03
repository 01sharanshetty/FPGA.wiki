## Introduction

### What are packages in FPGA?
FPGA Package refers to how the FPGA pins are brought outside the FPGA, i.e, the packaging of the FPGA.

Spartan-6 devices are offered in low-cost, space-saving packages that are optimally
designed for the maximum number of user I/Os. Package inductance is minimized as a
result of optimal placement and even distribution as well as an increased number of Power
and GND pins.

All of the **Spartan-6 LX** devices supported in a particular package are **pinout compatible**.

All of the **Spartan-6 LXT** devices supported in a particular package are **pinout compatible**.

The **Spartan-6 LX** devices are **not pin compatible with** the **Spartan-6 LXT** devices.


## Pb-free Packaging
Xilinx offers lead-free devices (Pb-free) that comply with the European Union’s RoHS directive.

The goal of RoHS (Reduction of Hazardous Substances) is to reduce the environmental effect and health impact of electronics. The legislation's primary purpose is to make electronics manufacturing safer at every stage of an electronic device's life cycle.

The RoHS Directive currently restricts the use of ten substances: lead, cadmium, mercury, hexavalent chromium, polybrominated biphenyls (PBB) and polybrominated diphenyl ethers (PBDE), bis(2-ethylhexyl) phthalate (DEHP), butyl benzyl phthalate (BBP), dibutyl phthalate (DBP) and diisobutyl phthalate (DIBP).

The **Pb-free packages include an extra G in the package code**. For example, FTG256 is the Pb-free version of the FT256 package. When referenced together, the G is incorporated as FT(G)256. The **Pb and Pb-free packages are identical in pin-out, size, and thermal characteristics.**

## Packaging used in Spartan 6

* Thin Quad Flat Package

A Thin Quad Flat Package (TQFP) is a type of surface-mount integrated circuit (IC) package with gull wing leads on all four sides of the package body.

<img src="https://user-images.githubusercontent.com/102989131/229574410-c5e42932-ec21-4dc0-a17f-2d9122d9c5a4.png" height=500, width=700>


Quad Flat Package (QFP) is a gull wing (L-shaped) package with leads coming out of four sides of the package.

There are various pin pitches such as 1.0mm, 0.8mm, 0.65mm, 0.5mm, 0.4mm, and 0.3mm. Note that as the pin pitch becomes narrower, the lead pins bend more easily.

The number after QFP indicates the number of pins. For example, QFP44 means a 44-pin QFP.

The "package mounting height", "pin pitch", etc. change depending on the English letter in front of the QFP.

For example, "L" means that the package installation height L is "1.20mm < L ≤ 1.70mm". Therefore, "LQFP" with "L" in front of QFP means QFP with a package installation height of "1.20mm < L ≤ 1.70mm".




