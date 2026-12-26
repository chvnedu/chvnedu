# Chinedu Emmanuel

Binghamton University — B.S. Electrical Engineering, expected May 2028

FPGA / RTL / RISC-V / design verification / embedded firmware. Seeking a paid Summer 2027 internship (May 17 – Aug 20, 2027), U.S.-based, open to relocation.

## Flagship project

**[rv32i-single-cycle-core](https://github.com/chvnedu/rv32i-single-cycle-core)** — a 32-bit single-cycle RV32I processor in Verilog, supporting a 21-instruction subset including U-type LUI/AUIPC, with a C reference model.

- Passed all 7 self-checking Verilator test suites, including a CPU integration program covering register writeback, immediate edge cases, x0 protection, and reset.
- Mutation testing caught an injected fault, and GitHub Actions CI runs the regression on every push.

## Other projects

- **[2-bit-flash-adc](https://github.com/chvnedu/2-bit-flash-adc)** — Designed and simulated a 2-bit flash ADC in LTspice using three LM741 comparators, a resistor ladder with nominal thresholds of 1.25, 2.50, and 3.75 V, and a discrete diode encoder. Debugged the breadboard build, raising the encoder middle-code output from ~2.2 V to ~3.9 V in simulation, and verified all four LED codes across a 0–4 V bench ramp.
- **[microblaze-autonomous-robot](https://github.com/chvnedu/microblaze-autonomous-robot)** — Built Embedded C firmware for a Basys3 MicroBlaze robot that navigates to user-entered XY coordinates (±30) through a MOVE_Y, TURN, and MOVE_X state machine, with software PWM, proportional encoder correction, and HC-SR04 obstacle avoidance.
- **[Bomb Diffuser](https://github.com/chvnedu/bomb-diffuser-fpga)** — Designed a four-digit countdown game in structural Verilog for the Basys3 Artix-7 FPGA, using LFSR challenge generation, binary switch input checking, debounced buttons, and a multiplexed seven-segment display against a 16-LED countdown timer.

## Skills

Verilog · C · C++ · Python · MATLAB · AMD Vivado · Verilator · AMD Vitis · LTspice · Git · Linux

RTL design · FPGA development · finite-state machines · static timing analysis · self-checking testbenches · directed regression · embedded hardware · lab bench work (oscilloscopes, function generators, power supplies, multimeters, soldering)

## Links

- [LinkedIn](https://www.linkedin.com/in/chinedusemmanuel)
- [RV32I core](https://github.com/chvnedu/rv32i-single-cycle-core)
- [2-bit flash ADC](https://github.com/chvnedu/2-bit-flash-adc)
- [MicroBlaze autonomous robot](https://github.com/chvnedu/microblaze-autonomous-robot)
- [Bomb Diffuser](https://github.com/chvnedu/bomb-diffuser-fpga)

IEEE Ambassador · NSBE Active Member
