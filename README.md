 Dual-LIFO Shared-RAM Sorter

A synchronous digital hardware system built in **Logisim** that sorts up to 16 unsigned 4-bit integers (`0x0`–`0xF`) in ascending order using **two independent LIFO stacks sharing a single 16×4 RAM**, controlled by a 10-state finite state machine (FSM).

*Built for Computer Architecture II — National School of Cyber Security (NSCS), 2026–2027.*

---

## Architecture Overview

The circuit is organized into four modular subcircuits connected inside `main` under a single shared clock (`CLK`) and reset (`RST`):

| Subcircuit | Core Components | Role |
|---|---|---|
| **`ROM_Unit`** | 16×5 ROM, 4-bit counter, splitter | Stores input sequence (`bits[3:0]` = number, `bit[4]` = `END`) and auto-increments on `NEXT = 1`. |
| **`RAM_Stack_Manager`** | Two 5-bit counters (`C1`, `C2`), subtractors, 4-bit NOT gates, 4:1 MUX, adder, comparators | Manages LIFO1 (grows up from `0x0`) and LIFO2 (grows down from `0xF`) independently, computes RAM addresses, and generates `EMPTY1`, `EMPTY2`, `FULL1`, `FULL2`. |
| **`Datapath`** | Shared 16×4 RAM (separate load/store ports), `REG_X`, `REG_T`, `REG_DISP`, 2:1 MUX, 4-bit unsigned comparator | Executes RAM reads/writes, compares `REG_T > REG_X` (unsigned), and latches sorted digits for display. |
| **`Control_Unit`** | 4-bit `STATE` register, 1-bit `END_REG`, 4:16 decoder, 16:1 next-state MUX, output logic | Runs the 10-state synchronous FSM (`S0`–`S9`) enforcing at most one RAM read or write per clock cycle. |

---

## Shared RAM Addressing & Non-Overlap

Both stacks share one 16-word RAM without ever colliding:

| Operation | `ADDR_SEL` | 4-Bit RAM Address | Counter Update |
|---|---|---|---|
| **Push LIFO1** | `00` | `C1[3:0]` | `C1 ← C1 + 1` |
| **Top / Pop LIFO1** | `01` | `(C1 - 1)[3:0]` | `C1 ← C1 - 1` |
| **Push LIFO2** | `10` | `~C2[3:0]` (`15 - C2`) | `C2 ← C2 + 1` |
| **Top / Pop LIFO2** | `11` | `~(C2 - 1)[3:0]` (`16 - C2`) | `C2 ← C2 - 1` |

- **`EMPTY1`** = `(C1 == 0)`
- **`EMPTY2`** = `(C2 == 0)`
- **`FULL1 = FULL2`** = `(C1 + C2 == 16)`

---

## 10-State FSM Flow

1. **Fetch & Insertion Sort (`S0`–`S5`):** Reads `X` and `END` from ROM (`S0`), moves any elements larger than `X` from LIFO1 to LIFO2 (`S1`–`S2`), pushes `X` into LIFO1 (`S3`), and restores LIFO2 back onto LIFO1 (`S4`–`S5`).
2. **Reverse Transfer (`S6`–`S7`):** Once `END = 1` and LIFO2 is empty, transfers all sorted elements from LIFO1 into LIFO2 so the smallest value sits on top.
3. **Sequential Hex Display (`S8`–`S9`):** Pops LIFO2 one element at a time into `REG_DISP` to display the sorted sequence in ascending order on the Hex Digit Display, then asserts `DONE = 1` (`S9`).

---

## How to Run in Logisim

1. Open the `.circ` file in **Logisim 2.7.1**.
2. Open **`ROM_Unit`**, right-click the **ROM**, and choose **Edit Contents** to enter your 4-bit hex numbers (`00`–`0F`).
   - Mark the **last** number by setting bit 4 (`END = 1`) — add `10` in hex (e.g., `17` = value `7` with `END = 1`).
3. Return to **`main`**, pulse **`RST` (`1 → 0`)**, and enable ticks (**`Simulate → Ticks Enabled`** at `2 Hz`).
4. Read the ascending sorted sequence on the **Hex Digit Display** until the **`DONE`** LED turns on.

### Verified Test Vectors

| Input Sequence | ROM Contents (Hex) | Displayed Output |
|---|---|---|
| `[5, 2, 7]` | `05 02 17` | `2 → 5 → 7` |
| `[9, 1, F, 4, 4]` | `09 01 0F 04 14` | `1 → 4 → 4 → 9 → F` |
| `[2, 1, 3, 1, 5, 4, 6]` | `02 01 03 01 05 04 16` | `1 → 1 → 2 → 3 → 4 → 5 → 6` |
