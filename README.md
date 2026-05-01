# RISC-V Pipeline CPU

A 5-stage pipelined RISC-V (RV32I) CPU implementation with cache hierarchy and AXI-Lite peripherals, targeting Xilinx FPGA.

## Project Goal

This project extends a single-cycle CPU into a fully pipelined design with hazard detection, forwarding, branch handling, instruction/data caches, and a bus-connected peripheral system.

## Status

🚧 In progress — see [docs/spec.md](docs/spec.md) for design specification.

## Project Structure

- `rtl/` — Verilog RTL source files
- `tb/` — Testbenches
- `sim/` — Simulation scripts and outputs
- `sw/` — Software (C programs, assembly tests)
- `docs/` — Design documentation

## Toolchain

- Xilinx Vivado (synthesis, implementation, FPGA programming)
- Verilator (RTL simulation)
- RISC-V GCC toolchain (software compilation)

## License

MIT — see [LICENSE](LICENSE).