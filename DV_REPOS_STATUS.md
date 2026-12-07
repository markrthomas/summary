
# RTL/DV repos — status (2026-12-07)

> **Disclaimer: not for use in real hardware as is.** These repositories are design-verification and
> research projects. Their RTL, testbenches and models are based on industry standards (Arm AMBA
> AXI/APB/CHI, UCIe, PCI Express and Intel PIPE, CXL, JEDEC DDR/LPDDR5X, DFI, OCP BoW, IEEE 802.3dj,
> TileLink). None of them may be used in a real hardware project (silicon, FPGA or any shipping
> product) unless that project meets the requirements of the standards it is based on: obtaining the
> specifications under their terms, and any membership, licensing, compliance or conformance testing
> and certification the standards bodies require. Passing the tests in these repos does not establish
> compliance with any standard. The material is provided as is, without warranty of any kind. The README
> of each of the 16 kit repos carries the same disclaimer, naming its own standards (merged
> 2026-12-06); `uvm_review`, `si5_prep` and `eth-dj-pcie-pipe7_1-bridge` do not yet.

## Shared kit: markrthomas/dv-swarm-kit

| version | what it added |
|---|---|
| v0.6.0 | AI cost metrics: tokens and cost per changed line (overall, per model), lines generated vs fixed, AI share by commit trailer |
| v0.7.0 | `make help` (and plain `make`) ends with the kit's own targets + metrics targets (`help-kit`) |
| v0.7.1 | `make metrics` prints the failing lines + log path when a flow FAILs |
| v0.7.2 | dashboard headlines the newest run, including Railway imports |
| v0.7.3 | daily `metrics-import` workflow: imports Railway runs from `metrics-data` and opens a PR |
| v0.7.4 | Railway batch does not re-run the cross-check when METRICS_FLOWS already has it |

All 16 repos are on v0.7.3; ucie2-pipe7-bridge is on v0.7.4 (the v0.7.4 fix only matters there).
The other 15 pick it up on their next re-sync.

## Metrics + dashboard

Every repo has `make metrics` / `make dashboard` from the kit, `METRICS=yes`, and the same dashboard
(Verification, Design/RTL, Performance, CI/compute, AI/swarm). Metrics are never on the gate.

Railway publishes runs to the `metrics-data` branch in 4 repos today: axi-on-ucie-to-mem,
eth-dj-to-pcie-pipe-bridge, pcie-on-ucie-3d, ucie2-pipe7-bridge. In those, the daily
`metrics-import` workflow (04:23 Denver) opens a "metrics: import Railway runs" PR with new runs;
merging it updates the dashboard on `main`. The other 12 skip until Railway publishes for them.
The first two rounds of import PRs (2026-12-05 and 2026-12-06 runs) are merged in all four repos.

## Per repo

| repo | kit | random regression | Railway metrics | notes |
|---|---|---|---|---|
| apb-to-mem-all-py | v0.7.3 | bootstrap | – | |
| apb-to-mem-bazel | v0.7.3 | bootstrap | – | |
| axi-on-ucie-to-mem | v0.7.3 | present | yes | migrated onto the kit (history kept); `VERILATOR_ROOT` now from `verilator --getenv` |
| axi4_to_dfi_ddr | v0.7.3 | bootstrap | – | `VERILATOR_ROOT` fix |
| chi-to-bow-bridge | v0.7.3 | bootstrap | – | |
| chi-to-cxl-bridge | v0.7.3 | present | – | `VERILATOR_ROOT` fix |
| chi-to-ucie-bridge | v0.7.3 | present | – | default branch `master`; `VERILATOR_ROOT` fix |
| cxl-to-lpddr5x-bridge | v0.7.3 | present | – | `VERILATOR_ROOT` fix |
| eth-dj-to-pcie-pipe-bridge | v0.7.3 | present | yes | |
| IP-axi-to-2apbs | v0.7.3 | bootstrap | – | `VERILATOR_ROOT` fix |
| IP-ucie-rdi-to-pcie-pipe | v0.7.3 | bootstrap | – | `VERILATOR_ROOT` fix |
| pcie-on-ucie-3d | v0.7.3 | present | yes | |
| tilelink-to-AXI4-bridge | v0.7.3 | bootstrap | – | Chisel DUT |
| ucie-cxl-bridge | v0.7.3 | present | – | `VERILATOR_ROOT` fix |
| ucie-rdi-to-pcie6-pipe7 | v0.7.3 | bootstrap | – | `VERILATOR_ROOT` fix |
| ucie2-pipe7-bridge | v0.7.4 | bootstrap | yes | see below |

### ucie2-pipe7-bridge

- Railway image now has cocotb 1.9.2 / pyuvm 4.0.1 / cocotb_coverage 1.2.0, Icarus and python3-dev, so
  the batch measures every tier: lint, pyuvm, uvm, trace-compare, fcov, coverage, formal. Latest run
  (`cb01711`, 2026-12-06): all PASS, rc=0, trace-compare 480 cycles identical, fcov 53/53 = 100%.
- RTL coverage is merged over all 14 directed PyUVM tests: **line 100% (74/74; 2 waived, unwaived
  74/76 = 97.4%), branch 100%**. Two block unit tests were added (`make mac-ctrl-pclk`,
  `make msgbus-framing`). The two waived lines are `if/else return` lines in `cmd_of()`, which
  Verilator's line coverage cannot count; they are listed with that reason in
  `dv/coverage_waivers.txt`. Coverage stays advisory (no `COV_MIN`).
- `make coverage` / `make waves` no longer overwrite the gate's per-cycle traces (`TRACE_DIR`).
- The EDA Playground bundle was regenerated (`make eda-check` clean).

## Open / next

- Re-sync the other 15 repos to kit v0.7.4 on their next kit change.
- `pcie-on-ucie-3d` was missing from the root `Makefile`'s `RTL_REPOS`, `README.md` and `DV_STANDARDS.md`; added 2026-12-07.
- 12 repos don't publish metrics from Railway yet.
- 9 repos still have `RR_STATUS=bootstrap` (Swarm B builds their random regression on first run).
- Locally, `make ci` assumes the pinned toolchain (e.g. axi-on-ucie-to-mem pins Verilator 5.048).

