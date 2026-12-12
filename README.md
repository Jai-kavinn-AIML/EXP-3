## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | jai kavinn.J.S| **Reg. No.:** |26009844 |
|---|---|---|---|
| **Date:** |12/12/2026 | **Batch / Section:** | 26ODJ102|

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram
<img width="1140" height="500" alt="image" src="https://github.com/user-attachments/assets/af7e49b9-0bb8-44f7-8c35-d5dc1ae81f6e" />
<img width="1199" height="1600" alt="image" src="https://github.com/user-attachments/assets/46aabacb-6c60-4769-a426-0e9cae4ffff6" />



### Tabulation 1: Truth table – direct connection

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d8491dd3-5772-4bb9-80a4-a82f50844122" />

## B. CROSS CONNECTION

### Circuit diagram
<img width="1117" height="502" alt="image" src="https://github.com/user-attachments/assets/162c59e7-5bd0-4073-b773-ec4a26741955" />
<img width="1195" height="1600" alt="image" src="https://github.com/user-attachments/assets/826ebc68-2d05-4703-aa34-dfdc52e1cfe1" />



### Tabulation 2: Truth table – cross connection
<img width="1231" height="1600" alt="image" src="https://github.com/user-attachments/assets/60c8d1e2-45ea-4283-9802-93c2ab05f1c0" />



## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1140" height="500" alt="image" src="https://github.com/user-attachments/assets/c796761d-5ccf-4b6a-98a2-75ff5baf2c74" />



### B. Cross connection – simulation
<img width="1117" height="502" alt="image" src="https://github.com/user-attachments/assets/fec3fd62-8d2f-4ec0-8f65-2427c0d5cb07" />



## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
