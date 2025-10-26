<html><head></head><body><h1>Action Plan — Oct 31, 2025</h1>
<blockquote>
<p>[!NOTE]<br>
This is the authoritative execution plan for the <strong>Monkey-Head-Project (HueyOS)</strong> October 31, 2025 update window. It assumes Debian 13 “Trixie” baseline on amd64/UEFI with iMac 5K (Portal) and BD795I-SE (Core).</p>
</blockquote>
<p><strong>Status Date</strong> · 2025-10-25<br>
<strong>Window</strong> · 2025-10-31 (single-day, maintenance)<br>
<strong>Change Scope</strong> · Kernel 6.17.x adoption, Python 3.14 side-by-side, Forky (Debian 14) pathfinders (pinned), memory schema v2, governance registry seed, ops hardening</p>
<hr>
<h2>0) Preflight (T-1 to T-0)</h2>
<p><strong>P0 hard gates — do not proceed unless all pass.</strong></p>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>PF-01</strong> Confirm <strong>backups</strong> present and readable</p>
<ul>
<li>
<p><code inline="">~/huey/mem/</code> (DB and logs), <code inline="">/etc</code>, and current wiki export</p>
</li>
<li>
<p>Target: Storage Hub (X9QRI-F+) with date-stamped path</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>PF-02</strong> Record <strong>current versions</strong></p>
<ul>
<li>
<p>Kernel: <code inline="">uname -r</code></p>
</li>
<li>
<p>Python: <code inline="">python3 --version</code></p>
</li>
<li>
<p>Vulkan path: <code inline="">vulkaninfo | head -n 20</code> (optional)</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>PF-03</strong> Confirm <strong>console access</strong> (local keyboard/monitor) on Portal and Core</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>PF-04</strong> Ensure <strong>SSH keys-only</strong> auth works between nodes</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>PF-05</strong> Freeze <strong>non-essential cron/systemd timers</strong> during window</p>
</li>
</ul>
<p><strong>Snapshot script (reference)</strong></p>
<pre><code class="language-bash">set -euo pipefail
SNAP="/mnt/storage/huey-snapshots/$(date +%F)"
mkdir -p "$SNAP/etc" "$SNAP/huey-mem"
rsync -a --delete ~/huey/mem/ "$SNAP/huey-mem/"
rsync -a --delete /etc/ "$SNAP/etc/"
sha256sum $(find "$SNAP" -type f -maxdepth 2 -print) | tee "$SNAP/SHA256SUMS.txt"
</code></pre>
<hr>
<h2>1) System</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-01 — Kernel 6.17.x-huey (install, keep previous in GRUB)</strong></p>
<ul>
<li>
<p>Build or install signed <code inline="">.deb</code> packages; retain last-known-good entry</p>
</li>
<li>
<p>Post-install: <code inline="">sudo update-grub</code></p>
</li>
<li>
<p><strong>Verify:</strong> <code inline="">grep -E "amdgpu|EFI_STUB" /boot/config-$(uname -r) || true</code></p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-02 — Python 3.14 side-install at <code inline="">/opt/python-3.14</code></strong></p>
<ul>
<li>
<p>Keep system <code inline="">/usr/bin/python3</code> untouched</p>
</li>
<li>
<p>Recreate Huey venv against 3.14 when ready</p>
</li>
<li>
<p><strong>Verify:</strong> <code inline="">~/huey/.venv/bin/python -V</code> → <code inline="">Python 3.14.x</code></p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-03 — Forky pathfinders (Debian 14) sources (pinned)</strong></p>
<ul>
<li>
<p>Add <code inline="">forky.sources</code> (deb822) <strong>disabled by default</strong> or pinned lower than Trixie</p>
</li>
<li>
<p><strong>Verify:</strong> <code inline="">apt-cache policy | sed -n '1,120p'</code> shows correct pinning</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-04 — AMDGPU early KMS and visible boot logs on Portal</strong></p>
<ul>
<li>
<p>GRUB: keep <code inline="">loglevel=4 vga=normal</code> and confirm amdgpu KMS</p>
</li>
<li>
<p><strong>Verify:</strong> <code inline="">dmesg -T | grep -i amdgpu | head</code></p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-05 — Remove splash globally</strong></p>
<ul>
<li>
<p>Ensure no <code inline="">splash</code> in GRUB, Plymouth disabled where present</p>
</li>
<li>
<p><strong>Verify:</strong> next boot shows full kernel log scroll</p>
</li>
</ul>
</li>
</ul>
<p><strong>Kernel speedrun (reference)</strong></p>
<pre><code class="language-bash">cd ~/kernels &amp;&amp; mkdir -p src &amp;&amp; cd src
wget -O linux.tar.xz https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.17.5.tar.xz
tar -xf linux.tar.xz &amp;&amp; cd linux-6.17.5
cp -v /boot/config-$(uname -r) .config
yes "" | make olddefconfig
make -j"$(nproc)" bindeb-pkg
sudo dpkg -i ../linux-image-6.17*.deb ../linux-headers-6.17*.deb
sudo update-grub
</code></pre>
<hr>
<h2>2) Memory and Governance</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-10 — SQLite schema v2 migration</strong></p>
<ul>
<li>
<p>Tables: <code inline="">events</code>, <code inline="">facts</code>, <code inline="">artifacts</code> (+ indices)</p>
</li>
<li>
<p><strong>Plan:</strong> create v2 tables → migrate data → atomically swap</p>
</li>
<li>
<p><strong>Verify:</strong> <code inline="">pragma integrity_check;</code> returns <code inline="">ok</code></p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-11 — Daily signed snapshots on Storage Hub</strong></p>
<ul>
<li>
<p>Install timer/service or cron job; include <code inline="">SHA256SUMS.txt</code></p>
</li>
<li>
<p><strong>Verify:</strong> snapshot appears with current date and signed manifest</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-12 — Clause registry seed with stable IDs and hashes</strong></p>
<ul>
<li>
<p><code inline="">~/huey/config/clauses.yml</code> (append-only)</p>
</li>
<li>
<p><strong>Verify:</strong> file exists; IDs unique; SHA-256 populated</p>
</li>
</ul>
</li>
</ul>
<p><strong>Schema v2 DDL (canonical)</strong></p>
<pre><code class="language-sql">CREATE TABLE IF NOT EXISTS events(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts TEXT NOT NULL, actor TEXT NOT NULL, action TEXT NOT NULL,
  payload_json TEXT NOT NULL, sha256 TEXT);
CREATE INDEX IF NOT EXISTS idx_events_ts ON events(ts);
CREATE TABLE IF NOT EXISTS facts(
  key TEXT NOT NULL, value TEXT NOT NULL, ts TEXT NOT NULL,
  PRIMARY KEY(key, ts));
CREATE TABLE IF NOT EXISTS artifacts(
  id INTEGER PRIMARY KEY AUTOINCREMENT, path TEXT NOT NULL,
  sha256 TEXT NOT NULL, ts TEXT NOT NULL, event_id INTEGER,
  FOREIGN KEY(event_id) REFERENCES events(id));
CREATE INDEX IF NOT EXISTS idx_artifacts_sha ON artifacts(sha256);
</code></pre>
<hr>
<h2>3) LLM and Agents</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-20 — Validate AMD Vulkan path (Ollama)</strong></p>
<ul>
<li>
<p>Environment:<br>
<code inline="">export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json</code><br>
<code inline="">export OLLAMA_LLM_LIBRARY=vulkan</code></p>
</li>
<li>
<p><strong>Verify:</strong> <code inline="">vulkaninfo | grep -E 'GPU|driver'</code> shows RADV path</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-21 — Model manifest pinned</strong></p>
<ul>
<li>
<p><code inline="">~/huey/models/manifest.json</code> with names, paths, SHA-256</p>
</li>
<li>
<p><strong>Verify:</strong> checksum pass on launch</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-22 — Separate Spark and Zap processes with distinct logs</strong></p>
<ul>
<li>
<p>Log files: <code inline="">~/huey/logs/spark-*.log</code>, <code inline="">~/huey/logs/zap-*.log</code></p>
</li>
<li>
<p><strong>Verify:</strong> both emit heartbeat lines on start</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>4) Operations</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-30 — SSH keys-only enforced</strong></p>
<ul>
<li>
<p><code inline="">/etc/ssh/sshd_config.d/000-huey.conf</code>: <code inline="">PasswordAuthentication no</code></p>
</li>
<li>
<p><strong>Verify:</strong> password login fails; key login passes</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-31 — VNC bound to localhost + SSH tunnel</strong></p>
<ul>
<li>
<p>VNC server: <code inline="">127.0.0.1:1995</code>, security <code inline="">None</code> (tunnel only)</p>
</li>
<li>
<p><strong>Verify:</strong> remote connections only succeed via SSH port-forward</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-32 — Storage Hub RAID and NVMe notes updated</strong></p>
<ul>
<li>
<p>Document layout; scrub cadence; clear stale MD superblocks where needed</p>
</li>
<li>
<p><strong>Verify:</strong> <code inline="">mdadm --detail</code> or <code inline="">zpool status</code> clean (if used)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>5) Publishing</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>OCT31-40 — Export wiki artifacts</strong></p>
<ul>
<li>
<p>ZIP, single-file MD, single-file TXT from current wiki</p>
</li>
<li>
<p><strong>Verify:</strong> links resolve; Mermaid diagrams render on GitHub</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Execution Stages (dependency shape)</h2>
<pre><code class="language-mermaid">flowchart TD
  P["Preflight complete"]
  S["System updated (Kernel and Python)"]
  M["Memory schema v2 and snapshots live"]
  A["Agents online (Spark and Zap)"]
  O["Ops hardened (SSH and VNC)"]
  D["Docs exported"]
  P --&gt; S --&gt; M --&gt; A --&gt; O --&gt; D
</code></pre>
<hr>
<h2>Verification Playbook (quick hits)</h2>
<p><strong>Kernel</strong></p>
<pre><code class="language-bash">uname -r | grep 6.17
journalctl -b | sed -n '1,120p' | grep -i amdgpu | head
</code></pre>
<p><strong>Python / venv</strong></p>
<pre><code class="language-bash">~/huey/.venv/bin/python -V
~/huey/.venv/bin/python -c "import sqlite3,sys; print(sys.version); sqlite3.connect(':memory:').execute('select 1')"
</code></pre>
<p><strong>Memory</strong></p>
<pre><code class="language-bash">sqlite3 ~/huey/mem/sqlite/huey.db 'pragma integrity_check;'
test -f ~/huey/mem/logs/$(date +%F).log || touch ~/huey/mem/logs/$(date +%F).log
</code></pre>
<p><strong>Vulkan</strong></p>
<pre><code class="language-bash">vulkaninfo 2&gt;/dev/null | grep -E 'GPU|driver' | head -n 5
</code></pre>
<p><strong>SSH / VNC</strong></p>
<ul>
<li>
<p>Attempt password login (expect <strong>failure</strong>)</p>
</li>
<li>
<p>Tunnel and connect VNC to <code inline="">127.0.0.1:1995</code> (expect <strong>success</strong>)</p>
</li>
</ul>
<hr>
<h2>Rollback Plan (fast and boring)</h2>
<ul>
<li>
<p><strong>Kernel:</strong> Select previous entry in GRUB (<code inline="">Advanced options</code>) → confirm <code inline="">uname -r</code> back to known-good.</p>
</li>
<li>
<p><strong>Python:</strong> Point venv back to system Python (<code inline="">python3 -m venv --upgrade ~/huey/.venv</code>) and reinstall pins.</p>
</li>
<li>
<p><strong>Forky pathfinders:</strong> Disable the <code inline="">forky.sources</code> file or raise Trixie pins to supersede.</p>
</li>
<li>
<p><strong>Memory v2:</strong> Repoint to pre-migration DB snapshot and restore from <code inline="">SNAP/SHA256SUMS.txt</code> verified tree.</p>
</li>
<li>
<p><strong>Agents:</strong> Stop services, clear new logs, restart with previous configs.</p>
</li>
</ul>
<hr>
<h2>Risk Register (trimmed)</h2>

ID | Risk | Impact | Likelihood | Mitigation
-- | -- | -- | -- | --
R-01 | Kernel 6.17 regression on Portal GPU | Med | Low | Keep previous kernel; local console ready
R-02 | Python 3.14 wheels missing | Med | Med | Build from source in venv; keep 3.12 venv as fallback
R-03 | Forky package drift | High | Low | Pins and disabled sources by default
R-04 | Schema migration error | High | Low | Full snapshot and atomic swap; integrity check gating


<hr>
<h2>Closeout Criteria</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> All <strong>OCT31-</strong> tasks checked and verified</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Last boot uses <strong>6.17.x-huey</strong>, amdgpu early KMS confirmed</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">~/huey/.venv</code> on <strong>Python 3.14.x</strong></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Memory schema v2 in place; snapshots scheduled and present</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Spark and Zap processes running with distinct logs</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> SSH keys-only confirmed; VNC locked to localhost and usable over tunnel</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Wiki exported; diagrams render on GitHub; no broken links</p>
</li>
</ul>
<hr>
<h3>Appendix A — Systemd user unit for Huey</h3>
<pre><code class="language-ini"># ~/.config/systemd/user/huey.service
[Unit]
Description=HueyOS Orchestrator
After=default.target
[Service]
Type=simple
Environment=HUEY_CONFIG=%h/huey/config/huey.toml
ExecStart=%h/huey/bin/huey-run
Restart=on-failure
RestartSec=2
[Install]
WantedBy=default.target
</code></pre>
<h3>Appendix B — Example clause registry seed</h3>
<pre><code class="language-yaml">version: 1
clauses:
  - id: CL-0001
    title: "Safety: Hard E-Stop"
    text: "Any subsystem may request an immediate hard stop; override requires physical interlock."
    sha256: "&lt;fill&gt;"
  - id: CL-0100
    title: "Memory Integrity"
    text: "Decisions must record inputs, outputs, and content digests; logs are append-only."
    sha256: "&lt;fill&gt;"
</code></pre>
<hr>
<p><strong>End of plan</strong>.</p></body></html>