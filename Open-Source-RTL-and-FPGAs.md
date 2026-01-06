This page attempts to capture discussions/roadmap around open sourcing minion RTLs.

# Microarchitecture

One way to potentially sequencing open-sourcing RTLs could be to:

1. Start with a single Minion without VPU - this is what SP (Service Processor) is on ET-SoC-1 today
2. Add VPU (more accurately, put it back in, e.g. under `#define`)
3. Add neighborhood so 8-core configuration is possible (this is goal for Erbium as well)

Alternatively, steps 2 and 3 can be swapped if that's the preference.

A detailed study into how much work is needed for each option should be done before committing. This would also be influenced by work done for fitting Neighborhood into Erbium, and the more can be reused, the better. Still, having a small config available might be beneficial (see note below on FPGA options).

## Substitutions for FPGA

For an FPGA port of Erbium, this is a current list of things that would need attention:

* replace MRAM (with DRAM, or maybe Ultra RAM on Alveo)
* replace latch-based memories (Minion register files and caches)
* replace other small SRAMs outside of the CPU subsystem
* PRCM (power, reset, and clock module) needs to be rewritten and possibly simplified

There may be other things that require changes or modules that would benefit with specifically targeting FPGAs, like multipliers that can target DSP slices instead of doing it in logic.

As a very early estimate, neighborhood (so neigh channel + 8 minions) might use around 1M LUTs and 1M FFs in FPGA, with MRAM, interconnect and peripherals to be added on top.

As work on Minion isotope makes progress compared to ARM isotope, it'll allow us to have a more complete picture of the effort required for porting.

# Potential FPGA targets

A key requirement will be making the RTLs able to run on commercially-available FPGA cards.

Supporting a single vendor's boards and toolchain (AMD in this case) would probably make sense in the beginning, but if we provide just the RTL source code, this might not matter as much (vs 'push-button' flow).

Having some version of Minion fit on the FPGAs that can be synthesized with free or open-source tools would probably allow for project to reach many more people. Digilent's Arty A7-100T listed below is a good example as Vivado license is not needed for it.

Exploratory synthesis runs should be done in the near future to have an estimate on FPGA utilization for some/all proposed configs.

## Summary

| FPGA  | AMD Alveo U250 | AMD Alveo V80 | AWS F2 FPGA | ALINX AXKU5 | Arty A7-100T |
| --- | --- | --- | --- | --- | --- | 
| Chip | UltraScale+ XCU250  | Versal HBM VH1782 | UltraScale+ HBM VU47P | UltraScale+ XCKU5P | Artix 7 XC7A100T | 
| LUTs/System Logic Cells | 1,728K LUTs | 2,600K LUTs / 5,631K logic cells | 2,852K logic cells | 475K logic cells | 101K logic cells | 
| Cost | ~$11k / ~$2k (used) | ~$11k | $1.98/hour | $1k / $200 (used) | $299 | 

## AMD Alveo U250

* Homepage: [AMD Alveo™ U250 Data Center Accelerator Card (Active)](https://www.amd.com/en/products/accelerators/alveo/u250/a-u250-a64g-pq-g.html) - A-U250-A64G-PQ-G
* UltraScale+ XCU250-L2FIGD2104E / Vivado part number: XCU250-FIGD2104-2L-E - 1,728K LUTs, 3,456K registers, 12,288 DSP slices
* [U250 Product Details](https://docs.amd.com/r/en-US/ds962-u200-u250/Alveo-Product-Details)

**This is the FPGA card selected by the hardware team for testing.**

As of this writing (Dec 2025), this card is ~$11k USD retail on [CDW](https://www.cdw.com/product/xilinx-alveo-u250-data-center-accelerator-card-gpu-computing-processor/7283711), but stock is dwindling due to newer versions (see Alveo V80).

## AMD Alveo V80 Compute Accelerator Card

* Homepage: [AMD Alveo V80 Compute Accelerator Card](https://www.amd.com/en/products/accelerators/alveo/v80/a-v80-p64g-pq-g.html)
* [Alveo V80 Data Sheet](https://docs.amd.com/r/en-US/ds1013-v80/Summary)
* [Versal HBM VH1782](https://www.amd.com/en/products/adaptive-socs-and-fpgas/versal/hbm-series.html#product-table) - 2.6M LUTs, 5,631K system logic cells, 10,848 DSP engines

A newer version that AMD recommends over the Alveo U250.  As of this writing (Dec 2025), it retails for $10,643 at [Digikey A-V80-P64G-PQ-G](https://www.digikey.com/en/products/detail/amd/A-V80-P64G-PQ-G/23320208).

## Amazon F2 instances

* Homepage: [AWS F2 Instance](https://aws.amazon.com/ec2/instance-types/f2/)
* Each instance has up to 8x [AMD Virtex UltraScale+ HBM VU47P FPGAs](https://www.amd.com/en/products/adaptive-socs-and-fpgas/fpga/virtex-ultrascale-plus-hbm.html) - 2,852K system logic cells, 9,024 DSP slices
* [AMD Virtex UltraScale+ HBM Product Brief](https://www.amd.com/content/dam/amd/en/documents/products/adaptive-socs-and-fpgas/fpga/ultrascale-plus/virtex-ultrascale-plus-hbm-product-brief.pdf)
* [Now Available – Second-Generation FPGA-Powered Amazon EC2 instances (F2)](https://aws.amazon.com/blogs/aws/now-available-second-generation-fpga-powered-amazon-ec2-instances-f2/)
* [AWS F2 Developer Documentation](https://awsdocs-fpga-f2.readthedocs-hosted.com/latest/)
* [GitHub: AWS FPGA SDK](https://github.com/aws/aws-fpga)

As of this writing (Dec 2025), f2.6xlarge pricing is $1.98/hour which includes 1 FPGA card in us-east1 region.

## ALINX AXKU5 FPGA Dev Board & Kit with AMD Kintex™ US+ XCKU5P

* Homepage: [ALINX AXKUS5 FPGA](https://www.en.alinx.com/Product/FPGA-Development-Boards/Kintex-UltraScale-plus/AXKU5.html)
* [Kintex UltraScale+ XCKU5P-2FFVB676I](https://www.amd.com/en/products/adaptive-socs-and-fpgas/fpga/kintex-ultrascale-plus.html) - 475k system logic cells, 1,824 DSP slices

As of this writing (Dec 2025), the board runs $1,043 direct from ALINX.

[Alibaba cloud FPGA: the 200$ Kintex UltraScale+](https://essenceia.github.io/projects/alibaba_cloud_fpga/) is an interesting write-up of a used card for $200 that has the same XCKU5P UltraScale+ FPGA.

## Arty A7-100T: Artix-7 

* Homepage: [Arty A7 FPGA development board](https://digilent.com/shop/arty-a7-100t-artix-7-fpga-development-board/)
* [AMD Artix 7 XC7A100TCSG324-1](https://www.amd.com/en/products/adaptive-socs-and-fpgas/fpga/artix-7.html) - 101,440 logic cells, 240 dsp slices

As of this writing (Dec 2025), the board runs $299.00 from Digilent.

# Simulation

In addition to providing RTL source code with instructions on how to synthesize it for target FPGA, it might be useful to also release testbench so that designs can be simulated. These are sizeable designs, so running simulations will take CPU time, but is not shouldn't cause any issues with the freely available simulators (Vivado's `xsim`, Verilator, etc.). If UVM is used in the testbench, this would narrow down simulator options, but Verilator recently announced UVM support, so that might be a way. Vivado supports UVM for a few years now, and works reasonably well. In theory, any config could be run in the simulator as it's not bound by hardware resources like FPGA.

# Other Open Source RTL for FPGAs

* [Awesome RISC-V Soft Cores](https://github.com/PythonLinks/awesome-risc-v-soft-cores) - Compares the different RISC-V soft cores in order to help you select the best one for your application.

## vexriscv / vexiiriscv

* [VexRiscv](https://github.com/SpinalHDL/VexRiscv) - A FPGA friendly 32 bit RISC-V CPU implementation
* [VexiiRiscv](https://github.com/SpinalHDL/VexiiRiscv) - Like VexRiscv, but, Harder, Better, Faster, Stronger - supports 64 bit RISC-V
* [litex](https://github.com/enjoy-digital/litex) - Framework to create FPGA Cores/SoCs
* [pythondata modules for litex](https://github.com/litex-hub?q=pythondata-cpu&type=all&language=&sort=) - Litex CPU modules

### CFU-Playground - vexriscv plugins for TinyML

* [CFU-Playground homepage](https://google.github.io/CFU-Playground/) - A full-stack open-source framework for accelerating TinyML
* [CFU-Playground GitHub](https://github.com/google/CFU-Playground) - Source code
* [CFU-Playground Docs](https://cfu-playground.readthedocs.io/en/latest/) - Docs

vexriscv plugins for TinyML ISA extensions.

## Google Coral NPU

* [coralnpu source](https://github.com/google-coral/coralnpu)
* [coralnpu fpga source](https://github.com/google-coral/coralnpu/tree/main/fpga)
* [OpenTitan source](https://github.com/lowRISC/opentitan)

Requires Bazel build ; depends upon OpenTitan for select primitives.  DDR4 functionality is stubbed out in open-source RTL.

## Taxi

* [Taxi Transport Library](https://github.com/fpganinja/taxi) - AXI, AXI stream, Ethernet, and PCIe components in System Verilog

> The goal of the Taxi transport library is to provide a set of performant, easy-to-use building blocks in modern System Verilog facilitating data transport and interfacing, both internally via AXI and AXI stream, and externally via Ethernet, PCI express, UART, and I2C. The building blocks are accompanied by testbenches and simulation models utilizing Cocotb and Verilator.