<h1><span>Software Stack</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>Operating Systems, Artificial Intelligence, Runtime Services, Communication, Memory, and Development Infrastructure</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="Getting-Started"><span>Getting Started</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Hardware"><span>Hardware</span></a><span> | </span><a href="Artificial-Intelligence"><span>Artificial Intelligence</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><strong><span>HueyOS</span></strong><span> is the software environment developed for Huey, the physically embodied artificial intelligence system at the centre of the Monkey-Head-Project.</span></p><p><span>Rather than relying on one large application to perform every function, HueyOS combines specialized software components responsible for different aspects of the system.</span></p><p><span>These include:</span></p><ul><li><p><span>Operating-system services</span></p></li><li><p><span>Local artificial intelligence</span></p></li><li><p><span>Operator interfaces</span></p></li><li><p><span>Task scheduling</span></p></li><li><p><span>GPU resource management</span></p></li><li><p><span>Persistent memory</span></p></li><li><p><span>Internal communication</span></p></li><li><p><span>Multimedia processing</span></p></li><li><p><span>Hardware integration</span></p></li><li><p><span>Security and authorization</span></p></li><li><p><span>Diagnostics and recovery</span></p></li><li><p><span>Experimental constitutional governance</span></p></li></ul><p><span>The objective is to create a coherent software environment in which individual components can be maintained, replaced, and improved without rebuilding the entire system.</span></p><p><span>HueyOS is designed to prioritize </span><strong><span>local operation, modularity, recoverability, and controlled access to resources</span></strong><span>.</span></p><h3><span>What HueyOS Is</span></h3><p><span>HueyOS is a Debian-based application and orchestration environment developed specifically for Huey's requirements.</span></p><p><span>It is not currently a completely independent operating-system distribution replacing the Linux kernel and standard GNU/Linux userspace.</span></p><p><span>Instead, it uses Linux as a foundation while introducing specialized services and applications for artificial intelligence and robotics.</span></p><h3><span>Development Status</span></h3><p><span>The repository contains implemented modules, functional development integrations, legacy compatibility code, and proposed architectural components.</span></p><p><span>These are not equivalent levels of completion.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>This documentation distinguishes implemented software from demonstrated runtime integrations and future architectural goals. A module existing in the repository does not guarantee that the corresponding subsystem is fully integrated, independently tested, or ready for autonomous deployment.</span></p></blockquote><div><hr></div><h2><span>2. Software Architecture Overview</span></h2><p><span>HueyOS is organized around cooperating software layers.</span></p><pre><code><span>                   HUMAN OPERATOR
                          |
             +------------+------------+
             |                         |
        PyHuey / PyGPT           Command Center
             |                         |
             +------------+------------+
                          |
                   HueyOS API / CLI
                          |
                          v
+--------------------------------------------------+
|                  HUEYOS RUNTIME                  |
|                                                  |
|  Task Scheduling       System Configuration      |
|  Service Coordination  Security Boundaries       |
|  Hardware Interfaces   Logging / Diagnostics     |
+--------------------------------------------------+
              |                     |
              v                     v
+-------------------------+  +----------------------+
|       AI SERVICES       |  |   MEMORY / MESSAGING |
|                         |  |                      |
| Ollama                  |  | Honeycomb            |
| PyGPT                   |  | HIMS                 |
| ComfyUI                 |  | Persistent Records   |
| Audio Processing        |  | Future Rock          |
+-------------------------+  +----------------------+
              |
              v
+--------------------------------------------------+
|                  BANANA BRAIN                    |
|                                                  |
| GPU Scheduling       Workload Priorities         |
| VRAM Management      Adapter Coordination        |
| Job Persistence      Monitoring / Watchdog       |
+--------------------------------------------------+
              |
              v
+--------------------------------------------------+
|                   DEBIAN LINUX                   |
|                                                  |
| Linux Kernel        Device Drivers               |
| Filesystems         Networking                   |
| Process Management  Security / Permissions       |
+--------------------------------------------------+
              |
              v
              PHYSICAL HARDWARE</span></code></pre><p><em><span>Conceptual diagram. The interfaces shown represent the intended division of responsibilities; not every integration is fully deployed.</span></em></p><h3><span>Fundamental Software Principle</span></h3><p><span>A language model should not have unrestricted access to the operating system simply because it can generate commands or reason about a task.</span></p><p><span>HueyOS separates model inference from authorization, scheduling, execution, persistent storage, and physical hardware control.</span></p><div><hr></div><h2><span>3. Debian GNU/Linux — Operating System Foundation</span></h2><p><span>Debian GNU/Linux is the primary operating-system foundation for HueyOS.</span></p><p><span>The project has used multiple Debian release generations during development, including Trixie and Forky.</span></p><p><span>The November 2026 primary workstation baseline uses </span><strong><span>Debian Forky</span></strong><span>.</span></p><h3><span>Why Debian?</span></h3><p><span>Debian provides an established operating-system environment with:</span></p><ul><li><p><span>Linux kernel support</span></p></li><li><p><span>Extensive package repositories</span></p></li><li><p><span>Python development tools</span></p></li><li><p><span>System services</span></p></li><li><p><span>Mature filesystem support</span></p></li><li><p><span>Networking facilities</span></p></li><li><p><span>Hardware drivers</span></p></li><li><p><span>Security and permission mechanisms</span></p></li><li><p><span>Open-source development infrastructure</span></p></li></ul><p><span>Debian also provides a suitable environment for combining older computer hardware with modern software.</span></p><h3><span>Linux Services</span></h3><p><span>HueyOS relies on operating-system facilities such as:</span></p>
Component | Role
-- | --
Linux kernel | Hardware management and system services
systemd | Service supervision and lifecycle management
udev | Device discovery and hardware events
NetworkManager | Network connection management where configured
SSH | Remote administration
ALSA / PipeWire | Audio device and stream handling
CUDA drivers | NVIDIA accelerated computation
Mesa / AMDGPU | AMD desktop graphics
Filesystems | Persistent data storage
Linux permissions | Process and resource access control

<h3><span>Repository References</span></h3><ul><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md"><span>Main README</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/pyproject.toml"><span>Python Package Configuration</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/Makefile"><span>Makefile</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey"><span>Source Code</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/banana_brain"><span>Banana Brain</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/messaging/hims.py"><span>HIMS Implementation</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md"><span>PyGPT Integration</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/huey-tools-plugin.md"><span>Huey Tools</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md"><span>Custom Kernel Builder</span></a></p></li><li><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json"><span>Master Plan V221</span></a></p></li></ul><p><span>Some Wiki links will become active as the remaining pages are created.</span></p><div><hr></div><h2><span>28. Conclusion</span></h2><p><span>HueyOS is designed to provide a coordinated software foundation for a physically embodied artificial intelligence system.</span></p><p><span>Its architecture combines established technologies such as Debian Linux, Python, Ollama, PyGPT, ComfyUI, FastAPI, and SQLite with project-specific components such as Banana Brain, HIMS, Honeycomb, and the developing HueyOS runtime.</span></p><p><span>Each component serves a defined purpose.</span></p><p><span>The operating system manages the hardware.</span></p><p><span>The runtime coordinates services.</span></p><p><span>The language model provides reasoning and communication capabilities.</span></p><p><span>The scheduler manages computational resources.</span></p><p><span>Memory systems preserve information.</span></p><p><span>Messaging connects components.</span></p><p><span>Security and authorization constrain their actions.</span></p><p><span>Future governance structures may add another layer of institutional accountability without replacing the requirement for deterministic hardware safety.</span></p><p><span>The aim is to build a system that can evolve from a collection of functional software components into a coherent, reliable, and adaptable artificial intelligence environment.</span></p><p><span>HueyOS remains under active development, with substantial progress in local AI integration and supporting software, and significant research still required for the complete distributed collective and robotic architecture.</span></p><p><strong><span>HueyOS is not intended to be one enormous program. It is intended to be a coordinated system of specialized capabilities working together as Huey.</span></strong></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Software documentation review: November 12, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Artificial-Intelligence"><span>Next: Artificial Intelligence</span></a></p># Software Stack

**Monkey-Head-Project / HueyOS**

*Operating Systems, Artificial Intelligence, Runtime Services, Communication, Memory, and Development Infrastructure*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

---

## 1. Introduction

**HueyOS** is the software environment developed for Huey, the physically embodied artificial intelligence system at the centre of the Monkey-Head-Project.

Rather than relying on one large application to perform every function, HueyOS combines specialized software components responsible for different aspects of the system.

These include:

- Operating-system services
- Local artificial intelligence
- Operator interfaces
- Task scheduling
- GPU resource management
- Persistent memory
- Internal communication
- Multimedia processing
- Hardware integration
- Security and authorization
- Diagnostics and recovery
- Experimental constitutional governance

The objective is to create a coherent software environment in which individual components can be maintained, replaced, and improved without rebuilding the entire system.

HueyOS is designed to prioritize **local operation, modularity, recoverability, and controlled access to resources**.

### What HueyOS Is

HueyOS is a Debian-based application and orchestration environment developed specifically for Huey's requirements.

It is not currently a completely independent operating-system distribution replacing the Linux kernel and standard GNU/Linux userspace.

Instead, it uses Linux as a foundation while introducing specialized services and applications for artificial intelligence and robotics.

### Development Status

The repository contains implemented modules, functional development integrations, legacy compatibility code, and proposed architectural components.

These are not equivalent levels of completion.

> [!IMPORTANT]
> This documentation distinguishes implemented software from demonstrated runtime integrations and future architectural goals. A module existing in the repository does not guarantee that the corresponding subsystem is fully integrated, independently tested, or ready for autonomous deployment.

---

## 2. Software Architecture Overview

HueyOS is organized around cooperating software layers.

```text
                   HUMAN OPERATOR
                          |
             +------------+------------+
             |                         |
        PyHuey / PyGPT           Command Center
             |                         |
             +------------+------------+
                          |
                   HueyOS API / CLI
                          |
                          v
+--------------------------------------------------+
|                  HUEYOS RUNTIME                  |
|                                                  |
|  Task Scheduling       System Configuration      |
|  Service Coordination  Security Boundaries       |
|  Hardware Interfaces   Logging / Diagnostics     |
+--------------------------------------------------+
              |                     |
              v                     v
+-------------------------+  +----------------------+
|       AI SERVICES       |  |   MEMORY / MESSAGING |
|                         |  |                      |
| Ollama                  |  | Honeycomb            |
| PyGPT                   |  | HIMS                 |
| ComfyUI                 |  | Persistent Records   |
| Audio Processing        |  | Future Rock          |
+-------------------------+  +----------------------+
              |
              v
+--------------------------------------------------+
|                  BANANA BRAIN                    |
|                                                  |
| GPU Scheduling       Workload Priorities         |
| VRAM Management      Adapter Coordination        |
| Job Persistence      Monitoring / Watchdog       |
+--------------------------------------------------+
              |
              v
+--------------------------------------------------+
|                   DEBIAN LINUX                   |
|                                                  |
| Linux Kernel        Device Drivers               |
| Filesystems         Networking                   |
| Process Management  Security / Permissions       |
+--------------------------------------------------+
              |
              v
              PHYSICAL HARDWARE
```

*Conceptual diagram. The interfaces shown represent the intended division of responsibilities; not every integration is fully deployed.*

### Fundamental Software Principle

A language model should not have unrestricted access to the operating system simply because it can generate commands or reason about a task.

HueyOS separates model inference from authorization, scheduling, execution, persistent storage, and physical hardware control.

---

## 3. Debian GNU/Linux — Operating System Foundation

Debian GNU/Linux is the primary operating-system foundation for HueyOS.

The project has used multiple Debian release generations during development, including Trixie and Forky.

The November 2026 primary workstation baseline uses **Debian Forky**.

### Why Debian?

Debian provides an established operating-system environment with:

- Linux kernel support
- Extensive package repositories
- Python development tools
- System services
- Mature filesystem support
- Networking facilities
- Hardware drivers
- Security and permission mechanisms
- Open-source development infrastructure

Debian also provides a suitable environment for combining older computer hardware with modern software.

### Linux Services

HueyOS relies on operating-system facilities such as:

| Component | Role |
|---|---|
| Linux kernel | Hardware management and system services |
| systemd | Service supervision and lifecycle management |
| udev | Device discovery and hardware events |
| NetworkManager | Network connection management where configured |
| SSH | Remote administration |
| ALSA / PipeWire | Audio device and stream handling |
| CUDA drivers | NVIDIA accelerated computation |
| Mesa / AMDGPU | AMD desktop graphics |
| Filesystems | Persistent data storage |
| Linux permissions | Process and resource access control |

HueyOS does not need to reimplement these established capabilities unnecessarily.

### Offline-First Operation

Offline-first means that Huey's essential local functionality should not depend on continuous access to a remote API.

It does not mean that every development tool or optional service must be completely disconnected from the internet.

Network access may still be useful for:

- Installing software
- Updating dependencies
- Downloading model weights
- Retrieving documentation
- Development collaboration
- Optional external AI services

The objective is to make local operation a dependable capability rather than merely a temporary fallback.

---

## 4. Python — Primary Development Language

Python is the principal application-development language for HueyOS.

The current package requires:

```toml
requires-python = ">=3.13,<3.14"
```

### Python Compatibility

| Version | Status |
|---|---|
| Python 3.13 | Supported development and package runtime |
| Python 3.12 | Legacy or separately managed compatibility environment |
| Python 3.14 | Experimental testing only |
| Earlier versions | Not supported by the current package configuration |

Python is used for orchestration, AI integrations, communication, configuration, diagnostics, storage, and numerous hardware-related interfaces.

### Python Distribution

The package is declared in:

```text
pyproject.toml
```

Its distribution identity is:

```toml
[project]
name = "hueyos"
version = "0.2.0"
```

The distribution name and the project's V220/V221 planning versions are different versioning systems.

The current canonical application namespace is:

```python
import huey.os
```

### Dependency Management

HueyOS uses:

- `pyproject.toml` for package metadata and dependency groups
- `requirements.txt` for the expanded pinned dependency environment
- `constraints.txt` for compatible dependency version constraints
- `Makefile` for common development tasks

Core dependencies are intentionally kept separate from optional AI, cloud, and multimedia dependencies.

This helps avoid forcing every development computer or robot-side process to install the complete machine-learning ecosystem.

[[Read Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started)

---

## 5. HueyOS Core Runtime

The core runtime provides the foundation for higher-level project functionality.

Its current implementation includes code for:

- Task scheduling
- Application services
- Runtime configuration
- Resilience and recovery
- System checks
- Hardware abstractions
- Network-related functions
- Memory and storage interfaces
- Power and resource monitoring
- Privileged-operation boundaries

### Canonical Source Structure

The main HueyOS source tree is:

```text
src/huey/
```

Important package areas include:

```text
src/huey/
|
+-- os/
|   +-- api/
|   +-- cli/
|   +-- core/
|   +-- hardware/
|   +-- honeycomb/
|   +-- runtime/
|   +-- services/
|   +-- utils/
|
+-- apps/
+-- banana_brain/
+-- connectors/
+-- integrations/
+-- kernel_build/
+-- memory/
+-- messaging/
+-- platform/
```

This is a simplified map of the main software areas.

### Canonical and Legacy Code

The repository contains both modern implementations and preserved compatibility code.

The modern subsystem namespace is `huey.os`.

Some older implementations remain available through compatibility wrappers or the preserved memory tree.

For example, historical code may still exist under:

```text
src/huey/memory/PY/
```

The memory directory also preserves historical scripts, documents, assets, and other project material.

New development should follow the current source organization rather than create additional competing implementations.

### Runtime Responsibility

The core runtime should coordinate services without unnecessarily granting them direct access to every other subsystem.

Each service should expose defined interfaces and report useful operational state.

---

## 6. FastAPI — HueyOS Application Interface

HueyOS includes an HTTP API built with **FastAPI**.

The API provides a software interface for selected internal and operator-facing functions.

The package exposes the command:

```bash
huey-api
```

### Development Server

A local development API can be started with:

```bash
python -m uvicorn huey.api:app \
    --host 127.0.0.1 \
    --port 1995
```

The standard local health-check path is:

```text
http://127.0.0.1:1995/healthz
```

To check it:

```bash
curl -fsS http://127.0.0.1:1995/healthz
```

### API Responsibilities

The API source includes interfaces related to:

- System health
- Service information
- Task scheduling
- Resource and status reporting
- Sensor information
- Storage and memory utilities
- Diagnostics
- Selected runtime controls

Individual endpoints may have different authentication requirements, deployment constraints, and maturity levels.

### Development Fallbacks

The API includes a compatibility path that can substitute a lightweight AI-processing stub when certain optional ML dependencies are unavailable.

This allows selected developer operations and health checks to function without the entire AI stack.

A successful API health check therefore does not prove that a real language model is loaded.

### Security

Development services should remain bound to loopback unless a separately reviewed configuration permits network access.

Sensitive endpoints must enforce authorization independently of what an AI model requests.

[[Explore API Reference](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/API-Reference)](API-Reference)

---

## 7. PyGPT / PyHuey — Operator Interface

**PyGPT** provides a graphical AI interaction environment.

**PyHuey** is the project name associated with Huey-oriented operator integration and the historical development of its customized interface.

The modern repository supports launching the genuine upstream PyGPT application rather than treating the older lightweight compatibility stub as a complete desktop application.

### Current Integration

The repository documents integration with:

```text
pygpt-net==2.9.1
```

The package exposes:

```bash
huey-pygpt
```

Its supported command groups include:

| Command | Function |
|---|---|
| `huey-pygpt gui` | Launch the upstream PyGPT interface |
| `huey-pygpt doctor` | Inspect integration prerequisites |
| `huey-pygpt connector` | Generate MCP connector configuration |
| `huey-pygpt mcp` | Run the HueyOS MCP bridge through standard input/output |

### Separate Environments

PyGPT is installed separately from the core HueyOS environment because its GUI and machine-learning dependencies are comparatively large.

Example:

```bash
python3.13 -m venv "$HOME/.venvs/pygpt"

"$HOME/.venvs/pygpt/bin/python" \
    -m pip install "pygpt-net==2.9.1"
```

From an activated HueyOS environment:

```bash
export PYGPT_EXECUTABLE="$HOME/.venvs/pygpt/bin/pygpt"

huey-pygpt doctor

huey-pygpt gui
```

### MCP Bridge

The integration includes a read-only Model Context Protocol bridge.

The bridge can expose selected project information, local API health, diagnostics, and permission information to PyGPT.

Generate its configuration using:

```bash
huey-pygpt connector > hueyos-mcp.json
```

The generated configuration can be reviewed and imported into PyGPT's MCP connector manager.

### Security Boundary

The current HueyOS MCP bridge does not authorize:

- Arbitrary shell commands
- Robotic actuation
- Power operations
- Governance changes
- Direct memory mutation
- Unrestricted filesystem access

This restriction applies to the HueyOS bridge. Other PyGPT plugins may provide additional capabilities and must be assessed independently.

### Future Direction

PyHuey is intended to become a coherent primary operator experience for the integrated Huey system.

The long-term interface may combine conversational interaction, task monitoring, hardware state, memory management, and authorized control functions.

The present upstream PyGPT integration is one foundation for that objective, not proof that every future PyHuey feature is implemented.

[[Read PyGPT Integration Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)

---

## 8. Ollama — Local Language Model Serving

**Ollama** is one of the primary local language-model serving technologies used in HueyOS development.

Its purpose is to make local inference available through a consistent service interface.

### Responsibilities

Ollama can provide:

- Local model management
- Model loading and unloading
- Text generation
- Chat interfaces
- Embedding generation
- HTTP API access
- GPU-accelerated inference where supported

### Local Service Endpoint

The default Ollama endpoint is:

```text
http://127.0.0.1:11434
```

Example commands:

```bash
ollama --version

ollama list

ollama ps
```

### Python Client

The optional HueyOS ML dependency group includes the Ollama Python package.

At the reviewed repository baseline, the pinned client is:

```text
ollama==0.6.3
```

The Python client is not the Ollama server.

The server application must be installed, configured, and operated separately.

### Inference Architecture

```text
HueyOS / PyGPT
      |
      v
Authorized Model Request
      |
      v
Ollama Service
      |
      v
Local Model Runtime
      |
      v
CPU / NVIDIA GPU
      |
      v
Generated Response
```

### Model Independence

Ollama is an important development integration, but HueyOS is not intended to depend permanently on one inference backend.

Other runtimes may be investigated when required for:

- Model compatibility
- GPU architecture support
- Large-model sharding
- Quantization support
- Better throughput
- Reduced memory requirements
- Specialized execution modes

The proposed four-V100 architecture must be evaluated on actual hardware before declaring a particular multi-GPU inference method successful.

[[Explore Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

---

## 9. ComfyUI — Image and Multimedia Generation

**ComfyUI** provides a node-based environment for image-generation workflows and related AI media operations.

It is an external application integrated with HueyOS rather than a replacement for the main runtime.

### Intended Responsibilities

ComfyUI may support:

- Text-to-image generation
- Image-to-image processing
- Image enhancement
- Model-based image transformations
- Selected video-generation workflows
- Custom multimedia pipelines

Actual capabilities depend on the installed models, nodes, hardware, and runtime configuration.

### Separate Runtime

The project keeps ComfyUI in a separate Python environment to avoid dependency conflicts with HueyOS and PyGPT.

The repository includes:

```text
requirements-comfyui.txt
```

It pins:

```text
comfy-cli==1.25.0
```

### Example Installation

```bash
python3.13 -m venv .venv-comfyui

source .venv-comfyui/bin/activate

python -m pip install \
    -r requirements-comfyui.txt

comfy install --workspace "$HOME/AI"
```

The ComfyUI application and its GPU-specific dependencies are installed through the external installer.

### Local Communication

ComfyUI commonly exposes its local development API at:

```text
http://127.0.0.1:8188
```

HueyOS's Banana Brain scheduler contains an adapter intended to communicate with this service.

Typical integration responsibilities include:

- Job submission
- Workflow execution requests
- Job-status polling
- VRAM estimation and management
- Result and output handling
- Error reporting

### GPU Considerations

AI image generation may consume substantial VRAM.

Running a large language model and ComfyUI simultaneously on one V100 can cause resource contention.

For this reason, the project investigates controlled GPU scheduling rather than assuming independent processes can share the card without coordination.

The exact supported model formats and PyTorch versions must be validated against the Volta GPU architecture.

[[Explore Multimedia Processing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Multimedia-Processing)](Multimedia-Processing)

---

## 10. Banana Brain — GPU Scheduling and Orchestration

**Banana Brain** is HueyOS's specialized GPU workload scheduler.

It was developed to coordinate multiple resource-intensive applications using the same accelerator.

The current primary implementation targets one Tesla V100 32GB card.

### Canonical Source

```text
src/huey/banana_brain/
```

### Major Components

| Module | Responsibility |
|---|---|
| `scheduler.py` | Central job scheduling |
| `job_models.py` | Workload representation and state |
| `job_store.py` | Persistent job information |
| `priority_manager.py` | Job ordering and priority |
| `gpu_monitor.py` | GPU state monitoring |
| `vram_manager.py` | GPU memory accounting |
| `ollama_adapter.py` | Ollama workload execution |
| `comfyui_adapter.py` | ComfyUI workload execution |
| `audio_adapter.py` | Audio workload execution |
| `pygpt_adapter.py` | PyGPT-related scheduler integration |
| `gpu_modes.py` | GPU operating-mode support |
| `scheduler_api.py` | Scheduler-facing API |
| `metrics.py` | Measurements and metrics |
| `notifications.py` | Notification support |
| `watchdog.py` | Runtime monitoring |
| `config.py` | Configuration parsing and validation |

### Main Scheduler Entry Point

```text
scripts/banana-brain_scheduler.py
```

### Workload Lifecycle

```text
Job Submission
      |
      v
Persistent Job Store
      |
      v
Priority Management
      |
      v
GPU and VRAM Evaluation
      |
      v
Resource Reservation
      |
      v
Selected Service Adapter
      |
      v
Workload Execution
      |
      v
Result / Error Record
      |
      v
Resource Release
```

### Single-GPU Scheduling

The primary scheduler currently implements a model in which one admitted GPU job executes at a time.

Jobs may be queued, prioritized, cancelled, retried, or preserved for recovery according to the scheduler's implementation.

The system also contains workload state and recovery mechanisms.

These features must still be tested against actual failure conditions before production reliability is claimed.

### GPU Operating Modes

The reference configuration includes concepts such as:

- AI
- Image
- Mixed
- Maintenance
- Gaming

These modes are intended to help coordinate workload priorities and resource ownership.

Their exact operational guarantees depend on the scheduler version, integration state, and configured services.

### Configuration

The main reference file is:

```text
config/banana-brain.yaml
```

For a non-running configuration check:

```bash
python scripts/banana-brain_scheduler.py \
    --config config/banana-brain.yaml \
    --dry-run
```

A successful dry run validates configuration and component construction, not full GPU workload execution.

### Future Expansion

The long-term architecture must eventually support multiple accelerators and District-level computation.

The current scheduler is not equivalent to the proposed four-District collective Pulse scheduler.

[[Explore Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain)

---

## 11. Audio Processing and Speech

Audio is an important part of Huey's intended physical interaction.

The software architecture includes facilities for speech recognition, audio preparation, media processing, and potential speech synthesis.

### Speech-to-Text

The project uses **faster-whisper** as an important working transcription engine.

The optional ML dependencies include:

```text
faster-whisper
```

Other speech-processing backends may be considered when appropriate.

### Speech Processing Pipeline

```text
Microphone / Audio File
          |
          v
Capture or File Input
          |
          v
Audio Preparation
          |
          v
Speech Recognition
          |
          v
Transcript
          |
          v
HueyOS Processing / Storage
```

### FFmpeg Integration

FFmpeg is useful for preparing audio and video before model processing.

The repository contains utilities for:

- FFmpeg environment checks
- Audio preparation
- Media probing
- Audio conversion
- Structured media metadata
- Transcription-related preprocessing

These utilities help keep media processing reproducible and observable.

### Text-to-Speech

The Banana Brain reference configuration includes prospective speech-synthesis backends such as Piper and Coqui-related services.

A configured backend is not automatically installed or operational.

The final speech output system must also account for the physical amplifier, audio devices, output routing, and safety requirements.

### GPU Scheduling

Audio models may compete with Ollama and ComfyUI for accelerator resources.

Banana Brain includes an audio adapter intended to incorporate eligible speech workloads into resource scheduling.

[[Explore Multimedia Processing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Multimedia-Processing)](Multimedia-Processing)

---

## 12. HIMS — Huey Internal Messaging System

**HIMS** provides the local-first foundation for communication between HueyOS components.

The current implementation is found at:

```text
src/huey/messaging/
```

### Purpose

HIMS allows software components to exchange structured messages without requiring unrestricted shared access to each other's memory.

The initial implementation is intentionally small and inspectable.

### Implemented Data Structures

| Structure | Purpose |
|---|---|
| `HIMSMessage` | Immutable message envelope |
| `HIMSEvent` | Message lifecycle event |
| `HIMSStore` | Local append-only message storage |
| `MessagePriority` | Message priority classification |
| `MessageStatus` | Message lifecycle state |

### Priority Levels

```text
low
normal
high
urgent
```

### Lifecycle States

```text
queued
delivered
read
archived
```

### Local Storage

The default HIMS storage location is:

```text
.huey/hims/
    messages.jsonl
    events.jsonl
```

The location can be overridden through:

```text
HUEY_HIMS_ROOT
```

Messages and state transitions are appended as records rather than silently replacing earlier events.

### Future Communication Architecture

The intended long-term HIMS system must add stronger facilities for:

- Sender authentication
- Per-agent identity
- Secure addressing
- Message integrity
- Encryption
- Replay protection
- District routing
- Delivery acknowledgements
- Access-controlled audit records
- Degraded-operation recovery

These advanced features are not all implemented in the current local JSONL message store.

### Authorization Boundary

A delivered HIMS message is not automatically an authorized instruction.

The receiving service must independently verify that any requested action is allowed.

[[Explore HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS)

---

## 13. Honeycomb — Persistent Storage

**Honeycomb** is an existing HueyOS storage abstraction used for persistent application data.

It is based on SQLite and organizes data into logical namespaces.

### Storage Organization

Honeycomb uses two main concepts:

| Concept | Meaning |
|---|---|
| **Comb** | Logical namespace or category |
| **Cell** | Individual stored record |

This arrangement supports structured data organization and retrieval.

### Example Logical Keys

```text
telemetry/sensor/temperature/reading-id
knowledge/documents/project/design
media/images/capture-id
```

### Capabilities

Honeycomb-related code supports operations such as:

- Record storage and retrieval
- Key-based organization
- Data indexing
- Usage monitoring
- Retention management
- Backup-related workflows

### Source Organization

Honeycomb functionality is exposed through multiple package paths during the project's migration.

Important locations include:

```text
src/huey/os/honeycomb/
src/huey/honeycomb/
src/huey/honeycomb_storage.py
```

The canonical and compatibility layers should not be mistaken for separate independent storage engines.

### Relationship to the Rock

The proposed **Rock** is a broader conceptual shared-record system intended for the future governed Huey collective.

Honeycomb may provide useful implementation foundations for persistent data.

However, an existing SQLite storage abstraction does not automatically satisfy the Rock's proposed authorization, governance, identity, transaction, and shared-record requirements.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 14. The Rock — Proposed Collective Memory

The **Rock** is the intended shared durable-record layer for Huey's internal collective architecture.

It is distinct from ordinary application storage and from each Pebble's private memory.

### Proposed Responsibilities

The Rock may eventually preserve:

- Authorized shared knowledge
- Collective decisions
- Governance records
- Public institutional information
- Shared operational evidence
- Task history
- Identity and lineage references
- Approved system state
- Checkpoint and recovery metadata

### Private Memory Boundaries

Proposed Pebble identities may maintain private sealed memory areas.

The Rock is not intended to grant every component access to every private record.

The architecture requires separate authorization for reading shared data, writing collective records, and accessing private citizen memory.

### Implementation Status

The Rock is a **proposed architectural subsystem**.

The complete durable transaction service, authorization model, cryptographic key scheme, replication strategy, and recovery model remain engineering work.

Existing Honeycomb storage should not be described as a fully operational implementation of the Rock.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 15. Pebbles, Districts, and Governance Software

The long-term HueyOS architecture introduces internal logical agents known as **Pebbles**.

Pebbles are intended to operate within organizational units called **Districts**.

### Pebble Software Model

A future Pebble implementation may require:

- Persistent identity records
- Role definitions
- Prompt configuration
- Memory isolation
- Assigned tools
- Scheduling entitlements
- HIMS communication
- Resource accounting
- Auditable actions
- Governance eligibility

Multiple Pebbles may use the same model runtime without maintaining separate copies of the model weights.

### Districts

The proposed four-District architecture is intended to coordinate specialized agents and computing resources.

During independent execution, each District may use a preferred accelerator.

During collective execution, the architecture may permit distributed model workloads across the available GPUs.

### Governance

The project also researches a constitutional system containing a Senate, Presidency, and Supreme Court.

Its institutional and election procedures remain under revision.

The V220 and proposed V221 documents contain different population and governance models.

These must not be silently combined into one supposedly operational implementation.

### Current Status

The repository contains various scheduling, resilience, governance-related, and messaging components.

Their presence does not establish that the full constitutional collective is running.

**The complete Pebble identity system, District governance environment, bifurcation mechanism, and constitutional runtime remain development and research objectives.**

[[Explore Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 16. Command Center — System Monitoring Interface

The **HueyOS Command Center** provides a developer and operator-facing interface for selected system information.

The repository includes:

```text
src/huey/apps/command_center/
```

### Command-Line Entry Point

```bash
huey-command-center
```

The backend launcher defaults to:

```text
127.0.0.1:1996
```

A local session can be started using:

```bash
huey-command-center \
    --host 127.0.0.1 \
    --port 1996
```

### Current Role

The existing launcher identifies the Command Center backend as read-only.

It is therefore appropriate for inspection-oriented development functions rather than unrestricted administration.

The interface is intended to support views of selected diagnostics, services, and system status.

### Frontend Integration

The launcher can resolve a configured frontend URL or a locally built frontend when available.

The presence of the backend does not guarantee that every frontend build artifact is installed.

### Future Direction

Command Center may eventually provide a unified operating dashboard covering:

- AI service health
- GPU and VRAM usage
- Job queues
- Memory statistics
- Internal messaging
- Hardware monitoring
- Alerts
- Safe operator workflows

Any future control capabilities must be implemented with independent authentication, authorization, and auditing.

---

## 17. Huey Tools — Controlled Operator Functions

The repository documents an additional **Huey Tools** integration.

This provides selected utility functions to the operator environment.

### Intended Functions

Examples include:

| Function | Purpose |
|---|---|
| `huey_status` | Report bridge or system status |
| `huey_ffmpeg_check` | Inspect FFmpeg readiness |
| `huey_prepare_audio` | Prepare audio for processing |
| `huey_probe_media` | Inspect media metadata |
| `huey_list_tools` | List supported tool groups |
| `huey_generate_task_prompt` | Prepare a prompt for a known task |
| `huey_safety_policy` | Inspect tool-permission policy |

The documented design uses fixed wrappers for sensitive operations rather than generating arbitrary shell commands from model output.

### Security Policy

The bridge is intended to block privileged operations such as hardware actuation, power management, unrestricted file deletion, and arbitrary command execution.

The implementation and actual deployed permissions must be verified before use.

[[Read Huey Tools Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/huey-tools-plugin.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/huey-tools-plugin.md)

---

## 18. Configuration and Runtime Services

HueyOS uses a combination of configuration files, environment variables, and runtime parameters.

Important configuration locations include:

```text
pyproject.toml
constraints.txt
requirements.txt
config/
huey.env.example
```

### Typical Local Services

| Service | Typical Interface |
|---|---|
| HueyOS API | `127.0.0.1:1995` |
| Command Center backend | `127.0.0.1:1996` |
| Ollama | `127.0.0.1:11434` |
| ComfyUI | `127.0.0.1:8188` |
| Banana Brain | Configurable Unix socket or local API |
| HIMS | Local package-level JSONL storage |
| PyGPT MCP bridge | Standard input/output |

These interfaces are not all automatically enabled by installing the core Python package.

### Service Supervision

Linux systemd can be used to supervise selected long-running services.

A service deployment should define:

- Executable path
- Runtime user
- Working directory
- Environment configuration
- Required dependencies
- Restart behavior
- Resource limits
- Logging
- Security restrictions
- Shutdown behavior

The complete service arrangement should be documented per deployment rather than assumed to be identical on every development computer.

### Configuration Validation

Configuration should fail safely when required values are absent or invalid.

The Banana Brain configuration loader, for example, supports environment-variable expansion and validates selected configuration invariants.

Secret values should never be committed to public configuration files.

---

## 19. Software Security Model

HueyOS aims to implement explicit boundaries between software components.

### Principal Security Requirements

1. Services should operate with the minimum permissions necessary.
2. Model-generated text should not automatically become an executable instruction.
3. Private memory should remain isolated from unauthorized components.
4. External content should be treated as potentially untrusted.
5. Hardware control should require explicit permission and validation.
6. Sensitive actions should produce attributable records.
7. Secrets must remain outside ordinary source code and prompts.
8. Physical safety mechanisms must remain independent of AI inference.
9. Critical failures should result in defined containment and recovery behavior.
10. External operator interfaces should not implicitly gain governance authority.

### Process Isolation

Separate Python virtual environments help manage dependencies.

They are not security sandboxes.

Sensitive services may additionally require:

- Restricted Linux users
- Filesystem permissions
- Device-access controls
- Network isolation
- Process sandboxing
- Service-level authentication
- Explicit capability policies

### API and Tool Security

AI applications may request actions, but execution must remain subject to authorization.

A model should not be able to bypass tool restrictions by rewriting a request or embedding instructions in external content.

### Auditability

Logs should record enough information to reconstruct important events without exposing secrets or unnecessarily collecting private data.

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 20. Custom Linux Kernel Builder

The repository includes a custom Linux kernel-building framework.

Its purpose is to support reproducible, controlled kernel and driver preparation for Huey's Debian hardware.

### Source Locations

```text
src/huey/kernel_build/
kernel/huey-linux/
```

### Console Command

```bash
huey-kernel
```

The framework provides commands for inspection, planning, building, verification, and artifact preparation.

### Safety Boundaries

The builder deliberately separates creating artifacts from installing them.

It does not provide an automatic `install` or `reboot` subcommand.

Its design emphasizes:

- Read-only host inspection
- Explicit build configuration
- Pinned source identity
- Matching kernel headers
- Compatible NVIDIA proprietary modules
- Artifact hashes
- Reproducible manifests
- Human-approved deployment
- Recovery and rollback

A successful kernel build does not prove that CUDA, Vulkan, PyGPT, Ollama, or other applications function on the resulting kernel.

Those integrations require separate validation.

[[Explore Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development)

---

## 21. Automated Testing and Code Quality

The Monkey-Head-Project uses automated testing and development checks to improve software reliability.

### Testing Framework

The principal Python test framework is:

```text
pytest
```

Coverage reporting is supported through `pytest-cov`.

### Code Quality Tools

| Tool | Primary Role |
|---|---|
| pytest | Automated testing |
| pytest-cov | Code coverage |
| Ruff | Static linting |
| Black | Python formatting |
| isort | Import organization |
| Flake8 | Additional lint checks |
| mypy | Static type checking |
| Bandit | Python security analysis |
| pre-commit | Developer hooks and local checks |
| GitHub Actions | Automated repository workflows |

### Common Commands

Run the test suite:

```bash
make test
```

Run coverage:

```bash
make coverage
```

Run repository linting checks:

```bash
make lint
```

Check dependency synchronization:

```bash
make check-deps-sync
```

Check repository drift:

```bash
make check-drift
```

### Test Categories

The complete project may require:

- Unit tests
- Mocked integration tests
- API tests
- Storage and persistence tests
- Scheduler tests
- Security tests
- Hardware-interface simulation
- Manual GPU acceptance tests
- Physical robotics qualification

Hardware-dependent tests should not be mistaken for ordinary CPU-based unit tests.

### Coverage Philosophy

Increasing code coverage is an important development objective.

However, a high coverage percentage cannot by itself demonstrate correct operation, safety, or reliability.

Tests must also examine:

- Invalid inputs
- Failure conditions
- Interrupted operations
- Data corruption
- Authorization failures
- Recovery paths
- Resource exhaustion
- Unexpected hardware behavior

No specific overall coverage percentage or passing-test count is claimed here without a corresponding current test report.

---

## 22. Source Organization and Development Boundaries

The repository contains more than the main runtime code.

A simplified structure is:

```text
Monkey-Head-Project/
|
+-- .github/
|   +-- workflows/
|
+-- config/
+-- deploy/
+-- docs/
+-- kernel/
+-- scripts/
|
+-- src/
|   +-- huey/
|       +-- apps/
|       +-- banana_brain/
|       +-- connectors/
|       +-- core/
|       +-- honeycomb/
|       +-- integrations/
|       +-- kernel_build/
|       +-- memory/
|       +-- messaging/
|       +-- os/
|       +-- platform/
|
+-- tests/
|
+-- Makefile
+-- pyproject.toml
+-- requirements.txt
+-- constraints.txt
+-- README.md
+-- LICENSE
```

The structure is an orientation aid rather than a complete file listing.

### Development Rules

New software should follow the repository's canonical package layout.

Compatibility layers should not be expanded unnecessarily.

Shared functionality should avoid multiple competing implementations.

Legacy material should be preserved or migrated deliberately, with documentation and testing appropriate to the change.

### Documentation and Canon

The repository README, master plan, source code, website, research documents, and Wiki serve different purposes.

The current README describes the V220 public architecture.

The V221 master plan contains subsequent proposed changes requiring human review.

Runtime code and test results provide evidence of what exists.

A documentation update does not automatically establish that a capability has been deployed.

---

## 23. Example Software Workflow

Consider a user requesting an image from Huey through the intended operator environment.

The full target workflow might be:

### Step 1 — Request Submission

The user enters a prompt through PyGPT or another approved HueyOS interface.

### Step 2 — Task Classification

The system identifies the request as an image-generation task.

### Step 3 — Authorization

The requested capability is evaluated against the operator's permissions and configured service access.

### Step 4 — Scheduling

The image-generation job enters the GPU scheduler.

### Step 5 — Resource Evaluation

Banana Brain examines the available GPU resources and determines whether the job can proceed.

### Step 6 — ComfyUI Execution

The appropriate adapter submits an approved workflow to ComfyUI.

### Step 7 — Result Collection

The completed output is retrieved and associated with the originating job.

### Step 8 — Persistence and Logging

Relevant job metadata, result references, and execution status are preserved according to applicable storage and retention policies.

### Step 9 — Operator Response

The result is returned to the interface.

```text
Human Prompt
     |
     v
Operator Interface
     |
     v
HueyOS Request Handling
     |
     v
Authorization / Validation
     |
     v
Banana Brain Scheduler
     |
     v
ComfyUI Adapter
     |
     v
ComfyUI Runtime
     |
     v
NVIDIA V100
     |
     v
Generated Image
     |
     v
Result / Job Record
     |
     v
Operator Interface
```

This is an intended end-to-end integration pattern.

The existence of the individual adapters and applications does not guarantee that the entire workflow is already configured and operational on every installation.

---

## 24. Installation and Verification Summary

### Core Environment

```bash
git clone \
    https://github.com/DylanLRPollock/Monkey-Head-Project.git

cd Monkey-Head-Project

python3.13 -m venv .venv

source .venv/bin/activate

python -m pip install \
    -c constraints.txt \
    -e .
```

### Development Environment

```bash
python -m pip install \
    -c constraints.txt \
    -e ".[dev]"
```

### Optional ML Dependencies

```bash
python -m pip install \
    -c constraints.txt \
    -e ".[ml]"
```

The optional ML group may require substantial resources and additional platform-specific setup.

### Package Verification

```bash
python --version

python -m pip check

python -c "import huey.os; print('HueyOS OK')"
```

### Local API Test

```bash
python -m uvicorn huey.api:app \
    --host 127.0.0.1 \
    --port 1995
```

Then, in another terminal:

```bash
curl -fsS http://127.0.0.1:1995/healthz
```

### Scheduler Configuration Check

```bash
python scripts/banana-brain_scheduler.py \
    --config config/banana-brain.yaml \
    --dry-run
```

### Kernel Builder Inspection

```bash
huey-kernel --help
```

These commands provide an initial software inspection path.

They do not substitute for full integration, security, or hardware validation.

[[Read the Complete Getting Started Guide](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started)

---

## 25. Current Software Status

The following table summarizes the principal software areas reviewed in November 2026.

| Component | Status |
|---|---|
| Debian Linux foundation | Operational on development hardware |
| Python 3.13 package baseline | Configured in repository |
| HueyOS core package | Implemented; continuing development |
| FastAPI application | Implemented |
| Command Center backend | Implemented read-only interface |
| Ollama local inference | Demonstrated on development workstation |
| PyGPT upstream integration | Implemented; local use demonstrated |
| PyGPT MCP bridge | Read-only implementation present |
| ComfyUI | Local generation demonstrated; integration ongoing |
| Banana Brain scheduler | Source implementation present; validation ongoing |
| HIMS local messaging | Initial append-only implementation |
| Honeycomb storage | SQLite-based implementation present |
| Audio processing | Utilities and integrations present |
| Huey Tools | Documented controlled utility integration |
| Custom kernel builder | Active implementation and testing |
| Four-GPU distributed runtime | Research and hardware expansion target |
| Pebble and District execution | Proposed collective architecture |
| The Rock | Proposed shared-record architecture |
| The Pulse | Experimental scheduling concept |
| Complete constitutional governance | Not ratified or fully implemented |
| Full autonomous robotics | Long-term development objective |

This table reflects available source documentation and reported development experiments, not a fresh full-system acceptance test.

---

## 26. Future Software Development

HueyOS development is expected to continue across several major areas.

### Runtime Consolidation

Reduce duplicate implementations and complete migration toward the canonical package structure.

### AI Model Integration

Improve local inference, model selection, compatibility, and service coordination.

### GPU Scheduling

Extend Banana Brain's resource management and fault handling while investigating the requirements of multi-GPU execution.

### Persistent Memory

Develop stronger memory access policies, transaction records, recovery procedures, and future private/shared storage boundaries.

### Internal Communication

Expand HIMS beyond local append-only storage toward authenticated, permission-aware internal messaging.

### Hardware Integration

Develop reliable connections between HueyOS and the physical controllers, sensors, audio equipment, and animatronics.

### Governance

Translate research proposals into separately testable identity, voting, authorization, and institutional procedures after the constitutional design has been accepted.

### Security and Reliability

Continue testing failure paths, authorization boundaries, recovery mechanisms, dependency compatibility, and hardware-safe operation.

### Documentation

Keep the repository, Wiki, machine-facing master plan, and public website aligned without confusing conceptual designs with implemented behavior.

[[Explore the Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap)

---

## 27. Related Documentation

| Wiki Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project introduction |
| [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | Installation and development setup |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | High-level architecture |
| [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | Computing and robotics equipment |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Models, inference, and cognition |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain) | GPU scheduling |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | Internal messaging |
| [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | Honeycomb, Rock, and memory |
| [[Multimedia Processing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Multimedia-Processing)](Multimedia-Processing) | Images, video, and audio |
| [[Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development) | Custom Linux kernel tooling |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Permissions and protective controls |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Project milestones |

### Repository References

- [[Main README](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md)
- [[Python Package Configuration](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/pyproject.toml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/pyproject.toml)
- [[Makefile](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/Makefile)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/Makefile)
- [[Source Code](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey)
- [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/banana_brain)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/banana_brain)
- [[HIMS Implementation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/messaging/hims.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/messaging/hims.py)
- [[PyGPT Integration](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)
- [[Huey Tools](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/huey-tools-plugin.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/huey-tools-plugin.md)
- [[Custom Kernel Builder](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)
- [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)

Some Wiki links will become active as the remaining pages are created.

---

## 28. Conclusion

HueyOS is designed to provide a coordinated software foundation for a physically embodied artificial intelligence system.

Its architecture combines established technologies such as Debian Linux, Python, Ollama, PyGPT, ComfyUI, FastAPI, and SQLite with project-specific components such as Banana Brain, HIMS, Honeycomb, and the developing HueyOS runtime.

Each component serves a defined purpose.

The operating system manages the hardware.

The runtime coordinates services.

The language model provides reasoning and communication capabilities.

The scheduler manages computational resources.

Memory systems preserve information.

Messaging connects components.

Security and authorization constrain their actions.

Future governance structures may add another layer of institutional accountability without replacing the requirement for deterministic hardware safety.

The aim is to build a system that can evolve from a collection of functional software components into a coherent, reliable, and adaptable artificial intelligence environment.

HueyOS remains under active development, with substantial progress in local AI integration and supporting software, and significant research still required for the complete distributed collective and robotic architecture.

**HueyOS is not intended to be one enormous program. It is intended to be a coordinated system of specialized capabilities working together as Huey.**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Software documentation review: November 12, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Next: Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)