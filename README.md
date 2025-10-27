# Industrial-Power-Network-Performance-Evaluation-Using-ETAP
This project analyzes load flow, voltage profile, and power losses for an industrial network integrated with both conventional (generator) and renewable (wind turbine) sources. The analysis is performed using ETAP 19.0.1C with adaptive Newton-Raphson load flow method for accurate steady-state performance evaluation.
#  Performance Evaluation of an Industrial Power Network Incorporating Generator and Renewable Sources Using ETAP

##  Project Overview

This project presents the **Performance Evaluation of an Industrial Power Network** integrated with both **Conventional (Generator)** and **Renewable (Wind Turbine)** sources using **ETAP (Electrical Transient Analyzer Program)**.

The study aims to analyze **load flow performance**, **bus voltage profiles**, **transformer loading**, and **system losses** to optimize industrial energy distribution under full-load conditions.

---

##  System Specifications

###  Power Sources
| Source | Capacity | Type |
|---------|-----------|------|
| **Utility Grid** | 1200 MVAsc | External |
| **Gen1** | 7.5 MW | Diesel Generator |
| **WTG1** | 2.5 MW | Wind Turbine Generator |

###  Motors
| Motor | Rating | Type |
|--------|---------|------|
| **Syn1** | 1250 HP | Synchronous Motor |
| **Mtr2** | 2500 HP | Induction Motor |

###  Transformers
| ID | Rating (MVA) | Voltage (kV) | Configuration |
|----|---------------|---------------|----------------|
| **T1** | 15/10/5 | 34.5 / 13.8 / 4.16 | 3-Winding Dyn |
| **T2** | 10 | 34.5 / 13.8 | 2-Winding Dyn |
| **T3** | 0.75 | 4.16 / 0.48 | 2-Winding Dyn |
| **T4** | 1.5 | 4.16 / 0.48 | 2-Winding Dyn |
| **T5** | 0.75 | 3.45 / 0.48 | 2-Winding Dyn |
| **T22** | 5.0 | 13.8 / 3.45 | 2-Winding Dyn |
| **T23** | 5.0 | 13.8 / 3.45 | 2-Winding Dyn |

###  System Elements
- **Total Buses:** 19  
- **Total Branches:** 14  
- **Capacitor Bank:** 3 × 0.15 Mvar (CAP1)  
- **Reactor & Cable Adjustments:** Applied (±5% tolerance)  
- **Analysis Method:** Adaptive Newton-Raphson  

---

##  Load Flow Summary

| Parameter | Value | Unit |
|------------|--------|------|
| **Total Static Load** | 7.368 | MW |
| **Total Motor Load** | 9.407 | MW |
| **Total Demand** | 8.878 | MW |
| **Total Apparent Losses** | 0.621 | MVA |
| **Power Factor (Overall)** | 0.94 Lagging |
| **Iterations (Convergence)** | 1 |

---

##  Key Observations

-  **Voltage profile** of all buses maintained within ±5% under normal operation.  
-  **Integration of renewable energy (WTG1)** improved active power balance and reduced real losses.  
-  **Marginal under-voltage alerts** detected at Bus2, Bus5, Bus9, LVBus, and Sub22.  
-  **Adaptive Newton-Raphson method** ensured fast and accurate convergence within one iteration.  
-  **Transformer loading** remains within safe limits; maximum observed at T22 (65%).  
-  **Loss distribution** shows dominant resistive losses in cables and transformers.

---

##  Bus & Branch Summary

###  Bus Loading (Sample)
| Bus ID | kV | Voltage (p.u.) | Load (MW) | PF | Remarks |
|--------|----|----------------|------------|----|----------|
| Main Bus | 34.5 | 1.00 | 3.92 | 0.94 | Swing Bus |
| Sub2A | 13.8 | 0.99 | 4.06 | 0.93 | Normal |
| Sub2B | 13.8 | 1.01 | 5.89 | 0.94 | Voltage Controlled |
| Sub3 | 4.16 | 0.99 | 2.30 | 0.95 | Normal |
| Bus5 | 0.48 | 0.97 | 0.13 | 0.97 | Marginal |
| Bus9 | 4.16 | 0.98 | 0.30 | 0.96 | Marginal |

###  Branch Loading
| Branch ID | Type | Loading (%) | MVA | Remarks |
|------------|------|--------------|------|----------|
| Cable2 | Cable | 67.8 | 2.51 | Normal |
| Cable12 | Cable | 62.6 | 2.77 | Normal |
| Line4 | Overhead | 43.0 | 0.86 | Normal |
| T2 | Transformer | 32.4 | 3.89 | Within limit |
| T22 | Transformer | 65.1 | 3.25 | Marginal |
| T23 | Transformer | 36.7 | 1.83 | Safe |

---

##  Conclusions

1. The **hybrid industrial power network** combining a **7.5 MW generator** and **2.5 MW wind turbine** demonstrates **enhanced stability and reduced system losses**.  
2. The **ETAP load flow analysis** confirms the **reliability of voltage regulation** and **balanced power sharing** between renewable and conventional sources.  
3. **Cable and transformer optimization** contributed to maintaining operational efficiency within safe thermal limits.  
4. The system effectively supports **DC systems and motor loads** without exceeding rated limits.  
5. This study validates the potential of **renewable integration** in industrial environments for **improved energy efficiency and sustainability**.

---


## 📂 Repository Structure

Industrial-Power-Network-Performance-Evaluation-Using-ETAP

├── 📘 README.md

├── 🧩 Circuit Diagram1 load flow analysis.pdf

├── 🖼️ Load Flow Analysis.png

├── 📄 ETAP Load Flow Report.pdf

└── 📑 Results Summary.xlsx (optional)

---

## 🧑‍💻 Author Information  

**Prem Manoj Mule**  
Department of Electrical Engineering  
Sanjivani College of Engineering, Kopargaon  

---

## 🌍 Keywords  

`ETAP` • `Load Flow Analysis` • `Industrial Power System` • `Hybrid Grid` • `Renewable Energy Integration` • `Transformer Loading` • `Power Loss Evaluation` • `Electrical Engineering`

---

## 🧾 License

```text
MIT License
Copyright (c) 2025 Prem Manoj Mule

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...

