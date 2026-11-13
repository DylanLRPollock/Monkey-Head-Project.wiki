<h1><span>Development Roadmap</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>Engineering Priorities, Development Milestones, Integration, Testing, Hardware Expansion, and the Path Toward a Complete Huey System</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="Getting-Started"><span>Getting Started</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Hardware"><span>Hardware</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><span>The </span><strong><span>Monkey-Head-Project</span></strong><span> is an ongoing research and engineering initiative to develop Huey, a locally operated, physically embodied artificial intelligence system.</span></p><p><span>The project combines several technical disciplines:</span></p><ul><li><p><span>Linux operating systems</span></p></li><li><p><span>Python software development</span></p></li><li><p><span>Artificial intelligence</span></p></li><li><p><span>Local language-model inference</span></p></li><li><p><span>GPU computing</span></p></li><li><p><span>Persistent memory</span></p></li><li><p><span>Internal messaging</span></p></li><li><p><span>Robotics and animatronics</span></p></li><li><p><span>Information security</span></p></li><li><p><span>Distributed computing</span></p></li><li><p><span>Experimental AI governance</span></p></li></ul><p><span>These technologies are intended to contribute to one coherent system.</span></p><p><span>The development roadmap establishes a practical sequence for moving from individually working components toward an integrated, reliable Huey node.</span></p><p><span>It also distinguishes immediate engineering priorities from longer-term research objectives.</span></p><h3><span>Primary Objective</span></h3><p><strong><span>Build one dependable, useful, locally operated Huey system before treating the proposed collective architecture as operational.</span></strong></p><p><span>The future Pebble/District system, constitutional institutions, and distributed multi-GPU environment should develop from validated foundations.</span></p><h3><span>Roadmap Principles</span></h3><ol start="1"><li><p><span>Verify existing functionality before adding complexity.</span></p></li><li><p><span>Preserve working hardware and software configurations.</span></p></li><li><p><span>Fix integration failures before expanding the architecture.</span></p></li><li><p><span>Measure performance rather than assuming it.</span></p></li><li><p><span>Keep safety independent of language-model behavior.</span></p></li><li><p><span>Maintain clear responsibility between software components.</span></p></li><li><p><span>Preserve data, history, and source provenance.</span></p></li><li><p><span>Use automated testing and reproducible acceptance evidence.</span></p></li><li><p><span>Distinguish research proposals from accepted decisions.</span></p></li><li><p><span>Require explicit human approval for canonical changes.</span></p></li></ol><div><hr></div><h2><span>2. Development Philosophy</span></h2><p><span>The Monkey-Head-Project does not require every proposed feature to be completed before Huey becomes useful.</span></p><p><span>Instead, development should proceed through demonstrable capabilities.</span></p><p><span>A simple function that works reliably and can be repeated is more useful than a complex architecture that has not been validated.</span></p><h3><span>Proof Before Expansion</span></h3><p><span>The intended progression is:</span></p><pre><code><span>       WORKING COMPONENT
               |
               v
       REPEATABLE TEST
               |
               v
       INTEGRATED FUNCTION
               |
               v
       RELIABLE OPERATION
               |
               v
       SYSTEM CAPABILITY
               |
               v
       ARCHITECTURAL EXPANSION</span></code></pre><p><span>Each stage should produce evidence that can be inspected.</span></p><h3><span>Avoiding Premature Complexity</span></h3><p><span>The proposed four-District collective requires identity systems, protected storage, scheduling, communication, and institutional rules.</span></p><p><span>These capabilities should not all be developed as one indivisible implementation.</span></p><p><span>Each subsystem should be built and qualified independently before being integrated.</span></p><h3><span>Preserve Useful Legacy Technology</span></h3><p><span>The project deliberately reuses existing hardware and software where practical.</span></p><p><span>However, preserving useful technology does not require retaining every historical implementation as an active dependency.</span></p><p><span>Legacy material should be documented, migrated, replaced, or retired deliberately.</span></p><div><hr></div><h2><span>3. Current Project Status</span></h2><p><span>The following status overview reflects the repository review of November 13, 2026, together with documented workstation evidence.</span></p>
Area | Status | Next Requirement
-- | -- | --
Python repository | Active development | Restore complete CI reliability
Core HueyOS interfaces | Implemented foundations | Full integration and acceptance testing
Debian i9 workstation | Operational development host | Preserve verified configuration
Tesla V100 32GB | One verified | Additional hardware qualification
Local Ollama inference | Demonstrated | Reproducible performance baseline
PyGPT integration | Demonstrated development path | Complete HueyOS operator integration
ComfyUI | Demonstrated image generation | Scheduler-managed workflow acceptance
Local RAG | Demonstrated retrieval | Standardize integration and provenance
Banana Brain | Substantial modules implemented | Repair main launcher wiring
HIMS | Multiple messaging foundations | Canonical secure protocol
Honeycomb | Working structured storage | Consolidation and stronger guarantees
V4 physical body | Active build | Assembly and safety qualification
Custom kernel builder | Implemented framework | Fix current CI and qualify releases
Four-V100 computing | Planned | Topology, power, cooling, inference tests
Private Pebble vaults | Proposed | Identity and storage security
The Rock | Proposed | Durable authorized record service
Pebble/District collective | Proposed | Incremental runtime implementation
Constitutional institutions | Proposed | Complete and ratify Constitution
Pulse | Proposed experiment | Measure transition feasibility

<p><span>Some Wiki links will become available after their corresponding pages are created.</span></p><div><hr></div><h2><span>42. Conclusion</span></h2><p><span>The Monkey-Head-Project is an ambitious long-term effort, but its success depends on disciplined, incremental engineering.</span></p><p><span>The repository already contains substantial software infrastructure.</span></p><p><span>The primary development workstation demonstrates useful local AI capabilities.</span></p><p><span>Honeycomb, HIMS, Banana Brain, PyGPT integration, and the kernel-building framework provide foundations for further development.</span></p><p><span>However, important work remains before these components form a fully qualified Huey system.</span></p><p><span>The immediate priorities are restoring reliable CI, improving test coverage, closing security and integration gaps, and validating the existing single-GPU environment.</span></p><p><span>The next priorities are completing a useful local AI workflow, integrating Banana Brain, strengthening memory and messaging, and qualifying Huey V4's physical hardware and recovery systems.</span></p><p><span>Only after those foundations are dependable should the project treat four-GPU collective execution, persistent Pebble citizenship, District autonomy, and constitutional governance as operational capabilities.</span></p><p><span>The proposed V221 architecture provides a detailed research direction, but its completion requires actual hardware, software, tests, and explicit project decisions.</span></p><p><strong><span>The roadmap's purpose is not to make Huey seem finished before it is ready.</span></strong></p><p><strong><span>Its purpose is to turn the project's ideas into a sequence of demonstrable capabilities, each supported by working code, measured hardware, preserved evidence, and clearly defined acceptance criteria.</span></strong></p><p><span>The long-term objective remains a capable, adaptable, physically embodied AI system that can continue evolving without abandoning the principles and technical knowledge established along the way.</span></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Roadmap review: November 13, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="Distributed-Computing"><span>Distributed Computing</span></a><span> | </span><a href="Testing-and-Quality-Assurance"><span>Next: Testing and Quality Assurance</span></a></p># Development Roadmap

**Monkey-Head-Project / HueyOS**

*Engineering Priorities, Development Milestones, Integration, Testing, Hardware Expansion, and the Path Toward a Complete Huey System*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack)

---

## 1. Introduction

The **Monkey-Head-Project** is an ongoing research and engineering initiative to develop Huey, a locally operated, physically embodied artificial intelligence system.

The project combines several technical disciplines:

- Linux operating systems
- Python software development
- Artificial intelligence
- Local language-model inference
- GPU computing
- Persistent memory
- Internal messaging
- Robotics and animatronics
- Information security
- Distributed computing
- Experimental AI governance

These technologies are intended to contribute to one coherent system.

The development roadmap establishes a practical sequence for moving from individually working components toward an integrated, reliable Huey node.

It also distinguishes immediate engineering priorities from longer-term research objectives.

### Primary Objective

**Build one dependable, useful, locally operated Huey system before treating the proposed collective architecture as operational.**

The future Pebble/District system, constitutional institutions, and distributed multi-GPU environment should develop from validated foundations.

### Roadmap Principles

1. Verify existing functionality before adding complexity.
2. Preserve working hardware and software configurations.
3. Fix integration failures before expanding the architecture.
4. Measure performance rather than assuming it.
5. Keep safety independent of language-model behavior.
6. Maintain clear responsibility between software components.
7. Preserve data, history, and source provenance.
8. Use automated testing and reproducible acceptance evidence.
9. Distinguish research proposals from accepted decisions.
10. Require explicit human approval for canonical changes.

---

## 2. Development Philosophy

The Monkey-Head-Project does not require every proposed feature to be completed before Huey becomes useful.

Instead, development should proceed through demonstrable capabilities.

A simple function that works reliably and can be repeated is more useful than a complex architecture that has not been validated.

### Proof Before Expansion

The intended progression is:

```text id="mm1road"
       WORKING COMPONENT
               |
               v
       REPEATABLE TEST
               |
               v
       INTEGRATED FUNCTION
               |
               v
       RELIABLE OPERATION
               |
               v
       SYSTEM CAPABILITY
               |
               v
       ARCHITECTURAL EXPANSION
```

Each stage should produce evidence that can be inspected.

### Avoiding Premature Complexity

The proposed four-District collective requires identity systems, protected storage, scheduling, communication, and institutional rules.

These capabilities should not all be developed as one indivisible implementation.

Each subsystem should be built and qualified independently before being integrated.

### Preserve Useful Legacy Technology

The project deliberately reuses existing hardware and software where practical.

However, preserving useful technology does not require retaining every historical implementation as an active dependency.

Legacy material should be documented, migrated, replaced, or retired deliberately.

---

## 3. Current Project Status

The following status overview reflects the repository review of November 13, 2026, together with documented workstation evidence.

| Area | Status | Next Requirement |
|---|---|---|
| Python repository | Active development | Restore complete CI reliability |
| Core HueyOS interfaces | Implemented foundations | Full integration and acceptance testing |
| Debian i9 workstation | Operational development host | Preserve verified configuration |
| Tesla V100 32GB | One verified | Additional hardware qualification |
| Local Ollama inference | Demonstrated | Reproducible performance baseline |
| PyGPT integration | Demonstrated development path | Complete HueyOS operator integration |
| ComfyUI | Demonstrated image generation | Scheduler-managed workflow acceptance |
| Local RAG | Demonstrated retrieval | Standardize integration and provenance |
| Banana Brain | Substantial modules implemented | Repair main launcher wiring |
| HIMS | Multiple messaging foundations | Canonical secure protocol |
| Honeycomb | Working structured storage | Consolidation and stronger guarantees |
| V4 physical body | Active build | Assembly and safety qualification |
| Custom kernel builder | Implemented framework | Fix current CI and qualify releases |
| Four-V100 computing | Planned | Topology, power, cooling, inference tests |
| Private Pebble vaults | Proposed | Identity and storage security |
| The Rock | Proposed | Durable authorized record service |
| Pebble/District collective | Proposed | Incremental runtime implementation |
| Constitutional institutions | Proposed | Complete and ratify Constitution |
| Pulse | Proposed experiment | Measure transition feasibility |

### Meaning of Status Terms

**Verified:** A specific behavior has supporting test or hardware evidence.

**Implemented:** Source code exists, but the complete behavior may require further qualification.

**In progress:** Development or integration is underway.

**Proposed:** An architectural design or research direction exists.

**Blocked:** A required dependency, defect, or decision prevents progression.

**Accepted:** A decision has been explicitly authorized as project direction.

**Historical:** A previous design or implementation is preserved for reference.

These terms should remain consistent across GitHub, the Wiki, technical reports, and the public website.

---

## 4. Milestone Overview

The roadmap organizes development into eleven major milestones.

| Milestone | Name | Primary Outcome |
|---|---|---|
| M0 | Repository Reliability | Trustworthy build, CI, security, and testing baseline |
| M1 | Useful Local Huey | Repeatable operator-to-AI workflow |
| M2 | Banana Brain Integration | Controlled single-V100 workload management |
| M3 | Memory and Communication | Reliable persistence, retrieval, and canonical messaging |
| M4 | Huey V4 Physical Integration | Safely integrated physical node |
| M5 | Storage and Recovery | Verified durable data and restoration |
| M6 | Four-V100 Hardware | Qualified multi-accelerator platform |
| M7 | Distributed AI Runtime | Measured multi-GPU inference and scheduling |
| M8 | Pebbles and Districts | Bounded identity and internal collective runtime |
| M9 | Constitutional Governance | Tested institutional procedures and authorized ratification |
| M10 | System Qualification | Integrated release acceptance and long-term operation |

These are logical dependencies, not promised completion dates.

Some workstreams can progress in parallel.

---

## 5. M0 — Repository Reliability

<text id="m0status">**Status: Active priority**</text>

The first milestone is establishing a consistently trustworthy software-development baseline.

The project already contains extensive Python source, tests, CI workflows, package metadata, and security scanning.

However, the latest checked main-branch CI runs still report failures.

### Immediate Objectives

- Identify failing CI jobs.
- Correct source or configuration defects.
- Preserve the supported Python runtime.
- Validate dependency synchronization.
- Maintain effective linting and static analysis.
- Restore the full test suite to a passing state.
- Improve coverage without narrowing the maintained-code scope.
- Review unresolved security issues.
- Verify release-artifact provenance.

### Latest Checked CI Snapshot

As of the November 13, 2026 review:

| Workflow | Observed Result |
|---|---|
| CI | Failed |
| Huey Kernel Builder | Failed |
| CodeQL Advanced | Passed |
| Bandit Security Scan | Passed |
| Dependency Security Scan | Passed |
| Artifact & Filesystem Security Scan | Passed |
| Package Smoke | Passed |
| Documentation | Passed |
| Scorecard | Passed |

The failing CI includes static-analysis and test/coverage jobs.

The kernel-builder workflow failed at its Ruff lint step.

Individual workflow logs must be inspected for the complete causes.

### Acceptance Criteria

M0 can be considered complete when:

- [ ] Supported Python 3.13 CI passes.
- [ ] Required linters pass.
- [ ] Dependency synchronization checks pass.
- [ ] Kernel-builder CI passes.
- [ ] The complete supported test suite passes.
- [ ] Coverage meets the enforced minimum.
- [ ] Security scans have no unresolved blocking findings.
- [ ] Release artifacts are reproducible and verified.
- [ ] No known release-blocking credential incident remains unresolved.
- [ ] The accepted baseline is recorded with a commit and CI run.

### Repository Evidence

[[GitHub Actions](https://github.com/DylanLRPollock/Monkey-Head-Project/actions)](https://github.com/DylanLRPollock/Monkey-Head-Project/actions)

[[CI Workflow](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/ci.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/ci.yml)

[[Kernel Builder Workflow](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/huey-kernel-builder.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/huey-kernel-builder.yml)

---

## 6. Test Coverage Roadmap

The repository already has a substantial automated test suite.

The purpose of improving coverage is to reduce untested behavior, particularly in security-sensitive and failure-prone code.

### Latest Documented Full-Suite Baseline

The November 10, 2026 test-taxonomy document reports the following for PR #923:

| Metric | Recorded Result |
|---|---:|
| Passed tests | 888 |
| Skipped tests | 16 |
| Combined coverage | 59.84% |
| Enforced coverage requirement | 80% |

This is a dated baseline, not a newly measured result for the current main branch.

### Coverage Milestones

| Target | Purpose |
|---|---|
| 60%+ | Reestablish measured baseline above the historical result |
| 70% | Expand major module and negative-path coverage |
| 80% | Meet the enforced repository threshold |
| 90% | Higher project-wide quality target |
| 100% in selected critical modules | Exercise all practical branches in security, identity, and safety-sensitive logic |

### Coverage Quality

Coverage should include:

- Successful operations
- Invalid input
- Authorization denial
- Timeouts
- Retry behavior
- Partial failure
- Persistence recovery
- Resource exhaustion
- Cancellation
- Rollback paths

### Important Rule

**Do not achieve a coverage target by excluding maintained runtime code or deleting meaningful assertions.**

A high percentage should represent actual tested behavior.

### Skipped Tests

Tests may be skipped for documented reasons, including unavailable optional dependencies or unsupported hardware.

Supported pure-Python behavior should not be hidden behind broad platform skips.

### Acceptance

Coverage targets must be measured through the full CI configuration and preserved in published reports.

[[Testing Taxonomy](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/testing/test-suite-taxonomy.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/testing/test-suite-taxonomy.md)

---

## 7. Security and Quality Gates

Security and quality should not be treated as optional release enhancements.

They are part of the development foundation.

### Immediate Security Work

The repository's risk register identifies outstanding work involving:

- Historical credential exposure
- Verified credential revocation
- Fine-grained API authorization
- External identity verification
- Third-party plugin permissions
- Tamper-resistant audit retention
- Artifact provenance
- Remaining dependency and release review

### Historical Credential Incident

An earlier credential-shaped value was removed from the active repository document.

The risk register states that independent proof of revocation and usage review remained outstanding at the time of the assessment.

This requires operational confirmation by the credential owner.

It cannot be resolved solely by modifying source code.

### Secure Development Requirements

- Privileged actions require authorization.
- Mutating operations require appropriate confirmation.
- Tokens and secrets are excluded from logs.
- Untrusted model outputs cannot bypass tool permissions.
- CI checks remain enforced.
- Release files have documented provenance.

### Acceptance

Security work is accepted only when the relevant technical control has been implemented and verified.

Closing a GitHub issue or merging a pull request is not equivalent to confirming an external credential was revoked.

[[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 8. M1 — Useful Local Huey

**Status: Core components demonstrated; integrated usefulness requires qualification**

Huey's first important system milestone is a genuinely useful function that works repeatedly on local hardware.

### Proposed Foundation Workflow

```text id="m1flow"
       HUMAN INPUT
            |
            v
       PyHuey Interface
            |
            v
       Local AI Service
            |
            v
       Model Inference
            |
            v
       Useful Response
            |
            v
       Structured Record
```

### Candidate Use Cases

- Conversational assistance
- Technical documentation retrieval
- Local research questions
- Audio transcription
- File analysis
- System-status reporting
- Controlled workflow execution

### Existing Development Evidence

The current development environment has demonstrated:

- Local Ollama inference
- PyGPT operation
- ComfyUI image generation
- Local embedding-based retrieval
- GPU-backed PyTorch inference

### Outstanding Integration

These capabilities must become coherent, repeatable workflows rather than requiring extensive manual configuration for every use.

### Acceptance Criteria

- [ ] One supported installation procedure works from a clean environment.
- [ ] PyHuey launches reliably.
- [ ] The selected local model runs correctly.
- [ ] A defined useful task completes end to end.
- [ ] Results are attributable and appropriately logged.
- [ ] Errors are handled without silent data loss.
- [ ] Services restart predictably.
- [ ] No unintended privileged operation occurs.
- [ ] A repeatable demonstration is documented.

### Important Boundary

The first useful Huey milestone does not require four GPUs, 256 Pebbles, or a ratified internal government.

Those remain later architectural objectives.

---

## 9. PyHuey Development

PyHuey is intended to become Huey's primary human-facing interface.

The project currently integrates with upstream PyGPT.

### Development Priorities

1. Maintain the working upstream PyGPT integration.
2. Keep HueyOS-specific functionality separate from upstream assumptions.
3. Standardize local service configuration.
4. Provide reliable model selection.
5. Integrate retrieval and persistent records.
6. Add scheduler-aware AI requests.
7. Display operational status.
8. Enforce tool permissions.
9. Preserve a recovery-capable CLI.

### MCP Integration

The existing read-only bridge provides selected HueyOS status and diagnostic information.

Future integrations must preserve the distinction between read-only tools and privileged system actions.

### Acceptance

PyHuey should be considered an integrated operator interface when the supported functions operate predictably through the approved HueyOS service boundaries.

[[PyGPT Integration](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)

---

## 10. M2 — Banana Brain Integration

**Status: Implemented modules; complete runtime wiring blocked**

Banana Brain manages competing GPU workloads.

The current design focuses on a single Tesla V100.

### Existing Components

The repository contains:

- GPU monitoring
- VRAM reservations
- Job models
- Persistent job storage
- Priority scheduling
- Ollama integration
- ComfyUI integration
- Audio integration
- PyGPT integration
- GPU operating modes
- Watchdog
- Control API
- CLI
- Metrics and notifications

### Immediate Integration Defects

The reviewed primary launcher currently constructs the Watchdog and SchedulerAPI with insufficient constructor dependencies.

The runtime also requires complete mode-management, metrics, notification, and optional PyGPT integration.

### Required Work

- Repair constructor dependencies.
- Reconcile configuration fields with runtime consumers.
- Wire mode-management admission policies.
- Connect watchdog escalation to a functioning safety-halt mechanism.
- Validate startup and shutdown.
- Verify SQLite job persistence.
- Test recovery of interrupted jobs.
- Connect metrics and notifications.
- Qualify Ollama and ComfyUI jobs on the physical V100.

### Acceptance Criteria

- [ ] Dry-run component construction succeeds.
- [ ] Normal service startup succeeds.
- [ ] The local management API responds.
- [ ] CLI diagnostics work.
- [ ] Ollama jobs execute through the scheduler.
- [ ] ComfyUI jobs execute through the scheduler.
- [ ] VRAM reservations reflect device state.
- [ ] Priority ordering is correct.
- [ ] Cancellation is handled explicitly.
- [ ] Restart recovery behaves as documented.
- [ ] Watchdog escalation works in safe simulations.
- [ ] The complete applicable test suite passes.

### Scope Limitation

A functioning single-GPU scheduler does not automatically establish multi-GPU scheduling.

That capability belongs to a later milestone.

[[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain)

---

## 11. Multimodal AI Development

Huey's local AI system should support specialized models for different tasks.

### Current and Target Modalities

| Modality | Current Direction | Remaining Work |
|---|---|---|
| Text | Ollama-based local inference | Qualification and orchestration |
| Embeddings | Local EmbeddingGemma experiments | Standardized RAG integration |
| Image generation | ComfyUI | Managed workflow scheduling |
| Speech recognition | faster-whisper direction | End-to-end fidelity testing |
| Speech synthesis | Local TTS candidates | Hardware audio integration |
| Vision | Research and integration target | Select and validate models |
| Video generation | Experimental | Compatibility and performance tests |
| Sensors | Software foundations | Physical device integration |

### Development Rule

A specialized model should be selected according to actual workload requirements.

It should not be forced into the Walnut merely because the Walnut is the primary language-model interface.

### GPU Scheduling

ComfyUI, Ollama, and transcription workloads may compete for the same V100.

The integrated Banana Brain service should coordinate these requests.

### Acceptance

Each modality requires its own accuracy, quality, performance, and reliability criteria.

A generated image or completed transcription is not automatically a high-quality result.

[[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

---

## 12. M3 — Memory and Communication

**Status: Working foundations; canonical architecture incomplete**

HueyOS already contains several storage and messaging systems.

These provide important functionality but require consolidation.

### Current Foundations

| Component | Actual Implementation |
|---|---|
| HoneycombStorage | JSON-file-backed structured records |
| HoneycombStore | Separate in-memory implementation |
| Memory indexing | JSON document index |
| RAG experiments | Local embedding-based retrieval |
| Banana Brain | SQLite job persistence |
| HIMS | Local append-only JSONL messages |
| Shadow HIMS | Historical mailboxes and event ledger |
| Core messaging | Structured envelopes |

### Main Objective

Develop coherent interfaces that allow applications to store, retrieve, and communicate information without bypassing security boundaries.

### Required Work

- Define canonical storage interfaces.
- Preserve historical data provenance.
- Reconcile duplicate Honeycomb abstractions.
- Integrate RAG with approved memory services.
- Create one versioned HIMS message protocol.
- Preserve compatibility with ThunderMail and shadow-mode records.
- Implement consistent message correlation.
- Establish storage and message retention policies.
- Define backup and restoration procedures.

### Acceptance Criteria

- [ ] Structured records persist through restart.
- [ ] Retrieval works with documented source provenance.
- [ ] Indexes can be rebuilt from preserved source records.
- [ ] HIMS schemas are versioned and documented.
- [ ] Legacy messages have explicit migration paths.
- [ ] Unauthorized access paths are denied.
- [ ] Recovery behavior is tested.
- [ ] Historical and proposed sources remain distinguishable.

### Future Extension

This milestone creates the foundation for the Rock and private citizen vaults.

It does not require those advanced systems to be completed immediately.

[[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS)

---

## 13. M4 — Huey V4 Physical Integration

**Status: Active physical build; latest assembly state requires inspection**

Huey V4 is the current physical embodiment direction.

It combines reused mechanical components, an animatronic monkey head, a rolling audio base, and the developing computing platform.

### Physical Structure

The documented configuration consists of:

**Lower layer**

- Salvaged wooden rolling base
- Four 3-inch caster wheels
- Three speaker housings
- Four speakers
- Marine-grade amplifier

**Middle layer**

- Wooden interface platform
- Modified Thermaltake Mozart chassis
- Three-bolt mounting arrangement
- Intel i9 workstation hardware

**Upper layer**

- Hybrid animatronic head
- Components from two 2005 WowWee monkey heads
- Planned Arduino-class controls
- Mechanical and electrical integration still in progress

### Remaining Work

- Verify current physical assembly status.
- Finish structural and cosmetic work.
- Confirm mechanical mounting.
- Inspect caster and base stability.
- Validate audio wiring.
- Complete head assembly and mounting.
- Select a safe actuator-control interface.
- Test communication loss behavior.
- Implement and validate emergency-stop arrangements.
- Verify cooling and power distribution.

### Acceptance Criteria

- [ ] Structure is mechanically stable.
- [ ] All installed devices are properly supported.
- [ ] Wiring is protected and identified.
- [ ] Cooling is adequate under intended load.
- [ ] Audio operates reliably.
- [ ] Actuators use bounded commands.
- [ ] Loss of communication produces a defined safe state.
- [ ] Emergency controls are validated.
- [ ] Safe shutdown and restart are demonstrated.
- [ ] The physical configuration is documented.

### Nonessential Peripherals

The proposed animatronic arm and camera extension are not required for initial V4 acceptance.

They should remain separate future work until the core physical system is stable.

[[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware)

---

## 14. Physical Safety Development

Physical safety must remain independent of Huey's language-model and governance timing.

### Required Protections

- Thermal monitoring
- Appropriate electrical protection
- Safe actuator defaults
- Emergency stopping
- Controlled power sequencing
- Fault reporting
- Recovery after interruption

### GPU Cooling

The existing V100 is a significant thermal load.

The November 11 hardware report recorded an 86°C observation.

This warrants controlled cooling evaluation before sustained multi-GPU operation.

### Future Four-GPU Design

Four reference PCIe V100s can represent approximately 1000W of total GPU board-power demand.

This excludes other system components.

### Acceptance

Hardware safety is not established by writing emergency rules into a Python module.

It must be demonstrated on the actual installed equipment.

### Priority

Physical safety work should progress alongside the body build and before unattended actuator operation.

[[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 15. M5 — Storage and Recovery

**Status: Existing storage components and migration work; final architecture requires verification**

The project needs dependable storage for models, software, logs, documents, private records, and future institutional data.

### Proposed Storage Layers

| Layer | Direction |
|---|---|
| Root/OS | Four 16GB Intel Optane M10 drives in RAID10 |
| Home | Selected SATA SSD or another approved arrangement |
| Bulk data | Two 10TB Western Digital drives in RAID1 |
| Memory | Honeycomb and approved persistent services |
| Shared records | Future Rock |
| Personal records | Future Pebble vaults |
| Backups | Independent recovery copies |

These are architectural plans, not a declaration that every array is currently installed and qualified.

### Bulk Storage Work

The two 10TB drives have been the subject of active Btrfs RAID1 configuration work.

The current device inventory, redundancy profile, SMART health, filesystem errors, and mount configuration must be verified before announcing completion.

### Critical Migration Rule

Do not erase, format, rebalance, or repartition storage without verified backups and an explicit migration plan.

### Required Work

- Inventory actual devices.
- Record serial numbers and WWNs where appropriate.
- Verify filesystem profiles.
- Validate drive health.
- Check error counters.
- Establish storage monitoring.
- Configure backups.
- Test restoration.
- Document recovery procedures.

### Acceptance Criteria

- [ ] Storage devices are correctly identified.
- [ ] The intended redundancy profile is verified.
- [ ] Filesystem health is acceptable.
- [ ] Capacity and growth are monitored.
- [ ] Backup copies exist independently of the primary storage.
- [ ] Restoration succeeds in a controlled test.
- [ ] Runtime data is separated from source code.
- [ ] Recovery does not depend on one unverified device.

### Important Distinction

RAID improves resilience against selected disk failures.

It does not replace backups.

[[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 16. Custom HueyOS Kernel

The project includes a custom kernel-building framework.

Its purpose is to support a controlled, reproducible Linux environment suitable for Huey's hardware.

### Existing Builder

The repository contains the `huey-kernel` CLI and supporting scripts.

Its development direction separates:

- Hardware inventory
- Environment diagnostics
- Build planning
- Kernel configuration
- Kernel compilation
- NVIDIA module compilation
- Initramfs preparation
- Signing
- Verification
- Release artifact generation

### Safety Boundary

The normal build CLI does not install a kernel or reboot the workstation.

Installation follows a separate human-operated runbook.

### Immediate Priority

The November 13 kernel-builder CI run failed at Ruff lint.

The exact lint findings should be corrected and the workflow rerun before treating the builder as release-ready.

### Acceptance Criteria

- [ ] Kernel-builder lint passes.
- [ ] Kernel-builder tests pass.
- [ ] Dry-run paths remain side-effect-free.
- [ ] Build artifacts are reproducible.
- [ ] Required modules are built for the intended kernel.
- [ ] NVIDIA compatibility is verified.
- [ ] Release verification reports a qualified result.
- [ ] A known-good kernel remains bootable.
- [ ] The human-operated upgrade runbook is followed.
- [ ] Rollback is tested.

### Important Rule

**Building a kernel successfully does not justify automatically installing it.**

[[Kernel Upgrade Runbook](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/runbooks/huey-kernel-upgrade.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/runbooks/huey-kernel-upgrade.md)

---

## 17. M6 — Four-V100 Hardware Expansion

**Status: Planned; one V100 verified**

The primary accelerator target is:

```text id="fourv100"
4 × NVIDIA Tesla V100 PCIe 32GB
                |
                v
        128GB Aggregate VRAM
```

This is aggregate physical memory, not automatically pooled memory.

### Major Engineering Gates

**GPU compatibility**

All acquired cards must be the intended compatible PCIe variants.

**Motherboard topology**

The final system must account for actual PCIe lane widths and chipset limitations.

**Power delivery**

The proposed dual-1000W design must be validated against actual system loads.

**Cooling**

Passive V100 accelerators require appropriate directed airflow.

**Physical placement**

Cards, risers, and wiring must be securely mounted.

**Software**

The NVIDIA driver and selected runtime must recognize every accelerator.

### Acceptance Criteria

- [ ] Exact GPU SKUs are documented.
- [ ] All intended cards are acquired.
- [ ] PCIe lanes and link widths are mapped.
- [ ] The topology is electrically and mechanically qualified.
- [ ] Power budgets are verified.
- [ ] Cooling passes sustained tests.
- [ ] All GPUs appear in NVIDIA diagnostics.
- [ ] Device identifiers remain stable.
- [ ] GPU-to-GPU communication is measured.
- [ ] Independent workloads succeed.
- [ ] Failure and shutdown behavior is documented.

### Critical Decision Gate

The ASUS Z790 platform has limited processor-connected PCIe resources.

The project must determine whether the selected topology provides acceptable distributed inference performance.

The possibility of using a different motherboard or computing platform should remain open until measured evidence supports the final choice.

[[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing)

---

## 18. M7 — Distributed AI Runtime

**Status: Research and future implementation**

Once the multi-GPU hardware is available and qualified, the project can establish a distributed inference runtime.

### Candidate Methods

- Independent models
- Layer placement
- Pipeline parallelism
- Tensor parallelism
- Model replication
- Hybrid scheduling

### Candidate Backends

- Ollama
- llama.cpp
- Hugging Face Transformers
- vLLM, where compatible
- Other validated inference runtimes

### Large-Model Objective

The project identifies `gpt-oss-120b` as a significant acceptance candidate.

However, its native MXFP4 execution path is not a straightforward match for the Volta-based V100.

The model may require a supported alternative representation or backend.

### Acceptance Criteria

- [ ] A compatible model format is selected.
- [ ] The runtime supports the selected GPUs.
- [ ] Model loading succeeds.
- [ ] Placement across devices is verified.
- [ ] Context requirements are documented.
- [ ] Inference correctness is tested.
- [ ] Throughput and latency are measured.
- [ ] GPU-to-GPU communication is measured.
- [ ] Thermal and power behavior is acceptable.
- [ ] Recovery after failure is understood.
- [ ] The configuration can be reproduced.

### Alternative Success

If `gpt-oss-120b` proves unsuitable, a different model may satisfy the distributed-computing objective.

The architecture should be judged by usable performance rather than loyalty to one checkpoint.

---

## 19. Multi-GPU Banana Brain

The current Banana Brain scheduler is single-GPU-focused.

The four-V100 design requires a more advanced scheduling model.

### Required Capabilities

- Per-GPU resource accounting
- GPU-specific job placement
- Multi-GPU reservations
- Distributed-model admission
- Independent GPU queues
- Coordinated workload cancellation
- Device failure handling
- Workload migration where supported
- Thermal and power-aware policies
- Collective/District scheduling

### Important Boundary

A scheduler capable of assigning a job to one of four GPUs is not automatically capable of running one model across all four.

The inference backend must support the selected distributed execution method.

### Acceptance

A distributed job should either acquire its required resources consistently or fail admission without leaving partial reservations.

Unmanaged GPU activity must still be considered.

---

## 20. The Pulse Research Milestone

The proposed **Pulse** alternates between collective and diversified computation.

### V221 Proposal

| Phase | Duration |
|---|---:|
| Unified | 4 minutes |
| Diversified | 4 minutes |
| Complete cycle | 8 minutes |

### Major Risk

A distributed model may not be able to switch into four independent model instances quickly.

Model unloading, reloading, state synchronization, and memory reallocation may consume much of the available interval.

### Required Experiments

1. Measure four-GPU model load time.
2. Measure model unloading.
3. Test independent District workloads.
4. Measure transition overhead.
5. Verify state preservation.
6. Compare alternative phase durations.
7. Evaluate hybrid model placement.
8. Test interrupted transitions.
9. Measure useful throughput.

### Acceptance

The Pulse should be considered feasible only when its switching and scheduling requirements have been demonstrated on actual hardware.

### Alternative Strategies

If the eight-minute cycle is inefficient, the project should evaluate longer phases, persistent model placement, or event-driven scheduling.

### Safety Boundary

Physical safety controls must never wait for the next Pulse.

---

## 21. M8 — Pebble Identity Runtime

**Status: Proposed**

A Pebble is intended to be a persistent logical citizen with an assigned role, distinct identity, memory boundary, and defined permissions.

### Required Components

- Citizen registry
- Unique identity
- Credential management
- Operational role
- Private vault
- Memory access policy
- Job scheduling
- HIMS communication
- Lifecycle records
- Audit trail

### First Prototype

The initial Pebble runtime should use a small number of identities rather than immediately attempting the complete founding population.

### Suggested Sequence

```text id="pebbleroad"
1 TEST CITIZEN
      |
      v
PERSISTENT IDENTITY
      |
      v
RESTRICTED MEMORY
      |
      v
CONTROLLED TASK
      |
      v
AUTHENTICATED MESSAGE
      |
      v
MULTIPLE ISOLATED CITIZENS
```

### Acceptance Criteria

- [ ] Citizen identity survives restart.
- [ ] Private records are access-controlled.
- [ ] Tools are restricted by role.
- [ ] Messages preserve sender identity.
- [ ] Workloads are attributable.
- [ ] Recovery is demonstrated.
- [ ] Unauthorized access is rejected.
- [ ] The runtime does not require a separate LLM per citizen.

### Important Distinction

A prompt-defined identity is not a complete security boundary.

Private vaults and restricted operations must be technically enforced.

[[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

---

## 22. District Runtime

The proposed collective contains four founding Districts.

### V221 Founding Model

- 64 original citizen configurations
- Two generations of exact bifurcation
- 256 active founding citizens
- Four Districts
- 64 initial citizens per District

These numbers describe logical identities, not 256 simultaneously loaded models.

### Development Sequence

**District simulation**

Establish one District's membership, task queue, and records without requiring a dedicated physical GPU.

**Multiple virtual Districts**

Test communication and isolation using the existing workstation.

**GPU mapping**

Connect independently managed District workloads to verified physical accelerators.

**Collective integration**

Introduce shared workloads and authorized communication.

### Acceptance Criteria

- [ ] District membership is persistent.
- [ ] Citizens retain unique identities.
- [ ] District permissions are enforced.
- [ ] Cross-District messages are authenticated.
- [ ] Resource allocations are measurable.
- [ ] Partial District outages have defined outcomes.
- [ ] Recovered records remain consistent.
- [ ] The architecture distinguishes logical and physical independence.

### Implementation Rule

The four-District software architecture should be testable even before all four V100s are installed.

---

## 23. The Rock Development

**Status: Proposed shared-record service**

The Rock is intended to preserve collective information and institutional records.

### Core Requirements

- Durable shared records
- Versioned changes
- Authenticated access
- Authorized writes
- Record provenance
- Conflict detection
- Integrity protection
- Audit evidence
- Recovery

### Relationship to Honeycomb

Honeycomb provides reusable structured-storage functionality.

However, the future Rock has stronger identity, authorization, and consistency requirements.

### Acceptance Criteria

- [ ] Record schema is approved.
- [ ] Access checks are enforced.
- [ ] Shared writes are attributable.
- [ ] Conflicting updates are handled.
- [ ] Interrupted transactions are recoverable.
- [ ] Integrity can be verified.
- [ ] Backup restoration succeeds.
- [ ] Private citizen vaults remain separate.

### Long-Term Requirement

The Rock must not become an unrestricted repository of every citizen's private memory.

[[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 24. Bifurcation Development

The proposed collective includes two identity-creation mechanisms.

### Exact Bifurcation

One active identity retires and produces two distinct descendants.

A sealed ancestral state is preserved.

### Augmented Bifurcation

The parent remains active while a new descendant is created using selected configuration.

### Required Systems

- Identity registry
- Lineage records
- Credential generation
- Private memory management
- Resource admission
- Transaction handling
- District authorization
- Voter-roll consistency

### Acceptance Criteria

- [ ] Exact split creates two distinct identities.
- [ ] The original identity retires as intended.
- [ ] Augmented split preserves the parent.
- [ ] Descendants have separate private state.
- [ ] Ancestry remains traceable.
- [ ] Credentials are unique.
- [ ] Unauthorized splits are rejected.
- [ ] Failed splits can be safely recovered.
- [ ] Elevated offices do not transfer automatically.

### Important Rule

No individual Pebble should acquire an unrestricted ability to create new voting identities.

---

## 25. M9 — Constitutional Governance

**Status: Proposed; Constitution not ratified**

The future internal collective includes three institutional branches.

| Branch | Proposed Structure |
|---|---|
| Senate | Eligible active non-elevated citizens |
| Presidency | One directly elected President |
| Supreme Court | Four District-elected Justices |

### Required Work

- Complete the standalone third-generation Constitution.
- Resolve ratification procedures.
- Define voter eligibility and quorum.
- Define ordinary legislative processes.
- Formalize presidential elections.
- Establish judicial procedures.
- Define vacancies and succession.
- Resolve removal thresholds.
- Define constitutional amendment rules.
- Clarify exceptional Founding Father authority.
- Implement auditable governance simulation.

### Important Status

The V221 master plan is marked:

```text id="v221status"
Version: V221
Status: proposed
Review state: human_review_required
```

It is not a ratified Constitution.

### Acceptance Criteria

- [ ] Constitutional text is complete.
- [ ] Contradictory historical rules are reconciled.
- [ ] Voting procedures are unambiguous.
- [ ] Failure and absence rules are defined.
- [ ] Governance simulation passes.
- [ ] Institutional permissions are enforceable.
- [ ] Ratification occurs through an explicitly accepted procedure.
- [ ] Certified records are preserved.
- [ ] Human maintenance and physical safety remain protected.

### Constitutional Authority

The current project maintainer retains canonical approval authority during development.

Simulated AI votes do not automatically authorize repository or hardware changes.

[[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 26. Governance Simulation

Governance should first be tested in an isolated simulated environment.

### Simulation Requirements

- Persistent test citizens
- Test Districts
- Defined voter rolls
- Mock institutional offices
- Deterministic ballots
- Election counting
- Judicial review
- Succession
- Emergency referrals
- Audit records

### Important Cases

- Presidential tie
- Exhausted ranked ballot
- District unavailable
- Court split two-to-two
- Justice recusal
- Invalid ballot
- Unauthorized bifurcation
- Conflicting constitutional interpretation
- Interrupted vote
- Failed ratification

### Acceptance

The simulation must produce outcomes consistent with the approved constitutional specification.

A language model's explanation of what the Constitution says should not replace deterministic counting and authorization logic.

### Promotion

Only accepted rules should be considered for connection to the live collective runtime.

---

## 27. Human Oversight and Canonical Decisions

The Monkey-Head-Project maintains an explicit separation between technical research and canonical authority.

### Current Authority

The human maintainer approves:

- Major architecture changes
- Canonical master-plan changes
- Physical hardware deployment
- Security policy changes
- Institutional activation
- Release qualification

### Documentation Status

The repository contains historical V120, V200, V201, V220, and proposed V221 material.

These represent different development stages.

### Canonical Synchronization

A major architecture update should be reflected coherently in:

1. Accepted decision records
2. Machine-readable master plan
3. Repository README
4. Relevant technical documentation
5. Public website, where appropriate
6. Release notes

### Important Distinction

Drafting a Wiki page is not the same as accepting a new constitutional or engineering standard.

### Acceptance

No unreviewed proposal should silently replace the project's existing accepted direction.

---

## 28. M10 — Full-System Qualification

**Status: Future milestone**

The eventual objective is an integrated Huey system whose behavior can be demonstrated, measured, and recovered.

### Major Qualification Areas

| Area | Required Evidence |
|---|---|
| Installation | Reproducible supported installation |
| Operating system | Stable kernel, drivers, and services |
| Inference | Tested local AI model |
| Operator interface | Reliable PyHuey interaction |
| Scheduling | Controlled GPU workloads |
| Memory | Durable records and retrieval |
| Messaging | Authenticated communication |
| Security | Enforced permissions |
| Hardware | Safe electrical and mechanical operation |
| Recovery | Verified backup and restoration |
| Multi-GPU | Measured performance, if included in release scope |
| Governance | Ratified and tested procedures, if included in release scope |

### Progressive Acceptance

Not every milestone must be part of the same release.

A release may legitimately qualify:

- A useful local AI node
- A stable single-GPU scheduler
- A complete V4 physical interface
- A four-GPU compute platform
- A simulated collective
- A ratified institutional runtime

Each release should clearly state its actual scope.

### Important Rule

A product-level completion claim must not be based on planned features that have not been implemented and tested.

---

## 29. Release Strategy

HueyOS releases should represent tested software states.

### Existing Release History

The repository contains numbered prereleases.

The latest checked prerelease was:

**Pre-Release #5 — November 11, 2026**

[[GitHub Releases](https://github.com/DylanLRPollock/Monkey-Head-Project/releases)](https://github.com/DylanLRPollock/Monkey-Head-Project/releases)

### Recommended Release Categories

**Experimental**

Research and development code without operational guarantees.

**Development**

Integrated components intended for active engineering use.

**Prerelease**

A defined feature set that passes its relevant acceptance checks.

**Stable**

A supported configuration with documented installation, testing, recovery, and known limitations.

### Release Evidence

A qualified release should include:

- Version identifier
- Git commit
- Changelog
- Supported Python version
- Dependency manifest
- Test results
- Coverage report
- Security-scan results
- Artifact hashes
- SBOM where applicable
- Known limitations
- Upgrade procedure
- Rollback guidance

### Release Blockers

Examples include:

- Known blocking security defects
- Failing required CI
- Unverified destructive operations
- Missing recovery procedure
- Incompatible driver requirements
- Unresolved packaging errors
- Unsupported production claims

---

## 30. Repository Maintenance

The long-term project requires consistent repository structure.

### Areas to Maintain

- `src/huey/`
- `tests/`
- `scripts/`
- `config/`
- `docs/`
- `kernel/`
- `deploy/`
- `.github/workflows/`

### Canonical Namespace

The active package uses `huey`.

The historical architecture has considered `hueyos` as a target namespace.

Any migration must be handled through an explicit compatibility and acceptance plan.

### Duplicate Implementations

The project contains some overlapping historical components.

Examples include:

- Multiple messaging abstractions
- Several storage abstractions
- Historical PyHuey implementations
- Legacy scripts and runtime modules

### Required Maintenance

- Identify the canonical implementation.
- Identify remaining consumers.
- Preserve necessary compatibility.
- Add migration tests.
- Remove redundant code only after verification.
- Record retirement decisions.

### Avoiding Root Clutter

Generated files, temporary archives, local environments, and hardware-specific artifacts should not accumulate in the repository root without clear purpose.

---

## 31. Documentation Roadmap

Documentation should remain synchronized with the actual project.

### Major Documentation Categories

| Category | Examples |
|---|---|
| Project overview | README and Wiki Home |
| Installation | Getting Started |
| Architecture | System Architecture |
| Hardware | Physical build and GPU specifications |
| Software | Software Stack |
| AI | Artificial Intelligence |
| Scheduling | Banana Brain |
| Collective | Pebbles and Districts |
| Governance | Constitution and Governance |
| Messaging | HIMS |
| Security | Security and Safety |
| Memory | Memory Architecture |
| Compute | Distributed Computing |
| Development | Development Roadmap |
| Operations | Runbooks and recovery |
| Releases | Changelogs and acceptance reports |

### Documentation Quality

Each page should distinguish:

- Implemented behavior
- Verified test results
- Accepted decisions
- Proposed architecture
- Historical research
- Open questions

### Source Links

Technical claims should link to relevant repository files, manufacturer specifications, or measured reports.

### Avoid Documentation Drift

When source code changes, affected Wiki pages should be reviewed.

A documentation page describing an older implementation should remain clearly dated until updated.

---

## 32. Proposed Development Dependencies

Some milestones depend directly on earlier work.

### Dependency Map

```text id="dependency"
               M0
      Repository Reliability
                |
                v
               M1
        Useful Local Huey
                |
         +------+------+
         |             |
         v             v
        M2            M3
   Banana Brain    Memory / HIMS
         |             |
         +------+------+
                |
                v
               M4
        Physical V4 Node
                |
                v
               M5
      Storage and Recovery
                |
                v
               M6
        Four-V100 Hardware
                |
                v
               M7
      Distributed AI Runtime
                |
                v
               M8
       Pebbles and Districts
                |
                v
               M9
     Constitutional Governance
                |
                v
               M10
       System Qualification
```

This is a simplified dependency map.

Several workstreams should progress concurrently.

For example, constitutional research can continue while GPU hardware is being qualified.

However, research completion does not remove the need for earlier technical acceptance.

---

## 33. Parallel Development Workstreams

The roadmap can be divided into parallel workstreams.

| Workstream | Near-Term Focus |
|---|---|
| Software Quality | Restore CI and improve coverage |
| AI Runtime | Reliable Ollama/PyGPT/ComfyUI workflows |
| Scheduling | Complete Banana Brain integration |
| Storage | Verify arrays and recovery |
| Physical V4 | Finish assembly and safety systems |
| Hardware Compute | Validate PCIe, cooling, and future GPUs |
| Messaging | Canonical HIMS protocol |
| Memory | Retrieval integration and protected records |
| Identity | Pebble runtime prototypes |
| Governance | Third-generation Constitution |
| Documentation | Synchronize code, plans, and Wiki |
| Release Engineering | Reproducible package and artifact qualification |

### Coordination Principle

Parallel work is useful when interfaces and responsibilities are defined.

It becomes counterproductive when multiple agents create competing implementations of the same canonical subsystem.

---

## 34. Milestone Acceptance Records

Every major milestone should have an acceptance record.

### Required Fields

```text id="acceptance-record"
Milestone:
Date:
Repository commit:
Responsible reviewer:
Scope:
Requirements:
Hardware environment:
Software environment:
Tests performed:
Results:
Known limitations:
Security review:
Recovery procedure:
Acceptance decision:
Follow-up work:
```

### Acceptance Outcomes

A milestone should be marked as:

- Accepted
- Accepted with documented limitations
- Rejected
- Blocked
- Under review
- Not yet tested

### Objective Evidence

Acceptance should use:

- Test reports
- Hardware diagnostics
- Build artifacts
- Reproducible commands
- Logs
- Benchmarks
- Recorded decisions

### Avoid False Completion

A feature should not be marked complete merely because:

- A source file exists.
- A pull request was merged.
- A model answered one prompt.
- A mocked test passed.
- A hardware device appeared in `lspci`.
- A proposed design was documented.

These may demonstrate progress, but they are not necessarily complete acceptance evidence.

---

## 35. Suggested Repository Verification Commands

The following commands can help establish a local baseline.

### Python Environment

```bash id="roadpython"
python3.13 --version
```

### Install Validation

From the supported virtual environment:

```bash id="roadpip"
python -m pip check
```

### Dependency Synchronization

```bash id="roaddeps"
make check-deps-sync
```

### Canonical Configuration Checks

```bash id="roadcanon"
make check-canon
```

### Linting

```bash id="roadlint"
make lint
```

### Testing

```bash id="roadtest"
make test
```

### Coverage

```bash id="roadcov"
make coverage
```

### GPU Status

```bash id="roadgpu"
nvidia-smi
```

### PCIe Topology

```bash id="roadpcie"
lspci -tv
```

### Storage Inventory

```bash id="roadstorage"
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL
```

### Git Baseline

```bash id="roadgit"
git status --short

git log -1 --format='%H%n%ci%n%s'
```

### Important Note

Some commands require installed development dependencies and a correctly configured project environment.

Running tests may create temporary artifacts.

Hardware-specific integration tests should remain explicitly opt-in.

Do not run destructive storage, kernel-installation, or hardware operations as part of routine automated verification.

---

## 36. Priority Matrix

Not every task has equal urgency.

The following classification is recommended.

### P0 — Critical

Work that affects security, serious safety risks, or the integrity of essential systems.

Examples:

- Confirming revocation of an exposed credential
- Unsafe electrical configurations
- Missing emergency protection
- Data loss without recoverable backup
- Unauthorized privileged actions

### P1 — High

Work that blocks major integration or a required release.

Examples:

- Failing required CI
- Broken Banana Brain startup
- Incomplete kernel-builder validation
- Missing recovery path
- Unreliable API authorization
- Persistent memory corruption

### P2 — Normal

Important feature integration and architectural improvement.

Examples:

- RAG consolidation
- HIMS protocol migration
- Improved monitoring
- Additional adapters
- Storage management
- Test coverage expansion

### P3 — Research

Longer-term features that do not block current useful operation.

Examples:

- Pulse experiments
- Additional Districts
- New AI citizenship models
- Future animatronic peripherals
- Alternative compute platforms
- Advanced constitutional mechanisms

### Important Boundary

A P3 research feature may become P0 or P1 if it is prematurely connected to a safety-critical or privileged production path.

Priority depends on operational consequences, not only feature type.

---

## 37. Important Decisions Still Required

The roadmap includes several unresolved architectural choices.

| Area | Decision Required |
|---|---|
| Project versioning | Acceptance and synchronization of V221 or a successor |
| V1 definition | First fully accepted, useful Huey capability |
| Hardware | Final V4 device inventory |
| PCIe | Z790 topology or alternative platform |
| Accelerators | Exact final V100 procurement |
| Display GPU | Long-term general-purpose GPU |
| Power | Final PSU and connector allocation |
| Cooling | Qualified air cooling and possible future liquid system |
| Root storage | Optane RAID10 deployment |
| Home storage | Final filesystem and device |
| Bulk storage | Verified mirrored-storage arrangement |
| AI model | Primary Walnut acceptance candidate |
| Inference | Distributed runtime and model placement |
| Scheduler | Multi-GPU scheduling architecture |
| Memory | Canonical Honeycomb/Rock interfaces |
| Messaging | Canonical HIMS schema |
| Identity | Citizen credentials and private vaults |
| Districts | Population limits and growth rules |
| Pulse | Timing, switching, and operating model |
| Constitution | Quorum, ratification, removals, and emergency rules |
| Recovery | Consistent collective checkpoint strategy |

Each decision should have supporting evidence and explicit acceptance.

---

## 38. What Does Not Need to Be Finished First

A key purpose of this roadmap is avoiding unnecessary dependencies.

Huey can become useful before the following are complete:

- Four Tesla V100s
- A 120B-class model
- 256 deployed citizens
- Four operational Districts
- A ratified Constitution
- A complete Rock
- The eight-minute Pulse
- Advanced video generation
- An animatronic arm
- External liquid cooling

These remain valid research or expansion objectives.

They should not prevent progress toward a reliable local AI and physical system.

### Minimum Useful Milestone

A successful early Huey system should be able to perform a defined task, communicate its result, preserve relevant evidence, and recover from ordinary software interruptions.

---

## 39. Long-Term Research Directions

Once the core system has been qualified, the project may expand into additional research.

### Multi-Node Huey

Coordination between separate embodied Huey machines.

### Collective Cognition

Measured cooperation between bounded logical participants.

### Persistent Identity

Continuity through model changes, migration, and bifurcation.

### Distributed Memory

Authorized shared information across internal or external resources.

### Adaptive Scheduling

Workload allocation based on performance, resource availability, and approved policy.

### AI Governance

Executable constitutional procedures and institutional accountability.

### Extended Physical Interaction

Additional sensors, actuators, and environmental interfaces.

### Hardware Evolution

Replacing or supplementing existing accelerators without abandoning the wider HueyOS architecture.

### Scientific Documentation

Publishing reproducible experiments, failures, benchmarks, and architectural findings.

The value of this research depends on its technical evidence and clarity.

---

## 40. Source Documentation

This roadmap is based on the following project sources.

### Architecture and Planning

| Source | Purpose |
|---|---|
| [[Repository README](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/README.md) | Public repository architecture |
| [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json) | Proposed architecture and work program |
| [[V120.3 Decision Record](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v120.3-forward-path-decision-record.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v120.3-forward-path-decision-record.md) | Node, interface, and authority decisions |
| [[V201 Standardization Plan](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v201.x-standardization-plan.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/v201.x-standardization-plan.md) | Architecture synchronization and review |

### Development and Quality

| Source | Purpose |
|---|---|
| [[Test-Suite Taxonomy](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/testing/test-suite-taxonomy.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/testing/test-suite-taxonomy.md) | Test tiers and coverage policy |
| [[Current Risk Register](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md) | Security and quality priorities |
| [[Privilege and Identity Audit](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md) | Authorization status |
| [[GitHub Actions](https://github.com/DylanLRPollock/Monkey-Head-Project/actions)](https://github.com/DylanLRPollock/Monkey-Head-Project/actions) | Build and test evidence |
| [[GitHub Releases](https://github.com/DylanLRPollock/Monkey-Head-Project/releases)](https://github.com/DylanLRPollock/Monkey-Head-Project/releases) | Release history |

### Hardware and Runtime

| Source | Purpose |
|---|---|
| [[Verified V100 Baseline](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/hardware/tesla-v100-nvidia-driver-baseline.md) | Installed GPU evidence |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/banana_brain)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/banana_brain) | GPU workload scheduling |
| [[PyGPT Integration](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/integrations/pygpt.md) | Operator interface |
| [[HIMS Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md) | Messaging foundation |
| [[Huey Kernel Builder](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/kernel/huey-linux)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/kernel/huey-linux) | Custom kernel framework |
| [[Kernel Upgrade Runbook](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/runbooks/huey-kernel-upgrade.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/runbooks/huey-kernel-upgrade.md) | Controlled deployment and rollback |

### Source Precedence

Current code and hardware measurements establish implemented behavior.

Accepted design records establish approved architectural direction.

Proposed master plans describe intended work.

Historical sources preserve development lineage.

Research material does not independently authorize privileged operations or constitutional powers.

---

## 41. Related Wiki Pages

| Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project overview |
| [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | Installation |
| [[Project History](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Project-History)](Project-History) | Project evolution |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | Overall system |
| [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | Physical computing and robotics |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Software components |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Local AI and Walnut |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain) | GPU scheduling |
| [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts) | Collective architecture |
| [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance) | Institutional research |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | Internal messaging |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Authorization and physical protection |
| [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | Persistent records and the Rock |
| [[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing) | Multi-GPU architecture |
| [[Testing and Quality Assurance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Testing-and-Quality-Assurance)](Testing-and-Quality-Assurance) | Verification and CI |
| [[Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development) | Custom kernel framework |
| [[Release Management](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Release-Management)](Release-Management) | Versioning and artifact qualification |

Some Wiki links will become available after their corresponding pages are created.

---

## 42. Conclusion

The Monkey-Head-Project is an ambitious long-term effort, but its success depends on disciplined, incremental engineering.

The repository already contains substantial software infrastructure.

The primary development workstation demonstrates useful local AI capabilities.

Honeycomb, HIMS, Banana Brain, PyGPT integration, and the kernel-building framework provide foundations for further development.

However, important work remains before these components form a fully qualified Huey system.

The immediate priorities are restoring reliable CI, improving test coverage, closing security and integration gaps, and validating the existing single-GPU environment.

The next priorities are completing a useful local AI workflow, integrating Banana Brain, strengthening memory and messaging, and qualifying Huey V4's physical hardware and recovery systems.

Only after those foundations are dependable should the project treat four-GPU collective execution, persistent Pebble citizenship, District autonomy, and constitutional governance as operational capabilities.

The proposed V221 architecture provides a detailed research direction, but its completion requires actual hardware, software, tests, and explicit project decisions.

**The roadmap's purpose is not to make Huey seem finished before it is ready.**

**Its purpose is to turn the project's ideas into a sequence of demonstrable capabilities, each supported by working code, measured hardware, preserved evidence, and clearly defined acceptance criteria.**

The long-term objective remains a capable, adaptable, physically embodied AI system that can continue evolving without abandoning the principles and technical knowledge established along the way.

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Roadmap review: November 13, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing) | [[Next: Testing and Quality Assurance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Testing-and-Quality-Assurance)](Testing-and-Quality-Assurance)