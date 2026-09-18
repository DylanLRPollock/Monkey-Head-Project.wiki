```markdown
<!-- Home.md -->
# HueyOS

> Offline-first embodied AI. AMD-leaning, Debian-based, built for lifelong learning with a constitutional governance core.

**Monkey-Head-Project** · Dylan L. R. Pollock · https://www.dlrp.ca  
**License** · Code: GPL-3.0 · Docs/Media: CC-BY-SA-4.0  
**Last reviewed** · 2026-09-18

---

## What this is

HueyOS is a Debian-based operating environment for a small federation of machines — a desktop "Portal", a compute "Core", a robot "Legacy" shell, and archival storage — unified by shared memory and governed by written constitutional clauses rather than by a single controlling process.

Three ideas do most of the work:

- **Unified memory, decentralized governance.** Everything that happens is recorded once, in one place. Decisions are made by quorum against a clause registry, not by a central authority.
- **Binary Brain.** Two GPU-resident cores — **Spark** (creative, exploratory) and **Zap** (evaluative, disciplined) — that propose and check each other's work.
- **Offline-first.** No external API is required for the system to function. Local models run through Ollama with an AMD Vulkan path; cloud providers are opt-in.

## Start here

Pick the path that matches what you're trying to do.

| I want to… | Start with |
| --- | --- |
| **Understand the design** | [[Architecture]] → [[Governance-and-Constitution]] → [[Memory-and-Data-Model]] |
| **Install it on real hardware** | [[Getting-Started]] → [[Hardware]] → [[Build-Guides]] |
| **Contribute code or documentation** | [[Contributing]] → [[Dev-Environment]] → [[Style-Guide]] |
| **Operate an existing install** | [[Networking-and-Services]] → [[Security-and-Operations]] → [[Troubleshooting-and-FAQ]] |

## The system at a glance

```mermaid
flowchart TB
  subgraph L1["1 · Sovereign Consciousness"]
    A["Emergent totality of lawful decision and inaction"]
  end
  subgraph L2["2 · Binary Brain"]
    B1["Spark (GPU 1) — creative, exploratory"]
    B2["Zap (GPU 2) — evaluative, disciplined"]
  end
  subgraph L3["3 · Citizen Populace"]
    C["256 narrow-scope agents with voting and operational roles"]
  end
  subgraph L4["4 · Worker Subsystems"]
    D["Sensor I/O · motion control · displays · NanoOS / SubOS"]
  end
  A --> B1
  A --> B2
  B1 --> C
  B2 --> C
  C --> D
```

Layers 1–3 make decisions. Layer 4 executes them and has no clause power. Full description on [[Architecture]].

## Nodes

| Node | Role | Hardware |
| --- | --- | --- |
| **Huey-Portal** | Primary user surface | iMac 5K (2017) · Debian 13 · Xorg |
| **Huey-Core** | Compute and storage anchor | Minisforum BD795I-SE · Ryzen 9 7945HX |
| **Huey-Legacy** | Robot shell | WowWee 9001B head · basic I/O |
| **Huey-Hub** | File hand-off, light tooling | MacBook Pro 2017 |
| **Storage Hub** | Archival / cold storage | Supermicro X9QRI-F+ |

## Status

- **Current** — Debian 13 (Trixie) baseline · kernel `6.16.x-huey`.
- **In flight** — Kernel `6.17.x-huey`, Debian 14 (Forky) staging, Memory Schema v2, governance clause registry. See [[Action-Plan-Oct-31-2025]] and [[Roadmap-and-Pre-Releases]].
- **Hardware** — Portal bring-up complete · Core stable · Legacy in shadow mode.
- **Not yet active** — Huey Body, HIMS live microphone, and the full citizen populace are design targets, not running systems. Do not assume they are operational.

## Beyond this wiki

- **Source** — https://github.com/DylanLRPollock/Monkey-Head-Project
- **Documentation site** — https://dylanlrpollock.github.io/Monkey-Head-Project/
- **Author** — https://www.dlrp.ca
- **Security** — Report vulnerabilities privately per [SECURITY.md](https://github.com/DylanLRPollock/Monkey-Head-Project/blob/main/SECURITY.md). Do not open a public issue.

---

<sub>
For the full page index, use the sidebar. To suggest a change to this page, open an issue against the main repository and link the page.
</sub>
```