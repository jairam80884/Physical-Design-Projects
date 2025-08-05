# Physical-Design-Projects
# 🧠 Physical Design Projects - Jai Ram Kanumuri

This repository contains details of my ASIC Physical Design projects implemented during training using Synopsys tools on 28nm node technology. Each project includes Synthesis, Floorplanning, Power Planning, Placement, CTS, Routing, Timing Closure, and Physical Verification.

---

## 📁 Project 1: Block-Level Physical Design – 400 MHz (28nm)

### 🔧 Tools:
- Synopsys Design Compiler (DC Shell)
- Synopsys ICC2

### 📐 Specs:
- 524 Standard Cell Instances  
- 2 Master Clocks + 1 Generated Clock  
- Target Frequency: 400 MHz  

### 🚀 Contributions:
- Performed RTL-to-Gate-Level Synthesis using DC Shell.
- Full PnR flow using ICC2 (Floorplan → Power Plan → Placement → CTS → Routing).
- Implemented clock domain crossing handling and clock grouping.
- Setup and hold time analysis between multiple clock domains.
- Basic timing path tracing using clock groups and generated clocks.

---

## 📁 Project 2: Block-Level Physical Design – 650 MHz (28nm)

### 🔧 Tools:
- Synopsys ICC2 Shell  
- TCL Scripting

### 📐 Specs:
- ~99.5K Instances  
- 22 Macros  
- Target Frequency: 650 MHz  

### 🚀 Contributions:
- Executed complete PD flow with PPA optimization for ~100K cell block.
- Automated macro placement using TCL scripts based on DEF coordinates.
- Implemented power grid using power straps and vias for all layers.
- Resolved IR drop and high pin density by using partial blockages.
- Fixed setup violations via upsizing and buffer insertion.
- Applied NDR rules and metal spacing adjustments to reduce crosstalk and congestion.

---

## 📁 Project 3: Block-Level Physical Design – 454 MHz (28nm)

### 🔧 Tools:
- Synopsys DC Shell, ICC2 Shell  
- TCL Scripting

### 📐 Specs:
- ~69K Instances  
- 6 Macros  
- Target Frequency: 454 MHz  

### 🚀 Contributions:
- Performed RTL Synthesis with DC using scripts for reproducibility.
- Automated macro placement and power planning using TCL.
- Drive tuning and buffering to fix setup and hold violations caused by IR drop.
- Designed balanced clock tree with minimal skew using CTS techniques.
- Resolved DRC violations (metal spacing, crosstalk, electromigration).
- Applied spacing and NDR rules for signal integrity improvements.

---

## 📎 Notes:
- All projects use 28nm tech and follow industrial PD flow.
- Timing Closure was validated using setup/hold analysis.
- DRV and congestion were fixed post-routing.

---

## 🔗 About Me:
- 👨‍💻 **Jai Ram Kanumuri**  
- 📧 jairamkanumuri@gmail.com  
- 🔗 [LinkedIn](https://www.linkedin.com/in/jairam-kanumuri-5b54b628a)
