## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | MOHAMED SHAKEEL J | **Reg. No.:** |26007255|
|---|---|---|---|
| **Date:** |19-11-2026 | **Batch / Section:** |26ODJ153|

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
<img width="1600" height="1259" alt="WhatsApp Image 2026-12-03 at 9 08 17 PM" src="https://github.com/user-attachments/assets/19252c64-28ab-4f5a-8d04-f06fa6eaeb37" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1600" height="1597" alt="WhatsApp Image 2026-12-03 at 9 08 29 PM" src="https://github.com/user-attachments/assets/c192e403-fbd6-4898-91f9-0060b300bc7d" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1204" height="609" alt="Screenshot 2026-10-09 160900" src="https://github.com/user-attachments/assets/047d762b-4903-4a8c-b5b0-671420c10b70" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="769" height="459" alt="WhatsApp Image 2026-12-03 at 9 33 56 PM" src="https://github.com/user-attachments/assets/b12cedbd-6c43-4743-84d4-e21df9a19df9" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100|16.68|27.8|55.6|100.05|
| Practical |100|16.7|27.8|55.6|100.1|

### B. KCL – Current measurements

| S. No  | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | Supply voltage Vs (V)(A) |
|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48|1.85|0.56|52.63| 
| Practical |1.58|1.05|0.53|52.6| 

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1600" height="1210" alt="WhatsApp Image 2026-12-03 at 9 08 27 PM" src="https://github.com/user-attachments/assets/654c765d-fedf-470c-8341-eefdf2320ca8" />
<img width="1600" height="434" alt="WhatsApp Image 2026-12-03 at 10 01 43 PM" src="https://github.com/user-attachments/assets/590ee6f9-e6ca-4094-b7e1-06ad99122978" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1566" height="1600" alt="WhatsApp Image 2026-12-03 at 9 08 36 PM" src="https://github.com/user-attachments/assets/56980407-479b-4843-8b44-a6b2064b59dc" />
<img width="1265" height="1112" alt="WhatsApp Image 2026-12-03 at 9 10 00 PM" src="https://github.com/user-attachments/assets/f6ffce70-b73d-4258-8ba5-3f5c5ecf5751" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
