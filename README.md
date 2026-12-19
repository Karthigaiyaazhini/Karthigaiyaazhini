# Hi, I'm Karthigaiyaazhini

Focused on **RTL Design, Digital Verification, Mixed-Signal Simulation, and RISC-V SoC Integration**.
All digital blocks are lint-clean with **Verilator (-Wall)**, simulated with **Icarus Verilog**, and verified with self-checking testbenches in **GTKWave**.

## Portfolio Progression: Building Blocks to SoC

    [sync-fifo-verilog] --+
                          +--> [uart-fifo-verilog] --+
    [uart-verilog] -------+                          |
                                                     +--> [rv32i-soc-verilog]
    [rv32i-mini-verilog] ----------------------------+
    [spi-master-verilog] ----------------------------+

    [gas-sensor-comparator-ltspice]  (Analog / Mixed-Signal Front-End)

## Repositories

### System-on-Chip & Processor Architecture
| Repository | Description | Key Verification |
| :--- | :--- | :--- |
| [**rv32i-soc-verilog**](https://github.com/Karthigaiyaazhini/rv32i-soc-verilog) | Memory-mapped RV32I SoC integrating 64-word Data RAM, FIFO-buffered UART, and SPI Mode 0 Master | Firmware-driven ROM testbench verifying RAM sw/lw, UART 'A' (0x41) loopback, and SPI 0xA5 loopback |
| [**rv32i-mini-verilog**](https://github.com/Karthigaiyaazhini/rv32i-mini-verilog) | Single-cycle RV32I RISC-V core (alu, regfile, immgen, control, top) supporting R/I/S/B/U/J instructions | Self-checking assembly program testing arithmetic, load/store, and taken branch skipping |

### Peripherals & Digital Building Blocks
| Repository | Description | Key Verification |
| :--- | :--- | :--- |
| [**uart-fifo-verilog**](https://github.com/Karthigaiyaazhini/uart-fifo-verilog) | SoC-style FIFO-buffered 8N1 UART peripheral with 3-state TX drain FSM and sticky RX overflow flag | Burst loopback verification with Verilator -Wall clean lint |
| [**spi-master-verilog**](https://github.com/Karthigaiyaazhini/spi-master-verilog) | Parameterized SPI Mode 0 (CPOL=0, CPHA=0) full-duplex master with configurable CLK_DIV | Self-checking loopback across 0xA5, 0x3C, 0xFF, 0x00, 0x5A |
| [**uart-verilog**](https://github.com/Karthigaiyaazhini/uart-verilog) | Parameterized 8N1 UART TX/RX with 2-FF input synchronizer | Loopback testbench verifying full frame timing |
| [**sync-fifo-verilog**](https://github.com/Karthigaiyaazhini/sync-fifo-verilog) | Parameterized synchronous FIFO buffer (fifo_buffer.v) | Self-checking testbench verifying empty/full flags and pointer wrap |

### Analog & Mixed-Signal
| Repository | Description |
| :--- | :--- |
| [**gas-sensor-comparator-ltspice**](https://github.com/Karthigaiyaazhini/gas-sensor-comparator-ltspice) | Mixed-signal comparator netlist and hysteresis loop analysis in LTspice |

## Toolchain
Verilog HDL · Verilator · Icarus Verilog · GTKWave · LTspice · Git / WSL
