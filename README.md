# Automated Vending Machine System Using Intel 8086 (`emu8086`)

An 8086 assembly language simulation of an automated vending machine developed in **EMU-8086** using low-level `DOS INT 21H` routines, accompanied by an execution flowchart, multi-scenario simulation outputs, and a full project report (`Microprocessor_Project_Report.pdf`).

### System Overview & Menu Items
- **1. Coffee:** Price `10` | Initial Stock `30`
- **2. Chips:** Price `15` | Initial Stock `30`
- **3. Water:** Price `20` | Initial Stock `30`
- **4. Pepsi:** Price `25` | Initial Stock `30`

### Key Design Highlights & Bug Fixes
- **Accumulative Cash Buffer:** Retains previously entered cash when funds are insufficient, displays the current balance, and prompts for additional money without resetting the order.
- **Safe 8-Bit Multiplication (`MUL BL`):** Isolates arithmetic inside `AX` to prevent `DX` register corruption during multi-digit input parsing.
- **Dynamic Stock & Multi-Item Cart:** Validates stock availability per item, updates live stock counts in memory, and supports adding multiple items before checkout.
- **Change & Exit Handling:** Computes return change (`money_in - total_bill`), resets per-customer transaction state cleanly, and supports safe exit (`0`).

### Repository Contents
- `vending_machine.asm` (also included in the report): 8086 assembly source code (~335 lines) with multi-digit `PRINT_NUM` output routine.
- `Microprocessor_Project_Report.pdf`: Complete project report covering introduction, problem statement, methodology, flowchart, code, EMU-8086 execution results (Figures 1–5), and conclusion.

### Author
**Wohidur Rahman** (ID: `2023200510014`)  
B.Sc. in Electrical and Electronic Engineering (EEE), Southeast University
