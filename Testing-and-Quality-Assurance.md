<h1><span>Testing and Quality Assurance</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>Automated Testing, Continuous Integration, Code Coverage, Security Validation, Hardware Qualification, and Release Acceptance</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home"><span>Home</span></a><span> | </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap"><span>Development Roadmap</span></a><span> | </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack"><span>Software Stack</span></a><span> | </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety"><span>Security and Safety</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><span>Testing and quality assurance are essential to the development of </span><strong><span>HueyOS</span></strong><span> and the wider </span><strong><span>Monkey-Head-Project</span></strong><span>.</span></p><p><span>HueyOS combines conventional software engineering with local artificial intelligence, persistent storage, Linux system administration, GPU computing, experimental robotics, and proposed collective governance.</span></p><p><span>Each area introduces different requirements for correctness, reliability, security, and recoverability.</span></p><p><span>A passing unit test may demonstrate that a function behaves correctly under controlled conditions.</span></p><p><span>It does not necessarily demonstrate that the complete application is integrated, that a GPU is compatible, or that a physical actuator can operate safely.</span></p><p><span>Similarly, successful compilation does not prove that a program behaves correctly during failures.</span></p><p><span>The testing strategy must therefore examine the system at several levels.</span></p><h3><span>Primary Objectives</span></h3><ul><li><p><span>Verify intended software behavior.</span></p></li><li><p><span>Detect regressions before release.</span></p></li><li><p><span>Validate service integration.</span></p></li><li><p><span>Preserve compatibility with supported environments.</span></p></li><li><p><span>Measure meaningful code coverage.</span></p></li><li><p><span>Test negative and failure paths.</span></p></li><li><p><span>Enforce security boundaries.</span></p></li><li><p><span>Prevent unsafe automated hardware actions.</span></p></li><li><p><span>Verify persistent storage and recovery.</span></p></li><li><p><span>Validate inference and GPU scheduling.</span></p></li><li><p><span>Preserve reproducible test evidence.</span></p></li><li><p><span>Establish explicit release acceptance criteria.</span></p></li></ul><h3><span>Fundamental Principle</span></h3><p><strong><span>A capability is not considered fully validated merely because its source code exists or a single demonstration succeeds.</span></strong></p><p><span>Validation requires tests appropriate to the feature's risks and operating environment.</span></p><div><hr></div><h2><span>2. Quality Assurance Philosophy</span></h2><p><span>The Monkey-Head-Project follows an evidence-based development approach.</span></p><p><span>Claims about completed capabilities should be supported by recorded observations.</span></p><h3><span>Four Important Distinctions</span></h3><p><strong><span>Implemented</span></strong></p><p><span>Source code providing the feature exists.</span></p><p><strong><span>Tested</span></strong></p><p><span>The feature has been exercised under defined test conditions.</span></p><p><strong><span>Integrated</span></strong></p><p><span>The feature works through the intended interfaces with other components.</span></p><p><strong><span>Qualified</span></strong></p><p><span>The feature has met documented acceptance requirements in its intended environment.</span></p><p><span>These stages are not interchangeable.</span></p><h3><span>Example</span></h3><p><span>A Banana Brain scheduler may pass tests using a simulated GPU.</span></p><p><span>That demonstrates useful software behavior.</span></p><p><span>It does not prove that the scheduler manages the actual Tesla V100 correctly.</span></p><p><span>Hardware qualification requires further tests.</span></p><h3><span>Acceptance Principle</span></h3><p><span>Every significant feature should have:</span></p><ol start="1"><li><p><span>Defined behavior.</span></p></li><li><p><span>Documented dependencies.</span></p></li><li><p><span>Expected outputs.</span></p></li><li><p><span>Failure handling.</span></p></li><li><p><span>Automated tests where practical.</span></p></li><li><p><span>Appropriate integration tests.</span></p></li><li><p><span>Security requirements.</span></p></li><li><p><span>Recovery expectations.</span></p></li><li><p><span>Acceptance evidence.</span></p></li></ol><div><hr></div><h2><span>3. Current Testing Status</span></h2><p><span>The repository contains an established automated test suite, coverage configuration, static analysis, security workflows, and packaging checks.</span></p><p><span>However, current main-branch CI is not fully passing.</span></p><h3><span>Latest Checked Workflow</span></h3><p><strong><span>Date:</span></strong><span> November 13, 2026</span></p><p><strong><span>Commit:</span></strong><span> </span><code><span>4b31261881...</span></code></p><h3><span>Workflow Summary</span></h3>
Workflow | Observed Result
-- | --
General CI | Failed
Huey Kernel Builder | Failed
CodeQL Advanced | Passed
Bandit Security Scan | Passed
Dependency Security Scan | Passed
Artifact & Filesystem Security Scan | Passed
Package Smoke | Passed
Documentation | Passed
Scorecard | Passed

<div><hr></div><h2><span>52. Conclusion</span></h2><p><span>Testing and quality assurance are essential to the long-term success of the Monkey-Head-Project.</span></p><p><span>HueyOS is intended to coordinate multiple specialized systems, including language models, GPU scheduling, persistent storage, internal communication, operating-system services, and physical robotics.</span></p><p><span>The project therefore requires more than a large number of passing Python tests.</span></p><p><span>It requires meaningful verification of interfaces, security boundaries, state transitions, failure handling, and recovery.</span></p><p><span>The repository already provides a strong foundation of automated testing, CI workflows, package checks, and security analysis.</span></p><p><span>Significant progress has been recorded in individual modules.</span></p><p><span>However, the current CI failures and historical coverage deficit demonstrate that further work remains before the supported software baseline can be considered fully qualified.</span></p><p><span>The immediate objective is to restore passing test collection and static analysis, establish a new valid coverage measurement, and satisfy the existing 80% minimum.</span></p><p><span>The subsequent objective is to achieve and sustain 90% or greater combined coverage through substantive tests.</span></p><p><span>Beyond ordinary software verification, HueyOS must develop reliable hardware, distributed inference, memory, messaging, and governance acceptance procedures.</span></p><p><strong><span>The goal is not simply to make every test indicator green.</span></strong></p><p><strong><span>It is to establish evidence that HueyOS behaves correctly, fails predictably, protects its environment, and can be maintained and improved without losing the capabilities already achieved.</span></strong></p><p><span>A disciplined testing process will allow the Monkey-Head-Project to continue expanding while preserving the reliability of its underlying systems.</span></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Testing and quality assurance source review: November 13, 2026</span></em></p><p><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home"><span>Return to Home</span></a><span> | </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap"><span>Development Roadmap</span></a><span> | </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development"><span>Next: Kernel Development</span></a></p># Testing and Quality Assurance

**Monkey-Head-Project / HueyOS**

*Automated Testing, Continuous Integration, Code Coverage, Security Validation, Hardware Qualification, and Release Acceptance*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home) | [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack) | [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)

---

## 1. Introduction

Testing and quality assurance are essential to the development of **HueyOS** and the wider **Monkey-Head-Project**.

HueyOS combines conventional software engineering with local artificial intelligence, persistent storage, Linux system administration, GPU computing, experimental robotics, and proposed collective governance.

Each area introduces different requirements for correctness, reliability, security, and recoverability.

A passing unit test may demonstrate that a function behaves correctly under controlled conditions.

It does not necessarily demonstrate that the complete application is integrated, that a GPU is compatible, or that a physical actuator can operate safely.

Similarly, successful compilation does not prove that a program behaves correctly during failures.

The testing strategy must therefore examine the system at several levels.

### Primary Objectives

- Verify intended software behavior.
- Detect regressions before release.
- Validate service integration.
- Preserve compatibility with supported environments.
- Measure meaningful code coverage.
- Test negative and failure paths.
- Enforce security boundaries.
- Prevent unsafe automated hardware actions.
- Verify persistent storage and recovery.
- Validate inference and GPU scheduling.
- Preserve reproducible test evidence.
- Establish explicit release acceptance criteria.

### Fundamental Principle

**A capability is not considered fully validated merely because its source code exists or a single demonstration succeeds.**

Validation requires tests appropriate to the feature's risks and operating environment.

---

## 2. Quality Assurance Philosophy

The Monkey-Head-Project follows an evidence-based development approach.

Claims about completed capabilities should be supported by recorded observations.

### Four Important Distinctions

**Implemented**

Source code providing the feature exists.

**Tested**

The feature has been exercised under defined test conditions.

**Integrated**

The feature works through the intended interfaces with other components.

**Qualified**

The feature has met documented acceptance requirements in its intended environment.

These stages are not interchangeable.

### Example

A Banana Brain scheduler may pass tests using a simulated GPU.

That demonstrates useful software behavior.

It does not prove that the scheduler manages the actual Tesla V100 correctly.

Hardware qualification requires further tests.

### Acceptance Principle

Every significant feature should have:

1. Defined behavior.
2. Documented dependencies.
3. Expected outputs.
4. Failure handling.
5. Automated tests where practical.
6. Appropriate integration tests.
7. Security requirements.
8. Recovery expectations.
9. Acceptance evidence.

---

## 3. Current Testing Status

The repository contains an established automated test suite, coverage configuration, static analysis, security workflows, and packaging checks.

However, current main-branch CI is not fully passing.

### Latest Checked Workflow

**Date:** November 13, 2026

**Commit:** `4b31261881...`

### Workflow Summary

| Workflow | Observed Result |
|---|---|
| General CI | Failed |
| Huey Kernel Builder | Failed |
| CodeQL Advanced | Passed |
| Bandit Security Scan | Passed |
| Dependency Security Scan | Passed |
| Artifact & Filesystem Security Scan | Passed |
| Package Smoke | Passed |
| Documentation | Passed |
| Scorecard | Passed |

This is a point-in-time workflow snapshot.

Later commits and reruns may change the results.

### Main CI Failures

The latest checked CI run reported:

- A static-analysis failure.
- A pytest collection failure on Python 3.13.
- A pytest collection failure on Python 3.14.
- Missing coverage XML artifacts after collection failed.

### Kernel Builder Failure

The kernel-builder workflow failed during Ruff linting.

The checked log reported **182 diagnostics**.

These require correction and rerunning the complete pipeline.

### Important Distinction

Successful CodeQL, Bandit, dependency, and package-smoke workflows do not cancel a failing test suite or failing kernel-builder validation.

The repository should not be declared release-ready while required checks remain red.

[[View GitHub Actions](https://github.com/DylanLRPollock/Monkey-Head-Project/actions)](https://github.com/DylanLRPollock/Monkey-Head-Project/actions)

---

## 4. Supported Python Versions

The project's primary supported Python runtime is **Python 3.13**.

The repository's package metadata specifies:

```toml
requires-python = ">=3.13,<3.14"
```

### Version Policy

| Python Version | Status |
|---|---|
| Python 3.12 | Legacy |
| Python 3.13 | Supported development and release runtime |
| Python 3.14 | Experimental testing |
| Other versions | Not established as supported |

### Why This Matters

Differences between Python versions may affect:

- Package compatibility
- Type behavior
- Asynchronous execution
- Standard-library APIs
- Native extensions
- GPU frameworks
- Dependency availability

### CI Configuration

General CI includes:

- Python 3.13 supported lane.
- Python 3.14 experimental lane.

The experimental lane provides useful compatibility information.

It must not silently redefine the supported production version.

### Acceptance Requirement

Supported Python 3.13 behavior must pass the required tests before a release is accepted.

Experimental Python 3.14 failures should remain visible and documented.

The actual GitHub required-check configuration must also reflect the intended gating policy.

---

## 5. Testing Architecture

The repository organizes tests into several categories.

### Testing Layers

```text
                 HUEYOS SYSTEM
                       |
          +------------+------------+
          |            |            |
          v            v            v
        UNIT       INTEGRATION     HARDWARE
        TESTS         TESTS         TESTS
          |            |            |
          +------------+------------+
                       |
                       v
                 END-TO-END
                    TESTS
                       |
                       v
                RELEASE GATES
```

Each layer answers different questions.

### Unit Tests

Do individual functions and classes behave correctly?

### Integration Tests

Do connected components communicate and preserve their expected contracts?

### Hardware Tests

Does the software behave correctly with the actual target equipment?

### End-to-End Tests

Can a complete supported workflow run successfully?

### Release Tests

Does the full release satisfy its published acceptance criteria?

A complete quality strategy needs more than one category.

---

## 6. Unit Testing

Unit tests verify small, independently testable pieces of software.

### Typical Targets

- Configuration parsing
- Data models
- Input validation
- Scheduling decisions
- Storage operations
- Permission checks
- Message serialization
- Error handling
- Resource calculations

### Example

A scheduler-priority function might be tested to ensure that urgent jobs are ordered correctly.

The test should not require an actual GPU.

### Isolation

Unit tests should avoid unintended external side effects.

Appropriate techniques include:

- Temporary directories
- Mock objects
- Monkeypatching
- Fake subprocesses
- Simulated hardware state
- Deterministic inputs

### Requirements

Unit tests should be:

- Fast
- Repeatable
- Isolated
- Explicit
- Independent of execution order
- Safe for ordinary developer machines

### Example Test

```python
def classify_temperature(value: float) -> str:
    if value >= 85:
        return "critical"
    if value >= 80:
        return "warning"
    return "normal"


def test_temperature_classification():
    assert classify_temperature(70) == "normal"
    assert classify_temperature(80) == "warning"
    assert classify_temperature(85) == "critical"
```

This is an illustrative unit test, not a replacement for Banana Brain's actual watchdog tests.

The temperatures represent example software-policy thresholds, not universal hardware specifications.

---

## 7. Integration Testing

Integration tests verify the behavior of multiple components operating together.

### Important Interfaces

HueyOS includes interfaces between:

- API and authentication
- API and scheduler
- Scheduler and job store
- Scheduler and adapters
- HIMS and message storage
- Honeycomb and indexing
- PyHuey and local inference
- Runtime and system services
- Kernel builder and artifact verification

### Example

An API integration test might:

1. Create a temporary test application.
2. Authenticate with a configured operator token.
3. Submit a job.
4. Verify stored job ownership.
5. Attempt unauthorized access from another operator.
6. Confirm access is denied.
7. Cancel the original job.
8. Verify the resulting state.

### Current Repository Examples

- `tests/test_api_routes.py`
- `tests/test_hims.py`
- `tests/test_core_messaging.py`
- `tests/banana_brain/`
- Storage and persistence tests

### Acceptance Principle

An integration test must verify the actual boundary between components.

Mocking every component individually can conceal integration defects.

---

## 8. End-to-End Testing

End-to-end testing verifies complete user-facing or operator-facing workflows.

### Example

```text
       Operator Request
              |
              v
         PyHuey Interface
              |
              v
          HueyOS API
              |
              v
         Banana Brain
              |
              v
         Ollama Runtime
              |
              v
           GPU Inference
              |
              v
         Response Handling
              |
              v
        Persistent Record
```

### Acceptance Criteria

A complete workflow should:

- Accept valid input.
- Authenticate applicable operations.
- Use the intended runtime.
- Complete the task.
- Report a meaningful result.
- Handle errors.
- Preserve required records.
- Release resources.
- Recover appropriately from interruption.

### Testing Environment

End-to-end tests should use isolated containers, virtual machines, or dedicated lab hosts when they involve consequential operations.

### Safety Rule

Automated tests must not unexpectedly:

- Reboot the workstation.
- Install a kernel.
- Format storage.
- Delete user data.
- Energize motors.
- Change production credentials.

Destructive operations require dedicated, explicitly authorized test procedures.

---

## 9. Hardware Testing

Hardware testing verifies software against the actual target platform.

The Monkey-Head-Project uses hardware including:

- Intel Core i9-12900K
- NVIDIA Tesla V100 32GB
- AMD RX 570
- Storage arrays
- Audio devices
- Experimental robotic controllers

### Hardware Tests May Include

- Device enumeration
- Driver loading
- CUDA compatibility
- GPU memory allocation
- Thermal monitoring
- PCIe topology
- Audio playback and capture
- Sensor input
- Safe actuator behavior
- Controlled shutdown

### Isolation

Ordinary CI should use simulated hardware.

Actual hardware tests belong on dedicated equipment with appropriate controls.

### Hardware Marker Policy

The test-suite taxonomy proposes using:

```python
@pytest.mark.hardware
```

for genuinely hardware-dependent tests.

However, the reviewed repository states that **a general hardware marker is not yet registered**.

It must be registered and paired with an explicit opt-in before becoming the standard hardware-testing mechanism.

### Future Requirement

Hardware tests must identify their required platform and available equipment.

A skipped physical GPU test should never be reported as proof that GPU integration passed.

---

## 10. pytest

HueyOS uses **pytest** as its principal Python testing framework.

### Configuration

The project stores pytest configuration in:

```text
pyproject.toml
```

under:

```toml
[tool.pytest.ini_options]
```

### Test Discovery

The configured test directory is:

```text
tests/
```

Recognized test files include:

```text
test_*.py
*_test.py
```

### Standard Configuration

The repository enables strict configuration and marker checking.

The settings include:

```toml
addopts = [
  "-ra",
  "--strict-markers",
  "--strict-config",
]
```

### Why Strict Configuration Matters

Unknown markers and invalid configuration should be identified rather than silently ignored.

### Warnings

The project's configuration generally treats warnings as errors, with documented exceptions for certain upstream deprecations.

This helps expose compatibility problems before they become production failures.

---

## 11. Pytest Fixtures

Fixtures provide reusable setup and cleanup behavior.

### Common Fixture Responsibilities

- Creating temporary storage
- Supplying test configuration
- Constructing mock services
- Creating test jobs
- Simulating subprocess results
- Providing fake hardware data
- Resetting shared state

### Example

```python
import pytest


@pytest.fixture
def sample_configuration():
    return {
        "gpu_enabled": True,
        "mode": "test",
    }


def test_configuration(sample_configuration):
    assert sample_configuration["gpu_enabled"]
```

### Fixture Isolation

Tests should not rely on files or services left behind by earlier tests.

### Repository Examples

The kernel-builder tests include reusable fixtures for:

- V100 identity data
- RX 570 identity data
- NVIDIA driver information
- Fake command execution
- Kernel source trees
- Temporary release directories

These fixtures are intended to avoid modifying real system hardware and boot files.

---

## 12. Current pytest Collection Blocker

The November 13, 2026 CI runs exposed a specific pytest import failure.

### Failing Test

```text
tests/test_conftest.py
```

### Current Import

The test includes:

```python
from conftest import pytest_pyfunc_call
```

### Observed Failure

The import resolved to:

```text
tests/kernel_build/conftest.py
```

instead of the repository-root `conftest.py`.

The nested file does not provide the requested `pytest_pyfunc_call` hook.

### Result

Pytest fails during collection.

The main suite does not reach normal test execution.

### Technical Cause

Several files named `conftest.py` exist within the test hierarchy.

The test imports one by its unqualified module name.

That creates ambiguity when import paths and module resolution change.

### Required Correction

The test should access the intended hook through a stable and unambiguous interface.

Possible approaches include:

- Moving reusable hook behavior into a normal importable module.
- Testing that module directly.
- Keeping root pytest registration separate from implementation logic.
- Using an explicitly controlled module-loading strategy when necessary.

### Important Rule

The problem should not be hidden by permanently excluding the failing test or silently narrowing test discovery.

### Acceptance

After correction:

- Full collection must succeed.
- The hook behavior must remain tested.
- Nested kernel fixtures must remain functional.
- Both CI Python lanes must report their results.
- Coverage collection must execute normally.

---

## 13. Running Tests Locally

All routine tests should run from an appropriately configured development environment.

### Supported Python

```bash
python3.13 --version
```

### Install Development Dependencies

Within an existing Python 3.13 virtual environment:

```bash
python -m pip install -c constraints.txt -e ".[dev]"
```

### Standard Test Suite

```bash
make test
```

### Direct pytest

```bash
python -m pytest -q
```

### Specific Test File

```bash
python -m pytest -q tests/test_hims.py
```

### Specific Test Directory

```bash
python -m pytest -q tests/banana_brain
```

### Test Name Filter

```bash
python -m pytest -q -k scheduler
```

### Detailed Failure Output

```bash
python -m pytest -ra --tb=short
```

### Stop After First Failure

```bash
python -m pytest -x
```

### Important Interpretation

A test selected by `-k` may pass even when the full suite fails.

Targeted tests are useful during development, but they do not replace full-suite acceptance.

---

## 14. Code Coverage

Code coverage identifies portions of source code exercised during testing.

HueyOS measures both statement and branch coverage.

### Source Scope

The repository configuration includes:

```toml
[tool.coverage.run]
branch = true
source = ["src/huey"]
parallel = true
patch = ["subprocess"]
```

### Meaning

**Statement coverage** measures executed code statements.

**Branch coverage** examines alternative control-flow paths.

### Example

```python
if authorized:
    perform_operation()
else:
    reject_operation()
```

A test exercising only the authorized path does not verify rejection behavior.

Both paths matter, particularly for security-sensitive code.

### Combined Coverage

Coverage.py's aggregate percentage incorporates statement and branch opportunities when branch coverage is enabled.

Consequently, the combined figure is not necessarily equal to the displayed line-coverage percentage.

---

## 15. Coverage Thresholds

The repository currently enforces:

```toml
[tool.coverage.report]
fail_under = 80
```

### Meaning

The full measured source coverage must reach the configured threshold.

### Quality Targets

| Target | Role |
|---|---|
| 60% | Historical recovery milestone |
| 70% | Intermediate improvement |
| 80% | Current enforced minimum |
| 90% | Higher project-wide target |
| 100% | Select critical modules where practical |

### Why 90%?

A higher coverage target encourages testing of error conditions, state transitions, recovery, and boundary behavior.

### Important Limitation

A 90% coverage result does not prove 90% correctness or security.

Coverage identifies executed code, not whether every assertion is meaningful.

### Critical Modules

Security-sensitive and safety-related modules may warrant near-complete branch coverage.

Examples include:

- Privileged-operation authorization
- Identity validation
- Credential handling
- Resource admission
- Scheduler transitions
- Bifurcation lifecycle
- Storage recovery
- Institutional vote counting

### Do Not Manipulate the Metric

Do not exclude maintained code or remove meaningful tests to inflate the percentage.

---

## 16. Historical Coverage Results

The repository's November 9 test-taxonomy review records an important improvement sequence.

### Earlier Baseline

On November 3, the combined reported CI coverage was approximately:

**36.18%**

### Later Baseline

PR #923, dated November 10, recorded:

| Metric | Result |
|---|---:|
| Passed | 888 |
| Skipped | 16 |
| Combined coverage | 59.84% |
| Enforced threshold | 80% |

### Interpretation

The historical test run substantially improved on the earlier baseline.

However, it did not meet the enforced 80% requirement.

### More Recent Results

The November 13 checked CI runs failed during pytest collection.

Therefore, those runs did not establish a new valid full-suite coverage result.

### Correct Reporting

A current report should distinguish:

- Historical measured coverage
- Current CI execution status
- Current measured coverage, if available
- Coverage threshold
- Remaining uncovered behavior

### Important Rule

**Do not treat a missing coverage report as 0% coverage, or assume an earlier measured percentage remains current after significant code changes.**

---

## 17. Subprocess Coverage

Some HueyOS tests execute Python child processes.

Standard in-process tracing may not account for those child processes without appropriate configuration.

### Current Configuration

The repository enables coverage subprocess support.

### Verification Script

```text
scripts/repo/verify_coverage_tracing.py
```

### Purpose

The script verifies that coverage actually records executed lines inside a canonical memory-indexing module.

It also checks execution through a Python subprocess.

### Running the Verification

```bash
python scripts/repo/verify_coverage_tracing.py
```

### Current Evidence

The November 13 CI logs show that this independent tracing check passed before the test collection failure.

### Limitation

Passing this check establishes that the targeted tracing path works.

It does not establish that the full suite has adequate coverage.

Subprocess tracing also does not mean that native programs such as FFmpeg are measured as Python source coverage.

---

## 18. Running Coverage Locally

### Standard Coverage Command

```bash
make coverage
```

### Direct Equivalent

```bash
python -m pytest \
    --cov=huey \
    --cov-report=term-missing \
    --cov-report=xml
```

### Generated Reports

The intended outputs include:

```text
coverage.xml
```

and a terminal coverage summary.

### Inspecting Missed Lines

The terminal report identifies unexecuted lines and branches.

### Targeted Coverage

During development:

```bash
python -m pytest \
    -q tests/test_hims.py \
    --cov=huey.messaging.hims \
    --cov-branch \
    --cov-report=term-missing
```

This can help identify uncovered behavior in one module.

### Full Coverage Gate

A targeted module result is not a replacement for the complete repository gate.

### CI Failure Interpretation

If pytest fails before report generation, `coverage.xml` may not exist.

A subsequent artifact-upload error is then a secondary consequence.

The primary collection error must be corrected first.

---

## 19. Coverage Improvement Strategy

Increasing coverage should focus on meaningful behavior.

### Recommended Sequence

1. Restore full test collection.
2. Establish a valid baseline.
3. Identify poorly covered maintained modules.
4. Prioritize security and core runtime paths.
5. Add failure and rollback tests.
6. Measure statement and branch improvements.
7. Record changed behavior.
8. Run the full test suite.
9. Validate coverage tracing.
10. Preserve results in CI.

### High-Value Test Categories

**Authorization denial**

Verify that unauthorized operations cannot proceed.

**Persistence recovery**

Verify that interrupted writes do not silently corrupt records.

**Scheduler cancellation**

Verify correct behavior during pending and active jobs.

**Malformed input**

Verify that invalid data produces controlled errors.

**Retry logic**

Verify bounded retries and appropriate recovery.

**Resource exhaustion**

Verify that insufficient memory or storage is handled safely.

### Avoid Superficial Tests

A test that merely imports a module does not demonstrate useful behavioral coverage.

Likewise, executing a function without checking its results provides limited confidence.

---

## 20. Skipped Tests

Skipping tests can be legitimate.

However, skips must remain visible and justified.

### Common Reasons

| Reason | Example |
|---|---|
| Optional dependency missing | TensorFlow or PDF parsing package |
| External executable absent | FFmpeg |
| Host capability unavailable | Symbolic-link creation |
| Physical hardware unavailable | GPU or sensor |
| Historical module not present | Legacy compatibility path |

### Current Repository Policy

The test taxonomy requires documented skip reasons.

A skipped test must not be counted as successful validation of its functionality.

### Hardware Skips

Actual hardware-dependent tests should use an explicitly registered hardware marker and opt-in mechanism when that infrastructure is implemented.

### Supported Runtime

A supported Python 3.13 pure-software function should not be skipped merely to avoid repairing a failure.

### Review Command

```bash
python -m pytest -ra
```

This displays useful information about skipped and other non-passing tests.

### Acceptance

Every release should report its skip count and explain any skips affecting claimed supported features.

---

## 21. Asynchronous Testing

HueyOS contains asynchronous services and tasks.

Examples include:

- API handlers
- Scheduler operations
- Adapter execution
- Messaging workflows
- Concurrent state transitions

### pytest Configuration

The repository enables automatic asyncio handling in its pytest configuration.

Its root `conftest.py` also contains custom event-loop support and pytest-hook logic.

### Important Test Cases

- Coroutine completion
- Cancellation
- Timeout
- Exception propagation
- Concurrent requests
- Shutdown during work
- Resource cleanup
- Deadlocks
- Race conditions

### Example

```python
import asyncio


async def perform_operation():
    await asyncio.sleep(0)
    return "completed"


async def test_async_operation():
    result = await perform_operation()
    assert result == "completed"
```

This is an illustrative asynchronous test.

### Integration Risk

Custom pytest hooks, asyncio plugins, and nested `conftest.py` files can interact in unexpected ways.

These boundaries should remain covered by regression tests.

---

## 22. API Testing

The HueyOS API exposes runtime information and selected state-changing operations.

### Important Test Areas

- Health endpoints
- Authentication
- Operator roles
- Admin roles
- Token validation
- Task ownership
- Configuration changes
- Power operations
- Service controls
- Error responses

### Security Testing

Tests should verify both authorized and unauthorized requests.

### Example Scenarios

| Scenario | Expected Behavior |
|---|---|
| Valid operator reads permitted status | Allowed |
| Invalid token accesses protected endpoint | Denied |
| Operator requests admin-only action | Denied |
| Operator reads another user's task | Denied |
| Admin accesses permitted task management | Allowed |
| Shutdown missing confirmation | Denied |
| Malformed request | Controlled validation error |

### Current Foundation

The repository contains integration tests for API routes and authentication.

### Remaining Work

The security audit identifies incomplete external identity verification and third-party capability coverage.

Passing current API tests does not establish these future features.

---

## 23. Privileged Operation Testing

Privileged operations are among the most important testing targets.

### Canonical Code

```text
src/huey/os/core/privileged_operations.py
```

### Current Capability Classes

- Read-only
- Mutating
- Destructive

### Required Tests

- Unknown operation is denied.
- Invalid role is denied.
- Reader cannot perform mutating operations.
- Operator cannot perform destructive operations.
- Confirmation requirements are enforced.
- Dry-run does not perform the action.
- Decision logging excludes secrets.
- Unauthorized subprocesses do not execute.

### Important Boundary

The local gate accepts a claimed role from its caller.

The caller must establish authenticated identity separately.

### Acceptance

Tests should verify that a forged role claim cannot bypass the appropriate authentication and authorization boundary.

[[Privileged Operation Audit](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md)

---

## 24. Banana Brain Testing

Banana Brain manages GPU jobs and adapters.

### Test Categories

- Job lifecycle
- Priority ordering
- Memory reservations
- GPU availability
- Adapter registration
- Job cancellation
- Scheduler startup and shutdown
- Persistent job recovery
- GPU operating modes
- Watchdog escalation
- API responses

### Source Directory

```text
tests/banana_brain/
```

### Example Command

```bash
python -m pytest -q tests/banana_brain
```

### Mocked GPU Testing

Most behavior should be testable without an actual NVIDIA GPU.

### Hardware Qualification

Separate tests are needed to verify:

- Real V100 telemetry
- CUDA execution
- Ollama workload admission
- ComfyUI resource coordination
- Memory cleanup
- Thermal response

### Important Integration Requirement

The main Banana Brain launcher has documented constructor-wiring gaps.

Unit tests for individual components cannot substitute for a real startup integration test.

### Acceptance

The scheduler is not fully qualified until the assembled runtime can start, execute, observe, and recover supported workloads.

[[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)

---

## 25. HIMS Testing

The Huey Internal Messaging System has multiple historical and current implementations.

### Relevant Tests

```text
tests/test_hims.py
tests/test_hims_shadow.py
tests/test_hims_validation_coverage.py
tests/test_core_messaging.py
```

### Test Requirements

- Message creation
- Schema validation
- Unique identifiers
- Message filtering
- Lifecycle events
- Archived-message behavior
- Correlation information
- Invalid transitions
- Legacy compatibility
- Storage recovery

### Future Security Tests

The complete proposed messaging architecture will require tests for:

- Sender authentication
- Message signatures
- Encryption
- Key rotation
- Recipient authorization
- Replay resistance
- Inter-District routing

### Current Limitation

The existing local HIMS tests do not establish a completed encrypted distributed messaging network.

### Acceptance

A future canonical messaging protocol must demonstrate compatibility with approved legacy records and enforce its security properties outside natural-language instructions.

[[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)

---

## 26. Honeycomb and Memory Testing

HueyOS contains persistent JSON storage, indexing, and memory utilities.

### Relevant Areas

- Record creation
- Record updates
- Namespace isolation
- Key validation
- Path traversal prevention
- Symlink handling
- JSON serialization
- Conversation records
- Retention
- Index rebuilding
- Backup and restoration

### Example Tests

```text
tests/test_honeycomb_storage.py
tests/test_honeycomb_index.py
tests/test_honeycomb_storage_recovery.py
tests/test_memory_indexing_behaviors.py
```

### Corruption Testing

A memory system should be tested against:

- Invalid JSON
- Interrupted writes
- Missing files
- Permission errors
- Conflicting updates
- Unsupported data
- Corrupted backups

### Current Architecture

The canonical HoneycombStorage uses JSON files on disk.

The repository also contains a separate in-memory HoneycombStore.

These implementations require different persistence and recovery tests.

### Future Requirements

The Rock and private Pebble vaults will need stronger identity, authorization, transaction, and encryption testing.

[[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)

---

## 27. Kernel Builder Testing

The HueyOS custom kernel builder has a dedicated CI workflow and test suite.

### Main Test Directory

```text
tests/kernel_build/
```

### Major Test Categories

- CLI argument parsing
- Configuration generation
- Source selection
- Build planning
- Kernel build commands
- NVIDIA module construction
- Initramfs preparation
- Signing
- Release packaging
- Verification
- Error handling
- Timeout handling

### Read-Only and Dry-Run Tests

These should not modify the live kernel, bootloader, or installed modules.

### Example Command

```bash
python -m pytest -q tests/kernel_build
```

### Current CI Blocker

The November 13 kernel-builder workflow failed at Ruff lint.

The checked job reported 182 diagnostics and did not proceed through the complete intended test sequence.

### Safety Requirement

CI must never automatically install a custom kernel or reboot the physical development workstation.

### Acceptance

The builder should be considered qualified only after:

- Lint passes.
- Tests pass.
- Dry-run operations pass.
- Build artifacts verify correctly.
- A human-operated installation procedure is documented.
- A known-good recovery kernel remains available.

[[Kernel Upgrade Runbook](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/runbooks/huey-kernel-upgrade.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/runbooks/huey-kernel-upgrade.md)

---

## 28. GPU and Distributed Computing Tests

The proposed four-V100 system introduces additional test requirements.

### Hardware Visibility

Tests must establish that the operating system recognizes each accelerator.

### Topology

Tests must record negotiated PCIe link speed, width, and device placement.

### CUDA

Tests must validate supported GPU kernels and the inference runtime.

### Distributed Inference

Tests should measure:

- Model loading
- Device placement
- GPU-to-GPU communication
- Inference throughput
- Latency
- Memory consumption
- Runtime failures
- Recovery

### The Pulse

The proposed unified/diversified Pulse requires special testing of:

- Mode switching
- Model unloading
- Model reloading
- Memory release
- State synchronization
- Interrupted transitions
- Useful execution time

### Acceptance

Four available GPU devices do not prove that a four-GPU language model works.

The selected runtime and model must be evaluated together on the actual installed topology.

[[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)

---

## 29. Physical Safety Testing

Physical safety tests are fundamentally different from ordinary software tests.

### Relevant Areas

- Thermal limits
- Power delivery
- Fan failure
- Actuator boundaries
- Mechanical stability
- Emergency-stop response
- Communication loss
- Unexpected startup
- Safe shutdown

### Required Isolation

These tests must occur under a controlled physical test procedure.

### Important Rule

A simulated emergency-stop test does not establish that a physical emergency-stop circuit works.

### Test Progression

1. Validate software logic without hardware.
2. Validate controller behavior with disconnected or appropriately restrained actuators.
3. Verify electrical protection.
4. Conduct controlled hardware testing.
5. Measure response times.
6. Test recovery and restart behavior.
7. Record acceptance evidence.

### Safety Review

Testing must be planned around the actual mechanical and electrical hazards.

### Current Status

The complete Huey V4 physical safety system remains under development and requires qualification.

[[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)

---

## 30. Pebble and District Testing

The future collective architecture requires persistent AI identities and multiple organizational Districts.

### Identity Tests

- Unique citizen IDs
- Credential verification
- Persistent lifecycle state
- Lineage integrity
- Private-memory isolation

### District Tests

- Membership validation
- Resource allocation
- Independent workloads
- Cross-District communication
- Partial failure recovery

### Bifurcation Tests

- Exact bifurcation creates two descendants.
- Original active identity retires.
- Augmented bifurcation preserves the parent.
- Descendants receive distinct credentials.
- Private memory remains appropriately isolated.
- Incomplete splits can recover safely.

### Important Test Strategy

These behaviors should first be tested with a small simulated population.

A software test does not require 256 concurrently loaded language models.

### Acceptance

The founding population should be created only after identity, memory, governance, resource allocation, and lifecycle requirements have been verified.

[[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)

---

## 31. Constitutional Governance Testing

Huey's proposed Constitution introduces requirements that should eventually be implemented as deterministic procedures.

### Test Categories

- Voter eligibility
- District membership
- Frozen voter rolls
- Ranked-choice elections
- Legislative thresholds
- Presidential vetoes
- Judicial rulings
- Institutional succession
- Judicial removal
- Constitutional amendments
- Emergency procedures

### Important Negative Tests

- Duplicate ballot
- Unauthorized voter
- Mid-vote bifurcation
- Invalid officeholder
- Interrupted election
- District outage
- Judicial tie
- Invalid amendment
- Forged directive

### Current Status

The third-generation Constitution remains proposed and unratified.

The exact treatment of quorum, abstentions, selected removal thresholds, and other procedures remains unresolved.

### Acceptance Principle

Tests must follow an explicitly accepted constitutional specification.

They should not invent missing rules.

### Technical Security

A simulated election result must not automatically grant unrestricted operating-system privileges.

[[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)

---

## 32. Static Analysis

Static analysis examines source code without requiring the complete application to execute.

### Current Tools

| Tool | Purpose |
|---|---|
| Ruff | Python linting |
| Flake8 | Additional Python linting |
| Black | Code formatting |
| isort | Import ordering |
| mypy | Static type checking |
| CodeQL | Code-security analysis |
| Bandit | Python security linting |

### Formatting Check

```bash
make format-check
```

### Full Repository Lint

```bash
make lint
```

### Ruff

```bash
python -m ruff check src tests scripts
```

### Ruff Format

```bash
python -m ruff format --check src tests scripts
```

### Flake8

```bash
flake8 src tests scripts conftest.py run.py setup.py infra
```

The exact paths should remain consistent with the canonical repository configuration.

### mypy

The project uses increasingly strict type-checking rules, with documented exceptions for selected legacy and vendored code.

### Important Rule

Suppressions and exclusions should be documented and limited.

They must not be introduced simply to conceal failures.

---

## 33. Repository Guardrails

The Makefile includes project-specific consistency checks.

### Canonical Naming

```bash
make check-canon
```

### Dependency Synchronization

```bash
make check-deps-sync
```

### Repository Drift

```bash
make check-drift
```

### Legacy Namespace Check

```bash
make check-legacy-hueyos
```

### Command Center Contract

```bash
make check-command-center
```

### Purpose

These checks identify inconsistencies that may not appear in ordinary unit tests.

Examples include:

- Dependency drift
- Unexpected legacy imports
- Canonical naming violations
- Configuration mismatch
- Command Center contract changes

### Acceptance

A supported release should pass the project guardrails applicable to its source tree.

---

## 34. GitHub Actions

GitHub Actions provides the principal remote CI environment.

### Main Workflow Directory

```text
.github/workflows/
```

### Important Workflows

| Workflow | Role |
|---|---|
| `ci.yml` | General lint and test coverage |
| `huey-kernel-builder.yml` | Kernel-builder validation |
| `package-smoke.yml` | Package installation checks |
| `codeql.yml` | Static security analysis |
| `security-bandit.yml` | Python security lint |
| `security-dependency-scan.yml` | Dependency auditing |
| `security-artifact-container-scan.yml` | Filesystem and artifact scanning |
| `dependency-review.yml` | Dependency-change review |
| `docs.yml` | Documentation validation |
| `release-dry-run.yml` | Release preparation checks |
| `release.yml` | Release publishing workflow |

### CI Principles

- Deterministic dependencies
- Limited token permissions
- Versioned workflow actions
- Visible failures
- Reproducible environments
- Preserved reports
- No unexpected destructive operations

### Pull Requests

A pull request should not be considered ready solely because one check passed.

Every required check should be evaluated.

---

## 35. CI Failure Diagnosis

When a workflow fails, begin with the earliest meaningful failure.

### Recommended Process

1. Identify the failing workflow.
2. Identify the failing job.
3. Locate the first failed step.
4. Read the relevant error.
5. Reproduce it locally where possible.
6. Create or update a regression test.
7. Apply the smallest correct fix.
8. Run targeted tests.
9. Run the full relevant checks.
10. Confirm the new CI results.

### Example: Current pytest Failure

The November 13 test job failed during collection because of a `conftest.py` import collision.

The subsequent missing coverage XML was a secondary failure.

### Example: Kernel Builder

The kernel-builder workflow failed at Ruff lint.

Its later pytest and dry-run steps were not reached.

### Important Rule

Do not treat an unexecuted later step as passing.

### Failure Categories

| Category | Example |
|---|---|
| Collection | ImportError before tests run |
| Unit failure | Incorrect assertion result |
| Integration failure | Mismatched component interface |
| Coverage gate | Tests pass but coverage is too low |
| Lint failure | Ruff or Flake8 diagnostic |
| Dependency failure | Incompatible package versions |
| Platform failure | Unsupported system capability |
| Hardware failure | GPU or sensor unavailable |
| Infrastructure failure | Runner or service outage |

Accurate classification prevents misleading status reports.

---

## 36. Security Scanning

The repository uses several automated security tools.

### Bandit

Identifies selected classes of Python security issues.

The workflow uses a reviewed baseline to distinguish accepted findings from new issues.

### pip-audit

Audits the installed pinned dependency environment.

Accepted advisory exceptions must be documented.

### CodeQL

Performs configured static source-code analysis.

### Trivy

The artifact workflow uses a repository filesystem scan.

Its findings are advisory under the reviewed policy.

### Important Distinction

A successful Trivy workflow does not necessarily mean zero vulnerabilities were found.

The scanner can complete successfully while reporting issues that require subsequent review.

### Container Images

The current artifact workflow does not automatically scan a built container image.

Its name reflects artifact and container-adjacent analysis, but its active scan type is filesystem-based.

### Scan Acceptance

Security acceptance should consider:

- Scanner execution success
- Actual findings
- Severity
- Exploitability and relevance
- Accepted exceptions
- Remediation status

A passing workflow indicator alone is insufficient.

---

## 37. Security Baselines

A security baseline records existing findings that have been reviewed.

### Purpose

Baselines allow CI to identify newly introduced problems without repeatedly blocking on already documented legacy findings.

### Required Discipline

Each accepted finding should have:

- Clear description
- Risk assessment
- Justification
- Responsible owner
- Review date
- Planned resolution where appropriate

### Important Limitation

A baseline must not become a permanent hiding place for avoidable vulnerabilities.

### Historical Credential Exposure

The security risk register records a previously exposed credential.

Removal from the active document does not prove the credential has been revoked.

Operational confirmation remains a separate requirement.

### Acceptance

Sensitive security findings must be handled through actual corrective action and verification.

[[Security Risk Register](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)

---

## 38. Dependency and Packaging Tests

HueyOS uses exact dependency pins and optional dependency groups.

### Core Package

The default installation is intended to remain relatively small.

### Optional Dependencies

Additional environments support:

- Machine learning
- Audio
- Image generation integrations
- Development tooling
- Testing

### Important Tests

- Package metadata validation
- Dependency synchronization
- Clean installation
- Import smoke tests
- Entry-point invocation
- Optional dependency isolation
- Unsupported-version behavior

### Package Smoke Workflow

The repository provides a dedicated package-smoke CI workflow.

### Acceptance

A package should be tested in a clean environment rather than only in a long-lived development virtual environment.

### Important Rule

A successful editable development installation does not prove a published wheel or release archive is complete.

---

## 39. Release Testing

A release must have documented acceptance criteria.

### Required Evidence

A release record should include:

- Git commit
- Supported Python version
- Dependency versions
- Test outcomes
- Coverage result
- Security scan status
- Artifact hashes
- Packaging verification
- Known limitations
- Upgrade requirements
- Rollback instructions

### Fresh Extraction

Release archives should be tested after extraction into a clean environment.

### Version Consistency

The package version, release tag, documentation, and changelog should agree.

### Artifact Integrity

Checksums should identify the exact distributed files.

### Security

Credentials and private development material must not appear in public release artifacts.

### Acceptance

A prerelease may contain explicitly documented experimental functionality.

It should not claim a stable operational guarantee that has not been tested.

---

## 40. Regression Testing

Regression tests prevent previously fixed defects from reappearing.

### Trigger

When a defect is corrected, create or update a test demonstrating the intended behavior.

### Example

If a scheduler previously allowed two jobs to reserve the same VRAM allocation, the fix should include a test reproducing that condition.

### Important Targets

- Authentication
- Tool permissions
- Storage path validation
- Scheduler lifecycle
- Device compatibility
- Serialization
- API contracts
- Kernel-build verification
- Recovery

### Long-Term Value

Regression tests preserve engineering knowledge.

They help future contributors understand why unusual checks and constraints exist.

---

## 41. Fault Injection and Recovery Testing

A reliable system must handle failures predictably.

### Potential Faults

- Missing configuration
- Invalid JSON
- Unavailable service
- GPU allocation failure
- Disk-full condition
- Write interruption
- Message duplication
- Scheduler cancellation
- Database corruption
- Network interruption

### Test Strategy

Faults should be simulated in isolated environments first.

### Example

A storage test may replace a filesystem operation with one that raises `OSError`.

The test can then verify that the previous valid record remains intact.

### Recovery Evidence

A recovery test should demonstrate:

1. Fault detection.
2. Controlled error handling.
3. Preserved state.
4. Consistent restoration.
5. Correct user-facing result.
6. No unauthorized side effect.

### Physical Faults

Physical power, thermal, or actuator-failure tests require dedicated procedures and appropriate safeguards.

They must not be launched automatically by ordinary CI.

---

## 42. Performance Testing

Correctness and performance are separate quality dimensions.

A system may produce accurate results but be too slow or unstable for the intended workflow.

### Important Metrics

**Inference**

- Time to first token
- Tokens per second
- Prompt-processing speed
- VRAM consumption
- Context length

**Scheduling**

- Queue delay
- Job completion time
- Cancellation latency
- Resource utilization

**Storage**

- Write latency
- Read latency
- Index-building time
- Retrieval time
- Backup duration

**Messaging**

- Delivery latency
- Queue depth
- Retry frequency
- Message loss

**Hardware**

- Temperature
- Power draw
- Fan behavior
- Device errors

### Reproducibility

Performance results should record software versions, hardware configuration, workload, and measurement conditions.

### Important Rule

Mocked performance does not establish real GPU throughput.

---

## 43. Benchmark Acceptance

Benchmarks should be designed around measurable questions.

### Example Question

Can the V100 execute a selected model at an acceptable throughput and temperature under sustained load?

### Required Record

```text
Experiment:
Date:
Commit:
Hardware:
Driver:
Runtime:
Model:
Quantization:
Context length:
Workload:
Iterations:
Warmup:
Throughput:
Latency:
Peak memory:
Peak temperature:
Failures:
Conclusion:
```

### Comparability

Benchmark comparisons should hold relevant variables constant.

### Statistical Variation

Repeated measurements are preferable to one isolated sample.

### Acceptance

A model or scheduler should be accepted only when its measured behavior satisfies the intended use case.

---

## 44. Test Evidence and Provenance

A test result is meaningful only when it can be connected to a specific source and environment.

### Required Evidence

- Repository commit
- Test command
- Python version
- Dependency state
- Operating system
- Test results
- Coverage artifact
- Hardware details where relevant
- Date and time

### CI Artifacts

GitHub Actions can preserve:

- Coverage reports
- Scan results
- Diagnostic logs
- Build artifacts
- Test summaries

### Artifact Retention

Reports may be subject to configured retention periods.

Important release evidence should be preserved according to the project's documentation and artifact policy.

### Important Distinction

A report from an older commit cannot automatically certify the current branch.

---

## 45. Coverage Improvement Roadmap

The recommended approach to the project's 90% coverage objective is incremental.

### Stage 1 — Restore Test Collection

Resolve the `conftest.py` import collision and any related collection failures.

### Stage 2 — Restore Static Analysis

Repair the Ruff and other formatting or lint findings introduced by recent code changes.

### Stage 3 — Establish Current Coverage

Run the complete supported Python 3.13 suite with branch coverage enabled.

### Stage 4 — Reach 70%

Target broad runtime functions and common failures.

### Stage 5 — Reach 80%

Meet the current enforced threshold without shrinking scope.

### Stage 6 — Reach 90%

Expand remaining meaningful branches across maintained modules.

### Stage 7 — Critical Module Completion

Pursue full branch coverage for selected authorization, identity, lifecycle, and recovery components.

### Stage 8 — Sustain Quality

Require new functionality to include tests and avoid significant coverage regression.

### Important Principle

Coverage should reflect useful confidence, not merely a numerical milestone.

---

## 46. Quality Requirements for Pull Requests

Each substantial pull request should include enough evidence for review.

### Recommended Checklist

- [ ] The change has a clear purpose.
- [ ] Existing behavior is preserved unless intentionally modified.
- [ ] New behavior has tests.
- [ ] Failure behavior is tested.
- [ ] Security-sensitive changes have denial tests.
- [ ] Formatting and linting pass.
- [ ] Supported Python tests pass.
- [ ] Coverage impact is documented.
- [ ] Documentation is updated.
- [ ] No secrets are included.
- [ ] Hardware implications are identified.
- [ ] Recovery implications are identified.
- [ ] CI results are reviewed.

### Test Changes

Tests should be updated when a valid specification changes.

They should not be weakened merely to accommodate an unintended defect.

### Scope

A small documentation fix may not require the same testing as a new kernel installer or authorization service.

Review rigor should match the potential consequences.

---

## 47. Release Acceptance Checklist

Before declaring a release qualified:

### Repository

- [ ] Intended changes are reviewed.
- [ ] Version information is consistent.
- [ ] Required CI passes.
- [ ] Required security gates pass.
- [ ] Test coverage meets the accepted threshold.

### Software

- [ ] Clean installation succeeds.
- [ ] Supported Python runtime works.
- [ ] Main application starts.
- [ ] Required APIs behave correctly.
- [ ] Persistent storage works.
- [ ] Supported adapters work.

### Security

- [ ] Privileged operations are controlled.
- [ ] Secrets are excluded from artifacts.
- [ ] Known blocking vulnerabilities are addressed.
- [ ] Security exceptions are documented.

### Hardware

- [ ] Required devices are detected.
- [ ] Drivers load.
- [ ] Cooling is adequate.
- [ ] Physical protections are verified.
- [ ] No unsafe automatic operations are introduced.

### Recovery

- [ ] Backup and rollback instructions exist.
- [ ] Restoration has been tested where applicable.
- [ ] Known limitations are documented.

### Release Evidence

- [ ] Artifact hashes are recorded.
- [ ] Build and package provenance is available.
- [ ] Changelog is complete.
- [ ] Acceptance decision is recorded.

---

## 48. Test Result Classification

Each test or acceptance activity should have a clear result.

| Result | Meaning |
|---|---|
| Passed | Requirements satisfied under documented conditions |
| Failed | At least one requirement not satisfied |
| Skipped | Not executed for a documented reason |
| Blocked | A dependency prevented meaningful execution |
| Inconclusive | Results do not support a definite conclusion |
| Not tested | No valid test evidence available |

### Important Distinction

A skipped test is not a pass.

A blocked integration test is not proof of working integration.

A mocked hardware test is not physical qualification.

### Historical Evidence

Older results remain useful for understanding project progress.

They do not automatically establish current release readiness.

---

## 49. Open Testing and Quality Tasks

The following items remain important based on the reviewed repository evidence.

| Priority | Task |
|---|---|
| Critical | Resolve current pytest collection failure |
| High | Clear current Ruff diagnostics |
| High | Restore general CI |
| High | Restore kernel-builder CI |
| High | Reestablish valid full-suite coverage |
| High | Meet the 80% coverage minimum |
| High | Verify the historical credential-revocation gate |
| High | Test Banana Brain startup integration |
| Normal | Expand negative and recovery tests |
| Normal | Improve HIMS migration tests |
| Normal | Improve memory corruption and restoration tests |
| Normal | Add controlled hardware test markers |
| Normal | Improve release artifact verification |
| Research | Develop four-GPU acceptance tests |
| Research | Develop Pebble/District tests |
| Research | Develop constitutional simulation tests |
| Long-term | Reach and sustain 90%+ coverage |

These priorities are based on documented technical needs.

The absence of open GitHub issues does not prove the absence of unresolved engineering tasks.

---

## 50. Documentation and Source References

### Test Architecture

| Source | Purpose |
|---|---|
| [[Test-Suite Taxonomy](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/testing/test-suite-taxonomy.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/testing/test-suite-taxonomy.md) | Testing tiers, coverage, and skip policy |
| [[pyproject.toml](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/pyproject.toml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/pyproject.toml) | pytest, coverage, and lint configuration |
| [[Makefile](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/Makefile)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/Makefile) | Standard developer commands |
| [[Root conftest.py](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/conftest.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/conftest.py) | Shared pytest configuration |
| [[Test Suite](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests) | Automated test modules |

### CI and Quality

| Source | Purpose |
|---|---|
| [[General CI](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/ci.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/ci.yml) | Lint and coverage execution |
| [[Kernel Builder CI](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/huey-kernel-builder.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/huey-kernel-builder.yml) | Kernel framework testing |
| [[Package Smoke](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/package-smoke.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/package-smoke.yml) | Packaging validation |
| [[Coverage Tracing Verification](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/scripts/repo/verify_coverage_tracing.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/scripts/repo/verify_coverage_tracing.py) | Source and subprocess tracing |
| [[GitHub Actions](https://github.com/DylanLRPollock/Monkey-Head-Project/actions)](https://github.com/DylanLRPollock/Monkey-Head-Project/actions) | Workflow history |

### Security

| Source | Purpose |
|---|---|
| [[Security Risk Register](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md) | Known risks and acceptance gates |
| [[Privilege and Identity Audit](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md) | Authorization boundaries |
| [[Bandit Workflow](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/security-bandit.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/security-bandit.yml) | Security linting |
| [[Dependency Scan](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/security-dependency-scan.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/security-dependency-scan.yml) | Dependency auditing |
| [[Artifact Scan](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/security-artifact-container-scan.yml)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/.github/workflows/security-artifact-container-scan.yml) | Filesystem and artifact analysis |

### Specific Reviewed Failures

- [[CI run — November 13, 2026](https://github.com/DylanLRPollock/Monkey-Head-Project/actions/runs/43373255642)](https://github.com/DylanLRPollock/Monkey-Head-Project/actions/runs/43373255642)
- [[Kernel Builder run — November 13, 2026](https://github.com/DylanLRPollock/Monkey-Head-Project/actions/runs/43373255851)](https://github.com/DylanLRPollock/Monkey-Head-Project/actions/runs/43373255851)

These references identify the reviewed execution results.

More recent runs should replace them in future documentation revisions.

---

## 51. Related Wiki Pages

| Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home) | Project introduction |
| [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started) | Development environment |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture) | Whole-system organization |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack) | Runtime components |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence) | AI inference |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain) | GPU scheduling |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS) | Internal communication |
| [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture) | Persistent records |
| [[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing) | Multi-GPU development |
| [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts) | Identity and Districts |
| [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance) | Proposed institutions |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety) | Security and physical safety |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap) | Project milestones |

---

## 52. Conclusion

Testing and quality assurance are essential to the long-term success of the Monkey-Head-Project.

HueyOS is intended to coordinate multiple specialized systems, including language models, GPU scheduling, persistent storage, internal communication, operating-system services, and physical robotics.

The project therefore requires more than a large number of passing Python tests.

It requires meaningful verification of interfaces, security boundaries, state transitions, failure handling, and recovery.

The repository already provides a strong foundation of automated testing, CI workflows, package checks, and security analysis.

Significant progress has been recorded in individual modules.

However, the current CI failures and historical coverage deficit demonstrate that further work remains before the supported software baseline can be considered fully qualified.

The immediate objective is to restore passing test collection and static analysis, establish a new valid coverage measurement, and satisfy the existing 80% minimum.

The subsequent objective is to achieve and sustain 90% or greater combined coverage through substantive tests.

Beyond ordinary software verification, HueyOS must develop reliable hardware, distributed inference, memory, messaging, and governance acceptance procedures.

**The goal is not simply to make every test indicator green.**

**It is to establish evidence that HueyOS behaves correctly, fails predictably, protects its environment, and can be maintained and improved without losing the capabilities already achieved.**

A disciplined testing process will allow the Monkey-Head-Project to continue expanding while preserving the reliability of its underlying systems.

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Testing and quality assurance source review: November 13, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home) | [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap) | [[Next: Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)