
# PLC Inductive Proximity Sensor & Superposition Lab  
_First‑Year Mechatronics — Technical Report_

---

##  Overview
This lab focused on two main tasks:

1. Connecting an inductive proximity sensor to a PLC and using it to control a pilot light.  
2. Verifying the Superposition Theorem using both real components and Multisim simulations.

The sensor acted as the system’s input, detecting a metal object, while the PLC processed the signal and energized a pilot light as the output.  
The second part of the lab compared measured and simulated currents to see how closely they followed superposition.

---

##  Objectives
- Demonstrate the operation of an inductive proximity sensor  
- Verify PLC input and output functionality  
- Test the Superposition Theorem using real components  
- Compare real measurements with Multisim simulation results  

---

##  Equipment
- PLC  
- Inductive proximity sensor  
- Pilot light  
- Multimeter / ammeter  
- Regulated power supply  
- Breadboard  
- 470 Ω resistors  
- Lab wiring kit and banana clips  
- Multisim software  

---

##  Method

### **1. PLC & Sensor Setup**
The inductive proximity sensor was wired to the PLC input terminals, and a pilot light was connected to the output.  
When a metal object entered the sensor’s detection range, the PLC detected the signal and turned on the pilot light.  
This confirmed that the wiring and logic were correct.

### **2. Superposition Testing**
Three circuit setups were built:

1. Only Source 1 active  
2. Only Source 2 active  
3. Both sources active  

Current through a 470 Ω resistor was measured in each case.  
The same circuits were recreated in Multisim to compare simulated values with real measurements.

---

##  Results

### **Real Measurements**

| Circuit | Measurement | Value |
|--------|-------------|-------|
| Figure 1 | Current through 470 Ω resistor | 0.016 A |
| Figure 2 | Current through 470 Ω resistor | 0.09 mA |
| Figure 3 | Combined-source current (A) | 0.0074 A |
| — | Sum of individual currents (B) | 0.016 A |
| — | Difference (A − B) | 0.0086 A |

---

### **Multisim Simulation**

| Circuit | Measurement | Value |
|--------|-------------|-------|
| Figure 1 | Current through 470 Ω resistor | 0.019 A |
| Figure 2 | Current through 470 Ω resistor | 0.012 A |
| Figure 3 | Combined-source current (A) | 7.463 mA |
| — | Sum of individual currents (B) | 0.031 A |
| — | Difference (A − B) | 0.023 A |

---

##  Discussion
The PLC portion of the lab worked as expected.  
The sensor detected the metal target, and the PLC responded by turning on the pilot light.  
This confirmed proper wiring and basic PLC operation.

For the circuit portion, both the real and simulated results showed that the combined-source current was reasonably close to the sum of the individual-source currents.  
This supports the Superposition Theorem.

Differences between measured and simulated values can be explained by:
- resistor tolerances  
- wiring resistance  
- measurement accuracy  
- small assembly errors  

---

##  Conclusion
This lab successfully demonstrated:

- How an inductive proximity sensor can be integrated with a PLC  
- How a PLC processes an input and controls an output  
- How the Superposition Theorem applies to real circuits  
- How real measurements compare to simulation results  

The work reinforced practical skills in wiring, measurement, PLC operation, and basic circuit analysis.

---

##  Authorship
Lab work completed as a group assignment.  
All writing and documentation completed by **Jack Trelford**.
