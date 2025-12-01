This page attempts to capture thoughts around various real-time operating systems (RTOS) and applicability (or not) to Erbium in a low-memory/low-core embedded environment.

Please see [Embedded Inference Frameworks](https://github.com/nekkoai/atlantis/wiki/Embedded-Inference-Frameworks) for a discussion of higher-level inference frameworks.  Ideally, these frameworks would be able to run on any of the below RTOS.

Other readings:
* [Reddit Thread on Zephyr vs NuttX](http://reddit.com/r/embedded/comments/w5cq50/zephyr_vs_nuttx_could_you_tell_your_experience_on/)
* [Reddit Thread on Zephyr vs FreeRTOS](https://www.reddit.com/r/embedded/comments/1ml6zse/looking_for_realworld_pros_of_zephyr_over_freertos/)

# Erbium Constraints

As of this writing (Nov 2025), Erbium is expected to have roughly the following [proposed architecture](https://github.com/aifoundry-org/erbium/wiki/Proposed-architecture):
* Full ET Neighborhood of [8 Minion cores](https://github.com/aifoundry-org/et-man/blob/main/ET%20Minion%20Overview.pdf) running at 1GHz
* RISC-V ISA - specifically RV64IMFC + Zicsr + Zifenci
* 16MB of Magnetoresistive RAM (MRAM)
* PLIC interrupt controller
* No MMU

As of this writing (Nov 2025), the direction is that SMP configurations are likely not to be supported in Erbium.  Therefore, addressing all 8 minions would require something like [OpenAMP](https://www.openampproject.org/) or yet-to-be-determined frameworks.

## Workalike

As of this writing (Nov 2025), a simulator for Erbium has begun development in [et-platform](https://github.com/aifoundry-org/et-platform) as part of sw-sysemu.  There are also plans to create an FPGA-able target in the future.  In order to bootstrap system-level conversations while those hardware and platform efforts are underway, we need an interim substitute.

Therefore, a close available workalike to the above Erbium constraints is [VexiiRiscv](https://github.com/SpinalHDL/VexiiRiscv).  This allows a RISC-V 64-bit CPU with ISA matching that of the Erbium specifications above.  VexiiRiscv is the next-generation successor of [VexRiscv](https://github.com/SpinalHDL/VexRiscv) - notably, it introduces RISC-V 64-bit ISA support which aligns with the expected Erbium ISA.  It is understood that the PLIC and other peripherals will likely be different on a real Erbium board.

On a [Digilent Arty A7-100t](https://digilent.com/shop/arty-a7-100t-artix-7-fpga-development-board/) with an [Artix-7 XC7A100TCSG324-1](https://www.amd.com/en/products/adaptive-socs-and-fpgas/fpga/artix-7.html#product-table) that has ~100k logic cells, it is possible to create a 4-core RISCV64 CPU at 100MHz.  Of note, most of these RTOSes discussed here already support these Arty A7 boards with a Vexriscv core and are beginning to land support for Vexiiriscv as well.

Therefore, we will focus on the Arty A7 with Vexiiriscv cores as a target for any discussions below.  As the Erbium simulator and FPGA targets become available that can replace any Vexiiriscv efforts, it is expected to revisit these workalikes.

# Zephyr

* [Zephyr](https://www.zephyrproject.org/)
* [Zephyr Source](https://github.com/zephyrproject-rtos/zephyr)
* [Zephyr Docs](https://docs.zephyrproject.org/latest/)
* Sponsor: Linux Foundation

> The Zephyr OS is based on a small-footprint kernel designed for use on resource-constrained and embedded systems: from simple embedded environmental sensors and LED wearables to sophisticated embedded controllers, smart watches, and IoT wireless applications.

As of this writing (Nov 2025), there is a draft WIP PR to add in Vexiiriscv support to Zephyr:
* [soc: litex: split litex_vexriscv #96274](https://github.com/zephyrproject-rtos/zephyr/pull/96274)

## MRAM support

Zephyr has support for a key-value store called [Zephyr Memory Storage (ZMS)](https://docs.zephyrproject.org/latest/services/storage/zms/zms.html) suitable for MRAM:

> Zephyr Memory Storage is a new key-value storage system that is designed to work with all types of non-volatile storage technologies. It supports classical on-chip NOR flash as well as new technologies like RRAM and MRAM that do not require a separate erase operation at all, that is, data on these types of devices can be overwritten directly at any time.

* [ZMS Example Docs](https://docs.zephyrproject.org/latest/samples/subsys/fs/zms/README.html#zms)
* [ZMS Example Source](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/subsys/fs/zms)

## Ocre - Containers on Zephyr

* [Ocre](https://lfedge.org/projects/ocre/)
* [ocre-runtime Source](https://github.com/project-ocre/ocre-runtime)
* [Ocre: A Tiny Open-Source Container Runtime for Embedded Systems](https://zephyrproject.org/ocre-a-tiny-open-source-container-runtime-for-embedded-systems/) - introduction/whitepaper on Ocre

> Ocre leverages WebAssembly (Wasm) to extend OCI-like software containerization to resource-constrained edge devices that have historically run firmware or embedded Linux. The Ocre runtime abstracts hardware complexity and enables code written in choice of programming language to be broken out into containerized applications that are developed and managed independently and have a footprint up to 2000X lighter than traditional container binaries.

## Other links
* [Zephyr Project Overview](https://www.zephyrproject.org/wp-content/uploads/2025/06/Zephyr-Overview-20250626.pdf) - Slides reviewing Zephyr
* [Application Development with Zephyr](https://docs.zephyrproject.org/latest/develop/application/index.html#application-development) - Guide to building applications with Zephyr

# Apache NuttX

* [Apache NuttX](https://nuttx.apache.org/)
* [Apache NuttX Source](https://github.com/apache/nuttx)
* [Apache NuttX Apps](https://github.com/apache/nuttx-apps) - collection of tools, shells, network utilities, libraries, interpreters and can be used with the NuttX RTOS
* [Apache NuttX Docs](https://nuttx.apache.org/docs/latest/index.html)
* Sponsor: The ASF

> NuttX is a free and open-source (FOSS) real-time operating system (RTOS) with an emphasis on standards compliance and small footprint. Scalable from 8-bit to 64-bit microcontroller environments, the primary governing standards in NuttX are POSIX and ANSI standards. Additional standard APIs from Unix and other common RTOS’s (such as VxWorks) are adopted for functionality not available under these standards, or for functionality that is not appropriate for deeply-embedded environments (such as fork()).

For existing applications that are expecting a POSIX/ANSI interface, NuttX offers a viable path. Notably, Erbium will almost certainly not have an MMU - so, the flat build model would likely apply.  From [Linux Processes versus NuttX Tasks](https://nuttx.apache.org/docs/latest/implementation/processes_vs_tasks.html):

> NuttX can be built in several different ways:
>
> Kernel Build - The kernel build, selected with CONFIG_BUILD_KERNEL, uses the MCU’s Memory Management Unit (MMU) to implement processes very similar to Linux processes. There is no interesting discussion here; NuttX behaves very much like Linux.
>
> Flat Build - Most resource-limited MCUs have no MMU and the code is built as a blob that runs in an unprotected, flat address space out of on-chip FLASH memory. This build mode is selected with CONFIG_BUILD_FLAT and is, by far, the most common way that people build NuttX. This is the interesting case to which this Wiki page is directed.
>
> Protected Build - Another build option is the protected build. This is essentially the same as the flat build, but uses the MCU’s Memory Protection Unit (MPU) to separate unproctect user address ranges from protected system address ranges. The comments of this Wiki page also apply in this case.

## Python on Apache NuttX

Due to the underlying POSIX compatibility making it easy to port existing applications, the full CPython interpreter has been ported and is available on select NuttX environments.  As of this writing (Nov 2025), it is available on RISC-V QEMU (emulated) and on Espressif’s ESP32-S3.  For more, please see:

* [Python Interpreter on NuttX](https://nuttx.apache.org/docs/latest/applications/interpreters/python/index.html)
* [FEATURE Python on NuttX: known issues, "TO-DO" list, and general enhancements](https://github.com/apache/nuttx-apps/issues/2884)
* [nuttx-apps - interpreters/python source](https://github.com/apache/nuttx-apps/tree/master/interpreters/python)

## Other links

* [NuttX Userspace API](https://nuttx.apache.org/docs/latest/reference/user/index.html)
* [Getting Started with (Apache) NuttX RTOS - Part 1](https://www.embeddedrelated.com/showarticle/1524.php)

# FreeRTOS

* [FreeRTOS](https://www.freertos.org/)
* [FreeRTOS Source](https://github.com/FreeRTOS/FreeRTOS)
* Sponsor: Amazon

> FreeRTOS is a market-leading embedded system RTOS supporting 40+ processor architectures with a small memory footprint, fast execution times, and cutting-edge RTOS features and libraries including Symmetric Multiprocessing (SMP), a thread-safe TCP stack with IPv6 support, and seamless integration with cloud services. It’s open-source and actively supported and maintained.

Of note, ET-SoC-1 service processor runs FreeRTOS on a minion core in [Service Processor BL2 mode](https://github.com/aifoundry-org/et-platform/tree/master/device-bootloaders/src/ServiceProcessorBL2).

Other Links:
* [DevCon23 - Refactoring FreeRTOS for the Next 20 Years](https://www.youtube.com/watch?v=1qrGycw5zEk) - 2023 talk on future of FreeRTOS from Richard Barry AWS

# 9front

* [9front](https://9front.org/) - Modern fork of [Plan9](http://9p.io/plan9/)
* [9front git](https://git.9front.org/plan9front/9front/HEAD/info.html) - [9front github mirror](https://github.com/9front/9front)
* Sponsor: [Plan 9 Foundation](https://p9f.org/)

> 9front is a fork of Plan 9. It was started to remedy a perceived lack of devoted development resources inside Bell Labs, and has accumulated various fixes and improvements.

Notably, there have been efforts to bring 9front to RISC-V 64-bit - see links below.  As of this writing (December 2025), while there is a RISC-V compiler and toolchain available, RISC-V support is not yet integrated into an upstream 9front release.

Talks and slides/papers:

* [Geoff Collyer: Plan 9 on 64-bit RISC-V](https://www.youtube.com/watch?v=EOg6UzSss2A) - Recorded talk and slides from 9th [IWP9](https://iwp9.org/) (2023)
* [Plan 9 on 64-bit RISC-V Whitepaper](https://9e.iwp9.org/9iwp9proceedings.pdf) - page 53 onwards (from 9th IWP9 in 2023)
* [A Plan 9 C Compiler for RV32GC and RV64GC](https://www.youtube.com/watch?v=LHJqdXGb0uc) - Video by Richard Miller (from October 2020)
* [A Plan 9 C Compiler for RISC-V RV32GC and RV64GC](http://9p.io/sources/contrib/geoff/riscv/c-riscv64.pdf) - Slides by Richard Miller (from October 2020)

RISC-V port updates:
* [Update on RISC-V port](https://9fans.topicbox.com/groups/9fans/Tbe8c3c69c87794db-M2f7fe588c31e9fc9907b6f17) - Update from November 2020
* [risc-v port progress](https://9fans.topicbox.com/groups/9fans/T2fa5d9bbce09411d-Me21be72ee144f4fc79fc483c/risc-v-port-progress-at-iwp9) - Update from May 2025

Compiler Sources:
* [Geoff Collyer riscv source](http://9p.io/sources/contrib/geoff/riscv/)
* [9front-riscv-overlay source](https://github.com/Nailim/9front-riscv-overlay/tree/master) - A port of RISCV compiler to 9front.


Other Links:
* [9front is a weird Unix-based operating system with an even stranger history](https://www.xda-developers.com/9front-weird-unix-based-operating-system-stranger-history/)
* [NIX OS: Todos](https://9fans.topicbox.com/groups/9fans/T7e645b96f1f70c95-M08b40f86dec00baef6650b24)
* [NIX on 9front](https://github.com/rminnich/9front/tree/ron_nix)
* [Embedded Programming on Plan9](https://tilde.club/~kitzman/posts/2024-01-08_embedded_on_p9/)
* [9FRONT FREQUENTLY QUESTIONED ANSWERS](https://fqa.9front.org/fqa.html)
