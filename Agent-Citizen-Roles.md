<html><head></head><body><h1>Agent &amp; Citizen Roles</h1>
<blockquote>
<p>[!NOTE]<br>
This page defines the role model for the <strong>Monkey-Head-Project (HueyOS)</strong>: the bicameral core (Spark and Zap), the 256-member citizen populace, and the worker subsystems that execute real-world work. It’s offline-first and bound by the constitution (clauses and quorum) with unified memory.</p>
</blockquote>
<p><strong>Project</strong> · Monkey-Head-Project (HueyOS)<br>
<strong>Status Date</strong> · 2025-10-25<br>
<strong>Related</strong> · [[Governance-and-Constitution]], [[Memory-Schema-v2]], [[Systemd-Units]], [[Security-and-Operations]]</p>
<hr>
<h2>1) Overview</h2>
<p>HueyOS separates “thinking,” “checking,” and “doing”:</p>
<ul>
<li>
<p><strong>Spark</strong> — creative planner. Generates proposals, plans, hypotheses.</p>
</li>
<li>
<p><strong>Zap</strong> — evaluator and safety core. Scores, constrains, and can veto.</p>
</li>
<li>
<p><strong>Citizens (up to 256)</strong> — narrow-scope agents (perception, navigation, dialogue, storage, etc.) that debate and vote.</p>
</li>
<li>
<p><strong>Workers</strong> — drivers and services (I/O, motion, audio, storage sync). No clause power; execute orders only.</p>
</li>
</ul>
<pre><code class="language-mermaid">flowchart TB
  S["Spark (plan and propose)"]
  Z["Zap (evaluate and enforce)"]
  C["Citizens (256 narrow-scope agents)"]
  W["Workers (I/O and motion subsystems)"]
  M["Unified Memory (SQLite + logs)"]
  S --&gt; C
  C --&gt; Z
  Z --&gt; C
  C --&gt; W
  S --&gt; M
  Z --&gt; M
  C --&gt; M
  W --&gt; M
</code></pre>
<p>Design goals:</p>
<ul>
<li>
<p><strong>Decentralize decision-making, unify memory.</strong></p>
</li>
<li>
<p>Clear role contracts (inputs/outputs, capabilities, limits).</p>
</li>
<li>
<p>Minimal external dependencies; run fully offline.</p>
</li>
</ul>
<hr>
<h2>2) Role taxonomy</h2>

Layer | Authority | Typical capabilities | Examples
-- | -- | -- | --
Spark | Drafts proposals; no direct act | Planning, multi-modal synthesis | Task planning, tool selection, dialogue intent
Zap | Scores, constrains, vetoes | Policy, safety, verification | Safety checks, cost bounds, ethics/clauses
Citizens | Debate & vote; propose & execute within scope | Domain decision-making | Perception, Navigation, Dialogue, Memory, Tooling
Workers | No vote; execute only | Hardware/IO, system services | Cameras, TTS, motor driver, storage sync


<p>R = Responsible, C = Consulted, I = Informed.</p>
<hr>
<h2>13) Defaults and guardrails</h2>
<ul>
<li>
<p>Max concurrent proposals in flight: <strong>3</strong> (drop oldest on overflow).</p>
</li>
<li>
<p>Hard execution window: <strong>30s</strong> unless extended by clause.</p>
</li>
<li>
<p>Any <strong>class A</strong> step must include a Zap-approved risk note in the event payload.</p>
</li>
<li>
<p>Workers must <strong>ignore</strong> orders missing an execution context (<code inline="">proposal_id</code>, quorum result, clause hash).</p>
</li>
</ul>
<hr>
<h2>14) Appendix — JSON Schema (fragment) for roles.yml</h2>
<pre><code class="language-json">{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["version", "spark", "zap", "citizens", "quorum"],
  "properties": {
    "version": {"type": "integer", "minimum": 1},
    "spark":  {"$ref": "#/$defs/role"},
    "zap":    {"$ref": "#/$defs/role"},
    "citizens": {"type": "array", "items": {"$ref": "#/$defs/role"}},
    "quorum": {
      "type": "object",
      "properties": {
        "weighting": {"type": "object", "additionalProperties": {"type": "integer"}},
        "rules": {"type": "array", "items": {"type": "object"}}
      }
    }
  },
  "$defs": {
    "role": {
      "type": "object",
      "required": ["id","name","scope","inputs","outputs","capabilities","safety_class"],
      "properties": {
        "id": {"type": "string"},
        "name": {"type": "string"},
        "version": {"type": "string"},
        "scope": {"type": "string"},
        "inputs": {"type": "array", "items": {"type": "string"}},
        "outputs": {"type": "array", "items": {"type": "string"}},
        "capabilities": {"type": "array", "items": {"type": "string"}},
        "constraints": {"type": "object"},
        "safety_class": {"enum": ["A","B","C"]},
        "resources": {"type": "object"},
        "logs": {"type": "object"}
      }
    }
  }
}
</code></pre>
<hr>
<p><strong>Next:</strong> wire this into your orchestrator’s bootstrap, add <code inline="">roles.yml</code> to the repo under <code inline="">huey/config/</code>, and run a quorum simulation to confirm ties, vetoes, and class-A paths behave as expected.</p></body></html>