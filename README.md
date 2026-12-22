# Hi, I'm Sergio Zapata Valenciano

**Electronic Engineer**, Instituto Tecnológico de Costa Rica (TEC), 2026 · Costa Rica

I design digital hardware and prove that it works: RTL, UVM verification, FPGA and RTL-to-GDSII, plus mixed-signal PCB design.

**Open to roles in design verification, FPGA / ASIC design and hardware engineering.**

[LinkedIn](https://www.linkedin.com/in/sergio-zv) · [szapatav.26@gmail.com](mailto:szapatav.26@gmail.com)

---

## Highlights

| Project | What it shows | Result |
| --- | --- | --- |
| [Async FIFO with UVM](https://github.com/Sergiozapata13/async-fifo-uvm) | Verification: UVM 1.2, SVA, clock domain crossing | 45/45 regression runs pass, 100% functional coverage, 8/8 injected bugs caught |
| [RISC-V vector coprocessor](https://github.com/Sergiozapata13/rvvlite-picorv32-pcpi) | RTL and FPGA: undergraduate thesis | Up to 92% fewer cycles than scalar code, measured in hardware at 100 MHz |
| [RISC-V core for post-quantum crypto](https://github.com/Sergiozapata13/core-riscv-kyber) | Microarchitecture: 5-stage pipeline with custom vector instructions | Full ML-KEM-512 runs on the core in RTL simulation, 1.53× faster end to end |
| [Open-source ASIC flow](https://github.com/Sergiozapata13/asic-openflow-sky130) | Physical design: RTL to GDSII on Sky130 | My thesis design closed timing at 100 MHz with 0 DRC violations |

---

## Selected projects

### Async FIFO verified with UVM

A dual-clock FIFO with Gray-code pointers, designed from scratch and verified with a full UVM environment: two agents, a reference model, a scoreboard and 15 SystemVerilog assertions. I injected 8 bugs on purpose to test the testbench itself. One of them slipped past the basic testbench in 10 of 15 runs; an assertion caught it in all 15. Closed with RTL code coverage (100% statement; every gap explained) and a second simulator: 15/15 runs and 6/6 cover properties on Cadence Xcelium.

### RVV-lite vector coprocessor (thesis)

A 15-instruction subset of the RISC-V Vector Extension, attached to a PicoRV32 core and running on an Artix-7 FPGA.

![Clock cycles of the vector version compared with the scalar version](assets/thesis_cycles.svg)

### RISC-V core with Kyber / ML-KEM acceleration

An RV32I core built from scratch, with vector instructions for the math behind post-quantum encryption. My reference model passes all 110 official NIST ACVP checks for ML-KEM-512, and the firmware running on the core matches that model. The compute instructions take the same number of cycles whatever the data, which helps prevent timing leaks. Verified in RTL simulation; not yet implemented on an FPGA.

### RTL to GDSII with open-source tools

PicoRV32 plus my thesis coprocessor, taken to layout with OpenROAD on the SkyWater 130 nm PDK: timing closed at 100 MHz, with 0 router, antenna and KLayout DRC violations. LVS and foundry signoff are not done.

### More work

- **[4-bit ALU at transistor level](https://github.com/Sergiozapata13/alu4bit-sky130)** (Sky130, ngspice): 8 operations, characterized across process corners, voltage and temperature. A separate Wallace-tree multiplier cut delay by 14.6% and power by 24.7% compared with the array version.
- **RISC-V emulators in [x86-64 assembly](https://github.com/Sergiozapata13/emulador-riscv-x86) and [C](https://github.com/Sergiozapata13/emulador-riscv-c)**: checked against each other over 18,972 identical instructions.
- **SystemVerilog verification**: [IEEE-754 floating-point unit](https://github.com/Sergiozapata13/fpu-ieee754) (213/213 tests pass) and [8088 register bank](https://github.com/Sergiozapata13/reg-bank-8088).
- **STM32 USB + RF board** (KiCad): multilayer design with an nRF24L01+ radio and discrete impedance matching. Schematic and layout complete and DRC-checked; not fabricated.
- **RTL to GDSII with Synopsys tools** (coursework, SAED 90 nm): a register-bank execution unit and a Micro8088.

---

## Skills

| Area | Tools and topics |
| --- | --- |
| **Verification** | SystemVerilog, UVM 1.2, SVA, functional coverage, scoreboards, Cadence Xcelium, Vivado xsim, Verilator, Riviera-PRO |
| **Digital design** | Verilog, RISC-V, pipelining, clock domain crossing, Vivado, Artix-7, timing closure |
| **Physical design** | OpenROAD, Yosys, KLayout, Sky130, Synopsys DC and ICC2 |
| **PCB and analog** | KiCad, LTspice, ngspice, impedance matching, power distribution, EMI fundamentals |
| **Software** | C, Python, x86-64 and RISC-V assembly, Bash, Linux, Git, MATLAB |
