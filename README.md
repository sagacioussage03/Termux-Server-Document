# 📱 Xiaomi 11 Lite 5G NE — Headless Server Node

> A documentation of transforming a Snapdragon 778G Android device into a 24/7 dedicated, rooted headless server.

---

## Table of Contents

- [Hardware Specs](#-hardware-specs)
- [Setup Chronology](#-setup-chronology)
- [Repository Map](#-repository-map)
- [File System Architecture](#-file-system-architecture)
- [Active Services & Projects](#️-active-services--projects)
- [Scheduled Tasks (Cron Jobs)](#-scheduled-tasks-cron-jobs)
- [Network & IP Addresses](#-network--ip-addresses)
- [Remote Access (SSH)](#-remote-access-ssh)
- [Boot Automation](#-boot-automation-termuxboot)

---

## 🛠 Hardware Specs

| Component | Detail                                        |
| --------- | --------------------------------------------- |
| **Model** | Xiaomi 11 Lite 5G NE (`lisa` — India)         |
| **CPU**   | Snapdragon 778G (Octa-core)                   |
| **RAM**   | 8 GB LPDDR4X                                  |
| **Storage** | 128 GB UFS 2.2                              |
| **Status** | Bootloader Unlocked · Rooted (Magisk)        |

---

## 🏗 Setup Chronology

### Phase 1 — Hardware Unshackling

1. **Bootloader Unlocking** — Completed 168-hour security cooldown on **March 8, 2026**.
2. **Kernel Patching**
   - Sourced official Fastboot ROM `V14.0.8.0.TKOINXM`.
   - Extracted `boot.img` and patched via **Magisk v26+**.
   - Flashed via PC:
     ```bash
     fastboot flash boot magisk_patched.img
     ```
3. **Superuser Activation** — Use `su` to enter super-user mode and `exit` to leave.

### Phase 2 — Server Foundation

| Layer              | Detail                                                                 |
| ------------------ | ---------------------------------------------------------------------- |
| **Connectivity**   | `openssh` configured on port `8022`                                    |
| **Persistence**    | `termux-wake-lock` active (prevents CPU scaling / deep sleep)          |
| **Hardware Bridge** | `termux-api` integrated for system-level hardware calls               |
| **Root Access**    | Superuser permissions granted to Termux for low-level system control   |

---

## 🗺 Repository Map

Each project is its own git repository. On the phone they all live side by side under `~/projects/`. (On the PC they sit side by side in `VScode/Projects/`.)

| Repo | Role | Ports |
|------|------|-------|
| **Termux-Server-Document** | This repo: documentation of the server node | — |
| **[Synapse](../Synapse)** | Central controller: dashboard to manage services, cron jobs, hardware and system health | API `8000`, UI `5173` |
| **[Dendrite-LLM](../Dendrite-LLM)** | Self-hosted LLM chat app (managed by Synapse) | API `8001`, UI `3000` |
| **[Dendrite-cron-jobs](../Dendrite-cron-jobs)** | Scheduled scripts run by `crond` (managed by Synapse's Cron tab) | — |

Supporting services (not separate repos): PostgreSQL `5432`, Ollama `11434`, `sshd` `8022`, optional IP Webcam `8081`.

```
                    ┌────────────── Synapse ───────────────┐
 browser ──────────▶│  dashboard · services · cron · health │
                    └──┬──────────┬───────────┬────────────┘
                       │          │           │
              start/stop     edits crontab   termux-api
                       │          │           │
        ┌──────────────┼───┐      ▼           ▼
        ▼              ▼   ▼   Dendrite-   torch / TTS /
   PostgreSQL        Ollama  Dendrite-LLM   cron-jobs   vibrate
                       ▲        │   │
                       └────────┘   └──▶ PostgreSQL
```

---

## 📂 File System Architecture

| Path                                            | Description                                                         |
| ----------------------------------------------- | ------------------------------------------------------------------- |
| `/data/data/com.termux/files/`                  | App root                                                            |
| `~/` (`/data/data/com.termux/files/home`)       | User home (`$HOME`)                                                 |
| `/data/data/com.termux/files/usr/`              | System prefix (`$PREFIX`) — where packages like `python` are installed (viewable under superuser) |
| `~/storage/shared` → `/storage/emulated/0/`    | Shared storage (Android internal storage)                           |
| `~/projects/Synapse/`                           | Synapse controller (backend + frontend, `venv-Synapse/` inside)     |
| `~/projects/Dendrite-LLM/`                      | Dendrite-LLM app (`.pids/` holds its PIDs and logs)                 |
| `~/projects/Dendrite-cron-jobs/`                | Cron job scripts (read by crond and by Synapse)                     |
| `~/projects/ollama-logs/ollama.log`             | Ollama log, written when Synapse starts Ollama                      |
| `~/.termux/boot/`                               | Termux:Boot scripts (`start-sshd`, `start-crond`)                   |

---
## 🎨 Ambient Visuals (The "Wall-Mount" Mode)

To prevent AMOLED burn-in and maintain a "Cyberpunk" aesthetic, a rotation script is used to alternate between procedural art and system visuals.

### Visual Configuration:
- **Digital Forest:** `cbonsai -l -i -w 3`
  - Procedural ASCII growth with a 3-second interval between generations.
- **Matrix Rain:** `cmatrix -s -b`
  - Bolded digital rain in screensaver mode.

## 🔄 Process Control: The Cycle Logic

- **Execution Strategy:** Backgrounding with PID tracking.
- **Workflow:** 
  - `cbonsai ... &`: Launches procedural art as a background task.
  - `$!`: Captures the Process ID for targeted termination.
  - `kill $PID`: Ensures clean exit of ncurses-based animations before the next cycle.
- **Stability:** Using `sleep` instead of `timeout` to prevent IO-blocking and blank screens on Android 13/14.

## ⚙️ Active Services & Projects

This node hosts several foundational services and full-stack projects.

### 🛠️ Core Utilities

| Service               | Detail                                                                     |
| --------------------- | -------------------------------------------------------------------------- |
| **SSH Daemon**        | Started via `sshd` for remote PC access                                    |
| **Python Environment**| Python 3.x initialized                                                     |
| **Process Monitoring**| `btop` (root-enabled). Path: `/data/data/com.termux/files/usr/bin/btop` (Type `su` first, then run absolute path) |
| **Power Management**  | ACCA (Advanced Charging Controller) — battery bypass at 60% charge (40-60)         |

### 🐘 PostgreSQL Database Service

Primary relational database service running locally on Xiaomi 11 Lite 5G NE via Termux.

| Property | Value |
| :--- | :--- |
| **Engine** | PostgreSQL 18.2 (`aarch64-android`) |
| **Host** | `127.0.0.1` |
| **Port** | `5432` |
| **User** | `u0_a21` |
| **Data Path** | `/data/data/com.termux/files/usr/var/lib/postgresql` |

**Service Management** (also available from the Synapse Services page):
- **Start:** `pg_ctl -D $PREFIX/var/lib/postgresql start`
- **Stop:** `pg_ctl -D $PREFIX/var/lib/postgresql stop`
- **Status:** `pg_ctl -D $PREFIX/var/lib/postgresql status`

> [!NOTE]
> The service is bound to localhost for security. To access from a PC in the future, use an SSH tunnel on port `8022`.

### 🦙 OLLAMA - Local LLM Server

Local Large Language Model server running on the device.

**Service Management:**
- **Start:** 
  ```bash
  nohup env OLLAMA_HOST=0.0.0.0 ollama serve > ollama.log 2>&1 &
  ```
  *(Starts in the background and logs output to `ollama.log` in the current directory)*
- **Stop:** `pkill ollama`
- **Port:** `11434`
- **From Synapse:** the Services page starts Ollama the same way (`OLLAMA_HOST=0.0.0.0`) and logs to `~/projects/ollama-logs/ollama.log`.

### 🧠 Project Synapse

**Project Synapse** is the central *Smart Hub*: one dashboard that controls everything else on this node. Full documentation: [Synapse/README.md](../Synapse/README.md).

| Aspect                  | Detail                                                              |
| ----------------------- | ------------------------------------------------------------------- |
| **Role**                | Headless "Jarvis"-style controller for the whole node               |
| **Stack**               | FastAPI backend (`:8000`) + React 19 / Vite 7 frontend (`:5173`)    |
| **Pages**               | Dashboard · Live Feed · Health · Services · Cron                    |
| **Manages**             | PostgreSQL, Ollama and Dendrite-LLM (start/stop with dependency checks), cron jobs and the `crond` daemon |
| **Hardware Integration**| `termux-api`: torch, TTS, vibration, battery                        |

```bash
cd ~/projects/Synapse
./start_bg.sh     # backend + frontend in the background (PIDs in synapse.pid)
./stop.sh
```

Open `http://<phone-ip>:5173` from any device on the LAN.

### 🌿 Dendrite-LLM

A self-hosted LLM chat application built for **Android (Termux)**, powered by **Ollama** and **PostgreSQL**.

| Layer    | Technology                                   |
|----------|----------------------------------------------|
| Frontend | React 19, Vite 6, Tailwind CSS v4 (`:3000`)  |
| Backend  | Python 3.13, FastAPI, SQLAlchemy, httpx (`:8001`) |
| Database | PostgreSQL                                   |
| LLM      | Ollama (llama3.2:3b, configurable)           |
| Platform | Android Termux (aarch64)                     |

Start/stop with `~/projects/Dendrite-LLM/start.sh` / `stop.sh`, or from Synapse. It requires PostgreSQL and Ollama to be running. Docs: [Dendrite-LLM/README.md](../Dendrite-LLM/README.md).

---

## ⏰ Scheduled Tasks (Cron Jobs)

Recurring tasks are managed by **`crond`** (from the `cronie` package), which reads the user's crontab and executes bash scripts on a defined schedule.

### How It Works

```
crond (daemon) ──reads──▶ crontab (schedule file) ──triggers──▶ scripts (~/projects/Dendrite-cron-jobs/)
```

### Service Management

| Action | Command |
|---|---|
| **Start** | `crond` |
| **Stop** | `pkill crond` |
| **Status** | `pgrep crond && echo "Running" \|\| echo "Not running"` |
| **View jobs** | `crontab -l` |
| **Edit jobs** | `crontab -e` |

> [!NOTE]
> `crond` is started automatically on boot via `~/.termux/boot/start-crond`.

### Active Cron Jobs

| Job | Schedule | Expression | Description |
|---|---|---|---|
| **Stand-Up Reminder** | Every hour, 8 AM – 10 PM | `0 8-22 * * *` | Vibration + TTS voice alert reminding you to get up from your chair |
| **News Reader** | Daily 8:05 AM | `5 8 * * *` | Spoken briefing: time, weather (Pune), market snapshot, India/World/Tech headlines, quote |
| **Battery Checker** | Every 15 min | `2,17,32,47 * * * *` | TTS alert to plug in the charger when battery < 15% and discharging |

> [!TIP]
> Scripts, setup instructions and Synapse integration details are in the [Dendrite-cron-jobs](../Dendrite-cron-jobs/README.md) repo. The Synapse **Cron** tab can toggle each job and start/stop `crond`.

---

## 🌐 Network & IP Addresses

The phone gets its address from the router via DHCP, so it can change after a reboot, a router restart or a long Wi-Fi disconnect. Different address values are currently written in different places:

| Where | Value | Effect if stale |
|-------|-------|-----------------|
| `C:\Users\achyu\.ssh\config` (`xiaomi-server`) | `192.168.1.112` | `ssh xiaomi-server` fails |
| `Dendrite-LLM/frontend/.env` (`VITE_API_BASE_URL`) | `192.168.1.6:8001` | Chat UI loads but cannot reach its API |
| `Synapse/frontend/.env` and `.env.local` (`VITE_API_BASE`) | `192.168.1.2:8000` | Dashboard loads but cannot reach its API (and Live Feed breaks) |

Only one of these can match the phone at a time, so at least some of them are out of date. Check the current address with `ifconfig` or `termux-wifi-connectioninfo` on the phone.

### How to stop chasing the IP

1. **DHCP reservation (recommended).** In the router's admin page, bind the phone's MAC address to a fixed IP (e.g. `192.168.1.112`). On Android, set the Wi-Fi network's *Privacy → MAC type* to **Use device MAC**. Otherwise the phone presents a random MAC and the reservation will not match. Then update the values above once.
2. **Let the browser decide.** Synapse already does this: if `VITE_API_BASE` is unset, it calls `http://<whatever host you typed>:8000`. Delete `VITE_API_BASE` from Synapse's `.env` files and it follows the IP automatically. The same approach can be applied to Dendrite-LLM's `client.js`.
3. **Hostname instead of an IP in SSH.** Android has no reliable mDNS (`.local`) responder, so use a router DNS entry if the router supports one.
4. **Overlay VPN (e.g. Tailscale).** Gives the phone a stable address that follows it across networks, which also helps for the "full home server" goal and remote access without opening router ports.

---

## 🔑 Remote Access (SSH)

### Quick Connect

SSH is pre-configured so you can connect with a single command:

```bash
ssh xiaomi-server
```

This works because of the SSH config entry at `C:\Users\achyu\.ssh\config`:

```
Host xiaomi-server
    HostName 192.168.1.112
    User u0_a386
    Port 8022
```

> [!NOTE]
> The `HostName` IP may change if the phone reconnects to the network. See [Network & IP Addresses](#-network--ip-addresses) for how to make it permanent.

### Optional: SSH Key Authentication

Set up SSH keys to skip the password prompt on every connection. *(Guide TBD)*

---

## 🚀 Boot Automation (Termux:Boot)

[Termux:Boot](https://wiki.termux.com/wiki/Termux:Boot) runs scripts automatically when the device boots.

### Setup

1. Create the boot scripts directory:
   ```bash
   mkdir -p ~/.termux/boot
   ```
2. Add a script (e.g. `~/.termux/boot/start-sshd`):
   ```bash
   #!/data/data/com.termux/files/usr/bin/bash
   termux-wake-lock
   sshd
   ```
3. Make it executable:
   ```bash
   chmod +x ~/.termux/boot/start-sshd
   ```

> [!TIP]
> If multiple scripts exist in `~/.termux/boot/`, they execute in **sorted (alphabetical) order**.

### Active Boot Scripts

| Script | Purpose |
|---|---|
| `start-sshd` | Acquires wake-lock and starts the SSH daemon |
| `start-crond` | Starts the cron daemon for scheduled tasks |

> Synapse, Dendrite-LLM, PostgreSQL and Ollama are **not** auto-started on boot. Start them by hand or from Synapse (`~/projects/Synapse/start_bg.sh`). Adding a `start-synapse` boot script is a natural next step.
