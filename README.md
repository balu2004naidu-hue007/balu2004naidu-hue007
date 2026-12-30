![Balaji Naidu V — ECE student learning through projects](./assets/student-banner.svg)

# Balaji Naidu V

**Embedded firmware · Edge AI · Digital design**<br>
B.E. Electronics and Communication Engineering, AMC Engineering College · Bengaluru · Class of 2027

I build embedded systems and test how they behave when timing, data or hardware goes wrong. I’m looking for firmware internships and graduate engineering roles.

[Portfolio](https://balu2004naidu-hue007.github.io/) · [Interactive labs](https://balu2004naidu-hue007.github.io/#lab) · [Résumés](https://balu2004naidu-hue007.github.io/#resumes) · [Email](mailto:balu2004naidu@gmail.com)

## Handheld sugarcane maturity detector

My final-year project runs a quantized YOLO11n model on an ESP32-S3. The OLED shows a maturity prediction in the field. A phone on the local Wi-Fi network shows individual stalks, predicted Brix categories and processing time.

<a href="https://balu2004naidu-hue007.github.io/#sugar">
  <img height="210" alt="OLED showing NOT MATURE and Low Brix" src="https://raw.githubusercontent.com/balu2004naidu-hue007/Sugarcane-Maturity-Detector/57c2e01271d48dc5534cc2b0592b0075672198ec/assets/handheld.webp">
  <img height="210" alt="Wiring, display and battery inside the enclosure" src="https://raw.githubusercontent.com/balu2004naidu-hue007/Sugarcane-Maturity-Detector/57c2e01271d48dc5534cc2b0592b0075672198ec/assets/assembly.webp">
  <img height="210" alt="Two High detections on the phone" src="https://raw.githubusercontent.com/balu2004naidu-hue007/Sugarcane-Maturity-Detector/57c2e01271d48dc5534cc2b0592b0075672198ec/assets/high.webp">
  <img height="210" alt="Low and Medium detections on the phone" src="https://raw.githubusercontent.com/balu2004naidu-hue007/Sugarcane-Maturity-Detector/57c2e01271d48dc5534cc2b0592b0075672198ec/assets/mixed.webp">
</a>

| Phone demo | Displayed verdict | On device | Including Wi-Fi |
|---|---|---:|---:|
| Two High predictions | MATURE | 3.4 s | 3.8 s |
| One Low and one Medium | NOT MATURE | 3.4 s | 3.6 s |

The highest-confidence detection sets the headline. These two examples show the interface and timing. Testing prediction accuracy requires matching each stalk to a refractometer reading.

[Hardware gallery](https://balu2004naidu-hue007.github.io/#sugar) · [Firmware and setup](https://github.com/balu2004naidu-hue007/Sugarcane-Maturity-Detector) · [Dashboard tests](https://github.com/balu2004naidu-hue007/Sugarcane-Maturity-Detector/actions)

## Board design and simulation · [OBC6B — Fault-tolerant CubeSat computer](https://github.com/balu2004naidu-hue007/OBC6B)

What happens when one processor disagrees with the other two? In this design, an iCE40 FPGA compares replies from three STM32G431 processors. It can isolate a faulty processor, restart it and check its replies before letting it rejoin.

The design spans **four KiCad boards** with redundant power converters and a 256-byte ECC store. A simulated 90-day mission tested recovery. A separate test exposed a limit of majority voting when all three processors received the same false input. Physical testing and peak power verification remain open.

[View schematics](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/OBC6B-J-Schematics.pdf) · [Review slides](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/OBC6B-Review.pdf) · [Demo video](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/OBC6B-Demo.mp4) · [Hardware checks](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/HARDWARE.md)

## Explore the projects

| Try it | What to look for |
|---|---|
| [Mission replay](https://balu2004naidu-hue007.github.io/OBC6B-J-Twin.html) · [3D board explorer](https://balu2004naidu-hue007.github.io/Board-Explorer.html) | Compare one bad reply with a false input shared by all three processors. |
| [DMA cycle comparison](https://balu2004naidu-hue007.github.io/#lab-dma) | See where the CPU wins and where DMA saves cycles in the recorded simulation. |
| [SPI waveform](https://balu2004naidu-hue007.github.io/#lab-spi) | Change modes and follow the sampling edge. |
| [CAN error counter](https://balu2004naidu-hue007.github.io/#lab-can) · [Fault recovery](https://balu2004naidu-hue007.github.io/#lab-fault) | Try Bus-Off and bounded retries in simplified browser models. |

## More projects

| Project | Area | What I built |
|---|---|---|
| [MICROKERNEL-X](https://github.com/balu2004naidu-hue007/MICROKERNEL-X) · [Live lab](https://balu2004naidu-hue007.github.io/MICROKERNEL-X/live.html) | Embedded software / RTOS | Experimental C microkernel with scheduling, synchronization, IPC, memory pools, task recovery, a Cortex-M port, and an interactive WebAssembly lab. [CI runs](https://github.com/balu2004naidu-hue007/MICROKERNEL-X/actions) |
| [RISC-V DMA Controller](https://github.com/balu2004naidu-hue007/riscv-dma-controller) | RTL / SoC design | SystemVerilog DMA controller, arbitration, memory model, bare-metal C driver, and PicoRV32 integration tests. |
| [APB SPI Controller (SPI-X)](https://github.com/balu2004naidu-hue007/apb-spi-controller) | RTL / SoC peripherals | APB3 SPI master/slave IP in SystemVerilog with asynchronous slave FIFOs, embedded C driver, full mode/width/order simulation, bounded FIFO proofs, and an iCEBreaker/MCP3008 target flow. |
| [AutoCore ECU Simulation](https://github.com/balu2004naidu-hue007/AutoCore-Automotive-ECU-Simulation) | Automotive software | C++17 multi-ECU virtual CAN network with diagnostics, fault injection, controller Bus-Off recovery, and a local dashboard. |
| [AIBARS](https://github.com/balu2004naidu-hue007/AIBARS) | Fault recovery | C++17 simulation with fault injection, bounded retries and Python incident replay. |
| [AI Industrial Equipment Health Monitoring](https://github.com/balu2004naidu-hue007/AI-Industrial-Equipment-Health-Monitoring) | Industrial monitoring | Python machine-data simulator, dashboard, optional serial ingestion, anomaly screening, and reproducible model-training workflow. |

## Technical skills

**Languages:** C · C++ · Python · SystemVerilog

**Tools & platforms:** KiCad · STM32 · iCE40 · Yosys · nextpnr · ESP-IDF · CMake · GCC · Clang/LLD · Icarus Verilog · GTKWave · QEMU · Git · GitHub Actions · HTML/CSS/JavaScript

**Engineering areas:** PCB layout · FPGA design · Fault-tolerant systems · Embedded C · RTOS concepts · RISC-V · DMA · RTL simulation and verification · CAN · ECU diagnostics · Fault detection and recovery · Edge AI

## Selected validation evidence

| Project | Recorded software/simulation evidence |
|---|---|
| [OBC6B](https://github.com/balu2004naidu-hue007/OBC6B) | All four boards passed configured KiCad ERC and DRC checks. The ECC simulation corrected **3,328 single-bit errors** and detected **19,968 double-bit errors**. [ECC test log](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/jtests/store_test.log) · [Mission results](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/jtests/mission.log) · [Power assumptions](https://github.com/balu2004naidu-hue007/OBC6B/blob/main/evidence/power.csv) |
| [RISC-V DMA Controller](https://github.com/balu2004naidu-hue007/riscv-dma-controller) | **26 Python tests and 8 extended RTL scenarios passed.** In the Linux PicoRV32 simulation, DMA used 699 cycles for 256 bytes versus 1,883 for the CPU. [Reproduce the run](https://github.com/balu2004naidu-hue007/riscv-dma-controller/actions) [Validation record](https://github.com/balu2004naidu-hue007/riscv-dma-controller/blob/main/docs/current_validation.md) · [CPU-vs-DMA simulator-cycle chart](https://github.com/balu2004naidu-hue007/riscv-dma-controller/blob/main/docs/evidence/cpu_vs_dma_simulator_cycles.svg) |
| [MICROKERNEL-X](https://github.com/balu2004naidu-hue007/MICROKERNEL-X) | **1,000 register-preservation checks passed. 2,002 ARM/QEMU context switches** recorded, alongside host and dashboard checks. [GitHub Actions](https://github.com/balu2004naidu-hue007/MICROKERNEL-X/actions) |
| [APB SPI Controller (SPI-X)](https://github.com/balu2004naidu-hue007/apb-spi-controller) | **10 Python tests passed.** C driver/demo checks, Verilator lint, integrated and paired SPI simulations, bounded FIFO formal checks, synthesis and target-flow checks passed. The Linux simulation now runs in [CI](https://github.com/balu2004naidu-hue007/apb-spi-controller/actions). [Validation report](https://github.com/balu2004naidu-hue007/apb-spi-controller/blob/main/docs/validation_report.md) |
| [AIBARS](https://github.com/balu2004naidu-hue007/AIBARS) | Automated suite documents **9 focused C++ core checks and 24 Python test methods**, including recovery, replay, model-schema, and API checks. [Final validation report](https://github.com/balu2004naidu-hue007/AIBARS/blob/main/docs/final_validation.md) |
| [AI Industrial Equipment Health Monitoring](https://github.com/balu2004naidu-hue007/AI-Industrial-Equipment-Health-Monitoring) | Pytest suite and GitHub Actions CI cover the simulator, serial parser, scoring, dashboard API, and model-training pipeline. [CI workflow](https://github.com/balu2004naidu-hue007/AI-Industrial-Equipment-Health-Monitoring/actions) |

## What still needs a bench test

MICROKERNEL-X runs under QEMU. The DMA and SPI projects still need physical FPGA validation. AutoCore and AIBARS use simulated faults, and the industrial monitoring model trains on synthetic data. Each repository explains how to reproduce its checks.
