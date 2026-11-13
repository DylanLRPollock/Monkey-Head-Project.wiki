<h1><span>Banana Brain</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>GPU Resource Management, Intelligent Workload Scheduling, Service Orchestration, and System Monitoring</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="Getting-Started"><span>Getting Started</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a><span> | </span><a href="Artificial-Intelligence"><span>Artificial Intelligence</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><strong><span>Banana Brain</span></strong><span> is the GPU resource-management and workload-scheduling subsystem developed for HueyOS.</span></p><p><span>Its purpose is to coordinate multiple applications that compete for limited accelerator resources.</span></p><p><span>The current development platform uses an NVIDIA Tesla V100 PCIe accelerator with 32GB of VRAM.</span></p><p><span>This accelerator supports several different types of workloads, including local language-model inference, image generation, and selected audio-processing tasks.</span></p><p><span>Each workload may require substantial GPU memory.</span></p><p><span>Without coordination, independent applications can attempt to use the accelerator simultaneously, leading to resource exhaustion, unstable performance, failed model loading, or excessive contention.</span></p><p><span>Banana Brain is intended to provide a common scheduling layer that makes these workloads more predictable and manageable.</span></p><h3><span>Primary Objectives</span></h3><p><span>Banana Brain is designed to:</span></p><ul><li><p><span>Monitor GPU memory and utilization.</span></p></li><li><p><span>Identify the intended GPU reliably.</span></p></li><li><p><span>Accept workload requests from supported services.</span></p></li><li><p><span>Assign and manage job priorities.</span></p></li><li><p><span>Reserve memory before starting GPU work.</span></p></li><li><p><span>Coordinate the release of inactive model resources.</span></p></li><li><p><span>Execute jobs through dedicated adapters.</span></p></li><li><p><span>Preserve job state in persistent storage.</span></p></li><li><p><span>Recover unfinished jobs after interruption.</span></p></li><li><p><span>Monitor abnormal operating conditions.</span></p></li><li><p><span>Support operator-controlled GPU usage modes.</span></p></li><li><p><span>Provide diagnostics and a local management interface.</span></p></li></ul><p><span>The immediate focus is coordinating workloads on </span><strong><span>one Tesla V100 32GB card</span></strong><span>.</span></p><p><span>A future objective is extending the architecture toward multiple accelerators and the planned HueyOS District system.</span></p><h3><span>Current Implementation Status</span></h3><p><span>The repository contains substantial Banana Brain source code and a dedicated automated test suite.</span></p><p><span>However, some components are implemented individually without being fully connected by the current main launcher.</span></p><p><span>In particular, the launcher needs further dependency-wiring work before it can be treated as a verified complete service.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>Banana Brain is an active development subsystem. The existence of scheduler, API, watchdog, and mode-management modules does not mean that every component is currently connected and operating together.</span></p></blockquote><div><hr></div><h2><span>2. Why Banana Brain Exists</span></h2><p><span>The Tesla V100 provides substantial computational capability, but its resources are finite.</span></p><p><span>A local language model may occupy most of its available VRAM.</span></p><p><span>An image-generation workflow may then request additional GPU memory.</span></p><p><span>A transcription task may need the accelerator while another process is still active.</span></p><p><span>These applications do not automatically coordinate their GPU usage.</span></p><h3><span>Example Resource Conflict</span></h3><p><span>Consider a workstation running:</span></p>
Application | Resource Requirement
-- | --
Ollama | Large language model and context cache
ComfyUI | Image-generation models and inference buffers
Speech recognition | Audio-model execution
PyGPT | Operator requests routed to an inference service
Steam / Vulkan | Optional unmanaged graphics workload

<p><span>Some Wiki links will become available as their respective pages are created.</span></p><div><hr></div><h2><span>35. Conclusion</span></h2><p><span>Banana Brain is an important part of the Monkey-Head-Project's effort to make powerful local computing resources practical and manageable.</span></p><p><span>The NVIDIA Tesla V100 provides substantial GPU memory and processing capability, but multiple AI applications require coordination to use that hardware effectively.</span></p><p><span>Banana Brain addresses this challenge through dedicated components for job scheduling, priority management, memory reservations, adapter communication, persistence, monitoring, and recovery.</span></p><p><span>Its source implementation establishes a substantial foundation for controlled local AI workloads.</span></p><p><span>Further work is required to finish the main runtime wiring, reconcile configuration, validate complete startup and shutdown, and demonstrate reliable operation with real GPU services.</span></p><p><span>The longer-term goal is to expand from a single accelerator toward coordinated resource management across four V100 cards and the proposed District architecture.</span></p><p><span>That expansion must be based on actual hardware measurements and proven software interfaces.</span></p><p><strong><span>Banana Brain's purpose is not simply to make the GPU work harder. It is to make GPU resources available to the right workload, under the right conditions, while preserving reliability, recoverability, and operator control.</span></strong></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Banana Brain source review: November 12, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="Artificial-Intelligence"><span>Artificial Intelligence</span></a><span> | </span><a href="Pebbles-and-Districts"><span>Next: Pebbles and Districts</span></a></p># Banana Brain

**Monkey-Head-Project / HueyOS**

*GPU Resource Management, Intelligent Workload Scheduling, Service Orchestration, and System Monitoring*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

---

## 1. Introduction

**Banana Brain** is the GPU resource-management and workload-scheduling subsystem developed for HueyOS.

Its purpose is to coordinate multiple applications that compete for limited accelerator resources.

The current development platform uses an NVIDIA Tesla V100 PCIe accelerator with 32GB of VRAM.

This accelerator supports several different types of workloads, including local language-model inference, image generation, and selected audio-processing tasks.

Each workload may require substantial GPU memory.

Without coordination, independent applications can attempt to use the accelerator simultaneously, leading to resource exhaustion, unstable performance, failed model loading, or excessive contention.

Banana Brain is intended to provide a common scheduling layer that makes these workloads more predictable and manageable.

### Primary Objectives

Banana Brain is designed to:

- Monitor GPU memory and utilization.
- Identify the intended GPU reliably.
- Accept workload requests from supported services.
- Assign and manage job priorities.
- Reserve memory before starting GPU work.
- Coordinate the release of inactive model resources.
- Execute jobs through dedicated adapters.
- Preserve job state in persistent storage.
- Recover unfinished jobs after interruption.
- Monitor abnormal operating conditions.
- Support operator-controlled GPU usage modes.
- Provide diagnostics and a local management interface.

The immediate focus is coordinating workloads on **one Tesla V100 32GB card**.

A future objective is extending the architecture toward multiple accelerators and the planned HueyOS District system.

### Current Implementation Status

The repository contains substantial Banana Brain source code and a dedicated automated test suite.

However, some components are implemented individually without being fully connected by the current main launcher.

In particular, the launcher needs further dependency-wiring work before it can be treated as a verified complete service.

> [!IMPORTANT]
> Banana Brain is an active development subsystem. The existence of scheduler, API, watchdog, and mode-management modules does not mean that every component is currently connected and operating together.

---

## 2. Why Banana Brain Exists

The Tesla V100 provides substantial computational capability, but its resources are finite.

A local language model may occupy most of its available VRAM.

An image-generation workflow may then request additional GPU memory.

A transcription task may need the accelerator while another process is still active.

These applications do not automatically coordinate their GPU usage.

### Example Resource Conflict

Consider a workstation running:

| Application | Resource Requirement |
|---|---|
| Ollama | Large language model and context cache |
| ComfyUI | Image-generation models and inference buffers |
| Speech recognition | Audio-model execution |
| PyGPT | Operator requests routed to an inference service |
| Steam / Vulkan | Optional unmanaged graphics workload |

Without a scheduling layer, multiple applications may independently allocate GPU memory.

This can cause:

- Failed allocations
- Model eviction
- Unexpected latency
- Out-of-memory errors
- Excessive model reloading
- Poor response times
- Competition between interactive and background work

Banana Brain attempts to address these issues through centralized scheduling and resource accounting.

### Design Principle

**Workloads should request GPU resources through a controlled scheduling system whenever practical.**

This does not mean Banana Brain owns every GPU allocation made by the operating system.

Applications outside its control may still use the accelerator.

Therefore, Banana Brain must observe actual GPU state rather than assume its internal reservations describe all available memory.

---

## 3. Hardware Architecture

The initial target platform is the Monkey-Head-Project's primary Debian workstation.

### Current Development Hardware

| Component | Configuration |
|---|---|
| Processor | Intel Core i9-12900K |
| Motherboard | ASUS TUF Gaming Z790-Plus WiFi |
| Operating system | Debian Forky |
| Primary compute GPU | NVIDIA Tesla V100 PCIe 32GB |
| GPU architecture | Volta |
| Compute capability | 7.0 |
| NVIDIA driver baseline | 580.196.07 |
| Display GPU | AMD Radeon RX 570 8GB |
| Python runtime | Python 3.13 |

The AMD RX 570 normally handles desktop graphics.

Banana Brain is primarily concerned with GPU compute workloads assigned to the NVIDIA Tesla V100.

### Why Separate Display and Compute?

Keeping the desktop display on the AMD GPU allows the Tesla V100 to be used primarily for accelerated computation.

This helps reduce interference between ordinary desktop rendering and AI workloads.

However, the V100 may also be selected for optional Vulkan workloads.

Banana Brain therefore needs to account for GPU memory consumed by processes outside its own scheduling system.

### Current Versus Future Hardware

The current scheduler focuses on one accelerator.

The project's longer-term objective is four Tesla V100 32GB cards.

These would provide 128GB of aggregate physical VRAM, but the cards would not automatically form one transparent 128GB allocation.

Multi-GPU resource management requires additional scheduling and inference-runtime development.

[[Explore Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware)

---

## 4. High-Level Architecture

Banana Brain is composed of several cooperating modules.

```text id="cmowqi"
                WORKLOAD REQUESTS
                        |
          +-------------+-------------+
          |             |             |
        Ollama        ComfyUI        Audio
          |             |             |
          +-------------+-------------+
                        |
                        v
              BANANA BRAIN API
                        |
                        v
              JOB SUBMISSION
                        |
                        v
                 JOB STORE
                        |
                        v
               PRIORITY MANAGER
                        |
                        v
                  SCHEDULER
                        |
             +----------+----------+
             |                     |
             v                     v
        GPU MONITOR           VRAM MANAGER
             |                     |
             +----------+----------+
                        |
                        v
                JOB ADMISSION
                        |
                        v
                 SERVICE ADAPTER
                        |
                        v
                GPU EXECUTION
                        |
                        v
                 JOB RESULT
                        |
                        v
               PERSISTENT RECORD
```

This diagram represents the intended cooperation between implemented modules.

The complete startup wiring requires additional integration work.

### Architectural Boundaries

The components have separate responsibilities.

The scheduler controls job admission and execution order.

The GPU monitor observes actual hardware state.

The VRAM manager tracks resource reservations.

The priority manager determines which queued job should run next.

The job store preserves state.

Adapters communicate with external applications.

The API exposes selected management operations.

The watchdog monitors abnormal conditions.

Mode management controls operator-selected workload policies.

Separating these responsibilities makes the system easier to test and maintain.

---

## 5. Repository Structure

The canonical Banana Brain package is:

```text id="lywp53"
src/huey/banana_brain/
```

The principal source files include:

```text id="hy795r"
src/huey/banana_brain/
|
+-- __init__.py
+-- config.py
+-- job_models.py
+-- job_store.py
+-- priority_manager.py
+-- gpu_monitor.py
+-- vram_manager.py
+-- scheduler.py
+-- ollama_adapter.py
+-- comfyui_adapter.py
+-- pygpt_adapter.py
+-- audio_adapter.py
+-- gpu_modes.py
+-- watchdog.py
+-- scheduler_api.py
+-- scheduler_cli.py
+-- metrics.py
+-- notifications.py
```

### Main Executable

```text id="0d9lug"
scripts/banana-brain_scheduler.py
```

This script is responsible for constructing and starting the scheduler components.

The filename contains a hyphen, so the executable is ordinarily launched as a script rather than imported as a Python module.

### Configuration

```text id="hfj1q3"
config/banana-brain.yaml
```

### Deployment Template

```text id="bwme9s"
deploy/banana-brain.service
```

### Tests

```text id="6yngxm"
tests/banana_brain/
```

The test directory contains dedicated tests for the scheduler, adapters, configuration, monitoring, persistence, modes, watchdog, API, CLI, and related components.

---

## 6. Job Model

Banana Brain represents workloads using structured job objects.

The canonical implementation is located in:

```text id="9w3nmr"
src/huey/banana_brain/job_models.py
```

### Job Information

A job may contain:

| Field | Purpose |
|---|---|
| `id` | Unique job identifier |
| `adapter` | Service responsible for execution |
| `payload` | Workload parameters |
| `priority` | Scheduling priority |
| `state` | Current lifecycle state |
| `submitted_at` | Submission timestamp |
| `started_at` | Execution start |
| `finished_at` | Completion timestamp |
| `attempts` | Execution-attempt count |
| `max_attempts` | Configured retry limit |
| `estimated_vram_bytes` | Expected GPU memory requirement |
| `deadline` | Optional completion deadline |
| `owner` | Optional job ownership information |
| `idempotency_key` | Optional duplicate-request identification |
| `last_error` | Most recent failure information |
| `result` | Stored execution result |

The complete data model also contains additional fields and validation logic.

### Job Lifecycle

```text id="hnn0ta"
              PENDING
                 |
                 v
              RUNNING
                 |
       +---------+---------+
       |         |         |
       v         v         v
   COMPLETED   FAILED   CANCELLED
```

The five defined job states are:

| State | Meaning |
|---|---|
| `pending` | Waiting for execution |
| `running` | Currently executing |
| `completed` | Finished successfully |
| `failed` | Execution ended unsuccessfully |
| `cancelled` | Cancelled or stopped through the applicable path |

The job model also supports an explicit retry transition from failed back to pending.

Retry behavior depends on the scheduler and adapter implementation.

### Validation

The model includes field validation and serialization support.

Structured job results must be suitable for persistence.

An invalid or unserializable result should not be silently converted into an ambiguous string representation.

---

## 7. Priority Management

The priority manager determines the execution order of queued jobs.

Its implementation is located at:

```text id="xtgn4b"
src/huey/banana_brain/priority_manager.py
```

### Defined Priority Levels

| Priority | Value | Intended Use |
|---|---:|---|
| Safety | 100 | Safety-related scheduling classification |
| Exclusive | 90 | Operator-exclusive work |
| Interactive | 80 | Interactive Huey/PyGPT requests |
| Image | 70 | User-requested image generation |
| Audio | 60 | Audio workloads |
| Background | 40 | Background embeddings and retrieval |
| Batch | 20 | Batch generation work |
| Maintenance | 10 | Benchmarking and maintenance |

Higher values indicate greater scheduling importance.

These values are scheduling classifications. The existence of a `SAFETY` priority does not implement physical emergency-stop hardware.

### Queue Ordering

The priority manager considers:

1. Effective priority
2. Whether a deadline exists
3. Deadline time
4. Submission order
5. Stable job identifier

At equal effective priority, a job with an earlier deadline may be considered before one with a later deadline.

FIFO ordering provides a deterministic tie-breaker.

### Priority Aging

Long-waiting jobs can receive an increasing effective priority.

This helps reduce starvation.

The documented default policy includes:

```text id="xfyo2y"
Aging interval: 60 seconds
Aging step:     +1 priority
Aging cap:      99
Overdue boost:  +20
```

The precise effective-priority calculation is defined in the source.

The aging cap remains below the Safety priority of 100.

### Important Limitation

Priority determines which work is preferred for admission.

It does not automatically interrupt a currently executing GPU kernel.

Preemption depends on the current scheduler and the external application's cancellation capabilities.

---

## 8. Central Scheduler

The main scheduler is implemented in:

```text id="964e77"
src/huey/banana_brain/scheduler.py
```

### Core Responsibilities

The scheduler:

- Accepts jobs.
- Validates adapter selection.
- Assigns identifiers and default priorities.
- Persists submitted work.
- Adds jobs to the priority queue.
- Checks GPU resource availability.
- Reserves memory before dispatch.
- Executes work through an adapter.
- Records completion or failure.
- Releases reservations.
- Coordinates shutdown.
- Attempts recovery of unfinished work.

### Single-Job Execution Model

The current scheduler is explicitly designed for:

**One active managed GPU job at a time on the primary V100.**

This is intentional.

The design prioritizes predictable resource use over unrestricted concurrency.

### Scheduling Loop

```text id="l88ys3"
Queue Contains Jobs?
        |
        v
Select Highest-Priority Job
        |
        v
Check Admission Policy
        |
        v
Estimate VRAM Requirement
        |
        v
Reserve GPU Memory
        |
   +----+----+
   |         |
 Success   Refused
   |         |
   v         v
 Execute   Wait / Recheck
   |
   v
Record Result
   |
   v
Release Reservation
   |
   v
Next Job
```

### Admission Policy

The scheduler also provides an admission-check callback.

This allows a separately connected mode manager to prevent dispatch under particular operating conditions.

The callback must actually be installed by the runtime composition layer before its restrictions take effect.

### Cancellation

Pending jobs can be removed from the queue and marked cancelled.

For running jobs, a force-cancellation request is forwarded to the adapter when supported.

**A successful cancellation request does not necessarily mean the external GPU operation has stopped immediately.**

The external application may only support cancellation at certain safe points.

---

## 9. GPU Monitoring

The GPU monitor provides hardware observations for the scheduler.

Its implementation is located at:

```text id="0m9xjs"
src/huey/banana_brain/gpu_monitor.py
```

### NVIDIA Management Library

The monitor uses the NVIDIA Management Library through the Python NVML interface.

The documented Python dependency is:

```text id="zt23j8"
nvidia-ml-py
```

The corresponding import is commonly exposed as `pynvml`.

GPU monitoring requires a functioning NVIDIA driver and NVML-compatible device.

### Device Identification

The monitor is designed to identify the intended GPU using:

- GPU UUID
- PCI bus identifier

Stable device identity is preferred over assuming that the GPU will always have index zero.

### Information Collected

| Metric | Purpose |
|---|---|
| GPU name | Device identification |
| GPU UUID | Stable hardware identity |
| PCI bus ID | Hardware location |
| Total VRAM | Physical memory capacity |
| Free VRAM | Available memory |
| Used VRAM | Current allocation |
| GPU utilization | Processing activity |
| Memory utilization | Memory activity |
| Temperature | Thermal monitoring |
| Power consumption | Electrical monitoring |
| GPU processes | Process-level allocation visibility |
| Throttling information | Health and performance diagnostics |

### Refresh and Staleness

The documented defaults include:

```text id="o2m2fn"
Polling interval:      2 seconds
Maximum staleness:     5 seconds
```

If GPU information becomes unavailable or too old, the monitor should not continue presenting the last known memory state as current.

The monitor's API can return no valid status when hardware visibility is lost.

This enables conservative resource decisions.

### Diagnostic Commands

```bash id="4nn4k9"
nvidia-smi -L
```

```bash id="twwh36"
nvidia-smi --query-gpu=\
name,uuid,pci.bus_id,memory.total,memory.free,temperature.gpu \
--format=csv
```

Stable device identifiers should be recorded in deployment configuration where appropriate.

---

## 10. VRAM Manager

The VRAM manager is implemented in:

```text id="z8v2ho"
src/huey/banana_brain/vram_manager.py
```

Its purpose is to estimate whether a workload can safely start without exhausting available GPU memory.

### Reservations

A job requests a quantity of VRAM.

The manager compares the request with available hardware memory, existing reservations, and configured headroom.

If sufficient capacity is available, the request can be reserved.

If insufficient capacity is available, admission is refused until resources become available.

### Default Headroom

The reference configuration specifies:

```text id="8q4usj"
vram_headroom_gib: 3.0
```

This reserves a margin of GPU memory for runtime overhead and unmanaged activity.

The effective available capacity is therefore less than the physical 32GB framebuffer.

### Reservation States

The implementation distinguishes:

| State | Meaning |
|---|---|
| `reserved` | Memory promised to a job not yet reflected as active GPU use |
| `active` | Job is executing and its allocation is expected to be visible in GPU telemetry |

Reservations are held in memory.

They do not survive process restart.

The scheduler's persistent job records are used to reconstruct pending work after recovery.

### VRAM Estimation

Memory estimates may come from:

- Explicit job configuration
- Adapter estimates
- Known model information
- Loaded-model information
- Conservative fallback estimates

The scheduler has a default fallback estimate of 8GiB when a job and its adapter provide no more specific estimate.

### Important Limitations

VRAM reservation is not equivalent to a hard NVIDIA driver-level memory quota.

An unmanaged application can still allocate GPU memory.

A model may also consume more memory than expected.

Therefore, Banana Brain must continue monitoring actual GPU state and should refuse admission when reliable status is unavailable.

---

## 11. Ollama Adapter

The Ollama adapter allows Banana Brain to coordinate local language-model inference.

Source:

```text id="yxt18b"
src/huey/banana_brain/ollama_adapter.py
```

### Default Endpoint

```text id="28dz0a"
http://127.0.0.1:11434
```

### Supported Responsibilities

The adapter is designed to:

- Submit text-generation requests.
- Submit chat requests.
- Inspect currently loaded Ollama models.
- Estimate GPU memory use.
- Respect model keep-alive settings.
- Request cooperative unloading of idle models.
- Record inference results.
- Handle execution timeouts and errors.

### Model Lifecycle

Ollama can retain loaded model weights for a configured period after a request.

The adapter can cooperate with Ollama to release models when memory is needed for another workload.

### Default Keep-Alive

```text id="00vhao"
ollama_keep_alive: "5m"
```

This is an adapter configuration value, not a guarantee that every model remains loaded for exactly five minutes.

### Pinned Models

The reference configuration includes:

```text id="r5f3wq"
ollama_unload_pinned: false
```

This setting is intended to avoid unloading models explicitly treated as pinned unless the operator changes the policy.

### Workload Example

An Ollama job may contain:

```json id="68yxcm"
{
  "adapter": "ollama",
  "priority": 80,
  "payload": {
    "model": "MODEL_NAME",
    "prompt": "Explain the current GPU scheduling status."
  }
}
```

Replace `MODEL_NAME` with an actual installed Ollama model identifier.

Job submission requires a functioning Banana Brain control API.

### Local AI Integration

The operator has demonstrated local Ollama inference on the Tesla V100 development workstation.

This provides a useful foundation for Banana Brain integration, but does not establish that all model-loading and scheduling paths are fully qualified.

[[Explore Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

---

## 12. ComfyUI Adapter

The ComfyUI adapter provides scheduling support for image-generation workflows.

Source:

```text id="cqaopw"
src/huey/banana_brain/comfyui_adapter.py
```

### Default Endpoint

```text id="2x5j7k"
http://127.0.0.1:8188
```

### Responsibilities

The adapter is designed to:

- Submit ComfyUI API-format workflows.
- Track job identifiers.
- Poll execution history.
- Collect completed output references.
- Estimate workflow VRAM requirements.
- Request cooperative model unloading.
- Report errors and cancellations.

### Workflow Submission

ComfyUI workflows are represented by structured node graphs.

A job's payload includes a workflow in the format expected by ComfyUI's API.

### Job Tracking

The adapter can track ComfyUI prompt identifiers and inspect execution history.

This helps preserve the relationship between a Banana Brain job and its externally executed workflow.

### Memory Estimation

Image generation may require memory for several components:

- Main diffusion model
- Text encoder
- Variational autoencoder
- Activations
- Temporary buffers
- Optional additional model stages

The adapter uses a configurable overhead allowance.

The documented default is:

```text id="ttniz5"
comfyui_inference_overhead_gib: 3.0
```

This is an estimation margin, not a guarantee of sufficient memory for every workflow.

### Cancellation

Some ComfyUI operations may not stop immediately when cancellation is requested.

The adapter must handle external service behavior rather than assuming every inference operation is instantly interruptible.

### Current Status

ComfyUI image generation has been demonstrated on the development workstation.

The adapter exists in the repository.

Complete combined operation through Banana Brain still requires integration and acceptance testing.

[[Explore Multimedia Processing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Multimedia-Processing)](Multimedia-Processing)

---

## 13. Audio Adapter

Banana Brain also includes an audio-processing adapter.

Source:

```text id="y5ztvc"
src/huey/banana_brain/audio_adapter.py
```

### Intended Workloads

- Speech-to-text
- Text-to-speech
- Audio-related model execution
- Scheduled speech-processing requests

### Backend Candidates

The reference configuration includes support for prospective services such as:

**Speech recognition**

- faster-whisper-based service
- whisper.cpp-based service

**Speech synthesis**

- Piper
- Coqui-related services

The availability of these backends depends on separate installation and configuration.

### Default Configuration

The current canonical configuration defaults audio backends to:

```text id="4f8fic"
audio_stt_backend: "disabled"
audio_tts_backend: "disabled"
```

This avoids assuming an external audio service is operational.

### GPU Coordination

Audio-processing workloads may require dedicated GPU memory.

Their estimated requirements can be incorporated into the same scheduling framework used for language models and image generation.

Backend-specific validation is still required.

---

## 14. PyGPT Scheduling Integration

Banana Brain includes a PyGPT adapter:

```text id="6ybu5g"
src/huey/banana_brain/pygpt_adapter.py
```

This adapter is distinct from the project's read-only PyGPT MCP connector.

### Two Integration Paths

The adapter supports two conceptual modes.

**OpenAI-compatible proxy**

Selected PyGPT requests can be accepted through an OpenAI-compatible interface and routed into scheduled Ollama jobs.

**Adapter execution**

A PyGPT-style job can be translated into an Ollama workload through the scheduler.

### Relevant Endpoints

The proxy implementation describes:

```text id="3p99m6"
/v1/chat/completions
/v1/completions
```

The proxy must be explicitly configured and connected to the runtime.

### Important Integration Status

The source module provides these capabilities, but the current main Banana Brain launcher does not construct the PyGPT adapter as part of its default component graph.

The PyGPT proxy must therefore not be described as an automatically active Banana Brain endpoint.

### Read-Only MCP Connector

The separate HueyOS-to-PyGPT MCP integration exposes selected diagnostics and project information.

It does not provide unrestricted hardware control or governance authority.

[[Read PyGPT Integration Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)

---

## 15. GPU Operating Modes

Banana Brain contains a GPU mode-management module.

Source:

```text id="q70dpa"
src/huey/banana_brain/gpu_modes.py
```

### Defined Modes

| Mode | Intended Use |
|---|---|
| `ai` | Language-model-focused operation |
| `image` | Image-generation-focused operation |
| `mixed` | General priority-based scheduling |
| `maintenance` | Approved maintenance workloads |
| `gaming` | Exclusive operator use outside normal scheduled work |

### Mode Admission Rules

The current source implementation distinguishes these modes as follows:

**Mixed, AI, and Image:** Normal scheduler admission remains allowed, with prioritization handled by the queue.

**Maintenance:** Only workloads classified as maintenance are admitted.

**Gaming:** Normal scheduled GPU jobs are not admitted.

This means the AI and Image labels are not, by themselves, strict exclusion policies.

### Mode Transitions

The mode manager includes mechanisms for:

- Recording the current mode
- Transitioning between modes
- Suspending queued jobs
- Resuming suspended jobs
- Coordinating model unloading
- Saving mode state
- Recovering selected operator intent after restart

### Safety Overlay

The mode manager also includes a safety-halt state separate from the ordinary selected mode.

This is intended to prevent scheduler admission after a serious monitored condition.

### Current Integration Limitation

Although the mode manager is implemented, the main scheduler composition script does not currently construct and register it.

Its admission callback must be wired to the scheduler before mode restrictions take effect in the running service.

[[Explore GPU Operating Modes](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/GPU-Operating-Modes)](GPU-Operating-Modes)

---

## 16. Job Persistence

Banana Brain uses SQLite for persistent job information.

Source:

```text id="68x90q"
src/huey/banana_brain/job_store.py
```

### Default Database

```text id="trgc9e"
data/banana-brain.db
```

### Stored Information

The job store preserves:

- Job identities
- Adapter selection
- Submitted payloads
- Priorities
- Execution state
- Timestamps
- Results
- Failure information
- Attempts
- Selected event records

### SQLite Configuration

The store uses SQLite with write-ahead logging and a busy timeout.

This supports reliable local persistence and helps manage ordinary database access contention.

### Retention

The job-store source defines default terminal-job retention parameters:

| Setting | Default |
|---|---|
| Terminal-job retention | 7 days |
| Maximum retained terminal jobs | 10,000 |
| Pruning interval | 3,600 seconds |

These settings apply to the job-store implementation and should be validated against operational requirements before relying on them for long-term auditing.

### Privacy Considerations

A job payload may contain prompts, model requests, or other potentially sensitive information.

Database permissions and retention policies must therefore be treated as security concerns.

Persistent job records should not be assumed to be encrypted simply because SQLite is being used.

---

## 17. Recovery After Interruption

The scheduler includes recovery logic for jobs that were not in a terminal state when the previous process stopped.

### Recovery Behavior

On startup, the scheduler examines persistent jobs marked as pending or running.

Pending jobs can be reinserted into the queue.

Previously running jobs are treated as interrupted and may be requeued for execution.

Jobs that reference unavailable adapters can be marked failed.

### Important Retry Concern

An external service may have received a request before the scheduler crashed.

If Banana Brain then retries the same request, the external operation could execute twice.

This is particularly important for:

- Expensive inference
- Image generation
- File-writing workflows
- External API calls
- Any future physical hardware operation

### Idempotency

Adapters should use job identifiers or external operation identifiers to prevent unwanted duplicate execution where possible.

The ComfyUI integration can use a previously recorded prompt identifier to inspect existing execution history.

Not all external services provide identical recovery capabilities.

### Recovery Principle

**Persistent job state enables recovery attempts; it does not guarantee exactly-once execution.**

The correct recovery behavior must be verified for each adapter and workload type.

---

## 18. Watchdog and Health Monitoring

Banana Brain includes a watchdog implementation.

Source:

```text id="hbcxgy"
src/huey/banana_brain/watchdog.py
```

Its purpose is to detect abnormal scheduler and GPU conditions.

### Monitored Conditions

The source includes checks for:

- GPU visibility loss
- High GPU temperature
- Stuck jobs
- External service availability
- Unusually old reservations
- Repeated failures

### Severity Levels

| Severity | Meaning |
|---|---|
| `OK` | No significant condition reported |
| `WARN` | Condition requiring observation |
| `ERROR` | Failure or condition requiring corrective action |
| `CRITICAL` | Serious event requiring operator intervention |

### Thermal Defaults

The watchdog implementation uses the following default thresholds:

```text id="9jkj29"
Warning temperature:   80°C
Critical temperature:  85°C
```

These are software-monitoring defaults.

They are not a substitute for the GPU's own protective mechanisms or independent physical safety hardware.

### Safety Halt

When the watchdog detects a qualifying critical condition, it is designed to request a safety halt through the GPU mode manager.

Once engaged, the halt requires explicit operator clearance.

The watchdog does not automatically resume scheduling merely because the temperature drops below the threshold.

### Important Wiring Limitation

The watchdog must receive its required dependencies and a functioning mode manager for the complete safety-halt path to operate.

The current launcher does not provide all required constructor dependencies.

Therefore, the safety-halt behavior cannot be treated as a fully operational deployment safeguard based solely on the existing source modules.

### Physical Safety Boundary

A software scheduling halt cannot stop every external GPU process.

It also does not replace:

- Electrical protection
- Independent thermal shutdown
- Physical emergency stop
- Power-distribution safeguards
- Hardware-level fan or cooling monitoring

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 19. Notifications

Banana Brain includes a notification module:

```text id="d2chj1"
src/huey/banana_brain/notifications.py
```

### Notification Backends

The implementation supports:

| Backend | Intended Function |
|---|---|
| Log | Record notification events |
| Desktop | Display local desktop notifications |
| Webhook | Send configured HTTP notifications |
| File | Append notification events to local JSONL storage |

### Example Notification Events

- Failed workload
- Completed job
- High GPU temperature
- Unavailable service
- Scheduler safety halt
- Stuck job
- Operator intervention required

### Deduplication

The notification system includes mechanisms to reduce repeated delivery of the same event.

### Integration Status

The notification module exists in the repository, but it is not constructed by the current primary launcher.

It should therefore be described as an implemented component awaiting complete runtime wiring.

---

## 20. Metrics and Observability

The metrics module is located at:

```text id="mmuyod"
src/huey/banana_brain/metrics.py
```

### Intended Measurements

Metrics include information related to:

- GPU utilization
- VRAM consumption
- Job waiting time
- Job execution duration
- Completed jobs
- Failed jobs
- Model-loading overhead
- Adapter performance

### Why Metrics Matter

Banana Brain's effectiveness must be demonstrated through real workload behavior.

Useful questions include:

- How long do interactive jobs wait?
- How much time is spent loading models?
- How often are jobs rejected for insufficient memory?
- Do priority rules behave as expected?
- How much GPU capacity remains unused?
- How frequently do watchdog events occur?
- Does image generation interfere with interactive LLM response time?

### Performance Evaluation

Measurements should be collected over repeated tests rather than relying on a single successful run.

### Current Integration Status

The metrics module exists as a software component.

It is not currently part of the main launcher's constructed component set.

A complete observability deployment requires additional wiring and validation.

---

## 21. Local Control API

Banana Brain includes an HTTP API implemented with aiohttp.

Source:

```text id="vztolm"
src/huey/banana_brain/scheduler_api.py
```

### Purpose

The API is intended to expose selected scheduler operations without requiring applications to import internal modules directly.

### Documented Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Liveness |
| GET | `/status` | Scheduler status |
| GET | `/adapters` | Available adapters |
| GET | `/jobs` | Job history |
| POST | `/jobs` | Submit work |
| GET | `/jobs/{id}` | Job information |
| POST | `/jobs/{id}/cancel` | Cancel work |
| GET | `/jobs/{id}/events` | Job events |
| GET | `/queue` | Queue status |
| GET | `/vram` | VRAM status |
| GET | `/mode` | Current GPU mode |
| POST | `/mode` | Change GPU mode |
| POST | `/mode/resume` | Restore previous mode |
| POST | `/mode/clear-halt` | Clear safety halt |
| GET | `/suspended` | Suspended jobs |
| GET | `/watchdog` | Watchdog information |
| POST | `/watchdog/ack` | Acknowledge signal |

Some routes depend on optional components that must be provided to the API constructor.

For example, mode-management routes require a configured mode manager.

### Default Transport

The default control interface is a Unix-domain socket:

```text id="thid8u"
data/banana-brain.sock
```

### TCP Transport

TCP operation is optional.

A configured TCP endpoint must use an API token.

The configuration validator rejects wildcard binding addresses such as `0.0.0.0` without the project's required additional deployment arrangements.

### Authentication

The API supports:

- Filesystem access control for Unix socket connections
- Bearer-token authentication for TCP connections

The `/health` endpoint is intentionally unauthenticated.

### Security Considerations

The Unix socket must be protected through correct directory and file permissions.

A TCP token is not, by itself, equivalent to TLS encryption or a complete multi-user authorization system.

Exposing the control API remotely requires a separate security review.

---

## 22. Command-Line Client

Banana Brain includes a separate management CLI:

```text id="fayb1g"
src/huey/banana_brain/scheduler_cli.py
```

### Invocation

From an installed HueyOS environment:

```bash id="6z09v4"
python -m huey.banana_brain.scheduler_cli --help
```

The module is the directly verifiable invocation path in the repository.

The `banana-brain` executable name is referenced by the CLI documentation, but it is not declared among the root project's current console-script entry points.

### Common Commands

Inspect service health:

```bash id="mqogsc"
python -m huey.banana_brain.scheduler_cli health
```

View scheduler status:

```bash id="41we6r"
python -m huey.banana_brain.scheduler_cli status
```

List jobs:

```bash id="5kf82f"
python -m huey.banana_brain.scheduler_cli jobs list
```

View the priority queue:

```bash id="p26297"
python -m huey.banana_brain.scheduler_cli queue
```

Inspect VRAM reservations:

```bash id="vf2pr4"
python -m huey.banana_brain.scheduler_cli vram
```

Show registered adapters:

```bash id="ij9bdc"
python -m huey.banana_brain.scheduler_cli adapters
```

Inspect the operating mode:

```bash id="n8i9ic"
python -m huey.banana_brain.scheduler_cli mode get
```

### JSON Output

Add the global `--json` option before the command:

```bash id="ejytqs"
python -m huey.banana_brain.scheduler_cli \
    --json status
```

### CLI Exit Codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Application or API error |
| 2 | Command usage error |
| 3 | Transport or connection error |

These commands require the relevant API components to be operational.

---

## 23. Configuration Reference

The primary reference configuration is:

```text id="3qh0t6"
config/banana-brain.yaml
```

The actual validated configuration schema is implemented in:

```text id="r3mmh6"
src/huey/banana_brain/config.py
```

### Representative Core Configuration

The following uses fields defined in the reviewed configuration schema:

```yaml id="e7f36q"
# Device identification
device: "Tesla V100"

# Monitoring
poll_interval_seconds: 2.0
max_staleness_seconds: 5.0

# VRAM headroom
vram_headroom_gib: 3.0

# Priority scheduling
priority_aging_interval_seconds: 60
priority_aging_step: 1
priority_aging_cap: 99
priority_overdue_boost: 20

# External AI services
ollama_base_url: "http://127.0.0.1:11434"
comfyui_base_url: "http://127.0.0.1:8188"

# Persistent jobs
database_path: "data/banana-brain.db"

# Local management
api_socket_path: "data/banana-brain.sock"

# Watchdog
watchdog_stuck_job_seconds: 1800
watchdog_temperature_ceiling_c: 85

# Shutdown
shutdown_grace_seconds: 30
```

This is an illustrative configuration using currently defined fields, not a complete deployment recommendation.

### Stable Device Selection

For a multi-GPU host, specify the intended accelerator using its real UUID or PCI bus identifier.

Example:

```yaml id="2iwsay"
device_uuid: "GPU-REPLACE-WITH-ACTUAL-UUID"
```

The placeholder must be replaced with the actual hardware identifier.

### Environment Variables

The configuration loader supports `${VARIABLE_NAME}` expansion.

Undefined required variables cause configuration loading to fail rather than silently proceeding with an empty value.

### Configuration Drift

The reference YAML includes commented examples for additional features such as GPU modes, notifications, and the PyGPT proxy.

Not every documented sample key is currently represented in the canonical configuration dataclass.

Uncommenting an unsupported key may result in a validation error.

The reference YAML and actual schema must be reconciled before those features are enabled through configuration.

**The Python configuration schema is the immediate source of truth for accepted settings.**

---

## 24. Starting Banana Brain

The main executable is:

```text id="zi8uxh"
scripts/banana-brain_scheduler.py
```

### Inspect Available Options

```bash id="8iqhqs"
python scripts/banana-brain_scheduler.py --help
```

### Validate Configuration and Construction

```bash id="j6s7t0"
python scripts/banana-brain_scheduler.py \
    --config config/banana-brain.yaml \
    --dry-run
```

The dry-run option is intended to load configuration, construct components, and exit without starting services.

### Normal Execution

Once constructor wiring and startup validation have been corrected:

```bash id="cz2i6q"
python scripts/banana-brain_scheduler.py \
    --config config/banana-brain.yaml \
    --log-level INFO
```

The process is intended to remain active until an operator or service manager requests shutdown.

### Important Current Limitation

The reviewed launcher requires integration fixes before successful complete startup can be assumed.

The Watchdog and SchedulerAPI constructors require dependencies not fully supplied by the current composition root.

Consequently, the preceding launch commands describe the intended interface, but **they should not be represented as verified working deployment procedures in the current source state**.

[[See Known Integration Gaps](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/_new#25-known-integration-gaps)](#25-known-integration-gaps)

---

## 25. Known Integration Gaps

The repository contains substantial Banana Brain functionality, but the current source review identifies outstanding integration concerns.

### 25.1 Watchdog Constructor Wiring

The Watchdog constructor requires the scheduler, GPU monitor, VRAM manager, job store, and adapter mapping.

The primary launcher currently constructs it with only a subset of those required dependencies.

This can prevent component construction.

### 25.2 Control API Constructor Wiring

The SchedulerAPI constructor requires the scheduler, job store, priority manager, VRAM manager, and GPU monitor.

The primary launcher currently supplies only the scheduler.

This is another startup blocker.

### 25.3 GPU Modes Not Connected

The `GPUModeManager` implementation exists.

However, the launcher does not construct it, register its scheduler admission callback, or provide it to the API.

Mode changes therefore require additional integration before their behavior can be relied upon.

### 25.4 Watchdog Safety Overlay

The watchdog is designed to engage the mode manager's safety halt for critical conditions.

Without the required mode manager wiring, this protective path is incomplete.

### 25.5 Metrics and Notifications

The metrics and notification modules exist but are not part of the current main composition root.

Their functionality requires proper construction, startup, shutdown, and event integration.

### 25.6 PyGPT Adapter

The PyGPT scheduler adapter exists, but the primary launcher does not include it among the default registered adapters.

The optional PyGPT proxy requires additional wiring.

### 25.7 Configuration Synchronization

The reference YAML documents settings that are not all included in the current canonical configuration schema.

Configuration examples, validation, and runtime consumers need to be aligned.

### Integration Acceptance

The appropriate completion criteria are:

1. All required constructors receive their dependencies.
2. Dry-run construction succeeds.
3. Normal startup initializes every intended component.
4. The API listens on its configured transport.
5. The management CLI can retrieve service status.
6. Supported adapters can submit and complete test jobs.
7. Mode transitions enforce documented admission behavior.
8. Watchdog escalation reaches the intended safety-halt mechanism.
9. Metrics and notifications function as configured.
10. Restart recovery preserves or correctly resolves unfinished work.
11. Relevant automated tests pass.
12. A real V100 integration test completes under monitored conditions.

These are engineering acceptance requirements, not claims of completed verification.

---

## 26. systemd Deployment

The repository contains a systemd service template:

```text id="rpa67e"
deploy/banana-brain.service
```

### Intended Service Behavior

The template includes:

- A dedicated `huey` service user
- Automatic restart on failure
- Controlled shutdown handling
- Environment-file support
- Restricted filesystem access
- Process and kernel protection settings
- Localhost networking restrictions
- Journal logging
- Resource limits

### Deployment Paths

The template assumes a checkout under:

```text id="qu7w4q"
/opt/monkey-head-project/
```

This path is not universally valid.

Deployments must adjust the working directory, interpreter path, user, permissions, and configuration location.

### Deployment Preconditions

Before enabling the service:

- Correct the known composition-root integration gaps.
- Confirm the virtual environment.
- Validate the GPU identity and driver.
- Verify database directory permissions.
- Verify Unix socket permissions.
- Confirm the required external services.
- Test manual startup and controlled shutdown.
- Verify systemd sandbox restrictions do not break required device access.
- Confirm independent thermal and hardware protections.

### Important Safety Note

The provided service unit is a deployment template, not evidence of an accepted production service.

It should not be enabled automatically on the active development workstation before the runtime passes integration checks.

---

## 27. Testing Banana Brain

The repository contains a dedicated Banana Brain test suite.

### Test Directory

```text id="w6t8oy"
tests/banana_brain/
```

### Major Test Modules

| Test File | Scope |
|---|---|
| `test_scheduler.py` | Scheduling behavior |
| `test_job_models.py` | Job validation and lifecycle |
| `test_priority_manager.py` | Queue ordering and priorities |
| `test_gpu_monitor.py` | GPU state and identity |
| `test_vram_manager.py` | Memory reservations |
| `test_job_store.py` | Persistence |
| `test_ollama_adapter.py` | Ollama integration behavior |
| `test_comfyui_adapter.py` | ComfyUI adapter behavior |
| `test_audio_adapter.py` | Audio adapter behavior |
| `test_pygpt_adapter.py` | PyGPT scheduling interface |
| `test_gpu_modes.py` | Operating modes |
| `test_watchdog.py` | Health escalation |
| `test_notifications.py` | Notification handling |
| `test_metrics.py` | Performance metrics |
| `test_scheduler_api.py` | API behavior |
| `test_scheduler_cli.py` | CLI behavior |
| `test_recovery.py` | Interruption and recovery |
| `test_integration.py` | Integrated component behavior |
| `test_overall_branch_coverage.py` | Additional coverage paths |

### Run the Suite

```bash id="rwikbt"
python -m pytest -q tests/banana_brain/
```

### Focused Tests

Scheduler:

```bash id="iw98d8"
python -m pytest -q \
    tests/banana_brain/test_scheduler.py
```

VRAM manager:

```bash id="c676ma"
python -m pytest -q \
    tests/banana_brain/test_vram_manager.py
```

GPU modes:

```bash id="81q45w"
python -m pytest -q \
    tests/banana_brain/test_gpu_modes.py
```

Watchdog:

```bash id="1xji3f"
python -m pytest -q \
    tests/banana_brain/test_watchdog.py
```

API:

```bash id="h98njc"
python -m pytest -q \
    tests/banana_brain/test_scheduler_api.py
```

### Coverage

With pytest-cov installed:

```bash id="5nc7qg"
python -m pytest \
    tests/banana_brain/ \
    --cov=huey.banana_brain \
    --cov-report=term-missing
```

### Test Interpretation

A passing unit test demonstrates the behavior tested under the conditions defined by the test.

Mock-based tests may not reveal mistakes in the actual application wiring.

A successful integration test using simulated GPU status does not prove that the real Tesla V100 behaves identically.

The runtime requires both automated tests and hardware-specific validation.

No current overall coverage percentage or passing-test count is asserted without a verified test report.

---

## 28. Real-GPU Acceptance Testing

After correcting the runtime wiring, Banana Brain should be qualified against real workloads.

### Proposed Acceptance Sequence

**Stage 1 — Hardware Observation**

Verify the GPU UUID, PCI bus identity, available VRAM, temperature, and power reporting.

**Stage 2 — Configuration**

Confirm that the runtime loads a valid configuration and selects the intended accelerator.

**Stage 3 — Service Startup**

Verify that all required components start without missing dependencies.

**Stage 4 — Idle Monitoring**

Run the service without work and observe GPU status, memory reservations, and log output.

**Stage 5 — Ollama Workload**

Submit a supported local model request and verify job completion.

**Stage 6 — ComfyUI Workload**

Submit a known-good image-generation workflow and verify tracking of its output.

**Stage 7 — Resource Competition**

Test requests that would exceed the available memory if admitted together.

**Stage 8 — Priorities**

Submit multiple jobs and confirm the documented queue ordering.

**Stage 9 — Cancellation**

Test pending-job cancellation and supported running-job cancellation.

**Stage 10 — Restart Recovery**

Interrupt the scheduler under controlled conditions and confirm correct job-state recovery.

**Stage 11 — Mode Management**

Verify exclusive and nonexclusive admission behavior after mode management is integrated.

**Stage 12 — Watchdog**

Use safe, simulated conditions to test warning, escalation, and operator clearance.

Actual thermal limits should never be deliberately exceeded merely to prove watchdog behavior.

### Acceptance Report

A completed hardware test should record:

```text id="0cno99"
Date and host
Git commit
Python environment
Linux kernel
NVIDIA driver
GPU UUID
GPU temperature
GPU memory state
External service versions
Test workload
Submitted job ID
Expected result
Observed result
Elapsed time
Error logs
Recovery behavior
Pass / fail decision
```

This information makes results reproducible and useful for future regression testing.

---

## 29. Performance and Reliability Goals

Banana Brain's success should be measured by more than whether a job can be submitted.

Important performance objectives include:

| Metric | Desired Outcome |
|---|---|
| Job completion | Accepted jobs complete or fail explicitly |
| Queue ordering | Priority and deadlines behave predictably |
| VRAM admission | Memory decisions use current GPU observations |
| Recovery | Interrupted jobs have defined outcomes |
| Model unloading | Idle resources can be released where supported |
| Responsiveness | Interactive workloads avoid unnecessary delays |
| Logging | Important events remain attributable |
| Monitoring | Hardware and service failures are visible |
| Safety halt | Critical scheduling conditions require controlled recovery |
| Stability | Extended operation does not cause uncontrolled resource exhaustion |

### Failure Is Part of the Design

Some jobs will fail because of:

- Missing models
- Service interruptions
- Invalid workflow parameters
- Insufficient memory
- Device loss
- Timeouts
- Software incompatibility

A robust scheduler should record these failures accurately and recover where it is safe to do so.

It must not silently label failed work as successful.

---

## 30. Future Multi-GPU Architecture

The long-term Monkey-Head-Project architecture proposes four Tesla V100 32GB accelerators.

Banana Brain may eventually become an important part of allocating resources across those cards.

### Future Responsibilities

A multi-GPU scheduler would need to support:

- GPU-specific device identification
- Independent per-GPU queues
- Cross-device resource accounting
- Distributed-model admission
- Multi-GPU reservations
- Device-affinity policies
- Workload placement
- Coordinated execution
- GPU failure recovery
- Fair resource allocation
- Thermal and power constraints

### Relationship to Districts

The proposed HueyOS collective uses four internal Districts.

During independent operation, each District could receive a preferred V100.

During collective operation, all four GPUs could participate in a distributed workload.

### Relationship to the Pulse

The proposed Pulse alternates between collective and diversified computation.

The V221 research describes an experimental eight-minute cycle, divided into two four-minute phases.

Banana Brain's current single-GPU scheduler does not implement that complete architecture.

### Technical Obstacles

Switching between distributed and independent workloads may require model unloading, reloading, reconfiguration, and state synchronization.

These transitions could consume a substantial portion of a proposed scheduling interval.

Their cost must be measured before the Pulse design can be treated as operationally practical.

### No Automatic VRAM Pooling

Four V100 cards provide 128GB of aggregate physical VRAM.

A distributed inference runtime is required to utilize that memory for a single larger model.

The scheduler cannot turn separate physical memory devices into one transparent allocation simply by tracking their capacities.

[[Explore Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing)

---

## 31. Relationship to Huey's Governance Architecture

Banana Brain is primarily a computational resource scheduler.

It is not the Constitution, Senate, Presidency, or Supreme Court.

The future collective architecture may introduce governance-approved resource policies.

For example, a future allocation policy could specify baseline compute access for Pebbles, additional resources for institutional duties, and rules for scheduling shared work.

However, these policies would need to be translated into explicit, testable software constraints.

A governance decision must not automatically override physical safety requirements or hardware limitations.

### Separation of Responsibilities

| System | Responsibility |
|---|---|
| Banana Brain | GPU scheduling and resource management |
| Walnut | Language-model inference |
| Pebbles | Proposed bounded agents and citizen identities |
| Districts | Proposed organizational and compute groupings |
| HIMS | Internal communication |
| Rock | Proposed shared durable records |
| Governance | Proposed institutional decision procedures |
| Safety controls | Independent protective actions |

The current Banana Brain scheduler should remain operationally understandable even while the proposed governance model continues to evolve.

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 32. Troubleshooting

### GPU Not Detected

Check:

```bash id="wosdwl"
nvidia-smi
```

If the NVIDIA driver cannot identify the device, investigate the driver and hardware before attributing the problem to Banana Brain.

### Python Dependencies Missing

Activate the intended Python 3.13 environment.

Verify:

```bash id="dfggt3"
python --version

python -m pip check
```

Check required packages for the specific subsystem.

The GPU monitor may require the `nvidia-ml-py` package in the runtime environment.

### Dry Run Fails During Construction

Inspect the error and current composition root.

The reviewed source contains constructor-wiring mismatches involving Watchdog and SchedulerAPI.

Do not attempt to resolve such errors by disabling the corresponding safety or management components without a reviewed architectural change.

### API Does Not Respond

Confirm that the service successfully started and created the configured Unix socket.

Check its filesystem permissions and the CLI's connection settings.

The default API is not a TCP listener on port 8080.

### Job Remains Pending

Possible causes include:

- Insufficient GPU memory
- Higher-priority queued work
- GPU monitoring unavailable
- Adapter not ready
- Admission policy restriction
- Scheduler startup failure
- A currently running job

Review the service logs, queue, and GPU status.

### Model Cannot Load

Inspect the model's memory requirements, GPU compatibility, and actual Ollama runtime state.

Do not assume all 32GB of physical VRAM are available for model weights.

### ComfyUI Job Fails

Verify that the external ComfyUI server is running and the supplied workflow is valid.

Test the workflow directly in ComfyUI before diagnosing the scheduler adapter.

### Watchdog Reports High Temperature

Investigate cooling, fan operation, GPU load, ambient conditions, and thermal status.

Do not raise safety thresholds merely to silence a warning.

### Recovery Repeats Work

Inspect the persistent job state and external service execution history.

Adapter-specific idempotency and retry behavior must be evaluated to avoid duplicate side effects.

---

## 33. Source Documentation

The following files provide the implementation reference for Banana Brain.

| File | Description |
|---|---|
| [[Main Launcher](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/scripts/banana-brain_scheduler.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/scripts/banana-brain_scheduler.py) | Runtime composition and lifecycle |
| [[Scheduler](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler.py) | Central job execution |
| [[Job Models](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/job_models.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/job_models.py) | Job data and state |
| [[Priority Manager](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/priority_manager.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/priority_manager.py) | Queue ordering |
| [[GPU Monitor](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/gpu_monitor.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/gpu_monitor.py) | NVIDIA GPU observations |
| [[VRAM Manager](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/vram_manager.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/vram_manager.py) | Memory admission |
| [[Job Store](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/job_store.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/job_store.py) | SQLite persistence |
| [[Ollama Adapter](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/ollama_adapter.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/ollama_adapter.py) | Local LLM workloads |
| [[ComfyUI Adapter](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/comfyui_adapter.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/comfyui_adapter.py) | Image-generation workflows |
| [[PyGPT Adapter](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/pygpt_adapter.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/pygpt_adapter.py) | PyGPT-style inference requests |
| [[GPU Modes](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/gpu_modes.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/gpu_modes.py) | Operator-selected modes |
| [[Watchdog](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/watchdog.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/watchdog.py) | Health monitoring |
| [[Control API](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler_api.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler_api.py) | Scheduler API |
| [[Management CLI](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler_cli.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/scheduler_cli.py) | Command-line client |
| [[Configuration](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/config/banana-brain.yaml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/config/banana-brain.yaml) | Reference configuration |
| [[systemd Service](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/deploy/banana-brain.service)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/deploy/banana-brain.service) | Deployment template |
| [[Test Suite](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests/banana_brain)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests/banana_brain) | Automated testing |

The canonical implementation should be treated as authoritative for supported interfaces and current behavior.

Architectural plans may describe capabilities not yet implemented by these modules.

---

## 34. Related Wiki Pages

| Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project introduction |
| [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | Installation |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | HueyOS architecture |
| [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | GPU and workstation hardware |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Runtime components |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Models and cognition |
| [[GPU Operating Modes](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/GPU-Operating-Modes)](GPU-Operating-Modes) | Detailed mode behavior |
| [[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing) | Future multi-GPU architecture |
| [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts) | Proposed internal organization |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | Messaging |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Safety and authorization |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Project milestones |

Some Wiki links will become available as their respective pages are created.

---

## 35. Conclusion

Banana Brain is an important part of the Monkey-Head-Project's effort to make powerful local computing resources practical and manageable.

The NVIDIA Tesla V100 provides substantial GPU memory and processing capability, but multiple AI applications require coordination to use that hardware effectively.

Banana Brain addresses this challenge through dedicated components for job scheduling, priority management, memory reservations, adapter communication, persistence, monitoring, and recovery.

Its source implementation establishes a substantial foundation for controlled local AI workloads.

Further work is required to finish the main runtime wiring, reconcile configuration, validate complete startup and shutdown, and demonstrate reliable operation with real GPU services.

The longer-term goal is to expand from a single accelerator toward coordinated resource management across four V100 cards and the proposed District architecture.

That expansion must be based on actual hardware measurements and proven software interfaces.

**Banana Brain's purpose is not simply to make the GPU work harder. It is to make GPU resources available to the right workload, under the right conditions, while preserving reliability, recoverability, and operator control.**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Banana Brain source review: November 12, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | [[Next: Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)