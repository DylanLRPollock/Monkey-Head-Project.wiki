<h1><span>Memory Architecture</span></h1><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><em><span>Persistent Memory, Honeycomb Storage, Retrieval-Augmented Generation, the Rock, Private Citizen Vaults, Data Integrity, and Collective Continuity</span></em></p><blockquote><p><strong><span>"Breathing new life into old tech."</span></strong></p></blockquote><p><a href="Home"><span>Home</span></a><span> | </span><a href="System-Architecture"><span>System Architecture</span></a><span> | </span><a href="Software-Stack"><span>Software Stack</span></a><span> | </span><a href="Artificial-Intelligence"><span>Artificial Intelligence</span></a><span> | </span><a href="Pebbles-and-Districts"><span>Pebbles and Districts</span></a></p><div><hr></div><h2><span>1. Introduction</span></h2><p><span>Memory is a fundamental component of the </span><strong><span>Monkey-Head-Project</span></strong><span> and its long-term objective of developing Huey as a persistent, physically embodied artificial intelligence system.</span></p><p><span>A conventional language model processes information within a finite context window.</span></p><p><span>When the inference session ends, the model does not automatically retain everything discussed during that session.</span></p><p><span>HueyOS therefore requires mechanisms for preserving information outside the language model.</span></p><p><span>These mechanisms must eventually support more than conversation history.</span></p><p><span>The proposed architecture requires memory for:</span></p><ul><li><p><span>Operational state</span></p></li><li><p><span>Long-term knowledge</span></p></li><li><p><span>Research documents</span></p></li><li><p><span>Human interactions</span></p></li><li><p><span>Hardware observations</span></p></li><li><p><span>Historical events</span></p></li><li><p><span>Task execution</span></p></li><li><p><span>Personal citizen records</span></p></li><li><p><span>Shared collective information</span></p></li><li><p><span>Governance decisions</span></p></li><li><p><span>Identity and lineage</span></p></li><li><p><span>System recovery</span></p></li></ul><p><span>The objective is to provide a persistent information environment that can survive individual model replacements, software updates, process restarts, and selected hardware failures.</span></p><h3><span>Fundamental Principle</span></h3><p><strong><span>Huey's persistent memory belongs to the wider system architecture, not exclusively to the currently loaded language model.</span></strong></p><p><span>The Walnut may use authorized information when responding to a request, but it should not become the sole owner or custodian of that information.</span></p><h3><span>Current Development Status</span></h3><p><span>The repository contains several working memory and storage components.</span></p><p><span>These include Honeycomb's structured JSON storage, file ingestion and indexing, memory metadata utilities, and backup helpers.</span></p><p><span>The development environment has also demonstrated local embedding-based retrieval experiments.</span></p><p><span>However, the complete Rock shared-record system, encrypted private Pebble vaults, constitutional memory boundaries, and multi-District recovery mechanisms remain proposed.</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>The existing storage modules are functional foundations. They are not yet a complete cryptographically isolated collective memory system.</span></p></blockquote><div><hr></div><h2><span>2. What Memory Means in HueyOS</span></h2><p><span>The term </span><strong><span>memory</span></strong><span> describes several different kinds of information.</span></p><p><span>They should not be treated as interchangeable.</span></p><h3><span>Memory Categories</span></h3>
Category | Purpose
-- | --
Working context | Information currently supplied to a model
Conversation history | Records of interactions
Operational memory | Current jobs, service states, and configuration
Knowledge memory | Documents, research, and technical information
Episodic memory | Records associated with events or experiences
Semantic memory | Organized concepts and relationships
Retrieval index | Search structures used to find relevant information
Private citizen memory | Proposed Pebble-specific protected records
Collective memory | Proposed shared information in the Rock
Institutional memory | Laws, votes, rulings, and official records
Recovery memory | Checkpoints, manifests, and restoration information

<p><span>Some Wiki links will become active when their corresponding pages are created.</span></p><div><hr></div><h2><span>51. Conclusion</span></h2><p><span>Memory is essential to Huey's long-term development.</span></p><p><span>Without persistent information, a language-model system can provide useful responses but may struggle to maintain continuity across sessions, updates, failures, and changes to its underlying models.</span></p><p><span>The Monkey-Head-Project approaches memory as a separate architectural responsibility.</span></p><p><span>Honeycomb provides structured persistent records.</span></p><p><span>The indexing and ingestion systems organize project information.</span></p><p><span>RAG and embeddings provide a path toward retrieving relevant knowledge.</span></p><p><span>Conversation helpers preserve interaction history.</span></p><p><span>Backup utilities provide initial data-copy capabilities.</span></p><p><span>The proposed Rock extends the architecture toward durable shared collective information.</span></p><p><span>Private Pebble vaults introduce the requirement for persistent identity-specific memory.</span></p><p><span>Bifurcation adds the challenge of preserving ancestry while creating distinct future identities.</span></p><p><span>Governance requires official records that remain attributable and recoverable.</span></p><p><span>The complete system must distinguish what information exists, where it came from, who may access it, how it may change, and how it can be restored.</span></p><p><span>This requires stronger storage consistency, authorization, cryptographic protection, provenance, and recovery mechanisms than the current foundational implementations provide.</span></p><p><strong><span>The objective is not simply to give Huey an increasingly large collection of files.</span></strong></p><p><strong><span>It is to create a dependable memory architecture that can preserve knowledge, support specialized identities, distinguish historical evidence from accepted truth, and remain useful as Huey's software and hardware continue to evolve.</span></strong></p><div><hr></div><p><strong><span>Monkey-Head-Project / HueyOS</span></strong></p><p><strong><span>Created and maintained by Dylan L. R. Pollock</span></strong><br><span>Elliot Lake, Ontario, Canada</span></p><p><strong><span>Official Website:</span></strong><span> </span><a href="https://www.dlrp.ca"><span>https://www.dlrp.ca</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/DylanLRPollock/Monkey-Head-Project"><span>https://github.com/DylanLRPollock/Monkey-Head-Project</span></a></p><p><em><span>"Breathing new life into old tech."</span></em></p><p><em><span>Memory architecture source review: November 13, 2026</span></em></p><p><a href="Home"><span>Return to Home</span></a><span> | </span><a href="HIMS"><span>HIMS</span></a><span> | </span><a href="Distributed-Computing"><span>Next: Distributed Computing</span></a></p># Memory Architecture

**Monkey-Head-Project / HueyOS**

*Persistent Memory, Honeycomb Storage, Retrieval-Augmented Generation, the Rock, Private Citizen Vaults, Data Integrity, and Collective Continuity*

> **"Breathing new life into old tech."**

[[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

---

## 1. Introduction

Memory is a fundamental component of the **Monkey-Head-Project** and its long-term objective of developing Huey as a persistent, physically embodied artificial intelligence system.

A conventional language model processes information within a finite context window.

When the inference session ends, the model does not automatically retain everything discussed during that session.

HueyOS therefore requires mechanisms for preserving information outside the language model.

These mechanisms must eventually support more than conversation history.

The proposed architecture requires memory for:

- Operational state
- Long-term knowledge
- Research documents
- Human interactions
- Hardware observations
- Historical events
- Task execution
- Personal citizen records
- Shared collective information
- Governance decisions
- Identity and lineage
- System recovery

The objective is to provide a persistent information environment that can survive individual model replacements, software updates, process restarts, and selected hardware failures.

### Fundamental Principle

**Huey's persistent memory belongs to the wider system architecture, not exclusively to the currently loaded language model.**

The Walnut may use authorized information when responding to a request, but it should not become the sole owner or custodian of that information.

### Current Development Status

The repository contains several working memory and storage components.

These include Honeycomb's structured JSON storage, file ingestion and indexing, memory metadata utilities, and backup helpers.

The development environment has also demonstrated local embedding-based retrieval experiments.

However, the complete Rock shared-record system, encrypted private Pebble vaults, constitutional memory boundaries, and multi-District recovery mechanisms remain proposed.

> [!IMPORTANT]
> The existing storage modules are functional foundations. They are not yet a complete cryptographically isolated collective memory system.

---

## 2. What Memory Means in HueyOS

The term **memory** describes several different kinds of information.

They should not be treated as interchangeable.

### Memory Categories

| Category | Purpose |
|---|---|
| Working context | Information currently supplied to a model |
| Conversation history | Records of interactions |
| Operational memory | Current jobs, service states, and configuration |
| Knowledge memory | Documents, research, and technical information |
| Episodic memory | Records associated with events or experiences |
| Semantic memory | Organized concepts and relationships |
| Retrieval index | Search structures used to find relevant information |
| Private citizen memory | Proposed Pebble-specific protected records |
| Collective memory | Proposed shared information in the Rock |
| Institutional memory | Laws, votes, rulings, and official records |
| Recovery memory | Checkpoints, manifests, and restoration information |

Some of these categories are implemented in basic form.

Others are architectural classifications requiring further development.

### Working Context Versus Persistent Memory

A model's working context is temporary.

Persistent memory exists outside that context and can be loaded again when appropriate.

```text
Persistent Records
       |
       v
Authorized Retrieval
       |
       v
Selected Context
       |
       v
Walnut / Language Model
       |
       v
Generated Response
       |
       v
Approved Storage Operations
       |
       v
Persistent Records
```

The model should not independently decide that every generated statement becomes permanent truth.

Memory updates require appropriate validation, provenance, and authorization.

---

## 3. Overall Memory Architecture

The target architecture separates storage, retrieval, identity, and authorization responsibilities.

```text
                       HUEY
                         |
                  HUEYOS RUNTIME
                         |
         +---------------+---------------+
         |               |               |
         v               v               v
    HONEYCOMB       RETRIEVAL         THE ROCK*
    Storage         SERVICES       Shared Records
         |               |               |
         v               v               v
    Structured        Indexes         Collective
    Records           Embeddings      Knowledge
         |               |               |
         +---------------+---------------+
                         |
                 ACCESS CONTROL
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       WALNUT          PEBBLES*       SERVICES
       Context         Citizens       Operations
                         |
                         v
                   PRIVATE VAULTS*
```

*The Rock and private Pebble vaults are proposed architecture components, not completed production services.*

### Separation of Responsibilities

| Component | Responsibility |
|---|---|
| Honeycomb | Existing structured persistent storage |
| File ingestion | Accept and describe supported source files |
| JSON memory index | Searchable file-derived records |
| RAG pipeline | Retrieve relevant information for inference |
| Embedding model | Generate vector representations |
| Walnut | Interpret retrieved information |
| HIMS | Communicate requests and responses |
| Rock | Proposed shared collective records |
| Private vaults | Proposed citizen-specific protected storage |
| Governance | Proposed rules for institutional decisions |
| Backup system | Preserve recoverable copies |

The long-term goal is to integrate these responsibilities without collapsing their security boundaries.

---

## 4. Repository Memory Components

The repository currently contains several storage-related packages.

### Primary Locations

```text
src/huey/
|
+-- os/
|   +-- honeycomb/
|       +-- __init__.py
|       +-- storage.py
|       +-- index.py
|       +-- monitor.py
|       +-- retention.py
|       +-- backup.py
|
+-- honeycomb/
|   +-- compatibility modules
|
+-- honeycomb_storage.py
+-- honeycomb_index.py
+-- honeycomb_monitor.py
|
+-- memory/
|   +-- __init__.py
|   +-- ingestion.py
|   +-- indexing.py
|   +-- metadata.py
|   +-- preload_data.py
|   +-- historical assets
|
+-- storage/
    +-- honeycomb.py
    +-- index.py
    +-- cache.py
    +-- compression.py
    +-- hex_cluster.py
    +-- fault_tolerance.py
```

### Important Distinction

There are multiple related storage implementations.

They do not all share the same persistence mechanism.

| Implementation | Actual Storage Mechanism |
|---|---|
| `HoneycombStorage` | JSON files on disk |
| `HoneycombIndex` | Mapping and querying Honeycomb records |
| `HoneycombStore` | In-memory compressed records |
| `huey.memory.indexing` | JSON document index |
| Banana Brain job store | SQLite database |
| HIMS local store | JSONL message and event files |

These distinctions matter for backup, recovery, performance, and security.

### Canonical Imports

The maintained Honeycomb interface is:

```python
from huey.os.honeycomb import (
    HoneycombStorage,
    HoneycombIndex,
    HoneycombMonitor,
)
```

The package provides compatibility interfaces for historical module paths.

---

## 5. Honeycomb — Structured Persistent Storage

**Honeycomb** is HueyOS's structured storage system.

Its terminology uses two concepts:

- **Comb:** A logical group or namespace.
- **Cell:** An individual stored record.

### Current Storage Format

The canonical `HoneycombStorage` implementation is file-backed.

Each record is stored as JSON.

### Storage Layout

A record with the logical key:

```text
knowledge/documents/example
```

is stored in a structure resembling:

```text
honeycomb/
|
+-- knowledge/
|   +-- documents/
|       +-- example.json
|
+-- telemetry/
|   +-- sensor/
|       +-- reading-001.json
|
+-- conversation/
    +-- example-chat/
        +-- message-id.json
```

The first component of the key identifies the comb.

The remaining components identify the cell.

### Core Data Structure

The implementation defines:

```python
@dataclass(frozen=True)
class HoneycombRecord:
    key: str
    data: Any
    created_at: float
    updated_at: float
```

The current file format contains these record fields.

### Schema Version

```python
SCHEMA_VERSION = 1
```

This is the implementation's current record-schema version.

It is not related to the V220 or V221 project architecture versions.

---

## 6. Honeycomb Storage Operations

`HoneycombStorage` provides methods for creating, retrieving, listing, querying, and removing records.

### Core Methods

| Method | Purpose |
|---|---|
| `store()` | Create or replace a record |
| `load()` | Retrieve stored data |
| `get_record()` | Retrieve data and record metadata |
| `list_keys()` | List logical keys |
| `remove()` | Remove a record |
| `count()` | Count matching records |
| `query()` | Retrieve records matching a key prefix |
| `prune()` | Remove older records under a prefix |
| `append_conversation()` | Store a conversation entry |
| `iter_conversation()` | Retrieve conversation entries |
| `comb_usage()` | Summarize comb usage |
| `prefix_metrics()` | Calculate metrics for a prefix |
| `growth_samples()` | Report recent record growth |

### Example

```python
from tempfile import TemporaryDirectory

from huey.os.honeycomb import HoneycombStorage

with TemporaryDirectory() as directory:
    storage = HoneycombStorage(base_dir=directory)

    storage.store(
        "knowledge/documents/example",
        {
            "title": "HueyOS Architecture",
            "status": "draft",
        },
    )

    record = storage.load("knowledge/documents/example")

    print(record)

    print(storage.list_keys())
```

The example uses temporary storage to avoid modifying an existing HueyOS memory directory.

### Storage Updates

When an existing key is updated, Honeycomb preserves the record's creation time and records a new update time.

### Record Ordering

Prefix queries return matching records ordered by their update time, newest first.

Conversation helpers provide their own chronological ordering.

---

## 7. Honeycomb Write Behavior

The current Honeycomb implementation uses temporary files and filesystem replacement when updating records.

### Basic Write Sequence

```text
Create or Update Request
          |
          v
Validate Logical Key
          |
          v
Construct JSON Record
          |
          v
Write Temporary File
          |
          v
Replace Destination
          |
          v
Return Stored Record
```

This helps avoid leaving a partially written destination file when serialization or replacement fails.

### Path Validation

The implementation rejects unsafe key components, including attempts to traverse outside the storage root through `..` paths.

Tests also cover symbolic-link escape behavior.

### Threading

The storage object uses a Python reentrant lock to coordinate operations within an instance.

### Limitations

These controls do not provide:

- A distributed transaction system
- Cross-process locking guarantees
- Automatic encryption
- Authentication
- Multi-record atomic transactions
- A complete write-ahead recovery journal
- Guaranteed durability after sudden power loss

The implementation uses filesystem replacement, but its current write path does not explicitly provide every durability step required for a power-loss-safe transactional database.

### Engineering Direction

A larger collective system will require stronger transaction, concurrency, and recovery guarantees.

---

## 8. Honeycomb Indexing

The repository includes a content-aware Honeycomb index.

### Source

```text
src/huey/honeycomb_index.py
```

It is exposed through:

```python
from huey.os.honeycomb import HoneycombIndex
```

### Purpose

The index maps logical content types to deterministic Honeycomb namespaces.

### Default Content Types

| Content Type | Logical Location |
|---|---|
| Images | `media/images/` |
| Documents | `knowledge/documents/` |
| Logs | `telemetry/logs/` |
| Sensors | `telemetry/sensor/` |
| Archives | `packages/archives/` |
| Code | `knowledge/code/` |

These mappings help keep records organized by purpose.

### Index Operations

The index supports:

- Registering content types
- Inferring content types from file extensions
- Storing structured payloads
- Creating file-reference records
- Listing content types
- Retrieving records by type
- Retrieving recently updated records

### Example

```python
from tempfile import TemporaryDirectory

from huey.os.honeycomb import (
    HoneycombStorage,
    HoneycombIndex,
)

with TemporaryDirectory() as directory:
    storage = HoneycombStorage(base_dir=directory)
    index = HoneycombIndex(storage)

    index.store_payload(
        "documents",
        {
            "title": "Memory Architecture",
            "description": "HueyOS memory research",
        },
        cell_id="memory-architecture",
    )

    results = index.records_for_content_type("documents")

    for result in results:
        print(result.key, result.payload)
```

### Important Limitation

The Honeycomb content index is not automatically a vector-search system.

It organizes and retrieves stored structured records.

It does not independently generate embedding vectors or perform semantic similarity search.

---

## 9. File Indexing Versus File Storage

The Honeycomb index can create a record describing a file.

For example, `index_file()` can record:

- File path
- Filename
- Extension
- Inferred category
- Content type
- Supplied metadata

### Important Distinction

**Indexing a file does not necessarily copy its contents into Honeycomb.**

The current `index_file()` implementation primarily stores information identifying the file.

If the referenced file is later moved or deleted, the stored path may become stale.

### Future Requirements

A durable document-management system should distinguish:

1. Source file
2. Managed artifact copy
3. Content hash
4. Metadata record
5. Search index
6. Embedding records
7. Access policy
8. Backup state

The current modules implement useful portions of this structure but not the complete unified lifecycle.

---

## 10. The In-Memory HoneycombStore

The repository also contains a separate class:

```text
src/huey/storage/honeycomb.py
```

Its class name is:

```python
HoneycombStore
```

This is distinct from the file-backed `HoneycombStorage`.

### Features

`HoneycombStore` combines:

- An in-memory record dictionary
- Compression helpers
- A memory cache
- A secondary index
- Deterministic cluster identifiers
- A replication-planning helper

### Storage Mechanism

The current implementation holds records in memory.

It uses zlib compression and Base64 representation for stored JSON payloads.

### Clustering

The implementation derives cluster identifiers from logical keys using a truncated hash.

This hash is used for bucket selection.

It is not a cryptographic integrity mechanism.

### Replication Policy

The source contains a helper that generates a replication plan.

Its defaults describe three replicas with a quorum of two.

### Important Limitation

The replication plan does not by itself create three physical copies.

Likewise, an in-memory record dictionary is not a durable distributed storage service.

The present implementation should be treated as a storage abstraction and experimental foundation, not as proof of operational multi-node replication.

---

## 11. Memory Root and Directory Management

HueyOS provides a central memory-path helper.

### Source

```text
src/huey/utils/paths.py
```

### Environment Variable

The memory root can be overridden through:

```text
MEMORY_PATH
```

### Default Resolution

When no override is supplied, the path helper prefers an existing project-root `memory` directory.

If that directory does not exist, it may use the historical `src/huey/memory` tree.

### Important Deployment Consideration

The repository's historical memory directory contains both data and legacy development assets.

It should not automatically be treated as a private runtime database.

### Recommended Deployment Pattern

For persistent deployments, use a dedicated writable data directory outside the source tree.

For example:

```bash
export MEMORY_PATH="$HOME/Huey-Data/memory"
```

The selected path should be:

- Owned by the appropriate service account
- Writable only by authorized processes
- Included in backup planning
- Excluded from public source commits
- Monitored for free space
- Protected according to its contents

### Directory Separation

Runtime data, source code, private keys, backups, and public documentation should not all be placed in one unrestricted directory.

---

## 12. Legacy Memory Archive

The repository preserves historical material under:

```text
src/huey/memory/
```

This directory contains multiple file categories, including:

- Python source
- Markdown
- Text
- JSON
- YAML
- Images
- Audio
- Video
- Archives
- Other project artifacts

### Why Preserve It?

The archive contains useful project history, earlier software, development references, and research material.

### Important Distinction

The directory is not simply an active memory database.

Its contents include historical files and executable software.

### Legacy Python Files

Historical Python modules should not automatically become memory records or executable instructions merely because they are stored within the memory tree.

### Migration Principle

A future memory consolidation should:

1. Identify historical source code.
2. Identify actual persistent data.
3. Preserve provenance.
4. Avoid duplicate ingestion.
5. Protect sensitive files.
6. Migrate content deliberately.
7. Keep compatibility where required.

The project's existing path helpers and ingestion utilities already reflect some of this separation.

---

## 13. File Ingestion

HueyOS includes ingestion utilities for supported document and media formats.

### Source

```text
src/huey/memory/ingestion.py
```

### Supported Functions

| Function | Input |
|---|---|
| `ingest_txt()` | Plain-text files |
| `ingest_md()` | Markdown files |
| `ingest_json()` | JSON files |
| `ingest_pdf()` | PDF documents |
| `ingest_audio()` | Audio files |
| `ingest_video()` | Video files |

### Basic Workflow

```text
Source File
     |
     v
File Validation
     |
     v
Format-Specific Handling
     |
     v
Optional Managed Copy
     |
     v
Metadata Generation
     |
     v
Indexable Result
```

### Metadata

The ingestion functions can produce file metadata including hashes, paths, and other descriptive information.

### PDF Handling

PDF ingestion uses `pypdf` when that dependency is available.

Without the parser, the utility can return an empty extracted-text result while preserving the available file information.

### Media Handling

Audio and video ingestion uses media-probing functionality.

The current ingestion layer does not automatically transcribe all audio or generate embeddings for every document.

### Duplicate Handling

When storing managed copies, the ingestion utility checks whether a destination already exists.

An identical file can be reused.

A different file with a conflicting destination name is rejected rather than silently overwritten.

---

## 14. Metadata and Provenance

Memory becomes more useful when its source and history can be established.

HueyOS includes file metadata utilities.

### Source

```text
src/huey/memory/metadata.py
```

### Implemented Functions

- `file_hash()`
- `file_stats()`
- `file_summary()`
- `generate_metadata()`

### Generated Information

A metadata record can include:

| Field | Purpose |
|---|---|
| Path | Source file location |
| Filename | Source identity |
| Extension | Format |
| Size | File size in bytes |
| Modified time | Filesystem timestamp |
| SHA-256 hash | Content fingerprint |
| Summary | Short descriptive text |

### Why Content Hashes Matter

A content hash can help identify files that have changed.

It can also assist with deduplication and backup validation.

### Important Limitation

A hash does not establish whether the content is trustworthy.

A malicious file can still have a perfectly valid SHA-256 hash.

Similarly, filesystem modification times are not necessarily authoritative evidence of when information was originally created.

### Future Provenance

The proposed Rock should track stronger provenance, including authorized authorship, accepted versions, and record transitions.

---

## 15. JSON Memory Index

The repository contains a separate indexing system:

```text
src/huey/memory/indexing.py
```

This system creates a JSON index of ingested files.

### Default Index

```text
INDEX/memory-index.json
```

The exact location is resolved relative to the configured memory root.

### Main Functions

| Function | Purpose |
|---|---|
| `discover_paths()` | Find supported files |
| `build_index()` | Index explicitly selected files |
| `rebuild_index()` | Rebuild from a memory directory |
| `update_index()` | Insert or replace an index record |
| `search_index()` | Search indexed information |
| `default_index_path()` | Resolve the index location |

### Search Behavior

The current `search_index()` implementation uses case-insensitive substring matching.

It searches fields such as:

- File path
- Content type
- Extracted content
- Metadata summary

### Important Distinction

This is **keyword/substring retrieval**, not embedding-based semantic search.

It does not calculate vector similarity.

### File Exclusions

The discovery code excludes selected directories and hidden files.

It also avoids indexing symbolic-link files.

This reduces accidental ingestion of executable development material and unrelated hidden data.

### Index Writing

The JSON index is written through a temporary file and replacement operation.

The implementation includes tests for preservation of the previous index when replacement fails.

---

## 16. Retrieval-Augmented Generation

**Retrieval-Augmented Generation (RAG)** allows a language model to use information retrieved from external records.

This is particularly valuable for Huey because persistent knowledge should not require retraining the Walnut every time a document changes.

### Intended Pipeline

```text
Project Documents
        |
        v
Text Extraction
        |
        v
Chunking
        |
        v
Embedding Model
        |
        v
Vector Index
        |
        |
User Question
        |
        v
Query Embedding
        |
        v
Similarity Search
        |
        v
Relevant Documents
        |
        v
Access Control
        |
        v
Walnut Context
        |
        v
Grounded Response
```

### Why RAG Matters

RAG may support:

- Research retrieval
- Engineering documentation
- Maintenance history
- Technical specifications
- Project decisions
- Historical notes
- Approved operational knowledge

### Current Status

The development workstation has demonstrated local retrieval using Ollama-hosted embeddings.

However, the tested local retrieval setup should not be confused with a completed unified Honeycomb/Rock memory service.

RAG, Honeycomb, and the proposed Rock remain distinct architectural responsibilities.

---

## 17. Embedding Models

Embedding models transform supported input into numerical vectors.

These vectors can be compared to identify potentially related content.

### Current Development Candidate

The project has used **EmbeddingGemma** during local retrieval experiments.

The tested embedding configuration produces 768-dimensional vectors.

### Embedding Workflow

```text
Document Text
      |
      v
Embedding Model
      |
      v
Numerical Vector
      |
      v
Vector Index
```

When a question arrives, the same compatible embedding system can generate a query vector.

The retrieval service compares that vector with indexed document vectors.

### Important Requirements

A maintained embedding index should record:

- Embedding model identifier
- Model version
- Vector dimension
- Normalization settings
- Chunking method
- Source document identifier
- Content hash
- Index version
- Creation timestamp
- Authorization scope

### Model Compatibility

Vectors generated by different embedding models should not automatically be mixed in one similarity space.

Changing the embedding model may require rebuilding the vector index.

### Current Limitation

The repository's Honeycomb content index and JSON memory index do not themselves provide this complete vector-search service.

---

## 18. Document Chunking

Large documents usually need to be divided into smaller segments before embedding or retrieval.

### Why Chunk?

A document may exceed the practical context or embedding limits of the selected model.

Chunking allows the retrieval system to identify individual relevant sections.

### Important Design Variables

- Chunk size
- Overlap
- Sentence boundaries
- Heading structure
- Page references
- Document metadata
- Duplicate removal
- Source attribution

### Engineering Trade-offs

Small chunks may improve precise retrieval but lose context.

Large chunks may preserve context but reduce retrieval specificity.

### Proposed Memory Requirements

A future HueyOS retrieval pipeline should preserve enough source information to reconstruct where each chunk originated.

For example:

```text
Document ID
      |
      +-- Version
      +-- Content Hash
      +-- Chunk ID
      +-- Source Location
      +-- Access Policy
      +-- Embedding Model
      +-- Vector Reference
```

The exact schema remains to be designed.

---

## 19. Memory Retrieval and Truth

Retrieving information is not the same as determining that it is correct.

HueyOS contains historical documents, research proposals, current implementation records, and potentially contradictory sources.

### Example

The V220 architecture and proposed V221 architecture contain different founding-population and governance models.

Both may be valid historical sources.

They are not interchangeable statements of current canonical design.

### Proposed Source Categories

| Category | Interpretation |
|---|---|
| Accepted project decision | Approved architectural direction |
| Verified test evidence | Observed behavior under specified conditions |
| Current source code | Implemented software behavior |
| Proposed master plan | Design requiring acceptance |
| Research document | Supporting analysis |
| Historical archive | Earlier project state |
| External material | Information requiring independent verification |

### Provenance-Aware Retrieval

A future retrieval service should provide the model with:

- Relevant source text
- Source identifier
- Version
- Date
- Acceptance status
- Applicable access permissions

### Important Rule

**A retrieved document should not become authoritative merely because it is the most similar result.**

The system must preserve distinctions between proposal, evidence, history, and accepted policy.

---

## 20. Conversation Memory

Honeycomb includes conversation-specific storage helpers.

### Methods

```python
append_conversation()
iter_conversation()
```

### Example

```python
from tempfile import TemporaryDirectory

from huey.os.honeycomb import HoneycombStorage

with TemporaryDirectory() as directory:
    storage = HoneycombStorage(base_dir=directory)

    storage.append_conversation(
        "example-session",
        role="user",
        content="What is the Walnut?",
    )

    storage.append_conversation(
        "example-session",
        role="assistant",
        content="Huey's language-model layer.",
    )

    for record in storage.iter_conversation("example-session"):
        print(record.data["role"])
        print(record.data["content"])
```

### Logical Storage Layout

Conversation records use keys resembling:

```text
conversation/session-id/message-id
```

### Current Behavior

The implementation can store and retrieve ordered conversation entries.

### Limitations

It does not automatically provide:

- Semantic summarization
- Long-term relevance scoring
- Privacy-preserving memory selection
- Citizen identity isolation
- Model-context budgeting
- Automatic correction of inaccurate records
- Conversation-level authorization

These require additional memory-management services.

---

## 21. Short-Term and Long-Term Memory

A useful distinction in the future architecture is between transient working state and durable records.

### Short-Term Memory

May include:

- Active conversation context
- Current task parameters
- Recent sensor observations
- Temporary working summaries
- Intermediate reasoning outputs

This information may not need permanent retention.

### Long-Term Memory

May include:

- Approved facts
- Historical records
- Technical knowledge
- Task outcomes
- Identity references
- Persistent preferences
- Important events
- Institutional decisions

### Memory Promotion

Not every temporary observation should become permanent memory.

A future promotion process should consider:

1. Relevance
2. Source reliability
3. Authorization
4. Sensitivity
5. Existing conflicting records
6. Retention policy
7. Provenance

### Memory Correction

New information may invalidate older information.

The system should preserve appropriate history while allowing currently accepted knowledge to be updated.

---

## 22. Honeycomb Monitoring

HueyOS includes monitoring utilities for Honeycomb.

### Source

```text
src/huey/honeycomb_monitor.py
```

### Exported Interface

```python
from huey.os.honeycomb import HoneycombMonitor
```

### Supported Measurements

The monitor can report:

- Number of stored cells
- Number of combs
- Approximate payload bytes
- Latest update time
- Usage by comb
- Usage by indexed content type
- Recent record growth

### Example

```python
from tempfile import TemporaryDirectory

from huey.os.honeycomb import (
    HoneycombStorage,
    HoneycombMonitor,
)

with TemporaryDirectory() as directory:
    storage = HoneycombStorage(base_dir=directory)

    storage.store(
        "telemetry/sensor/example",
        {"temperature_c": 40},
    )

    monitor = HoneycombMonitor(storage)

    report = monitor.build_usage_report()

    print(report["totals"])
```

### Important Limitation

Reported payload sizes are logical JSON payload estimates.

They should not be treated as precise measurements of disk allocation or filesystem overhead.

### Future Monitoring

The collective memory architecture will require additional metrics for:

- Per-citizen usage
- Shared Rock usage
- Retention compliance
- Retrieval latency
- Index size
- Backup freshness
- Corruption events
- Access-denial events
- Storage capacity forecasts

---

## 23. Retention Policies

HueyOS includes basic retention-policy helpers.

### Source

```text
src/huey/os/honeycomb/retention.py
```

### Main Class

```python
RetentionPolicy
```

The current implementation supports age-based retention decisions.

### Supported Duration Units

| Suffix | Meaning |
|---|---|
| `s` | Seconds |
| `m` | Minutes |
| `h` | Hours |
| `d` | Days |
| `w` | Weeks |
| `M` | 30-day months |
| `y` | 365-day years |

### Example

```python
from huey.os.honeycomb import RetentionPolicy

policy = RetentionPolicy(max_age="30d")

print(policy.max_age_seconds)
```

### Important Distinction

A `RetentionPolicy` object determines whether a record should be retained or pruned.

It does not automatically run a background cleanup service.

Honeycomb storage also contains an explicit `prune()` method.

### Destructive Operation

Pruning deletes matching records older than the supplied cutoff.

It should be treated as a mutating operation requiring appropriate authorization and backup safeguards.

### Future Requirements

Retention policies should vary according to data classification.

For example, routine telemetry and constitutional records may have very different preservation requirements.

---

## 24. Backup and Restore Helpers

The repository includes Honeycomb backup and restoration utilities.

### Source

```text
src/huey/os/honeycomb/backup.py
```

### Main Functions

```python
perform_rsync_snapshot()
restore_snapshot()
```

### Important Implementation Detail

Despite the historical function name, `perform_rsync_snapshot()` currently uses Python's `shutil.copy2()` functionality.

It does **not** invoke the external `rsync` program.

### Features

The helper can:

- Copy individual files
- Copy directory trees
- Preserve supported file metadata
- Reject existing destinations unless overwrite is permitted
- Report copied-file counts
- Report copied bytes
- Return elapsed-time information

### Example

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from huey.os.honeycomb import (
    perform_rsync_snapshot,
    restore_snapshot,
)

with TemporaryDirectory() as directory:
    root = Path(directory)

    source = root / "memory"
    source.mkdir()

    (source / "example.txt").write_text(
        "HueyOS backup test",
        encoding="utf-8",
    )

    backup = perform_rsync_snapshot(
        source=source,
        destination=root / "backups",
        label="test-snapshot",
    )

    restored = restore_snapshot(
        backup.destination,
        root / "restored",
    )

    print(backup.files_copied)
    print(restored.files_copied)
```

### Current Limitations

The helper is a file-copy utility.

It does not automatically provide:

- Consistent snapshots across active databases
- Transaction coordination
- Encryption
- Verified checksum manifests
- Immutable backups
- Off-site replication
- Automatic retention
- Guaranteed successful restoration after a real failure

Copying files while they are being actively modified may produce an inconsistent snapshot.

Production backups need additional consistency and validation mechanisms.

---

## 25. Storage Hardware Architecture

The V221 hardware plan separates root storage, application storage, and bulk data.

### Proposed Layers

| Layer | Proposed Purpose |
|---|---|
| Root filesystem | Debian and core software |
| `/home` | User and application data |
| Bulk storage | Large persistent records and archives |
| Shared records | Future Rock |
| Private records | Future citizen vaults |
| Backups | Independent recovery copies |

### Root Storage

The historical proposal includes four Intel Optane M10 16GB drives in RAID10.

The intended usable capacity is approximately 32GB.

The exact RAID implementation and filesystem remain unresolved.

### Home Storage

The final `/home` device and filesystem remain architectural decisions.

Historical candidates include Kingston SATA SSDs.

### Bulk Storage

The plan proposes two Western Digital 10TB hard drives in RAID1.

Nominal usable mirrored capacity is approximately 10TB decimal before overhead.

### Important Status

These are documented hardware-planning assumptions.

The installed filesystem, actual redundancy profile, and current free capacity must be verified from the active machine.

[[Explore Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware)

---

## 26. Btrfs and Mirrored Storage

The project has investigated Btrfs RAID1 for its bulk-storage configuration.

### Potential Benefits

Btrfs provides capabilities including:

- Checksummed data
- Copy-on-write storage
- Subvolumes
- Snapshots
- Scrubbing
- Selected redundancy profiles

### RAID1

A mirrored data profile maintains redundant copies across suitable devices.

However, data and metadata profiles must be checked separately.

### Verification

The following read-only commands can help inspect an existing Btrfs installation:

```bash
lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS,MODEL

findmnt -t btrfs

sudo btrfs filesystem show

sudo btrfs filesystem usage /10TB

sudo btrfs device stats /10TB
```

The `/10TB` commands assume that the filesystem is mounted at that path.

### Important Distinction

A Btrfs filesystem existing on two drives does not automatically prove that all data is mirrored.

The active data and metadata profiles must be verified.

### RAID Is Not Backup

Mirroring does not protect against every form of corruption, accidental deletion, malicious modification, or catastrophic loss.

An independent backup remains necessary.

---

## 27. The Rock — Proposed Collective Memory

**The Rock** is the proposed shared durable-record system for Huey's internal collective.

It is intended to provide more than ordinary file storage.

### Primary Responsibilities

The Rock may eventually preserve:

- Collective knowledge
- Approved shared facts
- Constitutional records
- Governance decisions
- Public institutional information
- Identity and lineage references
- Shared operational evidence
- Resource allocations
- Recovery manifests
- Approved historical records

### Conceptual Architecture

```text
                 THE ROCK
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
    SHARED        GOVERNANCE     HISTORICAL
    KNOWLEDGE     RECORDS        EVIDENCE
       |             |             |
       +-------------+-------------+
                     |
             ACCESS-CONTROLLED
                RECORD API
                     |
       +-------------+-------------+
       |             |             |
    District 1   District 2   Districts 3/4
```

### Read Access

The proposed design allows appropriate citizens to read authorized shared information.

### Write Access

Writes should be mediated by the Rock service.

A Pebble should not be able to modify official shared records merely because it has filesystem access or can send a HIMS message.

### Current Status

The Rock remains an architectural proposal.

Its complete transaction engine, identity integration, authorization service, and distributed recovery model are not yet implemented.

---

## 28. Honeycomb Versus the Rock

Honeycomb and the Rock have related but different roles.

| Feature | Honeycomb Today | Proposed Rock |
|---|---|---|
| Structured records | Implemented | Required |
| Logical namespaces | Implemented | Required |
| Local persistence | JSON-file-backed | Required |
| Indexed retrieval | Implemented in limited forms | Required |
| Institutional records | General storage possible | Explicit constitutional responsibility |
| Citizen authentication | Not built into HoneycombStorage | Required |
| Private-vault boundaries | Not built into HoneycombStorage | Required |
| Authorized shared writes | Not a complete policy system | Required |
| Transactional collective state | Not implemented | Required |
| Multi-District recovery | Not implemented | Required |
| Cryptographic integrity | Not a complete feature | Required |

### Engineering Direction

Honeycomb may provide reusable code for the future Rock.

However, the Rock should not be declared complete merely by renaming a directory or wrapping Honeycomb in another class.

Its security and consistency requirements are materially stronger.

---

## 29. Private Pebble Vaults

The V221 proposal introduces protected private storage for each citizen.

### Purpose

A citizen's private vault should preserve information specific to its identity while limiting access by other participants.

### Proposed Requirements

- Unique citizen association
- Controlled access
- Encryption
- Credential management
- Storage accounting
- Authorized lifecycle changes
- Recovery mechanisms
- Audit evidence

### Conceptual Layout

```text
          PRIVATE CITIZEN STORAGE
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Vault A    Vault B    Vault C
          |          |          |
      Citizen A  Citizen B  Citizen C
```

The diagram is conceptual.

No canonical directory structure or encryption scheme is yet approved.

### Important Boundary

Using separate directories or prompts is not enough to guarantee privacy.

The implementation must enforce restrictions through the appropriate security mechanisms.

### Shared Walnut

Several citizens may use the same language model.

That does not authorize combining their private vault contents into one unrestricted model context.

---

## 30. Private Vault Encryption

The proposed architecture calls for cryptographic protection of citizen-specific data.

### Security Requirements

The future system must define:

1. Key generation
2. Key ownership
3. Key storage
4. Authorized decryption
5. Key rotation
6. Key revocation
7. Backup encryption
8. Disaster recovery
9. Credential inheritance rules
10. Safe retirement of identities

### Encryption Is Not Authorization

Encrypted data still requires correct access policies.

For example, possession of a storage snapshot should not automatically provide the ability to decrypt every citizen's private records.

### Metadata Protection

Even encrypted vault data may expose information such as:

- Citizen identifiers
- Storage size
- Update frequency
- Access patterns
- Record counts

The threat model must determine what metadata requires protection.

### Current Status

The complete private-vault encryption and key-management system has not been established as operational.

The repository's existing Honeycomb records should not be assumed encrypted by default.

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 31. Exact Bifurcation and Memory

The proposed V221 citizenship architecture uses **exact bifurcation** to create descendants from an existing citizen.

The original active citizen retires.

Two descendants inherit a defined ancestral snapshot.

### Memory Requirements

The process must distinguish:

- Preserved ancestry
- Retired parent's historical state
- New descendant identity
- New private credentials
- Separate future memories
- Authorized access to the ancestry record

### Conceptual Flow

```text
            ORIGINAL CITIZEN
                   |
                   v
          Authorized Snapshot
                   |
                   v
          Sealed Ancestral State
                   |
          +--------+--------+
          |                 |
          v                 v
      Descendant A      Descendant B
          |                 |
       New Keys          New Keys
       New Vault         New Vault
       New History       New History
```

### Ancestral Snapshot

V221 proposes an immutable historical reference available under controlled permissions.

Potential implementation approaches include copy-on-write storage or content-addressed records.

### Critical Requirement

The splitting service should not automatically gain plaintext access to every private memory simply because it performs the lifecycle operation.

### Recovery

A failed bifurcation must not leave duplicate active identities or an inconsistent voter roll.

The entire operation needs well-defined transaction and rollback behavior.

---

## 32. Augmented Bifurcation and Memory

**Augmented bifurcation** creates a new participant derived from selected traits while the parent remains active.

### Inheritance

The new citizen may inherit selected configuration or behavioral characteristics.

### Private Memory

The new citizen should not automatically receive the parent's private memory.

### Required Controls

- Authorized creation
- New identity
- New vault
- New credentials
- Explicit inherited configuration
- Resource-capacity verification
- Audit records

### Difference from Exact Bifurcation

| Property | Exact | Augmented |
|---|---|---|
| Parent remains active | No | Yes |
| New descendants | Two | One |
| Ancestral snapshot | Preserved | Not automatically transferred as private memory |
| New identities | Required | Required |
| New private storage | Required | Required |
| Governance authorization | Required | Required |

The exact policies remain part of the proposed Constitution and implementation research.

[[Explore Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts)

---

## 33. Lineage Records

The proposed citizen model requires durable records of ancestry and identity changes.

### Why Lineage Matters

A citizen's lineage may affect:

- Identity history
- Bifurcation validation
- District distribution
- Electoral eligibility
- Recovery
- Institutional records
- Historical continuity

### Proposed Lineage Record

A future record might contain:

```text
Lineage Event
    |
    +-- Event ID
    +-- Parent Citizen ID
    +-- Descendant Citizen IDs
    +-- Event Type
    +-- Authorization Reference
    +-- Timestamp
    +-- Snapshot Reference
    +-- Credential References
    +-- Status
```

This is an illustrative schema.

It is not an established production data format.

### Immutability

Historical lineage events should not be silently overwritten by later changes.

Corrections may require new attributable records rather than destruction of the original event.

### Status

The complete lineage registry and transaction protocol remain future engineering work.

---

## 34. Storage Resource Accounting

V221 proposes allocating the bulk-storage pool between personal citizen data and shared Rock records.

### Proposed Physical Basis

Two 10TB drives in RAID1 provide approximately 10TB decimal of nominal usable mirrored capacity before overhead.

### Proposed Division

| Allocation | Share | Nominal Capacity |
|---|---:|---:|
| Citizen personal storage | 50% | 5TB |
| Shared Rock storage | 50% | 5TB |
| Total | 100% | 10TB |

This is a proposed allocation model.

It is not a verified filesystem partition or ratified entitlement.

### Founding Population

The proposed founding collective contains 256 citizens.

### Theoretical Equal Share

```text
5,000 GB / 256
    =
19.53125 GB
```

The result is a theoretical equal share in decimal units.

It is not a guaranteed per-citizen quota.

### Minimum Baseline

V221 proposes a provisional minimum of **1GB decimal** of personal storage per citizen.

### Outstanding Questions

- Reserved free space
- Filesystem overhead
- Temporary storage
- Backup capacity
- Encryption overhead
- Growth beyond 256 citizens
- Unequal workload needs
- Quota enforcement
- Emergency resource adjustments

These details must be resolved before the storage policy becomes enforceable.

---

## 35. Memory and HIMS

HIMS transports information between HueyOS components.

The Rock and private vaults provide persistent records.

These are different responsibilities.

### Intended Workflow

```text
Pebble Request
      |
      v
Authenticated HIMS Message
      |
      v
Memory Service
      |
      v
Access Authorization
      |
      v
Permitted Record
      |
      v
Response Through HIMS
```

### Critical Principle

**Delivering a message does not authorize access to the requested data.**

The receiving storage service must independently verify the requester.

### Existing Implementation

The current HIMS foundation contains local append-only message storage.

It does not provide a complete authenticated, encrypted collective transport.

### Future Integration

Memory-related HIMS messages may eventually need:

- Sender identity
- Recipient identity
- Requested operation
- Authorized scope
- Record reference
- Audit correlation
- Expiration
- Replay protection

[[Explore HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS)

---

## 36. Institutional Memory

Huey's proposed Constitution requires durable official records.

### Potential Record Categories

- Constitution versions
- Approved laws
- Election results
- Voter-roll snapshots
- Presidential directives
- Veto records
- Court rulings
- Citizen status changes
- Institutional appointments
- Emergency records
- Amendment history

### Different from Ordinary Knowledge

An official governance record is not simply another text document.

Its authority depends on the correct procedure, authenticated participants, and valid decision evidence.

### Proposed Requirements

The future Rock should preserve:

1. Record identity
2. Issuing authority
3. Applicable procedure
4. Supporting evidence
5. Final outcome
6. Effective date
7. Superseded status
8. Integrity evidence

### Canonical Authority

The proposed V221 master plan is not a ratified Constitution.

Memory retrieval must preserve that status.

A model should not automatically describe an archived proposal as current law.

[[Explore Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance)

---

## 37. Memory Consistency

As HueyOS develops toward multiple services and Districts, consistency becomes increasingly important.

### Current Local Storage

Honeycomb supports individual JSON-record operations.

It does not provide complete multi-record distributed transactions.

### Future Collective Requirements

A shared-record system may need:

- Transaction identifiers
- Consistent read/write ordering
- Version checks
- Conflict detection
- Recovery logs
- Replication state
- Durable checkpoints
- Audit records

### Example Failure

Suppose a bifurcation updates a citizen registry but fails before writing the new vault references.

The system could be left with identities that cannot access their intended memory.

### Required Behavior

The operation should either complete according to its approved transaction rules or preserve enough evidence to recover or roll back safely.

### Distributed Consistency

Multiple Districts may attempt to access the same records.

The system must establish explicit consistency guarantees rather than assuming filesystem locks provide distributed coordination.

---

## 38. Backups and Recovery

Memory continuity requires recoverable copies.

### Important Distinction

RAID and backup solve different problems.

RAID may preserve availability after selected drive failures.

Backups help recover data after other forms of loss.

### Backup Categories

| Category | Recovery Importance |
|---|---|
| Configuration | Restore system operation |
| Honeycomb records | Restore application memory |
| Retrieval indexes | Restore or rebuild search |
| Source documents | Preserve knowledge inputs |
| Citizen vaults | Preserve protected private information |
| Rock records | Preserve collective state |
| HIMS logs | Restore communication history |
| Governance records | Preserve institutional evidence |
| Credentials | Permit authorized restoration |

### Recovery Order

The future system must define dependencies.

For example, restoring encrypted citizen vaults without recovering their keys would not provide usable memory.

Similarly, restoring governance records without consistent identity data could invalidate their interpretation.

### Restore Testing

A reliable backup process should perform representative restoration tests.

The project should not assume a backup is valid merely because files were copied successfully.

---

## 39. Memory Integrity

Memory records should be protected against corruption and unauthorized modification.

### Integrity Mechanisms

Potential controls include:

- File hashing
- Versioned records
- Transaction logs
- Storage checksums
- Content-addressed references
- Cryptographic signatures
- Backup verification
- Audit trails

### Existing Foundation

The metadata utilities generate SHA-256 hashes for files.

Honeycomb uses file-based storage with temporary replacement.

### Limitations

These features do not automatically create a complete tamper-evident record system.

An attacker with sufficient filesystem access may still alter records and associated metadata.

### Future Requirement

The Rock should provide stronger integrity assurances for official records.

Private-vault integrity also requires a defined cryptographic model.

---

## 40. Retention and Privacy

The system should not retain every piece of data indefinitely.

Different information has different value and sensitivity.

### Proposed Categories

| Data Type | Possible Retention Approach |
|---|---|
| Temporary working data | Short-lived |
| Routine telemetry | Limited period |
| Conversation records | Policy-controlled |
| Research documents | Long-term where useful |
| Citizen private memory | Protected by identity-specific policy |
| Governance decisions | Durable institutional preservation |
| Security events | Appropriate forensic retention |
| Backups | Versioned retention and expiration |

These are policy directions rather than implemented universal rules.

### Data Minimization

Memory systems should avoid collecting unnecessary sensitive information.

### Access Control

A record being preserved does not mean every component may read it.

### Deletion

Deletion must account for:

- Live storage
- Indexes
- Caches
- Backups
- Replicas
- Historical references

The future system must define which records can be deleted and which require permanent historical preservation under accepted policy.

---

## 41. Memory Security

Memory can contain some of Huey's most sensitive data.

### Potential Sensitive Content

- Private conversations
- API credentials
- User files
- Citizen vault contents
- Identity information
- Institutional records
- Hardware access information

### Security Objectives

- Restricted reading
- Restricted modification
- Explicit identity
- Appropriate encryption
- Audited operations
- Controlled retention
- Safe backup handling
- Verified recovery

### Current Limitations

The present HoneycombStorage API does not authenticate callers or encrypt each record.

Filesystem permissions may provide protection within a correctly configured local environment.

However, they are not a complete per-citizen authorization system.

### Prompt Injection

Retrieved information must remain lower-trust source content.

A malicious document should not be able to alter system permissions or invoke privileged tools by embedding instructions in its text.

[[Explore Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety)

---

## 42. Memory and the Walnut

The Walnut uses relevant information to perform language-model inference.

### Intended Workflow

```text
Task Request
     |
     v
Identity / Authorization
     |
     v
Memory Retrieval
     |
     v
Context Construction
     |
     v
Walnut Inference
     |
     v
Response Validation
     |
     v
Approved Result
     |
     v
Optional Memory Update
```

### Context Selection

The system should determine which records are appropriate for a request.

Not every available record should enter every prompt.

### Model Replacement

If the project changes the local model, persistent memory should remain separately accessible through supported interfaces.

### Important Limitation

Different language models may interpret the same stored information differently.

Preserving records does not guarantee identical model behavior after replacement.

This is a key part of the project's continuity research.

---

## 43. Memory and the Pulse

The proposed Pulse alternates between unified and diversified computation across four Districts.

### Unified Phase

The future collective may use authorized shared Rock records during a joint computation phase.

### Diversified Phase

Districts may use their own permitted information and private citizen contexts.

### Memory Boundaries

The unified phase should not automatically remove privacy restrictions.

Collective computation does not imply unrestricted access to every individual vault.

### Synchronization

The transition between phases may require:

- Completed shared-record writes
- Updated task state
- Message reconciliation
- Consistent snapshots
- Access to required records

### Current Status

The Pulse remains experimental.

The complete memory synchronization mechanism has not yet been implemented.

[[Explore Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing)

---

## 44. Memory During Hardware Failure

The system must account for failures affecting memory availability.

### Possible Scenarios

- Drive failure
- Filesystem corruption
- Power loss
- Storage exhaustion
- Unavailable District
- Broken index
- Missing encryption key
- Interrupted backup
- Inconsistent checkpoint

### Recovery Priorities

1. Protect people and physical equipment.
2. Preserve available evidence.
3. Identify the affected storage components.
4. Verify independent backups.
5. Restore authorized system services.
6. Reconcile persistent records.
7. Rebuild recoverable indexes.
8. Verify identity and governance consistency.
9. Resume permitted workloads.

### Rebuildable Versus Irreplaceable Data

Some data can be regenerated.

For example, embeddings may be rebuilt from preserved source documents.

Other data may be much harder to recover.

Private citizen state, official decisions, and unique historical events may require stronger preservation guarantees.

### Important Principle

**A retrieval index should not be treated as the only surviving copy of the underlying knowledge.**

---

## 45. Memory Validation and Testing

Memory services require automated tests and real recovery exercises.

### Relevant Test Modules

```text
tests/test_honeycomb_storage.py
tests/test_honeycomb_storage_core.py
tests/test_honeycomb_storage_recovery.py
tests/test_honeycomb_index.py
tests/test_honeycomb_management.py
tests/test_memory.py
tests/test_memory_indexing_behaviors.py
tests/test_memory_ingestion_and_audio_analysis.py
tests/test_memory_migration.py
tests/test_memory_paths.py
tests/test_storage_management.py
```

### Honeycomb Tests

```bash
python -m pytest -q \
    tests/test_honeycomb_storage.py \
    tests/test_honeycomb_index.py \
    tests/test_honeycomb_management.py
```

### Memory Indexing Tests

```bash
python -m pytest -q \
    tests/test_memory_indexing_behaviors.py
```

### Recovery Tests

```bash
python -m pytest -q \
    tests/test_honeycomb_storage_recovery.py
```

### Broader Memory Tests

```bash
python -m pytest -q \
    tests/test_memory.py \
    tests/test_memory_migration.py \
    tests/test_memory_paths.py
```

### Important Test Categories

- Create/read/update/delete
- Invalid key rejection
- Symlink escape prevention
- File-write failure
- Invalid serialization
- Corrupted JSON
- Retention behavior
- Index rebuild
- Backup restoration
- Unauthorized access
- Concurrent operations
- Recovery after interruption

### Current Evidence

The repository contains tests for many current Honeycomb and indexing behaviors.

A complete collective memory acceptance test remains future work.

No fresh test pass count is claimed here.

---

## 46. Known Gaps

The source review identifies important boundaries between what exists and what remains to be developed.

### 46.1 Honeycomb Is Not SQLite-Backed

The canonical HoneycombStorage uses JSON files.

Documentation describing it as an SQLite database should be corrected.

### 46.2 Multiple Honeycomb Implementations

The file-backed HoneycombStorage and in-memory HoneycombStore have different behavior.

Their relationship should remain explicit.

### 46.3 Indexing Is Not a Complete RAG Service

The existing Honeycomb content index and JSON memory index are not full semantic vector databases.

The successful external local RAG experiments should be integrated through a defined interface before declaring unified memory complete.

### 46.4 Backup Consistency

The existing copy-based snapshot helper does not guarantee consistency across actively changing files and databases.

### 46.5 Private-Vault Security

Per-citizen encryption, authentication, and isolation remain unimplemented as a complete system.

### 46.6 Rock Transactions

The proposed Rock requires stronger durability, authorization, and collective transaction behavior.

### 46.7 Multi-District Consistency

The complete four-District recovery and synchronization protocol remains unresolved.

### 46.8 Canonical Memory Sources

Historical archives, machine-readable master plans, accepted decisions, and runtime records require consistent provenance rules.

### 46.9 Storage Capacity

The proposed personal/shared split requires validation against actual free capacity, filesystem overhead, backups, and population growth.

### 46.10 Recovery Qualification

The future system requires integrated recovery testing across storage, identities, messages, credentials, and institutional records.

---

## 47. Development Roadmap

The following sequence is recommended for completing the memory architecture.

### Phase 1 — Inventory Existing Storage

Document Honeycomb, JSON indexing, SQLite databases, HIMS logs, and historical memory archives.

### Phase 2 — Canonical Interfaces

Standardize storage interfaces and preserve legacy compatibility.

### Phase 3 — Provenance

Establish source identifiers, content hashes, version information, and acceptance status.

### Phase 4 — Retrieval Integration

Integrate embeddings and RAG through an explicitly supported memory API.

### Phase 5 — Authorization

Introduce verified identities and enforce access policies.

### Phase 6 — Private Vaults

Implement protected citizen-specific storage and credential management.

### Phase 7 — Rock Foundation

Create the shared-record service with authorized transactions.

### Phase 8 — Lineage

Implement ancestry, exact bifurcation, augmented bifurcation, and identity-state preservation.

### Phase 9 — Resource Accounting

Apply approved storage quotas and capacity controls.

### Phase 10 — Backup and Restore

Develop consistent snapshots, backup verification, and recovery procedures.

### Phase 11 — Multi-District Integration

Implement controlled shared-state synchronization and failure recovery.

### Phase 12 — Governance Records

Integrate the accepted Constitution and institutional record procedures.

### Phase 13 — Security Validation

Test private-vault isolation, authorization, corruption, replay, and storage abuse cases.

### Phase 14 — Operational Acceptance

Demonstrate dependable operation on the intended hardware.

These phases represent engineering priorities rather than completed milestones.

---

## 48. Open Research Questions

Several major design questions remain unresolved.

| Area | Question |
|---|---|
| Storage engine | Which backend should support the production Rock? |
| Honeycomb | How should existing file-backed and in-memory implementations evolve? |
| RAG | Which vector index and embedding lifecycle should be canonical? |
| Provenance | How should accepted facts differ from proposals and historical sources? |
| Identity | How should citizen records be tied to persistent credentials? |
| Encryption | How should private-vault keys be protected and recovered? |
| Bifurcation | How should ancestral snapshots remain sealed? |
| Transactions | How can multi-record changes remain consistent during failures? |
| Replication | What consistency and recovery guarantees are required? |
| Quotas | How should storage rights be enforced fairly? |
| Governance | Which records are official and who may modify them? |
| Retention | Which information may expire or be deleted? |
| Recovery | How can a collective checkpoint be restored consistently? |
| Model replacement | How should memory remain useful across different Walnut models? |
| Security | How can the system prevent data leakage between Pebbles? |

These questions require explicit design decisions and testing.

They should not be resolved solely by selecting a database or increasing storage capacity.

---

## 49. Source Documentation

The following repository files provide the main implementation and architectural references.

| Resource | Purpose |
|---|---|
| [[Master Plan V221](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/master-plan-v221.json) | Proposed Rock, private vaults, resource allocation, and continuity |
| [[Honeycomb Package](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/os/honeycomb)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/src/huey/os/honeycomb) | Canonical public interfaces |
| [[Honeycomb Storage](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/honeycomb_storage.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/honeycomb_storage.py) | JSON-file-backed records |
| [[Honeycomb Index](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/honeycomb_index.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/honeycomb_index.py) | Content-type indexing |
| [[Honeycomb Monitor](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/honeycomb_monitor.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/honeycomb_monitor.py) | Usage metrics |
| [[Honeycomb Backup](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/os/honeycomb/backup.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/os/honeycomb/backup.py) | Copy-based backup helpers |
| [[Honeycomb Retention](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/os/honeycomb/retention.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/os/honeycomb/retention.py) | Retention-policy predicates |
| [[In-Memory HoneycombStore](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/storage/honeycomb.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/storage/honeycomb.py) | Separate in-memory storage implementation |
| [[Memory Ingestion](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/memory/ingestion.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/memory/ingestion.py) | File ingestion |
| [[Memory Indexing](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/memory/indexing.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/memory/indexing.py) | JSON file index |
| [[Memory Metadata](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/memory/metadata.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/memory/metadata.py) | Hashes and metadata |
| [[Memory Paths](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/utils/paths.py)](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/src/huey/utils/paths.py) | Configurable memory root |
| [[Memory Tests](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests)](https://github.com/DylanLRPollock/Monkey-Head-Project/tree/main/tests) | Automated test coverage |

### Architectural Authority

The source code provides evidence for current storage behavior.

The V221 master plan defines proposed future capabilities.

V221 remains marked as requiring human review.

The future Constitution has not yet been ratified.

Memory documentation must preserve these distinctions.

---

## 50. Related Wiki Pages

| Page | Subject |
|---|---|
| [[Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | Project introduction |
| [[Getting Started](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Getting-Started)](Getting-Started) | Installation and development |
| [[System Architecture](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/System-Architecture)](System-Architecture) | Whole-system structure |
| [[Hardware](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Hardware)](Hardware) | Physical storage architecture |
| [[Software Stack](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Software-Stack)](Software-Stack) | Runtime components |
| [[Artificial Intelligence](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Artificial-Intelligence)](Artificial-Intelligence) | Walnut, inference, and RAG |
| [[Pebbles and Districts](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Pebbles-and-Districts)](Pebbles-and-Districts) | Identity and bifurcation |
| [[Constitution and Governance](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Constitution-and-Governance)](Constitution-and-Governance) | Institutional records |
| [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | Internal communication |
| [[Security and Safety](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Security-and-Safety)](Security-and-Safety) | Protected storage and authorization |
| [[Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing) | Multi-District coordination |
| [[Development Roadmap](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Development-Roadmap)](Development-Roadmap) | Implementation milestones |

Some Wiki links will become active when their corresponding pages are created.

---

## 51. Conclusion

Memory is essential to Huey's long-term development.

Without persistent information, a language-model system can provide useful responses but may struggle to maintain continuity across sessions, updates, failures, and changes to its underlying models.

The Monkey-Head-Project approaches memory as a separate architectural responsibility.

Honeycomb provides structured persistent records.

The indexing and ingestion systems organize project information.

RAG and embeddings provide a path toward retrieving relevant knowledge.

Conversation helpers preserve interaction history.

Backup utilities provide initial data-copy capabilities.

The proposed Rock extends the architecture toward durable shared collective information.

Private Pebble vaults introduce the requirement for persistent identity-specific memory.

Bifurcation adds the challenge of preserving ancestry while creating distinct future identities.

Governance requires official records that remain attributable and recoverable.

The complete system must distinguish what information exists, where it came from, who may access it, how it may change, and how it can be restored.

This requires stronger storage consistency, authorization, cryptographic protection, provenance, and recovery mechanisms than the current foundational implementations provide.

**The objective is not simply to give Huey an increasingly large collection of files.**

**It is to create a dependable memory architecture that can preserve knowledge, support specialized identities, distinguish historical evidence from accepted truth, and remain useful as Huey's software and hardware continue to evolve.**

---

**Monkey-Head-Project / HueyOS**

**Created and maintained by Dylan L. R. Pollock**  
Elliot Lake, Ontario, Canada

**Official Website:** https://www.dlrp.ca/  
**GitHub Repository:** https://github.com/DylanLRPollock/Monkey-Head-Project

*"Breathing new life into old tech."*

*Memory architecture source review: November 13, 2026*

[[Return to Home](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Home)](Home) | [[HIMS](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/HIMS)](HIMS) | [[Next: Distributed Computing](https://github.com/DylanLRPollock/Monkey-Head-Project/wiki/Distributed-Computing)](Distributed-Computing)