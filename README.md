# BOSS

https://drive.google.com/file/d/1dOiNLtBOGm-ZI5DuOnQacUltD5Crr_w7/view?usp=drivesdk

# KSAS: Kernel Security Analysis System 🛡️🐧

KSAS (Kernel Security Analysis System) is a **custom Linux kernel security framework** integrated into **Linux Kernel 6.1** for **runtime Use-After-Free (UAF) detection** and **container risk scoring**.

The framework introduces kernel-level instrumentation into the **SLUB allocator** and **scheduler**, enabling real-time monitoring of memory misuse and suspicious process behavior.

---

## 📌 Features

### 1. Use-After-Free (UAF) Detection
- Hooks added to Linux **SLUB allocator**
- Tracks memory free and allocation events
- Detects potential **UAF pointer reuse**
- Logs suspicious memory reuse patterns

### 2. Container Risk Scoring
- Scheduler-based runtime monitoring
- Assigns dynamic **risk scores (0–100)**
- Evaluates:
  - Privileged processes (UID 0)
  - Namespace usage
  - Kernel threads
  - Runtime task behavior

### 3. Runtime Observability
- Exposes kernel metrics through:

```bash
/proc/ksas_container_score
```

Example:

```bash
cat /proc/ksas_container_score
```

Output:

```bash
KSAS Container Risk Score: 42
```

---

# 🏗️ Architecture

```text
                    ┌─────────────────┐
                    │ Linux Kernel    │
                    │   (6.1)         │
                    └────────┬────────┘
                             │
          ┌──────────────────┴──────────────────┐
          │                                     │
          ▼                                     ▼
 ┌──────────────────┐                ┌────────────────────┐
 │ SLUB Allocator   │                │ Scheduler Hooks    │
 │ (mm/slub.c)      │                │ (sched/core.c)     │
 └────────┬─────────┘                └──────────┬─────────┘
          │                                     │
          ▼                                     ▼
 ┌──────────────────┐                ┌────────────────────┐
 │ UAF Detection    │                │ Container Scoring  │
 └────────┬─────────┘                └──────────┬─────────┘
          │                                     │
          └──────────────┬──────────────────────┘
                         ▼
                ┌─────────────────┐
                │ /proc Interface │
                └─────────────────┘
```

---

# 📂 Project Structure

```text
security/ksas/
├── Kconfig
├── Makefile
├── ksas_core.c
├── ksas_core.h
├── uaf_core.c
├── uaf_core.h
├── container_core.c
└── container_core.h

include/linux/
└── ksas.h
```

---

# ⚙️ Technologies Used

- **Language:** C
- **Kernel Version:** Linux 6.1
- **OS:** BOSS Linux
- **Kernel Components:**
  - SLUB Allocator
  - Scheduler Hooks
  - `/proc` filesystem
- **Build Tools:**
  - GCC
  - Make
  - GRUB
- **Concepts:**
  - Kernel Instrumentation
  - Runtime Monitoring
  - Use-After-Free Detection
  - Container Risk Analysis

---

# 🚀 Installation & Build

## Clone Linux source

```bash
git clone <repo>
cd linux-6.1
```

---

## Configure Kernel

```bash
make olddefconfig
```

Enable KSAS:

```bash
make menuconfig
```

Navigate:

```text
Security Options
    └── Kernel Security Analysis System (KSAS)
```

Enable:

```text
CONFIG_SECURITY_KSAS=y
CONFIG_KSAS_UAF=y
CONFIG_KSAS_CONTAINER_SCORE=y
```

---

## Build Kernel

```bash
make -j$(nproc)
```

---

## Install

```bash
sudo make modules_install
sudo make install
sudo update-grub
sudo reboot
```

---

# 🔍 Validation

Verify kernel:

```bash
uname -r
```

Check initialization:

```bash
dmesg | grep KSAS
```

Expected:

```bash
KSAS initialized
KSAS container scoring initialized
```

---

# 🧪 Testing

## Container Score

```bash
cat /proc/ksas_container_score
```

---

## Trigger Runtime Activity

```bash
sleep 5 &
ps
```

Check updated score:

```bash
cat /proc/ksas_container_score
```

---

## UAF Detection

Load test module:

```bash
sudo insmod uaf_test.ko
```

View logs:

```bash
dmesg | grep KSAS
```

Expected:

```bash
KSAS: UAF reuse detected ptr=...
```

---

# 📈 Key Outcomes

✅ Integrated custom security subsystem into Linux Kernel 6.1

✅ Implemented **2 runtime security features**
- UAF Detection
- Container Risk Scoring

✅ Added kernel hooks into allocator and scheduler

✅ Exposed runtime metrics through `/proc`

✅ Built and booted a **custom Linux kernel**

---

# ⚠️ Challenges Faced

During development, several low-level kernel issues were encountered and resolved:

- RCU stalls
- Kernel panics
- SLUB allocator crashes
- Linker errors
- Boot failures
- Console flooding
- Scheduler deadlocks

Resolving these required redesigning hooks to remain lightweight and safe in critical kernel paths.

---

# 👨‍💻 Author

**M Rahul Nahar**  
AI & ML Undergraduate | Systems Security Enthusiast | Linux Kernel Development

---

# 📜 License

This project is intended for **educational and research purposes**.
