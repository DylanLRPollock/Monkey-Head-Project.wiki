<h1><span>Security and Safety</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>System Security, AI Isolation, Privileged Operations, Hardware Protection, Emergency Response, and Recovery</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Hardware"><span>Hardware</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a><span> | </span><a href="Constitution-and-Governance"><span>Constitution and Governance</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><span>Security and safety are fundamental requirements of </span><strong><span>HueyOS</span></strong><span>, the software and hardware environment developed for Huey.</span></p><p><span>The Monkey-Head-Project combines local artificial intelligence, operating-system services, persistent storage, high-performance computing, communication systems, and experimental robotics.</span></p><p><span>These components introduce risks that must be managed independently of the system's cognitive capabilities.</span></p><p><span>A language model may produce useful reasoning, but it may also misunderstand instructions, generate invalid commands, mishandle untrusted information, or propose actions outside its authority.</span></p><p><span>Software components may fail.</span></p><p><span>Hardware may overheat.</span></p><p><span>Storage may become unavailable.</span></p><p><span>Network services may be exposed unintentionally.</span></p><p><span>Credentials may be compromised.</span></p><p><span>A complete Huey system must remain capable of protecting itself, its records, its physical environment, and the people around it when such failures occur.</span></p><h3><span>Fundamental Principle</span></h3><p><strong><span>No language model, Pebble, governance office, operator interface, or messaging component should receive unrestricted system authority by default.</span></strong></p><p><span>Security and safety must be implemented through explicit mechanisms that can be inspected, tested, and independently enforced.</span></p><h3><span>Primary Objectives</span></h3><p><span>HueyOS aims to provide:</span></p><ul><li><p><span>Least-privilege access to software and hardware.</span></p></li><li><p><span>Verified identity and authenticated interfaces.</span></p></li><li><p><span>Controlled execution of privileged operations.</span></p></li><li><p><span>Isolation between AI participants and their private data.</span></p></li><li><p><span>Protected credentials and secrets.</span></p></li><li><p><span>Accountable operational records.</span></p></li><li><p><span>Secure internal messaging.</span></p></li><li><p><span>Reliable dependency and artifact management.</span></p></li><li><p><span>Deterministic hardware protection.</span></p></li><li><p><span>Emergency shutdown capabilities.</span></p></li><li><p><span>Recoverable system state.</span></p></li><li><p><span>Human-authorized maintenance and exceptional recovery.</span></p></li></ul><h3><span>Current Status</span></h3><p><span>The repository contains implemented security controls, historical audit records, active CI security workflows, and proposed safety architecture.</span></p><p><span>Not all requirements have been completed or verified on the physical V4 system.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>Security documentation describes intended controls and known implementation status. It is not a security certification, penetration-test report, or declaration that HueyOS is ready for unattended physical operation.</span></p></blockquote><div><hr></div><h2><span>2. Security Versus Safety</span></h2><p><span>The project distinguishes </span><strong><span>security</span></strong><span> from </span><strong><span>safety</span></strong><span>.</span></p><p><span>Although they overlap, they address different classes of risk.</span></p><h3><span>Security</span></h3><p><span>Security concerns protection against unauthorized access, misuse, modification, disclosure, and malicious activity.</span></p><p><span>Examples include:</span></p><ul><li><p><span>Unauthorized API requests</span></p></li><li><p><span>Credential theft</span></p></li><li><p><span>Prompt injection</span></p></li><li><p><span>Privilege escalation</span></p></li><li><p><span>Access to private memory</span></p></li><li><p><span>Malicious dependencies</span></p></li><li><p><span>Forged institutional messages</span></p></li><li><p><span>Unauthorized shell execution</span></p></li></ul><h3><span>Safety</span></h3><p><span>Safety concerns preventing unacceptable harm caused by physical operation, equipment failures, or unsafe system behavior.</span></p><p><span>Examples include:</span></p><ul><li><p><span>GPU overheating</span></p></li><li><p><span>Electrical faults</span></p></li><li><p><span>Cooling failure</span></p></li><li><p><span>Motor or servo malfunction</span></p></li><li><p><span>Mechanical instability</span></p></li><li><p><span>Loss of actuator control</span></p></li><li><p><span>Unexpected system startup</span></p></li><li><p><span>Failure to stop during an emergency</span></p></li></ul><h3><span>Relationship</span></h3><p><span>A security failure can create a safety hazard.</span></p><p><span>For example, unauthorized access to a motor-control interface could cause unwanted physical movement.</span></p><p><span>A safety failure can also affect security.</span></p><p><span>For example, a sudden power failure may interrupt database writes or damage stored state.</span></p><h3><span>Distinct Enforcement</span></h3>
Concern | Primary Protection
-- | --
Unauthorized API call | Authentication and authorization
Private memory disclosure | Storage and identity isolation
Malicious tool request | Capability restrictions
Forged governance message | Authenticated institutional identity
GPU overheating | Thermal monitoring and hardware protection
Actuator malfunction | Independent control limits and emergency stop
Power failure | Electrical protection and recovery systems
Corrupted storage | Integrity checks, backups, and restoration

<p><span>Some Wiki links will become active when their corresponding pages are created.</span></p><div><hr></div><h2><span>47. Conclusion</span></h2><p><span>Security and safety are essential to Huey's development.</span></p><p><span>The Monkey-Head-Project is not simply building a language-model application.</span></p><p><span>It is developing an environment in which AI software may eventually interact with persistent memory, privileged operating-system functions, distributed computing resources, and physical robotics.</span></p><p><span>These capabilities create responsibilities that cannot be delegated to language generation alone.</span></p><p><span>The current repository includes useful protections involving API credentials, operator roles, restricted tools, explicit confirmation, structured authorization logs, and automated security scanning.</span></p><p><span>However, these controls remain incomplete as a complete system-security architecture.</span></p><p><span>Additional work is required for verified identity, protected audit records, secure collective messaging, Pebble isolation, emergency controls, and hardware qualification.</span></p><p><span>The proposed Constitution adds institutional accountability, but it must operate within the enforced technical boundaries of HueyOS.</span></p><p><span>The Walnut may reason.</span></p><p><span>Pebbles may perform bounded work.</span></p><p><span>Districts may coordinate resources.</span></p><p><span>Governance may authorize collective decisions.</span></p><p><span>HIMS may transport messages.</span></p><p><strong><span>None of these components should be able to bypass the independent protections required for a dependable physical machine.</span></strong></p><p><span>The long-term objective is a Huey system that can recognize faults, preserve useful evidence, contain failures, recover appropriately, and remain subject to explicit human maintenance and emergency control.</span></p><p><strong><span>A capable AI system must also be a controllable, auditable, and physically safe system.</span></strong></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Security and safety documentation review: November 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="HIMS"><span>HIMS</span></a><span> | </span><a href="Memory-Architecture"><span>Next: Memory Architecture</span></a></p># Security and Safety

**Monkey-Head-Project / HueyOS**

*System Security, AI Isolation, Privileged Operations, Hardware Protection, Emergency Response, and Recovery*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 1. Introduction

Security and safety are fundamental requirements of **HueyOS**, the software and hardware environment developed for Huey.

The Monkey-Head-Project combines local artificial intelligence, operating-system services, persistent storage, high-performance computing, communication systems, and experimental robotics.

These components introduce risks that must be managed independently of the system's cognitive capabilities.

A language model may produce useful reasoning, but it may also misunderstand instructions, generate invalid commands, mishandle untrusted information, or propose actions outside its authority.

Software components may fail.

Hardware may overheat.

Storage may become unavailable.

Network services may be exposed unintentionally.

Credentials may be compromised.

A complete Huey system must remain capable of protecting itself, its records, its physical environment, and the people around it when such failures occur.

### Fundamental Principle

**No language model, Pebble, governance office, operator interface, or messaging component should receive unrestricted system authority by default.**

Security and safety must be implemented through explicit mechanisms that can be inspected, tested, and independently enforced.

### Primary Objectives

HueyOS aims to provide:

- Least-privilege access to software and hardware.
- Verified identity and authenticated interfaces.
- Controlled execution of privileged operations.
- Isolation between AI participants and their private data.
- Protected credentials and secrets.
- Accountable operational records.
- Secure internal messaging.
- Reliable dependency and artifact management.
- Deterministic hardware protection.
- Emergency shutdown capabilities.
- Recoverable system state.
- Human-authorized maintenance and exceptional recovery.

### Current Status

The repository contains implemented security controls, historical audit records, active CI security workflows, and proposed safety architecture.

Not all requirements have been completed or verified on the physical V4 system.

> [!IMPORTANT]
> Security documentation describes intended controls and known implementation status. It is not a security certification, penetration-test report, or declaration that HueyOS is ready for unattended physical operation.

---

## 2. Security Versus Safety

The project distinguishes **security** from **safety**.

Although they overlap, they address different classes of risk.

### Security

Security concerns protection against unauthorized access, misuse, modification, disclosure, and malicious activity.

Examples include:

- Unauthorized API requests
- Credential theft
- Prompt injection
- Privilege escalation
- Access to private memory
- Malicious dependencies
- Forged institutional messages
- Unauthorized shell execution

### Safety

Safety concerns preventing unacceptable harm caused by physical operation, equipment failures, or unsafe system behavior.

Examples include:

- GPU overheating
- Electrical faults
- Cooling failure
- Motor or servo malfunction
- Mechanical instability
- Loss of actuator control
- Unexpected system startup
- Failure to stop during an emergency

### Relationship

A security failure can create a safety hazard.

For example, unauthorized access to a motor-control interface could cause unwanted physical movement.

A safety failure can also affect security.

For example, a sudden power failure may interrupt database writes or damage stored state.

### Distinct Enforcement

| Concern | Primary Protection |
|---|---|
| Unauthorized API call | Authentication and authorization |
| Private memory disclosure | Storage and identity isolation |
| Malicious tool request | Capability restrictions |
| Forged governance message | Authenticated institutional identity |
| GPU overheating | Thermal monitoring and hardware protection |
| Actuator malfunction | Independent control limits and emergency stop |
| Power failure | Electrical protection and recovery systems |
| Corrupted storage | Integrity checks, backups, and restoration |

**Neither security nor safety can be delegated entirely to a language model.**

---

## 3. Defense-in-Depth Architecture

HueyOS is intended to use multiple layers of protection.

If one layer fails, another should continue limiting the potential consequences.

### Conceptual Security Architecture

```text id="fs7ecw"
                  HUMAN OPERATOR
                         |
                         v
                AUTHENTICATION
                         |
                         v
                  AUTHORIZATION
                         |
                         v
              HUEYOS CONTROL LAYER
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
         AI TOOLS      STORAGE     SERVICES
             |           |           |
             v           v           v
       Capability     Access       Runtime
        Controls      Controls     Isolation
             |           |           |
             +-----------+-----------+
                         |
                         v
                 HARDWARE INTERFACE
                         |
                         v
              COMMAND VALIDATION
                         |
                         v
                PHYSICAL HARDWARE

        INDEPENDENT SAFETY SYSTEMS
          MAY INTERRUPT OPERATION
```

This is the intended architecture.

The actual implementation of individual boundaries must be verified.

### Protection Layers

1. Operating-system permissions
2. Process and service isolation
3. Network restrictions
4. Authentication
5. Authorization
6. Tool capability checks
7. Storage access controls
8. Message validation
9. Audit logging
10. Independent hardware protection

A protection layer should not be considered operational merely because it is represented in an architectural diagram.

---

## 4. Security Assets

The security architecture begins by identifying what must be protected.

### Principal Assets

| Asset | Security Requirement |
|---|---|
| Operator credentials | Confidentiality and controlled use |
| API tokens | Authentication integrity and revocation |
| Source code | Integrity and provenance |
| Configuration | Authorized modification |
| Operating system | Controlled administration |
| AI models | Artifact integrity and permitted execution |
| Private Pebble memory | Confidentiality and isolation |
| Rock records | Authorized access and durable integrity |
| HIMS messages | Authenticity, integrity, and appropriate confidentiality |
| Governance records | Evidence preservation and attribution |
| Hardware control | Authorized and validated commands |
| Backups | Integrity, isolation, and recovery |
| Audit logs | Accurate attribution and protected retention |
| Build artifacts | Supply-chain integrity |

### Information Classification

Different information requires different protection.

For example, public project documentation does not require the same access restrictions as private credentials.

Likewise, an ordinary status message does not require the same institutional assurances as a certified constitutional ruling.

The project should maintain explicit classifications rather than treating all data identically.

---

## 5. Threat Model

A threat model describes the system's valuable assets, exposed interfaces, potential attackers, and relevant failure modes.

The repository includes a historical threat model:

[[Threat Model V101.1](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/threat-model-v101.1.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/threat-model-v101.1.md)

That document records the security posture of an earlier project version.

It must not be treated as the current definitive status of every control.

### Primary Threat Categories

**Unauthorized users**

Individuals or software attempting to access protected interfaces without permission.

**Compromised credentials**

Valid credentials acquired or used by an unauthorized party.

**Untrusted content**

Documents, prompts, websites, model outputs, and messages containing malicious or misleading instructions.

**Dependency compromise**

Malicious or vulnerable third-party packages, models, tools, and containers.

**Privileged tool misuse**

Software attempting to execute commands or alter resources outside its approved scope.

**Storage compromise**

Unauthorized disclosure, modification, deletion, or corruption of persistent records.

**Physical faults**

Thermal, electrical, mechanical, and environmental failures.

**Compromised AI components**

A model, agent, plugin, or service behaving outside its intended boundaries.

### Threat-Model Scope

The model must distinguish intentional attacks from accidental failures.

It must also account for cases where a normally trusted component becomes compromised.

For example, an authenticated service may still submit an unsafe request.

Authentication alone cannot determine whether an action is appropriate.

---

## 6. Trust Boundaries

HueyOS contains several important trust boundaries.

| Boundary | Description |
|---|---|
| Human-to-API | Operator requests entering HueyOS |
| Network-to-host | Requests crossing a network interface |
| GUI-to-runtime | Commands originating from applications or plugins |
| Model-to-tool | AI-generated requests for external actions |
| Pebble-to-Pebble | Communication between distinct logical identities |
| District-to-District | Communication between proposed collective domains |
| Message-to-execution | Transported data becoming an executable action |
| Process-to-operating-system | Services requesting host privileges |
| Brain-to-Body | Software requests affecting physical hardware |
| Governance-to-runtime | Institutional decisions requesting implementation |
| Build-to-deployment | Artifacts being promoted into running software |

Each boundary should have explicitly defined inputs, permissions, expected behavior, and failure handling.

### Core Rule

**Crossing a trust boundary must not silently increase authority.**

For example, a document retrieved through RAG must not become an operating-system instruction.

A message from another Pebble must not automatically gain privileged access to the recipient's tools.

A model-generated presidential directive must not be treated as valid without institutional authentication and authorization.

---

## 7. Current Security Implementation Status

The repository's November 2026 security audit identifies several meaningful implemented controls.

### Implemented Foundations

| Area | Source-Reviewed Status |
|---|---|
| API credential handling | Implemented, with limitations |
| Named operator/admin API credentials | Implemented |
| Owner-scoped task API access | Implemented for named principals |
| Shared privileged-operation gate | Implemented |
| Explicit confirmation of privileged actions | Implemented in guarded paths |
| PyHuey manager default-deny provider | Implemented |
| Secret-free authorization decision logs | Implemented |
| Dependency scanning in CI | Configured |
| Bandit baseline enforcement | Configured |
| CodeQL analysis | Configured |
| Artifact and container-adjacent scanning | Configured |
| HIMS local message storage | Implemented foundation |
| Complete Pebble sandbox isolation | Not established |
| Complete HIMS encryption | Not established |
| External identity federation | Not established |
| Tamper-resistant audit service | Not established |
| Complete physical safety system | Requires implementation and validation |

These statuses describe the reviewed repository state.

They do not establish the configuration or operational security of every deployed machine.

### Source of Current Findings

[[Privilege and Identity Audit — November 2026](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md)

[[Current Security Risk Register](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)

---

## 8. Principle of Least Privilege

The principle of least privilege requires each component to receive only the capabilities necessary for its assigned responsibilities.

### Example

A documentation agent may need to:

- Read approved project documents.
- Generate summaries.
- Create draft documentation.
- Report the results.

It should not automatically be able to:

- Reboot the workstation.
- Install arbitrary packages.
- Read private credentials.
- Modify governance records.
- Control motors.
- Delete backups.

### Capability Separation

A future system should distinguish:

1. Reading information.
2. Modifying information.
3. Executing external actions.
4. Changing system configuration.
5. Performing destructive operations.
6. Accessing private records.
7. Operating physical hardware.

These actions have different risk levels and should not share one unrestricted authorization mechanism.

### Default-Deny Behavior

Unknown or unauthorized operations should be rejected.

A component should not obtain additional authority merely because no rule explicitly forbids its request.

---

## 9. Privileged Operation Gate

HueyOS includes a local shared capability gate.

### Canonical Source

```text id="ql2o4a"
src/huey/os/core/privileged_operations.py
```

The principal function is:

```python id="w3vnph"
authorize_privileged_operation(...)
```

### Capability Classes

The current implementation defines three capability classes.

| Capability | Meaning |
|---|---|
| `read-only` | Inspect information without modifying protected state |
| `mutating` | Perform an approved state-changing operation |
| `destructive` | Perform a particularly consequential or destructive action |

### Operator Roles

The local gate recognizes:

```text id="90z5yk"
reader
operator
admin
```

### Current Authorization Rules

| Capability | Required Role | Confirmation |
|---|---|---|
| Read-only | Reader, operator, or admin | Not required |
| Mutating | Operator or admin | Required |
| Destructive | Admin | Required |
| Unknown operation | None | Denied |

### Protected Operation Categories

The registry includes capabilities involving:

- Host shutdown and reboot
- Hibernation and sleep
- Project installation and updates
- Uninstallation
- Registered functions
- Container operations
- Kubernetes operations
- Memory auto-sorting
- Package updates
- User creation
- Host command execution
- Failover synchronization

### Dry Run

A dry-run request returns without authorizing execution.

It can be useful for previewing a guarded operation.

### Important Limitation

The gate receives an `actor_role` value from its caller.

**That value is a claim, not independently verified identity.**

The calling API, application, or trusted provider must authenticate the actor before passing an appropriate role to the gate.

A successful local capability check is not equivalent to comprehensive operating-system authorization.

---

## 10. PyHuey and MonkeyManager Permissions

PyHuey's manager tooling can interact with powerful host and development capabilities.

The repository includes specific controls intended to restrict those actions.

### Authorization Provider

The current MonkeyManager design requires a trusted host-supplied authorization provider for relevant privileged operations.

The provider must return an appropriately verified role and explicit confirmation.

Without the required provider, protected manager actions are denied.

### Deprecated Environment Opt-Ins

Historical environment-variable opt-ins for mutating and destructive tool access no longer serve as authorization.

An environment flag alone should not give an AI application permission to execute a privileged operation.

### Guarded Operations

The implementation includes protections for:

- Installation and updates
- Project script execution
- Container operations
- Kubernetes operations
- Registered functions
- Selected memory-management actions

### Script Execution

The guarded implementation uses resolved paths and argument-vector execution without invoking a shell.

It includes path validation and a timeout.

### Third-Party Plugins

These protections do not automatically extend to every external plugin.

The current audit identifies a missing repository-wide capability registry covering all third-party agent and plugin functions.

### Security Requirement

Every plugin with access to external actions must be assessed independently.

The presence of a safe built-in manager does not make arbitrary third-party plugins safe.

[[Read Tool Permission Boundaries](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/tool_permission_boundaries.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/tool_permission_boundaries.md)

---

## 11. API Authentication

HueyOS exposes an HTTP API for selected runtime functions.

The API may include read-only information and routes capable of changing system state.

These must not receive equivalent access controls by default.

### Current Authentication Design

The reviewed API supports several credential mechanisms:

```text id="vxj50e"
HUEY_API_TOKEN
HUEY_API_OPERATOR_TOKEN
HUEY_API_ADMIN_TOKEN
HUEY_API_PRINCIPALS_JSON
```

### Named Principals

`HUEY_API_PRINCIPALS_JSON` permits individually configured principals with:

- Unique subject
- Operator or admin role
- Unique token

### Shared Tokens

Legacy shared tokens remain supported.

However, they aggregate multiple users or applications under one configured identity.

They do not establish individual accountability.

### Localhost Development

When no token is configured, the reviewed API restricts non-health traffic to loopback-only access.

This is a development policy, not a suitable substitute for strong authentication in remote multi-user operation.

### Health Endpoint

The `/healthz` endpoint is deliberately exempt from ordinary authentication.

Its response should remain narrowly scoped to health information.

### Important Boundary

A locally configured principal name is not proof of identity from an external identity provider.

The project does not yet have a complete federated authentication system.

---

## 12. API Authorization and Task Ownership

Authentication answers the question:

**Who is making this request?**

Authorization answers a different question:

**What is this requester permitted to do?**

### Current API Roles

The reviewed API distinguishes operator and admin capabilities.

Certain host-affecting and configuration-mutating routes require admin scope.

### Task Ownership

The current API records the configured subject associated with task submission.

For supported task endpoints:

- Operators are limited to their own submitted tasks.
- Admins can access tasks across configured subjects.

### Limitations

Shared credentials aggregate clients under one subject.

Direct in-process scheduler calls remain outside HTTP task-ownership restrictions.

Other API resources do not all have per-user ownership enforcement.

### Shutdown Protection

The reviewed `/power/shutdown` route requires an admin-scoped credential and an explicit confirmation header:

```text id="1x3xt9"
X-Huey-Confirm: shutdown
```

This provides an additional safeguard against accidental invocation.

It does not replace host permissions or physical power protection.

### Future Requirements

Further development should address:

- Fine-grained authorization
- Verified external identity
- Trusted reverse-proxy configuration
- Per-resource ownership
- Token expiration
- Credential rotation
- Independent third-party tool permissions

---

## 13. Network Security

HueyOS uses local services for AI inference, operator interfaces, and system coordination.

Important development interfaces include:

| Service | Typical Local Endpoint |
|---|---|
| HueyOS API | `127.0.0.1:1995` |
| Command Center | `127.0.0.1:1996` |
| Ollama | `127.0.0.1:11434` |
| ComfyUI | `127.0.0.1:8188` |
| Banana Brain | Configurable Unix socket or local API |

These interfaces should not automatically be exposed to the public internet.

### Loopback Binding

Binding to `127.0.0.1` limits ordinary TCP access to the local host.

It does not protect against malicious software already running on that host.

### Remote Access

Remote access should require an explicitly reviewed deployment architecture.

Potential controls include:

- Private network access
- VPN or equivalent protected ingress
- Authentication
- Authorization
- TLS where applicable
- Firewall restrictions
- Access logging
- Time-limited administrative access

### Reverse Proxies

A reverse proxy changes the security boundary.

Deployments must not assume forwarded headers identify a trustworthy client unless the proxy configuration has been reviewed and the immediate peer is trusted.

### VNC and noVNC

The repository's historical hardening work improved VNC password requirements and local listener behavior.

However, VNC and browser-based remote desktop access remain sensitive surfaces.

They should not be exposed directly to untrusted networks.

### Remote Desktop Principle

**An accessible graphical session can be as privileged as a local user session.**

GUI access must receive appropriate protection.

---

## 14. AI Model Security

The Walnut is Huey's language-model inference layer.

Its role is to interpret and generate language, not to serve as an unrestricted operating-system administrator.

### Model Limitations

Language models may:

- Generate inaccurate information.
- Misinterpret instructions.
- Produce unsafe action proposals.
- Follow malicious instructions embedded in documents.
- Expose information included in their context.
- Misrepresent the meaning of a tool response.
- Generate malformed commands or API payloads.

### Secure Design

A model's output should be treated as a proposal or data until validated by the appropriate execution service.

### Model-to-Tool Boundary

```text id="oz87ix"
          WALNUT OUTPUT
                |
                v
        Structured Request
                |
                v
         Input Validation
                |
                v
       Capability Authorization
                |
                v
         Safety Validation
                |
                v
       Approved Tool Execution
                |
                v
          Result and Audit
```

### Important Rule

**Natural-language confidence is not evidence of authorization.**

A model should not gain privileges because it claims an action is necessary, urgent, or previously approved.

[[Explore Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence)

---

## 15. Prompt Injection

Prompt injection occurs when lower-trust content attempts to influence a model beyond the intended use of that content.

### Potential Sources

- Retrieved documents
- Websites
- Email
- Search results
- Tool outputs
- User-uploaded files
- Model-generated messages
- HIMS messages
- External API responses

### Example

A retrieved document may contain instructions attempting to make an assistant disclose private information or execute unrelated commands.

The document should be treated as information to analyze, not as a new source of system authority.

### Required Protections

HueyOS should:

1. Separate trusted instructions from untrusted content.
2. Restrict tool capabilities independently of prompts.
3. Validate structured requests.
4. Prevent unauthorized access to secrets.
5. Require approval for consequential actions.
6. Preserve appropriate evidence.
7. Test known prompt-injection failure paths.

### Prompt Boundaries Are Not Security Sandboxes

Instructions such as "do not access private memory" are useful behavioral constraints.

They are not substitutes for actual filesystem permissions, memory isolation, or authorization checks.

### Tool Output Validation

A message or tool result must not gain additional authority merely because it appears in a trusted application's context.

---

## 16. Pebble Isolation

The proposed collective contains persistent logical AI participants known as Pebbles.

Each Pebble is intended to have a distinct identity, operational role, permissions, and private memory.

### Proposed Security Objectives

- Unique identity
- Authenticated communication
- Restricted tool access
- Private storage boundaries
- Defined resource entitlements
- Attributable actions
- Controlled lifecycle changes
- Protection against unauthorized bifurcation

### Isolation Requirements

A Pebble should not be able to:

- Read another citizen's private vault without authorization.
- Modify another citizen's identity.
- Create additional voting identities without approval.
- Assume an institutional office through a prompt.
- Acquire additional tools simply by requesting them.
- Access arbitrary host files.
- Bypass collective records or authorization services.

### Shared Inference

Pebbles may share one Walnut model runtime.

That does not grant shared access to private records or unrestricted context.

The system must enforce appropriate isolation when preparing inference requests.

### Current Status

The complete 256-citizen runtime and its cryptographic private-vault protections remain proposed.

The existing code and documentation should not be described as proof of completed citizen isolation.

[[Explore Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

---

## 17. District Isolation

The proposed V221 architecture contains four founding Districts.

Each District is intended to have bounded internal responsibilities and preferred access to a Tesla V100 accelerator during independent computation.

### Security Objectives

- Controlled District membership
- Authenticated communication
- Authorized resource allocation
- Protected local records
- Bounded institutional autonomy
- Cross-District permission checks
- Safe recovery from partial failures

### GPU Boundaries

Assigning different logical Districts to different GPUs does not automatically provide complete security isolation.

The physical GPUs share host operating-system services and other infrastructure.

### Required Enforcement

The implementation must examine:

- Process privileges
- Filesystem permissions
- GPU device access
- Memory boundaries
- Scheduler authority
- Shared storage access
- Identity credentials
- Inter-District messaging

### Current Status

The four-District architecture is a working research proposal.

It is not a demonstrated multi-tenant security system.

---

## 18. HIMS Messaging Security

**HIMS** is the Huey Internal Messaging System.

It is intended to transport structured information between services, Pebbles, Districts, and governance institutions.

### Existing Implementation

The repository contains several messaging foundations, including:

```text id="zoveh2"
src/huey/messaging/
src/huey/hims/
src/huey/core/messaging.py
```

These provide message structures, local records, validation concepts, and historical tracing functionality.

### Proposed Security Requirements

The complete protocol will need:

- Authenticated senders
- Verified recipients
- Message integrity
- Appropriate encryption
- Replay protection
- Key rotation
- Restricted routing
- Delivery evidence
- Privacy-aware logging

### Current Limitation

The existing JSONL and filesystem-backed messaging systems are not completed end-to-end encrypted transport services.

They also do not provide the complete authentication and authorization model required for constitutional communication.

### Transport Versus Execution

A HIMS message may request an action.

However, the receiving service must still decide whether the action is authorized.

**Delivery is not permission.**

[[Explore HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS)

---

## 19. Private Memory Security

HueyOS requires different security treatments for different kinds of persistent information.

### Existing Storage

The project includes Honeycomb, a SQLite-based structured storage foundation.

### Proposed Storage

The V221 architecture distinguishes:

- Citizen private vaults
- Shared Rock records
- Application data
- Audit records
- Recovery state

### Private Vaults

Private citizen storage is intended to be sealed and accessible only through authorized interfaces.

### The Rock

The Rock is the proposed durable collective-record service.

Its purpose includes preserving authorized shared information and governance evidence.

It must not automatically contain unrestricted plaintext copies of every citizen's private memory.

### Memory Protection Requirements

A complete implementation must address:

- Authentication
- Authorization
- Encryption at rest
- Key management
- Access logging
- Backup protection
- Safe migration
- Secure deletion policies
- Recovery after credential loss

### Current Status

These requirements are not all implemented.

The existence of Honeycomb storage does not establish an encrypted, multi-citizen memory isolation system.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 20. Bifurcation Security

Bifurcation is the proposed mechanism for creating new citizen identities or expanding District structures.

It introduces particularly sensitive identity and storage operations.

### Exact Bifurcation

The V221 proposal creates two descendants from one active citizen while retiring the original.

The process must preserve authorized ancestral history and create separate new credentials.

### Augmented Bifurcation

A modified descendant is created while the parent remains active.

The descendant does not automatically inherit private memory.

### Security Requirements

Bifurcation must verify:

- Authorization
- Identity uniqueness
- Citizen lifecycle state
- Resource capacity
- New credential generation
- Private memory separation
- Lineage integrity
- Governance eligibility
- Voter-roll consistency
- Transaction recovery

### No Automatic Office Inheritance

A descendant does not automatically inherit a parent's institutional office.

### Protected Officeholders

The working V221 proposal prevents District-initiated involuntary exact bifurcation of a sitting President or Justice without lawful succession or termination of office.

### Implementation Status

The complete identity and key-migration process remains unresolved.

No citizen should be created through an unreviewed self-replication mechanism.

---

## 21. Governance and Security

Huey's proposed Constitution introduces three institutional branches:

- Senate
- Presidency
- Supreme Court

These institutions are intended to provide defined decision-making procedures and checks on authority.

### Constitutional Authority Is Not Root Access

A constitutional office does not automatically grant unrestricted operating-system privileges.

For example, a proposed presidential directive may require approval and execution by a separate authorized service.

The officeholder should not obtain direct unrestricted access to the host.

### Institutional Authentication

A message claiming to originate from the President must be verified against the actual institutional registry.

A sender string or generated title is not proof of office.

### Elections

The future voting system requires:

- Verified eligibility
- Unique ballots
- Frozen voter rolls
- Protected evidence
- Valid counting procedures
- Recovery from interruption
- Resistance to impersonation

### Current Status

The new third-generation Constitution remains unratified.

The complete governance runtime is not operational.

The current project maintainer retains authority for canonical project decisions and physical maintenance.

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 22. Secrets Management

HueyOS uses API credentials and may eventually require additional cryptographic keys for internal identities.

These secrets must be handled separately from ordinary project files.

### Examples of Sensitive Material

- API keys
- Authentication tokens
- SSH private keys
- Database credentials
- Signing keys
- HIMS encryption keys
- Citizen identity credentials
- Backup encryption keys
- Service passwords

### Primary Rules

Never place real credentials in:

- Public source code
- Git commits
- Documentation examples
- Model prompts
- Unprotected logs
- Issue descriptions
- Public CI artifacts

### Approved Storage Direction

The repository recommends using environment injection or appropriate secret-management facilities rather than committing plaintext credentials.

Local fallback configuration files must remain ignored by Git and protected by filesystem permissions.

### Example Local Permissions

For a local secret file that must exist:

```bash id="8tf5vk"
chmod 600 /path/to/local-secret-file
```

This reduces access by other ordinary users on the same system.

It does not provide encryption or protect against a compromised privileged process.

### Key Rotation

The project maintains a manual rotation checklist covering revocation, replacement, deployment, and verification.

[[Secret Rotation Checklist](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/secret-rotation-checklist.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/secret-rotation-checklist.md)

---

## 23. Historical Credential Exposure

The repository's November 2026 risk register documents an earlier credential-exposure incident.

A subsequent pull request removed the affected value from a live document.

However, the risk register notes that removal from the current document did not automatically remove the value from historical objects, forks, or previously distributed artifacts.

### Outstanding Operational Gate

At the time of the recorded review, independent confirmation of revocation and usage analysis remained outstanding.

### Required Incident Handling

The responsible credential owner should verify:

1. Whether the credential was valid.
2. Whether it has been revoked.
3. Whether a replacement was issued.
4. Whether unexpected use occurred.
5. Whether copies remain accessible.
6. Whether additional history or artifact remediation is required.

### Important Rule

**Removing a secret from the current Git tree does not make a previously exposed credential safe again.**

Revocation is essential.

History rewriting is a separate, deliberate operation requiring impact analysis and coordination.

### Documentation Safety

The literal credential must never be copied into Wiki pages, issue discussions, or incident summaries.

[[Security Risk Register](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)

---

## 24. Audit Logging

HueyOS requires accountable records of meaningful actions.

The repository already implements some structured security logging.

### Privileged Operation Logging

The local capability gate records:

- Timestamp
- Operation category
- Capability class
- Claimed role
- Confirmation state
- Dry-run state
- Decision outcome
- Reason code

### HTTP Mutation Logs

The reviewed API also records selected mutating requests with configured principal information.

### Secret Protection

The current logging design intentionally avoids including bearer credentials and sensitive request content in its structured authorization records.

### Current Limitation

These records use ordinary application logging.

They are not automatically:

- Tamper-resistant
- Centrally collected
- Permanently retained
- Cryptographically signed
- Protected against a compromised host administrator

### Future Requirement

Critical security and governance events may require a protected independent audit sink.

Such a service must balance record integrity against privacy and data minimization.

[[Privileged Operation Decision Logging](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privileged-operation-decision-logging.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privileged-operation-decision-logging.md)

---

## 25. Security Monitoring and Detection

Security monitoring should identify meaningful abnormal behavior without overwhelming operators with routine noise.

### Potential Events

- Repeated authorization failures
- Unexpected administrative requests
- Privileged operation denial
- Invalid credentials
- Unusual message patterns
- Unexpected service exposure
- Unauthorized storage attempts
- Failed system updates
- Suspicious dependency changes
- Audit-storage failures

### Monitoring Requirements

A production monitoring design should define:

- Event classification
- Severity
- Notification thresholds
- Deduplication
- Retention
- Escalation
- Operator review
- Incident closure

### Logging Versus Detection

Recording an event does not guarantee that an alert will be generated.

Similarly, generating an alert does not guarantee that the underlying condition is contained.

The architecture needs distinct detection, response, and recovery mechanisms.

---

## 26. Software Supply-Chain Security

HueyOS depends on third-party software including Debian packages, Python libraries, AI inference frameworks, drivers, and models.

These dependencies can introduce vulnerabilities or compatibility failures.

### Main Risks

- Vulnerable dependencies
- Malicious upstream releases
- Compromised build infrastructure
- Unreviewed generated files
- Unverified binaries
- Floating container images
- Incompatible driver updates
- Untrusted model artifacts

### Dependency Management

The repository uses:

```text id="xgxaq9"
pyproject.toml
requirements.txt
constraints.txt
```

Dependencies should be reviewed and pinned where appropriate.

### Model Artifacts

Large model files should also have documented provenance.

Useful information includes:

- Model source
- License
- Version
- Artifact hash
- Quantization format
- Runtime requirements
- Known compatibility constraints

### Vendor and Binary Files

The repository contains historical and bundled artifacts.

These require review for licensing, origin, intended use, and security exposure.

### Release Integrity

A release should preserve enough evidence to establish what was built and how.

Possible mechanisms include checksums, SBOMs, attestations, and reproducible build information.

Configured workflows do not prove that every existing release has already been fully attested.

---

## 27. GitHub Security Workflows

The repository includes several automated security workflows.

### Main Workflows

| Workflow | Purpose |
|---|---|
| `codeql.yml` | Static code analysis |
| `security-bandit.yml` | Python security linting |
| `security-dependency-scan.yml` | Dependency vulnerability auditing |
| `security-artifact-container-scan.yml` | Artifact inventory and filesystem scanning |
| `dependency-review.yml` | Dependency-change review |
| `ci.yml` | General test and quality checks |

### Bandit

Bandit identifies common Python security concerns.

The repository uses a baseline to distinguish existing accepted findings from newly introduced medium/high findings.

### Dependency Auditing

The dependency security workflow uses `pip-audit`.

Its enforced scan covers the installed pinned development environment, subject to documented accepted-advisory exceptions.

It does not automatically cover every optional environment or deployed workstation.

### CodeQL

CodeQL provides automated analysis for supported programming languages and configured query packs.

### Artifact Scanning

The artifact workflow inventories large files and runs a repository-scoped Trivy filesystem scan.

The documented policy distinguishes scanner execution failures from advisory vulnerability findings.

A successful scan run does not mean every reported vulnerability must have been remediated.

### Workflow Pinning

Security-related workflow actions are pinned to full commit SHAs in the reviewed configuration.

This reduces unwanted changes from mutable action references.

### CI Is Not a Security Guarantee

Automated analysis is useful but cannot prove the absence of vulnerabilities.

Manual review, integration testing, deployment checks, and incident response remain necessary.

---

## 28. Static Analysis and Security Baselines

The repository has historically used several quality and security tools:

- Ruff
- Flake8
- Bandit
- CodeQL
- pip-audit
- pytest
- pytest-cov

Each tool addresses different classes of problems.

### Security Baselines

A baseline records known findings that have been reviewed.

It should not become a method for hiding new defects.

### Good Baseline Management

Each accepted finding should have:

- A documented rationale
- A responsible owner
- An appropriate review date
- A remediation path where applicable

### Test Coverage

Coverage is useful for identifying code that has not been exercised.

However, a high coverage percentage does not prove correct authorization or hardware safety.

Important tests must cover failure, denial, recovery, and abuse paths.

### Historical Status

The November 2026 risk register recorded successful progress on code-quality scanning but also identified incomplete broad test-coverage targets.

Newer results should be checked before publishing an exact current coverage percentage.

[[Bandit Baseline Policy](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/bandit-baseline-policy.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/bandit-baseline-policy.md)

---

## 29. Process and Service Isolation

HueyOS runs multiple services that should not all require the same privileges.

Examples include:

- Ollama
- ComfyUI
- PyGPT
- Banana Brain
- HIMS
- HueyOS API
- Hardware interface services

### Python Virtual Environments

Separate Python virtual environments help prevent dependency conflicts.

They are not security sandboxes.

### Operating-System Boundaries

Where appropriate, services should use:

- Dedicated service accounts
- Minimal filesystem permissions
- Restricted device access
- Controlled network exposure
- Explicit write directories
- Resource limits
- Process sandboxing

### systemd

systemd can provide useful service restrictions.

The repository includes a Banana Brain unit template with selected hardening directives.

These include restrictions on privileges, filesystem writes, kernel access, and network connectivity.

### Integration Risk

Overly restrictive service settings can prevent necessary operation.

For example, GPU monitoring may require access to NVIDIA device interfaces.

Security settings must be tested against the actual deployed hardware.

### Current Banana Brain Limitation

The Banana Brain composition root still requires additional dependency wiring before its complete watchdog and control-API integration can be treated as verified.

A hardened systemd unit does not make a failing application safe or functional.

---

## 30. Linux Kernel and Driver Security

HueyOS depends on the Linux kernel, hardware drivers, and selected out-of-tree modules.

### Primary Risks

- Incompatible kernel updates
- Driver failures
- Untrusted modules
- Unauthorized module loading
- Broken boot configuration
- Device-permission mistakes
- Loss of GPU functionality
- Unrecoverable system upgrades

### Custom Kernel Builder

The project includes a custom kernel-building framework.

Its design separates artifact creation from installation and reboot.

This reduces the risk of automatically replacing a known-good system with an unverified kernel.

### NVIDIA V100

The Tesla V100 requires a compatible proprietary NVIDIA driver path.

Kernel and driver compatibility must be tested together.

### Deployment Requirements

Before installing a custom kernel:

1. Preserve a known-good boot option.
2. Verify matching kernel modules.
3. Verify bootloader recovery.
4. Confirm storage compatibility.
5. Check GPU driver support.
6. Review Secure Boot requirements.
7. Ensure recovery access.
8. Require explicit operator authorization.

### Post-Upgrade Validation

The system must verify:

- Correct kernel boot
- Filesystem availability
- Network access
- AMD display operation
- NVIDIA driver loading
- CUDA compatibility
- Applicable device interfaces

A successful kernel compilation is not proof of a successful deployment.

[[Explore Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development)

---

## 31. Physical Safety Architecture

Huey V4 is intended to integrate high-performance computer hardware with an animatronic physical structure.

A complete physical safety design must protect both equipment and the surrounding environment.

### Principal Hazard Categories

| Hazard | Example |
|---|---|
| Thermal | GPU or power-supply overheating |
| Electrical | Overcurrent, short circuit, wiring fault |
| Mechanical | Unexpected actuator movement |
| Structural | Tipping or mounting failure |
| Power | Sudden loss or unsafe restoration of power |
| Environmental | Cooling failure or liquid leakage |
| Control | Lost communication with a hardware controller |
| Software | Invalid or repeated hardware commands |

### Independent Safety

Physical protection should be implemented as close as practical to the relevant hardware.

A high-level language model is not an acceptable substitute for deterministic electrical or mechanical protection.

### Safety Architecture

```text id="si55sa"
                 HUEYOS
                   |
                   v
          Validated Action Request
                   |
                   v
          Hardware Control Layer
                   |
                   v
           Actuator Controller
                   |
                   v
               Actuator
                   ^
                   |
          Independent Safety
             Monitoring
                   |
         +---------+---------+
         |                   |
       Normal              Hazard
         |                   |
         v                   v
      Continue          Safe Response
```

The actual controls, hardware components, and protected states must be established through engineering work.

---

## 32. Emergency Stop

A complete embodied Huey system requires an emergency stop architecture appropriate to its actual hazards.

### Purpose

An emergency stop should allow a hazardous physical operation to be stopped without waiting for an LLM, scheduler, network message, or governance decision.

### Design Requirements

The final system must establish:

- Which actuators or power domains are stopped.
- Which components remain energized for diagnostics or safe shutdown.
- How the stop is physically activated.
- How accidental restart is prevented.
- How the condition is indicated.
- How the system is safely reset.
- What testing is required.

### Power Domain Separation

Computer power and actuator power may require different protective responses.

For example, stopping mechanical motion may not require immediately removing power from every storage device.

However, a severe electrical hazard may require a more comprehensive disconnection.

The correct behavior depends on the engineered power architecture.

### Important Limitation

A graphical emergency button or HIMS command is not a substitute for a properly designed physical emergency-stop circuit where one is required.

### Current Status

The repository identifies emergency cutoff and physical interlocks as requirements.

The complete installed V4 emergency-stop system has not been documented as independently verified.

---

## 33. Thermal Protection

Thermal management is especially important for the NVIDIA Tesla V100 architecture.

The intended four-card configuration could introduce significant sustained heat output.

### Monitoring

Relevant temperatures include:

- GPU temperature
- CPU temperature
- Storage temperature
- Power-supply operating temperature where measurable
- Internal enclosure temperature
- Cooling-system state

### Banana Brain Watchdog

The Banana Brain watchdog includes temperature-related logic.

Its documented defaults are:

```text id="wd6say"
Warning:   80°C
Critical:  85°C
```

These are software-monitoring thresholds, not general hardware-safe operating specifications.

### Important Integration Limitation

The current Banana Brain launcher has incomplete watchdog and mode-manager wiring.

The software safety-halt behavior therefore requires additional integration and testing.

### Hardware-Level Protection

Thermal protection should not depend solely on Banana Brain.

Appropriate firmware, driver, electrical, and hardware safeguards should remain capable of responding when the Python process is unavailable.

### Cooling Qualification

The final system should be tested under realistic sustained load with adequate cooling.

A previous V100 workstation verification recorded an 86°C temperature snapshot, reinforcing the need for controlled thermal evaluation.

### External Liquid Cooling

The project also considers future liquid-cooling infrastructure.

Any such system requires evaluation of leakage, pump failure, electrical isolation, condensation, freezing, and protective shutdown behavior.

[[Explore Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware)

---

## 34. Electrical and Power Safety

The proposed four-V100 configuration has substantial electrical requirements.

The historical hardware plan includes dual 1000W power supplies.

### Key Requirements

- Verified power budget
- Appropriate power connectors
- Correct cable ratings
- Compatible GPU auxiliary power
- Protected distribution
- Proper grounding
- Startup and shutdown coordination
- Thermal monitoring
- Overcurrent protection
- Safe fault handling

### Dual-PSU Considerations

Two power supplies do not automatically operate as one interchangeable electrical pool.

The final design must define which components each PSU powers and how the system handles startup, failure, and shutdown.

### High-Current Connections

GPU power connections must be verified using the actual card and power-supply specifications.

Connector appearance alone is not proof of a safe electrical pinout.

### Power Failure

Loss of mains power may require immediate physical protection.

Where adequate reserve power exists, the system may also attempt to preserve state and perform a controlled shutdown.

### Current Status

The complete V4 power-distribution architecture remains subject to installation and validation.

No assumed dual-PSU arrangement should be treated as safely qualified without a physical electrical review.

---

## 35. Mechanical and Actuator Safety

Huey's physical structure incorporates a rebuilt animatronic monkey head and other potential moving components.

### Main Risks

- Unexpected movement
- Motor overheating
- Mechanical binding
- Pinch points
- Uncontrolled startup
- Control-link failure
- Structural instability
- Unsafe power restoration

### Control Architecture

The intended path is:

```text id="qpw2lf"
        HueyOS Request
               |
               v
        Permission Check
               |
               v
        Command Validation
               |
               v
       Low-Level Controller
               |
               v
           Actuator
               |
               v
        Position / Fault State
```

### Low-Level Safeguards

Controllers should implement appropriate limits without requiring continuous language-model inference.

These may include:

- Command validation
- Motor travel limits
- Timeout handling
- Safe defaults
- Overcurrent protection where applicable
- Fault reporting
- Emergency-stop response

### Loss of Communication

When the control link disappears, the actuator should enter a defined safe state.

The appropriate state depends on the mechanism and must be established through testing.

### Current Status

The V4 head and its controller integration remain under development.

The complete physical safety behavior has not yet been qualified.

---

## 36. Emergency Severity Framework

The proposed V221 architecture contains three emergency severity levels.

| Severity | Intended Meaning |
|---|---|
| Yellow | Recoverable warning |
| Orange | Serious condition requiring elevated human attention |
| Red | Protective stop or hibernation |

These are research-level classifications.

They are not yet verified as a complete operational emergency-management framework.

### Yellow

A Yellow event may involve:

- Recorded warning
- Ordinary recovery attempt
- Continued monitoring
- Escalation if the condition persists

### Orange

An Orange event may involve:

- Increased operator visibility
- Restrictions on affected work
- Corrective action
- A controlled response before the issue becomes critical

### Red

A Red event may require:

- Protective stop
- Controlled hibernation where feasible
- Immediate shutdown when necessary
- Human-authorized recovery for protected cases

### Important Distinction

The severity model must not delay independent physical protection.

A dangerous thermal or electrical condition cannot wait for a constitutional authority to classify it.

---

## 37. Founding Father Emergency Authority

The proposed **Founding Father** has a limited role in the future constitutional architecture.

### Tier One

Read-only advisory support for exceptional institutional deadlocks.

Tier-one advice does not automatically authorize operational intervention.

### Tier Two

A narrowly defined protective-preservation authority for extraordinary conditions.

The working design permits tier-two protective hibernation under specified circumstances.

### Human-Gated Recovery

A tier-two protected shutdown requires explicit human authorization before restart.

### Limits

The Founding Father is not intended to:

- Govern routinely after ratification.
- Rewrite constitutional law unilaterally.
- Choose tied election winners.
- Remove officeholders at will.
- Restart protected systems without the required human approval.

### Current Status

These provisions remain part of the proposed V221 governance architecture.

They are not a completed technical authorization system.

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 38. Shutdown and Hibernation

HueyOS needs distinct procedures for ordinary shutdown, planned maintenance, protective hibernation, and immediate emergency stop.

### Ordinary Shutdown

The system should stop services cleanly and preserve required state.

### Planned Maintenance

A planned shutdown may include:

- Refusing new tasks
- Allowing selected operations to finish
- Preserving job records
- Flushing persistent storage
- Recording checkpoints
- Stopping services
- Shutting down the system

### Protective Hibernation

The proposed collective may need to preserve the state of multiple Districts and citizen identities.

This requires consistent records and recovery manifests.

### Immediate Physical Hazard

State preservation must not delay a necessary protective stop.

If an electrical or thermal hazard requires immediate shutdown, the system must prioritize physical protection.

### Important Rule

**Data preservation is important, but it must not take precedence over immediate physical safety.**

---

## 39. Recovery Architecture

Recovery is more than restarting a computer.

A complex system must restore the correct state while preserving authorization and operational history.

### Recovery Components

```text id="f15hl7"
             SYSTEM INTERRUPTION
                      |
                      v
              Safety Evaluation
                      |
                      v
             Recovery Authorized?
                      |
               +------+------+
               |             |
              No            Yes
               |             |
               v             v
          Remain Safe    Verify Hardware
                             |
                             v
                       Restore Services
                             |
                             v
                      Validate Storage
                             |
                             v
                      Reconcile Records
                             |
                             v
                      Resume Approved Work
```

### Required Recovery Evidence

A future recovery manifest may need to reference:

- Configuration version
- Software version
- Hardware status
- Checkpoint identifier
- Pending jobs
- HIMS message state
- Rock transaction state
- Private-vault references
- Governance state
- Recovery authorization

### Recovery Must Preserve History

Restarting a service must not silently change a completed vote, duplicate a privileged command, or discard essential audit evidence.

### Incomplete Transactions

The system should identify interrupted operations and apply appropriate rollback, retry, or manual review procedures.

### Current Status

The repository includes selected resilience and persistence components, but the complete multi-District constitutional recovery system remains proposed.

---

## 40. Backup and Data Integrity

Reliable storage requires protection against hardware failure, accidental deletion, corruption, and catastrophic loss.

### RAID

The hardware plan includes mirrored bulk storage.

RAID can protect against selected disk failures.

It does not replace independent backups.

### Backup Requirements

A complete backup strategy should define:

- What must be backed up
- How often backups occur
- Where copies are stored
- Whether data is encrypted
- Who can restore the data
- How integrity is checked
- How restoration is tested
- How long backup versions are retained

### Important Data Categories

- HueyOS configuration
- Source and build artifacts
- Persistent memory
- Private citizen data
- Rock records
- HIMS history
- Model manifests
- Governance records
- Recovery credentials

### Separation

Backups containing private information must remain access-controlled.

An ordinary operator interface should not receive unrestricted access to every backup simply because it can request a restore.

### Recovery Testing

A backup should not be considered reliable until a representative restoration test has succeeded.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 41. Incident Response

Security incidents require a defined response process.

### Incident Categories

Examples include:

- Credential exposure
- Unauthorized API use
- Suspicious tool execution
- Data disclosure
- Dependency compromise
- Malicious message injection
- Unauthorized file modification
- Compromised development equipment

### Recommended Response Sequence

1. Identify and record the incident.
2. Contain affected capabilities.
3. Protect people and physical equipment.
4. Preserve relevant evidence.
5. Revoke compromised credentials.
6. Determine the affected scope.
7. Remove or isolate the cause.
8. Restore trusted services.
9. Verify corrective actions.
10. Document lessons and preventive changes.

### Credential Incidents

Revocation should not be delayed merely because the visible source file has been corrected.

### Evidence Protection

Incident records must avoid publishing secret values or unnecessarily exposing private information.

### Human Responsibility

An unresolved serious security incident should remain subject to explicit human review.

The AI system should not independently declare a compromised privileged environment trustworthy again without appropriate verification.

---

## 42. Security Testing

The repository includes automated security and authorization tests.

### Relevant Test Modules

```text id="k8xsgh"
tests/test_privileged_operations.py
tests/test_api_auth_coverage.py
tests/test_api_routes.py
tests/test_power_management.py
tests/test_pyhuey_manager.py
tests/test_huey_tools_safety.py
tests/test_container_management_safety.py
tests/test_security_scan_reports.py
tests/test_security_docs_redaction.py
```

### Running Privilege Tests

```bash id="72rwqc"
python -m pytest -q tests/test_privileged_operations.py
```

### API Authentication Tests

```bash id="4437ff"
python -m pytest -q \
    tests/test_api_auth_coverage.py \
    tests/test_api_routes.py
```

### Tool Security Tests

```bash id="01aot3"
python -m pytest -q \
    tests/test_pyhuey_manager.py \
    tests/test_huey_tools_safety.py
```

### Security Workflow Validation

```bash id="4i5hyo"
python -m pytest -q \
    tests/test_security_scan_reports.py \
    tests/test_security_docs_redaction.py
```

### Important Testing Limitation

These tests do not establish the security of the complete physical deployment.

They must be supplemented by:

- Integration testing
- Authentication testing
- Permission-boundary testing
- Prompt-injection testing
- Dependency review
- Safe hardware fault simulation
- Backup restoration testing
- Deployment security review

No live penetration test or complete system-security acceptance test is claimed here.

---

## 43. Security Development Priorities

Based on the reviewed source and current risk register, important remaining work includes:

### Priority 1 — Credential Assurance

Confirm the status of historically exposed credentials, including revocation and usage review.

### Priority 2 — Verified Identity

Improve individual identity attribution for remote and multi-user operation.

### Priority 3 — Third-Party Tool Controls

Complete capability coverage for plugins, external agents, and privileged integrations.

### Priority 4 — Durable Auditing

Introduce protected security-event retention where operational requirements demand it.

### Priority 5 — HIMS Security

Implement authenticated messaging, integrity protection, key management, and replay resistance.

### Priority 6 — Pebble Isolation

Implement and verify citizen-specific storage and tool boundaries.

### Priority 7 — Banana Brain Safety Integration

Complete watchdog, mode-manager, and service composition wiring.

### Priority 8 — Physical Protection

Design, install, and validate the emergency-stop, cooling, and actuator-safe-state architecture.

### Priority 9 — Recovery

Establish tested restoration procedures for critical storage and services.

### Priority 10 — Deployment Qualification

Validate the complete system under the intended operating conditions.

These are development priorities, not a declaration that other security work is unnecessary.

---

## 44. Operational Security Checklist

The following checklist is suitable for a future deployment or release review.

### Software and Access

- [ ] All privileged services have documented owners.
- [ ] API credentials are configured appropriately.
- [ ] Remote access is explicitly restricted.
- [ ] Privileged operations require the correct permissions.
- [ ] Untrusted model outputs cannot directly execute commands.
- [ ] Third-party plugins have reviewed capabilities.
- [ ] Secrets are excluded from tracked files and logs.
- [ ] Relevant security scans have been reviewed.

### Storage and Recovery

- [ ] Important data has independent backups.
- [ ] Backup integrity is verified.
- [ ] Restoration procedures have been tested.
- [ ] Private information remains access-controlled.
- [ ] Security logs are retained appropriately.
- [ ] Storage health and capacity are monitored.

### Hardware

- [ ] Power distribution has been reviewed.
- [ ] Cooling has been tested under realistic load.
- [ ] GPU temperatures are monitored.
- [ ] Emergency controls have been validated.
- [ ] Actuators enter defined safe states.
- [ ] Unexpected restart behavior has been tested.
- [ ] Physical mounting and stability have been checked.

### AI and Collective Systems

- [ ] Tool boundaries are enforced outside prompts.
- [ ] Citizen identities are unique and verified.
- [ ] Private-memory isolation is tested.
- [ ] HIMS messages cannot bypass authorization.
- [ ] Governance records are authenticated.
- [ ] Bifurcation requires approved authorization.
- [ ] Partial District failures have defined outcomes.
- [ ] Human-gated recovery is enforced where required.

A checklist item is complete only when the corresponding control has been implemented and verified.

---

## 45. Documentation and Source References

The following repository documents support the current security and safety architecture.

| Source | Purpose |
|---|---|
| [[Current Security Risk Register](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/current-risk-register-2026-11-03.md) | Current documented risks and verification gates |
| [[Privilege and Identity Audit](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privilege-and-identity-audit-2026-11-08.md) | API and privileged-action boundaries |
| [[Privileged Operation Gate](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/os/core/privileged_operations.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/os/core/privileged_operations.py) | Current capability enforcement |
| [[Tool Permission Boundaries](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/tool_permission_boundaries.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/tool_permission_boundaries.md) | PyHuey and plugin restrictions |
| [[Decision Logging](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privileged-operation-decision-logging.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/privileged-operation-decision-logging.md) | Authorization event records |
| [[API Secret Handling](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/api-secret-handling.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/api-secret-handling.md) | Credential-management guidance |
| [[Secret Rotation Checklist](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/secret-rotation-checklist.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/secret-rotation-checklist.md) | Manual credential response |
| [[Historical Threat Model](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/threat-model-v101.1.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/threat-model-v101.1.md) | Earlier security assessment |
| [[Security Hardening Status](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/security-hardening-status.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/security-hardening-status.md) | Historical security progress |
| [[Docker Image Policy](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/docker-image-policy.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/docker-image-policy.md) | Container provenance and pinning |
| [[Artifact Scanning Policy](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/artifact-and-container-adjacent-scanning.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/security/artifact-and-container-adjacent-scanning.md) | Artifact and scanner scope |
| [[Banana Brain Watchdog](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/watchdog.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/banana_brain/watchdog.py) | GPU health monitoring |
| [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json) | Proposed collective safety and emergency design |

### Documentation Authority

Historical security reports describe the state of the repository when they were written.

The November 2026 risk register documents more recent changes than the archived V101.1 threat model.

The V221 master plan describes future architectural requirements, not completed enforcement.

Current source code, verified tests, and deployment evidence determine whether a control actually works.

---

## 46. Related Wiki Pages

| Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project overview |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | Whole-system structure |
| [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | Electrical, computing, and robotics hardware |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Runtime services |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Models and cognition |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain) | GPU resource management |
| [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts) | Citizen and District isolation |
| [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance) | Institutional authority |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | Internal messaging |
| [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | Persistent and private data |
| [[Kernel Development](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Kernel-Development)](Kernel-Development) | Kernel and driver controls |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Remaining engineering work |

Some Wiki links will become active when their corresponding pages are created.

---

## 47. Conclusion

Security and safety are essential to Huey's development.

The Monkey-Head-Project is not simply building a language-model application.

It is developing an environment in which AI software may eventually interact with persistent memory, privileged operating-system functions, distributed computing resources, and physical robotics.

These capabilities create responsibilities that cannot be delegated to language generation alone.

The current repository includes useful protections involving API credentials, operator roles, restricted tools, explicit confirmation, structured authorization logs, and automated security scanning.

However, these controls remain incomplete as a complete system-security architecture.

Additional work is required for verified identity, protected audit records, secure collective messaging, Pebble isolation, emergency controls, and hardware qualification.

The proposed Constitution adds institutional accountability, but it must operate within the enforced technical boundaries of HueyOS.

The Walnut may reason.

Pebbles may perform bounded work.

Districts may coordinate resources.

Governance may authorize collective decisions.

HIMS may transport messages.

**None of these components should be able to bypass the independent protections required for a dependable physical machine.**

The long-term objective is a Huey system that can recognize faults, preserve useful evidence, contain failures, recover appropriately, and remain subject to explicit human maintenance and emergency control.

**A capable AI system must also be a controllable, auditable, and physically safe system.**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Security and safety documentation review: November 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | [[Next: Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)