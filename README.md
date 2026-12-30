![Balaji Naidu V — ECE student learning through projects](./assets/student-banner.svg)

# Balaji Naidu V

**Electronics & Communication Engineering undergraduate** · Embedded firmware · FPGA and PCB design · Automotive software

I design electronics and write firmware for systems that need to recover from faults. My projects range from a CubeSat computer and a Cortex-M microkernel to RISC-V peripherals, automotive networks and edge AI.

**Open to:** Embedded Systems / Firmware internships, Graduate Engineer Trainee (GET) opportunities, and entry-level ECE roles.

[**Engineering portfolio**](https://balu2004naidu-hue007.github.io/) · [Interactive demos](https://balu2004naidu-hue007.github.io/#lab) · [Download a résumé](https://balu2004naidu-hue007.github.io/#resumes) · [Email](mailto:balu2004naidu@gmail.com) · [Try the interactive MICROKERNEL-X lab](https://balu2004naidu-hue007.github.io/MICROKERNEL-X/live.html) · [Browse all repositories](https://github.com/balu2004naidu-hue007?tab=repositories)

## Flagship project · [OBC6B — Fault-tolerant CubeSat computer](https://github.com/balu2004naidu-hue007/OBC6B)

What happens when one processor disagrees with the other two? In my OpenEDA 6B design, an iCE40 FPGA compares replies from three STM32G431 processors. It can isolate a faulty processor, restart it and check its replies before letting it rejoin.

The design spans **four KiCad boards** with redundant power converters and a 256-byte ECC store. A simulated 90-day mission tested recovery. A separate test exposed a limit of majority voting when all three processors received the same false input. Physical testing and peak power verification remain open.

[View schematics](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/OBC6B-J-Schematics.pdf) · [Review slides](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/OBC6B-Review.pdf) · [Demo video](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/OBC6B-Demo.mp4) · [Hardware checks](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/HARDWARE.md)

## Explore the projects

| Try it | What to look for |
|---|---|
| [Mission replay](https://balu2004naidu-hue007.github.io/OBC6B-J-Twin.html) · [3D board explorer](https://balu2004naidu-hue007.github.io/Board-Explorer.html) | Compare one bad reply with a false input shared by all three processors. |
| [DMA cycle comparison](https://balu2004naidu-hue007.github.io/#lab-dma) | See where the CPU wins and where DMA saves cycles in the recorded simulation. |
| [SPI waveform](https://balu2004naidu-hue007.github.io/#lab-spi) | Change modes and follow the sampling edge. |
| [CAN error counter](https://balu2004naidu-hue007.github.io/#lab-can) · [Fault recovery](https://balu2004naidu-hue007.github.io/#lab-fault) | Try Bus-Off and bounded retries in simplified browser models. |
| [Sugarcane prototype](https://balu2004naidu-hue007.github.io/#sugar) | Inspect the electronics and OLED output. Accuracy against physical reference measurements remains open. |

## Other featured projects

| Project | Area | What I built |
|---|---|---|
| [MICROKERNEL-X](https://github.com/balu2004naidu-hue007/MICROKERNEL-X) · [Live lab](https://balu2004naidu-hue007.github.io/MICROKERNEL-X/live.html) | Embedded software / RTOS | Experimental C microkernel with scheduling, synchronization, IPC, memory pools, task recovery, a Cortex-M port, and an interactive WebAssembly lab. [CI runs](https://github.com/balu2004naidu-hue007/MICROKERNEL-X/actions) |
| [RISC-V DMA Controller](https://github.com/balu2004naidu-hue007/riscv-dma-controller) | RTL / SoC design | SystemVerilog DMA controller, arbitration, memory model, bare-metal C driver, and PicoRV32 integration tests. Simulation-verified; no FPGA claim. |
| [APB SPI Controller (SPI-X)](https://github.com/balu2004naidu-hue007/apb-spi-controller) | RTL / SoC peripherals | APB3 SPI master/slave IP in SystemVerilog with asynchronous slave FIFOs, embedded C driver, full mode/width/order simulation, bounded FIFO proofs, and an iCEBreaker/MCP3008 target flow. |
| [AutoCore ECU Simulation](https://github.com/balu2004naidu-hue007/AutoCore-Automotive-ECU-Simulation) | Automotive software | C++17 multi-ECU virtual CAN network with diagnostics, fault injection, controller Bus-Off recovery, and a local dashboard. |
| [AIBARS](https://github.com/balu2004naidu-hue007/AIBARS) | **C++17 embedded reliability** | **C++17 simulator and recovery engine** for fault injection, deterministic detection, diagnosis, bounded recovery, and verification; supported by Python analytics, black-box event recording, incident replay, and a local dashboard. |
| [Sugarcane Maturity Detector](https://github.com/balu2004naidu-hue007/Sugarcane-Maturity-Detector) | Embedded vision / Edge AI | ESP32-S3 image inference using a quantized YOLO11n model, browser interface, optional ESP32-CAM capture, and OLED output. It predicts image classes; it does not directly measure Brix. |
| [AI Industrial Equipment Health Monitoring](https://github.com/balu2004naidu-hue007/AI-Industrial-Equipment-Health-Monitoring) | Industrial monitoring | Python machine-data simulator, dashboard, optional serial ingestion, anomaly screening, and reproducible model-training workflow. |

## C++ implementation highlight — AIBARS

[**AIBARS is built around a C++17 simulator and recovery engine.**](https://github.com/balu2004naidu-hue007/AIBARS) The C++ core handles simulated telemetry, fault detection, rule-based diagnosis, bounded recovery actions, retry limits, and healthy-state verification. Python provides the supporting analytics, advisory classifier, campaign runner, and dashboard. This is a software simulation project; it does not claim physical ECU or industrial-hardware validation.

## Technical skills

**Languages:** C · C++ · Python · SystemVerilog

**Tools & platforms:** KiCad · STM32 · iCE40 · Yosys · nextpnr · ESP-IDF · CMake · GCC · Clang/LLD · Icarus Verilog · GTKWave · QEMU · Git · GitHub Actions · HTML/CSS/JavaScript

**Engineering areas:** PCB layout · FPGA design · Fault-tolerant systems · Embedded C · RTOS concepts · RISC-V · DMA · RTL simulation and verification · CAN · ECU diagnostics · Fault detection and recovery · Edge AI

## Selected validation evidence

| Project | Recorded software/simulation evidence |
|---|---|
| [OBC6B](https://github.com/balu2004naidu-hue007/OBC6B) | All four boards passed configured KiCad ERC and DRC checks. The ECC simulation corrected **3,328 single-bit errors** and detected **19,968 double-bit errors**. [ECC test log](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/jtests/store_test.log) · [Mission results](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/jtests/mission.log) · [Power assumptions](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/evidence/power.csv) |
| [RISC-V DMA Controller](https://github.com/balu2004naidu-hue007/riscv-dma-controller) | **26 Python reference-model tests passed; 8 extended RTL scenarios passed;** arbiter, firmware build, and PicoRV32 integration simulation passed. [Validation record](https://github.com/balu2004naidu-hue007/riscv-dma-controller/blob/main/docs/current_validation.md) · [CPU-vs-DMA simulator-cycle chart](https://github.com/balu2004naidu-hue007/riscv-dma-controller/blob/main/docs/evidence/cpu_vs_dma_simulator_cycles.svg) |
| [MICROKERNEL-X](https://github.com/balu2004naidu-hue007/MICROKERNEL-X) | **1,000 register-preservation checks passed; 2,002 ARM/QEMU context switches** recorded, alongside host and dashboard checks. [GitHub Actions](https://github.com/balu2004naidu-hue007/MICROKERNEL-X/actions) |
| [APB SPI Controller (SPI-X)](https://github.com/balu2004naidu-hue007/apb-spi-controller) | **10 Python tests passed;** C driver/demo checks, Verilator lint, integrated and paired SPI simulations, bounded FIFO formal checks, synthesis and target-flow checks passed. Icarus creates a fresh image but crashes on exit; VVP runs it successfully. [Validation report](https://github.com/balu2004naidu-hue007/apb-spi-controller/blob/main/docs/validation_report.md) |
| [AIBARS](https://github.com/balu2004naidu-hue007/AIBARS) | Automated suite documents **9 focused C++ core checks and 24 Python test methods**, including recovery, replay, model-schema, and API checks. [Final validation report](https://github.com/balu2004naidu-hue007/AIBARS/blob/main/docs/final_validation.md) |
| [AI Industrial Equipment Health Monitoring](https://github.com/balu2004naidu-hue007/AI-Industrial-Equipment-Health-Monitoring) | Pytest suite and GitHub Actions CI cover the simulator, serial parser, scoring, dashboard API, and model-training pipeline. [CI workflow](https://github.com/balu2004naidu-hue007/AI-Industrial-Equipment-Health-Monitoring/actions) |

## Validation scope

Results below the project descriptions come from software tests, simulations or design checks. The sugarcane photos document assembly and one displayed prediction. MICROKERNEL-X still needs physical Cortex-M validation; the RISC-V DMA controller has not been synthesized or tested on an FPGA; SPI-X has an Icarus compiler shutdown anomaly after image generation and still needs full CDC/MTBF sign-off; AutoCore and AIBARS are software simulations; and the industrial-monitoring ML workflow uses synthetic data. Each repository documents its setup, evidence, and limitations.
