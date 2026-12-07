# Project Repositories Summary

> **Disclaimer: not for use in real hardware as is.** These repositories are design-verification and
> research projects. Their RTL, testbenches and models are based on industry standards (Arm AMBA
> AXI/APB/CHI, UCIe, PCI Express and Intel PIPE, CXL, JEDEC DDR/LPDDR5X, DFI, OCP BoW, IEEE 802.3dj,
> TileLink). None of them may be used in a real hardware project (silicon, FPGA or any shipping
> product) unless that project meets the requirements of the standards it is based on: obtaining the
> specifications under their terms, and any membership, licensing, compliance or conformance testing
> and certification the standards bodies require. Passing the tests in these repos does not establish
> compliance with any standard. The material is provided as is, without warranty of any kind. Every
> repo's README carries the same disclaimer, naming its own standards (merged 2026-12-06).
>
> Current status of the 16 RTL/DV repos and the shared `dv-swarm-kit` (kit version, random
> regression, Railway metrics) is tracked in [`DV_REPOS_STATUS.md`](DV_REPOS_STATUS.md)
> (snapshot 2026-12-07).

**Snapshot dates** here (the **inspected on** line, maintenance section headings, and **Verification stamp**) use **this workstation's local calendar day** — i.e. what `date` reports under your current **`TZ`** / system clock — **not** UTC, unless a note says otherwise.

This directory contains 21 Git repositories. The notes below reflect each repo's local `README.md`, top-level files, and Git status as inspected on **2026-08-27**.

## 2026-10-13 make-target consistency sweep

- **Scope:** all 18 RTL/DV repos (the `RTL_REPOS` list in the root `Makefile`) now expose the same root targets — `help`, `lint`, `sim`, `regress`, `coverage`, `formal`, `ci`, `stress`, `clean` — and bare `make` prints `help` everywhere. The contract, stub rules and per-repo status table are in **`DV_STANDARDS.md`**.
- **What changed per repo** (one PR each, all merged; Makefile-only except one CI line): `stress` added (alias of the existing random tier, else an `[STRESS] n/a` stub); `formal` no longer exits 127 when `sby` is missing (`ucie-cxl-bridge`, `cxl_lpddr5x_bridge`, `chi-to-cxl-bridge`, `chi-to-ucie-bridge`, `eth-dj-to-pcie-pipe-bridge`); `si5_prep` gained `lint`/`regress`/`coverage`/`formal`/`ci` and a license-free `sim` fallback; `uvm_review`, `apb-to-mem-all-py` and `apb-to-mem-bazel` gained `formal` stubs (`uvm_review` also a real `sim`); `IP-ucie-rdi-to-pcie-pipe` and `chi-to-bow-bridge` default to `help` (`chi-to-bow-bridge` CI now runs `make all`).
- **Workspace tooling:** `make audit` checks every standard target and the `help` default goal in every repo via make's rule database; `make repos-<target>` runs one standard target across all repos and lists failures (`make regress` is an alias).
- **No RTL, testbench or existing recipe semantics changed.** Open item: `make audit` still warns about a `cocotb` pin mismatch (`dv_env.mk` pins 1.8.1; one repo's CI uses 1.9.2).

## 2026-05-09 maintenance update

- Re-surveyed all nine sub-repos for newest commits, branch alignment, and working-tree noise.
- **Verification stamp:** on **2026-05-09**, each clone matches **`origin`** (**ahead 0 / behind 0**) and local dirt matches the **Repository notes** section (`NOTES` in four repos; see notes) where called out.
- **Plan files added:** `IP-axi-to-2apbs`, `MiT_capstone_beetle_kill`, `pc-wsl-github-starter`, `riscv_test_asm_qemu`, and `ucie-cxl-bridge` each now have a `PLAN.md` in their `doc/` or `docs/` directory. The four repos that already had plans (`IP-ucie-rdi-to-pcie-pipe`, `axi4_to_dfi_ddr`, `chi-to-bow-bridge`, `snn-crossbar-model`) retain their existing plan documents.
- **No RTL or code changes** in this sweep — documentation and plans only.

Prior sweep (**2026-05-06**) covered: `chi-to-bow-bridge` PR #19 (XeLaTeX/DejaVu PDF defaults), `IP-axi-to-2apbs` UVM docs refresh, `IP-ucie-rdi-to-pcie-pipe` UVM PDF polish, `axi4_to_dfi_ddr` UVM DV environment for VCS, `ucie-cxl-bridge` `.gitignore` cleanup. Prior-prior sweep (**2026-05-02**) covered Verilator coverage on UCIe IP, AXI/DDR checkpoints, RISC-V layout refactor, SNN visualization/roadmap, CXL Phase 3 docs, AXI-2APBS Makefile wiring, and `pc-wsl-github-starter` CLI/tooling upgrades.

## At a glance

- `IP-axi-to-2apbs`: AXI to dual-APB4 bridge RTL. Stack: Verilog, Icarus, UVM. State: `main`, dirty. Plan: `doc/PLAN.md`.
- `IP-ucie-rdi-to-pcie-pipe`: UCIe RDI to PCIe PIPE bridge RTL. Stack: SystemVerilog, Verilator, vendor simulators. State: `main`, clean. Plan: `docs/verification_plan.md`.
- `MiT_capstone_beetle_kill`: Forest bark beetle object detection. Stack: Python, PyTorch, pytest. State: `main`, clean. Plan: `docs/PLAN.md`.
- `apb-to-mem-all-py`: APB byte-wide 32K memory RTL + PyUVM testbench driven entirely by **pytest** (cocotb runner API). Derivative of `uvm_review`. Stack: Verilog, cocotb/PyUVM, pytest, Icarus, Verilator. State: `main`, clean. Plan: `docs/TUTORIAL.md` (no PLAN.md).
- `apb-to-mem-bazel`: APB byte-wide 32K memory RTL + PyUVM testbench driven by **Bazel** (Starlark test rules over the cocotb runner). Derivative of `uvm_review`. Stack: Verilog, cocotb/PyUVM, Bazel/Starlark, Icarus, Verilator. State: `wave-launch-gtkwave`, dirty. Plan: `docs/TUTORIAL.md` (no PLAN.md).
- `axi-on-ucie-to-mem`: AXI4-Lite transported over an AXI-over-UCIe (AoU) link to an AXI-Lite memory, cross-checked in five DV environments. Stack: Verilog, cocotb/PyUVM, Icarus, Verilator, SystemC, UVM. State: `main`, clean except untracked `docs/SCAN_ISSUES.md`. Plan: `docs/PLAN.md`.
- `eth-dj-pcie-pipe7_1-bridge`: IEEE 802.3dj Ethernet MAC/PCS packet interface to PCIe PIPE 7.1 (PAM4 baseline, Gen6 FLIT) bridge; M0 scaffold with a green `make regress`. Stack: SystemVerilog, Icarus, Verilator, SystemC, cocotb/PyUVM, UVM. State: `main`. Plan: `docs/PLAN.md`.
- `eth-dj-to-pcie-pipe-bridge`: the same 802.3dj-to-PIPE 7.1 bridge, first cut complete (M0–M7): Tx + Rx datapaths, PIPE control plane, five DV environments agreeing on a shared scenario set, CI, metrics dashboard. Stack: SystemVerilog, Icarus, Verilator, SystemC, cocotb/PyUVM, UVM, SymbiYosys. State: `main`. Plan: `docs/PLAN.md`.
- `ucie2-pipe7-bridge`: UCIe 2.0 FDI to PCIe PIPE 7.1 MAC-facing bridge (Gen5 + Gen6), verified by two cycle-accurate testbenches (PyUVM and SV UVM-on-Verilator) with a byte-identical trace cross-check. Stack: SystemVerilog, Verilator, cocotb/PyUVM, UVM, SymbiYosys. State: `main`. Plan: `PLAN.md` (+ `docs/phase_i_design_completion.md`).
- `axi4_to_dfi_ddr`: AXI4 to DFI / DDR bridge RTL. Stack: Verilog, Icarus, Verilator, Yosys, Pandoc, optional VCS/UVM DV. State: `main`, clean except untracked `doc/REFERENCE_SWARM_AUDIT.md`. Plan: `doc/FULL_FUNCTIONALITY_PLAN.md`.
- `chi-to-bow-bridge`: CHI to BoW bridge starter. Stack: Verilog, Cocotb, Icarus, integration + **`vlate_bench`** Verilator TB, optional **`uvm_bench`** VCS/UVM, Pandoc/XeLaTeX PDFs. State: `rtl/req-data-sequencing`, dirty. Plan: `docs/PLAN.md`.
- `chi-to-cxl-bridge`: CHI to CXL.mem bridge RTL (compact 64-bit protocol abstraction). Stack: Verilog/SystemVerilog, Icarus, Verilator, SymbiYosys, cocotb. State: `main`, dirty. Plan: `doc/PLAN.md`.
- `chi-to-ucie-bridge`: CHI to UCIe adapter-link bridge (Phase 1 RTL scaffold + UVM TB underway). Stack: Verilog/SystemVerilog, Icarus, Verilator, UVM. State: `master`, clean. Plan: `doc/PLAN.md`.
- `chipyard`: Upstream Berkeley UCB-BAR Chipyard SoC framework (Chisel, Rocket Chip, BOOM, FireSim, Hammer). Stack: Chisel/Scala, sbt, mill, Verilator. State: `main`, dirty, behind 30 of `origin/main`. Plan: upstream (no local plan).
- `chisel-playground`: Chisel project template / starter (post-Chisel-Bootcamp). Stack: Chisel3, Mill/SBT, Verilator, JDK 11+. State: `master`, clean except untracked `.github/`, `.gitignore`, and 20 more. Plan: upstream (no local plan).
- `cxl_lpddr5x_bridge`: CXL.mem to LPDDR5X bridge RTL. Stack: Verilog/SystemVerilog, Icarus, Verilator, SymbiYosys, cocotb. State: `main`, clean. Plan: `doc/PLAN.md`.
- `pc-wsl-github-starter`: WSL + GitHub starter workflow. Stack: Python, Typer, pytest, GitHub Actions. State: `main`, clean. Plan: `docs/PLAN.md`.
- `riscv_test_asm_qemu`: RISC-V cross-compile and QEMU experiments. Stack: RISC-V GNU toolchain, QEMU. State: `master`, clean. Plan: `docs/PLAN.md`.
- `si5_prep`: AXI4-Lite slave RTL + full UVM TB (interview prep). Stack: SystemVerilog, UVM, Xcelium/Questa/VCS, Icarus, Verilator, JasperGold/VC Formal. State: `main`, clean. Plan: `PLAN.md`.
- `snn-crossbar-model`: Spiking neural network crossbar model. Stack: Python, PyTorch, C++, SystemC, Verilog, pytest. State: `main`, clean except untracked `NOTES`. Plan: `doc/roadmap.md`.
- `tilelink_to_AXI4`: TileLink → AXI4/AXI4-Lite + TL-C bridges in Chisel (TLCToCHI Issue-E in progress). Stack: Chisel, Verilator C++ TB, SymbiYosys, cocotb. State: `main`, dirty. Plan: `doc/PLAN.md` (+ `doc/CHI_PLAN.md`).
- `ucie-cxl-bridge`: UCIe to CXL bridge RTL (Phases 1–6). Stack: Verilog/SystemVerilog, Icarus, Verilator, SymbiYosys. State: `main`, clean. Plan: `doc/PLAN.md`.
- `ucie_rdi_to_pcie6_pipe7`: UCIe 1.0 RDI ↔ PCIe 6.x / PIPE 7.1 MAC-facing bridge IP (Gen5 + Gen6). Stack: SystemVerilog, Icarus, Verilator. State: `main`, clean. Plan: `PLAN.md` (+ `docs/verification_plan.md`).
- `uvm_review`: APB byte-wide 32K memory (`apb_mem`) RTL + PyUVM testbench with a license-gated SystemVerilog UVM mirror. Stack: Verilog, cocotb/PyUVM, SystemVerilog UVM, Icarus, Verilator. State: `main`, clean. Plan: `NOTES.md` (no PLAN.md).

## Repository notes

### `IP-axi-to-2apbs`

- Purpose: AXI to 2× APB4 bridge RTL with self-checking testbenches.
- Highlights: separate simple and burst bridge variants, APB read wait-state test sweeps (`make test-simple-ws-sweep`), bridge design contract in `doc/design_contract.md`, UVM README maps / PDF-oriented trees, **`readme-md-pdfs`** Make target.
- Current state: `main` aligned with `origin/main`; **dirty** (7 uncommitted change(s)); **untracked** `.github/workflows/verilator-sim.yml`, `uvm/vlt/` locally.
- Last commit: `e0bf6ed` — "Merge PR #1: burst WLAST fix, PyUVM TB, coverage/perf tooling, docs".
- **Plan (`doc/PLAN.md`):** Near-term — UVM sequence/scoreboard closure, negative protocol-error tests, `make ci` + GitHub Actions gate. Medium-term — SymbiYosys formal (APB4 handshake + AXI ordering + no-deadlock), burst-length sweep, dual-slave stress. Long-term — AXI4 QoS/ID tagging, APB3 compatibility mode, synthesis flow.

### `IP-ucie-rdi-to-pcie-pipe`

- Purpose: production-style SystemVerilog bridge from UCIe 1.0 RDI to PCIe Gen4 PIPE.
- Highlights: dual-clock CDC with Gray-code pointer synchronization, per-lane elastic FIFOs, CRC32, CDC assertion monitors, self-checking scoreboard, Verilator coverage CI, FIFO stress verification plan, NUM_LANES=1 smoke test, reusable IP v1.0.0 baseline tag, enhanced UVM docs + PDF formatting.
- Notes: canonical RTL lives at the repo root; `src/` and `test/` subdirectories contain thin `` `include `` wrappers for EDA tools that prefer that layout. `make verilator` and `make lint` compile the root files directly.
- Current state: clean working tree on `main`.
- Last commit: `b16e18c` — "Complete UVM PIPE backpressure closure (item 3): TX FIFO-full".
- **Plan (`docs/verification_plan.md`):** Near-term — UVM functional coverage groups, PIPE backpressure agent, RX-path scoreboard, CRC-in-UVM. Medium-term — formal async FIFO invariants + handshake properties (SymbiYosys). Long-term — PIPE valid⇒data hold RTL + monitor policy if integrators require it.

### `MiT_capstone_beetle_kill`

- Purpose: PyTorch object-detection pipeline for aerial / oblique forest bark beetle survey imagery with Pascal-VOC-style XML annotations.
- Highlights: Faster R-CNN (ResNet50-FPN) training and inference, per-class precision/recall/F1 evaluation, CPU and GPU smoke tests, pytest suite, confidence-threshold tuning script, and dataset/process docs.
- Current state: clean working tree on `main`.
- Last commit: `f844e8b` — "docs: add development plan (PR curves, ONNX export, augmentation, CLI)".
- **Plan (`docs/PLAN.md`):** Near-term — PR curve output + AP per class, confusion matrix + per-image drill-down, reproducible dataset splits (seed + manifest), ONNX export. Medium-term — data augmentation pipeline, backbone comparison (MobileNetV3 / ResNet34), threshold/NMS grid-search, inference CLI (argparse/Typer). Long-term — dataset expansion, semi-supervised labeling, tile-based inference, web demo, edge deployment.

### `apb-to-mem-all-py`

- Purpose: APB byte-wide 32K memory RTL with a self-checking PyUVM testbench, driven entirely by **pytest** instead of GNU Make — a derivative of `uvm_review` with the same RTL and cocotb/PyUVM bench.
- Highlights: pytest tests call cocotb's Python runner API directly, with pytest markers standing in for the old make targets; same low-power / lint / coverage / UVM deliverables; `docs/TUTORIAL.md` hands-on walkthrough (with an "add your own test" example); `CLAUDE.md` agent orientation.
- Current state: clean working tree on `main`.
- Last commit: `d4ddba0` — "Merge pull request #3 from markrthomas/chore/gitignore-notes".
- **Plan:** no `PLAN.md`; see `docs/TUTORIAL.md` for the intended flow and extension points.

### `apb-to-mem-bazel`

- Purpose: APB byte-wide 32K memory RTL with a self-checking PyUVM testbench, driven by **Bazel** instead of GNU Make — a derivative of `uvm_review` with the same RTL and cocotb/PyUVM bench.
- Highlights: custom Starlark test rules drive cocotb's Python runner, with `test_suite`s + tags standing in for make targets and every test exporting a JSON result; `docs/TUTORIAL.md` walkthrough for the Bazel gates; `CLAUDE.md` agent orientation.
- Current state: `wave-launch-gtkwave`; **dirty** (3 uncommitted change(s)).
- Last commit: `c4569a7` — "Merge pull request #5 from markrthomas/fix-make-wave".
- **Plan:** no `PLAN.md`; see `docs/TUTORIAL.md` for the intended flow and extension points.

### `axi-on-ucie-to-mem`

- Purpose: AXI4-Lite transported over an **AXI-over-UCIe (AoU)** link (modeled UCIe streaming/FDI) to a far-side AXI4-Lite SRAM memory. Sibling project to `uvm_review`.
- Highlights: verified in **five DV environments** — cocotb + PyUVM, Icarus, Verilator, SystemC, and a license-gated SystemVerilog UVM mirror — all cross-checking the same design against the same reference-memory model; AoU Basic Profile message set; digital-only OSS toolchain; GitHub Actions CI.
- Current state: `main` aligned with `origin/main`; **untracked** `docs/SCAN_ISSUES.md` locally.
- Last commit: `0318333` — "chore: reset SWARM_PLAN to draft (F3 metrics DB + dashboard landed in #36) (#37)".
- **Plan (`docs/PLAN.md`):** builds the RTL plus the five DV environments over the AoU link; see the plan for phase breakdown and the swarm task contracts.

### `axi4_to_dfi_ddr`

- Purpose: AXI4 slave to JEDEC DFI-style bridge for a DDR PHY / memory-controller path.
- Highlights: gray-code async FIFOs for CDC, open-page SDRAM scheduler with per-bank PRE/ACT/CAS timing (`MC_T_RP`, `MC_T_RCD`, `MC_T_RAS`, `MC_T_WR`), optional refresh walk, AXI SLVERR error paths, elaboration-time parameter checks, Verilator lint, Yosys synthesis/formal hooks, generated PDF/HTML design spec, full-functionality roadmap (`doc/FULL_FUNCTIONALITY_PLAN.md`), **UVM DV environment for VCS**.
- Current state: `main` aligned with `origin/main`; **untracked** `doc/REFERENCE_SWARM_AUDIT.md` locally.
- Last commit: `3687573` — "swarm: add issue-driven task contracts".
- **Plan (`doc/FULL_FUNCTIONALITY_PLAN.md`):** Phase 1 (active) — CDC and response-ordering hardening (FIFO formal, SLVERR queue, second-simulator). Phase 2 — module split (AXI front-end, CDC queues, scheduler, DFI adapter). Phase 3 — AXI feature completion (INCR bursts, narrow/unaligned, FIXED/WRAP). Phase 4 — JEDEC scheduling (tRFC, tRRD, tFAW, bank-group, REF). Phase 5 — DFI fidelity (phase lanes, update/LP handshakes). Phase 6 — verification infrastructure (SVAs, randomized seeds, coverage). Phase 7 — synthesis and integration readiness.

### `chi-to-bow-bridge`

- Purpose: starter CHI-to-BoW bridge that packetizes simplified CHI requests into BoW flits and reconstructs responses.
- Highlights: Cocotb + Icarus unit/integration flows; integration top with reference BFM; OSS **`vlate_bench/`** Verilator + C++ parity TB (lint/run/coverage hooks); optional **`uvm_bench/`** Synopsys VCS / UVM bench with onboarding/quickref PDFs; integration protocol checker bind coverage across flows; BoW RX inject path + unknown-txn **`RSP_HDR`** parity; OSS regression Makefile targets; Markdown→PDF via Pandoc **XeLaTeX** + **DejaVu** (`docs/pandoc-pdf-defaults.yaml`, `docs/pandoc-pdf-header.tex`).
- Current state: `rtl/req-data-sequencing`; **dirty** (11 uncommitted change(s)).
- Last commit: `ee2ae21` — "dv: add UVM parity for dup/orphan/illegal BoW RSP inject scenarios".
- **Plan (`docs/PLAN.md`):** Near-term — deeper integration error-path via `bow_inj_*` (dup/orphan payloads), machine-readable golden-payload header export. Medium-term — CHI fidelity (split REQ/RSP/DAT channels), distinct write-data beats per REQ_DATA, QoS/fairness arbiter. Long-term — industry BoW/CHI compliance suites, performance modeling (throughput vs FIFO depth), power-aware link assumptions.

### `chi-to-cxl-bridge`

- Purpose: experimental CHI ↔ CXL.mem bridge using a compact 64-bit protocol abstraction (not a full wire encoding) — translates CHI requests into CXL.mem M2S flits and reconstructs S2M responses as CHI responses.
- Highlights: dual-clock async FIFOs for CDC, per-class credit-based flow control, CRC-checked S2M responses, link-drain gating, directed + stress simulation reaching 100% line coverage, interface SVA, SymbiYosys formal proofs. Phase 3a in progress on structured flits + bidirectional translation flow.
- Current state: `main`; **dirty** (3 uncommitted change(s)); **untracked** `src/tag_manager.v` locally.
- Last commit: `5423a71` — "Phase 3a: Implement structured flits and bidirectional translation flow".
- **Plan (`doc/PLAN.md`):** Near-term — finish Phase 3 structured-flit translation flow, expand stress sim, broaden formal cover set. Medium-term — closer CXL.mem M2S/S2M opcode fidelity, multi-beat payload transport, UVM bench. Long-term — wire-level CXL.mem encoding, performance modeling, RAS / poison-flit handling.

### `chi-to-ucie-bridge`

- Purpose: experimental CHI Request-Node ↔ UCIe adapter-link bridge — translates CHI requests to checksum-protected UCIe adapter headers (and optional data) and returns UCIe completions as CHI `Comp` / `CompData` responses.
- Highlights: Phase 1 RTL scaffold with `chi_to_ucie_bridge.v` top, dual-clock CDC FIFOs / 2-flop synchronizers, reset + link-drain gating, checksum-protected UCIe headers, self-checking directed testbench. UVM testbench foundation in progress (generic agents/drivers/items under `verification/uvm/`).
- Current state: clean working tree on `master`.
- Last commit: `3bdfa16` — "Docs: add Phase 12 section to PLAN.md".
- **Plan (`doc/PLAN.md`):** Near-term — finish UVM agents/sequences, integrate scoreboard, baseline coverage. Medium-term — bit-closer UCIe adapter modeling, formal CDC / handshake properties, multi-lane scaling. Long-term — full UCIe wire-shape fidelity, end-to-end CHI-UCIe-CHI loopback in a sysmodel.

### `chipyard`

- Purpose: local clone of the upstream Berkeley UCB-BAR **Chipyard** Chisel-based SoC framework (Rocket Chip, BOOM, CVA6, Gemmini/NVDLA accelerators, FireSim, Hammer VLSI flow, FireMarshal).
- Highlights: large upstream tree — reference for RISC-V SoC bring-up and Chisel patterns. Workspace install state: paused at step 5 (sbt pre-compile), awaiting WSL2 RAM bump; `conda-reqs/chipyard-base.yaml` locally edited to sysroot 2.35.
- Current state: `main` behind 30 of `origin/main`; **dirty** (7 uncommitted change(s)); **untracked** `conda-reqs/chipyard-base.yaml.bak` locally.
- Last commit: `48f904ae` — "fix: firechip CTCFireSimConfig to match new CTC changes (#2333)".
- **Plan:** upstream-managed; no local PLAN.md. Local task: complete sbt pre-compile and continue Chipyard install once WSL2 RAM is bumped.

### `chisel-playground`

- Purpose: Chisel project template / starter, set up post-Chisel-Bootcamp for greenfield Chisel3 experiments.
- Highlights: Mill + SBT build, bootstrap `./mill`, JDK 11+, Verilator for `svsim` test path. Pairs with the Coursier-managed Chisel/Scala toolchain (`~/.local/share/coursier/bin`) and firtool `1.148.0` in `~/.local/bin`.
- Current state: `master`; **untracked** `.github/`, `.gitignore`, `.mill-jvm-opts`, `AccelMMIO.sv`, and 18 more locally.
- Last commit: (none — no commits yet on `master`).
- **Plan:** upstream template; no local PLAN.md. Local task: stand up a first `MyModule` and Verilator test once the project goal is chosen.

### `cxl_lpddr5x_bridge`

- Purpose: bridge RTL translating CXL.mem (M2S/S2M) traffic to an LPDDR5X-style memory interface with credit-based flow control and clock-domain crossing.
- Highlights: `async_fifo` Gray-pointer CDC, `credit_counter` / `credit_pulse_sync` flow control, `reset_sync` / `reset_drain` reset handling, per-message CRC validation with bad-CRC reject; OSS DV stack — Icarus self-checking directed TB (opcodes, error injection, 1:1/2:1/1:3 clock ratios, backpressure stress), 12 cocotb UVM-equivalent tests, SymbiYosys BMC+cover on `credit_counter` / `reset_drain` / bridge top (6/6 PASS), Verilator C++ coverage harness at 96.9% line coverage, concurrent SVA on all four valid/ready interfaces (Verilator `--assert` + proven in formal); root `Makefile` (`lint/sim/regress/coverage/sva/formal/ci`) + `.github/workflows/ci.yml`.
- Current state: clean working tree on `main`.
- Last commit: `997bde7` — "perf: FR-FCFS reordering + read-priority write buffer in LPDDR5X model [plan: perf-model FR-FCFS/write-buffer]".
- **Plan (`doc/PLAN.md`):** Near-term — close the residual ~3% coverage (defensive default branches), extended bad-CRC / credit-underflow negatives. Medium-term — raise bridge BMC depth past 16 via k-induction, populate the VCS UVM bench. Long-term — LPDDR5X bank/timing scheduler model, synthesis/timing hooks, Pandoc design-spec PDF.

### `pc-wsl-github-starter`

- Purpose: minimal starter repo for a Windows PC + WSL + GitHub workflow.
- Highlights: Typer/Rich CLI, pytest suite, ruff/mypy linting, venv Makefile, GitHub Actions CI.
- Current state: clean working tree on `main`.
- Last commit: `bcd8797` — "docs: add development plan (pre-commit, CI matrix, uv lock-file)".
- **Plan (`docs/PLAN.md`):** Near-term — pre-commit hooks (ruff + mypy), `make check` target, additional CLI commands (`greet`, `env`), WSL detection utility. Medium-term — GitHub Actions matrix (Python 3.11/3.12/3.13 + Windows leg), `uv` lock-file workflow, cookiecutter/template guide. Long-term — Docker dev container, `make release` with changelog, secrets management example, coverage reporting.

### `riscv_test_asm_qemu`

- Purpose: RISC-V cross-compile and QEMU bring-up experiments covering core ISA fundamentals.
- Highlights: 10 test programs (hello, C++, exit-code, arithmetic, loops, function calls, memory load/store, bitwise ops, shifts, recursion); `make test` builds and verifies all 10 under QEMU with exact output and exit-code checks; source-interleaved disassembly targets; reorganized into `src/asm/`, `src/cpp/`, `docs/`, and `build/` layout.
- Current state: clean working tree on `master`.
- Last commit: `ebef064` — "docs: add development plan (M-mode, RV32/RV64, CSR, FP, atomics)".
- **Plan (`docs/PLAN.md`):** Near-term — explicit RV64I/RV32I build modes (`ARCH`/`ABI` variables + `make test-rv32`), M-mode bare-metal image on `qemu-system-riscv64`, CSR exercises (mstatus/mie/mtvec/mcause), ISA cross-link in `docs/isa_tests.md`. Medium-term — F/D extension floating-point demo, M-mode interrupt + timer (CLINT), A-extension atomics, C++ examples expansion. Long-term — S-mode/hypervisor, GDB integration, Spike dual-sim, FPGA bring-up.

### `si5_prep`

- Purpose: interview-prep AXI4-Lite slave RTL with a full UVM testbench targeting Xcelium, portable to Questa/VCS, with `iverilog` + Verilator backup checks and formal hooks for JasperGold / VC Formal.
- Highlights: FSM-based DUT with `_sva` SVA bind + standalone formal property module, DPI-C golden-model shadow registers, layered UVM TB (driver callbacks, RAL predictor + adapter, scoreboard, virtual sequencer, sequence library), W1C/RC register modeled (REG3) with same-cycle RC-over-W1C priority, round-robin 2:1 AXI4-Lite arbiter for multi-master scenarios, coverage-closure narrative + constraint-solver comments, TileLink and RISC-V DV companion notes.
- Current state: clean working tree on `main`.
- Last commit: `d0e6a30` — "feat: SymbiYosys k-induction prove on the TL-UL bridge (T1.4)".
- **Plan (`PLAN.md`):** Near-term — CDV closure loop, checker/predictor scoreboard split (TLM-based), `uvm_sequence_library` with weighted selection + `randsequence` block, back-pressure (toggling `bready`/`rready`) and protocol-error-injection sequences, mid-simulation reset sequence. Medium-term — RAL backdoor via DPI, custom RAL field-access type for W1C+RC, in-monitor performance measurement (latency/throughput), `uvm_transaction` recording, custom drain phase domain. Long-term — liveness SVA with must-fire semantics, formal-extraction-ready property package.

### `snn-crossbar-model`

- Purpose: spiking neural network targeting hardware-oriented crossbar (RRAM/PCM) design, with four-way fixed-point cross-check across Python, C++, SystemC, and Verilog RTL.
- Highlights: `snntorch`-based training with noise-aware QAT, weight-level × timestep × hidden-dim sweep, Gaussian noise robustness evaluation, bit-identical four-way cross-check (Python == C++ == SystemC == Verilog), synthesizable Verilog core (`snn_core_fixed.v`) with multi-cycle FSM and `start/done/busy` handshake, visualization tool (`scripts/visualize.py`), and 38-test pytest suite.
- Current state: `main` aligned with `origin/main`; **untracked** `NOTES` locally.
- Last commit: `cb14e44` — "Add development roadmap".
- **Plan (`doc/roadmap.md`):** Near-term — `CLAUDE.md`, `evaluate.py` fc2 shape check, `to_hex_signed()` stdlib fix, wire `validate_asic_compat()` into `train.py`. Medium-term — golden accuracy CI baseline (2-epoch smoke train, acc floor), RTL parameter sweep in CI (hidden_dim=4 / num_steps=1), document training/cross-check arithmetic gap, `crossbar_report()` delta from `asic_spec.json`. Long-term — pipelined/streaming RTL throughput, Yosys synthesis + area/power, convolutional front-end extension, hardware-in-the-loop gate-level verification.

### `tilelink_to_AXI4`

- Purpose: TileLink → AXI4 / AXI4-Lite / TL-C → CHI bridges, written in Chisel and verified with a Verilator C++ testbench, SymbiYosys formal proofs, and cocotb.
- Highlights: **TLUHToAXI4** (TL-UH → AXI4 master; `Get`/`PutFullData`/`PutPartialData`/`Hint`/`ArithmeticData`/`LogicalData`; up to 64-byte bursts on a 64-bit data path; `source` → AXI ID); **TLULToAXILite** (TL-UL → AXI4-Lite control-plane bridge, single-beat 32/64-bit); **TLUCToAXI4** (TL-C wire shape without coherence; full TL-UH set + `AcquireBlock`/`AcquirePerm`/`Release`/`ReleaseData`, grants Tip on Acquire, TL-B tied off); **TLCToCHI** in progress — Stage 1 of 7 landed (CHI Issue-E RN-F coherent path, snoops, dirty writeback, GrantAck). CI pinned to OSS CAD Suite **2026-04-13** (Verilator 5.047).
- Current state: `main` aligned with `origin/main`; **dirty** (3 uncommitted change(s)); **untracked** `build_decoder/`, `test/cpp/tb_decoder.cpp`, `verification/formal/tldecoder.sby`, `verification/formal/tldecoder/`, and 2 more locally.
- Last commit: `0df231a` — "CI: pin OSS CAD Suite to 2026-04-13 (Verilator 5.047)".
- **Plan (`doc/PLAN.md` + `doc/CHI_PLAN.md`):** Near-term — TLCToCHI Stage 2 functional behavior (Acquire/Probe/Grant flows past the skeleton), formal coverage on the three completed bridges. Medium-term — TLCToCHI Stages 3–7 (snoop pipeline, dirty writeback, GrantAck flow, multi-core soak). Long-term — performance modeling (throughput vs FIFO depth), gate-level co-simulation, integration with a Chipyard / Rocket-Chip top.

### `ucie-cxl-bridge`

- Purpose: experimental UCIe Adapter Layer to CXL.io / CXL.cache / CXL.mem bridge.
- Highlights: six completed phases — Phase 1 typed 64-bit packet model and CXL.io ↔ UCIe translation; Phase 2 full packet taxonomy (CXL.io / CXL.mem / CXL.cache + completions) with XOR checksum; Phase 3 per-direction credit counters, posted/non-posted ordering split with posted-priority arbiter; Phase 4 `reset_drain` link-state FSM; Phase 5 dual-clock async FIFO architecture; Phase 6 granular protocol opcodes + integrated cross-domain credit counters. Verilator lint clean; SymbiYosys formal on sync_fifo, reset_drain, and bridge top.
- Current state: clean working tree on `main`.
- Last commit: `535bcbf` — "Phase 9: external credit-advertisement handshake".
- **Plan (`doc/PLAN.md`):** Phase 7 — multi-beat payload transport (payload FIFO, arbiter sequencing, formal payload safety). Phase 8 — UVM constrained-random closure (active CXL driver, scoreboard, 95% functional coverage). Phase 9 — credit advertisement protocol (external grant/return handshake, credit-safety formal property). Near-term backlog — payload FIFO formal property file, UVM scoreboard wiring, CI directed-test GitHub Actions job, opcode decode unit test.

### `ucie_rdi_to_pcie6_pipe7`

- Purpose: UCIe 1.0 RDI ↔ **PCIe 6.x / PIPE 7.1 MAC-facing** bridge IP (Gen5 + Gen6) — the bridge plays the MAC/controller role and talks to a PIPE PHY over the SerDes Architecture async interface (8-bit M2P/P2M message bus). Ground-up successor to an earlier UCIe-RDI-to-generic-stub CDC bridge.
- Highlights: real PIPE 7.1 MAC-facing downstream port; **Gen5 (32 GT/s, 128b/130b)** and **Gen6 (64 GT/s, PAM4 FLIT)** support; phased closure plan executed one numbered item per commit; Item 0 spec cross-check reconciled placeholder constants against the controlled Intel PIPE 7.1 spec; integrated IP complete (cores items 1–15 + integration).
- Current state: clean working tree on `main`.
- Last commit: `6cde3ac` — "ci: inline OSS CAD Suite retry per job (fix degraded wretry lifecycle)".
- **Plan (`PLAN.md` + `docs/verification_plan.md`):** portable phased blueprint (one item per commit) driving the Gen5/Gen6 MAC-facing bridge to closure; verification plan covers the DV strategy.

### `uvm_review`

- Purpose: `apb_mem` — a zero-wait-state APB3 slave wrapping a byte-wide 32K memory array, with a self-checking PyUVM testbench (runnable here) and a mirror SystemVerilog UVM testbench (license-gated). Origin project for the `apb-to-mem-*` derivatives.
- Highlights: `PREADY` tied high (single-cycle ACCESS-phase transfers), `PSLVERR` tied low, reset-gated writes, all-zero power-up array; PyUVM cocotb bench plus SV UVM mirror; low-power (UPF / IEEE 1801 example), lint, and coverage deliverables; GitHub Actions CI.
- Current state: clean working tree on `main`.
- Last commit: `4dba62b` — "lp: add UPF (IEEE 1801) low-power example with runnable emulation".
- **Plan:** no `PLAN.md`; the `README.md` and `NOTES.md` document the RTL contract and DV deliverables.

## Overall observations

- Most of the twenty-one repositories are hardware / verification projects: Verilog/SystemVerilog RTL bridges (AXI, APB, CHI, CXL, UCIe, BoW, LPDDR5X, DFI/DDR, PCIe PIPE, AXI4-Lite slave), an AXI-over-UCIe link to memory with five cross-checking DV environments, pytest- and Bazel-driven derivatives of the `apb_mem` PyUVM bench, Chisel-based TileLink ↔ AXI / TL-C ↔ CHI bridges, the upstream Berkeley **Chipyard** SoC framework, a **Chisel** starter template, and a spiking neural network with four-way RTL cross-check.
- `MiT_capstone_beetle_kill` is the sole ML/Python project; `riscv_test_asm_qemu` is the sole bare-metal RISC-V toolchain project; `pc-wsl-github-starter` is the only pure-tooling repo.
- Most repos track **`main`** / **`master`** in lockstep with their remotes; a few clones carry **untracked** scratch (`NOTES`, sim build dirs, UVM PDFs) — see each section.
- **Most local repos have plan documents.** Upstream-managed repos (`chipyard`, `chisel-playground`) intentionally rely on upstream roadmaps and don't carry a local `PLAN.md`.
- **Standard make targets.** Every RTL/DV repo exposes `help lint sim regress coverage formal ci stress clean`, with `help` as the default goal; tiers a repo lacks are `n/a` stubs that exit 0. Run `make audit` here to verify, or `make repos-<target>` to run one target across all repos. See `DV_STANDARDS.md`.
- **Workspace PDF**: this summary's **`make pdf`** uses the same **XeLaTeX + DejaVu** stack as **`chi-to-bow-bridge`** (`.pandoc-pdf-defaults.yaml` + `.pandoc-header.tex`).
- **Default `make` target** is `update-readme`, which regenerates this file's dynamic facts (repo count, inspected-on date, per-repo `State`, `Current state`, and `Last commit`) from `git`. Hand-curated prose (Purpose / Highlights / Plan) is left untouched.

## Toolchain notes

- **OSS UVM-on-Verilator stack** (outside `~/proj`, shared by all repos): the SystemVerilog UVM benches that otherwise require a license-gated simulator can run open-source, **but only on the purpose-built Verilator in `~/verilator`**. A Verilator older than 5.050 (e.g. the apt package or the pinned gate Verilator the cocotb flows use) **will not run UVM** — UVM work must use `~/verilator` instead.
  - **`~/verilator`** — **Verilator 5.050** (rev `v5.050-60-g3d2421f3b`, 2026-07-01; upstream `verilator/verilator`), the newest Verilator with working UVM support.
  - **`~/uvm-verilator`** — Accellera **UVM (IEEE 1800.2-2020) kit 2020.3.2** (`uvm-2020-3.2-17-g5d72b66`; upstream `chipsalliance/uvm-verilator`), the UVM library it compiles against.
  - Applies to the UVM mirrors in `uvm_review`, `axi-on-ucie-to-mem`, `si5_prep`, and the `uvm_bench` in `chi-to-bow-bridge`. Invoke Verilator by full path from `~/verilator/bin` (or put it first on `PATH`), and leave `VERILATOR_ROOT` unset so it auto-detects `~/verilator`.
