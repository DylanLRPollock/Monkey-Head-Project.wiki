<html><head></head><body><h1>Governance &amp; Constitution</h1>
<blockquote>
<p>[!NOTE]<br>
This page defines how HueyOS makes and records decisions. It lays out the constitution (clauses, quorum rules), who has what powers (Spark, Zap, Citizens, Workers), and how proposals become actions. It is <strong>offline-first</strong> and assumes <strong>unified memory</strong> per [[Memory-Schema-v2|Memory Schema v2]].</p>
</blockquote>
<p><strong>Project</strong> · Monkey-Head-Project (HueyOS)<br>
<strong>Status Date</strong> · 2025-10-25<br>
<strong>Related</strong> · [[Agent-Citizen-Roles]], [[Governance-Clauses-Registry]], [[Memory-and-Data-Model]], [[Backups-and-Snapshots]], [[Security-and-Operations]]</p>
<hr>
<h2>1) Principles</h2>
<ol>
<li>
<p><strong>Decentralize decision-making, unify memory.</strong><br>
Power is distributed; the record of truth is singular (<code inline="">events</code>, <code inline="">facts</code>, <code inline="">artifacts</code>).</p>
</li>
<li>
<p><strong>Governed, not merely programmed.</strong><br>
Every action traces to a clause and a quorum rule; changes to law are explicit amendments.</p>
</li>
<li>
<p><strong>Safety first, reversibility second, convenience third.</strong><br>
Class-A actions require super-majority and Zap greenlight; every change is recoverable from snapshots.</p>
</li>
<li>
<p><strong>Human-readable by default.</strong><br>
All decisions produce auditable text logs alongside machine records.</p>
</li>
<li>
<p><strong>Offline-first.</strong><br>
No decision depends on an external API being reachable.</p>
</li>
</ol>
<hr>
<h2>2) Roles and powers (constitutional)</h2>

Body | Powers | Limits
-- | -- | --
Spark | Drafts proposals and plans; may propose clause changes | No unilateral execution; cannot override Zap veto
Zap | Evaluates risk and policy; can veto; gatekeeper for Class-A | No vote weight in quorum; must justify veto with clause citation
Citizens (up to 256) | Debate, vote, and execute within narrow scopes | Vote weight defaults to 1; bound to declared capabilities
Workers | Execute approved steps; produce artifacts/logs | No vote; must ignore orders missing quorum context


<p>Workers must <strong>refuse</strong> any Class-A order lacking a quorum record and Zap approval.</p>
<hr>
<h2>6) Records and audits</h2>
<ul>
<li>
<p><strong>Events</strong> — immutable decisions/actions with timestamps and payloads.</p>
</li>
<li>
<p><strong>Facts</strong> — time-versioned state; current values derived by latest <code inline="">key, ts</code>.</p>
</li>
<li>
<p><strong>Artifacts</strong> — files/blobs with SHA-256; linked back to <code inline="">events.id</code>.</p>
</li>
</ul>
<p>DDL lives in [[Memory-Schema-v2]]. Daily signed snapshots per [[Backups-and-Snapshots]].</p>
<p><strong>Audit trail completeness</strong> requires: proposal → votes → (optional) veto → quorum evaluation → execute → artifacts → post-mortem fact updates.</p>
<hr>
<h2>7) Amendment process</h2>
<ol>
<li>
<p><strong>Draft change</strong> — Spark proposes <code inline="">events/proposal/constitution</code> referencing affected clause IDs.</p>
</li>
<li>
<p><strong>Public text</strong> — Full clause text and rationale included in payload; <strong>new IDs</strong> will be minted.</p>
</li>
<li>
<p><strong>Review</strong> — Citizens debate; Zap checks policy conflicts.</p>
</li>
<li>
<p><strong>Vote</strong> — Super-majority required for any change to governance or safety.</p>
</li>
<li>
<p><strong>Adopt</strong> — Append new clause(s) to <code inline="">clauses.yml</code>; prior IDs remain, marked superseded.</p>
</li>
<li>
<p><strong>Snapshot</strong> — Sign and store updated registry with <code inline="">SHA256SUMS.txt</code>.</p>
</li>
</ol>
<p>Amendments never rewrite existing clause text.</p>
<hr>
<h2>8) Emergency powers</h2>
<ul>
<li>
<p><strong>Hard E-Stop (CL-0001):</strong> Any subsystem may trigger; workers must halt immediately.</p>
</li>
<li>
<p><strong>Incident freeze:</strong> Zap can freeze non-essential actions for <code inline="">freeze_ttl</code> while investigation proceeds.</p>
</li>
<li>
<p><strong>Post-incident review:</strong> mandatory <code inline="">events/postmortem</code> with contributing factors and corrective actions.</p>
</li>
</ul>
<hr>
<h2>9) Enforcement and appeals</h2>
<ul>
<li>
<p><strong>Zap veto</strong> requires clause citation and a short human-readable reason.</p>
</li>
<li>
<p><strong>Appeal</strong> is a new proposal referencing the veto; requires new evidence or altered plan.</p>
</li>
<li>
<p><strong>Abuse control:</strong> three consecutive unjustified vetoes trigger a <strong>review proposal</strong> on Zap’s constraints (still cannot disable Zap).</p>
</li>
</ul>
<hr>
<h2>10) Implementation references</h2>
<h3>10.1 Message types (canonical)</h3>
<p><strong>Proposal</strong></p>
<pre><code class="language-json">{
  "type": "events/proposal",
  "ts": "2025-10-31T12:00:00Z",
  "actor": "spark",
  "class": "A",
  "title": "Navigate to lab bench and greet",
  "plan": [
    {"do": "path.plan", "args": {"goal": "bench_A"}},
    {"do": "motor.command", "args": {"trajectory_ref": "traj-abc"}},
    {"do": "chat.reply", "args": {"text": "Hello Dylan, ready to begin."}}
  ],
  "clauses": ["CL-0001","CL-0100"]
}
</code></pre>
<p><strong>Vote</strong></p>
<pre><code class="language-json">{ "type": "events/vote", "ts": "2025-10-31T12:00:07Z", "actor": "c010", "proposal_id": "prop-...", "vote": "yes", "weight": 1 }
</code></pre>
<p><strong>Veto</strong></p>
<pre><code class="language-json">{ "type": "events/veto", "ts": "2025-10-31T12:00:08Z", "actor": "zap", "proposal_id": "prop-...", "clause": "CL-0001", "reason": "Obstacle map uncertainty above threshold" }
</code></pre>
<p><strong>Execute</strong></p>
<pre><code class="language-json">{ "type": "events/execute", "ts": "2025-10-31T12:00:10Z", "actor": "c010", "proposal_id": "prop-...", "step": {"do": "motor.command", "args": {"trajectory_ref": "traj-abc"}}, "quorum": {"rule": "Q-DEFAULT", "ayes": 14, "nays": 3} }
</code></pre>
<h3>10.2 Minimal validator (pseudo)</h3>
<ul>
<li>
<p>A proposal must:</p>
<ul>
<li>
<p>include <code inline="">class</code>, <code inline="">plan[]</code>, and <code inline="">clauses[]</code> (IDs must exist)</p>
</li>
<li>
<p>reference only <strong>allowed</strong> capabilities for its actor</p>
</li>
</ul>
</li>
<li>
<p>An execution must:</p>
<ul>
<li>
<p>reference a <strong>passing quorum</strong> event and (for Class-A) a <strong>Zap-greenlight</strong> record</p>
</li>
<li>
<p>include <code inline="">proposal_id</code> and step <code inline="">do</code> verb permitted by capabilities map</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>11) Operational settings (defaults)</h2>
<pre><code class="language-yaml">governance:
  heartbeat_sec: 2
  proposal_ttl_sec: 15
  vote_ttl_sec: 10
  execute_ttl_sec: 30
  tie_break: "zap_lowest_risk"
  class_a_requires: ["super_majority", "zap_greenlight"]
  storage:
    registry:  "~/huey/config/clauses.yml"
    quorum:    "~/huey/config/quorum.yml"
    caps:      "~/huey/config/capabilities.toml"
</code></pre>
<hr>
<h2>12) Compliance checks (runbook)</h2>
<ol>
<li>
<p><strong>Registry integrity</strong> — <code inline="">sha256sum</code> of <code inline="">clauses.yml</code> matches snapshot manifest.</p>
</li>
<li>
<p><strong>Quorum sanity</strong> — every <code inline="">events/execute</code> within last N hours maps to a passing quorum event.</p>
</li>
<li>
<p><strong>Zap justification</strong> — each veto has a non-empty <code inline="">reason</code> and a valid clause ID.</p>
</li>
<li>
<p><strong>Worker discipline</strong> — no execution without quorum context (scan logs for violations).</p>
</li>
<li>
<p><strong>Snapshot presence</strong> — daily snapshots exist per [[Backups-and-Snapshots]].</p>
</li>
</ol>
<hr>
<h2>13) Example: Class-A motion near people</h2>
<ol>
<li>
<p>Spark proposes Class-A motion plan citing <strong>CL-0001</strong> and <strong>CL-0100</strong>.</p>
</li>
<li>
<p>Citizens vote; Navigation and Perception weigh in.</p>
</li>
<li>
<p>Zap verifies risk envelope; either approves or vetoes with reason.</p>
</li>
<li>
<p>If approved and super-majority reached, Workers execute motor commands.</p>
</li>
<li>
<p>Artifacts (telemetry, video, logs) and hashes persisted; facts updated with final pose.</p>
</li>
<li>
<p>Post-mortem note added (<code inline="">events/postmortem</code>) with summary and any follow-ups.</p>
</li>
</ol>
<hr>
<h2>14) Change control and releases</h2>
<ul>
<li>
<p>Governance changes are bundled in releases (see [[Release-Process]]) with explicit <strong>“Gov:”</strong> changelog entries.</p>
</li>
<li>
<p>Each release carries the clause registry, quorum rules, and capability map versions.</p>
</li>
<li>
<p>CI can run a governance linter to prevent pushing inconsistent registries.</p>
</li>
</ul>
<hr>
<h2>15) Security notes</h2>
<ul>
<li>
<p>Store governance files as <strong>read-only</strong> for non-owners; changes require signed commits.</p>
</li>
<li>
<p>All decisions are linked to identities (Spark/Zap/cNNN) and traced to a stable clause set.</p>
</li>
<li>
<p>Workers must sandbox IO and ignore orders that cross capability boundaries.</p>
</li>
<li>
<p>See [[Security-and-Operations]] for SSH hardening and key management.</p>
</li>
</ul>
<hr>
<h3>Appendix A — Constitution header (machine-readable)</h3>
<pre><code class="language-yaml">constitution:
  id: "HueyOS-Const-v1"
  effective: "2025-10-31"
  principles:
    - decentralize_decision_unify_memory
    - governed_not_programmed
    - safety_then_reversibility
    - human_readable_by_default
    - offline_first
  registries:
    clauses: "clauses.yml#sha256=&lt;fill&gt;"
    quorum: "quorum.yml#sha256=&lt;fill&gt;"
    capabilities: "capabilities.toml#sha256=&lt;fill&gt;"
</code></pre>
<h3>Appendix B — Hashing utility (bash)</h3>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail
file="$1"
sha256sum "$file" | awk '{print $1}'
</code></pre>
<hr>
<p><strong>Cross-references:</strong><br>
For concrete role contracts and examples, see [[Agent-Citizen-Roles]]. For migration tasks tied to the October 31 update, see [[Action-Plan-Oct-31-2025]]. For the storage schema behind the audit trail, see [[Memory-Schema-v2]].</p></body></html>