<h1><span>Distributed Computing</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>Multi-GPU Artificial Intelligence, Tesla V100 Accelerators, Distributed Inference, PCIe Topology, District Computing, the Pulse, and Fault-Tolerant Execution</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Hardware"><span>Hardware</span></a><span> | </span><a href="Artificial-Intelligence"><span>Artificial Intelligence</span></a><span> | </span><a href="Banana-Brain"><span>Banana Brain</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><strong><span>Distributed computing</span></strong><span> is one of the principal research and engineering objectives of the Monkey-Head-Project.</span></p><p><span>Huey is intended to operate as a locally controlled artificial intelligence system capable of combining multiple computational resources into a coherent environment.</span></p><p><span>The project's proposed accelerator configuration consists of four NVIDIA Tesla V100 PCIe 32GB GPUs.</span></p><p><span>Together, these devices would provide approximately </span><strong><span>128GB of aggregate accelerator memory</span></strong><span>, creating opportunities to investigate larger locally hosted language models and independent parallel workloads.</span></p><p><span>However, four GPUs do not automatically behave as one GPU with four times the memory.</span></p><p><span>Their ability to cooperate depends on the selected software runtime, memory-placement strategy, communication topology, available PCIe bandwidth, and model architecture.</span></p><p><span>The Monkey-Head-Project therefore treats distributed inference as an engineering problem that must be experimentally validated.</span></p><h3><span>Primary Objectives</span></h3><p><span>The proposed distributed architecture aims to support:</span></p><ul><li><p><span>Larger locally hosted language models.</span></p></li><li><p><span>Workloads divided between multiple GPUs.</span></p></li><li><p><span>Independent GPU-resident AI services.</span></p></li><li><p><span>Predictable accelerator resource allocation.</span></p></li><li><p><span>Multiple specialized computational tasks.</span></p></li><li><p><span>Four internal computational Districts.</span></p></li><li><p><span>Shared collective inference when appropriate.</span></p></li><li><p><span>Controlled transitions between operating modes.</span></p></li><li><p><span>Long-term service resilience.</span></p></li><li><p><span>Expandable computing infrastructure.</span></p></li></ul><p><span>A second, more ambitious objective is to integrate distributed computation with the proposed Pebble/District collective.</span></p><p><span>That system may eventually alternate between combined cognition and independent District activity.</span></p><h3><span>Current Status</span></h3><p><span>The repository records successful operation of one Tesla V100 32GB on the primary Debian development workstation.</span></p><p><span>The proposed four-V100 configuration remains a hardware and software development target.</span></p><p><span>The complete multi-GPU topology, unified model runtime, and Pulse mechanism have not been established as operational.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>This Wiki documents the planned four-GPU architecture and its engineering requirements. It does not claim that four V100s are installed, that their VRAM is transparently pooled, or that </span><code><span>gpt-oss-120b</span></code><span> has successfully run across them.</span></p></blockquote><div><hr></div><h2><span>2. What Distributed Computing Means</span></h2><p><span>Distributed computing uses multiple computational resources to perform work that might otherwise be assigned to one device.</span></p><p><span>Within HueyOS, this can take several different forms.</span></p><h3><span>Independent Workloads</span></h3><p><span>Different GPUs execute unrelated tasks simultaneously.</span></p><p><span>For example, one GPU could serve a language model while another performs image generation.</span></p><h3><span>Model Partitioning</span></h3><p><span>A single model is divided across multiple GPUs because it cannot fit within the memory of one accelerator.</span></p><h3><span>Parallel Model Execution</span></h3><p><span>Multiple GPUs cooperate to process different portions of a model's computation.</span></p><h3><span>Replicated Execution</span></h3><p><span>Multiple devices maintain separate model copies for capacity, concurrency, or redundancy.</span></p><h3><span>Distributed Services</span></h3><p><span>Independent machines communicate over a network to provide computation, storage, or related functionality.</span></p><h3><span>Important Distinction</span></h3><p><span>The first four-V100 objective is a </span><strong><span>multi-GPU system within one primary Huey node</span></strong><span>.</span></p><p><span>It is not automatically a cluster of four independent computers.</span></p><p><span>A single host can contain several accelerator devices while sharing one CPU, operating system, motherboard, storage subsystem, and power architecture.</span></p><div><hr></div><h2><span>3. One Huey Node Versus Multiple Huey Machines</span></h2><p><span>The project's V221 architecture is node-first.</span></p><h3><span>One Huey Node</span></h3><p><span>A valid Huey node is intended to combine:</span></p><ul><li><p><span>Local cognition</span></p></li><li><p><span>Computing resources</span></p></li><li><p><span>Memory</span></p></li><li><p><span>Operator interfaces</span></p></li><li><p><span>Physical embodiment</span></p></li><li><p><span>Internal governance foundations</span></p></li><li><p><span>Hardware safety</span></p></li></ul><p><span>The node should remain useful without requiring a network of other Huey robots.</span></p><h3><span>Internal Collective</span></h3><p><span>One physical Huey node may contain four logical Districts and many Pebble identities.</span></p><p><span>Those Districts are internal organizational structures, not four independent Huey machines.</span></p><h3><span>Multiple Huey Nodes</span></h3><p><span>Future research may explore coordination between separate embodied Huey systems.</span></p><p><span>Such expansion could introduce network-distributed computation and shared infrastructure.</span></p><p><span>However, it is not required to establish the first functioning node.</span></p><h3><span>Huey Farm</span></h3><p><span>The </span><strong><span>Huey Farm</span></strong><span> represents expandable computing, model-hosting, and storage resources.</span></p><p><span>Depending on the final architecture, these resources may be local to the node or provided by separately managed infrastructure.</span></p><p><span>The Farm should not be assumed to be a mandatory external network cluster.</span></p><p><a href="System-Architecture"><span>Explore System Architecture</span></a></p><div><hr></div><h2><span>4. Current Development Workstation</span></h2><p><span>The primary development computer provides the existing foundation for the proposed multi-GPU system.</span></p><h3><span>Verified Single-GPU Baseline</span></h3>
Component | Configuration
-- | --
Host | i9
Processor | Intel Core i9-12900K
Motherboard | ASUS TUF Gaming Z790-PLUS WIFI
Operating system | Debian Forky
AI accelerator | NVIDIA Tesla V100 PCIe 32GB
GPU architecture | NVIDIA Volta
Compute capability | 7.0
Display GPU | AMD Radeon RX 570 8GB
NVIDIA driver | 580.196.07
CUDA driver compatibility | 13.0 reported by nvidia-smi
Python baseline | Python 3.13

<p><span>Some Wiki links will become active as their respective pages are created.</span></p><div><hr></div><h2><span>56. Conclusion</span></h2><p><span>Distributed computing represents one of the most important technical challenges in the Monkey-Head-Project.</span></p><p><span>The objective is to combine multiple accelerator devices into a system capable of supporting substantial local AI computation while preserving the flexibility to operate independent workloads.</span></p><p><span>The planned four-Tesla-V100 configuration offers approximately 128GB of aggregate accelerator memory.</span></p><p><span>However, aggregate memory capacity alone does not establish useful distributed inference.</span></p><p><span>The system must account for PCIe lanes, interconnect bandwidth, runtime compatibility, model formats, KV-cache requirements, host resources, power delivery, cooling, and fault tolerance.</span></p><p><span>The existing single-V100 workstation provides a valuable experimental foundation.</span></p><p><span>Banana Brain contributes job scheduling and resource-management software.</span></p><p><span>The proposed Districts provide a future organizational model.</span></p><p><span>The Walnut supplies the replaceable language-model layer.</span></p><p><span>The experimental Pulse investigates alternating between unified and independent computation.</span></p><p><span>Each of these components must be validated independently before the complete architecture can be considered operational.</span></p><p><span>The project's success should be measured by actual useful work, reliable local operation, recoverability, and the ability to evolve its hardware and software without losing system-level continuity.</span></p><p><strong><span>The goal is not merely to connect four GPUs to one motherboard.</span></strong></p><p><strong><span>It is to create a distributed computing environment in which those GPUs can cooperate when cooperation is useful, operate independently when independence is better, and contribute to a reliable, locally controlled Huey system.</span></strong></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Distributed computing documentation review: November 13, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="Memory-Architecture"><span>Memory Architecture</span></a><span> | </span><a href="Development-Roadmap"><span>Next: Development Roadmap</span></a></p># Distributed Computing

**Monkey-Head-Project / HueyOS**

*Multi-GPU Artificial Intelligence, Tesla V100 Accelerators, Distributed Inference, PCIe Topology, District Computing, the Pulse, and Fault-Tolerant Execution*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain)

---

## 1. Introduction

**Distributed computing** is one of the principal research and engineering objectives of the Monkey-Head-Project.

Huey is intended to operate as a locally controlled artificial intelligence system capable of combining multiple computational resources into a coherent environment.

The project's proposed accelerator configuration consists of four NVIDIA Tesla V100 PCIe 32GB GPUs.

Together, these devices would provide approximately **128GB of aggregate accelerator memory**, creating opportunities to investigate larger locally hosted language models and independent parallel workloads.

However, four GPUs do not automatically behave as one GPU with four times the memory.

Their ability to cooperate depends on the selected software runtime, memory-placement strategy, communication topology, available PCIe bandwidth, and model architecture.

The Monkey-Head-Project therefore treats distributed inference as an engineering problem that must be experimentally validated.

### Primary Objectives

The proposed distributed architecture aims to support:

- Larger locally hosted language models.
- Workloads divided between multiple GPUs.
- Independent GPU-resident AI services.
- Predictable accelerator resource allocation.
- Multiple specialized computational tasks.
- Four internal computational Districts.
- Shared collective inference when appropriate.
- Controlled transitions between operating modes.
- Long-term service resilience.
- Expandable computing infrastructure.

A second, more ambitious objective is to integrate distributed computation with the proposed Pebble/District collective.

That system may eventually alternate between combined cognition and independent District activity.

### Current Status

The repository records successful operation of one Tesla V100 32GB on the primary Debian development workstation.

The proposed four-V100 configuration remains a hardware and software development target.

The complete multi-GPU topology, unified model runtime, and Pulse mechanism have not been established as operational.

> [!IMPORTANT]
> This Wiki documents the planned four-GPU architecture and its engineering requirements. It does not claim that four V100s are installed, that their VRAM is transparently pooled, or that `gpt-oss-120b` has successfully run across them.

---

## 2. What Distributed Computing Means

Distributed computing uses multiple computational resources to perform work that might otherwise be assigned to one device.

Within HueyOS, this can take several different forms.

### Independent Workloads

Different GPUs execute unrelated tasks simultaneously.

For example, one GPU could serve a language model while another performs image generation.

### Model Partitioning

A single model is divided across multiple GPUs because it cannot fit within the memory of one accelerator.

### Parallel Model Execution

Multiple GPUs cooperate to process different portions of a model's computation.

### Replicated Execution

Multiple devices maintain separate model copies for capacity, concurrency, or redundancy.

### Distributed Services

Independent machines communicate over a network to provide computation, storage, or related functionality.

### Important Distinction

The first four-V100 objective is a **multi-GPU system within one primary Huey node**.

It is not automatically a cluster of four independent computers.

A single host can contain several accelerator devices while sharing one CPU, operating system, motherboard, storage subsystem, and power architecture.

---

## 3. One Huey Node Versus Multiple Huey Machines

The project's V221 architecture is node-first.

### One Huey Node

A valid Huey node is intended to combine:

- Local cognition
- Computing resources
- Memory
- Operator interfaces
- Physical embodiment
- Internal governance foundations
- Hardware safety

The node should remain useful without requiring a network of other Huey robots.

### Internal Collective

One physical Huey node may contain four logical Districts and many Pebble identities.

Those Districts are internal organizational structures, not four independent Huey machines.

### Multiple Huey Nodes

Future research may explore coordination between separate embodied Huey systems.

Such expansion could introduce network-distributed computation and shared infrastructure.

However, it is not required to establish the first functioning node.

### Huey Farm

The **Huey Farm** represents expandable computing, model-hosting, and storage resources.

Depending on the final architecture, these resources may be local to the node or provided by separately managed infrastructure.

The Farm should not be assumed to be a mandatory external network cluster.

[[Explore System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture)

---

## 4. Current Development Workstation

The primary development computer provides the existing foundation for the proposed multi-GPU system.

### Verified Single-GPU Baseline

| Component | Configuration |
|---|---|
| Host | `i9` |
| Processor | Intel Core i9-12900K |
| Motherboard | ASUS TUF Gaming Z790-PLUS WIFI |
| Operating system | Debian Forky |
| AI accelerator | NVIDIA Tesla V100 PCIe 32GB |
| GPU architecture | NVIDIA Volta |
| Compute capability | 7.0 |
| Display GPU | AMD Radeon RX 570 8GB |
| NVIDIA driver | 580.196.07 |
| CUDA driver compatibility | 13.0 reported by `nvidia-smi` |
| Python baseline | Python 3.13 |

### Verified Evidence

The repository's hardware document records checks performed on November 11, 2026.

These included:

- `nvidia-smi`
- NVIDIA kernel-module version verification
- DKMS status
- Kernel compatibility observations
- GPU device identification

This establishes a useful single-card operating baseline.

It does not establish multi-GPU performance.

### Current Accelerator Inventory

The repository reports one physically installed V100 and a target of three additional cards.

The actual procurement count should be reconfirmed before publishing a new hardware acceptance report.

### Separate Display GPU

The AMD RX 570 serves as the ordinary desktop graphics accelerator.

The Tesla V100 is used primarily for AI computation.

The development workstation has also demonstrated optional NVIDIA Vulkan use through a separate launch configuration.

That does not change the primary distributed-AI objective.

[[Explore Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware)

---

## 5. NVIDIA Tesla V100 PCIe 32GB

The intended accelerator is the **NVIDIA Tesla V100 PCIe 32GB**.

It is a data-centre compute accelerator based on the Volta architecture.

### Reference Specifications

| Property | Tesla V100 PCIe 32GB |
|---|---|
| GPU | GV100 |
| Architecture | Volta |
| Compute capability | 7.0 |
| HBM2 capacity | 32GB |
| Memory bandwidth | Up to 900GB/s |
| CUDA cores | 5,120 |
| Tensor cores | 640 |
| PCIe interface | PCIe 3.0 x16 |
| Reference board power | 250W |
| Cooling | Passive heatsink |
| ECC | Supported |

These are reference specifications for the PCIe variant.

The exact physical board SKU and firmware should be recorded for every acquired card.

### Important Form-Factor Distinction

The V100 exists in different hardware variants.

PCIe V100 cards must not be confused with SXM2 modules.

Their form factors, power requirements, mounting arrangements, and interconnect characteristics differ.

Huey's proposed extender-based design assumes PCIe cards.

### Power Connector

NVIDIA's PCIe product brief specifies a CPU-style 8-pin auxiliary power connector.

This is important because CPU EPS and GPU PCIe power connectors are not universally interchangeable.

The correct wiring must be verified against the actual card and power supply.

### Primary Technical Reference

[[NVIDIA Tesla V100 PCIe Product Brief](https://images.nvidia.com/content/tesla/pdf/Tesla-V100-PCIe-Product-Brief.pdf)](https://images.nvidia.com/content/tesla/pdf/Tesla-V100-PCIe-Product-Brief.pdf)

---

## 6. Aggregate GPU Memory

The four-V100 configuration is intended to provide a large total amount of GPU memory.

### Proposed Memory Capacity

| Accelerator | Nominal Memory |
|---|---:|
| V100 #1 | 32GB |
| V100 #2 | 32GB |
| V100 #3 | 32GB |
| V100 #4 | 32GB |
| **Aggregate** | **128GB** |

The observed single-card device reports 32,768MiB through NVIDIA's management interface.

For four equivalent devices:

```text id="a0d2rx"
4 × 32,768 MiB
    =
131,072 MiB
    =
128 GiB
```

Hardware marketing and software telemetry may use different unit conventions.

### The Most Important Limitation

**Aggregate VRAM is not equivalent to one automatically shared memory allocation.**

The GPUs remain independent devices.

A program must deliberately allocate or distribute data across them.

### Usable Model Capacity

Even when a model is partitioned correctly, not all memory can be assigned to model weights.

Additional capacity may be required for:

- Runtime contexts
- KV cache
- Activations
- Temporary buffers
- Communication buffers
- CUDA libraries
- Model metadata
- Quantization overhead

The maximum practical model size is therefore lower than the simple aggregate-memory figure.

---

## 7. Proposed Four-GPU Hardware Layout

The V221 plan maps four Tesla V100s to four computational Districts.

### Logical Hardware Assignment

```text id="6b0uec"
                    HUEYOS
                      |
              INTEL i9-12900K
                      |
                 PCIe Fabric
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
    V100 #1        V100 #2        V100 #3
     32GB           32GB           32GB
       |              |              |
  District 1      District 2      District 3
                      |
                   V100 #4
                    32GB
                      |
                  District 4
```

This is a logical layout.

It is not a diagram of the actual motherboard's lane distribution.

### Fifth GPU

The planned system also includes a separate general-purpose GPU.

Its responsibilities may include:

- Desktop rendering
- Display output
- Selected low-latency tasks
- Smaller AI models
- Specialized audio processing

The current RX 570 fulfills the display role.

The V221 planning document also identifies a possible future 16GB general-purpose GPU.

That replacement remains provisional.

### Physical Constraint

Five PCIe devices do not imply five full-bandwidth PCIe x16 connections.

The available motherboard and processor lanes are a major design constraint.

---

## 8. Intel Core i9-12900K PCIe Resources

The Intel Core i9-12900K provides up to **20 processor PCIe lanes**.

The documented processor configurations include:

```text id="9bgdw9"
1 × x16 + x4
```

or:

```text id="g5cywv"
2 × x8 + x4
```

These configurations describe processor PCIe resources.

The motherboard chipset provides additional interfaces, but those devices share chipset connectivity to the CPU.

### Why This Matters

A GPU connected through the CPU's primary PCIe slot has a different path from a GPU connected through chipset lanes.

When multiple devices use the chipset simultaneously, they may compete for shared upstream bandwidth.

### Important Rule

PCIe connectivity must be evaluated as a complete topology.

It is not sufficient to count physical slots or available connectors.

### Technical Reference

[[Intel Core i9-12900K Specifications](https://www.intel.com/content/www/us/en/products/sku/134599/intel-core-i912900k-processor-30m-cache-up-to-5-20-ghz/specifications.html)](https://www.intel.com/content/www/us/en/products/sku/134599/intel-core-i912900k-processor-30m-cache-up-to-5-20-ghz/specifications.html)

---

## 9. ASUS TUF Z790-PLUS WIFI Expansion Slots

ASUS documents the following expansion-slot configuration for the TUF GAMING Z790-PLUS WIFI.

| Slot | Source | Electrical Capability |
|---|---|---|
| PCIe 5.0 x16 | Processor | x16 |
| PCIe 4.0 x16-length | Z790 chipset | x4 maximum |
| PCIe 4.0 x4 | Z790 chipset | x4 |
| PCIe 3.0 x1 | Z790 chipset | x1 |
| PCIe 3.0 x1 | Z790 chipset | x1 |

These are motherboard specifications.

The actual slot sharing, BIOS options, device placement, and negotiated link parameters must be checked on the installed system.

### Critical Consequence

A four-V100 configuration cannot be assumed to provide four independent x16 links.

Some devices may operate at x4 or x1 widths, depending on placement and any additional PCIe hardware.

### Chipset Bottlenecks

Chipset-connected GPUs may share the link between the chipset and processor.

This can constrain communication between GPUs and system memory.

### Acceptance Requirement

Before purchasing or installing the remaining cards, produce a complete lane and connectivity map.

### Technical Reference

[[ASUS TUF GAMING Z790-PLUS WIFI Specifications](https://www.asus.com/ca-en/motherboards-components/motherboards/tuf-gaming/tuf-gaming-z790-plus-wifi/techspec/)](https://www.asus.com/ca-en/motherboards-components/motherboards/tuf-gaming/tuf-gaming-z790-plus-wifi/techspec/)

---

## 10. PCIe Bandwidth

PCIe bandwidth is important for transferring data between accelerators and the host.

The Tesla V100 PCIe supports PCIe 3.0.

### Approximate Theoretical PCIe 3.0 Bandwidth

| Link Width | One-Direction Payload Bandwidth |
|---|---:|
| x1 | 0.985GB/s |
| x4 | 3.94GB/s |
| x8 | 7.88GB/s |
| x16 | 15.75GB/s |

These are approximate theoretical link-level rates, not measured application throughput.

Real transfers are affected by protocol overhead, software, topology, and other activity.

### PCIe Negotiation

A PCIe 3.0 device installed in a PCIe 5.0 slot does not automatically operate at PCIe 5.0 speed.

The actual link negotiates the supported generation and width.

### Why Link Width Matters

Some distributed workloads require communication between GPUs during every model layer or inference step.

Limited interconnect bandwidth can reduce performance substantially.

### Independent Workloads

Independent District workloads may be less sensitive to GPU-to-GPU communication.

They may primarily require data transfer when loading models or exchanging results.

### Distributed Model Workloads

Tensor-parallel models may communicate much more frequently.

They are therefore particularly sensitive to topology and bandwidth.

---

## 11. PCIe Risers and Extenders

The V221 hardware plan includes PCIe extenders to accommodate multiple cards within the developing V4 physical architecture.

### Purpose

Extenders can make it possible to place GPUs away from their motherboard slots.

This may help with:

- Physical space
- Card orientation
- Cooling
- Cable management
- Mechanical mounting

### What Extenders Do Not Do

An ordinary extender does not create additional processor PCIe lanes.

It also does not automatically increase transfer bandwidth.

### Electrical Considerations

The final design must account for:

- PCIe signal integrity
- Supported link generation
- Negotiated lane width
- Connector type
- Mechanical support
- Auxiliary power
- Cable routing
- Device enumeration
- Thermal airflow

### PCIe Switches

A PCIe switch may provide additional downstream ports.

However, switch-connected devices share upstream bandwidth according to the switch configuration.

A switch is not the same as creating additional dedicated CPU lanes.

### BIOS Bifurcation

PCIe bifurcation divides supported lanes into multiple independent links.

It requires compatible motherboard firmware and an appropriate adapter or carrier.

It must not be assumed that every arbitrary lane-splitting arrangement is supported.

### Deployment Requirement

The chosen topology needs to be documented before it is treated as the accepted four-V100 configuration.

---

## 12. Peer-to-Peer GPU Communication

Peer-to-peer communication allows one GPU to transfer data to or access another GPU's memory through a supported device path.

### Why It Matters

Distributed inference may exchange intermediate tensors, activation data, or collective communication buffers.

Direct peer-to-peer access can reduce some host-memory transfers when supported.

### PCIe P2P Is Not Guaranteed

Peer-to-peer support depends on the GPUs, driver, motherboard topology, firmware, and applicable PCIe/IOMMU behavior.

Two GPUs being visible to the operating system does not establish that direct P2P access works between them.

### Topology Inspection

```bash id="h8t4zz"
nvidia-smi topo -m
```

### PCIe P2P Capability

```bash id="u4j8si"
nvidia-smi topo -p2p p
```

### NVLink Capability

```bash id="6v0uvd"
nvidia-smi topo -p2p n
```

These commands should be run after multiple NVIDIA GPUs are installed.

### Independent Verification

A working P2P capability report is useful, but actual transfer performance must still be measured.

### Technical Reference

[[NVIDIA NCCL GPU Troubleshooting](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html)](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html)

---

## 13. PCIe V100 Versus SXM2 V100

NVIDIA produced V100 hardware for different system configurations.

### PCIe Variant

The proposed Huey design uses standard PCIe accelerator cards.

These communicate through the PCIe fabric and any supported direct-access paths.

### SXM2 Variant

SXM2 V100 systems can use a different physical form factor and high-bandwidth NVIDIA NVLink interconnects.

### Importance

Performance results from an SXM2/NVLink server should not automatically be applied to a PCIe V100 configuration.

The effective interconnect may be radically different.

### Benchmark Interpretation

When reviewing an external multi-V100 inference benchmark, record:

- PCIe versus SXM2
- GPU count
- Memory capacity
- NVLink presence
- PCIe generation
- Link width
- CPU platform
- Model format
- Parallelization strategy

### Conclusion

**The GPU model name alone is insufficient to characterize a distributed system.**

The interconnect architecture can be just as important as the GPU's compute capability.

---

## 14. Multi-GPU Inference Approaches

There are several possible ways to use four V100 cards for artificial intelligence.

| Approach | Main Purpose | Typical Communication Requirement |
|---|---|---|
| Independent models | Separate concurrent tasks | Low during inference |
| Layer placement | Fit larger models | Transfers between placed layers |
| Pipeline parallelism | Split model stages | Activation transfers |
| Tensor parallelism | Split computations | Frequent collective communication |
| Model replication | Increase serving capacity | Independent inference plus coordination |
| Hybrid parallelism | Combine strategies | Depends on implementation |

These techniques solve different problems.

No single method is automatically best for the planned hardware.

### Selection Principle

The most suitable strategy should be chosen based on:

- Model architecture
- Runtime support
- Memory capacity
- PCIe topology
- Communication volume
- Latency requirements
- Throughput requirements
- Task independence

---

## 15. Independent GPU Execution

Independent execution assigns separate workloads to different GPUs.

### Example

```text id="vuk8lx"
         FOUR INDEPENDENT GPUS
                   |
      +------------+------------+
      |            |            |
      v            v            v
   V100 #1      V100 #2      V100 #3
   Text LLM     Image AI     Analysis
                                 |
                              V100 #4
                              Local LLM
```

### Advantages

- Relatively simple workload isolation
- Less GPU-to-GPU communication
- Independent task queues
- Different models on different cards
- Potentially simpler fault containment
- Less dependence on high-bandwidth interconnects

### Limitations

Each individual workload remains limited by the GPU memory available to it.

A model requiring more than one V100's usable VRAM cannot necessarily run through independent execution alone.

### District Relationship

This approach closely matches the proposed diversified District phase.

Each District could operate a preferred GPU using its own model or task schedule.

### Current Status

The existing Banana Brain scheduler focuses on one primary V100.

A four-GPU independent scheduler remains an extension of the current architecture.

---

## 16. Layer Placement

Layer placement distributes model layers across separate devices.

### Conceptual Layout

```text id="shj2hk"
             Input Tokens
                  |
                  v
              GPU #1
             Layers 1-N
                  |
                  v
              GPU #2
           Next Layer Set
                  |
                  v
              GPU #3
           Next Layer Set
                  |
                  v
              GPU #4
           Final Layer Set
                  |
                  v
             Output Tokens
```

### Purpose

Layer placement can allow larger models to fit across multiple cards.

### Communication

Intermediate activations must be transferred between devices as execution crosses layer boundaries.

### Potential Benefit

Compared with some forms of tensor parallelism, layer placement may reduce the frequency of certain inter-device communications.

### Limitation

Sequential execution across layers can limit speed.

One device may remain idle while another processes its assigned layers.

Some runtimes mitigate this through additional scheduling or pipeline techniques.

### Acceptance Requirement

The project's actual model and runtime must be tested before layer placement is selected as the preferred architecture.

---

## 17. Pipeline Parallelism

Pipeline parallelism divides the model into stages and attempts to keep multiple devices occupied.

### Concept

```text id="n44y5d"
      GPU #1       GPU #2       GPU #3       GPU #4
      Stage A      Stage B      Stage C      Stage D
         |            |            |            |
         +------------+------------+------------+
                      |
                Microbatches
```

### Potential Advantages

- Larger total model capacity
- Reduced need to place all weights on one GPU
- Improved utilization for suitable batched workloads

### Limitations

Pipeline bubbles can leave some devices idle.

Interactive generation with small batches may not benefit in the same way as throughput-oriented workloads.

### Important Metric

The correct performance measure is not simply the number of occupied GPUs.

It is the useful response throughput and latency of the complete pipeline.

---

## 18. Tensor Parallelism

Tensor parallelism divides model calculations between multiple GPUs.

Instead of giving one GPU complete layers, several GPUs may cooperate on the same layer.

### Concept

```text id="mynhb4"
              Model Layer
                   |
          +--------+--------+
          |        |        |
          v        v        v
       GPU #1   GPU #2   GPU #3
          |        |        |
          +--------+--------+
                   |
             Collective
            Communication
                   |
                GPU #4
```

### Advantages

Tensor parallelism can reduce the memory required on each GPU for certain model parameters.

### Communication Costs

It often requires repeated communication between devices.

This makes interconnect performance especially important.

### Tesla V100 Challenge

A PCIe-limited topology may spend substantial time communicating intermediate results.

The benefit of distributing the model could be offset by communication overhead.

### Acceptance Requirement

Actual tensor-parallel throughput must be measured against simpler layer-placement or independent execution approaches.

---

## 19. Model Replication

Replication loads separate model copies on different GPUs.

### Purpose

This can improve:

- Concurrent request handling
- Service availability
- Workload isolation
- Routing flexibility

### Example

Four V100s could each run a model that fits within 32GB.

A request router could distribute work between the available instances.

### Limitations

Replicating the same model does not allow a larger model to fit.

Each replica still requires its own weights and runtime memory.

### Redundancy Versus Independence

Two replicas may provide useful resilience, but true fault tolerance depends on state management, request routing, and recovery.

The system must distinguish:

- Duplicated model weights
- Replicated services
- Replicated data
- Independent physical failure domains

These are not equivalent.

---

## 20. Quantization

Quantization reduces the storage required for model weights.

This is especially important when available GPU memory is limited.

### Approximate Weight Storage

| Precision | Nominal Bytes per Parameter |
|---|---:|
| FP32 | 4 |
| FP16 | 2 |
| BF16 | 2 |
| INT8 | 1 |
| 4-bit | 0.5 before overhead |

Actual runtime memory depends on the model format and implementation.

### Important Considerations

A quantized model may require:

- Scale parameters
- Lookup tables
- Dequantization buffers
- Additional temporary memory
- Runtime-specific kernels

### Model Quality

Quantization can affect model behavior.

Its suitability must be evaluated against the intended workload.

### Runtime Compatibility

A quantization format is useful only if the selected inference runtime can execute it correctly on the intended GPU.

### Project Implication

The V100's older architecture limits which modern low-precision kernels can be used natively.

The project must not select model formats solely based on published memory size.

---

## 21. gpt-oss-120b — Research Target

The repository identifies **gpt-oss-120b** as an important large-model acceptance target.

Its purpose is to investigate whether the proposed four-V100 configuration can run a powerful local reasoning model.

### Model Characteristics

The open-weight model contains approximately 117 billion total parameters, with a smaller active parameter subset per token due to its mixture-of-experts architecture.

### Published Model Format

The model is distributed in MXFP4 format.

The project's V221 document records a checkpoint size of approximately 60.8GiB.

### Compatibility Problem

The Tesla V100 uses compute capability 7.0.

The documented native MXFP4 execution paths require newer NVIDIA GPU capabilities.

OpenAI's Transformers instructions describe native MXFP4 support on Hopper-class or newer hardware.

The relevant inference software must therefore be examined carefully before attempting to use this checkpoint on Volta.

### Why 128GB Is Not Sufficient Proof

A checkpoint fitting within aggregate memory does not establish:

- Kernel compatibility
- Correct model placement
- Supported quantization
- Runtime stability
- Sufficient KV-cache space
- Acceptable inference speed

### Possible Research Paths

- Supported alternate quantization
- Conversion to a compatible weight representation
- Layer placement
- Different inference backend
- Host RAM offloading
- Smaller fallback model
- Different parallelization strategy

### FP16/BF16 Warning

A 117-billion-parameter model represented at two bytes per parameter requires approximately 234GB decimal for raw weights before runtime overhead.

This exceeds the planned four-card aggregate VRAM.

Consequently, straightforward expansion of the complete model into FP16 or BF16 is not an acceptable assumption for the planned 128GB configuration.

### Model Acceptance

The target should remain experimental until a complete run on the intended hardware has demonstrated useful performance.

### References

- [[OpenAI gpt-oss-120b](https://developers.openai.com/api/docs/models/gpt-oss-120b)](https://developers.openai.com/api/docs/models/gpt-oss-120b)
- [[OpenAI: Running gpt-oss with Transformers](https://developers.openai.com/cookbook/articles/gpt-oss/run-transformers)](https://developers.openai.com/cookbook/articles/gpt-oss/run-transformers)
- [[Transformers MXFP4 Documentation](https://github.com/huggingface/transformers/blob/main/docs/source/en/quantization/mxfp4.md)](https://github.com/huggingface/transformers/blob/main/docs/source/en/quantization/mxfp4.md)

---

## 22. Alternative Model Candidates

A successful distributed architecture should not depend exclusively on one large model.

The project should evaluate several model classes.

### Potential Categories

**Smaller single-GPU models**

Suitable for independent District operation and low-latency tasks.

**Medium-sized models**

Potentially useful for one or two GPUs, depending on quantization and architecture.

**Large sharded models**

Require multiple accelerators or host-memory assistance.

**Specialized models**

Used for embeddings, speech recognition, image generation, or specific operational tasks.

### Evaluation Criteria

- Task accuracy
- Model licensing
- GPU compatibility
- Runtime availability
- Quantization quality
- Memory consumption
- Prompt processing speed
- Output throughput
- Context length
- Tool-calling support
- Recovery behavior

### Fallback Principle

If `gpt-oss-120b` cannot operate effectively on the proposed topology, the project should select a compatible alternative rather than declare the entire distributed architecture unsuccessful.

A successful four-GPU system may still be valuable even without the largest intended model.

---

## 23. Model Runtime Selection

HueyOS uses Ollama as an important local inference integration.

However, the four-V100 architecture must remain open to alternative runtimes.

### Candidate Runtimes

| Runtime | Research Purpose |
|---|---|
| Ollama | Local model hosting and familiar API integration |
| llama.cpp | Quantized inference and configurable hardware placement |
| Hugging Face Transformers | Research flexibility and model adaptation |
| vLLM | High-throughput serving where compatible |
| Custom PyTorch prototype | Targeted distributed experiments |
| Other validated engines | Specialized Volta-compatible execution |

### Important Limitation

A runtime supporting multiple GPUs in general does not prove that every model, quantization format, and GPU generation is supported.

### Version-Specific Compatibility

Inference software changes rapidly.

A framework version that supports an older architecture may differ from newer releases.

The exact runtime and CUDA build must be recorded for every test.

### Selection Principle

Choose the runtime after measuring:

- Whether the model loads
- Whether all intended GPUs participate
- Actual memory placement
- Correctness
- Inference throughput
- Inter-device communication
- Failure recovery

No runtime is yet declared the definitive four-V100 Walnut implementation.

---

## 24. NVIDIA CUDA

CUDA provides the principal compute interface for the Tesla V100.

### Current Baseline

The verified workstation driver is:

```text id="m2j9ib"
580.196.07
```

The `nvidia-smi` output reports CUDA compatibility version 13.0.

This is a driver compatibility indication.

### CUDA Toolkit

The installed standalone CUDA Toolkit may have a different version.

### Python Framework Runtime

PyTorch and other Python packages may contain or depend on separately versioned CUDA runtime libraries.

### Verification

```bash id="yfz06t"
nvidia-smi

nvcc --version
```

The second command is available only when the CUDA compiler is installed and on the active PATH.

### Python Verification

In a correctly configured PyTorch environment:

```python id="qt9q06"
import torch

print("PyTorch:", torch.__version__)
print("CUDA runtime:", torch.version.cuda)
print("CUDA available:", torch.cuda.is_available())

if torch.cuda.is_available():
    for index in range(torch.cuda.device_count()):
        print(index, torch.cuda.get_device_name(index))
        print(torch.cuda.get_device_capability(index))
```

### Important Distinction

Seeing four devices in `torch.cuda.device_count()` would confirm device visibility.

It would not establish successful model sharding or peer-to-peer communication.

---

## 25. NVIDIA NCCL

**NCCL**, the NVIDIA Collective Communications Library, provides GPU communication primitives used by many distributed frameworks.

### Relevant Operations

Examples include:

- All-reduce
- All-gather
- Reduce-scatter
- Broadcast
- Point-to-point communication

### Why This Matters

Tensor-parallel and other distributed workloads may rely on collective operations to exchange results.

The time spent in communication can materially affect inference performance.

### Topology

NCCL may use different communication paths depending on available hardware.

Peer-to-peer PCIe access must be checked rather than assumed.

### Diagnostic Configuration

A compatible NCCL-based test can be launched with:

```bash id="gp37k2"
NCCL_DEBUG=INFO \
NCCL_DEBUG_SUBSYS=INIT,GRAPH \
    YOUR_NCCL_TEST_COMMAND
```

Replace the placeholder with an installed, approved test command.

### Benchmark Utilities

The NVIDIA `nccl-tests` project provides communication benchmarks.

Relevant examples include:

- `all_reduce_perf`
- `all_gather_perf`
- `reduce_scatter_perf`

The tools must be compiled or installed for the local environment before they can be run.

### Reference

[[NVIDIA NCCL Tests](https://github.com/NVIDIA/nccl-tests)](https://github.com/NVIDIA/nccl-tests)

---

## 26. Host-to-GPU Transfers

Multi-GPU inference may involve transferring model weights or activations through system RAM.

### Potential Sources

- Local SSD
- Bulk hard drives
- Host RAM
- Another GPU
- Network storage

### Loading Large Models

Model initialization may be limited by disk throughput, filesystem performance, RAM availability, or PCIe bandwidth.

### Offloading

Some inference runtimes can place part of a model in system RAM.

This may make a larger model loadable but can significantly reduce performance.

### Current Hardware Consideration

The primary workstation's system RAM must be evaluated separately from its V100 VRAM.

Large model loading and conversion may require substantial host memory even when the final inference model fits on the GPUs.

### Requirement

The project should record peak system RAM use during model loading and inference, not only VRAM consumption.

---

## 27. The KV Cache

Transformer inference uses a key-value cache to preserve intermediate attention information for processed tokens.

### Why It Matters

The KV cache can consume substantial memory.

Its size depends on:

- Model architecture
- Context length
- Number of active sequences
- Cache precision
- Batch size
- Runtime implementation

### Long Context

A model supporting a large theoretical context window does not guarantee that the planned hardware can use that entire window efficiently.

### Distributed Placement

Some runtimes can distribute or partition cache resources between devices.

Others use different allocation strategies.

### Acceptance Testing

Every benchmark should record the actual configured context length.

Model weight size alone is insufficient for determining whether inference will fit.

---

## 28. Banana Brain Integration

**Banana Brain** is HueyOS's GPU workload scheduler.

Its current implementation is focused on one primary V100.

### Existing Components

- Job model
- Persistent job store
- Priority manager
- GPU monitor
- VRAM manager
- Ollama adapter
- ComfyUI adapter
- Audio adapter
- PyGPT adapter
- Watchdog
- GPU operating modes
- Control API

### Current Scheduling Model

The main scheduler is designed to run one managed GPU job at a time.

This reduces unwanted memory contention during single-card operation.

### Future Requirement

A four-GPU scheduler needs a broader resource model.

Instead of simply asking whether the primary GPU has enough memory, it may need to answer:

- Which GPUs are available?
- Which model is already loaded?
- Which devices support the job?
- How much memory is required on each GPU?
- Does the job require all four cards?
- Can the requested topology support the model?
- Are any devices reserved for District operation?
- What happens if one device becomes unavailable?

### Important Status

The existing Banana Brain source modules provide foundations for this work.

They do not yet implement a fully validated four-GPU allocation service.

[[Explore Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain)

---

## 29. Multi-GPU Resource Reservations

The current VRAM manager tracks reservations against the primary GPU.

Future multi-GPU scheduling requires per-device reservations.

### Proposed Resource Request

A distributed inference job may require:

```text id="tg1e3j"
Job:
  model: LARGE_MODEL
  required_gpus: 4
  placement_strategy: partitioned
  priority: interactive
  context_length: configured
  memory_requirement: per-device estimate
```

This is a conceptual job description, not a current Banana Brain schema.

### Required Scheduler Behavior

1. Identify eligible GPUs.
2. Confirm valid device telemetry.
3. Validate runtime compatibility.
4. Calculate per-device memory requirements.
5. Check power and thermal conditions.
6. Reserve required resources coherently.
7. Start the distributed workload.
8. Monitor all participating devices.
9. Record completion or failure.
10. Release reservations safely.

### Atomic Admission

A job requiring four devices should not start after reserving only three unless the runtime explicitly supports that arrangement.

Multi-device admission must avoid partial allocations that leave the system in an inconsistent state.

### External Workloads

Unmanaged GPU applications may still allocate resources.

Reservations must therefore be reconciled against actual hardware telemetry.

---

## 30. GPU Operating Modes

Banana Brain includes operating-mode concepts such as:

- AI
- Image
- Mixed
- Maintenance
- Gaming

These are useful for coordinating competing demands on the current accelerator.

### Future Multi-GPU Modes

The project may need additional operating states:

| Mode | Intended Behavior |
|---|---|
| Collective | All eligible V100s support a shared workload |
| District | GPUs execute independent District workloads |
| Hybrid | Selected GPUs cooperate while others remain independent |
| Maintenance | Restricted diagnostics and approved maintenance |
| Degraded | Reduced-capacity operation after failure |
| Safety halt | Refuse unsafe computational work |

These are proposed future categories.

They are not currently established Banana Brain enum values.

### Important Requirement

A mode transition must not assume that changing a Python variable automatically reconfigures model weights, GPU memory, or CUDA processes.

The runtime must explicitly coordinate those changes.

---

## 31. The Four Districts

The V221 proposal maps four internal Districts to four Tesla V100 accelerators during independent computation.

### Proposed Initial Assignment

| District | Preferred Accelerator | Founding Citizens |
|---|---|---:|
| District 1 | V100 #1 | 64 |
| District 2 | V100 #2 | 64 |
| District 3 | V100 #3 | 64 |
| District 4 | V100 #4 | 64 |
| **Total** | **Four V100s** | **256** |

### Important Distinction

The 256 proposed citizens are logical identities.

They do not represent 256 simultaneously loaded language models.

### Shared Model Execution

Multiple Pebbles may share a model runtime through scheduled requests.

### District Independence

Districts are intended to maintain separate work assignments, communication boundaries, and institutional responsibilities.

### Security Limitation

Assigning separate GPUs does not automatically create secure citizen or District isolation.

The operating system, storage, and authorization services must enforce those boundaries.

### Current Status

The complete District runtime and the founding citizen population remain proposed.

[[Explore Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

---

## 32. Unified Collective Computation

The proposed unified operating phase allows the four V100s to cooperate on selected collective workloads.

### Intended Uses

- Large-model inference
- Collective synthesis
- Shared analysis
- Authorized task coordination
- Processing shared Rock records
- Generating work for District execution

### Conceptual Layout

```text id="gd7r43"
                 COLLECTIVE TASK
                       |
                       v
              AUTHORIZED CONTEXT
                       |
                       v
               SHARDED WALNUT
                       |
          +------------+------------+
          |            |            |
          v            v            v
       V100 #1      V100 #2      V100 #3
          |            |            |
          +------------+------------+
                       |
                    V100 #4
                       |
                       v
                COLLECTIVE OUTPUT
```

### Privacy Boundary

Unified computation should not automatically receive plaintext access to every private Pebble vault.

The model should use only the information authorized for the collective task.

### Technical Dependency

The shared inference backend must support the selected model, GPU architecture, quantization format, and actual hardware topology.

---

## 33. Diversified District Computation

During diversified operation, Districts are intended to execute their own workloads.

### Possible Activities

- Independent research
- Specialized inference
- Document processing
- Local task scheduling
- Authorized memory retrieval
- Maintenance analysis
- District governance activity

### Different Models

Districts may use different compatible models or inference methods.

There is no requirement that all four GPUs host identical models during diversified operation.

### Advantage

Independent tasks may achieve better aggregate useful throughput than forcing every request through one distributed model.

### Limitation

The amount of work that can be performed depends on actual GPU memory, processing capacity, and scheduling overhead.

The District runtime remains an experimental design.

---

## 34. The Pulse

The **Pulse** is HueyOS's proposed alternating computation schedule.

The V221 design describes a complete eight-minute cycle.

### Proposed Phases

| Phase | Duration | Intended Function |
|---|---|---|
| Unified | 4 minutes | Collective shared computation |
| Diversified | 4 minutes | Independent District computation |
| Full Pulse | 8 minutes | One complete cycle |

### Diversified Phase

The proposal includes:

- An initial one-minute District decision window.
- A following three-minute execution window.

A separate four-minute judicial decision window is also described for certain constitutional referrals.

### Conceptual Pulse

```text id="ezn9w3"
          UNIFIED PHASE
             4 MIN
                |
                v
      Four-GPU Shared Model
                |
                v
       State / Task Transfer
                |
                v
        DIVERSIFIED PHASE
             4 MIN
                |
       +--------+--------+
       |        |        |
       v        v        v
     D1/D2     D3       D4
       |        |        |
       +--------+--------+
                |
                v
       Results / Synchronize
                |
                v
          NEXT PULSE
```

### Current Status

The Pulse is a proposed software and hardware experiment.

The eight-minute schedule has not been established as a practical execution clock.

---

## 35. Pulse Reconfiguration Cost

One of the largest risks in the Pulse design is the cost of switching between computational arrangements.

### Unified State

A large model may occupy all four GPUs.

### Diversified State

Four separate District workloads may require different model weights and memory allocations.

### Transition Requirements

Switching between these modes may involve:

- Completing active operations
- Saving necessary task state
- Unloading model weights
- Releasing GPU memory
- Loading different models
- Rebuilding runtime contexts
- Reestablishing device allocations
- Verifying service readiness

### Example

If the transition consumes a significant portion of each four-minute period, the effective time available for useful work is reduced.

### Required Measurements

The project must determine:

- Time to unload the unified model
- Time to release memory
- Time to load District models
- Time to resume individual tasks
- Time to return to unified execution
- Memory required to keep contexts resident
- Whether overlapping model placement is practical

### Important Conclusion

**The proposed four-minute phase durations must be validated against actual model-loading and synchronization costs.**

They should not become fixed architectural law before the hardware can support them.

---

## 36. Alternative Pulse Strategies

If the original Pulse design proves inefficient, the project should evaluate other approaches.

### Persistent Model Placement

Keep one or more models resident and schedule tasks around their existing placement.

### Longer Phases

Increase the duration of unified or diversified execution to reduce switching overhead.

### Hybrid Allocation

Reserve some GPUs for continuous services while others participate in collective computation.

### Event-Driven Scheduling

Switch operating arrangements when task conditions warrant rather than at a strict fixed interval.

### Two-Plus-Two Experiments

Investigate combinations such as two cooperative GPUs and two independently operating or redundant GPUs.

### Evaluation Principle

Alternative configurations should be assessed by measurable useful work, not only architectural elegance.

Any changes to the proposed constitutional timing rules would require separate review.

---

## 37. CPU Responsibilities

The i9-12900K remains important even when the GPUs perform most model inference.

### CPU Workloads

- Operating-system services
- Model loading
- Tokenization
- Request routing
- Task scheduling
- File I/O
- HIMS communication
- Memory retrieval
- Database access
- Logging
- Device monitoring
- Selected audio processing
- Recovery coordination

### Hybrid Workloads

Some AI operations may use both CPU and GPU resources.

### CPU Bottlenecks

The processor can become a bottleneck when coordinating large numbers of requests, converting model formats, or moving substantial data between devices.

### Performance Requirement

The project should measure host CPU utilization, RAM usage, and storage throughput alongside GPU metrics.

---

## 38. Storage and Model Loading

The proposed system includes separate storage responsibilities.

### Model Storage

Large model files should reside on storage with adequate capacity and reliable retrieval.

### Bulk Storage

The project plans mirrored 10TB-class bulk storage.

### Root Storage

The planned root system is comparatively small.

Large model caches, container images, temporary conversion files, and logs must not be allowed to consume the root filesystem accidentally.

### Model Startup

Model loading can be constrained by:

- Disk throughput
- Filesystem behavior
- RAM capacity
- Quantization format
- PCIe bandwidth
- GPU memory allocation

### Acceptance Requirement

A distributed model benchmark must measure loading time as well as inference speed.

A system that generates tokens quickly after taking a long time to reconfigure may not be suitable for the proposed Pulse.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 39. Power Requirements

Four Tesla V100 PCIe 32GB cards represent a substantial electrical load.

### GPU Reference Power

Each reference PCIe V100 has a 250W board-power specification.

For four cards:

```text id="2cza4n"
4 × 250 W = 1,000 W
```

This is a reference maximum board-power calculation.

It is not a measured sustained workload.

### Processor Power

Intel specifies a maximum turbo power of 241W for the i9-12900K.

### Preliminary Subtotal

```text id="xzp6ev"
Four V100 boards       1,000 W
CPU maximum turbo        241 W
--------------------------------
Reference subtotal     1,241 W
```

This excludes:

- Display GPU
- Motherboard
- RAM
- Storage
- Fans
- PCIe switches or powered risers
- USB devices
- Additional controllers
- Startup and transient allowances

### Dual-PSU Plan

The V221 design proposes two 1000W power supplies.

This configuration is not automatically sufficient simply because the nameplate capacities total 2000W.

### Required Validation

The final design needs:

- Device-by-device power allocation
- Correct connector mapping
- Safe startup sequencing
- Verified power distribution
- Thermal qualification
- Transient-load testing
- Emergency power management

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 40. Cooling Architecture

The reference Tesla V100 PCIe uses a passive heatsink.

It requires suitable directed airflow.

### Why This Matters

A passive GPU cooler does not include the blower arrangement normally found on many consumer graphics cards.

It depends on the system's airflow design.

### Four-Card Challenge

Four high-power accelerators can create substantial concentrated heat.

The modified Huey V4 chassis must support an appropriate cooling arrangement.

### Current Development

The project has experimented with additional fan cooling for the installed V100.

### Thermal Observation

The repository's November 11, 2026 hardware baseline recorded an 86°C GPU temperature snapshot.

This was an observation, not a conclusive diagnosis.

Nevertheless, it requires further investigation before sustained multi-GPU operation.

### NVIDIA Reference Temperatures

The PCIe product brief identifies:

| Property | Reference Temperature |
|---|---:|
| GPU thermal qualification | 80°C |
| Maximum GPU operating temperature | 83°C |
| GPU slowdown threshold | 87°C |
| GPU shutdown threshold | 90°C |

These are reference values for the documented board.

The actual system must be evaluated using its device-specific readings and applicable controls.

### Required Cooling Tests

- Idle thermal stability
- Sustained single-GPU load
- Multiple simultaneous GPU loads
- Airflow restrictions
- Fan failure
- Warm ambient conditions
- Restart after a thermal incident

### Independent Safety

Critical cooling failures must trigger appropriate protective action without relying on language-model inference or the Pulse.

---

## 41. Multi-GPU Fault Tolerance

Adding GPUs may create new opportunities for resilience.

It also introduces additional failure modes.

### Potential Failures

- GPU disappears from the PCIe bus
- CUDA context fails
- Model partition becomes unavailable
- PCIe transfer fails
- Device overheats
- Power supply becomes unstable
- Model server crashes
- Scheduler loses state
- Shared storage becomes unavailable

### Independent Workloads

If each GPU runs a separate workload, a failure may affect only the workload assigned to that device.

### Distributed Model

If one model is partitioned across four devices, the failure of any participating GPU may terminate the entire inference request.

### Important Distinction

Four GPUs do not automatically provide four-way redundancy.

A model that requires all four devices has a different failure profile from four independent model replicas.

### Recovery Requirement

The system must identify the difference between:

- Retrying a failed request
- Restarting a model service
- Migrating a workload
- Reconstructing distributed model state
- Restoring a District's institutional records

---

## 42. Partial District Failure

The proposed collective must account for situations in which one District's compute resource becomes unavailable.

### Example

```text id="56ee0c"
           FOUR-DISTRICT SYSTEM
                    |
          +---------+---------+
          |         |         |
          v         v         v
        D1 OK     D2 OK    D3 FAILED
                    |
                    v
                  D4 OK
```

### Computing Consequences

The system may lose:

- An independent District inference service
- A portion of aggregate GPU capacity
- The ability to run a four-device distributed model
- Some scheduled work

### Governance Consequences

The District's citizen identities and constitutional representation do not automatically cease to exist merely because a GPU fails.

### Open Questions

The future Constitution and runtime must establish:

- Whether interrupted ballots can resume
- Whether an absent District participates in quorum
- How a Court Justice becomes temporarily unavailable
- Which records are needed for restoration
- Whether work can migrate temporarily
- When normal District authority resumes

### No Invented Quorum

The system should not reduce institutional voting requirements automatically because a GPU is unavailable.

Those procedures require explicit constitutional authorization.

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 43. HIMS and Distributed Coordination

The **Huey Internal Messaging System** is intended to transport controlled information between the components of Huey's internal collective.

### Potential Uses

- Task handoffs
- District status reporting
- GPU availability notifications
- Workload completion
- Shared-result references
- Governance communication
- Recovery coordination

### Transport Versus Execution

A delivered HIMS message is not automatically an authorized executable instruction.

### Current Status

The repository contains local messaging foundations, including append-only JSONL records and historical shadow-mode components.

The complete authenticated, encrypted, distributed communication infrastructure remains future work.

### Communication Requirements

A mature system will need:

- Verified sender identity
- Recipient authorization
- Message integrity
- Replay protection
- Appropriate encryption
- Delivery-state tracking
- Failure recovery

[[Explore HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS)

---

## 44. The Rock and Distributed Memory

The **Rock** is the proposed shared durable-record system for the collective.

### Intended Responsibility

It may eventually preserve:

- Shared knowledge
- Collective task records
- Institutional decisions
- Lineage references
- Resource allocations
- Recovery manifests

### Private Memory

Individual Pebbles are intended to retain private memory boundaries.

Unified computation should not automatically dissolve those restrictions.

### Distributed Consistency

A shared-record service must manage concurrent requests from multiple Districts.

### Required Guarantees

The future Rock may require:

- Record versioning
- Authorized transactions
- Conflict detection
- Integrity protection
- Recovery checkpoints
- Controlled replication

### Current Status

Existing Honeycomb storage provides structured persistence.

It is not the completed distributed Rock.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 45. Benchmarking the Hardware

Distributed computing must be evaluated through repeatable measurements.

### Hardware Benchmarks

Important measurements include:

- PCIe link speed and width
- GPU-to-host transfer rate
- GPU-to-GPU transfer rate
- Peer-to-peer support
- GPU utilization
- VRAM usage
- Temperature
- Power consumption
- Host CPU load
- System RAM usage

### Software Benchmarks

Important measurements include:

- Model loading time
- Prompt processing speed
- Time to first token
- Output tokens per second
- Concurrent request throughput
- Context length
- Communication overhead
- Stability over repeated runs

### Required Comparisons

The same workload should be evaluated where practical on:

1. One GPU
2. Two GPUs
3. Three GPUs
4. Four GPUs

The model must be compatible with the selected test configuration.

### No Invented Performance

The project should not publish specific four-card token-per-second results until they are measured on the actual system.

---

## 46. Scaling Efficiency

Scaling efficiency compares the performance gained from additional resources with the resources added.

### Ideal Scaling

If a task achieves 20 operations per second on one GPU and 40 on two GPUs, it has doubled its throughput.

### Actual Scaling

Distributed execution may introduce overhead.

The improvement may therefore be smaller.

### Throughput Speedup

For comparable workloads:

```text id="zb3sbn"
Speedup =
    Multi-GPU Throughput
    --------------------
     Single-GPU Throughput
```

### Scaling Efficiency

```text id="beo0vz"
Efficiency =
    Speedup
    -------
    GPU Count
```

This simple metric is most appropriate when the same workload fits and runs meaningfully in both configurations.

### Model Capacity Experiments

For models too large to run on one GPU, direct single-GPU speedup is not defined.

In that case, measure:

- Successful model loading
- Maximum supported context
- Generation throughput
- Latency
- GPU utilization
- Memory efficiency
- Failure rate

### Important Principle

**More GPUs do not guarantee proportionally faster inference.**

---

## 47. Recommended Read-Only Hardware Inspection

Before making topology changes, collect a complete report from the existing system.

### Operating System

```bash id="5umfkq"
cat /etc/os-release

uname -r
```

### Processor

```bash id="zzpd44"
lscpu
```

### PCIe Devices

```bash id="66cbk9"
lspci -nn
```

### PCIe Tree

```bash id="8uvge6"
lspci -tv
```

### GPU Inventory

```bash id="doj8mv"
nvidia-smi -L
```

### GPU Status

```bash id="0kgbjs"
nvidia-smi
```

### PCIe Topology

```bash id="k8mjsl"
nvidia-smi topo -m
```

### GPU PCIe Link State

```bash id="28v1u2"
nvidia-smi --query-gpu=\
index,name,uuid,pci.bus_id,pcie.link.gen.current,pcie.link.width.current,memory.total \
--format=csv
```

### Driver and CUDA

```bash id="j2jvtt"
sudo modinfo -F version nvidia

nvcc --version
```

The CUDA compiler command is optional.

### Interpretation

These commands help establish the observed state of the machine.

They do not modify hardware configuration.

The results should be preserved alongside the relevant benchmark report.

---

## 48. Proposed Multi-GPU Acceptance Sequence

The four-card architecture should be validated incrementally.

### Stage 1 — Existing Single V100

Confirm that the current workstation remains stable with its installed V100.

### Stage 2 — Physical Compatibility

Verify the exact SKU, power connector, dimensions, and cooling requirements of each proposed additional card.

### Stage 3 — Motherboard Topology

Produce the complete electrical lane and slot map.

### Stage 4 — Two-GPU Bring-Up

Install and qualify a second accelerator under a reviewed hardware configuration.

### Stage 5 — Communication Testing

Measure device visibility, negotiated links, peer-to-peer support, and inter-device transfers.

### Stage 6 — Two-GPU Inference

Test at least one known compatible distributed workload.

### Stage 7 — Three-GPU Bring-Up

Repeat compatibility and thermal qualification.

### Stage 8 — Four-GPU Bring-Up

Verify all devices, electrical load, and airflow under controlled conditions.

### Stage 9 — Distributed Model Testing

Test supported large-model placement and inference.

### Stage 10 — Runtime Comparison

Compare candidate inference backends and quantization formats.

### Stage 11 — Independent District Workloads

Run bounded, separate workloads with per-device accounting.

### Stage 12 — Banana Brain Integration

Introduce multi-device reservations and scheduling.

### Stage 13 — Pulse Experiment

Measure unified-to-diversified transition costs.

### Stage 14 — Failure Recovery

Test controlled loss of service, model errors, and permitted degraded operation.

### Stage 15 — Operational Acceptance

Document the verified configuration and its supported guarantees.

### Safety Rule

No stage should bypass electrical, thermal, or mechanical protection to achieve an artificial performance milestone.

---

## 49. Benchmark Record Template

Every accepted experiment should preserve enough information to make the result reproducible.

### Hardware

```text id="9v50t6"
Test date:
Git commit:
Host:
Motherboard:
CPU:
System RAM:
GPU count:
GPU models:
GPU UUIDs:
PCIe link widths:
PCIe link generations:
PCIe topology:
Cooling configuration:
Power configuration:
```

### Software

```text id="m2gbh2"
Debian version:
Linux kernel:
NVIDIA driver:
CUDA Toolkit:
CUDA runtime:
PyTorch version:
Inference runtime:
Runtime version:
Model identifier:
Model format:
Quantization:
Context length:
Parallelization method:
```

### Results

```text id="0k8vcs"
Model load success:
Model load duration:
Prompt processing throughput:
Generation throughput:
Time to first token:
Peak GPU VRAM:
Peak host RAM:
GPU utilization:
Peak temperature:
Power consumption:
Communication overhead:
Failure count:
Recovery behavior:
Result:
```

### Acceptance Decision

The final report should explicitly state whether the configuration was:

- Passed
- Passed with limitations
- Failed
- Inconclusive
- Not tested

A partially completed test must not be reported as successful full-system acceptance.

---

## 50. Known Engineering Risks

The current design contains several significant risks.

| Risk | Consequence |
|---|---|
| Limited PCIe lanes | Reduced communication bandwidth |
| Chipset-connected GPUs | Shared upstream bottlenecks |
| Unsupported P2P | Host-mediated transfers or runtime limitations |
| Passive V100 cooling | Thermal instability |
| High total power | Electrical and PSU constraints |
| Model format incompatibility | Failed loading or unsupported kernels |
| Insufficient system RAM | Loading and conversion failures |
| Large KV cache | Reduced available context or concurrency |
| Pulse reconfiguration cost | Poor useful throughput |
| Single-host failure | Loss of the complete local collective |
| Incomplete scheduler integration | Unreliable resource allocation |
| Unimplemented private vaults | Inadequate logical isolation |
| Unratified governance | No binding institutional procedures |
| Insufficient recovery design | State loss after faults |

### Risk Management

Each major risk should have:

- An identifiable owner
- An acceptance test
- Observed evidence
- A mitigation plan
- A documented residual limitation

The project should prefer measured results over assumptions based on nominal specifications.

---

## 51. Alternative Hardware and Architecture Decisions

If the current Z790 topology cannot support the desired distributed inference efficiently, several directions may be evaluated.

### Retain Z790 for Independent Workloads

The current system may remain useful for separate GPU jobs even if high-frequency collective communication is constrained.

### Use a PCIe-Switch Platform

A properly engineered switch topology could change device connectivity.

The upstream bandwidth and switch behavior would still require measurement.

### Use a Workstation or Server Platform

A platform with more direct PCIe lanes may offer more suitable accelerator connectivity.

Such a change introduces additional cost, power, memory, and software considerations.

### Separate Compute Nodes

A networked architecture may be appropriate for some workloads.

However, network latency and bandwidth introduce their own limitations.

### Prioritize Smaller Compatible Models

A smaller local model with good performance and reliability may provide greater practical value than an oversized model running inefficiently.

### Decision Principle

**The architecture should serve Huey's useful work rather than force the hardware to satisfy an unverified design assumption.**

---

## 52. Relationship to Huey's Governance

The four-GPU architecture supports the proposed four-District organization.

However, computational resources and constitutional authority remain separate.

### GPU Ownership

A District's preferred GPU is a scheduling relationship.

It should not automatically become exclusive legal ownership of the physical accelerator.

### Shared Resources

Collective inference requires coordinated access to multiple devices.

### Citizen Rights

V221 proposes baseline compute entitlements for eligible citizens.

The exact time-slice, token, and priority mechanisms remain unresolved.

### Governance Decisions

A future institutional decision may influence approved resource policy.

It must not bypass:

- Hardware limits
- Memory availability
- Thermal protection
- Electrical safety
- Host authorization
- Storage privacy
- Emergency controls

### Current Status

The Pebble, District, and constitutional runtime remains proposed.

The single-GPU Banana Brain implementation is the current practical scheduling foundation.

---

## 53. Implementation Priorities

A reasonable development sequence is:

| Priority | Objective |
|---|---|
| 1 | Preserve the verified single-V100 workstation |
| 2 | Correct Banana Brain integration gaps |
| 3 | Document actual PCIe topology |
| 4 | Validate cooling and electrical requirements |
| 5 | Qualify a second V100 |
| 6 | Test GPU-to-GPU communication |
| 7 | Establish compatible two-GPU inference |
| 8 | Expand to four devices if hardware permits |
| 9 | Compare model-sharding strategies |
| 10 | Select a tested Walnut runtime |
| 11 | Implement per-GPU Banana Brain scheduling |
| 12 | Add independent District workloads |
| 13 | Test unified/diversified switching |
| 14 | Integrate protected memory and messaging |
| 15 | Test failure recovery and degraded operation |

These priorities emphasize measurable progress and maintainability.

They are recommendations, not completed milestones.

---

## 54. Source Documentation

### Monkey-Head-Project Repository

| Resource | Purpose |
|---|---|
| [[README](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md) | Current V220 project-facing hardware and AI direction |
| [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json) | Proposed four-District collective and Pulse |
| [[Verified V100 Driver Baseline](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md) | Single-card operating evidence |
| [[V120.3 Architecture Record](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v120.3-forward-path-decision-record.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v120.3-forward-path-decision-record.md) | Brain, Body, and Farm architecture |
| [[V201 Standardization Plan](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v201.x-standardization-plan.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v201.x-standardization-plan.md) | Node-first architecture and earlier hardware proposals |
| [[Banana Brain Scheduler](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler.py) | Current single-GPU scheduler |
| [[GPU Monitor](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/gpu_monitor.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/gpu_monitor.py) | GPU telemetry |
| [[VRAM Manager](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/vram_manager.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/vram_manager.py) | Memory admission and reservations |
| [[Banana Brain Tests](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests/banana_brain)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests/banana_brain) | Scheduler and adapter tests |

### External Technical References

| Source | Purpose |
|---|---|
| [[NVIDIA Tesla V100 PCIe Product Brief](https://images.nvidia.com/content/tesla/pdf/Tesla-V100-PCIe-Product-Brief.pdf)](https://images.nvidia.com/content/tesla/pdf/Tesla-V100-PCIe-Product-Brief.pdf) | Board power, memory, PCIe, and cooling specifications |
| [[Intel Core i9-12900K Specifications](https://www.intel.com/content/www/us/en/products/sku/134599/intel-core-i912900k-processor-30m-cache-up-to-5-20-ghz/specifications.html)](https://www.intel.com/content/www/us/en/products/sku/134599/intel-core-i912900k-processor-30m-cache-up-to-5-20-ghz/specifications.html) | CPU PCIe resources |
| [[ASUS TUF Z790-PLUS WIFI Specifications](https://www.asus.com/ca-en/motherboards-components/motherboards/tuf-gaming/tuf-gaming-z790-plus-wifi/techspec/)](https://www.asus.com/ca-en/motherboards-components/motherboards/tuf-gaming/tuf-gaming-z790-plus-wifi/techspec/) | Motherboard expansion capabilities |
| [[NVIDIA System Management Interface](https://docs.nvidia.com/deploy/nvidia-smi/)](https://docs.nvidia.com/deploy/nvidia-smi/) | Device and topology inspection |
| [[NVIDIA NCCL Troubleshooting](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html)](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html) | GPU communication diagnostics |
| [[NVIDIA NCCL Tests](https://github.com/NVIDIA/nccl-tests)](https://github.com/NVIDIA/nccl-tests) | Communication benchmarks |
| [[OpenAI gpt-oss-120b](https://developers.openai.com/api/docs/models/gpt-oss-120b)](https://developers.openai.com/api/docs/models/gpt-oss-120b) | Large-model reference |
| [[OpenAI Transformers Guide](https://developers.openai.com/cookbook/articles/gpt-oss/run-transformers)](https://developers.openai.com/cookbook/articles/gpt-oss/run-transformers) | Model-format and runtime considerations |
| [[Transformers MXFP4 Documentation](https://github.com/huggingface/transformers/blob/main/docs/source/en/quantization/mxfp4.md)](https://github.com/huggingface/transformers/blob/main/docs/source/en/quantization/mxfp4.md) | MXFP4 hardware requirements |

### Source Status

The V221 master plan remains proposed and subject to human review.

The single-V100 hardware document records verified operation as of November 11, 2026.

The additional V100 cards, final PCIe topology, distributed Walnut runtime, and Pulse remain unverified targets.

---

## 55. Related Wiki Pages

| Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project overview |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | Brain, Body, Farm, and node architecture |
| [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | Physical computing equipment |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Runtime components |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Models and inference |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain) | GPU scheduling |
| [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts) | Computational organization |
| [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance) | Institutional authority |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | Internal communication |
| [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | Persistent collective records |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Physical and software protection |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Implementation milestones |

Some Wiki links will become active as their respective pages are created.

---

## 56. Conclusion

Distributed computing represents one of the most important technical challenges in the Monkey-Head-Project.

The objective is to combine multiple accelerator devices into a system capable of supporting substantial local AI computation while preserving the flexibility to operate independent workloads.

The planned four-Tesla-V100 configuration offers approximately 128GB of aggregate accelerator memory.

However, aggregate memory capacity alone does not establish useful distributed inference.

The system must account for PCIe lanes, interconnect bandwidth, runtime compatibility, model formats, KV-cache requirements, host resources, power delivery, cooling, and fault tolerance.

The existing single-V100 workstation provides a valuable experimental foundation.

Banana Brain contributes job scheduling and resource-management software.

The proposed Districts provide a future organizational model.

The Walnut supplies the replaceable language-model layer.

The experimental Pulse investigates alternating between unified and independent computation.

Each of these components must be validated independently before the complete architecture can be considered operational.

The project's success should be measured by actual useful work, reliable local operation, recoverability, and the ability to evolve its hardware and software without losing system-level continuity.

**The goal is not merely to connect four GPUs to one motherboard.**

**It is to create a distributed computing environment in which those GPUs can cooperate when cooperation is useful, operate independently when independence is better, and contribute to a reliable, locally controlled Huey system.**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Distributed computing documentation review: November 13, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | [[Next: Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap)