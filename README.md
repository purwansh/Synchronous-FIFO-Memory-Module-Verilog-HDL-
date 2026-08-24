# Synchronous FIFO Memory Module (Verilog HDL)

A robust, synthesizable Synchronous First-In-First-Out (FIFO) memory module designed in Verilog HDL. This project implements reliable data buffering and flow control for digital systems operating within a single synchronous clock domain[cite: 9].

---

## 1. Project Specifications

| Parameter | Specification |
| :--- | :--- |
| **FIFO Depth** | 8 Words[cite: 9] |
| **Data Width** | 16 Bits[cite: 9] |
| **Pointer Width** | 4 Bits ($N+1$ bits for tracking)[cite: 9] |
| **Control Signals** | Write Enable (`w_en`), Read Enable (`r_en`)[cite: 9] |
| **Status Flags** | `full`, `empty`[cite: 9] |
| **Reset** | Active-Low Asynchronous Reset (`rst_n`)[cite: 9] |
| **Simulation Tool** | Icarus Verilog / GTKWave |

---

## 2. Architecture & Design Principles

The synchronous FIFO utilizes a dual-port RAM approach governed by independent read and write pointers. Both operations are synchronized to the positive edge of a common system clock (`clk`)[cite: 9].

### A. The $N+1$ Bit Pointer Strategy
For a FIFO of depth $2^N$ (here, $N=3$ for a depth of 8), the pointers are sized at $N+1$ bits (4 bits)[cite: 9]. The lower $N$ bits (`[2:0]`) are used to address the memory array, while the Most Significant Bit (MSB, `[3]`) tracks the wrap-around status[cite: 9].

### B. Status Flag Logic
This extra MSB allows the design to easily distinguish between a completely full and a completely empty FIFO without needing an up/down counter:

* **Empty Condition:** The FIFO is empty when both the read and write pointers are completely identical (both address and wrap-around match)[cite: 9].
  ```verilog
  assign empty = (w_ptr == r_ptr);
