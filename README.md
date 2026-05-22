# MIPS Machine Language Architecture & Instruction Field Encoding

This repository explores how software directives translate into physical machine language layouts within a RISC computer architecture. It focuses on taking raw assembly source programs and manually or systematically disassembling them into structured 32-bit instruction bit-fields. This process exercises the exact bit layout rules utilized by physical microprocessor decoders.

## 📂 Repository Architecture

The project features a series of automated boundary comparison scripts along with a verified translation telemetry log:

### 1. Hardened Boundary Condition Engines (`proc1.s` / `proc2.s`)
Interactive command-line scripts performing relational evaluations ($<$, $\le$, $>$, $\ge$) to test programmatic control flow rules:
* [cite_start]**Conditional Inversion:** Exercises standard data comparisons against hardcoded limits using Set-Less-Than (`slt`) combined with variable branch gates—such as Branch-On-Not-Equal (`bne`) [cite: 1813] [cite_start]and Branch-On-Equal (`beq`)[cite: 1813].
* [cite_start]**Machine Representation Environments:** Acts as the clean assembly testing ground used to map logical code loops into explicit 4-byte true instruction cells within the system text layout[cite: 1810].

### 2. Binary Translation Telemetry Matrix (`individualAssign1.txt`)
A comprehensive, verified log that documents the manual bit-field breakdown of key MIPS statements:
* [cite_start]**The Structural Breakdown:** Dissects code commands down into their respective structural types, field offsets, hexadecimal bit-patterns, and final 32-bit machine instructions[cite: 1804].

---

## 🔬 Instruction Set Architecture Encoding Standards

[cite_start]MIPS32 partitions all instructions systematically into three fixed-width 32-bit formats to ensure structural consistency and efficient hardware pipeline decoding[cite: 1809, 1810, 1811]:

### 1. R-Type (Register Format)
[cite_start]Utilized for pure register-to-register arithmetic and logical actions[cite: 1812]. [cite_start]It is structurally divided into 6 distinct hardware fields[cite: 1816, 1827, 1832]:
* [cite_start]`opcode` (6 bits), `rs` (5 bits), `rt` (5 bits), `rd` (5 bits), `shamt` (5 bits), and `funct` (6 bits)[cite: 1804, 1832].

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\text{opcode (6b)} & \text{rs (5b)} & \text{rt (5b)} & \text{rd (5b)} & \text{shamt (5b)} & \text{funct (6b)} \\
\hline
\end{array}$$

* [cite_start]**Case Study (`slt $t0, $s0, $s1`) [cite: 1804][cite_start]:** The primary `opcode` field is hardcoded to `000000` because it is an R-type instruction[cite: 1832]. [cite_start]The exact operation is determined by the `funct` suffix field (`101010` $\to$ $0x2a$)[cite: 1804, 1832]. [cite_start]Registers are mapped to their hardware indices ($s_0 = 16$, $s_1 = 17$, $t_0 = 8$)[cite: 1804, 1832]:
  * [cite_start]**Machine Code Output:** `0x0211402a` [cite: 1804]

### 2. I-Type (Immediate / Branch Format)
[cite_start]Utilized for loading constants, computing relative conditional branches, and executing memory operations[cite: 1813]. [cite_start]It features 4 structural fields[cite: 1822]:
* [cite_start]`opcode` (6 bits), `rs` (5 bits), `rt` (5 bits), and `immediate` (16 bits)[cite: 1822].

$$\begin{array}{|c|c|c|c|}
\hline
\text{opcode (6b)} & \text{rs (5b)} & \text{rt (5b)} & \text{immediate (16b)} \\
\hline
\end{array}$$

* [cite_start]**The PC-Relative Branch Constraint:** MIPS does not store a complete 32-bit absolute memory address in a branch instruction because the immediate field is limited to 16 bits[cite: 1835, 1836]. Instead, it uses **PC-Relative Addressing**, where the field stores an signed offset representing the number of instruction words to skip forward or backward from the current Program Counter ($PC + 4$).
* [cite_start]**Case Study (`addi $s0, $zero, -15`) [cite: 1804][cite_start]:** Employs the `opcode` value `001000` ($0x08$)[cite: 1804, 1823]. [cite_start]It encodes negative numbers by converting the constant into a two's complement 16-bit binary representation[cite: 1804]:
  * [cite_start]**Machine Code Output:** `0x2010fff1` [cite: 1804]

### 3. J-Type (Jump Format)
[cite_start]Utilized for long-range unconditional program routing[cite: 1814]. [cite_start]It contains 2 structural fields[cite: 1837, 1844]:
* [cite_start]`opcode` (6 bits) and `target address` (26 bits)[cite: 1844, 1845].

$$\begin{array}{|c|c|}
\hline
\text{opcode (6b)} & \text{target address (26b)} \\
\hline
\end{array}$$

* [cite_start]**Pseudo-Direct Addressing Mechanics:** To map a full 32-bit execution space into a tight 26-bit allocation field, MIPS leverages word alignment drop rules[cite: 1840, 1846, 1847]:
  1. [cite_start]All executable instructions in memory are aligned to 4-byte boundaries, meaning their binary addresses always end in `00`[cite: 1847, 1848].
  2. [cite_start]The encoder strips away these two trailing, redundant lower bits to gain precision[cite: 1847].
  3. [cite_start]It then drops the highest 4 bits of the address space, relying on the current page context to fill them in at runtime[cite: 1847]. [cite_start]This compresses a 32-bit destination address into a highly efficient 26-bit jump target index[cite: 1847].

---

## 🛠️ Verification & Simulator Telemetry (MARS)

To visually confirm code field translations and explore binary formatting grids:

1. [cite_start]**Text Segment Breakdown:** Compile your code inside the simulator window and open the **Text Segment** pane[cite: 1808]. [cite_start]The interface splits your instructions across the **Source Column** (your written assembly code) and the **Code Column** (the real hexadecimal machine words generated by the assembler)[cite: 1821].
2. **Binary Field Mapping:** Hover your mouse over individual hex values inside the machine code window. This highlights exactly how your instruction fields are distributed across the 32-bit word layout.

---

## 🧠 Core Engineering Principles Practiced
* **Instruction Field Breakdown:** Converting assembly text instructions into structured, bit-aligned machine code representations.
* **Offset & Jump Calculations:** Computing relative address modifications for branch conditions and applying compression rules for long-range program jumps.
* **RISC Layout Constraints:** Designing core programs within tight 32-bit instruction limitations using uniform register formatting boundaries.
