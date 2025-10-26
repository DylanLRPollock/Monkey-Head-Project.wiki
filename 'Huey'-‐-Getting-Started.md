# Getting Started - Monkey-Head-Project (HueyOS)

**Status date:** 2025-10-25  
**Scope:** First install + first run on reference hardware (UEFI, amd64)  
**Audience:** Builders who want a working HueyOS baseline, fast.

> HueyOS is a modular AI/OS for robotics. It favors offline-first operation, a unified memory model, and a constitutional governance design (“Cloud Pyramid”). You can run HueyOS on one box or spread it across several nodes.

---

## At a glance

- **Reference OS:** Debian 13.0 “Trixie” (UEFI-only, amd64).  
- **Near-term update:** **October 31, 2025** - kernel jump to **6.17.x**, Python **3.14.x**, early **Forky** pathfinders, memory/governance refinements. This page stays valid; expect small deltas called out here later.
- **Default mode:** Offline-first; optional APIs allowed.
- **Governance motto:** *Decentralize decision-making, unify memory.*

```mermaid
flowchart TD
  U[You]
  P["Huey-Portal\n(iMac 5K, Debian)"]
  C["Huey Core\n(BD795I-SE ITX)"]
  L["Huey-Legacy\n(Robot Shell)"]
  H["Huey-Hub\n(MBP 2017, Win10)"]
  S["Storage Hub\n(Supermicro X9QRI-F+)"]
  U --> P --> C
  C --> L
  C --> H
  C --> S
```


---

## Supported reference hardware (starter set)

You can use anything amd64 + UEFI. These are the current “it just works” references:

- **Huey-Portal:** iMac 5K (2017), Debian 13.0 “Trixie”, 48 GB RAM - universal display, light hub.
- **Huey Core:** Minisforum **BD795I-SE** (Ryzen 9 7945HX, DDR5 5200), NVMe Optane M10 modules - main compute.
- **Huey-Legacy:** Robot shell (currently paused; optional head/IO testing).
- **Huey-Hub:** MacBook Pro 2017 (Win10) - quick file hops and tooling.
- **Storage Hub:** Supermicro **X9QRI-F+** (quad Xeon) - archival/cold storage and lab data.
- **Huey-Portable:** ASUS BR1100FKA 11.6″ 2-in-1 (N4500, LTE) - always-connected field node (Debian).

*Naming convention:* hostnames commonly used are `HUEY-PORTAL`, `HUEY-CORE`, `HUEY-LEGACY`, `HUEY-HUB`. Adjust to taste.

---

## Quick start (10-20 minutes)

This gets you a working HueyOS baseline on Debian 13.0 with sane defaults. Start on **Huey-Portal** or **Huey-Core**.

### 1) Install Debian 13.0 “Trixie” (UEFI, amd64)

- Boot the official installer in **UEFI** mode.
- Suggested layout (simple):
  - `/` 32-64 GiB (ext4)
  - `swap` 4-8 GiB
  - `/home` the rest (ext4)
- Select *standard system utilities* + *SSH server*. Skip desktop if you want a lean headless base; otherwise **GNOME on Xorg** is the reference desktop.
- Create user **`dlrp`** (or your own), leave root disabled or secured.

> Tip: If using the iMac 5K (2017), **Xorg** is preferred and avoids Wayland quirks during bring-up.

### 2) First boot: base packages

```bash
sudo apt update
sudo apt install -y git curl vim htop \
  build-essential bc bison flex libelf-dev libssl-dev libncurses-dev \
  dwarves pahole rsync xz-utils cpio kmod fakeroot \
  python3 python3-venv python3-pip \
  firmware-linux firmware-misc-nonfree firmware-iwlwifi firmware-realtek
```

Optional GUI helpers (reference desktop):

```bash
sudo apt install -y gnome-shell-extension-manager gnome-tweaks
```

### 3) System hygiene (recommended)

```bash
# journal size & persistence
sudo mkdir -p /var/log/journal
sudo bash -c 'cat >/etc/systemd/journald.conf.d/size.conf <<EOF
[Journal]
SystemMaxUse=500M
RuntimeMaxUse=200M
EOF'

# prefer no splash + see boot logs
sudo sed -i 's/^\(GRUB_CMDLINE_LINUX_DEFAULT=\)".*"/\1"loglevel=4 vga=normal"/' /etc/default/grub
sudo update-grub

# set default suspend mode to deep when supported
echo 'MEM_SLEEP_DEFAULT=deep' | sudo tee /etc/default/mem-sleep >/dev/null
sudo install -m0755 /dev/stdin /usr/local/sbin/set-mem-sleep.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
want=$(awk -F= '/^MEM_SLEEP_DEFAULT=/{print $2}' /etc/default/mem-sleep 2>/dev/null || echo deep)
avail=$(cat /sys/power/mem_sleep 2>/dev/null || echo "")
case "$avail" in *"$want"*) echo "$want" | tee /sys/power/mem_sleep >/dev/null || true ;; esac
EOF
```

Reboot once here.

### 4) Create the Huey workspace

```bash
mkdir -p ~/huey/{bin,logs,config,models,mem,media}
mkdir -p ~/huey/mem/sqlite ~/huey/mem/logs
```

Minimal **`~/huey/config/huey.toml`**:

```toml
[identity]
name = "HueyOS"
motto = "Decentralize governance, unify memory"

[memory]
sqlite_path = "/home/$USER/huey/mem/sqlite/huey.db"
log_dir     = "/home/$USER/huey/mem/logs"

[stack]
ollama = { enabled = true }
pygpt  = { enabled = true, venv = "/home/$USER/huey/.venv" }
tts    = { enabled = false }
stt    = { enabled = false }

[governance]
model = "CloudPyramid"
```

### 5) Python userland (PyGPT-net baseline)

```bash
python3 -m venv ~/huey/.venv
source ~/huey/.venv/bin/activate
python -m pip install --upgrade pip wheel
# Install the pinned PyGPT release for this baseline (adjust if you track latest)
pip install "pyaudio==0.2.14" "openai-whisper"  # optional voice I/O
# Your app checkout goes here, e.g.:
#   git clone https://github.com/you/pygpt-net ~/huey/apps/pygpt-net
#   pip install -e ~/huey/apps/pygpt-net
deactivate
```

### 6) Local LLMs (Ollama or equivalent)

The reference is **offline-first**. Install your LLM runtime of choice (e.g., Ollama) and place models under `~/huey/models`. For AMD GPUs, a Vulkan backend is typically preferred; otherwise CPU is acceptable for first run. (See the **LLM Setup** page for backend specifics.)

### 7) First run

Create a thin launcher **`~/huey/bin/huey-run`**:

```bash
cat > ~/huey/bin/huey-run <<'EOF'
#!/usr/bin/env bash
set -e
ROOT="$HOME/huey"
CONF="$ROOT/config/huey.toml"
VENV="$ROOT/.venv"
LOG="$ROOT/logs/huey-$(date +%F-%H%M%S).log"
echo "Starting HueyOS…"
if [ -d "$VENV" ]; then source "$VENV/bin/activate"; fi
export HUEY_CONFIG="$CONF"
# Example: start your orchestrator; replace with your actual entrypoint
python -c 'print("HueyOS bootstrap OK")' | tee -a "$LOG"
EOF
chmod +x ~/huey/bin/huey-run
~/huey/bin/huey-run
```

You should see a basic confirmation message. Wire your actual orchestrator in later (Ollama server, PyGPT-net app, etc.).

---

## Optional: Reference desktop polish (GNOME on Xorg)

- **Auto-login (trusted single-user setups):** enable auto-login for the `dlrp` user in `gdm3`.  
- **Backlight max on boot (laptops/all-in-ones):** choose the device under `/sys/class/backlight/*` with the largest `max_brightness` and write that value to `brightness` via a one-shot systemd service.
- **Audio default sink:** force the PCH analog speaker as default with a small `pactl` script on login if detection is flaky.

> Keep these tweaks in `~/huey/bin` or `/usr/local/sbin`, and track them in git so you can roll them forward.

---

## Kernel & Python (Oct 31 wave)

This page is **valid today**. On **2025-10-31**, we adopt:

- **Linux 6.17.x** (custom `-huey` config: ZSTD kernel, EFI/EFI_STUB, AMDGPU early KMS; debugging disabled for size)
- **Python 3.14.x**
- Early **Forky** pathfinders (select packages)

If you want to pre-stage:

1) Ensure toolchain is present (already covered in base packages).  
2) Build or install a 6.17.x kernel using your preferred method.  
3) Create a side **`/opt/python-3.14`** and point your Huey virtualenv to it when ready.  

> New users: stick with Debian’s stock kernel for week one. Move to 6.17.x once your baseline is stable.

---

## Networking notes

- Works on plain DHCP.  
- Advanced setups: iMac as universal display node; Core node as primary compute; Supermicro as storage.  
- For Wi-Fi-first nodes (Huey-Portable), LTE can act as backup WAN; keep SSH access via keys.

---

## File & directory layout (reference)

```
~/huey/
├── bin/          # local scripts and launchers
├── config/       # *.toml configs (Huey, agents, backends)
├── logs/         # runtime logs
├── mem/
│   ├── sqlite/   # unified memory (SQLite db)
│   └── logs/     # memory event logs
├── models/       # LLMs, embeddings, TTS/STT assets (local)
└── media/        # demos, captures, artifacts
```

---

## Troubleshooting (first-boot cribs)

- **Desktop never logs in automatically:** Verify `gdm3` auto-login and that you are on **Xorg** not Wayland if on iMac 5K.  
- **Backlight stuck low:** Select the correct `/sys/class/backlight` device; many systems expose multiple.  
- **Audio routes to the wrong sink:** Find the PCH analog sink with `pactl list short sinks` and set default via script.  
- **GPU acceleration missing (AMD):** prefer Xorg, enable amdgpu early KMS via GRUB, and confirm Vulkan ICD is present.  
- **Boot is too quiet to debug:** remove splash, add `loglevel=4` (already set above).

---

## What’s next?

- Read **[[Architecture]]** for the Cloud Pyramid and agent layout.  
- See **[[Hardware]]** for validated parts and wiring notes.  
- Follow **[[Action Plan]]** for the October 31 update details.  
- Optional deep-dives: **Kernel Build Guide**, **LLM Setup (AMD/CPU)**, **Huey-Key Live USB**.

---

## FAQ (short)

**Q: Do I need multiple machines?**  
A: No. You can run everything on one AMD64 box and grow later.

**Q: Online models or offline?**  
A: Offline by default. APIs are optional and scoped.

**Q: Do I have to build a kernel?**  
A: Not for day one. Stock Debian works. Custom kernels are for power users.

**Q: Where does Huey store memory?**  
A: Unified memory is SQLite by default (see `~/huey/mem/sqlite/huey.db`) with append-only logs.

---

*Last updated:* 2025-10-25