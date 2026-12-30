# 🛠️ RTL / ASIC Learning — Toolchain Status

> This list separates tools actually used from tools included inside a larger flow and tools planned for later. Installing or invoking a tool once does not imply proficiency.

## ✅ Currently Available / Used in the Workflow

| Tool | Current status | Use / note |
|---|---|---|
| WSL2 + Ubuntu | **In use** | Main Linux environment for commands, development and builds. |
| Bash / core Linux utilities | **In use** | Navigate the workspace, inspect files, run builds and diagnose tool output. |
| Git + GitHub | **In use** | Version control, project history, repository and README maintenance. |
| Make / Makefile | **In use** | Repeatable project commands; the Verilog-Fundamentals repo has Makefile automation. |
| Verilator | **In use — lint / simulation** | Used for strict RTL diagnostics, top-module selection, `--binary --timing` and waveform traces. Check locally with `verilator --version`. |
| GTKWave | **Available / used** | Waveform inspection for simulation debugging where a compatible trace is generated. |
| Icarus Verilog / VVP | **In use — 50 RTL challenges** | Compiles and runs the challenge testbenches, including recent sequential reset comparisons. |
| Python 3 | **Available / learning for verification** | Used with cocotb in existing sequential examples; deepen Python fundamentals and independent reference models. |
| Docker | **In use** | Runs the OpenROAD Flow Scripts environment without installing the entire flow natively. |
| C/C++ build toolchain | **Available** | g++ and build tooling used by compiled simulation/build workflows. |

## 🧪 Used Through an Integrated RTL-to-GDSII Flow

| Tool / platform | Evidence and accurate status |
|---|---|
| OpenROAD Flow Scripts (ORFS) | A flow was run in Docker for the 6-to-64 decoder project. Flow use is demonstrated; in-depth stage/report interpretation remains to be learned. |
| Yosys | Used as the synthesis stage within the ORFS flow. **Standalone Yosys scripting and independent report/netlist analysis remain next steps.** |
| OpenROAD | Used through ORFS for physical-design stages and generation of output artifacts. This does not itself prove timing closure or signoff. |
| Nangate45 | Platform/standard-cell library selected for the introductory flow. It is a learning platform, not a claim about a production process node. |
| OpenSTA / timing stage | Timing checks appeared in the flow output, including a warning that clock `*` was not found. Learn proper SDC constraints and standalone timing reports before making timing-closure claims. |

Flow evidence: [RTL-to-GDSII Decoder project](https://github.com/CodeWithOmsai77/RTL-to-GDSII-Projects/tree/main/Workflow/01_Decoder_6to64).

**Important:** generated GDS/ODB/DEF files demonstrate a flow run; they do not alone prove DRC/LVS cleanliness, valid timing constraints, timing closure or fabrication signoff.

---

## 🔄 Current Tool-Learning Priority

1. **Finish RTL Projects 18–20** using Icarus/VVP, Verilator lint, self-checking testbenches and GTKWave.
2. **Study SystemVerilog and sequential timing** in depth before starting Project 21.
3. **Strengthen Python and cocotb** with reusable verification models and repeatable regressions.
4. **Standalone Yosys:** script synthesis, analyze statistics and inspect the netlist.
5. **OpenSTA and OpenROAD:** SDC constraints, setup/hold reports, critical paths and physical checks.

## ➡️ Next / Not Yet Confirmed as In Use

| Tool | Planned purpose | Status |
|---|---|---|
| cocotb | Python-driven RTL testbenches and regression | **Used in RTL-to-GDSII examples**; deeper reusable regressions planned after Project 20. |
| Verible | SystemVerilog lint/format workflow | **Later**; installation and current use have not been confirmed. |
| SymbiYosys | Formal verification experiments | **Later**, after RTL and assertion fundamentals. |
| OpenLane / SKY130 | Alternative educational RTL-to-GDSII platform/PDK | **Later**; not the current active flow. |
| Surfer | Alternative waveform viewer | Optional; use only if it adds value beyond current waveform workflow. |

## ⏸️ Optional / Not Needed for the Current Stage

- Paid simulators such as Questa/ModelSim or VCS: useful in industry contexts, but not required for the current open-source learning path.
- Embedded/robotics/PCB toolchains: keep these in the optional track until the core RTL/verification sequence is stronger.

## 🔗 Related Notes

- [Main progress dashboard](README.md)
- [Detailed learning checklist](Shortlisted_ProgressTracker.md)
- [Project portfolio](PROJECTS.md)