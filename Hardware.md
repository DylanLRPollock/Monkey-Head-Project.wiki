<h1><span>Hardware</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>Physical Embodiment, Computing Infrastructure, Accelerators, Storage, and Electronics</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="Getting-Started"><span>Getting Started</span></a><span> | </span><a href="Project-History"><span>Project History</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><span>The </span><strong><span>Monkey-Head-Project</span></strong><span> combines salvaged hardware, conventional computer components, high-performance accelerators, and experimental robotics into the evolving physical system known as </span><strong><span>Huey</span></strong><span>.</span></p><p><span>Unlike a purely software-based artificial intelligence application, Huey is intended to operate as a physically embodied machine.</span></p><p><span>Its hardware must support local AI inference, persistent memory, computational scheduling, audio, sensors, mechanical movement, power management, cooling, and safe interaction with the physical environment.</span></p><p><span>The current major physical generation is </span><strong><span>Huey V4</span></strong><span>.</span></p><p><span>V4 combines surviving components and engineering lessons from Huey V1, V2, and V3 with a substantially expanded computing platform.</span></p><p><span>Its design is guided by five principles:</span></p><ol start="1"><li><p><strong><span>Reuse:</span></strong><span> Preserve and repurpose functional hardware wherever practical.</span></p></li><li><p><strong><span>Modularity:</span></strong><span> Make components replaceable, serviceable, and expandable.</span></p></li><li><p><strong><span>Local Computing:</span></strong><span> Provide substantial computational capacity without mandatory cloud dependence.</span></p></li><li><p><strong><span>Reliability:</span></strong><span> Prioritize stable power, cooling, storage, and recoverability.</span></p></li><li><p><strong><span>Safety:</span></strong><span> Separate physical protection from unpredictable AI-generated decisions.</span></p></li></ol><p><span>The hardware platform is intended to evolve alongside HueyOS rather than become permanently dependent on one particular component generation.</span></p><h3><span>Hardware Status Definitions</span></h3>
Status | Meaning
-- | --
Verified | Confirmed by hardware identification, measurement, or a documented functional test
Installed | Reported physically present, but not necessarily fully qualified for all workloads
Under Construction | Physical assembly or integration remains in progress
Planned | Selected architectural direction, not confirmed as deployed
Experimental | Being evaluated; final configuration or suitability remains unresolved
Future | Not required for current system bring-up

<h3><span>Repository References</span></h3><ul><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md"><span>Main README</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json"><span>Master Plan V221</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md"><span>V100 Driver Baseline</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/huey-nexus-controller.md"><span>HueyNexusController</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md"><span>Kernel Builder</span></a></p></li></ul><p><span>Some Wiki links will become available as their corresponding pages are created.</span></p><div><hr></div><h2><span>29. Conclusion</span></h2><p><span>Huey's hardware is designed to support more than conventional desktop computing.</span></p><p><span>The objective is to create a physical platform capable of combining robotics, local artificial intelligence, expandable GPU computation, persistent data, and safe interaction with the surrounding environment.</span></p><p><span>The current i9/V100 workstation provides an increasingly capable development foundation.</span></p><p><span>Huey V4 brings that computing architecture into a physical structure built from earlier generations, salvaged materials, and carefully selected modern components.</span></p><p><span>The proposed four-V100 accelerator configuration represents a major future expansion, but its performance and physical feasibility must be established through engineering validation.</span></p><p><span>Above all, Huey's hardware should remain understandable, repairable, expandable, and capable of supporting continued experimentation.</span></p><p><span>The Monkey-Head-Project does not treat older technology as obsolete simply because something newer is available.</span></p><p><span>Instead, it seeks new uses for existing hardware while building toward capabilities that were previously impractical.</span></p><p><strong><span>The goal is not merely to build a more powerful computer. It is to give Huey a dependable physical foundation on which increasingly capable intelligence can operate.</span></strong></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Hardware documentation review: November 12, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Software-Stack"><span>Next: Software Stack</span></a></p># Hardware

**Monkey-Head-Project / HueyOS**

*Physical Embodiment, Computing Infrastructure, Accelerators, Storage, and Electronics*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | [[Project History](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Project-History)](Project-History) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack)

---

## 1. Introduction

The **Monkey-Head-Project** combines salvaged hardware, conventional computer components, high-performance accelerators, and experimental robotics into the evolving physical system known as **Huey**.

Unlike a purely software-based artificial intelligence application, Huey is intended to operate as a physically embodied machine.

Its hardware must support local AI inference, persistent memory, computational scheduling, audio, sensors, mechanical movement, power management, cooling, and safe interaction with the physical environment.

The current major physical generation is **Huey V4**.

V4 combines surviving components and engineering lessons from Huey V1, V2, and V3 with a substantially expanded computing platform.

Its design is guided by five principles:

1. **Reuse:** Preserve and repurpose functional hardware wherever practical.
2. **Modularity:** Make components replaceable, serviceable, and expandable.
3. **Local Computing:** Provide substantial computational capacity without mandatory cloud dependence.
4. **Reliability:** Prioritize stable power, cooling, storage, and recoverability.
5. **Safety:** Separate physical protection from unpredictable AI-generated decisions.

The hardware platform is intended to evolve alongside HueyOS rather than become permanently dependent on one particular component generation.

### Hardware Status Definitions

| Status | Meaning |
|---|---|
| **Verified** | Confirmed by hardware identification, measurement, or a documented functional test |
| **Installed** | Reported physically present, but not necessarily fully qualified for all workloads |
| **Under Construction** | Physical assembly or integration remains in progress |
| **Planned** | Selected architectural direction, not confirmed as deployed |
| **Experimental** | Being evaluated; final configuration or suitability remains unresolved |
| **Future** | Not required for current system bring-up |

> [!IMPORTANT]
> This page distinguishes verified workstation hardware from older physical inventories and future hardware objectives. A proposed configuration should not be interpreted as an installed or operational system.

---

## 2. Huey V4 — Physical Overview

Huey V4 consists of three principal structural sections:

- **Top:** Rebuilt animatronic monkey head.
- **Middle:** Modified computer chassis and workstation hardware.
- **Bottom:** Rolling structural base with integrated audio.

### Physical Arrangement

```text
                  HUEY V4
        +-------------------------+
        |   ANIMATRONIC HEAD      |
        |                         |
        |  Modified WowWee        |
        |  Mechanical Movement    |
        |  Future Sensors         |
        +-------------------------+
                    |
        +-------------------------+
        |   COMPUTE MIDSECTION    |
        |                         |
        |  Thermaltake Mozart     |
        |  Intel Core i9          |
        |  ASUS Z790 Motherboard  |
        |  GPU / Storage / Power  |
        +-------------------------+
                    |
        +-------------------------+
        |    INTERFACE PLATFORM   |
        |                         |
        |  Structural Connection  |
        |  Three-Bolt Mount       |
        +-------------------------+
                    |
        +-------------------------+
        |    ROLLING AUDIO BASE   |
        |                         |
        |  Four Speakers          |
        |  Marine Amplifier       |
        |  Salvaged Wood          |
        |  Four Caster Wheels     |
        +-------------------------+
```

*Conceptual physical layout. The documented V4 head remained unmounted in the September 2026 inventory and requires a fresh assembly-status check.*

The design preserves a recognizable physical identity while allowing major internal components to be upgraded independently.

### Approximate Dimensions

The documented V4 design anticipates an overall height of approximately six feet or more.

The final height depends on head mounting, structural assembly, doorway clearance, and surrounding equipment.

No final measured height or complete mechanical drawing has yet been established in the repository.

---

## 3. Historical Hardware Generations

The V4 machine is the result of several earlier physical designs.

| Generation | Principal Development |
|---|---|
| **V1** | Flexible wooden shell built using salvaged hardwood |
| **V2** | Recognizable physical design and established visual identity |
| **V3** | Structural simplification and consolidation |
| **V4** | Combined physical rebuild with modern workstation and accelerator architecture |

### Hardware Continuity

V4 is not intended to discard every earlier component.

Its physical construction incorporates useful surviving materials and mechanisms, including parts associated with the earlier shells.

This approach allows successful mechanical designs to be preserved while unsuitable components are replaced.

[[Read Project History](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Project-History)](Project-History)

---

## 4. Rolling Base and Structural Foundation

The lower section of Huey V4 is constructed from salvaged wood.

It provides a supporting structure for the computer chassis, audio system, and upper mechanical assemblies.

### Caster System

The documented design uses:

| Component | Specification |
|---|---|
| Caster quantity | 4 |
| Caster diameter | 3 inches |
| Base material | Salvaged wooden structure |
| Function | Support, positioning, and movement of the assembled machine |
| Propulsion | Not currently specified as motorized |

The caster wheels allow physical repositioning.

They do not establish autonomous driving capability.

### Structural Requirements

The completed base must support the weight of the computer, chassis, power supplies, accelerators, cooling equipment, and animatronic head.

Before the complete V4 stack is accepted, the following must be evaluated:

- Total assembled weight
- Centre of gravity
- Fastener strength
- Resistance to tipping
- Caster load rating
- Floor and surface compatibility
- Vibration and mechanical movement
- Cable strain relief
- Access to power disconnects

The final machine should remain stable during normal operation, maintenance, and manual repositioning.

### Paint and Finish

The documented finishing scheme uses:

- White primer
- Metallic-silver colour coat
- Deep-purple accents
- Black accents

A clear coat was not included in the September 2026 finishing plan.

The metallic-silver appearance preserves the visual identity established by earlier Huey generations.

---

## 5. Audio Hardware

Huey's rolling base incorporates a four-speaker audio arrangement.

### Speaker Layout

| Housing | Speaker Quantity |
|---|---|
| Centre | 2 |
| Left | 1 |
| Right | 1 |
| **Total** | **4** |

The design uses three physical speaker housings.

The centre housing contains two speakers, while each side housing contains one.

The arrangement is intended to maintain useful left/right audio separation.

### Amplification

The documented audio system uses a marine-grade stereo amplifier.

The amplifier has been functionally tested.

However, the V4 inventory recorded portions of the audio assembly as temporarily disconnected or disassembled during painting and finishing.

Successful amplifier testing does not establish that the complete final audio chain has been installed and qualified.

### Audio Integration Objectives

The audio hardware should eventually support:

- Speech output
- System notifications
- Operator feedback
- Multimedia playback
- Diagnostic alerts
- Optional acoustic interaction

Microphone input, recording, transcription, and speech-processing services belong to related but separate hardware and software integration work.

### Audio Validation

The complete installation should be checked for channel routing, speaker impedance, amplifier loading, grounding, electrical noise, thermal behavior, and safe operating volume.

The audio system must not interfere with physical safety alerts or emergency controls.

---

## 6. Compute Midsection — Thermaltake Mozart

The main computing equipment is housed within a modified **Thermaltake Mozart** computer chassis.

Historically, this enclosure was referred to as the **Black Box**.

In V4, it functions as the compute midsection rather than a separate independent system.

### Physical Orientation

The case is mounted:

- On its left side
- Backwards relative to its original desktop orientation
- Above a smaller wooden structural interface
- Secured through the interface using three bolts

This orientation supports the evolving physical arrangement, cable routing, and planned cooling design.

### Serviceability

The enclosure must provide sufficient access for:

- Motherboard maintenance
- GPU installation and removal
- PCIe risers and expansion equipment
- Storage connections
- Cooling and airflow components
- Power supply wiring
- Diagnostic access
- Cable management

The chassis must also accommodate the mechanical and thermal requirements of the intended accelerator configuration.

The feasibility of fitting the complete four-V100 architecture into the planned arrangement remains subject to physical and electrical validation.

---

## 7. Main Computing Platform

The primary workstation is based on an Intel Core i9 system.

### Verified Workstation Components

| Component | Current Development Configuration |
|---|---|
| Processor | Intel Core i9-12900K |
| Motherboard | ASUS TUF Gaming Z790-Plus WiFi |
| Main operating system | Debian Forky |
| Desktop graphics | AMD Radeon RX 570 8GB |
| Primary AI accelerator | NVIDIA Tesla V100 PCIe 32GB |
| NVIDIA driver | Proprietary 580.196.07 |
| Desktop environment | GNOME / Wayland |
| Python development target | Python 3.13 |
| System memory | 16GiB reported in the November 2026 workstation baseline |

These values describe the development workstation baseline, not a completed physical robotics qualification.

### Intel Core i9-12900K

The Intel Core i9-12900K provides:

| Specification | Value |
|---|---|
| Architecture | Intel Alder Lake |
| Performance cores | 8 |
| Efficient cores | 8 |
| Total physical cores | 16 |
| Maximum processor threads | 24 |
| Maximum turbo power reference | 241W |

The processor performs general-purpose computing, scheduling, operating-system services, data handling, and workloads that do not require GPU acceleration.

The CPU is also responsible for coordinating local AI services and supporting hardware interfaces.

### ASUS TUF Gaming Z790-Plus WiFi

The motherboard provides the system's principal expansion platform.

Relevant capabilities include:

- LGA1700 CPU support
- DDR5 memory support
- PCI Express expansion
- M.2 storage connectivity
- SATA storage interfaces
- USB peripherals
- Integrated networking
- UEFI firmware configuration

The exact PCIe electrical topology is particularly important for the proposed four-GPU configuration.

### System RAM

The development workstation was reported with 16GiB of system memory.

Future workloads may benefit from increased memory capacity, particularly when running multiple services, model-loading operations, local databases, and large CPU-side data structures.

No final V4 system-RAM expansion requirement is established here.

Memory capacity must be evaluated independently of accelerator VRAM.

---

## 8. GPU Architecture

Huey's GPU design separates desktop display functions from high-performance AI workloads.

### Current Dual-GPU Configuration

| GPU | Memory | Primary Role |
|---|---|---|
| AMD Radeon RX 570 | 8GB | Desktop display and general graphics |
| NVIDIA Tesla V100 PCIe | 32GB | Local AI inference and accelerated computation |

The AMD RX 570 drives the GNOME/Wayland desktop through the Linux `amdgpu` driver.

The NVIDIA Tesla V100 serves as the principal compute accelerator.

This division helps keep the desktop display functional while large inference workloads use the dedicated compute card.

### Future Display GPU

The earlier V220 hardware plan also proposed a general-purpose GPU with approximately 16GB of memory for display output and smaller low-latency workloads.

This remains an expansion candidate.

It should not be confused with the currently installed RX 570 8GB.

The final display GPU selection requires a separate compatibility, power, performance, and space assessment.

---

## 9. NVIDIA Tesla V100 32GB

The Tesla V100 is a central component of the Monkey-Head-Project's local AI development strategy.

### Hardware Specifications

| Specification | Value |
|---|---|
| GPU | NVIDIA Tesla V100 PCIe 32GB |
| Architecture | Volta |
| Processor family | GV100 |
| CUDA compute capability | 7.0 |
| Installed framebuffer reported | 32,768MiB |
| Memory technology | HBM2 |
| Reference PCIe interface | PCIe 3.0 x16 |
| Reference board power | 250W |
| Reference cooling design | Passive server-class cooling |

The exact physical board variant, power connector arrangement, and thermal implementation must be checked against each installed accelerator.

### Verified Driver Baseline

A workstation verification record dated **November 11, 2026** documents:

| Item | Verified Result |
|---|---|
| GPU | Tesla V100-PCIE-32GB |
| PCI address | `00000000:01:00.0` |
| NVIDIA driver | `580.196.07` |
| Driver series | R580 |
| Module flavor | Proprietary |
| Driver-reported CUDA compatibility | 13.0 |
| Verified DKMS kernel builds | `7.2.12+deb14-amd64` and `7.2.15+deb14-amd64` |

The driver-reported CUDA version is not necessarily the same as the installed CUDA Toolkit version.

The CUDA Toolkit and Python framework runtime should be checked independently.

### Verification Commands

The following commands are diagnostic and do not intentionally modify system configuration:

```bash
uname -r

nvidia-smi

nvidia-smi -L

nvidia-smi --query-gpu=\
name,pci.bus_id,driver_version,memory.total,temperature.gpu,power.draw \
--format=csv

sudo modinfo -F version nvidia

sudo dkms status

nvcc --version
```

The final command requires the CUDA Toolkit compiler to be installed and available on `PATH`.

### CUDA and Local AI

The V100 is used for workloads including:

- Local LLM inference
- PyTorch CUDA execution
- Model experimentation
- Image generation
- Accelerator benchmarking
- Future distributed-model research

Local experiments have demonstrated operation with Ollama, PyGPT, and ComfyUI.

These experiments establish useful single-card progress, not completed four-card qualification.

### Vulkan and Graphics Experiments

The development workstation has also been used to investigate opt-in Vulkan rendering on the Tesla V100.

This is separate from its primary CUDA role.

The AMD RX 570 remains the default desktop display GPU.

Vulkan, CUDA, Ollama, ComfyUI, and Steam/Proton compatibility must be evaluated independently following driver or kernel changes.

[[Read the Verified V100 Driver Baseline](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md)

---

## 10. Four-V100 Distributed Computing Objective

The proposed accelerator architecture contains four NVIDIA Tesla V100 PCIe 32GB cards.

### Intended Configuration

```text
                 HUEYOS COMPUTE
                       |
             +-------------------+
             | Intel i9 / Z790  |
             | Scheduler / OS    |
             +-------------------+
                       |
                  PCI Express
                       |
       +---------------+---------------+
       |               |               |
   +--------+      +--------+      +--------+
   | V100 1 |      | V100 2 |      | V100 3 |
   | 32GB   |      | 32GB   |      | 32GB   |
   +--------+      +--------+      +--------+
                                           |
                                       +--------+
                                       | V100 4 |
                                       | 32GB   |
                                       +--------+

               TARGET AGGREGATE:
                 128GB VRAM
```

*Logical diagram only. Actual PCIe connectivity depends on motherboard slots, electrical lane allocation, risers, and any required switching hardware.*

### Procurement and Installation Status

The V220/V221 hardware inventory recorded one V100 available and three additional cards required.

The November 2026 workstation record verifies the operation of one V100.

The complete four-card installation has not been documented as successfully deployed or benchmarked.

### Unified Computation

A central objective is enabling a large model to execute across multiple accelerators.

Possible technical approaches include:

- Tensor parallelism
- Pipeline parallelism
- Layer or module placement
- Multi-GPU model sharding
- Coordinated independent inference

The appropriate method depends on the selected model, inference software, PCIe topology, and actual hardware compatibility.

**Four 32GB cards provide 128GB of aggregate GPU memory, not an automatically unified 128GB allocation.**

### Independent District Operation

The proposed District architecture also allows each accelerator to support distinct workloads.

In this model:

| Accelerator | Proposed Responsibility |
|---|---|
| V100 #1 | District 1 |
| V100 #2 | District 2 |
| V100 #3 | District 3 |
| V100 #4 | District 4 |

A future scheduler may alternate between multi-GPU collective work and independent District activity.

The exact mechanism, model reload times, synchronization costs, and feasibility remain experimental.

[[Explore Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing)

---

## 11. PCI Express Expansion and Topology

The proposed full system requires connectivity for four V100 accelerators and a separate display GPU.

This makes motherboard PCIe topology one of the most important unresolved hardware constraints.

### Motherboard Expansion

The documented motherboard capability includes:

- One CPU-connected PCIe 5.0 x16 slot
- One chipset-connected PCIe 4.0 x16-length slot operating electrically at x4
- One chipset-connected PCIe 4.0 x4 slot
- Two PCIe 3.0 x1 slots

The exact available slot configuration and interactions with other motherboard devices must be verified for the selected board revision and BIOS configuration.

### Important Limitation

A PCIe extender changes a device's physical placement.

It does not create additional CPU PCIe lanes or turn an electrically narrow connection into a full x16 connection.

Five attached devices therefore do not automatically obtain five independent x16 links.

### Required Topology Validation

The final design must determine:

1. Which slot or switching path serves each accelerator.
2. The electrical width and negotiated speed of each connection.
3. Whether all devices enumerate reliably.
4. Whether BIOS resource allocation and Above 4G Decoding are sufficient.
5. Whether IOMMU/ACS configuration supports the intended isolation model.
6. Whether peer-to-peer transfers are supported and useful.
7. Whether chipset and DMI bandwidth create bottlenecks.
8. Whether model inference performance scales acceptably.

The implementation may require revised risers, a PCIe switch, alternative physical arrangements, or a change in hardware topology.

### Diagnostic Commands

```bash
lspci -nn

lspci -tv

lspci -nnk | grep -A4 -Ei 'VGA|3D|Display'

nvidia-smi topo -m
```

The output should be recorded whenever the accelerator topology changes.

---

## 12. Storage Architecture

HueyOS requires persistent storage for operating-system files, application data, local models, logs, memory, backups, and future collective records.

The architecture distinguishes fast system storage from bulk capacity.

### Storage Layers

| Layer | Intended Purpose |
|---|---|
| Root / OS | Operating system and essential runtime files |
| `/home` | User data, development environments, and selected application files |
| Bulk data | Models, archives, media, datasets, and persistent project information |
| Shared records | Authorized collective memory and governance records |
| Private storage | Future citizen-specific memory and protected data |
| Backup storage | Independent recovery copies and archives |

The exact filesystems and storage layout may change as the physical system is finalized.

---

## 13. Intel Optane Operating-System Storage

The V220/V221 architecture proposes using four Intel Optane M10 16GB devices.

### Proposed Configuration

| Component | Target |
|---|---|
| Storage type | Intel Optane M10 |
| Device count | 4 |
| Individual capacity | 16GB |
| RAID configuration | RAID 10 |
| Approximate usable capacity | 32GB |
| Intended purpose | Root operating-system storage |

This is a documented design target, not a verified completed RAID installation.

### Engineering Considerations

The design requires decisions concerning:

- Intel RST versus Linux software RAID
- Bootloader compatibility
- Filesystem selection
- Device endurance
- Firmware behavior
- Recovery after device failure
- Kernel and initramfs support

A 32GB root filesystem is relatively small for a modern development system.

Caches, logs, package files, temporary data, container images, and model downloads must be kept from exhausting the system volume.

Final acceptance requires an actual boot and recovery test.

---

## 14. Home Directory and Application Storage

The documented storage design leaves the final `/home` configuration unresolved.

Candidate devices include available Kingston SATA SSDs in approximately 120GB and 240GB capacities.

The choice should account for:

- Expected application storage
- Python virtual environments
- Local caches
- User files
- Model metadata
- Filesystem features
- Backup procedures
- Future expansion

The final installation should explicitly document mount points, device identifiers, filesystem types, and redundancy.

No proposed `/home` layout should be marked complete until verified on the actual system.

---

## 15. Western Digital 10TB Bulk Storage

The bulk-storage design uses two Western Digital 10TB hard drives.

The older master plan describes these drives as originating from a My Book Duo enclosure and being migrated to direct SATA operation.

### Intended Arrangement

| Property | Description |
|---|---|
| Drive quantity | 2 |
| Nominal individual capacity | 10TB |
| Target redundancy | RAID 1 |
| Nominal usable mirrored capacity | Approximately 10TB before overhead |
| Preferred connectivity | Direct SATA |
| Intended workloads | Large files, models, archives, and persistent data |

Recent workstation configuration work has also focused on Btrfs RAID1.

The historical storage plan and actual current filesystem state should be reconciled using a fresh read-only inspection before publishing an installed-filesystem claim.

### Btrfs RAID1

Btrfs RAID1 can maintain mirrored copies of data across two devices.

However, its data and metadata profiles must be checked separately.

A mounted Btrfs filesystem does not automatically prove that all content has two valid mirrored copies.

### Read-Only Storage Verification

```bash
lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS,MODEL

findmnt -t btrfs

sudo btrfs filesystem show

sudo btrfs filesystem usage /10TB

sudo btrfs device stats /10TB
```

The `/10TB` example assumes that mount point exists on the inspected host.

The resulting report should document:

- Actual member devices
- Filesystem UUID
- Data profile
- Metadata profile
- Device sizes
- Free and allocated space
- Recorded device errors
- Health and scrub status

### Migration Safety

A My Book Duo enclosure may use hardware-managed RAID or encryption.

Existing data may not remain directly readable after the drives are removed and connected through SATA.

Before migrating existing data:

- Record drive order and identity.
- Confirm drive health.
- Preserve an independent backup.
- Verify the backup can be restored.
- Document the current enclosure configuration.
- Avoid destructive formatting until data recovery is assured.

### Backup Principle

**RAID is redundancy, not backup.**

Mirroring can protect against certain device failures but does not protect against accidental deletion, corruption propagated to both copies, malicious modification, theft, or catastrophic hardware loss.

An independent backup and tested restoration procedure remain necessary.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 16. Power Supply Architecture

The planned four-V100 system requires substantially more power than a conventional desktop.

The earlier hardware plan proposes two 1000W power supplies.

### Proposed Configuration

| Component | Planning Direction |
|---|---|
| Main power architecture | Dual PSU |
| Nominal PSU rating | 1000W each |
| Total nominal nameplate ratings | 2000W |
| Candidate model | Corsair RM1000x |
| Coordination | Add2PSU or equivalent, subject to verification |
| Operating state | Final electrical design not qualified |

Two 1000W supplies do not automatically provide a safe interchangeable 2000W power pool.

Each connected device must receive appropriate power from a defined and compatible source.

### Preliminary Power Budget

| Component | Reference Power |
|---|---:|
| Four V100 PCIe cards | Up to 1000W combined reference |
| Intel i9-12900K | Up to 241W maximum turbo power reference |
| **Subtotal** | **Approximately 1241W** |
| Display GPU | Additional |
| Motherboard and RAM | Additional |
| Storage devices | Additional |
| Cooling and fans | Additional |
| Controllers and peripherals | Additional |
| Transient headroom | Required |

These numbers are planning references rather than measured simultaneous operating consumption.

### Power Distribution Requirements

The final electrical design must define:

- Which PSU powers each major device
- Required connector types and current ratings
- Safe startup and shutdown sequencing
- Power-supply compatibility
- Grounding and common-reference requirements
- GPU auxiliary power wiring
- Cable and connector limits
- Transient-load headroom
- Overcurrent protection
- Emergency cutoff behavior
- Mains-loss recovery

High-current GPU connectors must be identified using the actual card and PSU documentation. Connector shapes alone do not prove electrical pinout compatibility.

### Electrical Safety

Power-distribution changes should be reviewed and tested before high-load operation.

The complete system must not rely solely on a software shutdown command to protect against electrical faults.

---

## 17. Cooling and Thermal Management

Thermal engineering is a critical requirement for the V4 computing platform.

This is especially important because the Tesla V100 PCIe is a high-power accelerator whose reference configuration uses passive server-class cooling.

### Air Cooling — Current Bring-Up Direction

Conventional air cooling remains the documented initial approach.

Passive V100 heatsinks are designed to receive directed airflow from an appropriate cooling system.

They must not be assumed to operate safely with ordinary open-case ambient airflow.

### Cooling Requirements

A complete design must account for:

- CPU cooling
- GPU heatsink airflow
- Intake and exhaust locations
- Chassis airflow restrictions
- Heat recirculation
- GPU spacing
- Fan or blower capacity
- Storage temperatures
- Power supply ventilation
- Ambient room conditions
- Thermal monitoring and protective shutdown

### Important Recorded Observation

The November 11, 2026 V100 driver baseline records a GPU temperature of **86°C** during a snapshot that showed no listed active GPU workload.

That observation warrants further investigation.

It does not, by itself, establish whether the cause was airflow, a transient condition, monitoring behavior, or another issue.

However, sustained operation should not be considered thermally qualified until temperatures and throttling behavior are measured under controlled conditions.

### Thermal Verification

```bash
nvidia-smi --query-gpu=\
name,temperature.gpu,power.draw,utilization.gpu,clocks.sm \
--format=csv

sensors
```

GPU temperature and cooling response should be monitored during a representative workload.

Testing must be stopped if unsafe temperatures, unexpected throttling, fan failures, or other protective conditions are observed.

### External Liquid-Cooling Concept

The project also includes a future external heat-exchange concept.

A separate structure beside the house has been identified for possible cooling infrastructure.

The envisioned system may eventually use:

- External heat exchange
- A liquid-cooling loop
- Reservoir capacity
- Dedicated circulation equipment
- Controlled thermal monitoring

The external installation is paused rather than abandoned.

A future system must account for coolant compatibility, condensation, freezing, leaks, pump failure, electrical isolation, and seasonal temperature differences.

It should not be deployed until engineering and safety validation establish its suitability.

---

## 18. Animatronic Head

Huey's physical identity is closely associated with its modified monkey head.

The hardware originates from two 2005 WowWee animatronic units.

### First Unit

The original unit was modified by removing the rubber exterior, exposing and simplifying the mechanical structure, and applying a metallic-silver finish.

This head became the recognizable appearance of Huey V1 through V3.

### Second Unit

The second unit provides additional mechanical and structural components for reconstruction.

### V4 Hybrid Head

The documented V4 objective is to combine useful parts from both units into one functional head.

Desired characteristics include:

- Retained original mechanisms where practical
- At least basic mouth movement
- A structurally sound mounting system
- Accessible mechanical parts
- Modern low-level control
- Safe operating limits
- Potentially detachable mounting

### Control Architecture

Arduino-class microcontrollers are the preferred direction for bridging higher-level software and low-level animatronics.

A typical intended command sequence is:

```text
HueyOS
   |
   v
Validated Movement Request
   |
   v
Hardware Control Interface
   |
   v
Arduino-Class Controller
   |
   v
Motor / Actuator Driver
   |
   v
Animatronic Mechanism
```

Feedback and safety monitoring should operate independently of language-model inference.

The final controller, motor drivers, limits, and power arrangement remain subject to mechanical and electrical validation.

---

## 19. Sensors, Cameras, and Perception

Huey's long-term design requires input from the physical environment.

Candidate components include:

| Sensor Type | Potential Role |
|---|---|
| Cameras | Visual perception and image capture |
| Microphones | Voice input and acoustic sensing |
| Temperature sensors | Thermal monitoring |
| Fan tachometers | Cooling diagnostics |
| Electrical sensors | Voltage and current monitoring |
| Position feedback | Actuator state and mechanical limits |
| Buttons and switches | Local control and physical input |
| Environmental sensors | Temperature, humidity, and other measurements |

The exact installed sensor inventory has not been established as a completed V4 system.

### Sensor Integration

The software architecture includes hardware-interface and sensor-management code.

A complete sensor path should provide:

1. Device identification
2. Validated driver or controller communication
3. Timestamped measurements
4. Error and disconnection handling
5. Appropriate access permissions
6. Logging and retention
7. Safety-related escalation where required

A software sensor plugin does not prove that the corresponding physical device is installed.

[[Explore Hardware Interfaces](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware-Interfaces)](Hardware-Interfaces)

---

## 20. Future Animatronic Arm and Peripherals

An animatronic hand or arm remains a future experimental peripheral.

The concept has been associated with Arduino-class control and possible camera mounting.

It is not a mandatory part of the first V4 bring-up.

Future development should evaluate:

- Mechanical mounting
- Structural load
- Motion range
- Motor and driver selection
- Power consumption
- Position sensing
- Travel limits
- Collision avoidance
- Emergency stop behavior

The purpose is to explore additional physical interaction capabilities without unnecessarily complicating the initial system.

---

## 21. External Controllers — HueyNexusController

The project includes a separate **HueyNexusController** hardware subproject.

Its purpose is to repurpose older Google Nexus phones and tablets as dedicated Huey control surfaces.

### Supported Design Targets

| Device | Platform | Intended Role |
|---|---|---|
| Nexus 5 | `hammerhead` | Pocketable handheld controller |
| Nexus 7 (2012 Wi-Fi) | `grouper` | Tablet controller |
| Nexus 7 (2012 mobile) | `tilapia` | Mobile-connected tablet |
| Nexus 7 (2013 Wi-Fi) | `flo` | Higher-resolution tablet interface |
| Nexus 7 (2013 LTE) | `deb` | LTE-capable tablet controller |

These models are maintained design targets within the controller documentation.

Native Debian boot and complete hardware support must still be qualified separately for each device variant.

### Operating-System Direction

The preferred target is native Debian with an appropriate touch-oriented interface.

LineageOS remains a fallback when native Debian cannot provide reliable support for the selected hardware.

### Controller Responsibilities

An approved controller may eventually provide:

- Touchscreen command entry
- Voice input
- Operational status
- Notifications
- Response history
- Diagnostics
- Safe-state requests
- Approved shutdown and recovery controls

The intended communication path uses authenticated HIMS-based interfaces.

### Authority Boundary

A controller is an operator interface, not a separate Huey node.

Successful message delivery must not automatically authorize hardware actuation or privileged operations.

The controller should remain replaceable without compromising Huey's persistent identity or memory.

[[Read the HueyNexusController Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/huey-nexus-controller.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/huey-nexus-controller.md)

---

## 22. LabTech — External Development Hardware

The Monkey-Head-Project uses additional computers and devices for development, testing, maintenance, and recovery.

These systems are collectively described as **LabTech**.

Examples include:

- Portable development computers
- The ASUS BR1100FKA-based Briefcase terminal
- Lenovo Legion Go support hardware
- Independent diagnostic systems
- Recovery and maintenance workstations
- Storage and backup equipment

LabTech devices support Huey's development but do not automatically become part of Huey's operational identity.

### Briefcase

The ASUS BR1100FKA-based Briefcase system is intended for terminal and remote-interface duties.

It provides a portable means of interacting with project software and development infrastructure.

Its Debian-based environment is separate from Huey's primary computing platform.

### Separation of Authority

LabTech systems may perform approved maintenance operations, but they should not receive unrestricted memory, governance, or hardware-control permissions merely because they are connected to the same network.

---

## 23. Linux Kernel and Driver Integration

Huey's hardware architecture depends on reliable Linux kernel and driver support.

### Current Platform

The primary workstation runs Debian Forky with the AMD and NVIDIA graphics stacks serving distinct functions.

| Component | Driver or Software |
|---|---|
| AMD RX 570 | `amdgpu` |
| NVIDIA V100 | Proprietary NVIDIA R580 |
| Local AI | CUDA-compatible software stack |
| Desktop | GNOME / Wayland |
| Kernel modules | Debian kernel and matching out-of-tree modules |

### Custom Kernel Builder

The repository includes the HueyOS Custom Kernel Builder.

Its purpose is to develop reproducible Debian-compatible kernel packages and matching driver artifacts.

The framework distinguishes:

- Kernel image
- Kernel headers
- In-tree Linux drivers
- NVIDIA proprietary modules
- Initramfs
- Signing status
- Verification manifests

### Important Driver Limitation

The Tesla V100 uses the Volta architecture.

It requires a compatible proprietary NVIDIA kernel-module path.

The newer NVIDIA open GPU kernel modules are not interchangeable with the proprietary driver required for Volta.

### Kernel Safety

The kernel-building framework is designed to keep building and verification separate from deployment.

It does not automatically install a new kernel or reboot the computer.

Kernel deployment must preserve:

- A known-good boot option
- Matching driver modules
- Working display output
- Valid storage drivers
- CUDA compatibility
- Recovery access
- Explicit operator authorization

[[Read Kernel Builder Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)

[[Explore Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development)

---

## 24. Hardware Monitoring and Diagnostics

Hardware monitoring is necessary for both development and normal operation.

### General System Information

```bash
uname -r

cat /etc/os-release

lscpu

free -h

lsblk

lspci -nnk
```

### NVIDIA GPU Diagnostics

```bash
nvidia-smi

nvidia-smi -L

nvidia-smi topo -m
```

### Storage Diagnostics

```bash
lsblk -f

findmnt

sudo smartctl -H /dev/sdX
```

Replace `/dev/sdX` with the actual device being examined.

Prefer stable device identifiers when tracking hardware over time.

### Thermal Monitoring

```bash
sensors

nvidia-smi --query-gpu=\
temperature.gpu,power.draw,utilization.gpu \
--format=csv
```

### Monitoring Objectives

Future monitoring should support:

- GPU temperature and utilization
- CPU temperature and load
- Memory consumption
- Disk usage and errors
- Cooling state
- Power availability
- Peripheral connectivity
- Hardware controller health
- System fault history
- Emergency events

Where hardware safety is concerned, monitoring and protective actions must not depend solely on a running LLM.

---

## 25. Hardware Safety and Recovery

Huey's long-term operation requires physical safeguards independent of higher-level AI software.

### Safety Requirements

The system should provide or eventually implement:

- Accessible emergency cutoff
- Safe actuator defaults
- Thermal shutdown protection
- Power-failure handling
- Controlled startup and shutdown
- Device disconnection detection
- Fault logging
- Hardware watchdogs
- Operator-visible alerts
- Recovery and maintenance procedures

### Independent Safety Control

The intended protection hierarchy is:

```text
          HARDWARE CONDITION
                  |
                  v
        Independent Monitoring
                  |
                  v
          Safety Evaluation
                  |
           +------+------+
           |             |
        Normal         Fault
           |             |
           v             v
      Continue      Protective Action
                         |
                         v
                   Log and Alert
                         |
                         v
                Authorized Recovery
```

A physical emergency must be handled according to the actual hazard and tested controls.

It must not wait for a scheduled AI inference cycle, governance ballot, or constitutional ruling.

### Emergency Severity Research

The proposed HueyOS governance design also describes Yellow, Orange, and Red emergency categories.

These are currently research-level classifications.

They do not replace tested electrical protection, thermal controls, physical interlocks, or emergency shutdown equipment.

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 26. Hardware Validation Roadmap

The following milestones provide a structured path toward qualifying the complete V4 hardware system.

### Phase 1 — Workstation Baseline

- Verify the CPU and motherboard.
- Record installed RAM and storage.
- Confirm Debian kernel and driver versions.
- Verify the AMD display path.
- Confirm NVIDIA V100 CUDA operation.
- Measure thermal behavior.
- Preserve working recovery options.

### Phase 2 — Storage Qualification

- Record all physical storage devices.
- Verify filesystems and redundancy profiles.
- Confirm drive-health reporting.
- Perform controlled integrity checks.
- Establish and test independent backups.
- Document recovery procedures.

### Phase 3 — Physical V4 Assembly

- Finish the base and chassis structure.
- Verify mechanical stability.
- Complete safe cable routing.
- Integrate the audio system.
- Complete the hybrid animatronic head.
- Validate mounting and movement.
- Establish physical safety controls.

### Phase 4 — Accelerator Expansion

- Confirm the complete GPU procurement list.
- Verify the physical V100 variants.
- Validate the PCIe topology.
- Qualify power and cooling.
- Confirm driver compatibility.
- Measure individual GPU performance.
- Test multi-GPU inference.
- Record sustained-load stability.

### Phase 5 — Hardware and HueyOS Integration

- Connect approved sensors and controllers.
- Validate hardware command boundaries.
- Integrate resource monitoring.
- Implement tested safe-state behavior.
- Validate operator interfaces.
- Exercise controlled recovery.

### Phase 6 — Advanced Computing Research

- Evaluate District-level resource allocation.
- Benchmark collective versus independent execution.
- Validate scheduling and synchronization costs.
- Test failure isolation.
- Evaluate long-term memory and storage requirements.
- Measure performance and reliability over repeated runs.

Hardware acceptance requires measured results and appropriate evidence.

Proposed capabilities must not be marked complete solely because software modules or configuration files exist.

---

## 27. Current Hardware Status Summary

The following summary combines the documented V4 architecture with the November 2026 workstation verification records.

| Hardware Area | Status |
|---|---|
| Intel Core i9-12900K | Verified development platform |
| ASUS TUF Z790-Plus WiFi | Verified development platform |
| Debian Forky workstation | Operational development environment |
| AMD RX 570 8GB | Verified display GPU |
| Tesla V100 PCIe 32GB | Verified single-card compute GPU |
| NVIDIA 580.196.07 | Verified driver baseline |
| Ollama / PyGPT / ComfyUI GPU use | Demonstrated in local experiments |
| Four Tesla V100 cards | Expansion target |
| Five-device PCIe topology | Requires validation |
| Dual 1000W power design | Planned; final allocation unresolved |
| Directed V100 cooling | Additional qualification required |
| Four-Optane RAID10 system volume | Proposed configuration |
| Two 10TB bulk drives | Hardware identified; live RAID/filesystem status requires current verification |
| V4 wooden base and chassis | Under construction / integration |
| Four-speaker system | Documented; amplifier tested |
| Hybrid WowWee V4 head | Rebuild and mounting status requires re-verification |
| Arduino-class head control | Planned integration |
| Animatronic arm | Future experiment |
| External liquid-cooling infrastructure | Future / paused |
| Nexus controller family | Maintained subproject direction |

**Last detailed physical V4 inventory:** September 30, 2026  
**Verified V100 driver evidence:** November 11, 2026  
**Wiki hardware review:** November 12, 2026

This is a documentation baseline, not a fresh automated physical inventory.

---

## 28. Related Documentation

| Document | Purpose |
|---|---|
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | Relationship between Brain, Body, and Farm |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Runtime software and AI services |
| [[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing) | Multi-GPU experiments and resource allocation |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain) | GPU scheduling and monitoring |
| [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | Persistent storage and collective records |
| [[Hardware Interfaces](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware-Interfaces)](Hardware-Interfaces) | Sensors, microcontrollers, and actuation |
| [[Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development) | Linux kernel and driver management |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Protective boundaries and recovery |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Planned engineering milestones |

### Repository References

- [[Main README](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md)
- [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)
- [[V100 Driver Baseline](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md)
- [[HueyNexusController](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/huey-nexus-controller.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/huey-nexus-controller.md)
- [[Kernel Builder](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)

Some Wiki links will become available as their corresponding pages are created.

---

## 29. Conclusion

Huey's hardware is designed to support more than conventional desktop computing.

The objective is to create a physical platform capable of combining robotics, local artificial intelligence, expandable GPU computation, persistent data, and safe interaction with the surrounding environment.

The current i9/V100 workstation provides an increasingly capable development foundation.

Huey V4 brings that computing architecture into a physical structure built from earlier generations, salvaged materials, and carefully selected modern components.

The proposed four-V100 accelerator configuration represents a major future expansion, but its performance and physical feasibility must be established through engineering validation.

Above all, Huey's hardware should remain understandable, repairable, expandable, and capable of supporting continued experimentation.

The Monkey-Head-Project does not treat older technology as obsolete simply because something newer is available.

Instead, it seeks new uses for existing hardware while building toward capabilities that were previously impractical.

**The goal is not merely to build a more powerful computer. It is to give Huey a dependable physical foundation on which increasingly capable intelligence can operate.**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Hardware documentation review: November 12, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Next: Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack)