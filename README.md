# BCD to 7-Segment Code Converter Display

![Category](https://img.shields.io/badge/Category-Digital%20Electronics-007EC6) ![Display](https://img.shields.io/badge/Display-Common%20Cathode%207--Segment-E7352C) ![Simulator](https://img.shields.io/badge/Simulator-CircuitVerse-42B983) ![Method](https://img.shields.io/badge/Minimization-K--Map-orange)

---

## 📌 Project Overview

This project presents the complete design, Boolean simplification, and logic-gate simulation of a **4-bit BCD (Binary Coded Decimal) to 7-Segment Decoder/Driver** for a **Common Cathode** 7-segment display. The circuit takes a 4-bit BCD input ($A, B, C, D$ where $A$ is MSB and $D$ is LSB) representing decimal digits `0`–`9` and drives the seven display segments ($a, b, c, d, e, f, g$) using simplified Sum-of-Products (SOP) logic equations derived via **Karnaugh Maps (K-Maps)**.

---

## ✨ Features

* **Full Decimal Decoding (`0`–`9`):** Converts all 10 valid 4-bit BCD combinations (`0000` to `1001`) into corresponding 7-segment patterns.
* **K-Map Optimization:** Treats invalid BCD states (`1010`–`1111`, i.e., `10`–`15`) as **don't-care ($X$)** conditions to minimize gate count.
* **Common Cathode Configuration:** Active-`HIGH` (`1`) segment outputs drive a common-cathode 7-segment display through current-limiting resistors.
* **Gate-Level Implementation:** Realized purely using basic logic gates (**NOT**, **AND**, and **OR**).
* **Simulated & Verified:** Built and tested in **CircuitVerse** with live binary input switches, LED indicators, and a 7-segment display.

---

## 📊 Block Diagram & Pinout

The system accepts 4 BCD input lines ($A, B, C, D$) and produces 7 output lines ($a$–$g$) connected to a Common Cathode 7-segment display:

```text
          +-------------------+
  A ----->|                   |-----> a
  B ----->|   BCD to 7-Seg    |-----> b
  C ----->|  Decoder / Driver |-----> c
  D ----->| (Common Cathode)  |-----> d
          |                   |-----> e
          |  [Vcc]     [GND]  |-----> f
          +-------------------+-----> g
```

* **7-Segment Display Pins:** Segments `a`, `b`, `c`, `d`, `e`, `f`, `g`, Decimal Point (`dp`), and `GND` (Common Cathode).

---

## 📋 Truth Table (Common Cathode)

| Decimal | $A$ (MSB) | $B$ | $C$ | $D$ (LSB) | $a$ | $b$ | $c$ | $d$ | $e$ | $f$ | $g$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| **1** | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| **2** | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| **3** | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| **4** | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| **5** | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| **6** | 0 | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| **7** | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| **8** | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| **9** | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |
| **10–15** | 1010–1111 | — | — | — | $X$ | $X$ | $X$ | $X$ | $X$ | $X$ | $X$ |

---

## 🧮 Simplified Boolean Expressions (from K-Maps)

Using 4-variable K-Maps with minterms `10`–`15` marked as don't-care ($X$), the following simplified expressions are obtained for each segment output:

* **Segment $a$:**

  $$
  a = A + C + BD + \bar{B}\bar{D}
  $$
* **Segment $b$:**

  $$
  b = \bar{B} + \bar{C}\bar{D} + CD
  $$
* **Segment $c$:**

  $$
  c = B + \bar{C} + D
  $$
* **Segment $d$:**

  $$
  d = A + \bar{B}\bar{D} + \bar{B}C + C\bar{D} + B\bar{C}D
  $$
* **Segment $e$:**

  $$
  e = \bar{B}\bar{D} + C\bar{D}
  $$
* **Segment $f$:**

  $$
  f = A + \bar{C}\bar{D} + B\bar{C} + B\bar{D}
  $$
* **Segment $g$:**

  $$
  g = A + B\bar{C} + \bar{B}C + C\bar{D}
  $$

---

## 🛠️ Circuit Implementation & Tools

* **Logic Gates Used:** `NOT` (inverters for $\bar{A}, \bar{B}, \bar{C}, \bar{D}$), multi-input `AND` gates, and `OR` gates.
* **Simulation Tool:** **CircuitVerse** (web-based digital logic simulator).
* **Hardware Equivalent Components (if built physically):**
  * 4-bit DIP Switch (for BCD inputs $A, B, C, D$)
  * Logic Gate ICs: `7404` (NOT), `7408` (AND), `7432` (OR)
  * 7× Current-Limiting Resistors ($220\Omega$–$330\Omega$)
  * 1× Common Cathode 7-Segment Display
  * 5V DC Power Supply & Breadboard

---

## 📸 Simulation Results (CircuitVerse)

| BCD Input ($A B C D$) | Decimal Output | Verification Screenshot |
| :---: | :---: | :--- |
| `0001` | **1** | `docs/sim_1.png` |
| `0010` | **2** | `docs/sim_2.png` |
| `0011` | **3** | `docs/sim_3.png` |
| `1000` | **8** | `docs/sim_8.png` |
| `1001` | **9** | `docs/sim_9.png` |

---

## 📂 Suggested Repository Structure

```text
bcd-to-7-segment-display/
├── docs/
│   ├── block_and_logic_diagram.jpg   # Handwritten block & logic diagram
│   ├── truth_table.jpg               # Truth table for 0–9
│   ├── kmaps_a_to_e.jpg              # K-Maps for segments a–e
│   ├── kmaps_f_and_g.jpg             # K-Maps for segments f–g
│   ├── gate_level_schematic.jpg      # Drawn gate-level circuit
│   ├── sim_1.png                     # CircuitVerse output for 1 (0001)
│   ├── sim_2.png                     # CircuitVerse output for 2 (0010)
│   ├── sim_3.png                     # CircuitVerse output for 3 (0011)
│   ├── sim_8.png                     # CircuitVerse output for 8 (1000)
│   └── sim_9.png                     # CircuitVerse output for 9 (1001)
└── README.md
```

---

## 🚀 How to Run the Simulation

1. Open **CircuitVerse** (`https://circuitverse.org/simulator`).
2. Load the project circuit file (or recreate the gate-level diagram using the simplified Boolean equations above).
3. Toggle the 4 binary input switches ($A, B, C, D$) between `0000` (`0`) and `1001` (`9`).
4. Verify that the **Common Cathode 7-Segment Display** lights up the matching decimal digit for each combination.

---

## 📄 License

This project is open-source and intended for educational and academic use.