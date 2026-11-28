## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | BHARATH V | **Reg. No.:** | 212225220017 |
|---|---|---|---|
| **Date:** | | **Batch / Section:** |26OD2200 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1359" height="1599" alt="image" src="https://github.com/user-attachments/assets/bffd549a-42ea-4680-85b3-18d277d1c2dc" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1427" height="1600" alt="image" src="https://github.com/user-attachments/assets/6c70e08a-efd9-4e46-bf12-08870f1e38fa" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1237" height="881" alt="image" src="https://github.com/user-attachments/assets/7d8a9872-2903-4680-9bab-f457c04d7f98" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1241" height="855" alt="image" src="https://github.com/user-attachments/assets/c7c7c837-d63a-4ec5-a985-09ebd21aed2a" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 |16.68V  | 27.8V | 55.6V|100.05 |
| Practical |100 |16.7V|27.8V  |55.6V |100.1 |

### B. KCL – Current measurements

| S. No. | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48A |1.85A |0.56A |52.63V | 
| Practical |1.58A |1.05A |0.53A |52.6V |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1019" alt="image" src="https://github.com/user-attachments/assets/93202373-308d-4fa5-83f5-c0f19803febf" />

<img width="1321" height="418" alt="image" src="https://github.com/user-attachments/assets/4aa92165-4191-4465-846d-a34f782228b3" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1334" height="1239" alt="image" src="https://github.com/user-attachments/assets/29f15742-3576-4691-9043-3d1c5c3844d0" />

<img width="1511" height="1130" alt="image" src="https://github.com/user-attachments/assets/d69056ee-f33c-4081-b5b6-aa016959414a" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
