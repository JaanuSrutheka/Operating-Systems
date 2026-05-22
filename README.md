# 🖥️ Adaptive Behaviour-Aware CPU Scheduling Simulator

An advanced C++ simulator and real-time observer designed to model and evaluate **ML-driven adaptive CPU scheduling**. Built on the principles established in the research paper **IJCTT-V43-N1-2017**, this system passively monitors live Linux processes via `/proc`, classifies their behavioral profiles using *k*-Nearest Neighbors (KNN), predicts future CPU burst times using Shortest Time Slice (STS) logic, and recommends optimal process scheduling parameters.

The simulator features a high-performance C++ backend that interfaces with `/proc` and exports rich system metrics to a **beautiful, fully-interactive, dark-mode HTML Dashboard** containing dynamic Chart.js visualizations.

---

## 🚀 Key Features

*   **⚡ Live Linux `/proc` Observer:** Low-overhead, real-time scanning of active processes directly from `/proc` (`stat`, `statm`, `status`, `cmdline`).
*   **🧠 Machine Learning Engine (*k*-NN Classifier):** Utilizes a 6-dimensional feature vector to classify processes into **Interactive**, **Daemon**, and **Batch** categories.
*   **⏱️ STS Burst Time Predictor:** Estimates future process burst times and calculates adaptive Shortest Time Slice (STS) classes (ranges from 1 to 20 ticks, where 1 tick = 50ms).
*   **📊 Scheduling Mismatch Dashboard:** Computes a **Mismatch Score (0–100%)** quantifying how far the host Operating System's real priority and nice levels diverge from the ML's recommended scheduling parameters.
*   **📈 Elegant HTML & JSON Outputs:** Automatically compiles real-time system snapshots, mismatch analytics, process queues, and Chart.js graphs into a production-grade dark-themed dashboard (`report.html`) and structured data (`snapshot.json`).
*   **⚙️ Custom Heuristic Fallback:** Features robust command-name pattern matching for seamless scheduling categorization on new or unknown environments.

---

## 🛠️ The ML Scheduling Model

The simulator forms a **6D Feature Vector** for each process based on physical memory footprint and runtime system signals:
$$\text{Feature Vector} = \big[ \text{vsize}, \text{text\_size}, \text{endcode}, \text{VmLib}, \text{rss}, \text{faults + context switches} \big]$$

### 🏷️ Behavioral Classification
*   **🟢 Interactive (Class 0):** Highly responsive processes (e.g., shells like `bash`/`zsh`, text editors like `vim`). Assigned short, high-frequency time slices to guarantee low latency.
*   **🟡 Daemon (Class 1):** Background system services (e.g., `systemd`, `sshd`, `dbus`). Scheduled with medium time slices to balance latency and throughput.
*   **⚪ Batch (Class 2):** Heavy throughput-oriented processes (e.g., compilers like `gcc`, `make`, `python` runtimes). Given long time slices to maximize CPU utilization efficiency.

---

## 📂 Project Architecture

*   **`passive_monitor.cpp`** — The core high-performance C++ engine that scans `/proc`, runs the KNN classification engine, performs burst predictions, and generates HTML/JSON outputs.
*   **`Makefile`** — Simple, pre-configured compiler automation rules (`make`, `make clean`, `make demo`).
*   **`scheduler_history.csv`** — The offline learning dataset containing calibrated process metrics used to initialize the KNN engine.
*   **`test_visibility.sh`** — A bash testing script that spawns a busy-loop process, measures the scheduler's reactive classification, and kills the process afterward.
*   `.gitignore` — Configured to keep the repository clean of compiled binaries (e.g., `a.out`, `monitor`, `passive_monitor`) and transient reports.

---

## ⚡ Quick Start

### 📋 Prerequisites
*   A Linux environment (or **WSL / Windows Subsystem for Linux**) with `g++` (supporting C++17) and `make` installed.

### 🏗️ 1. Compile the Simulator
Compile the source code using the provided `Makefile`:
```bash
make
```

### 🏃 2. Run the Simulator
Run a single passive snapshot of the top 15 processes (ordered by CPU usage):
```bash
./passive_monitor
```

### 🎨 3. Generate the HTML Dashboard & JSON Export
Compile a detailed scheduling evaluation and launch the interactive web dashboard:
```bash
# Runs the compiler and outputs snapshot files
make demo
```
*This command generates **`snapshot.json`** and **`report.html`** in your project folder.*

### 🔄 4. Live Monitoring Mode
Run the simulator in loop-refresh mode to observe scheduler dynamics in real-time (e.g., refresh every 3 seconds):
```bash
./passive_monitor --loop 3
```

### 🧹 5. Clean Build Files
Remove all compiled binaries and temporary reports to clean the repository:
```bash
make clean
```

---

## 🔬 Scientific & Academic Reference
This simulator is a concrete implementation of:
> *Adaptive Behaviour-Aware CPU Scheduling using Machine Learning Techniques.*  
> **Paper ID / Reference:** IJCTT-V43-N1-2017

Developed to visualize and simulate ML enhancements over standard Linux Completely Fair Schedulers (CFS) by correlating real-time OS states with intelligent class predictions.
