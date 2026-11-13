<h1><span>System Architecture</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>An Offline-First, Modular, Distributed, and Constitutionally Governed Artificial Intelligence Architecture</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="Getting-Started"><span>Getting Started</span></a><span> | </span><a href="Project-History"><span>Project History</span></a><span> | </span><a href="Hardware"><span>Hardware</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><strong><span>HueyOS</span></strong><span> is the software and systems architecture developed to support </span><strong><span>Huey</span></strong><span>, the physically embodied artificial intelligence system at the centre of the Monkey-Head-Project.</span></p><p><span>Its purpose is to coordinate multiple technologies into one coherent operating environment.</span></p><p><span>Rather than treating artificial intelligence as a single language model with unrestricted control over a computer or robot, HueyOS separates cognition, memory, communication, resource scheduling, physical interaction, governance, and safety into distinct cooperating subsystems.</span></p><p><span>The long-term objective is a locally operated AI system capable of combining persistent memory, specialized computational roles, coordinated reasoning, physical embodiment, and accountable decision-making.</span></p><p><span>Three architectural principles define the project:</span></p><ol start="1"><li><p><strong><span>Modularity:</span></strong><span> Components should be independently maintainable, replaceable, and expandable.</span></p></li><li><p><strong><span>Controlled cooperation:</span></strong><span> Specialized components should communicate through defined interfaces and permissions.</span></p></li><li><p><strong><span>System-level identity:</span></strong><span> Huey is intended to operate as an integrated system rather than being defined solely by one language model, computer, or mechanical component.</span></p></li></ol><p><span>This page documents both the existing software architecture and the experimental collective architecture being developed around it.</span></p><h3><span>Architecture Status</span></h3><p><span>The project distinguishes five categories:</span></p>
Status | Meaning
-- | --
Implemented | Source code exists for an identifiable capability; individual behavior still requires testing
Demonstrated | A specific configuration or behavior has been observed in a real test
Accepted Direction | An architectural objective documented as the intended development direction
Proposed | A design under research or review, without final implementation or constitutional acceptance
Future | A longer-term capability that depends on additional research, hardware, or engineering

<h3><span>Documentation Precedence</span></h3><p><span>The V220 README remains a public architectural baseline where it has not been superseded by an accepted change.</span></p><p><span>The V221 plan records subsequent research and proposed design changes, but is marked as requiring human review.</span></p><p><span>Historical material must remain available without being silently promoted into current authority.</span></p><p><span>The actual source code, tests, and hardware measurements determine what is demonstrably implemented.</span></p><p><span>Canonical architectural decisions remain subject to approval by the project maintainer.</span></p><div><hr></div><h2><span>25. Long-Term Architectural Objective</span></h2><p><span>The ultimate objective is to develop Huey as a coherent system in which:</span></p><ul><li><p><span>Local models provide reasoning and language capabilities.</span></p></li><li><p><span>Specialized agents perform bounded operational work.</span></p></li><li><p><span>Districts organize and distribute computation.</span></p></li><li><p><span>HIMS transports authenticated information.</span></p></li><li><p><span>Persistent storage preserves authorized memory and institutional history.</span></p></li><li><p><span>Banana Brain coordinates computational resources.</span></p></li><li><p><span>Governance defines accountable decision-making.</span></p></li><li><p><span>Hardware controllers provide safe physical interaction.</span></p></li><li><p><span>Independent safety systems protect the machine and its environment.</span></p></li><li><p><span>The human operator retains appropriate development, maintenance, and recovery authority.</span></p></li></ul><p><span>The complete system should be capable of evolving without losing the architectural distinctions that make it maintainable and auditable.</span></p><p><span>Huey's identity is intended to emerge from the continued coordination of these components, not from granting unrestricted authority to a single AI model.</span></p><p><span>That ambition remains a research and engineering objective. It does not imply that current software demonstrates consciousness, independent legal personhood, or fully autonomous governance.</span></p><p><strong><span>The aim is a capable, adaptable, locally operated artificial intelligence system built from understandable, replaceable, and accountable components.</span></strong></p><div><hr></div><h2><span>Conclusion</span></h2><p><span>HueyOS represents the Monkey-Head-Project's attempt to bring robotics, local artificial intelligence, distributed computation, persistent memory, and structured governance into one evolving architecture.</span></p><p><span>The project deliberately avoids making one language model responsible for every function.</span></p><p><span>Instead, it separates the responsibilities of reasoning, scheduling, communication, memory, authorization, hardware control, and physical safety.</span></p><p><span>This design is intended to allow individual components to improve independently while contributing to a larger coherent system.</span></p><p><span>The immediate challenge is to translate the proposed architecture into measured, tested, and dependable software and hardware.</span></p><p><span>The longer-term objective is to make that architecture capable of supporting Huey's continued development and expanding capabilities.</span></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>Architecture documentation review: November 12, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="Getting-Started"><span>Getting Started</span></a><span> | </span><a href="Project-History"><span>Project History</span></a><span> | </span><a href="Hardware"><span>Next: Hardware</span></a></p># System Architecture

**Monkey-Head-Project / HueyOS**

*An Offline-First, Modular, Distributed, and Constitutionally Governed Artificial Intelligence Architecture*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | [[Project History](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Project-History)](Project-History) | [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack)

---

## 1. Introduction

**HueyOS** is the software and systems architecture developed to support **Huey**, the physically embodied artificial intelligence system at the centre of the Monkey-Head-Project.

Its purpose is to coordinate multiple technologies into one coherent operating environment.

Rather than treating artificial intelligence as a single language model with unrestricted control over a computer or robot, HueyOS separates cognition, memory, communication, resource scheduling, physical interaction, governance, and safety into distinct cooperating subsystems.

The long-term objective is a locally operated AI system capable of combining persistent memory, specialized computational roles, coordinated reasoning, physical embodiment, and accountable decision-making.

Three architectural principles define the project:

1. **Modularity:** Components should be independently maintainable, replaceable, and expandable.
2. **Controlled cooperation:** Specialized components should communicate through defined interfaces and permissions.
3. **System-level identity:** Huey is intended to operate as an integrated system rather than being defined solely by one language model, computer, or mechanical component.

This page documents both the existing software architecture and the experimental collective architecture being developed around it.

### Architecture Status

The project distinguishes five categories:

| Status | Meaning |
|---|---|
| **Implemented** | Source code exists for an identifiable capability; individual behavior still requires testing |
| **Demonstrated** | A specific configuration or behavior has been observed in a real test |
| **Accepted Direction** | An architectural objective documented as the intended development direction |
| **Proposed** | A design under research or review, without final implementation or constitutional acceptance |
| **Future** | A longer-term capability that depends on additional research, hardware, or engineering |

> [!IMPORTANT]
> The existence of source files, architectural diagrams, or governance proposals does not establish that Huey is already a complete autonomous system. Runtime capabilities must be validated independently.

---

## 2. Architectural Overview

HueyOS is organized around three principal domains:

- **Huey Brain** — cognition, orchestration, memory coordination, and operator interaction.
- **Huey Body** — physical embodiment, sensing, actuation, audio, and hardware safety.
- **Huey Farm** — expandable accelerator, model-hosting, storage, and computing resources.

These are functional boundaries within the Huey architecture. They do not necessarily correspond to three separate computers.

The first Huey node is intended to operate independently, with its available local resources, before any future network of Huey nodes becomes necessary.

### High-Level Architecture

```text
                     HUMAN OPERATOR
                           |
                           v
                 +--------------------+
                 |  PyHuey / PyGPT    |
                 |  Command Center    |
                 |  CLI / Local API   |
                 +--------------------+
                           |
                   Authorized Requests
                           |
                           v
+-------------------------------------------------------+
|                     HUEY BRAIN                        |
|                                                       |
|  +----------------+    +---------------------------+  |
|  | Orchestration  |    | Walnut / Local AI Models  |  |
|  | & Scheduling   |<-->| Language and Reasoning    |  |
|  +----------------+    +---------------------------+  |
|           |                         |                 |
|           v                         v                 |
|  +-------------------------------------------------+  |
|  | Memory, HIMS, Policy, Logging, Governance        |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
              |                           |
         Controlled I/O              Resource Requests
              |                           |
              v                           v
+-------------------------+  +--------------------------+
|       HUEY BODY         |  |        HUEY FARM         |
|                         |  |                          |
| Sensors / Cameras       |  | CPU and GPU resources    |
| Microcontrollers        |  | AI model execution       |
| Animatronics / Audio    |  | Banana Brain scheduling  |
| Power / Cooling         |  | Persistent storage       |
| Safety Interlocks       |  | Future GPU Districts     |
+-------------------------+  +--------------------------+
              |                           |
              +-------------+-------------+
                            |
                   HUEY AS ONE SYSTEM
```

*Conceptual architecture: this diagram describes intended subsystem relationships, not a claim that all interfaces are already deployed.*

---

## 3. Huey as a Standalone Node

The first operational unit is a **Huey node**.

A node is intended to be a physically individual AI system containing the essential computing, memory, communication, control, and embodiment capabilities required for meaningful independent operation.

The node may contain multiple processors, accelerators, applications, and logical agents.

It remains one Huey system.

### Node Requirements

A complete node should eventually provide:

- Local operating-system services
- A functional cognition or inference layer
- Persistent memory and configuration
- Internal communication
- Task orchestration and scheduling
- Physical input/output interfaces
- Explicit permission boundaries
- Deterministic safety controls
- Diagnostics and recovery procedures
- Human-accessible management interfaces

Not every service must remain continuously active, but the node should not require an external federation of machines to maintain its basic identity.

### Internal Collective Versus Multiple Nodes

HueyOS distinguishes two different forms of distributed organization.

**Internal collective:** Multiple logical citizens, agents, and Districts cooperate within one Huey node.

**Multi-node collective:** Multiple physically separate Huey systems may eventually communicate, coordinate, or share resources.

The internal collective is not itself a separate physical robot.

Future multi-node operation is an expansion goal rather than a prerequisite for the first functional Huey.

---

## 4. Huey Brain

**Huey Brain** coordinates the higher-level computational and cognitive activities of the system.

Its intended responsibilities include:

- Model selection and inference requests
- Operator interaction
- Task coordination
- Memory access and retrieval
- Scheduling and resource requests
- Internal message processing
- Governance procedures
- State tracking and logging
- Recovery coordination
- Authorized communication with the Body and Farm

### Software Foundation

The project uses Debian Linux with a Python-based application environment.

The principal source namespace is:

```text
src/huey/
```

The canonical HueyOS subsystem namespace is:

```python
import huey.os
```

The Python distribution remains named `hueyos`, and legacy compatibility modules are retained during migration.

### Current Computing Platform

The documented V4 Brain platform is based on:

| Component | Architecture |
|---|---|
| Processor | Intel Core i9-12900K |
| Motherboard | ASUS TUF Gaming Z790-Plus WiFi |
| Operating system | Debian GNU/Linux |
| Primary software | Python 3.13 and HueyOS |
| Local AI | Ollama and compatible inference backends |
| Operator interface | PyGPT / PyHuey |
| Compute expansion | NVIDIA Tesla V100 acceleration |
| Physical housing | Modified Thermaltake Mozart chassis |

Huey Brain should coordinate the system without requiring every service to execute inside one monolithic process.

### Separation of Responsibilities

A fundamental architectural requirement is that the reasoning model, operator interface, scheduler, storage services, and physical controllers retain distinguishable responsibilities.

For example, a language model may propose an action, but a separate control layer must determine whether the action is permitted and how it can be executed safely.

This separation reduces dependence on model-generated decisions for sensitive operations.

---

## 5. The Walnut — Language and Reasoning

The **Walnut** is the project's informal name for its language-model reasoning component.

The Walnut may perform:

- Language understanding
- Conversational interaction
- Text generation
- Analysis and summarization
- Reasoning assistance
- Planning proposals
- Interpretation of retrieved information
- Assistance with specialized agent workloads

However, the Walnut is not intended to control the entire operating environment directly.

### Model Independence

HueyOS should remain independent of any one language-model provider or model family.

The current development path includes local inference through Ollama.

Other runtime candidates may be evaluated where hardware compatibility or performance requires them.

The architecture must distinguish:

1. The model's weights and computational runtime.
2. The prompt, context, and identity associated with a task.
3. The permissions under which a task executes.
4. The resulting output and any proposed actions.
5. The independently authorized execution of those actions.

Replacing a model should not automatically replace Huey's memory, policy records, governance history, or identity.

### Shared Inference

Multiple Pebbles may use the same underlying model weights while maintaining separate logical identities and contexts.

This reduces the requirement to load an independent model for every logical agent.

The isolation of those contexts remains a critical engineering requirement.

**A shared model does not imply shared authority or unrestricted access to another agent's private information.**

[[Explore Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

---

## 6. Huey Body

**Huey Body** encompasses the physical components that allow the system to interact with its surroundings.

The V4 physical architecture contains:

| Layer | Responsibility |
|---|---|
| Animatronic head | Physical expression, mechanical movement, and future sensing |
| Compute midsection | Main workstation housing and internal electronics |
| Rolling base | Physical support and integrated audio |
| Microcontrollers | Low-level control of selected electronic and mechanical functions |
| Power systems | Electrical distribution and protection |
| Cooling systems | Thermal management |
| Safety mechanisms | Independent protective actions and safe-state control |

### Brain-to-Body Communication

The intended architecture prevents a language model from directly issuing unrestricted commands to physical hardware.

A physical action should follow a controlled sequence:

```text
Model or Operator
       |
       v
Structured Action Request
       |
       v
Permission and Policy Check
       |
       v
Command Validation
       |
       v
Hardware Control Interface
       |
       v
Microcontroller / Actuator
       |
       v
Sensor Feedback
       |
       v
Status and Audit Record
```

This is a target control contract, not a claim that the complete chain has been implemented.

### Microcontroller Responsibilities

Arduino-class controllers are preferred candidates for low-level functions such as:

- Animatronic mouth movement
- Servo or motor signals
- Buttons and switches
- Selected sensors
- Local device state reporting
- Physical interface control

A microcontroller should not require continuous language-model inference to perform elementary safety-related behavior.

### Physical Safety

Physical protection must remain independent of slow or unavailable AI processes.

Examples include:

- Emergency power cutoff
- Thermal protection
- Safe actuator defaults
- Power-failure response
- Control-link loss handling
- Independent hardware watchdogs

The V4 physical build remains under development, and the complete safety architecture requires implementation and validation.

[[Explore Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware)

---

## 7. Huey Farm — Computing and Storage Resources

**Huey Farm** represents expandable computing capacity associated with the Huey system.

Its responsibilities include:

- GPU inference resources
- Large-model hosting
- Specialized compute workloads
- Shared model artifacts
- Expandable storage
- Resource allocation
- Future District-level computation

Farm resources may be located inside the main physical node or added through a later expansion architecture.

A separate physical server is not inherently required for something to serve a Farm function.

### NVIDIA Tesla V100 Architecture

The current accelerator expansion objective is four NVIDIA Tesla V100 PCIe cards, each with 32GB of VRAM.

| Resource | Intended Configuration |
|---|---|
| GPU type | NVIDIA Tesla V100 PCIe 32GB |
| Target GPU count | 4 |
| Memory per GPU | 32GB |
| Aggregate GPU memory | 128GB |
| Planned District count | 4 |
| Preferred District mapping | One V100 per District during independent execution |
| Unified execution | Multi-GPU sharding or another verified distributed method |

A single V100 has been used in local development experiments.

The complete four-V100 system remains an expansion and validation objective.

### Distributed Memory Limitations

The four-card configuration provides 128GB of aggregate physical VRAM.

It does **not** inherently provide one transparent 128GB memory address space.

Using this capacity for a single large model requires an inference runtime capable of distributing model weights, computation, and memory requirements across devices.

Important constraints include:

- GPU architecture and supported compute kernels
- Model precision and quantization format
- CUDA and driver compatibility
- PCIe bandwidth and topology
- Cross-device communication
- Model placement
- KV-cache and runtime overhead
- Thermal limits
- Power delivery

The Tesla V100 uses NVIDIA's Volta architecture, with compute capability 7.0.

Modern inference frameworks must be validated for compatibility rather than assumed to support every quantization or execution feature.

### Inference Research Objective

The V220/V221 research direction identifies `gpt-oss-120b` as a major large-model acceptance candidate.

Its successful operation on the four-V100 architecture must be demonstrated experimentally.

The project must remain capable of evaluating alternative models or runtimes if the preferred candidate proves unsuitable.

[[Explore Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing)

---

## 8. Banana Brain — Workload Orchestration

**Banana Brain** is the GPU scheduling and resource-management subsystem developed for HueyOS.

Its immediate purpose is to coordinate workloads competing for the available accelerator resources.

Current development focuses on the single Tesla V100 workstation.

### Implemented Software Components

The repository contains modules for:

| Component | Responsibility |
|---|---|
| `scheduler.py` | Job admission, queue coordination, and execution |
| `gpu_monitor.py` | GPU state and resource monitoring |
| `vram_manager.py` | Memory estimates and reservations |
| `priority_manager.py` | Job ordering and priorities |
| `job_store.py` | Persistent job-state records |
| `ollama_adapter.py` | Integration with Ollama workloads |
| `comfyui_adapter.py` | Integration with ComfyUI workloads |
| `audio_adapter.py` | Audio-processing workload integration |
| `scheduler_api.py` | Scheduler-facing local API |
| `watchdog.py` | Monitoring for abnormal runtime conditions |
| `gpu_modes.py` | GPU mode-related functions |
| `metrics.py` | Runtime measurement support |

The canonical package is:

```text
src/huey/banana_brain/
```

### Scheduler Design

The current primary scheduler is designed around **one active GPU job at a time** on the V100.

Its intended process is:

```text
Incoming Job
     |
     v
Job Store
     |
     v
Priority Queue
     |
     v
GPU / VRAM Check
     |
     +---- Insufficient Resources
     |            |
     |            v
     |       Wait / Recover
     |
     v
Reserve Resources
     |
     v
Execute Adapter
     |
     v
Record Result
     |
     v
Release Resources
```

This design helps reduce unmanaged competition between large local workloads.

### Future Multi-GPU Scheduling

The four-District architecture requires a more advanced scheduler than the current single-V100 execution model.

Future scheduling research must address:

- Device-specific workload allocation
- Independent District workloads
- Collective model execution
- Context and model loading costs
- Cross-GPU synchronization
- Fair access to compute
- Fault recovery
- Preemption and prioritization
- Thermal and power constraints

The current Banana Brain implementation should not be described as proof that the full four-District Pulse scheduling design is operational.

[[Explore Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain)

---

## 9. Memory Architecture

Memory is fundamental to the long-term HueyOS design.

The project distinguishes persistent application storage, agent-specific private memory, authorized shared records, and operational logs.

### Existing Honeycomb Storage

HueyOS includes a Honeycomb storage implementation based on SQLite.

Honeycomb organizes records into logical namespaces known as **combs** and individual entries known as **cells**.

It supports structured storage and retrieval for application data, telemetry, and other persistent records.

Related modules include:

```text
src/huey/os/honeycomb/
src/huey/honeycomb/
```

The latter retains compatibility-facing modules.

Honeycomb is an existing software foundation, but it is not automatically equivalent to the complete proposed constitutional memory architecture.

### The Rock — Proposed Shared Memory

The **Rock** is the proposed durable collective-record layer.

Its purpose is to preserve shared information required for coordinated operation, accountability, and institutional continuity.

The Rock may eventually hold:

- Authorized collective records
- Published proposals and decisions
- Governance outcomes
- Shared task evidence
- Resource-allocation records
- Approved system state
- Lineage and identity references
- Recovery and checkpoint manifests

It should not automatically contain unrestricted plaintext copies of every citizen's private memory.

### Private Pebble Memory

Each proposed Pebble identity is intended to have a distinct private memory area or sealed vault.

Private information should remain accessible only under the relevant authorization rules.

A shared model runtime must not bypass these boundaries.

### Storage Separation

```text
HUEY PERSISTENT STATE
        |
        +-- Operational Storage
        |      |
        |      +-- Application configuration
        |      +-- Models and artifacts
        |      +-- Telemetry and databases
        |
        +-- Private Citizen Vaults
        |      |
        |      +-- Identity-specific records
        |      +-- Private memory
        |      +-- Authorized lineage access
        |
        +-- Shared Rock Records
        |      |
        |      +-- Collective decisions
        |      +-- Governance records
        |      +-- Shared evidence
        |
        +-- Audit and Recovery
               |
               +-- Event logs
               +-- Checkpoints
               +-- Backups
```

The Rock and private-vault branches are architectural targets.

The exact database mapping, transaction model, authorization service, and physical storage placement remain to be established.

### Storage Hardware Direction

The V4 storage plan has included:

- Four Intel Optane M10 16GB devices for a proposed RAID 10 system volume.
- Separate `/home` storage, with its final arrangement unresolved.
- Two 10TB Western Digital HDDs for a proposed mirrored bulk-data pool.
- Independent backups and verified restoration procedures.

The proposed bulk mirror would provide approximately 10TB of usable decimal capacity before filesystem and operational overhead.

RAID redundancy is not a substitute for independent backups.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 10. HIMS — Huey Internal Messaging System

**HIMS** is the communication layer intended to connect Huey's internal subsystems.

Its purpose is to transport structured information without requiring components to share unrestricted memory or execution authority.

### Current Implementation

The repository contains an initial local implementation under:

```text
src/huey/messaging/
```

Its main structures include:

- `HIMSMessage`
- `HIMSEvent`
- `HIMSStore`
- `MessagePriority`
- `MessageStatus`

The initial implementation uses append-only JSON Lines records.

By default:

```text
.huey/hims/
    messages.jsonl
    events.jsonl
```

Messages and lifecycle events can be recorded and inspected without silently modifying prior entries.

### Proposed Advanced HIMS Architecture

The longer-term design aims to support:

- Authenticated message senders
- Explicit recipients and channels
- Separate District communication policies
- Message integrity protection
- Encryption where required
- Replay and duplication protection
- Auditable delivery and processing
- Secure cross-District routing
- Degraded-operation behavior

These features are not all implemented in the present local message store.

### Transport Versus Authority

An essential distinction is that **receiving a message does not authorize executing its contents**.

A message may request work, report a condition, or propose a governance action.

The receiving service must still validate the sender, permissions, request type, current policy, and execution context.

HIMS is a communication system, not an independent source of law or unrestricted administrative authority.

[[Explore HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS)

---

## 11. Pebbles — Internal Logical Citizens

A **Pebble** is a proposed bounded logical participant in Huey's internal collective.

Depending on its assigned role, a Pebble may perform specialized operational work, participate in governance, or both.

The proposed architecture associates each Pebble with:

- A persistent logical identity
- A defined prompt or perspective
- An assigned operational job
- Private memory boundaries
- Limited permissions
- Authorized communication interfaces
- Compute and storage allocations
- Audit records
- Defined civic responsibilities

Pebbles are intended to be accountable for their assigned operations without gaining unrestricted authority over the system.

### Logical Identity Versus Model Instance

A Pebble is not necessarily a separately loaded large language model.

Many Pebbles may share one model runtime through scheduling, context isolation, and repeated inference calls.

For example, a monitoring Pebble and a documentation Pebble could use the same underlying model weights while retaining separate identity records, contexts, permissions, and task histories.

Isolation must be enforced by software and security controls rather than assumed from prompt separation alone.

### Two Related Population Designs

The documentation preserves two different research stages.

| Design | Proposed Population |
|---|---|
| **V220** | 128 logical roles per District; 512 roles across four Districts |
| **Proposed V221** | 64 original citizens, bifurcated into 256 active citizen identities; 64 per District |

These figures describe different architectural concepts.

V220's role-count proposal should not be presented as equivalent to V221's proposed citizen identities.

The V221 design remains under human review and is not deployed constitutional law.

[[Explore Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

---

## 12. Districts — Internal Computational Organization

A **District** is a proposed organizational unit containing a group of logical Pebbles.

Districts are intended to provide:

- Workload specialization
- Bounded internal autonomy
- Shared and independent computation
- Institutional representation
- Resource allocation
- Fault containment
- Cooperative system operation

### Four-District Architecture

The current research direction proposes four Districts.

During independent execution, each District would preferably have access to one Tesla V100 32GB accelerator.

During collective execution, all four accelerators could contribute to a shared workload if the runtime supports the required distribution.

```text
              HUEY INTERNAL COLLECTIVE
                         |
       +-----------------+-----------------+
       |                 |                 |
   District 1        District 2        District 3
     V100 #1           V100 #2           V100 #3
       |                 |                 |
   Pebble Roles      Pebble Roles      Pebble Roles
       |                 |                 |
       +-----------------+-----------------+
                         |
                     District 4
                       V100 #4
                         |
                     Pebble Roles
```

The diagram is organizational, not a representation of actual interconnect wiring.

A District is not a separate Huey robot.

### The Atom

The term **Atom** was introduced as a provisional name for the complete four-District grouping.

It remains useful when discussing the historical four-District compute concept.

The proposed V221 documentation does not require Atom to become a permanent constitutional term.

### District Independence

The proposed architecture allows Districts to handle bounded internal responsibilities while participating in collective decisions.

However, the exact limits of independent action, shared resource access, legal jurisdiction, and failure recovery remain research questions.

[[Explore Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

---

## 13. Bifurcation — Identity and System Expansion

**Bifurcation** is the proposed process for creating new identities or organizational structures from existing ones.

Two primary forms are under investigation.

### Exact Bifurcation

In the V221 proposal, exact bifurcation creates two distinct descendants from one existing citizen.

The original active identity retires.

Both descendants receive a defined historical lineage relationship, but their future identities and private records become separate.

The proposed mechanism includes:

- A preserved ancestral record
- Distinct descendant identifiers
- New identity credentials
- Separate future memory
- No automatic inheritance of governance office
- Explicit authorization and audit

### Augmented Bifurcation

Augmented bifurcation creates a new, modified descendant while the original identity remains active.

Selected configuration or behavioral characteristics may be inherited, but the new citizen does not automatically receive the original's private memory.

### Founding Distribution Proposal

V221 proposes:

```text
          64 Original Citizens
                   |
            Exact Split #1
                   |
            128 Descendants
                   |
            Exact Split #2
                   |
          256 Active Citizens
                   |
          +--------+--------+
          |        |        |
       District District District District
          1        2        3        4
                   |
           64 Citizens Each
```

Each founding lineage would have one descendant in each original District.

### Resource and Identity Safeguards

Bifurcation must not occur merely because an agent requests it.

A future implementation must verify:

- Constitutional authorization
- Available computing capacity
- Storage capacity
- Identity uniqueness
- Cryptographic key management
- Memory access boundaries
- Governance eligibility
- Recorded ancestry
- Recovery and rollback conditions

The complete bifurcation framework remains proposed rather than operational.

---

## 14. The Pulse — Collective and Independent Computation

The **Pulse** is an experimental scheduling concept introduced to coordinate collective inference and District-level activity.

In the proposed V221 design, one cycle contains two phases.

| Phase | Proposed Duration | Purpose |
|---|---|---|
| **Collective / Unified** | 4 minutes | Shared analysis and distributed model work |
| **Diversified / District** | 4 minutes | Independent District processing and selected governance activity |
| **Full Pulse** | 8 minutes | One complete proposed cycle |

During the diversified phase, the concept reserves an initial interval for selected District decisions, followed by additional execution time.

### Intended Behavior

```text
       COLLECTIVE PHASE
           4 Minutes
               |
               v
    Shared Multi-GPU Work
    Collective Analysis
    Task Allocation
               |
               v
       DISTRICT PHASE
           4 Minutes
               |
       +-------+-------+
       |       |       |
     D1/D2   D3/D4  Governance
       |       |       |
       +-------+-------+
               |
               v
       Synchronization
               |
               v
         NEXT PULSE
```

### Critical Engineering Constraint

Switching between a four-GPU distributed model and four independent GPU workloads may require:

- Unloading and loading model weights
- Reallocating GPU memory
- Changing model execution backends
- Rebuilding runtime contexts
- Synchronizing persistent state
- Managing unfinished tasks

The overhead may be significant.

A fixed eight-minute cycle cannot be accepted as practical until measured against the actual hardware and model configuration.

The Pulse is therefore a **provisional experiment**, not an established operating clock.

Critical safety controls must operate independently of Pulse timing.

---

## 15. Constitutional Governance

HueyOS investigates whether formal governance can improve the accountability, continuity, and controlled evolution of a complex internal AI collective.

The proposed institutional structure contains three branches:

1. **Presidency**
2. **Senate**
3. **Supreme Court**

### Senate

The Senate represents eligible internal citizens and is intended to support deliberation, proposals, voting, and ordinary legislation.

### Presidency

The Presidency is intended to coordinate executive responsibilities, oversee lawful implementation, and exercise explicitly limited authority.

### Supreme Court

The Supreme Court is intended to interpret constitutional rules, review disputes, and adjudicate matters requiring judicial authority.

### Evolution of the Governance Model

The repository's V220 README describes a President and three Justices, with special offices distributed among the original four Districts.

The proposed V221 plan instead describes:

- One directly elected President
- Four Supreme Court Justices
- One Justice associated with each original District
- Senate participation by eligible non-elevated citizens
- Defined succession, review, and separation-of-power procedures

The revised V221 structure is a proposal, not a ratified constitutional system.

### Governance and Ordinary Work

Governance is intended to operate alongside ordinary Pebble responsibilities.

An elevated citizen may retain its operational job while receiving additional resources for institutional responsibilities.

However, resource allocation, institutional scheduling, and permission boundaries require implementation.

### Founding Father

The proposed **Founding Father** is a bootstrap and exceptional-support agent.

Its intended role has evolved from broad founding involvement toward narrowly defined initial setup, advisory functions, and exceptional preservation procedures.

It is not intended to act as a permanent unrestricted controller of the internal collective.

### Human Authority

At the present development stage, canonical project decisions remain under the authority of the human creator and maintainer.

No simulated election, generated ruling, autonomous process, or unreviewed design document automatically becomes governing project law.

**The constitutional system is not yet ratified or implemented as a complete operational institution.**

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 16. Security and Trust Boundaries

HueyOS is intended to use explicit trust boundaries rather than treating every component as equally privileged.

The architecture should distinguish the following layers:

| Layer | Trust Boundary |
|---|---|
| Human operator | Explicitly authorized maintenance and configuration |
| Operator interface | Limited commands and authenticated requests |
| Walnut | Model inference without unrestricted system access |
| Pebbles | Role-specific context, memory, and tools |
| HIMS | Message transport, not automatic execution authority |
| Memory services | Authorized read/write access |
| Governance | Narrow institutional powers under defined rules |
| Scheduler | Resource allocation within configured limits |
| Body controller | Validated hardware commands |
| Safety interlocks | Independent protective authority |

### Least Privilege

Each component should receive only the capabilities necessary for its role.

A documentation agent should not automatically receive motor control.

A language-model response should not automatically become a shell command.

A delivered HIMS message should not automatically become an approved governance decision.

### Prompt and Tool Isolation

External content must be treated as potentially untrusted.

The system should distinguish model instructions, user requests, retrieved documents, and tool outputs.

Sensitive operations must use explicit validation and authorization.

### PyGPT Integration Boundary

The current upstream PyGPT integration includes a read-only MCP bridge.

It supports selected project information and diagnostic operations without delegating privileged robot control.

This restriction applies to the HueyOS bridge itself. Other external tools or PyGPT plugins require separate security assessment.

### Required Security Testing

Future qualification should include:

- Sandbox escape testing
- Cross-agent data leakage testing
- Privilege escalation testing
- Prompt-injection resistance
- Unauthorized action attempts
- Malformed message handling
- Secrets protection
- Audit integrity
- Interrupted operation and recovery

Security objectives should be treated as requirements to verify, not guarantees established solely by architectural documentation.

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 17. Safety, Emergencies, and Recovery

Physical safety and constitutional governance are related but separate responsibilities.

A robotic system must be capable of protective action without waiting for a language model, election, judicial ruling, or collective scheduling interval.

### Independent Safety Control

The intended hierarchy gives immediate physical protection priority over normal cognitive operation.

For example:

```text
Temperature / Power / Actuator Fault
                 |
                 v
     Independent Safety Monitor
                 |
                 v
       Protective Action
                 |
                 +-- Throttle
                 +-- Disable Actuation
                 +-- Isolate Subsystem
                 +-- Controlled Shutdown
                 +-- Emergency Power Cut
                 |
                 v
       Log / Alert / Recover
```

The actual response depends on the fault, available hardware, and verified recovery procedures.

### Proposed Severity Levels

The V221 research proposes an emergency classification system.

| Level | Intended Meaning |
|---|---|
| **Yellow** | Recoverable warning, logging, and ordinary corrective action |
| **Orange** | Serious condition requiring elevated human visibility and correction |
| **Red** | Protective stop or hibernation, potentially requiring human-authorized recovery |

These categories remain part of the proposed design.

### Hibernation and Checkpointing

A future protective shutdown may need to preserve:

- System configuration
- Active tasks
- Shared records
- Private citizen states
- District-specific checkpoints
- Transaction ordering
- Recovery manifests

However, state preservation must never delay immediate protective action when physical safety requires shutdown.

### Failure Recovery

The long-term design must define how the system behaves when:

- A District becomes unavailable
- A GPU fails
- An inference service crashes
- Storage becomes read-only
- HIMS communication stops
- A microcontroller loses contact
- A power supply fails
- Cooling becomes insufficient
- A model produces an invalid or unauthorized action

Recovery must preserve safety, authorization, and data integrity rather than simply restarting every component.

---

## 18. Operational Example — A User Request

The following scenario illustrates the intended relationship between components.

A human operator asks Huey to analyze a document and summarize its contents.

### Step 1 — Operator Input

The request arrives through PyHuey, Command Center, or another authorized interface.

### Step 2 — Request Validation

The system identifies the requested operation and determines which services and resources are permitted.

### Step 3 — Task Scheduling

An orchestration component creates the appropriate work item.

If local AI inference is required, the workload is submitted to the relevant model execution service.

### Step 4 — Authorized Memory Retrieval

The memory layer retrieves information that the requester and executing component are permitted to access.

Private information outside the assigned scope remains excluded.

### Step 5 — Walnut Execution

The language model receives the approved task context and generates a response.

### Step 6 — Result Handling

The output is evaluated according to applicable task requirements.

It may be returned directly, stored as a record, or routed to another authorized component.

### Step 7 — Logging

Relevant operation metadata and results are recorded according to the applicable retention and privacy policy.

### Step 8 — Operator Response

The system presents the result to the human operator.

```text
Human Request
      |
      v
Operator Interface
      |
      v
Request Validation
      |
      v
Orchestration / Scheduler
      |
      +----> Authorized Memory
      |             |
      |             v
      +------> Walnut / LLM
                     |
                     v
              Result Handling
                     |
                     v
               Audit Record
                     |
                     v
               Human Output
```

This is a reference interaction model. It does not establish that every proposed authorization, audit, or governance step is fully wired into every current code path.

---

## 19. Software Implementation Map

The repository's software is organized around the following principal areas.

| Source Location | Responsibility |
|---|---|
| `src/huey/os/` | Canonical HueyOS subsystem implementations |
| `src/huey/apps/` | Application and interface code |
| `src/huey/banana_brain/` | GPU scheduling and resource orchestration |
| `src/huey/messaging/` | Initial HIMS implementation |
| `src/huey/honeycomb/` | Compatibility-facing Honeycomb storage modules |
| `src/huey/os/honeycomb/` | Canonical Honeycomb storage implementation |
| `src/huey/integrations/` | Selected external software integrations |
| `src/huey/connectors/` | Connector-facing and legacy integration components |
| `src/huey/kernel_build/` | Custom Linux kernel-building tooling |
| `src/huey/memory/` | Preserved memory-related software and historical assets |
| `src/huey/platform/` | Platform support and installation components |
| `scripts/` | Operational, development, and automation scripts |
| `config/` | Configuration files |
| `deploy/` | Deployment support |
| `tests/` | Automated tests |
| `docs/` | Technical documentation |

### Important Entry Points

The package currently declares:

```text
huey
huey-api
huey-command-center
huey-pygpt
huey-kernel
```

These commands expose different capabilities.

Their presence does not imply that all optional services or hardware components are installed.

### Custom Kernel Boundary

The HueyOS Kernel Builder is a build and verification tool rather than a privileged automatic operating-system updater.

It is intentionally separate from the running kernel and requires a human-approved procedure for deployment.

[[Explore Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development)

---

## 20. Deployment and Network Boundaries

HueyOS is local-first.

A typical development environment may contain:

```text
Debian Host
    |
    +-- HueyOS Core
    |
    +-- Local API
    |
    +-- PyGPT Operator Application
    |
    +-- Ollama Service
    |
    +-- ComfyUI Service
    |
    +-- Banana Brain Scheduler
    |
    +-- HIMS / Storage
    |
    +-- Hardware Interfaces
```

These services may execute as independent processes.

Some may use separate Python virtual environments or service managers.

### Local Service Interfaces

Current development integrations commonly use local service endpoints, including:

| Service | Typical Local Endpoint |
|---|---|
| HueyOS API | `127.0.0.1:1995` |
| Ollama | `127.0.0.1:11434` |
| ComfyUI | `127.0.0.1:8188` |
| Banana Brain | Configurable local Unix socket or explicitly configured TCP endpoint |

These are service configuration conventions, not a promise that every service is running.

### Remote Access

External access should be independently authenticated, constrained, and reviewed.

An AI model's ability to generate an action is not sufficient authorization to expose privileged control interfaces.

Separate development machines may connect to approved interfaces without becoming part of Huey's internal identity.

---

## 21. LabTech — External Development Infrastructure

**LabTech** refers to computers and devices used to build, test, maintain, diagnose, recover, or experiment with Huey.

LabTech resources remain conceptually external to Huey's identity.

Examples may include:

- Development workstations
- Laptops and portable terminals
- Diagnostic computers
- Remote administration devices
- Test environments
- Independent backup and recovery systems

LabTech may participate in approved development and maintenance workflows.

However, an external machine should not automatically gain internal governance authority, unrestricted access to private memory, or the ability to execute physical commands.

The separation between development infrastructure and Huey's operational system is important for security, reliability, and recoverability.

---

## 22. Validation and Acceptance Requirements

The architecture must be validated through evidence rather than diagrams alone.

### Software Validation

- Unit tests and integration tests
- Configuration validation
- Static analysis and security scanning
- Dependency compatibility
- Failure-path testing
- Logging and audit checks

### AI Validation

- Local model compatibility
- Context and memory limits
- Latency and throughput measurements
- Accuracy and task-quality evaluation
- GPU resource accounting
- Model isolation and tool-permission testing

### Hardware Validation

- GPU enumeration and stability
- PCIe topology and bandwidth
- Cooling and thermal behavior
- Sustained power delivery
- Sensor and actuator reliability
- Safe-stop operation
- Recovery after interrupted operation

### Distributed Architecture Validation

- Cross-District message integrity
- Compute isolation
- Shared-record consistency
- Scheduling overhead
- Partial District failure
- Checkpoint and restore correctness
- Memory-access enforcement
- Resource fairness

### Governance Validation

- Identity and eligibility rules
- Authenticated ballots
- Constitutional rule interpretation
- Election and succession mechanisms
- Authority separation
- Deadlock handling
- Judicial review
- Emergency procedures
- Resistance to unauthorized actions

A successful unit test is not a substitute for a physical hardware test.

Likewise, a model producing simulated governance output does not demonstrate that the proposed constitutional system has been safely implemented.

---

## 23. Outstanding Architectural Questions

Several major design decisions remain open.

| Area | Outstanding Question |
|---|---|
| **Distributed inference** | Which runtime and model format can reliably operate across the intended four-V100 hardware? |
| **Pulse** | Can switching between unified and independent workloads occur within acceptable time and memory limits? |
| **Pebbles** | How will identity, context isolation, and private storage be enforced? |
| **Districts** | What are the exact execution boundaries and failure-recovery rules? |
| **Bifurcation** | How are ancestral records, new credentials, and private memory safely managed? |
| **Rock** | Which storage and transaction mechanism will provide the authoritative shared record service? |
| **HIMS** | How will authenticated, encrypted, replay-resistant routing work across isolated components? |
| **Governance** | Which constitutional proposal will be approved and how will its procedures be implemented? |
| **Hardware** | What are the final PCIe, power, cooling, and storage configurations? |
| **Safety** | Which independent physical interlocks and recovery procedures satisfy operational requirements? |
| **Multi-node expansion** | How can separate Huey systems coordinate without becoming dependent on an external collective? |

These questions are legitimate development work, not defects to be hidden by prematurely declaring the architecture complete.

---

## 24. Architecture Sources and Versioning

This page draws from several repository documentation layers.

| Source | Purpose |
|---|---|
| [[Repository README](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md) | V220 human-facing project and architecture baseline |
| [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json) | Proposed collective architecture and governance revisions |
| [[Repository Layout](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/huey-layout.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/huey-layout.md) | Canonical source organization |
| [[HIMS Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md) | Initial messaging implementation |
| [[V120.3 Architecture Record](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v120.3-forward-path-decision-record.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v120.3-forward-path-decision-record.md) | Earlier architectural decisions |
| [[V201.x Standardization Plan](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v201.x-standardization-plan.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v201.x-standardization-plan.md) | Documentation alignment and architecture truth layers |
| [[Banana Brain Source](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/banana_brain)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/banana_brain) | Implemented scheduling components |
| [[PyGPT Integration](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md) | Operator integration and security boundaries |
| [[Kernel Builder](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md) | Kernel-building design and validation rules |

### Documentation Precedence

The V220 README remains a public architectural baseline where it has not been superseded by an accepted change.

The V221 plan records subsequent research and proposed design changes, but is marked as requiring human review.

Historical material must remain available without being silently promoted into current authority.

The actual source code, tests, and hardware measurements determine what is demonstrably implemented.

Canonical architectural decisions remain subject to approval by the project maintainer.

---

## 25. Long-Term Architectural Objective

The ultimate objective is to develop Huey as a coherent system in which:

- Local models provide reasoning and language capabilities.
- Specialized agents perform bounded operational work.
- Districts organize and distribute computation.
- HIMS transports authenticated information.
- Persistent storage preserves authorized memory and institutional history.
- Banana Brain coordinates computational resources.
- Governance defines accountable decision-making.
- Hardware controllers provide safe physical interaction.
- Independent safety systems protect the machine and its environment.
- The human operator retains appropriate development, maintenance, and recovery authority.

The complete system should be capable of evolving without losing the architectural distinctions that make it maintainable and auditable.

Huey's identity is intended to emerge from the continued coordination of these components, not from granting unrestricted authority to a single AI model.

That ambition remains a research and engineering objective. It does not imply that current software demonstrates consciousness, independent legal personhood, or fully autonomous governance.

**The aim is a capable, adaptable, locally operated artificial intelligence system built from understandable, replaceable, and accountable components.**

---

## Conclusion

HueyOS represents the Monkey-Head-Project's attempt to bring robotics, local artificial intelligence, distributed computation, persistent memory, and structured governance into one evolving architecture.

The project deliberately avoids making one language model responsible for every function.

Instead, it separates the responsibilities of reasoning, scheduling, communication, memory, authorization, hardware control, and physical safety.

This design is intended to allow individual components to improve independently while contributing to a larger coherent system.

The immediate challenge is to translate the proposed architecture into measured, tested, and dependable software and hardware.

The longer-term objective is to make that architecture capable of supporting Huey's continued development and expanding capabilities.

> **"Breathing new life into old tech."**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*Architecture documentation review: November 12, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | [[Project History](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Project-History)](Project-History) | [[Next: Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware)