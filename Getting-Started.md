<h1><span>Getting Started</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a><span> | </span><a href="Hardware"><span>Hardware</span></a><span> | </span><a href="Development-Roadmap"><span>Development Roadmap</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><span>Welcome to the Monkey-Head-Project development environment.</span></p><p><span>This guide explains how to obtain, install, configure, and begin exploring </span><strong><span>HueyOS</span></strong><span>, the software environment developed for the Huey robotic artificial intelligence system.</span></p><p><span>HueyOS is an experimental, Debian-oriented, offline-first software platform combining local artificial intelligence, persistent memory, hardware interfaces, task orchestration, internal messaging, and constitutional governance research.</span></p><p><span>The project is modular. Developers can work on individual software components without possessing the complete robotic hardware platform.</span></p><p><span>A basic installation does </span><strong><span>not</span></strong><span> require NVIDIA accelerators, a robotic body, an Ollama server, or the planned multi-GPU infrastructure.</span></p><p><span>This guide covers:</span></p><ol start="1"><li><p><span>System requirements and prerequisites</span></p></li><li><p><span>Obtaining the source code</span></p></li><li><p><span>Creating a Python development environment</span></p></li><li><p><span>Installing HueyOS</span></p></li><li><p><span>Verifying the installation</span></p></li><li><p><span>Starting the local API</span></p></li><li><p><span>Understanding the repository structure</span></p></li><li><p><span>Running tests and development checks</span></p></li><li><p><span>Installing optional AI integrations</span></p></li><li><p><span>Exploring advanced subsystems</span></p></li><li><p><span>Troubleshooting common problems</span></p></li><li><p><span>Contributing to development</span></p></li></ol><blockquote><p><span>[!IMPORTANT]</span><br><span>HueyOS is under active development. Some components are operational, others are experimental, and several architectural capabilities remain research objectives. Installing the repository does not produce a fully autonomous robotic system.</span></p></blockquote><div><hr></div><h2><span>2. System Requirements</span></h2><h3><span>2.1 Supported Development Environment</span></h3><p><span>The primary development environment is </span><strong><span>Debian GNU/Linux</span></strong><span>.</span></p>
Component | Requirement or Recommendation
-- | --
Operating System | Debian Linux preferred
Python | Python 3.13.x
Architecture | x86-64 recommended for the primary development platform
Git | Required for source checkout and development
pip | Required for Python package installation
Virtual environment | Strongly recommended
GNU Make | Recommended for development commands
GPU | Optional for basic software development
Internet | Required for initial downloads; local operation is a project goal
Storage | Sufficient for source code, dependencies, and test outputs

<p><span>Some Wiki links may remain unavailable until their respective pages have been created.</span></p><div><hr></div><h2><span>Final Notes</span></h2><p><span>HueyOS is a continuously evolving experimental platform.</span></p><p><span>The first milestone for a new developer is not autonomous AI operation or hardware control. It is establishing a reliable, reproducible development environment in which components can be inspected, tested, and improved safely.</span></p><p><span>From that foundation, increasingly sophisticated capabilities can be integrated and evaluated.</span></p><p><strong><span>Build the foundation. Verify the results. Expand deliberately.</span></strong></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Wiki page reviewed: November 12, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="Project-History"><span>Next: Project History</span></a></p># Getting Started

**Monkey-Head-Project / HueyOS**

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap)

---

## 1. Introduction

Welcome to the Monkey-Head-Project development environment.

This guide explains how to obtain, install, configure, and begin exploring **HueyOS**, the software environment developed for the Huey robotic artificial intelligence system.

HueyOS is an experimental, Debian-oriented, offline-first software platform combining local artificial intelligence, persistent memory, hardware interfaces, task orchestration, internal messaging, and constitutional governance research.

The project is modular. Developers can work on individual software components without possessing the complete robotic hardware platform.

A basic installation does **not** require NVIDIA accelerators, a robotic body, an Ollama server, or the planned multi-GPU infrastructure.

This guide covers:

1. System requirements and prerequisites
2. Obtaining the source code
3. Creating a Python development environment
4. Installing HueyOS
5. Verifying the installation
6. Starting the local API
7. Understanding the repository structure
8. Running tests and development checks
9. Installing optional AI integrations
10. Exploring advanced subsystems
11. Troubleshooting common problems
12. Contributing to development

> [!IMPORTANT]
> HueyOS is under active development. Some components are operational, others are experimental, and several architectural capabilities remain research objectives. Installing the repository does not produce a fully autonomous robotic system.

---

## 2. System Requirements

### 2.1 Supported Development Environment

The primary development environment is **Debian GNU/Linux**.

| Component | Requirement or Recommendation |
|---|---|
| Operating System | Debian Linux preferred |
| Python | Python 3.13.x |
| Architecture | x86-64 recommended for the primary development platform |
| Git | Required for source checkout and development |
| pip | Required for Python package installation |
| Virtual environment | Strongly recommended |
| GNU Make | Recommended for development commands |
| GPU | Optional for basic software development |
| Internet | Required for initial downloads; local operation is a project goal |
| Storage | Sufficient for source code, dependencies, and test outputs |

Other Linux distributions may work, but Debian is the principal development target.

Windows contributors can use a Python 3.13 environment or Windows Subsystem for Linux (WSL2). Linux-specific functionality and GPU integrations may not behave identically on Windows.

### 2.2 Python Compatibility

The current package configuration specifies:

```toml
requires-python = ">=3.13,<3.14"
```

Python 3.13 is the supported development and package runtime.

Python 3.12 is considered legacy, while Python 3.14 is experimental and should be used only in separately managed compatibility tests.

**Do not replace or downgrade the system Python interpreter to satisfy HueyOS dependencies.** Install Python 3.13 alongside the operating system's existing interpreter when necessary.

### 2.3 Hardware Considerations

For core development, a conventional modern computer is sufficient.

Resource requirements increase when enabling additional workloads:

| Workload | Hardware Considerations |
|---|---|
| Core Python runtime | No dedicated GPU required |
| API and CLI development | CPU-based environment generally sufficient |
| Tests and documentation | No dedicated GPU required for ordinary unit tests |
| Local language models | RAM and/or GPU VRAM depend on the selected model |
| Image generation | Compatible GPU strongly recommended |
| Audio processing | Requirements depend on the selected models |
| Distributed inference | Multiple compatible accelerators and validated runtime support |
| Robotic control | Appropriate physical hardware, controllers, and safety protections |

Huey's planned hardware architecture should not be treated as the minimum requirement for contributing to HueyOS.

---

## 3. Obtaining the Source Code

### 3.1 Install Basic Development Tools

On a Debian system, install the common Git and development utilities:

```bash
sudo apt update

sudo apt install -y \
    git \
    curl \
    ca-certificates \
    build-essential \
    make
```

Python 3.13 must also be installed and available.

Depending on the Debian release, it may be available through distribution packages or may require a separately managed Python installation.

Verify it before proceeding:

```bash
python3.13 --version
```

The reported version should be Python 3.13.x.

For virtual-environment support, ensure the Python 3.13 installation includes its `venv` and `ensurepip` components.

### 3.2 Clone the Repository

Clone the official Monkey-Head-Project repository:

```bash
git clone \
  https://github.com/DylanLRPollock/Monkey-Head-Project.git
```

Enter the repository:

```bash
cd Monkey-Head-Project
```

Verify the current branch:

```bash
git branch --show-current
```

Verify the configured remote:

```bash
git remote -v
```

The project's primary development branch is `main`.

### 3.3 Examine the Repository

Display the top-level files:

```bash
ls -la
```

Important files include:

| File | Purpose |
|---|---|
| `README.md` | Main project introduction and architectural overview |
| `pyproject.toml` | Package metadata, dependencies, and tool configuration |
| `requirements.txt` | Full pinned dependency environment |
| `constraints.txt` | Dependency version constraints |
| `Makefile` | Common development operations |
| `SECURITY.md` | Security policy and development considerations |
| `LICENSE` | Software licensing |
| `run.py` | Repository application entry point |
| `huey.env.example` | Example environment configuration |
| `master-plan-v221.json` | Versioned architectural planning document present in the repository |

Versioned planning documents may be newer than the README's stated documentation baseline. Consult the latest accepted project decisions before making architectural changes.

---

## 4. Create a Python Virtual Environment

HueyOS should be installed in an isolated environment rather than directly into the system Python installation.

From the repository root:

```bash
python3.13 -m venv .venv
```

Activate the environment:

```bash
source .venv/bin/activate
```

Verify the interpreter:

```bash
python --version
```

Verify its location:

```bash
which python
```

The interpreter should resolve to the repository's `.venv` directory.

For example:

```text
Monkey-Head-Project/
└── .venv/
    ├── bin/
    ├── include/
    ├── lib/
    └── pyvenv.cfg
```

Upgrade the environment's packaging tools:

```bash
python -m pip install --upgrade \
    pip setuptools wheel
```

> [!NOTE]
> Virtual environments isolate Python packages. They do not provide a security boundary against untrusted code, hardware access, or operating-system permissions.

---

## 5. Install HueyOS

HueyOS offers a lightweight core installation and optional dependency groups for development and specialized functionality.

### 5.1 Core Installation

Install the main project in editable mode:

```bash
python -m pip install \
    -c constraints.txt \
    -e .
```

Editable mode allows changes to the local Python source tree to take effect without repeatedly reinstalling the entire package.

This is the recommended starting point for developers exploring the core runtime.

### 5.2 Development Installation

For contributors working on software changes and tests, install the development extras:

```bash
python -m pip install \
    -c constraints.txt \
    -e ".[dev]"
```

The development dependencies include tools for testing, formatting, static analysis, and security checks.

Examples include:

- pytest and pytest-cov
- Ruff
- Black and isort
- Flake8
- mypy
- Bandit
- pre-commit

### 5.3 Alternative: Makefile Commands

The repository also provides automated installation targets.

Core installation:

```bash
make install
```

Development installation:

```bash
make install-dev
```

These targets use Python 3.13 by default and apply the project's dependency constraints.

If necessary, specify the active virtual environment's interpreter:

```bash
make install-dev PYTHON=python
```

### 5.4 Verify Dependencies

Check the installed package environment:

```bash
python -m pip check
```

Inspect the installed project:

```bash
python -m pip show hueyos
```

The package distribution is named `hueyos`, while the canonical modern Python package namespace is `huey`.

A successful installation should allow the package to be imported:

```bash
python -c \
  "import huey; print('HueyOS import successful')"
```

Verify the canonical HueyOS subsystem namespace:

```bash
python -c \
  "import huey.os; print('HueyOS namespace available')"
```

If an import fails, inspect the reported error before attempting additional installations.

---

## 6. First Run and Initial Verification

HueyOS contains several command-line entry points.

The package declares the following primary commands:

| Command | Purpose |
|---|---|
| `huey` | Main HueyOS CLI and compatibility dispatcher |
| `huey-api` | HueyOS API entry point |
| `huey-command-center` | Command Center launcher |
| `huey-pygpt` | PyGPT integration management |
| `huey-kernel` | Custom kernel-building framework |

Not all commands have the same dependencies or operational effects.

### 6.1 Check Command Availability

Verify that the main CLI was installed:

```bash
command -v huey
```

Inspect the available command-line options:

```bash
huey --help
```

Inspect the kernel-building CLI:

```bash
huey-kernel --help
```

A successfully installed command is not proof that every optional subsystem is configured or operational.

### 6.2 Start the Local HueyOS API

HueyOS includes a FastAPI-based application interface.

For an initial development session, start the API on the local loopback interface:

```bash
python -m uvicorn huey.api:app \
    --host 127.0.0.1 \
    --port 1995
```

The process runs in the foreground.

In another terminal, test the health endpoint:

```bash
curl -fsS http://127.0.0.1:1995/healthz
```

The intended result is a successful HTTP response from the service's health endpoint.

If the application fails during startup, inspect the terminal output for missing dependencies, invalid configuration, or initialization errors.

A successful health check demonstrates that the API is responding. It does not establish that an LLM, robotic controller, GPU scheduler, or governance process is operational.

Stop the development server using `Ctrl+C`.

> [!CAUTION]
> Keep the development API bound to `127.0.0.1` unless a separate, reviewed deployment configuration explicitly authorizes network exposure. Do not expose development control endpoints directly to the public internet.

---

## 7. Understanding the Repository Structure

The Monkey-Head-Project contains both current runtime implementations and preserved legacy material.

A simplified conceptual layout is shown below:

```text
Monkey-Head-Project/
│
├── .github/
│   └── workflows/
│
├── config/
│
├── deploy/
│
├── docs/
│   ├── architecture/
│   ├── development/
│   ├── hardware/
│   ├── integrations/
│   └── ...
│
├── kernel/
│   └── huey-linux/
│
├── scripts/
│   ├── automation/
│   ├── repo/
│   ├── security/
│   └── ...
│
├── src/
│   └── huey/
│       ├── apps/
│       ├── banana_brain/
│       ├── config/
│       ├── connectors/
│       ├── core/
│       ├── kernel_build/
│       ├── memory/
│       ├── messaging/
│       ├── os/
│       └── platform/
│
├── tests/
│
├── Makefile
├── pyproject.toml
├── requirements.txt
├── constraints.txt
├── README.md
└── LICENSE
```

This is an orientation diagram, not an exhaustive file inventory.

### 7.1 Canonical Python Namespace

The modern HueyOS source code uses:

```python
import huey.os
```

New subsystem implementations should follow the canonical `huey` namespace and the repository's documented package boundaries.

Older `hueyos` imports and compatibility wrappers may still exist during migration.

Developers should avoid introducing additional legacy imports into new code.

### 7.2 Important Development Areas

| Directory | Responsibility |
|---|---|
| `src/huey/os/` | Core HueyOS subsystem implementations |
| `src/huey/core/` | Core runtime assets and supporting configuration |
| `src/huey/apps/` | Application-level components |
| `src/huey/banana_brain/` | GPU and workload scheduling |
| `src/huey/messaging/` | HIMS messaging foundation |
| `src/huey/kernel_build/` | Kernel-building functionality |
| `src/huey/connectors/` | External system integration |
| `src/huey/memory/` | Preserved memory-related code and historical assets |
| `scripts/` | Utility scripts, automation, and launchers |
| `tests/` | Automated tests |
| `docs/` | Technical documentation and development guidance |

The `src/huey/memory/` directory is intentionally preserved. It should not be reorganized or removed without a separate architectural decision.

[[Read the Repository Layout Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/huey-layout.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/huey-layout.md)

---

## 8. Running Tests and Development Checks

Automated testing is an important part of the HueyOS development process.

Because the project includes robotics, AI, hardware integrations, and security-sensitive functionality, tests should distinguish ordinary software behavior from physical hardware qualification.

### 8.1 Run the Test Suite

From the repository root:

```bash
python -m pytest -q
```

Alternatively:

```bash
make test
```

The complete suite may include integration tests with additional requirements. Failures and skips should be inspected rather than automatically treated as equivalent.

### 8.2 Run a Focused Test Group

For example, to test the kernel-building framework:

```bash
python -m pytest tests/kernel_build/ -q
```

To select tests using a keyword:

```bash
python -m pytest -q -k scheduler
```

Focused tests are useful during active development, but should not replace the complete suite before submitting changes.

### 8.3 Code Quality Checks

The Makefile defines a combined linting target:

```bash
make lint
```

This includes repository guardrails and configured formatting and lint checks.

Individual development checks are also available:

```bash
make check-drift
```

```bash
make check-canon
```

```bash
make check-deps-sync
```

```bash
make check-legacy-hueyos
```

The full linting target may fail if there are outstanding repository-wide findings. Record and investigate them instead of disabling the checks.

### 8.4 Coverage Testing

To run the configured coverage checks:

```bash
make coverage
```

Coverage results are useful for identifying untested code paths, but a coverage percentage alone does not establish reliability, security, or hardware safety.

---

## 9. Optional Local Artificial Intelligence

The core HueyOS installation does not automatically install, configure, or start every AI service.

### 9.1 Ollama

Ollama is one supported route for running local language models.

Install the Ollama application and service using its official platform-specific documentation:

https://ollama.com/

Verify the installed Ollama executable:

```bash
ollama --version
```

Check locally available models:

```bash
ollama list
```

Once the Ollama service is running, download a model appropriate for the available system memory and GPU:

```bash
ollama pull MODEL_NAME
```

Run the selected model:

```bash
ollama run MODEL_NAME
```

Replace `MODEL_NAME` with a supported model identifier.

HueyOS also provides an optional Python ML dependency group:

```bash
python -m pip install \
    -c constraints.txt \
    -e ".[ml]"
```

This adds AI-related Python dependencies, including the Ollama Python client. **It does not install or start the Ollama server.**

The ML group is substantially larger than the core installation and may have hardware-specific or platform-specific requirements.

[[Explore Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

### 9.2 PyGPT and PyHuey

PyGPT provides a graphical AI operator environment.

HueyOS supports integration with the separately maintained upstream PyGPT application.

The documented integration uses PyGPT 2.9.1.

A separate virtual environment is recommended:

```bash
python3.13 -m venv "$HOME/.venvs/pygpt"

"$HOME/.venvs/pygpt/bin/python" \
    -m pip install "pygpt-net==2.9.1"
```

Return to the HueyOS development environment:

```bash
source .venv/bin/activate
```

Specify the upstream GUI executable:

```bash
export PYGPT_EXECUTABLE="$HOME/.venvs/pygpt/bin/pygpt"
```

Check the integration:

```bash
huey-pygpt doctor
```

Launch PyGPT:

```bash
huey-pygpt gui
```

The integration also provides a read-only MCP bridge.

Generate the connector configuration:

```bash
huey-pygpt connector > hueyos-mcp.json
```

Review the generated configuration before importing and enabling it inside PyGPT.

The HueyOS bridge deliberately does not grant unrestricted filesystem, shell, governance, or robotic hardware control.

Other PyGPT plugins may possess additional capabilities and require their own security assessment.

[[Read the PyGPT Integration Guide](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)

### 9.3 ComfyUI

ComfyUI provides an external workflow environment for image generation and related media-processing tasks.

It should use an independent Python environment because its AI and GPU dependencies may differ from those of HueyOS.

Create its environment:

```bash
python3.13 -m venv .venv-comfyui
```

Activate it:

```bash
source .venv-comfyui/bin/activate
```

Install the pinned ComfyUI installer:

```bash
python -m pip install \
    -r requirements-comfyui.txt
```

Install ComfyUI using the official CLI:

```bash
comfy install --workspace "$HOME/AI"
```

The installed GPU backend, model formats, and inference capabilities depend on the host hardware and selected framework versions.

Installing ComfyUI does not automatically connect it to HueyOS or enable Banana Brain scheduling.

[[Explore the Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack)

---

## 10. Banana Brain GPU Scheduler

**Banana Brain** is the project's GPU resource scheduling and orchestration subsystem.

Its purpose is to coordinate competing workloads, including local language-model inference, image generation, and audio processing.

The implementation includes components for:

- GPU monitoring and device identification
- VRAM budget management
- Job scheduling and priorities
- Ollama integration
- ComfyUI integration
- Audio-workload integration
- Job persistence and recovery
- Watchdog monitoring and service APIs

The scheduler's primary entry point is:

```text
scripts/banana-brain_scheduler.py
```

A reference configuration is provided at:

```text
config/banana-brain.yaml
```

### 10.1 Inspect Scheduler Options

From the HueyOS environment:

```bash
python scripts/banana-brain_scheduler.py --help
```

### 10.2 Validate Scheduler Configuration

Run a dry-run check:

```bash
python scripts/banana-brain_scheduler.py \
    --config config/banana-brain.yaml \
    --dry-run
```

The intended dry-run behavior is to load the configuration and construct the scheduler components without starting the complete scheduling service.

A successful dry run does not demonstrate actual GPU availability, resource enforcement, or end-to-end workload operation.

Full deployment should follow dedicated hardware-aware configuration and testing procedures.

[[Explore Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain)

---

## 11. HIMS — Internal Messaging

HueyOS includes an initial implementation of the **Huey Internal Messaging System (HIMS)**.

Its purpose is to provide structured communication between internal components without granting unrestricted access to each other's memory.

The current foundation provides message envelopes, priorities, lifecycle states, and append-only event records.

By default, its local journals are maintained under:

```text
.huey/hims/
    messages.jsonl
    events.jsonl
```

The location may be configured using:

```bash
export HUEY_HIMS_ROOT="/path/to/hims-data"
```

HIMS is presently a local package-level messaging foundation, not a completed distributed encrypted communication network.

Developers should consult the source API and existing tests before using HIMS in another subsystem.

[[Read the HIMS Architecture Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md)

---

## 12. Custom Kernel Development

The repository includes a dedicated **HueyOS Custom Kernel Builder**.

This framework is intended to produce reproducible Linux kernel and associated driver artifacts for the project's Debian workstation hardware.

Its current workstation targets include:

- AMD RX 570 display graphics
- NVIDIA Tesla V100 compute acceleration
- NVIDIA proprietary R580 driver integration
- Matching Linux kernel headers and modules
- Initramfs generation
- Verification and release manifests

Inspect the available commands:

```bash
huey-kernel --help
```

For additional command details:

```bash
huey-kernel doctor --help
```

The framework separates planning, inspection, building, verification, and release preparation from actual system deployment.

> [!WARNING]
> The kernel builder deliberately does not provide automatic installation or reboot commands. Building a kernel does not authorize modification of the active operating system, graphics drivers, bootloader, Secure Boot configuration, or DKMS installation.

Kernel installation requires a separate, explicitly approved procedure with recovery planning.

[[Read the Kernel Builder Documentation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/kernel/huey-linux/README.md)

[[Explore Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development)

---

## 13. Configuration and Security

HueyOS supports configurable operating parameters through repository configuration files and environment variables.

The repository provides:

```text
huey.env.example
```

This file serves as an example rather than a substitute for reviewing individual configuration settings.

Developers should follow these practices:

1. Use local, untracked configuration files for machine-specific settings.
2. Never commit passwords, API keys, tokens, or private certificates.
3. Avoid running development services as root.
4. Keep local control interfaces restricted to loopback unless network exposure is explicitly authorized.
5. Apply least-privilege principles to plugins, tools, and external AI integrations.
6. Treat physical robotics and power-management operations as separate safety-sensitive activities.
7. Review external model, application, and dependency licensing before redistribution.
8. Require explicit human approval for privileged operations and project-defining governance changes.

The presence of safety mechanisms in source code does not establish that the complete system has passed security or physical qualification testing.

[[Read the Repository Security Policy](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/SECURITY.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/SECURITY.md)

---

## 14. Common Problems and Troubleshooting

### Python Version Is Unsupported

**Symptom:** Package installation reports a Python compatibility error.

**Solution:** Verify that the active interpreter is Python 3.13.x.

```bash
python --version
```

If necessary, recreate the virtual environment with Python 3.13 rather than modifying the system Python installation.

### Python Package Cannot Be Imported

**Symptom:** `ModuleNotFoundError` when importing `huey`.

**Solution:** Check the active interpreter and reinstall the project in editable mode.

```bash
source .venv/bin/activate

python -m pip install \
    -c constraints.txt \
    -e .
```

### Dependency Conflict

**Symptom:** pip reports incompatible requirements.

**Solution:** Verify the interpreter, inspect `pyproject.toml` and `constraints.txt`, and use a clean virtual environment.

Avoid installing the entire PyGPT and ComfyUI application stacks into the core HueyOS environment.

### API Does Not Respond

**Symptom:** The `/healthz` endpoint cannot be reached.

**Solution:** Confirm that the API process started successfully and is listening on the expected local port.

```bash
curl -v http://127.0.0.1:1995/healthz
```

Check the API terminal for initialization failures or configuration errors.

### NVIDIA GPU Is Not Detected

**Symptom:** GPU-dependent workloads cannot locate the accelerator.

Inspect the NVIDIA driver state:

```bash
nvidia-smi
```

If this fails, diagnose the installed driver, loaded kernel modules, device visibility, and permissions before investigating HueyOS itself.

Do not replace a functioning graphics driver or rebuild the kernel merely to address an unexplained application error.

### Tests Fail or Are Skipped

**Symptom:** pytest reports failures, errors, or skipped tests.

**Solution:** Inspect individual test output and determine whether the issue involves missing dependencies, unsupported platforms, external services, hardware requirements, or an actual code regression.

A skipped hardware-dependent test should not be described as a successful hardware qualification.

### Banana Brain Cannot Start

**Symptom:** Scheduler startup fails.

Check that:

- The configuration file exists.
- Required Python modules are installed.
- External services are configured.
- GPU identity settings match the available hardware.
- Required permissions and runtime dependencies are present.

Start by examining the `--dry-run` output before attempting a live deployment.

---

## 15. Updating the Development Checkout

Before updating, inspect your local repository state:

```bash
git status
```

If the working tree is clean and the current branch is `main`, update from the upstream branch:

```bash
git pull --ff-only origin main
```

After a dependency or packaging change, refresh the editable development installation:

```bash
python -m pip install \
    -c constraints.txt \
    -e ".[dev]"
```

Then verify dependencies:

```bash
python -m pip check
```

Run the appropriate tests after updating.

Do not overwrite uncommitted work or automatically reset local modifications.

---

## 16. Contributing to the Monkey-Head-Project

The Monkey-Head-Project welcomes engineering contributions, testing, documentation, issue reports, and research.

Before submitting changes:

1. Read the relevant subsystem documentation and open issues.
2. Create a dedicated branch for the proposed change.
3. Keep changes focused and consistent with the project's architecture.
4. Add or update tests when behavior changes.
5. Run applicable formatting, linting, and security checks.
6. Document new configuration requirements and dependencies.
7. Avoid introducing unnecessary privileges or bypassing safety boundaries.
8. Submit a pull request describing the change and its validation.

Example development branch:

```bash
git switch -c feature/description
```

After making changes, stage only the intended files:

```bash
git add path/to/changed-file
```

Commit with a descriptive message:

```bash
git commit -m "Describe the change"
```

Push the branch:

```bash
git push -u origin feature/description
```

Open a pull request against the project's primary branch.

All contributions remain subject to review and acceptance by the project maintainer.

[[Open Issues](https://github.com/DylanLRPollock/Monkey-Head-Project/issues)](https://github.com/DylanLRPollock/Monkey-Head-Project/issues) | [[Pull Requests](https://github.com/DylanLRPollock/Monkey-Head-Project/pulls)](https://github.com/DylanLRPollock/Monkey-Head-Project/pulls)

---

## 17. Recommended Learning Path

New developers are encouraged to explore the project in a deliberate sequence.

| Stage | Recommended Activity |
|---|---|
| **1. Orientation** | Read the Wiki Home and repository README |
| **2. Installation** | Create a Python 3.13 environment and install HueyOS |
| **3. Verification** | Test imports, dependencies, and CLI availability |
| **4. Core Runtime** | Start and inspect the local API |
| **5. Repository Structure** | Learn the canonical packages and compatibility boundaries |
| **6. Quality Assurance** | Run focused tests and review development checks |
| **7. AI Integration** | Explore Ollama, PyGPT, or ComfyUI as needed |
| **8. Scheduling and Messaging** | Study Banana Brain and HIMS |
| **9. Architecture** | Examine Pebbles, Districts, the Atom, and governance |
| **10. Advanced Development** | Investigate robotics, distributed inference, and kernel building |

There is no requirement to master every subsystem before making a useful contribution.

HueyOS is designed so that individual components can be developed, tested, and improved independently while remaining part of the larger architecture.

---

## 18. Where to Go Next

After completing the basic installation, the following Wiki pages provide the next level of detail:

| Wiki Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project overview and objectives |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | Internal design and subsystem relationships |
| [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | Physical development and computing infrastructure |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Runtime components and integrations |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Local inference, cognition, and model research |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain) | Scheduling and GPU resource management |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | Internal communication |
| [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance) | Rules, authority, and governance research |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Isolation, authorization, and recovery |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Current engineering goals and future plans |

Some Wiki links may remain unavailable until their respective pages have been created.

---

## Final Notes

HueyOS is a continuously evolving experimental platform.

The first milestone for a new developer is not autonomous AI operation or hardware control. It is establishing a reliable, reproducible development environment in which components can be inspected, tested, and improved safely.

From that foundation, increasingly sophisticated capabilities can be integrated and evaluated.

**Build the foundation. Verify the results. Expand deliberately.**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Website:** https://www.dlrp.ca/  
**Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Wiki page reviewed: November 12, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Next: Project History](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Project-History)](Project-History)