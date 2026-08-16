# Real-Time Task Scheduler for Medical Sensor Monitoring (Linux)

A user-space real-time task scheduler simulator written in C, comparing **FIFO** and **EDF (Earliest Deadline First)** scheduling policies under a simulated hospital patient-monitoring workload (ECG, SpO2, blood pressure, EEG, respiration, temperature, glucose, etc.).

Built with POSIX threads on Linux to explore how scheduling policy affects deadline compliance when a system is overloaded — the kind of decision that matters in ICU-grade embedded monitoring.

## Why this exists

Patient monitors read multiple physiological sensors at different frequencies, each with its own real-time deadline (an ECG reading is far more urgent than a temperature reading). When the CPU has enough headroom, the scheduling policy barely matters. The interesting question is: **what happens when it doesn't?**

This project simulates both a comfortable load (4 sensors, ~75% CPU) and a deliberately overloaded one (15 sensors, ~200% CPU) to make that trade-off visible and measurable.

## How it works

- Each sensor runs as its own periodic POSIX thread (a *producer*). Every `period_ms`, it generates a realistic reading and submits it as a job to a shared queue.
- A single-CPU *consumer* thread pulls one job at a time off that queue — in FIFO or EDF order, chosen at runtime — and simulates processing it for `exec_ms`.
- Each sensor is single-buffered: if its previous reading hasn't been processed yet, a new one is dropped rather than piling up indefinitely. This mirrors how a real embedded sensor buffer behaves and keeps results meaningful even under sustained overload.
- Latency, deadline misses, and per-sensor success rate are tracked and exported to CSV.

```
Sensors (producers) ──> shared job queue ──> CPU worker (FIFO or EDF order) ──> metrics + CSV
   ECG, SpO2, ...          mutex + cond          usleep(exec_ms)
```

## Project structure

| File | Role |
|---|---|
| `sensor.h` / `sensor.c` | Sensor task definitions (period, deadline, exec time, priority) and realistic reading simulation |
| `scheduler.h` | Shared types (`job_t`, `job_queue_t`) and function declarations used by both algorithms |
| `scheduler_queue.c` | Thread-safe queue: init, push, pop, stop signaling (shared plumbing, algorithm-agnostic) |
| `scheduler_fifo.c` | FIFO job-selection policy |
| `scheduler_edf.c` | EDF job-selection policy |
| `metrics.h` / `metrics.c` | Latency, miss-rate tracking, terminal report, CSV export |
| `main.c` | CLI parsing, thread creation, orchestration |
| `Makefile` | Build rules |

## Build

```bash
git clone https://github.com/<your-username>/medical-rtos-scheduler.git
cd medical-rtos-scheduler
make
```

Requires `gcc` and POSIX threads (any Linux distro, including WSL2). No external dependencies.

## Usage

```bash
./medical_rtos --scheduler=FIFO|EDF --duration=SECONDS --output=FILE.csv [--extreme]
```

| Flag | Description | Default |
|---|---|---|
| `--scheduler=` | `FIFO` or `EDF` | `EDF` |
| `--duration=` | Test duration in seconds | `10` |
| `--output=` | CSV output path | `results.csv` |
| `--extreme` | Use the 15-sensor / ~200% CPU workload instead of the 4-sensor / ~75% workload | off |

### Examples

```bash
# Normal load, 4 sensors, ~75% CPU
./medical_rtos --scheduler=FIFO --duration=10 --output=test_fifo.csv
./medical_rtos --scheduler=EDF  --duration=10 --output=test_edf.csv

# Extreme load, 15 sensors, ~200% CPU
./medical_rtos --scheduler=FIFO --duration=15 --output=test_fifo_extreme.csv --extreme
./medical_rtos --scheduler=EDF  --duration=15 --output=test_edf_extreme.csv --extreme
```

Each run prints a per-sensor breakdown to the terminal and writes the same data to CSV for further analysis (LibreOffice, Excel, pandas, whatever).

## Sample output

```
=================================================================
 Rapport d'execution - Ordonnanceur : EDF
=================================================================
Capteur                  Exec   Misses    Taux%  Latence(ms)
-----------------------------------------------------------------
ECG_HeartRate             505      184   36.44%        17.34
...
-----------------------------------------------------------------
 EDF Global : 3636 executions | 1723 Misses | Taux reussite = 52.61%
=================================================================
```

## Findings

- **Under normal load (~75% CPU):** FIFO and EDF perform almost identically — both comfortably meet deadlines. Scheduling policy doesn't matter when there's headroom.
- **Under extreme load (~200% CPU):** the workload is mathematically unsatisfiable on a single CPU — no scheduler can hit 100%. What EDF does instead is **fail gracefully**: it consistently prioritizes the most time-critical sensors (ECG, SpO2) over less urgent ones (temperature, glucose), reducing misses on the sensors that matter most, exactly like triage. FIFO has no such awareness and treats every sensor as equally important, regardless of deadline.
- Absolute numbers vary by machine (CPU speed, thread scheduling overhead, virtualization), but the FIFO-vs-EDF *relative* pattern — EDF favoring critical sensors under contention — holds consistently.

## Background

Built as a systems/embedded course project exploring real-time scheduling theory (Liu & Layland, 1973) applied to a concrete, safety-relevant domain: medical sensor monitoring under Linux.

## License

MIT
