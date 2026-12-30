# 🧭 RTL / ASIC Engineering — Progress Tracker

> **Primary goal:** Build demonstrable RTL design and verification skills, then deepen understanding of the ASIC flow.
> **Method:** Specification → architecture/truth table → RTL → self-checking testbench → lint → simulation → waveform/debug → synthesis/physical flow where applicable.

Use this page as the dashboard. The detailed checklist lives in [Shortlisted_ProgressTracker.md](Shortlisted_ProgressTracker.md); the project portfolio and tool inventory are maintained separately so the same status is not duplicated across long roadmaps.

---

## 📍 Current Status

| Area | Status | Current evidence / next action |
|---|---|---|
| Combinational RTL foundations | ✅ **Completed foundation** | Gates, MUX/DEMUX, encoder/decoder designs, including hierarchical designs, are in [Verilog-Fundamentals](https://github.com/CodeWithOmsai77/Verilog-Fundamentals). |
| Basic sequential RTL | ✅ **Foundation completed** | D flip-flop and resettable D flip-flop examples are present in the Verilog repository. Continue with additional sequential designs. |
| Verilator workflow | 🔄 **In Progress** | Icarus Verilog/VVP runs challenge testbenches, while Verilator provides strict lint and an additional simulation path. Focus on diagnostics, build options, and trace workflows. |
| 50 RTL Design Challenges | 🔄 **In Progress** | Projects 01–17 have been committed to the [challenge repository](https://github.com/CodeWithOmsai77/50-RTL-Design-Challenges). Projects 18–20 remain in the beginner roadmap. The count reflects implemented folders, not 17 fully verified designs. The [project tracker](https://github.com/CodeWithOmsai77/50-RTL-Design-Challenges/blob/main/docs/PROGRESS.md) distinguishes verified projects from those still in review. |
| RTL-to-GDSII flow | 🧪 **Introductory flow run** | A 6-to-64 decoder flow produced GDS, ODB, DEF and a layout image using OpenROAD Flow Scripts and the Nangate45 platform. Timing closure/signoff has **not** been established. |
| Python verification / cocotb | 🔄 **Continue progressively** | Cocotb tests have already been used for sequential examples. Strengthen Python and build reusable, self-checking verification after the core RTL challenge work. |
| Standalone synthesis and timing analysis | ➡️ **Next, after RTL foundations** | Yosys was exercised as part of the ORFS flow; learn its independent command flow and reports. Timing analysis needs explicit constraints and report interpretation. |

---

## 🎯 Recommended Learning Order

1. **Finish RTL challenge Projects 18–20:** shift register, counter and modulo-10 counter debugging; verify reset behavior, clock edges, and corner cases.
2. **Pause before Project 21:** deeply review sequential digital electronics, propagation/setup/hold timing, reset and waveform interpretation.
3. **Study SystemVerilog RTL and verification:** `logic`, `always_ff`, `always_comb`, arrays, enumerations, interfaces, assertions and reusable testbench patterns.
4. **Strengthen Python and cocotb:** write independent reference models, deterministic regressions and useful failure reports.
5. **Resume Projects 21–50**, then deepen standalone Yosys, OpenSTA constraints/reports and OpenROAD physical-design checks.

Keep the order deliberate. Tool availability, demonstrated use and proficiency are different. The [challenge progress table](https://github.com/CodeWithOmsai77/50-RTL-Design-Challenges/blob/main/docs/PROGRESS.md) remains the verification-status source of truth.

---

## 📂 Tracker Documents

- [Detailed learning checklist](Shortlisted_ProgressTracker.md) — current status, sequence and completion criteria.
- [Project portfolio](PROJECTS.md) — implemented projects, active work and next RTL milestones.
- [Toolchain status](Software.md) — tools in active use, tools used through an integrated flow and tools still to learn.
- [Linux + Git command reference](🐧LINUX%20+%20GIT%20COMMAND%20LIST.md).
- [Linux course notes (PDF)](Linux_Course_Notes.pdf).

## 🧪 Evidence-First Progress

Statuses use **Completed / In Progress / Next / Optional** instead of guessed percentages. A source file existing is evidence of implementation, but a project is only called verified when its testbench has been run and its expected behaviour checked. An RTL-to-GDSII run is not described as signoff unless timing, physical checks and their reports support that claim.

## 🧭 Optional Tracks

Embedded systems, STM32, PCB design, robotics/ROS 2, computer vision and industrial automation remain useful interests, but they are **optional / later tracks**. They should not displace the current RTL/ASIC learning sequence.

## 50 RTL Design Challenges

A structured problem-solving track now supplements the existing project repositories. The 138-page workbook defines 50 Verilog-2001 challenges across three levels:

- **Beginner (01–20):** combinational logic, arithmetic, storage, reset and introductory debugging.
- **Intermediate (21–40):** parameterized designs, FSMs, handshakes, FIFO, UART, register files and integration.
- **Advanced (41–50):** asynchronous FIFO/CDC, arbitration, APB, pipeline control, datapaths and a packet-processing capstone.

**Completion standard:** independently derive the architecture, write synthesizable RTL, create a self-checking Verilog testbench, run simulation, inspect waveforms, debug failures and explain the implementation. AI hints are allowed; complete AI-generated solutions do not count as independently solved.

Implementation files and verification notes are maintained in the existing [50-RTL-Design-Challenges](https://github.com/CodeWithOmsai77/50-RTL-Design-Challenges) repository. Its [progress tracker](https://github.com/CodeWithOmsai77/50-RTL-Design-Challenges/blob/main/docs/PROGRESS.md) is the source of truth for individual challenge status. Existing fundamentals and RTL-to-GDSII repositories remain separate.
