# Chinedu Emmanuel

Binghamton University — B.S. Electrical Engineering, expected May 2028

FPGA / RTL / RISC-V / design verification / embedded firmware. Seeking a paid Summer 2027 internship (May 17 – Aug 20, 2027), U.S.-based, open to relocation.

## Flagship project

**[rv32i-single-cycle-core](https://github.com/chvnedu/rv32i-single-cycle-core)** — a 32-bit single-cycle RV32I processor in Verilog, supporting ADD, SUB, ADDI, AND, OR, and XOR, with a C reference model for the same subset.

- Passed all 7 self-checking Verilator test suites, including a 13-word CPU integration test covering register writeback, immediate edge cases, x0 protection, and reset.
- Synthesized, placed, and routed the Artix-7 core in Vivado 2025.1, meeting post-route internal CPU timing at 83.33 MHz with +0.280 ns worst setup slack.

## Other projects

- **[2-bit-flash-adc](https://github.com/chvnedu/2-bit-flash-adc)** — designed and simulated a 2-bit flash ADC in LTspice (three LM741 comparators, resistor ladder, discrete diode encoder); debugged the breadboard build with teammates, fixing an encoder output level too low to light the LED, and verified all four LED codes across a 0–4 V bench ramp.
- Developed Embedded C firmware for a MicroBlaze-based autonomous robot on Basys3, using memory-mapped GPIO and hardware timers to interface with motors, wheel encoders, and an ultrasonic sensor.
- Designed a four-digit countdown game in structural Verilog for the Basys3 Artix-7 FPGA, using LFSRs for challenge generation and a finite-state machine to compare switch inputs.

## Skills

Verilog · C · C++ · Python · MATLAB · AMD Vivado · Verilator · AMD Vitis · LTspice · Git · Linux

RTL design · FPGA development · finite-state machines · static timing analysis · self-checking testbenches · directed regression · embedded hardware · lab bench work (oscilloscopes, function generators, power supplies, multimeters, soldering)

## Links

- [LinkedIn](https://www.linkedin.com/in/chinedusemmanuel)
- [RV32I core](https://github.com/chvnedu/rv32i-single-cycle-core)
- [2-bit flash ADC](https://github.com/chvnedu/2-bit-flash-adc)
