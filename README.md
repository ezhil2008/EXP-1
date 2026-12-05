## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Ezhil Nilavan E| **Reg. No.:** | 212226100015 |
|---|---|---|---|
| **Date:** |05/12/2026 | **Batch / Section:** |19EE305|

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
<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 21 14 PM" src="https://github.com/user-attachments/assets/649290f7-6448-4d07-8117-1e5e2d565251" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 21 31 PM" src="https://github.com/user-attachments/assets/523500f1-8e41-4f93-8b08-37b74eeb6fd8" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1917" height="1015" alt="Screenshot 2026-10-09 155556" src="https://github.com/user-attachments/assets/0085942c-05fd-463d-98ce-98623b8b4e25" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1917" height="1016" alt="Screenshot 2026-10-10 115710" src="https://github.com/user-attachments/assets/1bdce6ce-9f67-4b97-a3bd-0d3cfa7a8243" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 21 43 PM" src="https://github.com/user-attachments/assets/80472673-50ab-49e9-8fa7-946c4d6851c1" />


### B. KCL – Current measurements
<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 21 58 PM" src="https://github.com/user-attachments/assets/d0d92984-fa5b-4b37-a6f6-942bdeae8c8f" />

|
## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 22 00 PM" src="https://github.com/user-attachments/assets/ff010f5d-a6f2-41e2-8cb9-55fd1c9fe7b6" />
<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 22 05 PM" src="https://github.com/user-attachments/assets/0cdaeb9a-7fb7-457b-841e-92c6701fec77" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 22 15 PM" src="https://github.com/user-attachments/assets/fad4418a-3fef-405d-bea1-ac19a3c24339" />
<img width="1280" height="960" alt="WhatsApp Image 2026-12-05 at 7 22 28 PM" src="https://github.com/user-attachments/assets/1117f9a9-9be4-4375-9747-b485204bc1d5" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
