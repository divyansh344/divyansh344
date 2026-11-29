# Divyansh Tripathi

Final-year B.Tech Electrical Engineering student at NIT Rourkela (2027), targeting **RTL Design** and **FPGA Prototyping** roles.
I write synthesizable Verilog/SystemVerilog and bring it up on Xilinx/AMD FPGAs (Kria KR260, Zynq-7000) with AXI4 interfaces.

## Featured projects

| Project | What it is | Key result | Link |
|---|---|---|---|
| IEEE 802.1Qcr Asynchronous Traffic Shaper | TSN traffic shaper for 16 flows and 4 priority classes, with an AXI4-Stream/AXI4-Lite datapath, on Kria KR260. Team project; I did the RTL and FPGA prototyping. | 100 MHz timing closed (Fmax 162.7 MHz). Bit-exact against a Python model over 4,000 random frames, on-board via AXI DMA loopback. | [repo](https://github.com/divyansh344/IEEE-802.1Qcr-Asynchronous-Traffic-Shaper.git) |
| 5-Stage Pipelined RISC-V Core & SoC | RV32I core with forwarding, load-use stalls and branch interlocks, wrapped in AXI4-Lite on Kria KR260 | Runs compiled bare-metal C (Bubble Sort, Radix Sort) on FPGA hardware via PYNQ | [repo](https://github.com/divyansh344/riscv-pipelined-core) |
| Pipelined Image Convolution Accelerator | Parameterized SystemVerilog 2D convolution: BRAM line buffers feeding 4 parallel 3×3 engines at 1 pixel/clock | 100 MHz post-route on Zynq-7000 (Fmax 116.4 MHz). Bit-exact 512×512 Sobel output against a Python model. | [repo](https://github.com/divyansh344/Pipelined-Image-Convolution-Accelerator) |

**Hackathon builds (private repos)**
- **ShadowCore-RV**, IEEE EDGE AI Hackathon 2026 Finalist (Rank 6): a fault-tolerant RV32I core using SECDED+CRC-8, a shadow ALU and TMR PC voting. I led the FPGA prototyping.
- **AXI4-Lite GPS-IMU Sensor Fusion Platform**, SAKEC ChipMonk Hackathon 2026 National Finalist: I designed the full RTL and Vivado platform (UART GPS and I2C IMU IPs) on ZedBoard.

## Skills
- **HDL / languages:** Verilog, SystemVerilog, C, Python
- **Protocols:** AXI4-Lite, AXI4-Stream, SPI, I2C, UART
- **Tools:** Vivado, Vitis, PYNQ, MATLAB/Simulink, Git
- **Boards:** Kria KR260, ZedBoard (Zynq-7000), PYNQ-Z2, Basys 3

## Contact
[LinkedIn](https://www.linkedin.com/in/divyansh-tripathi-124321284/) · [GitHub](https://github.com/divyansh344)
