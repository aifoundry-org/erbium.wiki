This page attempts to capture thoughts around various frameworks and applicability (or not) to Erbium in a low-memory/low-core embedded environment.

For a discussion of RTOS (such as Zephyr, Apache NuttX, FreeRTOS) suitable for Erbium, please see [Embedded RTOS](https://github.com/aifoundry-org/erbium/wiki/Embedded-RTOS).

Other readings:
* [EdgeAI Foundation](https://www.edgeaifoundation.org/) (formerly known as tinyML Foundation)
* [AI at the edge](https://github.com/crespum/edge-ai) - a curated list of hardware, software, frameworks and other resources for Artificial Intelligence at the edge.

# Framework stack layer comparison

Stack Layer | emlearn | LiteRT for Microcontrollers | ExecuTorch
-- | -- | -- | --
HTTP API Server | - | - | -
High-Level LLM Interface | - | - | -
Batching & Scheduling | - | - | - 
Model Definitions | - | (from Tensorflow) | (from Torch)
Python Tensor API | YES (to C99) | (from Tensorflow) | (from Torch)
Execution Engine | C99 | C++17 | C++
Compute Kernels | Portable C99 | C++17 | C++
Hardware Targets | Microcontrollers, embedded | ESP32, Coral NPU, etc. | Microcontrollers, ARM Ethos-U

# emlearn

* [emlearn](https://emlearn.readthedocs.io/en/latest/)
* [emlearn Source](https://github.com/emlearn/emlearn)
* [emlearn-micropython](https://emlearn-micropython.readthedocs.io/en/latest/user_guide.html) - fork with [micropython](https://github.com/micropython/micropython)
* [emlearn-micropython source](https://github.com/emlearn/emlearn-micropython)
* Sponsor: Individuals

At the extreme low-end, there's an [emlearn](https://github.com/emlearn/emlearn) framework that allows you to "train in Python - inference in Pure C". They have an interesting [integration with Zephyr RTOS](https://emlearn.readthedocs.io/en/latest/getting_started_zephyr.html) and [integration with micropython](https://emlearn-micropython.readthedocs.io/en/latest/user_guide.html). At FOSDEM 2025, we had a [great talk](https://archive.fosdem.org/2025/schedule/event/fosdem-2025-4524-milliwatt-sized-machine-learning-on-microcontrollers-with-emlearn/) about it from the lead author - Jon Nordby.

From FOSDEM 2025 talk, emlearn supports:
* Decision Trees (DT)
* Random Forest (RF)
* K Nearest Neighbors (KNN)
* Gaussian Mixture Models (GMM)
* Multi-Layer-Perceptron (MLP)
* Convolutional Neural Network (CNN)

emlearn-micropython support targets:
* Implements a subset of Python 3.x
* For devices with 16 kB+ RAM
* Supports 8+ microcontroller families

## Example run with Zephyr on arty_a7

* [Getting started on Zephyr RTOS](https://emlearn.readthedocs.io/en/latest/getting_started_zephyr.html#getting-started-on-zephyr-rtos)

Running on a `litex_vexriscv` / Arty a7-100t:

```
$ litex_term /dev/ttyUSB1 --speed 115200 --kernel build/zephyr/zephyr.bin
...
*** Booting Zephyr OS build v4.3.0-rc2-127-gf2428c68ff2f ***
xor(0,0) = 0
xor(255,0) = 1
xor(0,255) = 1
xor(255,255) = 0
```

## Framework capabilities and limitations
* CNN support is implemented through [TinyMaix](https://github.com/emlearn/emlearn-micropython/blob/10785728df7cb821514c0499b5185b0c8c813be3/README.md?plain=1#L29) library and very limited.
* Also it appears that even existing implementations of CNN are experiencing some level of degradation on [Cifar-10](https://github.com/emlearn/emlearn/blob/1487cf4593a9ec6a3ba5ed90baff78cbbfd3c724/emlearn/eml_net.h#L156) dataset. Which begs the question about a bit more advanced tasks.
* No support for quantization [ISSUE](https://github.com/emlearn/emlearn/issues/77) for neural nets, which is technically essential.
* Basic areas of application 
    * Classic ML approaches for regression/classification
    * Tiny MLP inference
    * Limited CV-related classification
    * Signal processing


# LiteRT for Microcontrollers

* [LiteRT for Microcontrollers overview](https://ai.google.dev/edge/litert/microcontrollers/overview)
* [LiteRT for Micro source](https://github.com/tensorflow/tflite-micro)
* Sponsor: Google
* Formerly known as Tensorflow Lite - Micro (tflite-micro, tfmicro, etc.)

Tensorflow / LiteRT framing:
* Tensorflow - runs on GPUs/devices - full featured
* LiteRT (Tensorflow Lite) - runs on Android / iOS / etc - capable of running a base OS but constrained memory, CPU, GPU, etc.
* LiteRT for Microcontrollers (Tensorflow Micro) - runs on embedded devices / RTOS (eg, Zephyr)
* [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) - C++ library to efficiently run language models across edge platforms.

From [LiteRT Overview](https://ai.google.dev/edge/litert):

> LiteRT (short for Lite Runtime), formerly known as TensorFlow Lite, is Google's high-performance runtime for on-device AI. You can find ready-to-run LiteRT models for a wide range of ML/AI tasks, or convert and run TensorFlow, PyTorch, and JAX models to the TFLite format using the AI Edge conversion and optimization tools.

LiteRT for Microcontrollers produces a native C++ binary that can be loaded on a microcontroller.  The model is translated via Tensorflow.  Examples below of running this model via Zephyr RTOS.

As of this writing (Nov 2025), LiteRT-LM supports mobile devices and Linux systems (similarly to base LiteRT); but, it does not support microcontroller-class devices (eg, Zephyr).

Example:
* https://www.xda-developers.com/tinyml-impressive-software-esp32/
* https://developers.google.com/coral/guides/software/run-mobilenet
* [TensorFlow Lite for Microcontrollers Experiments](https://experiments.withgoogle.com/collection/tfliteformicrocontrollers)
* [LiteRT for Micro on Zephyr - Magic Wand example](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/modules/tflite-micro/magic_wand)
* [LiteRT for Micro on Zephyr - Samples](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/modules/tflite-micro)

## Example run with Zephyr on arty_a7

* [LiteRT for Micro on Zephyr](https://docs.zephyrproject.org/latest/samples/modules/tflite-micro/hello_world/README.html)

Running on a `litex_vexriscv` / Arty a7-100t:

```
$ litex_term /dev/ttyUSB1 --speed 115200 --kernel build/zephyr/zephyr.bin
...
--============= Liftoff! ===============--
*** Booting Zephyr OS build v4.3.0-rc2-127-gf2428c68ff2f ***
x_value: 0.000000, y_value: 0.000000

x_value: 0.314159, y_value: 0.372770

x_value: 0.628319, y_value: 0.559154

x_value: 0.942478, y_value: 0.847203

x_value: 1.256637, y_value: 0.982756

x_value: 1.570796, y_value: 1.042060

x_value: 1.884956, y_value: 0.957340

x_value: 2.199115, y_value: 0.864148

x_value: 2.513274, y_value: 0.609986

x_value: 2.827433, y_value: 0.313465
```

## Framework capabilities and limitations
* Proper quantization support. Not just values scaling.
* Limited, but decent amount of supported [OPS](https://github.com/tensorflow/tflite-micro/blob/main/tensorflow/lite/micro/micro_mutable_op_resolver.h)
* Scalability. 'LiteRT for Microcontrollers' framework operates with same .tflite format as LiteRT, which is more advanced.
* [Custom operators](https://ai.google.dev/edge/litert/models/ops_custom) support. Very useful feature. 

# ExecuTorch

* [ExecuTorch](https://docs.pytorch.org/executorch/main/index.html)
* [ExecuTorch source](https://github.com/pytorch/executorch)
* Sponsor: PyTorch / Meta

ExecuTorch is PyTorch’s solution for efficient AI inference on edge devices — from mobile phones to embedded systems.

Key Value Propositions
* Portability: Run on diverse platforms, from high-end mobile to constrained microcontrollers
* Performance: Lightweight runtime with full hardware acceleration (CPU, GPU, NPU, DSP)
* Productivity: Use familiar PyTorch tools from authoring to deployment

There is a proposed WIP PR for bringing ExecuTorch into Zephyr:
* https://github.com/zephyrproject-rtos/zephyr/issues/92981
* https://github.com/BujSet/zephyr/tree/executorch-module-integration

(As of Nov 2025, feedback from upstream Zephyr maintainers is steering towards an out-of-tree Zephyr module rather than in-tree; N.B. emlearn Zephyr examples are out-of-tree.)

Other readings:
* [Redefining the Edge AI Developer Experience on Arm with New ExecuTorch 1.0 GA Release](https://newsroom.arm.com/news/executorch-1-0-ga-release-edge-ai)
* [Accelerating on-device ML on Meta’s family of apps with ExecuTorch](https://engineering.fb.com/2025/07/28/android/executorch-on-device-ml-meta-family-of-apps/)

## Framework capabilities and limitations
* Proper quantization support with 4/8 bits support for weights and activations quantization
* Multiple backends with [XNNPACK](https://docs.pytorch.org/executorch/main/backends/xnnpack/xnnpack-overview.html) being one of them that support RISC-V architecture. Therefore main limitation - XNNPACK implementation.
* Supported [ops](https://github.com/google/XNNPACK/blob/3c0e6a34cca9077f84cd5324fd5f6e721ccf32c4/README.md?plain=1#L18) are from XNNPACK that covers basic needs for CV and signal processing.
* Supported by huggingface using [optimum-executorch](https://github.com/huggingface/optimum-executorch).
* 50KB Base Footprint.
* Selective build for specific kernels/ops.
* Does not have native integration with ZephyrOS.
* Scalable from simple MLP's up to LLM's.

# Apache TVM

* [TVM](https://tvm.apache.org/)
* [TVM source](https://github.com/apache/tvm/)
* Sponsor: The ASF

microTVM is deprecated/removed as of TVM 0.19 (as of Nov 2025, 0.22.x is current release) - see discussion:
* https://discuss.tvm.apache.org/t/phasing-out-legacy-components/17703/29

Of note:
> As a consolation that VTA & micro is gone, the mentioned tutorial’s last part/goal can include a small showcase how to construct a small custom [“vector instruction/block”](https://github.com/cbalint13/OLIMP/blob/main/docs/imgs/OLIMP-VEC-1x8U8-2x8I8-2S32.png) (i.e. a instantaneous HW dot-product) as a hypotetic ISA extension (i.e. it can be a futuristic RISC-V extension/block) and how to [declare the TIR search template](https://github.com/apache/tvm/blob/567eeed38bdbcefb68e36328af6ab1501a81d51e/python/tvm/tir/tensor_intrin/x86.py#L27-L41) for it with it’s [real](https://github.com/apache/tvm/blob/567eeed38bdbcefb68e36328af6ab1501a81d51e/python/tvm/tir/tensor_intrin/x86.py#L44-L67) or a virtual (in our case, to run on a local PC for simulation, a C equivalent or a verilated call/implementation function for it).

_Open question: could we follow the breadcrumb above to support ET ISA extensions?_

Links:
* https://tvm.apache.org/docs/how_to/tutorials/cross_compilation_and_rpc.html - example is assuming target can run Linux and have gRPC support; what about embedded with Zephyr?

# IREE

* [IREE](https://iree.dev/)
* [IREE source](https://github.com/iree-org/iree)
* Sponsor: Individuals (sandbox-stage project of [LF AI & Data Foundation](https://lfaidata.foundation/))

IREE consist of a MLIR-based compiler and a runtime. 
Follows usual mlir-based frameworks pattern -- model parsed and lowered down to Intermediate Representation -> target platform compiler generates device code -> device code executed by the runtime.

From docs:

> IREE adopts a holistic approach towards ML model compilation: the IR produced contains both the scheduling logic, required to communicate data dependencies to low-level parallel pipelined hardware/API like [Vulkan](https://www.khronos.org/vulkan/), and the execution logic, encoding dense computation on the hardware in the form of hardware/API-specific binaries like [SPIR-V](https://www.khronos.org/spir/).



Because IREE is mlir-based and [TOSA](https://mlir.llvm.org/docs/Dialects/TOSA/)-compliant it seems that it supports
* For Pytorch - similar set of operations as executorch, that is derived from [Core Aten IR](https://docs.pytorch.org/docs/stable/torch.compiler_ir.html)
* For Tensorflow - based on [TOSA-lowerings](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/compiler/mlir/tosa/g3doc/legalization.md) provided by tensorflow itself.
* For ONNX - uses [torch-MLIR](https://iree.dev/guides/ml-frameworks/onnx/) for operations lowering, so set of supported operations is similar to pytorch's one.


Some interesting links:
* [FOSDEM 2025 slides](https://archive.fosdem.org/2025/events/attachments/fosdem-2025-6643-an-introduction-to-torch-mlir/slides/237934/An_Introd_nnOMKYo.pdf)

## Framework capabilities and limitations
* Support import from JAX, ONNX, Pytorch, TensorFlow and TensorFlowLite(LiteRT)
* Arch support: ARM, x86, RISC-V
* As far as my understanding goes as long as frontend framework supports quantized model, it should be possible to lower it. Based on that [discussion](https://github.com/iree-org/iree/discussions/12005)
* Not directly supported by Zephyr, but some developers reported that managed to run IREE on zephyr [SLIDES](https://static.sched.com/hosted_files/ossna2025/5d/Petr%20Kourzanov%20-%20IREE%20Zephyr%20AI%20Subsystem.pdf) [VIDEO](https://www.youtube.com/watch?v=5_niAKHw3W0)

# Kenning

* [Kenning](https://antmicro.github.io/kenning/)
* [kenning source](https://github.com/antmicro/kenning)
* Sponsor: Antmicro

Kenning can support running embedded models on Zephyr via LiteRT and microTVM (since deprecated as of TVM 0.19.0 - see TVM section).

From Kenning README:
> Kenning addresses this issue by providing a unified API that focuses on deployment tasks rather than their implementation - the developer decides which implementation should be used for each task, and with Kenning, it is possible to do in a seamless way. This way, switching to another target platform results, in most cases, in a very small change in the code, instead of reimplementing larger parts of a project. This is how Kenning can get the most out of the existing Deep Neural Network training and compilation frameworks.

* https://antmicro.github.io/kenning/gallery/kenning-zephyr-runtime.html
* [Real-time profiling and tracing in Zephyr RTOS with Zephelin AI Profiling Library](https://antmicro.com/blog/2025/10/profiling-and-tracing-in-zephyr-with-zephelin/)
* [Extending AutoML features in Kenning and Zephyr for platforms with custom AI accelerators](https://antmicro.com/blog/2025/07/improved-kenning-automl-for-ai-accelerated-platforms/)
* [Generating AutoML-based models for embedded in Kenning](https://antmicro.com/blog/2025/03/automl-models-for-embedded-in-kenning/)

# MicroBlocks

* [MicroBlocks](https://microblocks.fun/)
* [MicroBlocks source](https://bitbucket.org/john_maloney/smallvm/src/dev/)
* Sponsor: Individuals under Software Freedom Conservancy non-profit

MicroBlocks is a blocks programming language for physical computing inspired by Scratch.

> [MicroBlocks](http://microblocks.fun/) is a free, live, blocks programming system for educators and makers that aims to be "the Scratch of physical computing." It runs on the micro:bit, Raspberry Pi Pico (RP2040), Calliope mini, Adafruit CircuitPlayground Express and Bluefruit, ESP8266, ESP32, many other microcontrollers.
> The MicroBlock firmware (or virtual machine) runs on 32-bit embedded processors with as little as 16k of RAM. It is intended to be simple, easily ported and extended, and offer decent performance. It includes a low-latency task scheduler that works at timescales down to ~50 microseconds and a garbage collected memory that allows working with dynamic lists and strings – within the limits of the available RAM, of course!

The MicroBlocks runtime is dependent upon Arduino primitives:

> The MicroBlocks firmware, or virtual machine, is written in C and C++. It is built on the Arduino platform and uses additional Arduino libraries for features such as graphics and WiFi on boards that support those features.

There are efforts on supporting the Arduino framework on top of Zephyr:

* https://github.com/arduino/ArduinoCore-zephyr
* https://github.com/zephyrproject-rtos/arduino-core-zephyr
* [Zephyr + Arduino: a Google Summer of Code story](https://blog.golioth.io/zephyr-arduino-a-google-summer-of-code-story/)