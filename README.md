# Microwatt SoC with a Hardware CRC Engine

This project is a submission for the Microwatt Momentum Open Hardware Hackathon organized by the OpenPOWER Foundation and ChipFoundry.

---

### 📖 Project Overview

This project focuses on enhancing the Microwatt SoC with a custom **Hardware CRC (Cyclic Redundancy Check) Engine**. The CRC engine, written in Verilog, will function as a high-speed co-processor that calculates data integrity checksums.

By offloading the computationally intensive task of CRC calculation from the CPU to dedicated hardware, this project significantly improves system performance and provides a crucial feature for reliable data communication and storage. The goal is to create a well-verified, efficient, and reusable hardware accelerator.

### ✨ Features

* **Written in Verilog:** The core CRC logic is designed entirely in Verilog.
* **Wishbone Interface:** Connects as a standard slave peripheral to the Microwatt's main bus.
* **Hardware Acceleration:** Provides a significant speedup over a software-based CRC implementation.
* **Standard Polynomial Support:** Implements a common CRC standard (e.g., CRC-32) for broad compatibility.

### 🛠️ Hardware Design

The CRC Engine is a Wishbone slave that the CPU controls via a set of memory-mapped registers. The CPU writes data to the engine one byte/word at a time, and the engine's internal LFSR (Linear-Feedback Shift Register) logic updates the CRC value. When the data stream is finished, the CPU can read the final checksum from a result register.

#### Proposed Register Map

| Address Offset | Register Name | R/W | Description                                                                 |
| :------------- | :------------ | :-- | :-------------------------------------------------------------------------- |
| `0x00`         | `DATA`        | W   | Writing a byte/word to this register feeds it into the CRC engine.          |
| `0x04`         | `CONTROL`     | W   | `Bit 0: reset`. Writing a '1' clears the internal CRC value to its initial state. |
| `0x08`         | `RESULT`      | R   | Reading this register returns the current 32-bit CRC checksum.              |


### 📂 Repository Structure

.
├── hdl/              # Verilog source file for the CRC Engine
├── test/             # Verilog testbench for the standalone CRC module
├── sw/               # C test program for the Microwatt CPU to test the engine
├── librelane/        # Configuration files for the LibreLane hardening flow
├── docs/             # Waveform screenshots, diagrams, and other documentation
├── LICENSE           # The project's open-source license
└── README.md         # This file


### 🚀 How to Run

*Detailed instructions on running the simulations and the physical design flow will be added as the project progresses.*

---

This project is licensed under the **MIT License**. See the `LICENSE` file for details.
