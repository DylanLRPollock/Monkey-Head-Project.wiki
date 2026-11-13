<h1><span>HIMS — Huey Internal Messaging System</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>Internal Communication, Structured Messages, Controlled Routing, Event Records, Security, and Collective Coordination</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a><span> | </span><a href="Pebbles-and-Districts"><span>Pebbles and Districts</span></a><span> | </span><a href="Constitution-and-Governance"><span>Constitution and Governance</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><strong><span>HIMS</span></strong><span>, the </span><strong><span>Huey Internal Messaging System</span></strong><span>, is the communication framework being developed for HueyOS.</span></p><p><span>Its purpose is to provide structured communication between the software components, logical agents, Districts, and operator-facing interfaces that contribute to Huey's operation.</span></p><p><span>Rather than allowing individual components unrestricted access to one another's memory or execution environments, HIMS is intended to provide defined channels through which information can be exchanged.</span></p><p><span>The long-term objective is an authenticated, permission-aware, auditable, and appropriately protected messaging infrastructure.</span></p><p><span>HIMS is particularly important to the proposed internal collective, where persistent AI citizens called </span><strong><span>Pebbles</span></strong><span> must communicate while retaining distinct identities and information boundaries.</span></p><h3><span>Primary Objectives</span></h3><p><span>HIMS is intended to provide:</span></p><ul><li><p><span>Structured communication between HueyOS components.</span></p></li><li><p><span>Identifiable message senders and recipients.</span></p></li><li><p><span>Explicit channels and routing information.</span></p></li><li><p><span>Message priorities.</span></p></li><li><p><span>Delivery and lifecycle records.</span></p></li><li><p><span>Correlation between related messages.</span></p></li><li><p><span>Controlled communication between Pebbles and Districts.</span></p></li><li><p><span>Auditable communication for institutional processes.</span></p></li><li><p><span>Separation of information transport from action authorization.</span></p></li><li><p><span>Future authenticated and encrypted messaging.</span></p></li><li><p><span>Recovery after communication or service failures.</span></p></li></ul><h3><span>Current Status</span></h3><p><span>HIMS exists in several stages of development.</span></p><p><span>The repository includes a functional local JSONL message store, an earlier shadow-mode messaging framework, and structured messaging-envelope utilities.</span></p><p><span>However, the full secure District-to-District messaging architecture remains a research and implementation objective.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>HIMS is not currently a complete authenticated, end-to-end encrypted, distributed message broker. The existing modules provide useful foundations, but they must not be treated as a finished security or governance communication system.</span></p></blockquote><div><hr></div><h2><span>2. Why Huey Needs HIMS</span></h2><p><span>HueyOS is intended to coordinate multiple independently responsible components.</span></p><p><span>These include:</span></p><ul><li><p><span>The Walnut language-model service</span></p></li><li><p><span>Banana Brain</span></p></li><li><p><span>Persistent memory systems</span></p></li><li><p><span>Operator interfaces</span></p></li><li><p><span>Hardware controllers</span></p></li><li><p><span>Specialized Pebbles</span></p></li><li><p><span>Districts</span></p></li><li><p><span>The proposed Senate</span></p></li><li><p><span>The proposed Presidency</span></p></li><li><p><span>The proposed Supreme Court</span></p></li></ul><p><span>Each component may need information from another.</span></p><p><span>However, direct unrestricted access creates unnecessary risks.</span></p><h3><span>Example</span></h3><p><span>A Pebble responsible for monitoring GPU temperatures may need to notify a maintenance Pebble that the accelerator is approaching a configured thermal limit.</span></p><p><span>The monitoring Pebble should not need to access the maintenance Pebble's private memory or obtain permission to run arbitrary maintenance commands.</span></p><p><span>Instead, it could send a structured status report.</span></p><p><span>The receiving component could then evaluate that report according to its assigned duties and permissions.</span></p><h3><span>Fundamental Principle</span></h3><p><strong><span>Communication should not require unrestricted shared memory or unrestricted shared authority.</span></strong></p><p><span>HIMS provides the proposed boundary between transporting information and authorizing an action.</span></p><div><hr></div><h2><span>3. HIMS in the HueyOS Architecture</span></h2><p><span>HIMS is intended to connect internal components through explicit communication interfaces.</span></p><h3><span>Conceptual Architecture</span></h3><pre><code><span>                    HUMAN OPERATOR
                           |
                           v
                   PyHuey / API
                           |
                           v
+---------------------------------------------------+
|                       HIMS                        |
|                                                   |
|  Message Envelopes     Recipient Identification   |
|  Channels              Lifecycle Records          |
|  Routing               Audit Information          |
|  Authentication*       Authorization Checks*      |
|  Encryption*           Replay Protection*         |
+---------------------------------------------------+
        |               |                 |
        v               v                 v
   Huey Brain       Banana Brain      Huey Body
        |               |                 |
        v               v                 v
   AI Services      GPU Scheduling    Hardware I/O
        |
        v
  +-----------+-----------+-----------+-----------+
  | District 1| District 2| District 3| District 4|
  +-----------+-----------+-----------+-----------+
        |               |
        v               v
     Pebbles          Pebbles
        |
        v
   Authorized Rock / Memory Requests</span></code></pre><p><em><span>Authentication, authorization integration, encryption, and replay protection are future requirements of the complete HIMS architecture.</span></em></p><p><span>The current local message store does not automatically deliver messages across all of these services.</span></p><p><span>The diagram represents the intended system relationships.</span></p><div><hr></div><h2><span>4. Repository Implementation Overview</span></h2><p><span>The repository contains three relevant messaging implementations.</span></p>
Package | Responsibility | Current Role
-- | -- | --
huey.messaging | Simple local messages and append-only lifecycle events | Current documented HIMS foundation
huey.hims | Structured shadow-mode messages, mailboxes, validation, and ledger | Experimental and historical implementation
huey.core.messaging | Pydantic message envelopes for component communication | Separate transport-agnostic messaging primitives

<p><span>Some Wiki links will become available as their corresponding pages are created.</span></p><div><hr></div><h2><span>40. Conclusion</span></h2><p><span>HIMS is an important architectural component of the Monkey-Head-Project's attempt to create a coordinated, locally operated artificial intelligence system.</span></p><p><span>As HueyOS grows, its software components need a reliable way to exchange information without losing their individual responsibilities and security boundaries.</span></p><p><span>The current HIMS implementation provides a simple foundation for structured messages and append-only lifecycle records.</span></p><p><span>The earlier ThunderMail and shadow-mode implementations preserve additional work involving message validation, structured mailboxes, and event tracing.</span></p><p><span>The core messaging utilities provide another source of useful envelope and serialization concepts.</span></p><p><span>These implementations now need to be reconciled into one coherent, versioned communication architecture.</span></p><p><span>The longer-term objective is to support authenticated and protected messaging between Pebbles, Districts, operator interfaces, computing services, and governance institutions.</span></p><p><span>That system must also preserve privacy, message integrity, auditability, recoverability, and strict authorization boundaries.</span></p><p><span>Most importantly, HIMS must remain a communication infrastructure rather than an unrestricted execution authority.</span></p><p><strong><span>The ability to send a message is not the same as the authority to act upon it.</span></strong></p><p><span>That distinction will remain fundamental as HueyOS develops from a collection of specialized software components toward the proposed internal collective.</span></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>HIMS source review: November 12, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="Constitution-and-Governance"><span>Constitution and Governance</span></a><span> | </span><a href="Security-and-Safety"><span>Next: Security and Safety</span></a></p># HIMS — Huey Internal Messaging System

**Monkey-Head-Project / HueyOS**

*Internal Communication, Structured Messages, Controlled Routing, Event Records, Security, and Collective Coordination*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts) | [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 1. Introduction

**HIMS**, the **Huey Internal Messaging System**, is the communication framework being developed for HueyOS.

Its purpose is to provide structured communication between the software components, logical agents, Districts, and operator-facing interfaces that contribute to Huey's operation.

Rather than allowing individual components unrestricted access to one another's memory or execution environments, HIMS is intended to provide defined channels through which information can be exchanged.

The long-term objective is an authenticated, permission-aware, auditable, and appropriately protected messaging infrastructure.

HIMS is particularly important to the proposed internal collective, where persistent AI citizens called **Pebbles** must communicate while retaining distinct identities and information boundaries.

### Primary Objectives

HIMS is intended to provide:

- Structured communication between HueyOS components.
- Identifiable message senders and recipients.
- Explicit channels and routing information.
- Message priorities.
- Delivery and lifecycle records.
- Correlation between related messages.
- Controlled communication between Pebbles and Districts.
- Auditable communication for institutional processes.
- Separation of information transport from action authorization.
- Future authenticated and encrypted messaging.
- Recovery after communication or service failures.

### Current Status

HIMS exists in several stages of development.

The repository includes a functional local JSONL message store, an earlier shadow-mode messaging framework, and structured messaging-envelope utilities.

However, the full secure District-to-District messaging architecture remains a research and implementation objective.

> [!IMPORTANT]
> HIMS is not currently a complete authenticated, end-to-end encrypted, distributed message broker. The existing modules provide useful foundations, but they must not be treated as a finished security or governance communication system.

---

## 2. Why Huey Needs HIMS

HueyOS is intended to coordinate multiple independently responsible components.

These include:

- The Walnut language-model service
- Banana Brain
- Persistent memory systems
- Operator interfaces
- Hardware controllers
- Specialized Pebbles
- Districts
- The proposed Senate
- The proposed Presidency
- The proposed Supreme Court

Each component may need information from another.

However, direct unrestricted access creates unnecessary risks.

### Example

A Pebble responsible for monitoring GPU temperatures may need to notify a maintenance Pebble that the accelerator is approaching a configured thermal limit.

The monitoring Pebble should not need to access the maintenance Pebble's private memory or obtain permission to run arbitrary maintenance commands.

Instead, it could send a structured status report.

The receiving component could then evaluate that report according to its assigned duties and permissions.

### Fundamental Principle

**Communication should not require unrestricted shared memory or unrestricted shared authority.**

HIMS provides the proposed boundary between transporting information and authorizing an action.

---

## 3. HIMS in the HueyOS Architecture

HIMS is intended to connect internal components through explicit communication interfaces.

### Conceptual Architecture

```text
                    HUMAN OPERATOR
                           |
                           v
                   PyHuey / API
                           |
                           v
+---------------------------------------------------+
|                       HIMS                        |
|                                                   |
|  Message Envelopes     Recipient Identification   |
|  Channels              Lifecycle Records          |
|  Routing               Audit Information          |
|  Authentication*       Authorization Checks*      |
|  Encryption*           Replay Protection*         |
+---------------------------------------------------+
        |               |                 |
        v               v                 v
   Huey Brain       Banana Brain      Huey Body
        |               |                 |
        v               v                 v
   AI Services      GPU Scheduling    Hardware I/O
        |
        v
  +-----------+-----------+-----------+-----------+
  | District 1| District 2| District 3| District 4|
  +-----------+-----------+-----------+-----------+
        |               |
        v               v
     Pebbles          Pebbles
        |
        v
   Authorized Rock / Memory Requests
```

*Authentication, authorization integration, encryption, and replay protection are future requirements of the complete HIMS architecture.*

The current local message store does not automatically deliver messages across all of these services.

The diagram represents the intended system relationships.

---

## 4. Repository Implementation Overview

The repository contains three relevant messaging implementations.

| Package | Responsibility | Current Role |
|---|---|---|
| `huey.messaging` | Simple local messages and append-only lifecycle events | Current documented HIMS foundation |
| `huey.hims` | Structured shadow-mode messages, mailboxes, validation, and ledger | Experimental and historical implementation |
| `huey.core.messaging` | Pydantic message envelopes for component communication | Separate transport-agnostic messaging primitives |

These components use different schemas.

They should not be treated as directly interchangeable without an explicit compatibility layer.

### Source Locations

```text
src/huey/
|
+-- messaging/
|   +-- __init__.py
|   +-- hims.py
|
+-- hims/
|   +-- __init__.py
|   +-- schema.py
|   +-- validation.py
|   +-- router.py
|   +-- storage.py
|   +-- ledger.py
|   +-- thundermail.py
|   +-- shadow.py
|
+-- core/
    +-- messaging.py
```

### Architectural Direction

Future work should reconcile these implementations around approved schemas and interfaces.

Their existing tests and historical behavior should be preserved during migration.

Creating yet another independent messaging framework without resolving the existing overlap would increase maintenance and security complexity.

---

## 5. Current HIMS Foundation

The most straightforward current implementation is:

```text
src/huey/messaging/hims.py
```

It provides:

- `HIMSMessage`
- `HIMSEvent`
- `HIMSStore`
- `MessagePriority`
- `MessageStatus`
- `default_hims_root`

These are re-exported through:

```python
from huey.messaging import HIMSStore, HIMSMessage
```

### Design

The implementation is deliberately simple.

It stores message envelopes and lifecycle events in local append-only JSON Lines files.

This makes early development easy to inspect and test.

### What It Does

The store can:

1. Create a message.
2. Assign a unique message identifier.
3. Record an initial queued event.
4. Retrieve messages.
5. List messages by sender, recipient, or channel.
6. Append delivery, read, and archive events.
7. Determine the latest recorded status.

### What It Does Not Do

The current store does not independently provide:

- Network communication
- Automatic remote delivery
- Cryptographic sender authentication
- End-to-end encryption
- Digital-signature verification
- Security isolation between Districts
- A production message queue daemon
- Automatic command execution
- A complete role-based authorization service

These features require additional implementation.

---

## 6. HIMSMessage — Message Envelope

`HIMSMessage` is the primary message structure in the current local implementation.

It is implemented as a frozen Python dataclass.

### Message Fields

| Field | Purpose |
|---|---|
| `message_id` | Unique message identifier |
| `sender` | Declared sender |
| `recipient` | Intended recipient |
| `body` | Message content |
| `channel` | Logical communication channel |
| `subject` | Optional subject |
| `created_at` | UTC creation timestamp |
| `priority` | Message priority classification |
| `correlation_id` | Reference connecting related messages |
| `parent_message_id` | Optional parent-message reference |
| `tags` | Optional classification tags |
| `metadata` | Additional JSON-compatible information |

### Identifier Format

The current implementation generates identifiers resembling:

```text
hims-<uuid-hex>
```

Each new message receives an independent identifier.

### Timestamp Format

The implementation uses UTC ISO 8601 timestamps with a `Z` suffix.

Example:

```text
2026-11-12T20:00:00Z
```

### Immutability

The message dataclass is frozen, preventing ordinary reassignment of its top-level fields.

However, this does not provide deep cryptographic immutability.

Nested metadata can still contain mutable Python objects, and stored JSONL records are not protected against direct filesystem modification.

The architecture must distinguish software-level immutability from tamper-resistant storage.

---

## 7. Example Message

A typical HIMS message could represent a status request.

### Python Example

```python
from huey.messaging import HIMSStore, MessagePriority

store = HIMSStore()

message = store.send(
    sender="huey.core",
    recipient="spark.citizen.001",
    channel="district.dispatch",
    subject="Status request",
    body="Report current readiness.",
    priority=MessagePriority.HIGH,
    tags=("status", "district"),
    metadata={"request_type": "readiness"},
)

print(message.message_id)
print(store.status_for(message.message_id))
```

This creates a local message record.

It does not automatically contact a separately running Pebble or District service.

### Structured Representation

A stored message contains fields similar to:

```json
{
  "sender": "huey.core",
  "recipient": "spark.citizen.001",
  "channel": "district.dispatch",
  "subject": "Status request",
  "body": "Report current readiness.",
  "priority": "high",
  "tags": ["status", "district"],
  "metadata": {
    "request_type": "readiness"
  }
}
```

The real stored record also contains generated identity and timestamp fields, plus optional correlation information.

The example addresses are illustrative.

They are not an established canonical addressing standard.

---

## 8. Message Priorities

The current `huey.messaging` implementation defines four priority classifications.

| Priority | Value | Intended Interpretation |
|---|---|---|
| Low | `low` | Nonurgent information |
| Normal | `normal` | Ordinary communication |
| High | `high` | Important information |
| Urgent | `urgent` | Time-sensitive communication |

### Examples

**Low**

Background documentation notifications.

**Normal**

Routine status requests or task updates.

**High**

Important resource-allocation or service-status events.

**Urgent**

Time-sensitive operational alerts.

### Priority Does Not Imply Authority

An urgent message should receive appropriate attention, but it is not automatically a privileged command.

The message's sender must still be authenticated, and any requested operation must pass its own authorization checks.

### Current Limitation

In the local HIMS store, priority is metadata.

There is no fully implemented priority-based delivery daemon that automatically schedules messages according to these classifications.

The separate `huey.core.messaging` package uses a different numerical priority enumeration.

The two priority systems require reconciliation before they can form one canonical protocol.

---

## 9. Message Lifecycle

The current local HIMS implementation defines four lifecycle states.

| Status | Value | Meaning |
|---|---|---|
| Queued | `queued` | Message created and recorded |
| Delivered | `delivered` | A delivery event was recorded |
| Read | `read` | A read event was recorded |
| Archived | `archived` | An archive event was recorded |

### Conceptual Lifecycle

```text
           MESSAGE CREATED
                  |
                  v
                QUEUED
                  |
                  v
               DELIVERED
                  |
                  v
                 READ
                  |
                  v
               ARCHIVED
```

### Current Implementation

The store uses explicit methods:

```python
store.mark_delivered(message_id, actor="hims.router")

store.mark_read(message_id, actor="spark.citizen.001")

store.archive(message_id, actor="spark.citizen.001")
```

Each call appends a new lifecycle event.

### Important Distinction

These calls record state transitions.

They do not prove that a real remote recipient received, processed, or understood a message.

The current implementation does not enforce a complete transport-level acknowledgement protocol.

It also does not implement a strict state-transition graph comparable to the separate shadow-mode validation system.

### Status Derivation

The current status is obtained from the latest relevant event.

The original message record remains unchanged.

This permits inspection of the recorded lifecycle history.

---

## 10. Append-Only Event Storage

A central feature of the local implementation is that message events are appended rather than replacing the original record.

### Default Storage

```text
.huey/hims/
|
+-- messages.jsonl
+-- events.jsonl
```

### `messages.jsonl`

Contains serialized message envelopes.

Each line represents one JSON object.

### `events.jsonl`

Contains lifecycle events associated with message identifiers.

These may include queued, delivered, read, and archived records.

### Why Append-Only?

An append-only journal makes it possible to reconstruct the sequence of recorded events.

For example:

```text
Message Created
      |
      v
Queued Event
      |
      v
Delivered Event
      |
      v
Read Event
      |
      v
Archived Event
```

This can assist debugging, historical analysis, and later recovery development.

### Limitations

Append-only application behavior does not guarantee that records cannot be edited or deleted at the filesystem level.

The current implementation also does not provide a transactional guarantee that writing a message and writing its initial queued event will succeed or fail together.

A crash between those operations could leave incomplete lifecycle evidence.

Tamper resistance, multi-process concurrency control, crash consistency, and verified recovery remain future engineering requirements.

---

## 11. Configuring Storage

The current HIMS foundation stores data relative to the process working directory unless a different root is configured.

### Default

```text
.huey/hims/
```

### Environment Variable

The storage root can be changed with:

```bash
export HUEY_HIMS_ROOT="$HOME/Huey-HIMS"
```

This changes the default location used by new `HIMSStore()` instances in that environment.

### Explicit Storage Root

A root can also be passed directly:

```python
from pathlib import Path
from huey.messaging import HIMSStore

store = HIMSStore(
    root=Path.home() / "Huey-HIMS"
)
```

### Recommended Development Practice

Different tests or experimental services should not write to the same uncontrolled journal directory.

Use isolated directories for development and temporary test storage.

### Future Production Requirements

A complete service needs a documented policy for:

- Storage ownership
- Directory permissions
- Disk capacity
- Retention periods
- Backups
- Corruption detection
- Concurrent writers
- Recovery procedures
- Protection of sensitive records

---

## 12. Inbox, Outbox, and Channels

The local store provides methods for filtering stored messages.

### Inbox

```python
messages = store.inbox("spark.citizen.001")
```

Returns messages addressed to the specified recipient, excluding archived messages by default.

To include archived messages:

```python
messages = store.inbox(
    "spark.citizen.001",
    include_archived=True,
)
```

### Outbox

```python
messages = store.outbox("huey.core")
```

Returns messages whose recorded sender matches the supplied string.

### Channel

```python
messages = store.channel("district.dispatch")
```

Returns messages associated with the selected channel.

### Message Lookup

```python
message = store.get_message(message_id)
```

Returns the matching message or `None` if it is not present.

### Events

```python
events = store.events_for(message_id)
```

Returns the recorded lifecycle events for the specified message.

### Current Security Boundary

These methods are local filtering operations.

They do not currently authenticate the caller or enforce per-recipient access restrictions.

For example, passing another recipient's name to `inbox()` is not prevented by the `HIMSStore` API itself.

A future service must enforce access control outside simple string matching.

---

## 13. Correlation and Message Relationships

HIMS includes fields intended to connect related messages.

### Correlation ID

`correlation_id` can identify messages associated with the same operation or request.

### Parent Message ID

`parent_message_id` can identify a predecessor in a message sequence.

### Example

```text
Request A
   |
   +-- Correlation: task-001
   |
   v
Response B
   |
   +-- Correlation: task-001
   +-- Parent: Request A
   |
   v
Follow-up C
       |
       +-- Correlation: task-001
       +-- Parent: Response B
```

### Why Relationships Matter

Longer workflows may include multiple steps.

A single user request could result in:

- Task creation
- Workload submission
- GPU scheduling
- Inference completion
- Result reporting
- Memory updates
- Operator notifications

Correlation information allows these events to be associated with the same broader task.

### Future Requirement

A full implementation should establish a consistent correlation strategy across HIMS, Banana Brain, the API, and the audit system.

Identifiers must be validated rather than blindly trusted.

---

## 14. Historical Shadow-Mode HIMS

The repository also includes an older HIMS framework under:

```text
src/huey/hims/
```

This framework provides structured message snapshots, workflow validation, mailbox directories, and a separate append-only event ledger.

It was developed as a shadow-mode system for early runtime workflows.

### Shadow Mode

Shadow mode allows a messaging system to record activity without taking over the established execution authority of the original workflow.

This is useful when introducing new infrastructure incrementally.

A workflow can continue operating while a parallel system records the messages and transitions that would eventually form part of the replacement architecture.

### Main Components

| Component | Purpose |
|---|---|
| `HIMSMessage` | Structured shadow-mode message |
| `TrustClass` | Message trust classification |
| `MessageStatus` | Extended lifecycle states |
| `HIMSStorage` | Filesystem-backed message snapshots |
| `HIMSLedger` | Append-only event journal |
| `ThunderMail` | Message posting and transition interface |
| `ShadowHIMS` | Shadow-mode trace generation |
| `validate_hims_message` | Message schema validation |
| `validate_hims_transition` | State-transition validation |

These are distinct from the simpler classes exposed through `huey.messaging`.

---

## 15. ThunderMail

**ThunderMail** is a historical and experimental component of the HIMS architecture.

Its current implementation is found at:

```text
src/huey/hims/thundermail.py
```

### Purpose

ThunderMail wraps the shadow-mode storage layer and provides methods for posting messages, transitioning their states, and inspecting stored records.

### Main Operations

The implementation exposes operations including:

```python
mail.post(message)

mail.transition(
    message_id,
    status=some_status,
)

mail.read_message(message_id)

mail.read_ledger()

mail.list_messages()

mail.list_mailbox("archived")
```

These examples describe the interface shape.

They are not a complete deployment tutorial.

### Historical Importance

ThunderMail represents an earlier attempt to make messaging more explicit and traceable.

It introduces richer lifecycle concepts than the simple current JSONL store.

### Architectural Limitation

ThunderMail's current code is a filesystem-first workflow abstraction.

It is not a verified secure network messaging service or an authenticated distributed message router.

Its useful concepts should be evaluated for migration into the future canonical HIMS protocol.

---

## 16. Shadow-Mode Mailboxes

The `huey.hims` implementation maintains distinct mailbox directories.

### Defined Mailboxes

| Mailbox | Purpose |
|---|---|
| `inbox` | Incoming interface packets |
| `outbox` | Outgoing or draft records |
| `pending_validation` | Messages awaiting validation |
| `approved` | Accepted messages |
| `rejected` | Rejected messages |
| `executed` | Execution-related message records |
| `archived` | Archived records |

### Example Directory Structure

```text
hims-shadow/
|
+-- inbox/
+-- outbox/
+-- pending_validation/
+-- approved/
+-- rejected/
+-- executed/
+-- archived/
+-- records/
+-- ledger.jsonl
```

The shadow-mode storage uses current message snapshots and a separate ledger of events.

### Difference from Current HIMSStore

The simpler `huey.messaging.HIMSStore` uses:

```text
messages.jsonl
events.jsonl
```

The shadow-mode implementation uses mailbox directories, individual JSON snapshot files, and `ledger.jsonl`.

These storage formats are different.

They should not be merged simply by copying one directory into another.

---

## 17. Shadow-Mode Message Validation

The earlier `huey.hims` implementation contains a more elaborate validation layer.

Its schema includes:

- Sender
- Recipient
- Role context
- Intent type
- Payload
- Authority requirement
- Trust class
- Route
- Signature or validation metadata
- Lineage metadata
- Correlation information
- Lifecycle status

### Intent Types

The tests include message intents such as:

```text
external_interface_packet
request
report
alert
archived_record
```

### Extended Statuses

The shadow-mode schema defines states including:

```text
draft
signed
accepted
queued
delivered
opened
rejected
expired
executing
executed
logged
archived
```

### Validation

The implementation includes checks for required fields, supported intent types, lineage information, and permitted transitions.

### Important Distinction

The shadow-mode `MessageStatus` enumeration is not the same as the simpler `huey.messaging.MessageStatus`.

Likewise, the two `HIMSMessage` classes are different data models.

A future migration must explicitly translate their fields and statuses.

---

## 18. Trust Classes

The shadow-mode HIMS schema introduces six trust classifications.

| Level | Classification |
|---|---|
| 0 | Ephemeral |
| 1 | Routine Internal |
| 2 | Pebble Personal |
| 3 | Branch or Office Restricted |
| 4 | Constitutional or Official Record |
| 5 | Safety or Preservation Critical |

### Purpose

These classifications are intended to distinguish messages according to their sensitivity and operational significance.

For example, ordinary status traffic should not automatically receive the same treatment as protected citizen memory or constitutional evidence.

### Important Limitation

A trust-class field is metadata.

It does not independently encrypt content, authenticate a sender, enforce permissions, or prevent unauthorized access.

The future messaging system must connect classifications to actual security controls.

### Proposed Application

A complete implementation may use these classifications to determine:

- Required authentication
- Encryption requirements
- Authorized recipients
- Routing constraints
- Retention policy
- Audit visibility
- Required approval
- Recovery priority

The exact policy mapping remains to be defined.

---

## 19. Structured Core Messaging Envelopes

The repository also contains:

```text
src/huey/core/messaging.py
```

This module defines structured messaging envelopes for inter-component communication.

It is distinct from both HIMSStore and ThunderMail.

### Purpose

The module uses Pydantic models to represent message headers and JSON-compatible payloads.

### Main Classes

- `Component`
- `Transport`
- `MessagePriority`
- `MessageHeader`
- `MessageEnvelope`

### Transport Types

The module defines transport identifiers for:

```text
zeromq
mqtt
```

These identify intended transport types.

They do not prove that a complete ZeroMQ or MQTT messaging network is currently deployed.

### Additional Envelope Features

The core envelope model includes:

- Schema version
- Message ID
- Sender and recipient
- Topic
- Priority
- Correlation ID
- Reply destination
- Creation timestamp
- Optional expiration
- Acknowledgement requirement
- Optional signature field

### Acknowledgements

The module can construct an acknowledgement envelope from an existing message when a reply destination is supplied.

This is an envelope-building capability.

It does not by itself establish a live acknowledgement-delivery service.

### Security

The presence of an optional signature field does not mean signatures are automatically generated and cryptographically verified.

That behavior requires an actual signing and verification implementation.

---

## 20. Reconciling the Messaging Implementations

The existence of several messaging systems reflects HueyOS's development history.

However, long-term maintenance requires a coherent canonical protocol.

### Current Overlap

| Function | `huey.messaging` | `huey.hims` | `huey.core.messaging` |
|---|---|---|---|
| Message representation | Simple dataclass | Rich shadow-mode dataclass | Pydantic envelope |
| Local persistence | JSONL message/event files | JSON snapshots and ledger | Not a store |
| Lifecycle tracking | Four recorded statuses | Extended validated states | Header and acknowledgement helpers |
| Channels or topics | Channel string | Route and intent metadata | Topic |
| Trust classification | Not implemented | TrustClass metadata | No equivalent trust-class policy |
| Delivery | Manual recorded events | Shadow-mode mailbox operations | Transport-agnostic serialization |
| Cryptographic enforcement | Not established | Not established | Not established |

### Recommended Reconciliation

Future work should:

1. Establish one versioned canonical message schema.
2. Identify which legacy fields must be preserved.
3. Define a consistent lifecycle model.
4. Standardize addresses and channels.
5. Define trust classifications.
6. Separate transport from authorization.
7. Create explicit legacy adapters.
8. Provide migration and compatibility tests.
9. Preserve existing historical ledgers.
10. Retire redundant interfaces only after their consumers have migrated.

### Compatibility Principle

The new protocol should not silently reinterpret an old message as having permissions or guarantees it never possessed.

Historical records must preserve their original source and schema identity.

---

## 21. Pebble-to-Pebble Communication

The proposed internal collective requires Pebbles to exchange information while maintaining separate private memory.

### Example

A documentation Pebble may request information from a hardware-monitoring Pebble.

```text
Documentation Pebble
          |
          v
      HIMS Request
          |
          v
   Recipient Validation*
          |
          v
Hardware Monitoring Pebble
          |
          v
   Authorized Status Data
          |
          v
      HIMS Response
          |
          v
Documentation Pebble
```

*Recipient authentication and authorization are future protocol requirements.*

### Security Objective

The sender should not receive unrestricted access to the recipient's memory.

The recipient should only return information permitted under the applicable access policy.

### Shared Inference

The Pebbles may use the same Walnut model weights.

HIMS communication still needs to preserve logical identity boundaries.

Shared model execution must not become a shortcut around private storage controls.

### Future Message Context

A Pebble message may eventually require:

- Authenticated citizen identity
- District association
- Approved role
- Job identifier
- Channel authorization
- Relevant trust class
- Message integrity evidence
- Correlation to prior work

These remain architectural requirements.

---

## 22. District-to-District Communication

The V221 collective proposes four founding Districts.

Each District is intended to operate as a bounded computational and institutional domain.

### Communication Types

District communication may include:

- Workload handoffs
- Shared status updates
- Resource requests
- Research findings
- Institutional petitions
- Governance referrals
- Recovery coordination
- Authorized shared-data references

### Proposed Routing

```text
             DISTRICT 1
                 |
                 v
        Authenticated HIMS
                 |
                 v
        District Routing Policy
                 |
          +------+------+
          |             |
          v             v
      DISTRICT 2     DISTRICT 3
                        |
                        v
                    DISTRICT 4
```

This is a logical routing concept.

The actual routing topology, transport, and delivery implementation remain unselected.

### District Isolation

Messages crossing District boundaries should pass through applicable permissions and security checks.

The existence of a communication link must not grant one District the ability to read another District's private citizen vaults.

### Partial District Failure

The future protocol must also address what happens when a District is unavailable.

Questions include:

- Are messages queued?
- How long may they remain pending?
- How are retries performed?
- How is duplication prevented?
- Which messages may expire?
- When must the sender be informed?
- How is recovered state reconciled?

These behaviors are not implemented by the current local HIMSStore.

---

## 23. HIMS and the Walnut

The **Walnut** represents the language-model inference layer of HueyOS.

HIMS is intended to carry information to and from services that use the Walnut.

### Example

```text
Pebble Job
    |
    v
Authorized Inference Request
    |
    v
HIMS / Orchestration Boundary
    |
    v
Inference Service
    |
    v
Walnut
    |
    v
Generated Response
    |
    v
Result Handling
    |
    v
Pebble Job Record
```

### Separation of Authority

The Walnut may generate a recommendation or response.

The receiving application must still determine whether the response is valid and authorized.

### Prompt Isolation

HIMS should transport only the context permitted for a particular recipient and task.

A model must not automatically receive the private memories of every citizen merely because it is servicing a collective workload.

### Security Requirement

Retrieved documents, external messages, and model-generated content must be distinguished from authoritative system instructions.

A HIMS payload must not be allowed to redefine tool permissions through prompt injection.

---

## 24. HIMS and Banana Brain

Banana Brain coordinates GPU workloads.

HIMS may eventually provide a controlled communication channel for submitting work and reporting scheduler status.

### Potential Workload Flow

```text
Authorized Pebble
        |
        v
    HIMS Message
        |
        v
    Task Validation
        |
        v
  Banana Brain API
        |
        v
   Priority Queue
        |
        v
   GPU Execution
        |
        v
   Job Completion
        |
        v
    HIMS Result
        |
        v
Authorized Recipient
```

### Existing Software

Banana Brain currently has its own job store and API.

These should remain separate from the HIMS message journal unless an explicit integration contract is implemented.

### Future Integration

A bridge may translate an authenticated message into a scheduler job after validating:

- Sender identity
- Allowed adapter
- Payload structure
- Resource permissions
- Priority entitlement
- Idempotency information
- Job ownership

### Important Boundary

The fact that a Pebble can send a high-priority HIMS message must not automatically grant it the ability to create a high-priority GPU job.

Message priority and computational scheduling priority are separate policies.

[[Explore Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain)

---

## 25. HIMS and the Rock

The **Rock** is the proposed durable shared-record service for the internal collective.

HIMS is intended to provide controlled communication with services responsible for shared records.

### Different Responsibilities

| Component | Responsibility |
|---|---|
| HIMS | Message transport and lifecycle |
| Rock | Durable shared records and authorized updates |
| Private vault | Citizen-specific protected memory |
| Walnut | Language-model inference |
| Governance | Institutional authorization |
| Banana Brain | Compute scheduling |

### Example Record Request

A citizen may send a request to retrieve an authorized shared record.

The Rock service should verify the requester's identity and permissions before returning the record.

### Shared Read and Write Boundaries

The proposed architecture distinguishes permitted shared reads from mediated writes.

Simply delivering a HIMS message to the Rock service must not authorize altering the shared record.

### Current Status

The complete Rock service remains proposed.

The existing Honeycomb storage system may provide useful implementation foundations, but it is not automatically an authorized constitutional record service.

[[Explore Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture)

---

## 26. HIMS and Constitutional Governance

HIMS is intended to support communication between Huey's proposed constitutional institutions.

These include:

- Senate
- Presidency
- Supreme Court
- Founding Father exceptional-support functions

### Potential Governance Messages

| Message Type | Example Purpose |
|---|---|
| Legislative proposal | Submit a proposed ordinary law |
| District petition | Request collective consideration |
| Election notice | Notify eligible participants |
| Judicial referral | Submit a constitutional question |
| Presidential directive | Communicate an approved directive |
| Court ruling | Distribute an authenticated decision |
| Amendment proposal | Begin an approved amendment procedure |
| Emergency notification | Report an exceptional condition |

### Authenticity Requirements

Institutional messages need stronger guarantees than ordinary status messages.

A future governance message must provide reliable evidence of:

- Sender identity
- Institutional office
- Current eligibility
- Valid authorization
- Message integrity
- Relevant decision record
- Applicable constitutional procedure

### Institutional Titles Are Not Credentials

A message containing:

```text
sender = "president"
```

must not automatically be treated as a lawful presidential directive.

Authority must be authenticated through the citizen and institutional registries.

### Elections and Ballots

Voting requires special handling.

Ballots must not be treated as ordinary unverified chat messages.

The future system needs explicit procedures for:

- Eligibility
- Ballot privacy
- Duplicate-vote prevention
- Frozen voter rolls
- Counting
- Verification
- Audit evidence
- Recovery

HIMS can support communication but does not replace the election service or Constitution.

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 27. Authentication and Identity

The long-term HIMS design requires a means of verifying senders and recipients.

### Proposed Identity Layers

Different identities may exist for:

- System services
- Human operators
- Pebbles
- Districts
- Governance offices
- Hardware controllers
- External support interfaces

These identities should not automatically share equivalent permissions.

### Authentication Requirements

A future implementation must establish:

1. Identity creation.
2. Credential issuance.
3. Credential storage.
4. Authentication.
5. Key rotation.
6. Credential revocation.
7. Identity recovery.
8. Audit attribution.

### Citizen Identity

The proposed V221 model requires persistent citizen identities.

A citizen's identity must remain distinguishable from its model weights, prompt configuration, and current runtime process.

### Office Identity

Institutional authority is associated with a citizen's lawful officeholding status.

The system must verify both the citizen and the applicable office authority.

### Current Limitation

The local HIMSStore records sender and recipient strings.

It does not cryptographically verify that the caller is entitled to use those identifiers.

---

## 28. Encryption and Confidentiality

The proposed collective requires protected communication.

This is especially important for private citizen data and institutional records.

### Security Objective

The V221 design calls for authenticated and encrypted channels with appropriate isolation.

Potential requirements include:

- Confidential message bodies
- Sender verification
- Recipient verification
- Message integrity
- Restricted routing
- Key rotation
- Key revocation
- Secure recovery

### End-to-End Encryption

A future end-to-end encryption design would need to specify which components can decrypt content.

For example, the router might be permitted to inspect routing information without being permitted to read private message bodies.

### Metadata Privacy

Encryption of message bodies does not automatically conceal:

- Sender identity
- Recipient identity
- Timestamps
- Channel information
- Message size
- Routing relationships

The threat model must determine which metadata requires protection.

### Current Status

Neither the simple local JSONL store nor the shadow-mode file storage provides a completed end-to-end encryption system.

The existing message records should be treated as plaintext unless protected by independently configured storage controls.

---

## 29. Authorization and Execution Safety

HIMS must not be confused with an execution engine.

### Core Rule

**A message is information until an authorized receiving service validates and acts upon it.**

### Intended Action Flow

```text
Incoming Message
        |
        v
Schema Validation
        |
        v
Sender Authentication
        |
        v
Recipient Authorization
        |
        v
Check Requested Capability
        |
        v
Check Current Policy
        |
        v
Safety and Resource Validation
        |
        v
Approved Execution
        |
        v
Audit Record
```

This is the target security workflow.

The complete chain is not implemented by the current HIMSStore.

### Protected Operations

Special attention is required for:

- Shell command execution
- Filesystem modification
- GPU resource control
- Hardware actuation
- Power management
- Private-memory access
- Governance changes
- Credential management
- System recovery

### Fail-Closed Behavior

When authorization cannot be established, the receiving service should refuse or defer the operation.

It should not improvise permission based on the apparent urgency or persuasive wording of the message.

---

## 30. Replay Protection and Duplicate Delivery

Reliable messaging systems must account for repeated messages.

Messages may be duplicated because of:

- Sender retries
- Network reconnection
- Process crashes
- Recovery from persistent queues
- Delayed acknowledgements
- Malicious replay attempts

### Message Identity

The current implementation already assigns unique message identifiers.

This is useful but not sufficient by itself for complete replay protection.

### Future Requirements

A secure protocol should define:

- Deduplication scope
- Message-expiration policy
- Replay windows
- Idempotency keys
- Delivery acknowledgements
- Retry limits
- Conflict handling
- Durable processing receipts

### Exactly-Once Execution

Transport-level delivery and application-level execution are separate.

A message may be delivered more than once while its requested action must execute only once.

Exactly-once effects require application-specific transaction and idempotency design.

HIMS should not promise exactly-once execution without the necessary mechanisms.

---

## 31. Retention and Audit Policy

The messaging architecture needs a deliberate record-retention policy.

### Why Retention Matters

Message records can be useful for:

- Debugging
- Operational history
- Governance evidence
- Recovery
- Security investigation
- Performance analysis

However, indefinite retention of plaintext messages may create privacy and storage problems.

### Possible Retention Categories

| Category | Potential Treatment |
|---|---|
| Routine status | Shorter retention |
| Temporary operational requests | Retain as necessary for recovery |
| Sensitive citizen messages | Restricted access and defined retention |
| Governance proposals | Preserve required institutional evidence |
| Constitutional decisions | Durable official records |
| Critical safety events | Protected forensic records |

These are policy directions, not implemented retention classes.

### Current Local Store

The simple HIMSStore does not implement a comprehensive retention or compaction service.

Archived messages remain stored unless separately managed.

### Required Protection

Audit records should preserve useful evidence without leaking private vault contents, credentials, or other secrets.

The future system must define the relationship between message retention and the Rock's official record obligations.

---

## 32. Reliability and Recovery

The complete HIMS service must eventually survive process restarts, partial failures, and interrupted communication.

### Failure Scenarios

- Process termination during a write
- Storage exhaustion
- Invalid JSONL record
- Simultaneous writers
- Corrupted message file
- Recipient unavailable
- District temporarily offline
- Invalid credential
- Key rotation failure
- Incomplete delivery acknowledgement
- Partial system shutdown

### Current Behavior

The simple store uses synchronous filesystem operations.

It can recover stored records by reading the JSONL files.

However, it does not implement a complete transaction journal, recovery coordinator, or concurrent-writer protocol.

An invalid JSON record may cause a read operation to raise a parsing error.

### Future Requirements

A production design should include:

1. Crash-consistent storage.
2. Safe concurrent access.
3. Message validation.
4. Recovery checkpoints.
5. Corruption reporting.
6. Queue replay rules.
7. Duplicate detection.
8. Recipient availability tracking.
9. Bounded retry policies.
10. Verified restoration testing.

### District Recovery

The future four-District system will also need rules for communications that were interrupted during a partial District failure.

These procedures must remain consistent with the proposed Constitution.

The system must not silently accept forged or stale governance messages after recovery.

---

## 33. Physical Safety and HIMS

HIMS may carry safety-related notifications.

However, the physical safety architecture must remain independent of the messaging system's availability.

### Safety Boundary

A critical hardware event may require immediate action.

Examples include:

- Cooling failure
- Dangerous temperatures
- Electrical faults
- Actuator malfunction
- Emergency stop activation

The response should not depend on whether a HIMS message is delivered.

### Preferred Division

```text
Physical Hazard
      |
      v
Independent Safety Controller
      |
      v
Protective Action
      |
      +----------------------+
                             |
                             v
                      HIMS Notification
                             |
                             v
                      Audit / Operator Alert
```

The notification is useful evidence.

It is not the sole mechanism for stopping the hazard.

### Emergency Severity

The V221 research proposes Yellow, Orange, and Red emergency classifications.

HIMS may eventually carry these classifications and associated records.

The current messaging implementation does not independently enforce the emergency governance system.

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 34. Example: Testing the Local HIMS Store

The current local implementation can be tested without a GPU, Ollama server, or robotic hardware.

### Requirements

- Supported Python environment
- HueyOS package importable
- Writable temporary storage

### Example

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from huey.messaging import (
    HIMSStore,
    MessagePriority,
)

with TemporaryDirectory() as directory:
    store = HIMSStore(Path(directory) / "hims")

    message = store.send(
        sender="huey.core",
        recipient="spark.citizen.001",
        subject="Readiness check",
        body="Report your current status.",
        channel="district.dispatch",
        priority=MessagePriority.HIGH,
    )

    print("Message:", message.message_id)
    print("Initial:", store.status_for(message.message_id))

    store.mark_delivered(
        message.message_id,
        actor="hims.router",
    )

    store.mark_read(
        message.message_id,
        actor="spark.citizen.001",
    )

    print("Current:", store.status_for(message.message_id))
    print("Inbox:", len(store.inbox("spark.citizen.001")))
    print("Events:", len(store.events_for(message.message_id)))
```

### Expected Behavior

The example creates a message with a queued event.

It then records delivery and read events.

The latest status should be `read`.

The temporary directory is removed after the example finishes.

### What the Test Demonstrates

The example verifies local message creation, storage, filtering, and lifecycle recording.

It does not demonstrate:

- Real network delivery
- Recipient authentication
- Encryption
- Cross-District routing
- Automatic execution
- Governance authority

---

## 35. Automated Tests

The repository contains several messaging-related test modules.

### Current Local HIMS

```text
tests/test_hims.py
```

This tests:

- Message creation
- Queued events
- Inbox and outbox operations
- Channel filtering
- Delivery and read events
- Archiving
- Serialization
- Unknown-message handling

### Shadow HIMS

```text
tests/test_hims_shadow.py
```

This tests shadow-mode workflows, message snapshots, event ledgers, and lineage views.

### Shadow Validation

```text
tests/test_hims_validation_coverage.py
```

This tests message-validation and state-transition rules.

### Core Messaging

```text
tests/test_core_messaging.py
```

This tests structured component-message envelopes, serialization, acknowledgement construction, and validation.

### Test Commands

From the repository root:

```bash
python -m pytest -q tests/test_hims.py
```

```bash
python -m pytest -q tests/test_hims_shadow.py
```

```bash
python -m pytest -q tests/test_hims_validation_coverage.py
```

```bash
python -m pytest -q tests/test_core_messaging.py
```

### Combined Test Run

```bash
python -m pytest -q \
    tests/test_hims.py \
    tests/test_hims_shadow.py \
    tests/test_hims_validation_coverage.py \
    tests/test_core_messaging.py
```

### Test Interpretation

These tests cover distinct implementations.

Passing all four does not prove that the implementations share a single canonical protocol.

The migration and integration boundaries require their own tests.

No current pass count or coverage percentage is claimed without a new test execution report.

---

## 36. Implementation Roadmap

The next stages of HIMS development should prioritize coherence, security, and measurable behavior.

### Phase 1 — Canonical Protocol Decision

Select and document one canonical message schema.

Preserve existing behavior through compatibility adapters.

### Phase 2 — Schema Versioning

Add explicit schema versions and supported migration procedures.

Define which records are historical and which are active.

### Phase 3 — Validation

Standardize message fields, lifecycle transitions, correlation rules, and intent classification.

### Phase 4 — Identity and Authentication

Create reliable component and citizen identity verification.

### Phase 5 — Authorization

Enforce recipient, channel, and requested-operation permissions.

### Phase 6 — Durable Storage

Provide crash consistency, safe concurrency, and recoverable persistence.

### Phase 7 — Delivery Service

Implement a controlled local dispatcher or broker.

Define queueing, acknowledgement, retry, and error behavior.

### Phase 8 — Cryptographic Protection

Implement appropriate encryption, integrity protection, credentials, and key lifecycle management.

### Phase 9 — Pebble Integration

Connect authenticated logical identities to the message system without breaking private-memory isolation.

### Phase 10 — District Routing

Implement controlled inter-District communication.

Test partial outages and recovery.

### Phase 11 — Rock Integration

Provide authorized communication with the shared-record service.

Keep record mutation separate from transport.

### Phase 12 — Governance Integration

Introduce authenticated institutional messages, election-related communication, and judicial referrals.

### Phase 13 — Monitoring

Add operator-facing views, tracing, metrics, and useful alerting.

### Phase 14 — Security Qualification

Test replay attacks, forged messages, unauthorized access, prompt injection, data leakage, and partial failures.

### Phase 15 — Operational Acceptance

Validate reliability under realistic workloads and document supported guarantees.

These phases are an engineering sequence, not a statement of current completion.

---

## 37. Key Open Questions

The V221 architecture leaves important HIMS decisions unresolved.

| Area | Open Question |
|---|---|
| Canonical schema | Which existing implementation becomes the primary protocol? |
| Addressing | How are Pebbles, Districts, institutions, and services identified? |
| Authentication | Which credential mechanism verifies each sender? |
| Encryption | What content and metadata require confidentiality? |
| Key management | How are keys created, rotated, revoked, and recovered? |
| Authorization | Who may send which message to which recipient? |
| Delivery | What are the queue, retry, acknowledgement, and expiry rules? |
| Integrity | How are messages protected against modification? |
| Replay | How are duplicates and malicious replays prevented? |
| Persistence | What transactional storage system is appropriate? |
| Concurrency | How are multiple writers and readers coordinated? |
| District failures | What happens to messages when a District disappears? |
| Governance | How are institutional credentials and voting messages protected? |
| Rock access | How are authorized shared-record writes mediated? |
| Audit visibility | Which records may be inspected without violating privacy? |
| Migration | How are legacy ThunderMail and core envelopes translated? |
| Performance | What latency and throughput are required for real operation? |

These decisions must be made before HIMS can be treated as a complete secure collective communication system.

---

## 38. Source Documentation

The following repository files provide the current technical basis for HIMS.

| Source | Description |
|---|---|
| [[HIMS Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/docs/architecture/hims.md) | Current local messaging design |
| [[HIMSStore](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/messaging/hims.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/messaging/hims.py) | Append-only JSONL implementation |
| [[HIMS Package Exports](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/messaging/__init__.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/messaging/__init__.py) | Current public Python interfaces |
| [[Shadow HIMS Schema](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/schema.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/schema.py) | Historical richer message structure |
| [[Shadow Validation](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/validation.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/validation.py) | Message and lifecycle validation |
| [[ThunderMail](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/thundermail.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/thundermail.py) | Shadow mailbox operations |
| [[Shadow Storage](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/storage.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/storage.py) | JSON snapshots and event ledger |
| [[Shadow Trace](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/shadow.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/hims/shadow.py) | Historical workflow trace generation |
| [[Core Messaging](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/core/messaging.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/core/messaging.py) | Transport-agnostic message envelopes |
| [[HIMS Tests](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/tests/test_hims.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/tests/test_hims.py) | Current foundation tests |
| [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json) | Proposed future security and District requirements |

### Architectural Authority

The current HIMS documentation establishes a local append-only foundation.

V221 describes additional security and collective requirements that remain proposed.

The detailed implementation must be evaluated against both the source code and explicitly accepted architecture decisions.

Historical messaging systems should remain available as references until their useful behavior has been deliberately migrated or retired.

---

## 39. Related Wiki Pages

| Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project overview |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | HueyOS architectural relationships |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Runtime and integrations |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Walnut and model execution |
| [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts) | Logical citizens and District organization |
| [[Banana Brain](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Banana-Brain)](Banana-Brain) | GPU scheduling |
| [[Memory Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Memory-Architecture)](Memory-Architecture) | Honeycomb, private vaults, and Rock |
| [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance) | Institutional procedures |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Permissions and protective controls |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Engineering milestones |
| [[Glossary](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Glossary)](Glossary) | Project terminology |

Some Wiki links will become available as their corresponding pages are created.

---

## 40. Conclusion

HIMS is an important architectural component of the Monkey-Head-Project's attempt to create a coordinated, locally operated artificial intelligence system.

As HueyOS grows, its software components need a reliable way to exchange information without losing their individual responsibilities and security boundaries.

The current HIMS implementation provides a simple foundation for structured messages and append-only lifecycle records.

The earlier ThunderMail and shadow-mode implementations preserve additional work involving message validation, structured mailboxes, and event tracing.

The core messaging utilities provide another source of useful envelope and serialization concepts.

These implementations now need to be reconciled into one coherent, versioned communication architecture.

The longer-term objective is to support authenticated and protected messaging between Pebbles, Districts, operator interfaces, computing services, and governance institutions.

That system must also preserve privacy, message integrity, auditability, recoverability, and strict authorization boundaries.

Most importantly, HIMS must remain a communication infrastructure rather than an unrestricted execution authority.

**The ability to send a message is not the same as the authority to act upon it.**

That distinction will remain fundamental as HueyOS develops from a collection of specialized software components toward the proposed internal collective.

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*HIMS source review: November 12, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance) | [[Next: Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)