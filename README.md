\# 32-Bit RISC-V Processor



A custom 32-bit RISC-V processor designed using Verilog HDL, verified through Verilator-based simulation, and evaluated through synthesis and static timing analysis using the SKY130 standard-cell library.



\## Overview



This project implements a custom 32-bit RISC-V processor supporting a selected subset of the RV32I instruction set.



The project focuses on processor architecture, RTL design, instruction execution, functional verification, logic synthesis, technology mapping, and preliminary physical-design analysis.



\## Architecture



The processor consists of the following RTL modules:



\- Adder

\- Arithmetic Logic Unit (ALU)

\- Register File

\- Program Counter

\- Instruction Decoder

\- Immediate Generator

\- Instruction Memory

\- Data Memory

\- Branch Comparator

\- Control Unit

\- CPU Core



\## Supported Instructions



| Category | Instructions |

|---|---|

| Arithmetic | ADD, SUB, ADDI |

| Logical | AND, OR, XOR, ANDI, ORI, XORI |

| Comparison | SLT, SLTU, SLTI, SLTIU |

| Shift | SLL, SRL, SRA, SLLI, SRLI, SRAI |

| Memory | LW, SW |

| Branch | BEQ, BNE, BLT, BGE, BLTU, BGEU |

| Upper Immediate | LUI, AUIPC |

| Jump | JAL, JALR |



\## Tools and Technologies



\- Verilog HDL

\- Verilator

\- C++

\- Yosys

\- OpenSTA

\- SKY130 Standard Cell Library

\- WSL Ubuntu

\- GTKWave (optional waveform analysis)



\## Functional Verification



The processor was verified using individual module testbenches, integration tests, boundary-condition tests, and CPU-level regression testing.



\### Verified Functionality



\- Arithmetic and logical operations

\- Signed and unsigned comparisons

\- Shift operations

\- Load and store operations

\- Conditional branching

\- JAL and JALR jump operations

\- LUI and AUIPC

\- Register x0 protection

\- CPU reset behaviour

\- Instruction and data memory boundaries

\- Unsupported instruction handling



\### Regression Results



| Metric | Result |

|---|---:|

| Total Testbenches | 33 |

| Passed | 33 |

| Failed | 0 |

| Pass Rate | 100% |



\*\*Final Verification Status: ALL 33 TESTBENCHES PASSED\*\*



The regression results are recorded in the project logs.



\## Logic Synthesis and Technology Mapping



The processor RTL was synthesized using Yosys and mapped to the SKY130 standard-cell library.



\### Preliminary Synthesis Results



| Metric | Result |

|---|---:|

| Target Library | SKY130 |

| Mapped Standard-Cell Area | 313,924.8288 µm² |

| Area in mm² | 0.313925 mm² |



These are preliminary mapped-area results and do not represent final fabricated silicon area.



\## Static Timing Analysis



Static timing analysis was performed using OpenSTA with the generated mapped netlist and timing constraints.



| Metric | Result |

|---|---:|

| Timing Constraint | 10 ns |

| Target Clock Frequency | 100 MHz |

| Worst Register-to-Register Slack | -97.9061 ns |

| Timing Status | Not Met |



The negative slack indicates that the current implementation does not meet the specified timing constraint. Timing optimization and closure remain future work.



\## Project Structure



```text

custom-riscv/

│

├── rtl/

├── tb/

├── synth/

├── logs/

├── reports/

├── scripts/

├── pdk/

├── README.md

└── .gitignore

```



Additional synthesis, timing-analysis, and verification artifacts are maintained in their respective directories.



\## Running the Simulation



From the WSL Ubuntu terminal:



```bash

cd \~/custom-riscv

```



Build and run the processor using the project's Verilator build configuration and testbench.



The regression logs contain the recorded test execution results.



\## Project Status



| Stage | Status |

|---|---|

| RTL Design | Completed |

| Verilator Functional Verification | 33/33 Passed |

| Logic Synthesis | Completed |

| SKY130 Technology Mapping | Completed |

| Static Timing Analysis | Completed |

| Timing Closure | Pending |

| FPGA / Hardware Implementation | Future Work |



\## Project Objective



This project demonstrates the design and verification of a custom 32-bit RISC-V processor, along with an ASIC-oriented synthesis and timing-analysis workflow.



It provides practical experience in digital system design, computer architecture, RTL verification, logic synthesis, and standard-cell technology mapping.

