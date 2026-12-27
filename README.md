# CPU Scheduling Simulator (TUI)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/Textual-TUI%20framework-00695C?style=flat-square" alt="Textual">
  <img src="https://img.shields.io/badge/Algorithms-7-informational?style=flat-square" alt="7 scheduling algorithms">
  <img src="https://img.shields.io/badge/Interface-TUI-informational?style=flat-square" alt="Terminal UI">
</p>

A terminal user interface for visualising **CPU scheduling algorithms**: enter a process set, pick an algorithm, and get a colour-coded Gantt chart plus a full waiting-time / turnaround-time results table. Built in Python with the [Textual](https://textual.textualize.io/) framework and a green-on-black terminal theme.

All seven scheduling algorithms are implemented from scratch — no simulation library — so the scheduling logic itself is readable and auditable.

![Round Robin simulation](docs/screenshots/round_robin.png)

---

## Algorithms Implemented

| Key | Algorithm | Preemption |
|---|---|---|
| `FCFS` | First-Come, First-Served | Non-preemptive |
| `SJF` | Shortest Job First | Non-preemptive |
| `SRT` | Shortest Remaining Time | Preemptive |
| `RR` | Round Robin (configurable quantum) | Preemptive |
| `PRI-NP` | Priority Scheduling | Non-preemptive |
| `PRI-PRE` | Priority Scheduling | Preemptive |
| `PRI-RR` | Priority + Round Robin | Preemptive, per priority class |

Each algorithm returns a **Gantt timeline** (with explicit `IDLE` segments when the CPU has nothing runnable) and per-process **start / completion / waiting / turnaround** times.

---

## Verified Output

The scheduling logic was checked against standard textbook cases — the Silberschatz set `P1 (arrival 0, burst 24)`, `P2 (1, 3)`, `P3 (2, 3)`:

| Algorithm | Avg waiting time produced | Textbook expected |
|---|---|---|
| FCFS | **16.00** | 16.00 |
| SJF (non-preemptive) | **16.00** | 16.00 |
| SRT (preemptive) | **2.67** | 2.67 |
| Round Robin, quantum 4 | **4.67** | 4.67 |

Priority ordering was also verified: with the default *lower number = higher priority* convention, four priority processes (`pri 3, 1, 4, 2`) resolve in the expected order `P2 → P4 → P1 → P3` under `PRI-NP`, `PRI-PRE`, and `PRI-RR`.

---

## Features

- **Gantt chart** — per-process colours, auto-scaled bar widths, a numeric time axis, and a legend.
- **Results table** — PID, arrival, burst, priority, start, completion, waiting time, turnaround time, plus average waiting time and average turnaround time.
- **Editable process table** — add / remove / clear rows; between 3 and 12 processes enforced.
- **Input validation** — rejects empty or duplicate PIDs, non-integer fields, negative arrival times, zero or negative burst times, and non-positive quanta, reporting an inline status message instead of crashing.
- **Priority convention toggle** — a switch flipping between *lower number = higher priority* (default) and *higher number = higher priority*; the results table states which convention was applied.
- **Collapsible panels** — Gantt chart and results table toggle independently.
- **Fully keyboard-driven** — every action is reachable without a mouse.
- **Dependency guard** — exits with a clear install instruction instead of a traceback when `textual` is missing.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `R` | Run simulation |
| `A` | Add process row |
| `D` | Remove last process row |
| `C` | Clear all rows |
| `1` | Toggle Gantt chart panel |
| `2` | Toggle results table panel |
| `←` `→` / `↑` `↓` / `Space` | Cycle the algorithm selector (when focused) |
| `Q` / `Ctrl+C` | Quit |

---

## Requirements

- **Python 3.9 or newer**
- **Textual** (pulls in Rich automatically)

## Installation

```bash
pip install -r requirements.txt
```

## Running

**Option 1 — Python (recommended):**

```bash
python ManlutacMennardEzekiel3A_cpu_scheduler_tui.py
```

**Option 2 — Prebuilt Windows executable:**

Double-click or run `ManlutacMennardEzekiel3A_cpu_scheduler_tui.exe`. No Python installation required; Windows only.

The app starts with three sample processes (`P1 0/6/3`, `P2 2/4/1`, `P3 4/8/2`), so a simulation is one keypress away.

---

## Usage Walkthrough

1. Edit the **PID / Arr / Bst / Pri** fields in the left panel, or press `A` to add a row.
2. Cycle the **Scheduling Algorithm** selector to the algorithm you want.
3. For Round Robin variants set the **Quantum**; for the priority algorithms flip the **Higher # = Better Priority** switch to match your convention.
4. Press `R`. The title bar reports the algorithm and both averages, and the Gantt chart and results table render immediately.
5. Press `1` or `2` to collapse a panel when you want more room.

Example — Round Robin with quantum 3 on the sample processes:

```text
Gantt Chart  --  Round Robin
|  P1  |  P2  |  P1  |  P3  |   P2   |    P3    |
0      3      6      9     12       13         18

Avg WT = 5.33      Avg TAT = 11.33
```

![Priority + Round Robin simulation](docs/screenshots/priority_rr.png)

---

## Video Demonstration

A recorded walkthrough of the simulator in action:
<https://drive.google.com/file/d/1eKlwz0DUE9CFjSD1FB-Zl8co-lCeG-va/view?usp=sharing>


---

## Project Structure

```text
cpu-sched-simulator/
├── ManlutacMennardEzekiel3A_cpu_scheduler_tui.py    # Algorithms + Textual TUI (single file)
├── ManlutacMennardEzekiel3A_cpu_scheduler_tui.exe   # Prebuilt Windows executable
├── requirements.txt                                 # Python dependencies
└── docs/screenshots/                                # Captured application screenshots
```

Responsibilities inside the single source file:

| Section | Responsibility |
|---|---|
| `Process` | Process model (`__slots__`-based) plus computed scheduling fields |
| `fcfs` / `sjf` / `srt` / `round_robin` / `priority_np` / `priority_pre` / `priority_rr` | The seven scheduling algorithms |
| `run_algorithm` | Dispatcher routing the selected key to the correct algorithm |
| `compute_stats` | Average waiting time and average turnaround time |
| `render_gantt` / `render_table` | Gantt and results rendering via Rich `Text` |
| `CSS` | Complete terminal theme (green on black) |
| `AlgoSelect` | Clickable, keyboard-cyclable algorithm selector widget |
| `ProcessRow` | Editable process input row widget |
| `CPUSchedulerTUI` | App entry point: layout, state, validation, key bindings |

## Implementation Notes

- Algorithms deep-copy the input list before running, so re-running a simulation never mutates your entered data.
- Ties break deterministically (burst/priority → arrival → PID), which keeps output reproducible run to run.
- Gantt bars merge consecutive runs of the same process, so preemption at a boundary does not produce duplicate segments.
