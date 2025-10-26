<html><head></head><body><h1>Home</h1>
<p><strong>Project:</strong> Monkey‑Head‑Project (HueyOS)<br>
<strong>Author:</strong> Dylan L. R. Pollock<br>
<strong>Official site:</strong> <a href="https://www.dlrp.ca/">https://www.dlrp.ca</a><br>
<strong>License:</strong> Code: GPL‑3.0 • Docs/Media: CC‑BY‑SA‑4.0<br>
<strong>Status Date:</strong> 2025‑10‑25</p>
<blockquote>
<p>HueyOS is a modular AI/OS for robotics that blends retro‑computing aesthetics with modern Linux, clustered compute, and a constitutional governance model (<strong>Cloud Pyramid</strong>). The system prefers offline operation with optional API use, emphasizes lifelong learning, and keeps <strong>governance decentralized</strong> while <strong>memory stays unified</strong>.</p>
</blockquote>
<blockquote>
<p>[!NOTE]<br>
<strong>Heads‑up:</strong> A major software update lands <strong>October 31, 2025</strong> (kernel jump to 6.17.x, Python 3.14, Debian Forky pathfinders, memory stack, governance refinements). Track [[Action Plan — Oct 31, 2025]].</p>
</blockquote>
<ul>
<li>
<p>[[Getting Started]]</p>
</li>
<li>
<p>[[Architecture]]</p>
</li>
<li>
<p>[[Hardware]]</p>
</li>
<li>
<p>[[Software Stack]]</p>
</li>
<li>
<p>[[Build Guides]]</p>
</li>
<li>
<p>[[Governance &amp; Constitution]]</p>
</li>
<li>
<p>[[Memory &amp; Data Model]]</p>
</li>
<li>
<p>[[Remote Access (VNC/SSH)]]</p>
</li>
<li>
<p>[[Action Plan — Oct 31, 2025]]</p>
</li>
<li>
<p>[[Roadmap &amp; Pre‑Releases]]</p>
</li>
<li>
<p>[[Contributing]]</p>
</li>
<li>
<p>[[Troubleshooting &amp; FAQ]]</p>
</li>
<li>
<p>[[Glossary]]</p>
</li>
<li>
<p>[[Page Templates]]</p>
</li>
<li>
<p>[[Publishing Kit]]</p>
</li>
</ul>
<hr>
<h1>_Sidebar</h1>
<ul>
<li>
<p><strong>Home</strong></p>
</li>
<li>
<p><strong>Setup</strong></p>
<ul>
<li>
<p>[[Getting Started]]</p>
</li>
<li>
<p>[[Software Stack]]</p>
</li>
<li>
<p>[[Build Guides]]</p>
</li>
</ul>
</li>
<li>
<p><strong>Design</strong></p>
<ul>
<li>
<p>[[Architecture]]</p>
</li>
<li>
<p>[[Governance &amp; Constitution]]</p>
</li>
<li>
<p>[[Memory &amp; Data Model]]</p>
</li>
</ul>
</li>
<li>
<p><strong>Hardware</strong></p>
<ul>
<li>
<p>[[Hardware]]</p>
</li>
<li>
<p>[[Remote Access (VNC/SSH)]]</p>
</li>
</ul>
</li>
<li>
<p><strong>Project</strong></p>
<ul>
<li>
<p>[[Action Plan — Oct 31, 2025]]</p>
</li>
<li>
<p>[[Roadmap &amp; Pre‑Releases]]</p>
</li>
<li>
<p>[[Contributing]]</p>
</li>
<li>
<p>[[Troubleshooting &amp; FAQ]]</p>
</li>
<li>
<p>[[Glossary]]</p>
</li>
<li>
<p>[[Page Templates]]</p>
</li>
<li>
<p>[[Publishing Kit]]</p>
</li>
</ul>
</li>
</ul>
<hr>
<h1>_Footer</h1>
<p>© Dylan L. R. Pollock. Code under GPL‑3.0; docs/media under CC‑BY‑SA‑4.0.<br>
<strong>Last updated:</strong> 2025‑10‑25.<br>
Found an issue? Open one in the main repo and link the affected wiki page.</p>
<hr>
<h1>Getting Started</h1>
<h2>Supported Targets (current focus)</h2>
<ul>
<li>
<p><strong>Debian 13 (Trixie)</strong> — baseline; UEFI‑only; amd64.</p>
</li>
<li>
<p><strong>Debian 14 (Forky)</strong> — staged adoption for Oct‑31 update.</p>
</li>
<li>
<p><strong>Linux Kernels:</strong> 6.16.x‑huey (current), 6.17.x‑huey (incoming).</p>
</li>
</ul>
<h2>Minimal Install</h2>
<ol>
<li>
<p>Install Debian (UEFI, amd64). Choose <strong>GNOME on Xorg</strong> for iMac 5K targets.</p>
</li>
<li>
<p>Enable non‑free firmware (Realtek, Intel, etc.).</p>
</li>
<li>
<p>Create user <code inline="">dlrp</code> (or custom) and enable sudo.</p>
</li>
<li>
<p>Network: prefer <strong>bonded Ethernet</strong> → Wi‑Fi as fallback.</p>
</li>
<li>
<p>Post‑install: <code inline="">apt update &amp;&amp; apt full-upgrade</code>.</p>
</li>
</ol>
<blockquote>
<p>[!TIP]<br>
For reproducibility, snapshot <code inline="">/etc/</code> and <code inline="">/boot/</code> after first login.</p>
</blockquote>
<h2>Core Packages (baseline)</h2>
<pre><code class="language-bash">sudo apt install -y build-essential bc bison flex libelf-dev libssl-dev \
  libncurses-dev dwarves pahole rsync xz-utils cpio kmod python3 \
  git wget curl ca-certificates gnupg debian-goodies \
  firmware-linux firmware-misc-nonfree firmware-iwlwifi firmware-realtek
</code></pre>
<h2>Optional Userland</h2>
<ul>
<li>
<p><strong>Ollama</strong> (local LLMs; Vulkan/ROCm as available)</p>
</li>
<li>
<p><strong>PyGPT-net</strong> (agent runner)</p>
</li>
<li>
<p><strong>Microsoft Edge (Beta)</strong> for dev/test</p>
</li>
</ul>
<blockquote>
<p>See [[Build Guides]] for signed repo keys and signature‑policy troubleshooting.</p>
</blockquote>
<hr>
<h1>Architecture</h1>
<p>Huey’s architecture is a layered federation aligning compute, memory, and governance.</p>
<pre><code class="language-mermaid">flowchart TB
  A[Huey — Sovereign Consciousness]:::c1
  B1[Spark
Creative / GPU‑1]:::c2
  B2[Zap
Evaluative / GPU‑2]:::c3
  C[Citizen Populace
256 agents (128/128)]:::c4
  D[Worker Subsystems
NanoOS/SubOS, IO]:::c5
  A --&gt; B1
  A --&gt; B2
  B1 --&gt; C
  B2 --&gt; C
  C --&gt; D
  classDef c1 fill:#111,stroke:#5cf,stroke-width:1px,color:#fff
  classDef c2 fill:#0b3,stroke:#0b3,color:#fff
  classDef c3 fill:#b30,stroke:#b30,color:#fff
  classDef c4 fill:#333,stroke:#999,color:#fff
  classDef c5 fill:#222,stroke:#666,color:#fff
</code></pre>
<h2>Layers</h2>
<ol>
<li>
<p><strong>Huey as Sovereign Consciousness</strong> — emergent, lawful decision + inaction boundary.</p>
</li>
<li>
<p><strong>Binary Brain</strong> — <em>Spark</em> (creative, GPU‑1) and <em>Zap</em> (evaluative, GPU‑2) form a bicameral AI core.</p>
</li>
<li>
<p><strong>Citizen Populace</strong> — 256 AI instances (128 per core) as civic units with voting/operational roles.</p>
</li>
<li>
<p><strong>Worker Subsystems</strong> — NanoOS/SubOS services for sensors, limbs, and IO without clause power.</p>
</li>
</ol>
<h2>Principles</h2>
<ul>
<li>
<p><strong>Decentralized governance, unified memory.</strong></p>
</li>
<li>
<p>Offline‑first; API‑capable.</p>
</li>
<li>
<p>Traceable action history; reproducible system state.</p>
</li>
<li>
<p>Clear separation: governance vs. actuation; data vs. policy.</p>
</li>
</ul>
<blockquote>
<p>[!IMPORTANT]<br>
Decisions and <strong>inactions</strong> both carry provenance and must be logged.</p>
</blockquote>
<hr>
<h1>Hardware</h1>
<h2>Node Roster</h2>

Node | Role | Key Specs | Status
-- | -- | -- | --
Huey Prime | Orchestration hub | Thermaltake ATX case; ITX BD795I‑SE (Ryzen 9 7945HX); DDR5‑5200; dual Intel Optane M10 16 GB NVMe; GPU: RX 5500 XT 8 GB → MI50 planned | Active
Huey‑Legacy (Shell) | On hold; file hub candidate | Supermicro X9QRI‑F+ quad‑Xeon; 10 GbE NIC; GPUs; RAID SSDs | Paused
Huey‑Portal | Universal display/control | iMac 5K (2017), 48 GB RAM, Debian Trixie, GNOME/Xorg | Active
Huey‑Portable | Portable node (LTE) | ASUS BR1100FKA 11.6", N4500/4 GB/LTE, Debian Trixie | Active
Huey‑Hub | File hand‑off | 2017 MacBook Pro (Win10 bare‑metal) + WD MyBook Duo ~10 TB mirror | Active


<h3>Remote Intent &amp; Action</h3>
<ul>
<li>
<p><strong>RF Remote (IC2262/2272)</strong> → <strong>Arduino UNO</strong> (USB symbolic intents: LISTEN, VOTE:YES/NO).</p>
</li>
<li>
<p><strong>Arduino Mega 2560</strong> → motors/sensors (PWM/I²C).</p>
</li>
<li>
<p><strong>Arduino Nanos</strong> → localized LED/analog/PWM conditioning.</p>
</li>
</ul>
<h3>Display</h3>
<ul>
<li>
<p>iMac 5K (Portal) + 27" Samsung C27F396 portrait (torso). Future: <strong>Neo C128</strong> board for VIC‑II/SID.</p>
</li>
</ul>
<h3>Network</h3>
<ul>
<li>
<p>Router: ASUS GT‑AC5300 (link aggregation). Preferred: bonded Ethernet; Wi‑Fi fallback.</p>
</li>
</ul>
<hr>
<h1>Software Stack</h1>
<ul>
<li>
<p><strong>OS:</strong> Debian 13 (Trixie) → <strong>Debian 14 (Forky)</strong> adoption begins Oct‑31.</p>
</li>
<li>
<p><strong>Kernel:</strong> 6.16.x‑huey → <strong>6.17.x‑huey</strong> (custom; perf‑oriented; targeted drivers).</p>
</li>
<li>
<p><strong>AI:</strong> Ollama (local LLMs; Mistral‑7B quant), PyGPT‑net agents; Whisper STT; TTS module.</p>
</li>
<li>
<p><strong>UI:</strong> Minimalist green‑on‑black; two‑pane logic (conscious voice vs verbose logs).</p>
</li>
<li>
<p><strong>Memory:</strong> JSON logs + SQLite; unified store; long‑term persistence.</p>
</li>
<li>
<p><strong>Security:</strong> SSH keys; optional default lab key (rotatable); fallback <strong>LIVE</strong> USB.</p>
</li>
</ul>
<h3>Folder Conventions</h3>
<pre><code class="language-text">/huey/
  bin/           # launchers + maintenance scripts
  kernels/       # packaged kernels, configs, build logs
  memory/        # sqlite, json logs, vectors (later)
  services/      # systemd units, timers
  ui/            # themes, boot assets, display scripts
  docs/          # project docs (this wiki mirrors)
</code></pre>
<hr>
<h1>Build Guides</h1>
<h2>Kernel 6.17.x‑huey (generic; adjust per target)</h2>
<pre><code class="language-bash"># deps (see Getting Started for base set)
sudo apt install -y fakeroot kmod pahole flex bison libelf-dev libssl-dev \
  libncurses-dev bc rsync xz-utils cpio python3

# source (example)
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.17.5.tar.xz
 tar -xf linux-6.17.5.tar.xz &amp;&amp; cd linux-6.17.5

# seed config from running kernel, then refresh
cp -v /boot/config-$(uname -r) .config
yes "" | make olddefconfig

# huey perf toggles (examples; tune per target)
./scripts/config --disable DEBUG_INFO --disable DEBUG_INFO_BTF \
  --disable KASAN --disable UBSAN --disable KCOV --disable FUNCTION_TRACER \
  --enable ZSTD --enable RD_ZSTD --enable EFI --enable EFI_STUB --enable EFI_VARS

# build Debian packages
make -j$(nproc) bindeb-pkg

# install
sudo dpkg -i ../linux-image-6.17.5-*.deb ../linux-headers-6.17.5-*.deb
sudo update-initramfs -c -k 6.17.5
sudo update-grub
</code></pre>
<h3>iMac 5K (2017) notes</h3>
<ul>
<li>
<p><strong>GNOME on Xorg</strong> recommended.</p>
</li>
<li>
<p>Force display mode via kernel cmdline if needed (HDMI‑A‑1 1080p60 while booting).</p>
</li>
<li>
<p>Audio: prefer PipeWire; set default sink on boot.</p>
</li>
</ul>
<pre><code class="language-bash"># set default HDA PCH sink after login
mkdir -p ~/.local/bin
cat &gt; ~/.local/bin/set-default-sink.sh &lt;&lt;'EOF'
#!/usr/bin/env bash
sleep 3
SINK=$(pactl list short sinks | awk '/pci-0000_00_1f\.3.*analog/ {print $1; exit}')
[ -n "$SINK" ] &amp;&amp; pactl set-default-sink "$SINK" &amp;&amp; pactl set-sink-mute "$SINK" 0 &amp;&amp; pactl set-sink-volume "$SINK" 60%
EOF
chmod +x ~/.local/bin/set-default-sink.sh
</code></pre>
<h2>Remove Splash / Show Boot Logs</h2>
<pre><code class="language-bash">sudo sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT=.*/GRUB_CMDLINE_LINUX_DEFAULT="loglevel=4 systemd.show_status=1"/' /etc/default/grub
sudo update-grub
</code></pre>
<h2>Microsoft Edge (Beta) repo key (sqv policy compliant)</h2>
<pre><code class="language-bash">sudo install -d -m0755 /etc/apt/keyrings
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | \
  gpg --dearmor | sudo tee /etc/apt/keyrings/microsoft.gpg &gt;/dev/null

echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/microsoft.gpg] \
https://packages.microsoft.com/repos/edge stable main" | \
  sudo tee /etc/apt/sources.list.d/microsoft-edge.list &gt;/dev/null

sudo apt update
</code></pre>
<h2>RAID Superblock Cleanup (when reverting experiments)</h2>
<pre><code class="language-bash">cat /proc/mdstat
sudo mdadm --detail --scan
lsblk -o NAME,TYPE,SIZE,MOUNTPOINTS

# stop any auto-assembled arrays
sudo mdadm --stop --scan || true

# find and remove stale superblocks (replace partitions with actual ones)
sudo mdadm --examine /dev/nvme0n1p3 &amp;&amp; sudo mdadm --zero-superblock /dev/nvme0n1p3
sudo mdadm --examine /dev/mmcblk0p3 &amp;&amp; sudo mdadm --zero-superblock /dev/mmcblk0p3

echo 'AUTO -all' | sudo tee /etc/mdadm/mdadm.conf
sudo update-initramfs -u
</code></pre>
<h2>Ollama on AMD (force RADV/Vulkan)</h2>
<pre><code class="language-bash">export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json
export OLLAMA_LLM_LIBRARY=vulkan
export VK_LOADER_DEBUG=all
export OLLAMA_DEBUG=1
ollama serve
</code></pre>
<h2>Huey‑Portable: Default Deep Sleep</h2>
<pre><code class="language-bash">echo 'MEM_SLEEP_DEFAULT=deep' | sudo tee /etc/default/mem-sleep &gt;/dev/null
sudo tee /usr/local/sbin/set-mem-sleep.sh &gt;/dev/null &lt;&lt;'EOF'
#!/usr/bin/env bash
set -euo pipefail
want=$(awk -F= '/^MEM_SLEEP_DEFAULT=/{print $2}' /etc/default/mem-sleep 2&gt;/dev/null || echo deep)
avail=$(cat /sys/power/mem_sleep 2&gt;/dev/null || echo "")
case "$avail" in *"$want"*) echo "$want" | tee /sys/power/mem_sleep &gt;/dev/null || true;; esac
EOF
sudo chmod +x /usr/local/sbin/set-mem-sleep.sh
sudo tee /etc/systemd/system/mem-sleep-default.service &gt;/dev/null &lt;&lt;'EOF'
[Unit]
Description=Set default mem sleep (deep or s2idle)
After=local-fs.target
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/set-mem-sleep.sh
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl enable --now mem-sleep-default.service
</code></pre>
<blockquote>
<p>[!WARNING]<br>
Kernel work can brick a boot. Keep the <strong>LIVE</strong> USB entry active and tested.</p>
</blockquote>
<hr>
<h1>Governance &amp; Constitution</h1>
<h2>Cloud Pyramid (Summary)</h2>
<ul>
<li>
<p><strong>Clause‑based activation</strong>: policies trigger agent powers.</p>
</li>
<li>
<p><strong>Quorum</strong>: decisions from Spark/Zap + citizens; deterministic tie‑breakers.</p>
</li>
<li>
<p><strong>Separation</strong>: governance (what <em>should</em>) vs actuator (what <em>is done</em>).</p>
</li>
<li>
<p><strong>Auditability</strong>: all decisions and inactions logged with reasons.</p>
</li>
</ul>
<h2>Roles</h2>
<ul>
<li>
<p><strong>Spark</strong> — ideation, exploration, generative planning.</p>
</li>
<li>
<p><strong>Zap</strong> — review, constraint, safety, resource stewardship.</p>
</li>
<li>
<p><strong>Citizens</strong> — specialized agents (perception, planning, controls).</p>
</li>
<li>
<p><strong>Workers</strong> — real‑time IO modules; no clause power.</p>
</li>
</ul>
<hr>
<h1>Memory &amp; Data Model</h1>
<p><strong>Unification mandate:</strong> One coherent memory across agents.</p>
<h2>Stores</h2>
<ul>
<li>
<p><strong>SQLite</strong> — structured facts, events, decisions.</p>
</li>
<li>
<p><strong>JSON Logs</strong> — append‑only chronological traces.</p>
</li>
<li>
<p><strong>Artifacts</strong> — model weights, kernels, configs, build logs.</p>
</li>
</ul>
<h2>IDs &amp; Traceability</h2>
<ul>
<li>
<p><code inline="">HUEY-&lt;YYYYMMDD&gt;-&lt;PHASE&gt;-&lt;SEQ&gt;</code> for releases.</p>
</li>
<li>
<p><code inline="">EVT-&lt;timestamp&gt;-&lt;agent&gt;</code> for event logs.</p>
</li>
<li>
<p><strong>Provenance</strong> fields for all artifacts.</p>
</li>
</ul>
<hr>
<h1>Remote Access (VNC/SSH)</h1>
<p><strong>Preference:</strong> TigerVNC on <strong>huey‑legacy</strong> (GNOME on Xorg).</p>
<ul>
<li>
<p>Server bound <strong>localhost:1995</strong>, no prompt (<code inline="">-SecurityTypes None</code>), <strong>SSH tunnel only</strong>.</p>
</li>
<li>
<p>Client helper <code inline="">vnc</code> command on <strong>huey‑portal</strong> maps <code inline="">:1 → 1995</code>.</p>
</li>
<li>
<p>Default res: <strong>2560×1440</strong>. Avoid <code inline="">DeferUpdate</code>; prefer <code inline="">RawKeyboard</code>.</p>
</li>
</ul>
<blockquote>
<p>See <code inline="">~/bin/vnc</code> alias and <code inline="">huey-vnc</code> convenience command in your shell profile.</p>
</blockquote>
<hr>
<h1>Action Plan — Oct 31, 2025</h1>
<blockquote>
<p>A checklist designed to be fed item‑by‑item into automation or CI (e.g., “codex”).</p>
</blockquote>
<h2>Kernel &amp; OS</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Build and package <strong>linux‑image‑6.17.x‑huey</strong> for: Huey‑Portal (iMac 5K), Huey‑Portable (BR1100FKA), Huey Prime (BD795I‑SE).</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Validate boot (GRUB cmdline, early modeset, 1080p60 during boot, splash removed).</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Smoke‑test audio (PipeWire default sink script on login).</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Stage <strong>Debian 14 (Forky)</strong> APT sources (kept disabled); test packages in chroot/container.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Finalize <strong>EFI LIVE</strong> fallback USB entry (GRUB menu integration).</p>
</li>
</ul>
<h2>Python &amp; Runtime</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Install <strong>Python 3.14.x</strong> side‑by‑side; build wheels for key deps.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Run PyGPT‑net on 3.14; document incompatibilities/workarounds.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Refresh <code inline="">requirements-*.txt</code>.</p>
</li>
</ul>
<h2>AI/Agents</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Confirm <strong>Mistral‑7B</strong> quant works under Vulkan on RX 470 / 5500 XT.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Add Whisper STT + TTS pipeline scripts; test latency on Huey‑Portable.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Wire Spark/Zap boot choreography; log quorum outcomes.</p>
</li>
</ul>
<h2>Memory</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Migrate unified memory schema (SQLite + JSON log rollover policy).</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Implement provenance tagging for builds and decisions.</p>
</li>
</ul>
<h2>Security &amp; Keys</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Rotate <strong>default lab SSH key</strong>; populate <code inline="">huey-keys/</code> with new default + staged personal key.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Enable passwordless SSH where intended; restrict root login post‑install.</p>
</li>
</ul>
<h2>Tooling</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Fix Edge Beta signing policy (install key to <code inline="">/etc/apt/keyrings/</code>).</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Add <code inline="">huey-run.desktop</code> launcher for PyGPT (user scope).</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Document <code inline="">vnc</code> helper and SSH tunnel recipe.</p>
</li>
</ul>
<h2>Docs</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Update <strong>README.md</strong> and this <strong>Wiki</strong> with Oct‑31 deltas.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Publish <strong>Pre‑Release #3 (2025‑10‑25)</strong> summary and link to Action Plan.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Post “stay tuned” banner on dlrp.ca.</p>
</li>
</ul>
<hr>
<h1>Roadmap &amp; Pre‑Releases</h1>
<h2>Phase 1 — Foundations (Pre‑Release #1)</h2>
<p><strong>Date:</strong> 2024‑04‑11</p>
<ul>
<li>
<p>Baseline hardware bring‑up (VIC‑20/C64/C128 references).</p>
</li>
<li>
<p>GenCore seed; basic learning modules.</p>
</li>
<li>
<p>Prototype shell mapping (interfaces, wiring paths).</p>
</li>
</ul>
<h2>System Reconfiguration (Pre‑Release #2)</h2>
<p><strong>Date:</strong> 2025‑05‑25<br>
<strong>Theme:</strong> Filesystem and documentation restructuring; hardware/software resets for cleaner iteration.<br>
<strong>Highlights:</strong></p>
<ul>
<li>
<p>Reorganized repos (kernel builds, memory, services, UI).</p>
</li>
<li>
<p>Upgraded Debian base; standardized non‑free firmware policy.</p>
</li>
<li>
<p>Elevated Huey‑Portal (iMac 5K) as primary control/display; GNOME on Xorg baseline.</p>
</li>
<li>
<p>Introduced <strong>Huey‑Portable</strong> (BR1100FKA) as always‑connected LTE fallback.</p>
</li>
<li>
<p>Clarified governance: <strong>decentralized decision, unified memory</strong> (axiom locked).</p>
</li>
<li>
<p>Defined <strong>huey‑key</strong> partitioning (UEFI 1 GiB, swap 4 GiB, root 16 GiB, persistence 100 GiB, optional encrypted secrets).</p>
</li>
<li>
<p>Began migration toward AMD‑first GPU stack; Vulkan path vetted for local LLM.</p>
</li>
</ul>
<h2>Momentum Toward Oct‑31 (Pre‑Release #3)</h2>
<p><strong>Date:</strong> 2025‑10‑25<br>
<strong>Focus:</strong> Setting the runway for the Oct‑31 upgrade.</p>
<ul>
<li>
<p>Kernel target <strong>6.17.x‑huey</strong> builds per host; remove splash; boot logs visible.</p>
</li>
<li>
<p>Python <strong>3.14.x</strong> parallel install; dependency audit.</p>
</li>
<li>
<p>Forky staging; test containers; init package allowlist.</p>
</li>
<li>
<p>VNC/SSH workflow codified (1995 via SSH tunnel only).</p>
</li>
<li>
<p>Memory schema draft + provenance tags.</p>
</li>
</ul>
<blockquote>
<p>See [[Action Plan — Oct 31, 2025]] for the concrete checklist.</p>
</blockquote>
<hr>
<h1>Contributing</h1>
<h2>Development Environment</h2>
<ul>
<li>
<p>Debian 13/14 with build tools (see Getting Started).</p>
</li>
<li>
<p>Git LFS for large artifacts if needed.</p>
</li>
<li>
<p>EditorConfig enforced; 4‑space indent except YAML (2).</p>
</li>
</ul>
<h2>Branching &amp; Commits</h2>
<ul>
<li>
<p><code inline="">main</code> is protected; PRs only.</p>
</li>
<li>
<p>Feature branches: <code inline="">feat/&lt;area&gt;-&lt;short&gt;</code>; fixes: <code inline="">fix/&lt;area&gt;-&lt;short&gt;</code>; infra: <code inline="">ops/&lt;area&gt;-&lt;short&gt;</code>.</p>
</li>
<li>
<p>Conventional prefixes: <code inline="">feat:</code>, <code inline="">fix:</code>, <code inline="">docs:</code>, <code inline="">ops:</code>, <code inline="">perf:</code>, <code inline="">refactor:</code>.</p>
</li>
</ul>
<h2>Issues &amp; PRs</h2>
<ul>
<li>
<p>Link to wiki page affected; include reproduction steps and logs.</p>
</li>
<li>
<p>PR checklist: builds pass; docs updated; provenance notes added.</p>
</li>
</ul>
<h2>Licensing</h2>
<ul>
<li>
<p>Code under <strong>GPL‑3.0</strong>.</p>
</li>
<li>
<p>Documentation/Media under <strong>CC‑BY‑SA‑4.0</strong>.</p>
</li>
</ul>
<hr>
<h1>Troubleshooting &amp; FAQ</h1>
<h3>APT signature complains about Edge repo</h3>
<p>Re‑install key to <code inline="">/etc/apt/keyrings/</code> and ensure <code inline="">signed-by=</code> is set (see Build Guides).</p>
<h3>GNOME still shows login prompt; want auto‑login</h3>
<p>Enable auto‑login in GDM (<code inline="">/etc/gdm3/daemon.conf</code>) and ensure user is in <code inline="">autologin</code> group.</p>
<h3>iMac 5K audio missing or wrong default sink</h3>
<p>Use the <code inline="">set-default-sink.sh</code> post‑login script and verify PipeWire is active.</p>
<h3>Vulkan path not active for Ollama</h3>
<p>Check <code inline="">VK_ICD_FILENAMES</code> and <code inline="">OLLAMA_LLM_LIBRARY=vulkan</code>; run with <code inline="">VK_LOADER_DEBUG=all</code> to confirm.</p>
<h3>Stuck RAID superblocks after experiments</h3>
<p>Use <code inline="">mdadm --zero-superblock</code> on the exact partitions; rebuild initramfs.</p>
<h3>Brightness stuck at low level on laptops</h3>
<p>Write max value to the device under <code inline="">/sys/class/backlight/*</code> and ensure kernel parameters don’t override.</p>
<hr>
<h1>Glossary</h1>
<ul>
<li>
<p><strong>Cloud Pyramid</strong> — Huey’s governance framework (clauses, quorum, roles).</p>
</li>
<li>
<p><strong>Huey‑Key</strong> — Bootable USB (UEFI) with custom kernel and persistence.</p>
</li>
<li>
<p><strong>Spark/Zap</strong> — Bicameral AI cores for ideation/review.</p>
</li>
<li>
<p><strong>Citizen</strong> — Specialized agent with voting role.</p>
</li>
<li>
<p><strong>Worker</strong> — IO subsystem with no clause power.</p>
</li>
<li>
<p><strong>Portal/Prime/Portable/Legacy/Hub</strong> — Node roles in the ecosystem.</p>
</li>
</ul>
<hr>
<h1>Page Templates</h1>
<p>Use these skeletons to create consistent pages.</p>
<h2>Generic Page</h2>
<pre><code class="language-markdown"># Title

&gt; [!NOTE]
&gt; One‑line purpose.

## Summary
Short paragraph.

## Details
- Point 1
- Point 2

## References
- Link A
- Link B
</code></pre>
<h2>How‑To / Guide</h2>
<pre><code class="language-markdown"># Task Title

## Prereqs
- OS / version
- Packages

## Steps
1. ...
2. ...

&gt; [!WARNING]
&gt; Reversible? Backup step here.

## Verify
- Check output …
</code></pre>
<h2>Decision Record (ADR)</h2>
<pre><code class="language-markdown"># ADR‑NNN: Title

Date: YYYY‑MM‑DD
Status: Proposed | Accepted | Superseded by ADR‑MMM

## Context
Why this decision matters.

## Decision
What we chose and why.

## Consequences
- Positive
- Negative

## Alternatives
- Option A
- Option B
</code></pre>
<hr>
<h1>Publishing Kit</h1>
<blockquote>
<p>Use this to push the wiki with correct filenames, sidebar/footer, and assets.</p>
</blockquote>
<h2>File Map (Wiki names → Filenames)</h2>
<ul>
<li>
<p><strong>Home</strong> → <code inline="">Home.md</code></p>
</li>
<li>
<p><strong>_Sidebar</strong> → <code inline="">_Sidebar.md</code></p>
</li>
<li>
<p><strong>_Footer</strong> → <code inline="">_Footer.md</code></p>
</li>
<li>
<p><strong>Getting Started</strong> → <code inline="">Getting-Started.md</code></p>
</li>
<li>
<p><strong>Architecture</strong> → <code inline="">Architecture.md</code></p>
</li>
<li>
<p><strong>Hardware</strong> → <code inline="">Hardware.md</code></p>
</li>
<li>
<p><strong>Software Stack</strong> → <code inline="">Software-Stack.md</code></p>
</li>
<li>
<p><strong>Build Guides</strong> → <code inline="">Build-Guides.md</code></p>
</li>
<li>
<p><strong>Governance &amp; Constitution</strong> → <code inline="">Governance-and-Constitution.md</code></p>
</li>
<li>
<p><strong>Memory &amp; Data Model</strong> → <code inline="">Memory-and-Data-Model.md</code></p>
</li>
<li>
<p><strong>Remote Access (VNC/SSH)</strong> → <code inline="">Remote-Access-(VNC-SSH).md</code></p>
</li>
<li>
<p><strong>Action Plan — Oct 31, 2025</strong> → <code inline="">Action-Plan-—-Oct-31-2025.md</code></p>
</li>
<li>
<p><strong>Roadmap &amp; Pre‑Releases</strong> → <code inline="">Roadmap-and-Pre-Releases.md</code></p>
</li>
<li>
<p><strong>Contributing</strong> → <code inline="">Contributing.md</code></p>
</li>
<li>
<p><strong>Troubleshooting &amp; FAQ</strong> → <code inline="">Troubleshooting-and-FAQ.md</code></p>
</li>
<li>
<p><strong>Glossary</strong> → <code inline="">Glossary.md</code></p>
</li>
<li>
<p><strong>Page Templates</strong> → <code inline="">Page-Templates.md</code></p>
</li>
<li>
<p><strong>Publishing Kit</strong> → <code inline="">Publishing-Kit.md</code></p>
</li>
</ul>
<h2>One‑Shot Publish (replace /)</h2>
<pre><code class="language-bash">repo="https://github.com/&lt;USER&gt;/&lt;REPO&gt;.wiki.git"

# 1) clone wiki repo
rm -rf MHP-wiki &amp;&amp; git clone "$repo" MHP-wiki &amp;&amp; cd MHP-wiki

# 2) create pages
cat &gt; "Home.md" &lt;&lt;'MD'
{{ paste the Home section from this document }}
MD

cat &gt; "_Sidebar.md" &lt;&lt;'MD'
{{ paste the _Sidebar section }}
MD

cat &gt; "_Footer.md" &lt;&lt;'MD'
{{ paste the _Footer section }}
MD

# ...repeat for each page using the File Map above...

# 3) optional assets directory
mkdir -p assets/diagrams assets/images
# Example mermaid page embeds directly; images can be dropped into assets/images

# 4) commit &amp; push
git add .
git commit -m "docs(wiki): initialize Monkey-Head-Project wiki (2025-10-25)"
git push origin main || git push origin master || git push
</code></pre>
<blockquote>
<p>[!TIP]<br>
In GitHub wikis, headings automatically get linkable anchors. Use <code inline="">[See Hardware](Hardware#node-roster)</code> style links.</p>
</blockquote>
<blockquote>
<p>[!NOTE]<br>
<strong>Redirects:</strong> GitHub wikis don’t support true redirects; create a short page that links to the new one when renaming.</p>
</blockquote></body></html># Home

**Project:** Monkey‑Head‑Project (HueyOS)
**Author:** Dylan L. R. Pollock
**Official site:** [https://www.dlrp.ca/](https://www.dlrp.ca)
**License:** Code: GPL‑3.0 • Docs/Media: CC‑BY‑SA‑4.0
**Status Date:** 2025‑10‑25

> HueyOS is a modular AI/OS for robotics that blends retro‑computing aesthetics with modern Linux, clustered compute, and a constitutional governance model (**Cloud Pyramid**). The system prefers offline operation with optional API use, emphasizes lifelong learning, and keeps **governance decentralized** while **memory stays unified**.

> [!NOTE]
> **Heads‑up:** A major software update lands **October 31, 2025** (kernel jump to 6.17.x, Python 3.14, Debian Forky pathfinders, memory stack, governance refinements). Track [[Action Plan — Oct 31, 2025]].

<details>
<summary><strong>Table of Contents</strong></summary>

* [[Getting Started]]
* [[Architecture]]
* [[Hardware]]
* [[Software Stack]]
* [[Build Guides]]
* [[Governance & Constitution]]
* [[Memory & Data Model]]
* [[Remote Access (VNC/SSH)]]
* [[Action Plan — Oct 31, 2025]]
* [[Roadmap & Pre‑Releases]]
* [[Contributing]]
* [[Troubleshooting & FAQ]]
* [[Glossary]]
* [[Page Templates]]
* [[Publishing Kit]]

</details>

---

# _Sidebar

* **Home**
* **Setup**

  * [[Getting Started]]
  * [[Software Stack]]
  * [[Build Guides]]
* **Design**

  * [[Architecture]]
  * [[Governance & Constitution]]
  * [[Memory & Data Model]]
* **Hardware**

  * [[Hardware]]
  * [[Remote Access (VNC/SSH)]]
* **Project**

  * [[Action Plan — Oct 31, 2025]]
  * [[Roadmap & Pre‑Releases]]
  * [[Contributing]]
  * [[Troubleshooting & FAQ]]
  * [[Glossary]]
  * [[Page Templates]]
  * [[Publishing Kit]]

---

# _Footer

© Dylan L. R. Pollock. Code under GPL‑3.0; docs/media under CC‑BY‑SA‑4.0.
**Last updated:** 2025‑10‑25.
Found an issue? Open one in the main repo and link the affected wiki page.

---

# Getting Started

## Supported Targets (current focus)

* **Debian 13 (Trixie)** — baseline; UEFI‑only; amd64.
* **Debian 14 (Forky)** — staged adoption for Oct‑31 update.
* **Linux Kernels:** 6.16.x‑huey (current), 6.17.x‑huey (incoming).

## Minimal Install

1. Install Debian (UEFI, amd64). Choose **GNOME on Xorg** for iMac 5K targets.
2. Enable non‑free firmware (Realtek, Intel, etc.).
3. Create user `dlrp` (or custom) and enable sudo.
4. Network: prefer **bonded Ethernet** → Wi‑Fi as fallback.
5. Post‑install: `apt update && apt full-upgrade`.

> [!TIP]
> For reproducibility, snapshot `/etc/` and `/boot/` after first login.

## Core Packages (baseline)

```bash
sudo apt install -y build-essential bc bison flex libelf-dev libssl-dev \
  libncurses-dev dwarves pahole rsync xz-utils cpio kmod python3 \
  git wget curl ca-certificates gnupg debian-goodies \
  firmware-linux firmware-misc-nonfree firmware-iwlwifi firmware-realtek
```

## Optional Userland

* **Ollama** (local LLMs; Vulkan/ROCm as available)
* **PyGPT-net** (agent runner)
* **Microsoft Edge (Beta)** for dev/test

> See [[Build Guides]] for signed repo keys and signature‑policy troubleshooting.

---

# Architecture

Huey’s architecture is a layered federation aligning compute, memory, and governance.

```mermaid
flowchart TB
  A[Huey — Sovereign Consciousness]:::c1
  B1[Spark
Creative / GPU‑1]:::c2
  B2[Zap
Evaluative / GPU‑2]:::c3
  C[Citizen Populace
256 agents (128/128)]:::c4
  D[Worker Subsystems
NanoOS/SubOS, IO]:::c5
  A --> B1
  A --> B2
  B1 --> C
  B2 --> C
  C --> D
  classDef c1 fill:#111,stroke:#5cf,stroke-width:1px,color:#fff
  classDef c2 fill:#0b3,stroke:#0b3,color:#fff
  classDef c3 fill:#b30,stroke:#b30,color:#fff
  classDef c4 fill:#333,stroke:#999,color:#fff
  classDef c5 fill:#222,stroke:#666,color:#fff
```

## Layers

1. **Huey as Sovereign Consciousness** — emergent, lawful decision + inaction boundary.
2. **Binary Brain** — *Spark* (creative, GPU‑1) and *Zap* (evaluative, GPU‑2) form a bicameral AI core.
3. **Citizen Populace** — 256 AI instances (128 per core) as civic units with voting/operational roles.
4. **Worker Subsystems** — NanoOS/SubOS services for sensors, limbs, and IO without clause power.

## Principles

* **Decentralized governance, unified memory.**
* Offline‑first; API‑capable.
* Traceable action history; reproducible system state.
* Clear separation: governance vs. actuation; data vs. policy.

> [!IMPORTANT]
> Decisions and **inactions** both carry provenance and must be logged.

---

# Hardware

## Node Roster

| Node                    | Role                        | Key Specs                                                                                                                                      | Status |
| ----------------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| **Huey Prime**          | Orchestration hub           | Thermaltake ATX case; ITX **BD795I‑SE** (Ryzen 9 7945HX); DDR5‑5200; dual Intel Optane M10 16 GB NVMe; GPU: RX 5500 XT 8 GB → **MI50 planned** | Active |
| **Huey‑Legacy (Shell)** | On hold; file hub candidate | Supermicro **X9QRI‑F+** quad‑Xeon; 10 GbE NIC; GPUs; RAID SSDs                                                                                 | Paused |
| **Huey‑Portal**         | Universal display/control   | iMac 5K (2017), 48 GB RAM, Debian Trixie, GNOME/Xorg                                                                                           | Active |
| **Huey‑Portable**       | Portable node (LTE)         | ASUS **BR1100FKA** 11.6", N4500/4 GB/LTE, Debian Trixie                                                                                        | Active |
| **Huey‑Hub**            | File hand‑off               | 2017 MacBook Pro (Win10 bare‑metal) + WD MyBook Duo ~10 TB mirror                                                                              | Active |

### Remote Intent & Action

* **RF Remote (IC2262/2272)** → **Arduino UNO** (USB symbolic intents: LISTEN, VOTE:YES/NO).
* **Arduino Mega 2560** → motors/sensors (PWM/I²C).
* **Arduino Nanos** → localized LED/analog/PWM conditioning.

### Display

* iMac 5K (Portal) + 27" Samsung C27F396 portrait (torso). Future: **Neo C128** board for VIC‑II/SID.

### Network

* Router: ASUS GT‑AC5300 (link aggregation). Preferred: bonded Ethernet; Wi‑Fi fallback.

---

# Software Stack

* **OS:** Debian 13 (Trixie) → **Debian 14 (Forky)** adoption begins Oct‑31.
* **Kernel:** 6.16.x‑huey → **6.17.x‑huey** (custom; perf‑oriented; targeted drivers).
* **AI:** Ollama (local LLMs; Mistral‑7B quant), PyGPT‑net agents; Whisper STT; TTS module.
* **UI:** Minimalist green‑on‑black; two‑pane logic (conscious voice vs verbose logs).
* **Memory:** JSON logs + SQLite; unified store; long‑term persistence.
* **Security:** SSH keys; optional default lab key (rotatable); fallback **LIVE** USB.

### Folder Conventions

```text
/huey/
  bin/           # launchers + maintenance scripts
  kernels/       # packaged kernels, configs, build logs
  memory/        # sqlite, json logs, vectors (later)
  services/      # systemd units, timers
  ui/            # themes, boot assets, display scripts
  docs/          # project docs (this wiki mirrors)
```

---

# Build Guides

## Kernel 6.17.x‑huey (generic; adjust per target)

```bash
# deps (see Getting Started for base set)
sudo apt install -y fakeroot kmod pahole flex bison libelf-dev libssl-dev \
  libncurses-dev bc rsync xz-utils cpio python3

# source (example)
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.17.5.tar.xz
 tar -xf linux-6.17.5.tar.xz && cd linux-6.17.5

# seed config from running kernel, then refresh
cp -v /boot/config-$(uname -r) .config
yes "" | make olddefconfig

# huey perf toggles (examples; tune per target)
./scripts/config --disable DEBUG_INFO --disable DEBUG_INFO_BTF \
  --disable KASAN --disable UBSAN --disable KCOV --disable FUNCTION_TRACER \
  --enable ZSTD --enable RD_ZSTD --enable EFI --enable EFI_STUB --enable EFI_VARS

# build Debian packages
make -j$(nproc) bindeb-pkg

# install
sudo dpkg -i ../linux-image-6.17.5-*.deb ../linux-headers-6.17.5-*.deb
sudo update-initramfs -c -k 6.17.5
sudo update-grub
```

### iMac 5K (2017) notes

* **GNOME on Xorg** recommended.
* Force display mode via kernel cmdline if needed (HDMI‑A‑1 1080p60 while booting).
* Audio: prefer PipeWire; set default sink on boot.

```bash
# set default HDA PCH sink after login
mkdir -p ~/.local/bin
cat > ~/.local/bin/set-default-sink.sh <<'EOF'
#!/usr/bin/env bash
sleep 3
SINK=$(pactl list short sinks | awk '/pci-0000_00_1f\.3.*analog/ {print $1; exit}')
[ -n "$SINK" ] && pactl set-default-sink "$SINK" && pactl set-sink-mute "$SINK" 0 && pactl set-sink-volume "$SINK" 60%
EOF
chmod +x ~/.local/bin/set-default-sink.sh
```

## Remove Splash / Show Boot Logs

```bash
sudo sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT=.*/GRUB_CMDLINE_LINUX_DEFAULT="loglevel=4 systemd.show_status=1"/' /etc/default/grub
sudo update-grub
```

## Microsoft Edge (Beta) repo key (sqv policy compliant)

```bash
sudo install -d -m0755 /etc/apt/keyrings
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | \
  gpg --dearmor | sudo tee /etc/apt/keyrings/microsoft.gpg >/dev/null

echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/microsoft.gpg] \
https://packages.microsoft.com/repos/edge stable main" | \
  sudo tee /etc/apt/sources.list.d/microsoft-edge.list >/dev/null

sudo apt update
```

## RAID Superblock Cleanup (when reverting experiments)

```bash
cat /proc/mdstat
sudo mdadm --detail --scan
lsblk -o NAME,TYPE,SIZE,MOUNTPOINTS

# stop any auto-assembled arrays
sudo mdadm --stop --scan || true

# find and remove stale superblocks (replace partitions with actual ones)
sudo mdadm --examine /dev/nvme0n1p3 && sudo mdadm --zero-superblock /dev/nvme0n1p3
sudo mdadm --examine /dev/mmcblk0p3 && sudo mdadm --zero-superblock /dev/mmcblk0p3

echo 'AUTO -all' | sudo tee /etc/mdadm/mdadm.conf
sudo update-initramfs -u
```

## Ollama on AMD (force RADV/Vulkan)

```bash
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json
export OLLAMA_LLM_LIBRARY=vulkan
export VK_LOADER_DEBUG=all
export OLLAMA_DEBUG=1
ollama serve
```

## Huey‑Portable: Default Deep Sleep

```bash
echo 'MEM_SLEEP_DEFAULT=deep' | sudo tee /etc/default/mem-sleep >/dev/null
sudo tee /usr/local/sbin/set-mem-sleep.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
want=$(awk -F= '/^MEM_SLEEP_DEFAULT=/{print $2}' /etc/default/mem-sleep 2>/dev/null || echo deep)
avail=$(cat /sys/power/mem_sleep 2>/dev/null || echo "")
case "$avail" in *"$want"*) echo "$want" | tee /sys/power/mem_sleep >/dev/null || true;; esac
EOF
sudo chmod +x /usr/local/sbin/set-mem-sleep.sh
sudo tee /etc/systemd/system/mem-sleep-default.service >/dev/null <<'EOF'
[Unit]
Description=Set default mem sleep (deep or s2idle)
After=local-fs.target
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/set-mem-sleep.sh
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl enable --now mem-sleep-default.service
```

> [!WARNING]
> Kernel work can brick a boot. Keep the **LIVE** USB entry active and tested.

---

# Governance & Constitution

## Cloud Pyramid (Summary)

* **Clause‑based activation**: policies trigger agent powers.
* **Quorum**: decisions from Spark/Zap + citizens; deterministic tie‑breakers.
* **Separation**: governance (what *should*) vs actuator (what *is done*).
* **Auditability**: all decisions and inactions logged with reasons.

## Roles

* **Spark** — ideation, exploration, generative planning.
* **Zap** — review, constraint, safety, resource stewardship.
* **Citizens** — specialized agents (perception, planning, controls).
* **Workers** — real‑time IO modules; no clause power.

---

# Memory & Data Model

**Unification mandate:** One coherent memory across agents.

## Stores

* **SQLite** — structured facts, events, decisions.
* **JSON Logs** — append‑only chronological traces.
* **Artifacts** — model weights, kernels, configs, build logs.

## IDs & Traceability

* `HUEY-<YYYYMMDD>-<PHASE>-<SEQ>` for releases.
* `EVT-<timestamp>-<agent>` for event logs.
* **Provenance** fields for all artifacts.

[^persist]: Persistence store also includes optional encrypted “secrets” slice.

---

# Remote Access (VNC/SSH)

**Preference:** TigerVNC on **huey‑legacy** (GNOME on Xorg).

* Server bound **localhost:1995**, no prompt (`-SecurityTypes None`), **SSH tunnel only**.
* Client helper `vnc` command on **huey‑portal** maps `:1 → 1995`.
* Default res: **2560×1440**. Avoid `DeferUpdate`; prefer `RawKeyboard`.

> See `~/bin/vnc` alias and `huey-vnc` convenience command in your shell profile.

---

# Action Plan — Oct 31, 2025

> A checklist designed to be fed item‑by‑item into automation or CI (e.g., “codex”).

## Kernel & OS

* [ ] Build and package **linux‑image‑6.17.x‑huey** for: Huey‑Portal (iMac 5K), Huey‑Portable (BR1100FKA), Huey Prime (BD795I‑SE).
* [ ] Validate boot (GRUB cmdline, early modeset, 1080p60 during boot, splash removed).
* [ ] Smoke‑test audio (PipeWire default sink script on login).
* [ ] Stage **Debian 14 (Forky)** APT sources (kept disabled); test packages in chroot/container.
* [ ] Finalize **EFI LIVE** fallback USB entry (GRUB menu integration).

## Python & Runtime

* [ ] Install **Python 3.14.x** side‑by‑side; build wheels for key deps.
* [ ] Run PyGPT‑net on 3.14; document incompatibilities/workarounds.
* [ ] Refresh `requirements-*.txt`.

## AI/Agents

* [ ] Confirm **Mistral‑7B** quant works under Vulkan on RX 470 / 5500 XT.
* [ ] Add Whisper STT + TTS pipeline scripts; test latency on Huey‑Portable.
* [ ] Wire Spark/Zap boot choreography; log quorum outcomes.

## Memory

* [ ] Migrate unified memory schema (SQLite + JSON log rollover policy).
* [ ] Implement provenance tagging for builds and decisions.

## Security & Keys

* [ ] Rotate **default lab SSH key**; populate `huey-keys/` with new default + staged personal key.
* [ ] Enable passwordless SSH where intended; restrict root login post‑install.

## Tooling

* [ ] Fix Edge Beta signing policy (install key to `/etc/apt/keyrings/`).
* [ ] Add `huey-run.desktop` launcher for PyGPT (user scope).
* [ ] Document `vnc` helper and SSH tunnel recipe.

## Docs

* [ ] Update **README.md** and this **Wiki** with Oct‑31 deltas.
* [ ] Publish **Pre‑Release #3 (2025‑10‑25)** summary and link to Action Plan.
* [ ] Post “stay tuned” banner on dlrp.ca.

---

# Roadmap & Pre‑Releases

## Phase 1 — Foundations (Pre‑Release #1)

**Date:** 2024‑04‑11

* Baseline hardware bring‑up (VIC‑20/C64/C128 references).
* GenCore seed; basic learning modules.
* Prototype shell mapping (interfaces, wiring paths).

## System Reconfiguration (Pre‑Release #2)

**Date:** 2025‑05‑25
**Theme:** Filesystem and documentation restructuring; hardware/software resets for cleaner iteration.
**Highlights:**

* Reorganized repos (kernel builds, memory, services, UI).
* Upgraded Debian base; standardized non‑free firmware policy.
* Elevated Huey‑Portal (iMac 5K) as primary control/display; GNOME on Xorg baseline.
* Introduced **Huey‑Portable** (BR1100FKA) as always‑connected LTE fallback.
* Clarified governance: **decentralized decision, unified memory** (axiom locked).
* Defined **huey‑key** partitioning (UEFI 1 GiB, swap 4 GiB, root 16 GiB, persistence 100 GiB, optional encrypted secrets).
* Began migration toward AMD‑first GPU stack; Vulkan path vetted for local LLM.

## Momentum Toward Oct‑31 (Pre‑Release #3)

**Date:** 2025‑10‑25
**Focus:** Setting the runway for the Oct‑31 upgrade.

* Kernel target **6.17.x‑huey** builds per host; remove splash; boot logs visible.
* Python **3.14.x** parallel install; dependency audit.
* Forky staging; test containers; init package allowlist.
* VNC/SSH workflow codified (1995 via SSH tunnel only).
* Memory schema draft + provenance tags.

> See [[Action Plan — Oct 31, 2025]] for the concrete checklist.

---

# Contributing

## Development Environment

* Debian 13/14 with build tools (see Getting Started).
* Git LFS for large artifacts if needed.
* EditorConfig enforced; 4‑space indent except YAML (2).

## Branching & Commits

* `main` is protected; PRs only.
* Feature branches: `feat/<area>-<short>`; fixes: `fix/<area>-<short>`; infra: `ops/<area>-<short>`.
* Conventional prefixes: `feat:`, `fix:`, `docs:`, `ops:`, `perf:`, `refactor:`.

## Issues & PRs

* Link to wiki page affected; include reproduction steps and logs.
* PR checklist: builds pass; docs updated; provenance notes added.

## Licensing

* Code under **GPL‑3.0**.
* Documentation/Media under **CC‑BY‑SA‑4.0**.

---

# Troubleshooting & FAQ

### APT signature complains about Edge repo

Re‑install key to `/etc/apt/keyrings/` and ensure `signed-by=` is set (see Build Guides).

### GNOME still shows login prompt; want auto‑login

Enable auto‑login in GDM (`/etc/gdm3/daemon.conf`) and ensure user is in `autologin` group.

### iMac 5K audio missing or wrong default sink

Use the `set-default-sink.sh` post‑login script and verify PipeWire is active.

### Vulkan path not active for Ollama

Check `VK_ICD_FILENAMES` and `OLLAMA_LLM_LIBRARY=vulkan`; run with `VK_LOADER_DEBUG=all` to confirm.

### Stuck RAID superblocks after experiments

Use `mdadm --zero-superblock` on the exact partitions; rebuild initramfs.

### Brightness stuck at low level on laptops

Write max value to the device under `/sys/class/backlight/*` and ensure kernel parameters don’t override.

---

# Glossary

* **Cloud Pyramid** — Huey’s governance framework (clauses, quorum, roles).
* **Huey‑Key** — Bootable USB (UEFI) with custom kernel and persistence.
* **Spark/Zap** — Bicameral AI cores for ideation/review.
* **Citizen** — Specialized agent with voting role.
* **Worker** — IO subsystem with no clause power.
* **Portal/Prime/Portable/Legacy/Hub** — Node roles in the ecosystem.

---

# Page Templates

Use these skeletons to create consistent pages.

## Generic Page

```markdown
# Title

> [!NOTE]
> One‑line purpose.

## Summary
Short paragraph.

## Details
- Point 1
- Point 2

## References
- Link A
- Link B
```

## How‑To / Guide

```markdown
# Task Title

## Prereqs
- OS / version
- Packages

## Steps
1. ...
2. ...

> [!WARNING]
> Reversible? Backup step here.

## Verify
- Check output …
```

## Decision Record (ADR)

```markdown
# ADR‑NNN: Title

Date: YYYY‑MM‑DD
Status: Proposed | Accepted | Superseded by ADR‑MMM

## Context
Why this decision matters.

## Decision
What we chose and why.

## Consequences
- Positive
- Negative

## Alternatives
- Option A
- Option B
```

---

# Publishing Kit

> Use this to push the wiki with correct filenames, sidebar/footer, and assets.

## File Map (Wiki names → Filenames)

* **Home** → `Home.md`
* **_Sidebar** → `_Sidebar.md`
* **_Footer** → `_Footer.md`
* **Getting Started** → `Getting-Started.md`
* **Architecture** → `Architecture.md`
* **Hardware** → `Hardware.md`
* **Software Stack** → `Software-Stack.md`
* **Build Guides** → `Build-Guides.md`
* **Governance & Constitution** → `Governance-and-Constitution.md`
* **Memory & Data Model** → `Memory-and-Data-Model.md`
* **Remote Access (VNC/SSH)** → `Remote-Access-(VNC-SSH).md`
* **Action Plan — Oct 31, 2025** → `Action-Plan-—-Oct-31-2025.md`
* **Roadmap & Pre‑Releases** → `Roadmap-and-Pre-Releases.md`
* **Contributing** → `Contributing.md`
* **Troubleshooting & FAQ** → `Troubleshooting-and-FAQ.md`
* **Glossary** → `Glossary.md`
* **Page Templates** → `Page-Templates.md`
* **Publishing Kit** → `Publishing-Kit.md`

## One‑Shot Publish (replace <USER>/<REPO>)

```bash
repo="https://github.com/<USER>/<REPO>.wiki.git"

# 1) clone wiki repo
rm -rf MHP-wiki && git clone "$repo" MHP-wiki && cd MHP-wiki

# 2) create pages
cat > "Home.md" <<'MD'
{{ paste the Home section from this document }}
MD

cat > "_Sidebar.md" <<'MD'
{{ paste the _Sidebar section }}
MD

cat > "_Footer.md" <<'MD'
{{ paste the _Footer section }}
MD

# ...repeat for each page using the File Map above...

# 3) optional assets directory
mkdir -p assets/diagrams assets/images
# Example mermaid page embeds directly; images can be dropped into assets/images

# 4) commit & push
git add .
git commit -m "docs(wiki): initialize Monkey-Head-Project wiki (2025-10-25)"
git push origin main || git push origin master || git push
```

> [!TIP]
> In GitHub wikis, headings automatically get linkable anchors. Use `[See Hardware](Hardware#node-roster)` style links.

> [!NOTE]
> **Redirects:** GitHub wikis don’t support true redirects; create a short page that links to the new one when renaming.