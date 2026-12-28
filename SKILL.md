---
name: simulink-modeling-aesthetics
description: >-
  MathWorks Powertrain Blockset and MAB-inspired Simulink modeling aesthetics,
  programmatic .slx generation guidelines, bilingual Chinese+abbreviation labeling,
  sequential direct-wired leaf subsystem layout, Chinese multi-panel Scopes, and
  MATLAB R2023b compatibility audit gates. Use whenever building, refactoring,
  reviewing, or script-generating Simulink models for control systems, powertrains,
  or engineering theses.
---

# Simulink Modeling Aesthetics & Programmatic Build Guide

Follow this standard whenever creating, refactoring, or auditing Simulink (`.slx`) models—whether manually or via MATLAB scripts—to achieve MathWorks Official Reference Application visual quality, MAB (MathWorks Advisory Board) readability, and thesis/engineering presentation clarity.

## 1. Top-Level Architecture: 4-Column Flow & Low-Saturation Palette

- Enforce strict **left-to-right** forward flow and **right-to-left bottom** feedback return:
  1. `01 工况输入 (Scenario)` — Pastel Gray-Blue `[0.93, 0.95, 0.97]` (`#EDF2F7`)
  2. `02 分层控制策略 (Controllers)` — Pastel Blue `[0.91, 0.95, 0.99]` (`#E8F2FC`)
  3. `03 物理对象 (Plant)` — Pastel Green `[0.92, 0.96, 0.93]` (`#EAF5ED`)
  4. `04 数据记录与示波器 (Visualization)` — Pastel Cream `[0.99, 0.96, 0.90]` (`#FCF4E5`)
- Keep the top canvas to **4–6 high-level subsystems**; never expose raw `Gain`, `Sum`, or math blocks at root level.
- Bundle cross-subsystem interfaces (>3 signals) into formal **`Simulink.Bus`** objects (`ScenarioBus`, `CommandBus`, `MeasurementBus`, `MonitorBus`) with **ASCII** element names for code-generation and logging safety.
- Route top-level feedback underneath the main plant path through a mirrored return block (`Orientation = 'left'`).
- Add a clean top-left `Simulink.Annotation` title banner and optional clickable scenario-switch buttons (`ClickFcn`) cleanly below the feedback line.

## 2. Balanced Internal Wiring: Wide Architecture Pages vs. Direct Leaf Subsystems

Never use a one-size-fits-all layout:

- **Wide Architecture Pages** (e.g., `Controllers`, `RCU`, `GCU`, `Plant`, `Visualization`):
  - Use horizontal 16:9 / 3:2 multi-Area layouts (3–4 pastel Areas per page).
  - Connect the primary control path and physical energy path with **direct orthogonal wires**.
  - Use **local-scoped** `Goto`/`From` sparingly only for cross-area reused signals or Bus aggregation, keeping main logic readable in <10 seconds.
- **Leaf / Algorithm Subsystems** (e.g., `Engine`, `BatteryPack`, `ResidualLESO`, `LowPassPowerSplit`, `ReferenceGovernor`, `DynamicPower`):
  - **Never** render leaf subsystems as vertical `[From] → [Block] → [Goto]` lists.
  - Use **topological left-to-right column layout** (`Inport` at column 0 → compute blocks sorted by upstream barycenter → `Outport` at rightmost column) with **direct `add_line(..., 'autorouting', 'smart')` connections**.
  - Detect state-feedback blocks (`Unit Delay`, `Integrator`) closing loops, set `Orientation = 'left'`, and place them on dedicated horizontal feedback tracks **below** the forward chain.
  - Hide meaningless names (`ShowName = 'off'`) on pure math/routing blocks (`Sum`, `Product`, `Gain`, `Saturation`, `Mux`, `Bus Selector`, `Unit Delay`).

## 3. Bilingual `中文(英文缩写)` Labels & Anti-Truncation Sizing

- **Ports & Subsystem Names**: Name `In1`/`Out1` blocks (which render on subsystem box edges) and key subsystems in compact `中文(英文缩写)` format—e.g., `需求功率(P_req)`, `发电参考(P_ref)`, `实际转速(RPM)`, `荷电状态(SOC)`, `母线电压(U_dc)`, `增程器控制器(RCU)`, `线性扩张状态观测器(LESO)`.
- **Keep Internals ASCII**: Keep `Simulink.Bus` element names, workspace struct fields, and `To Workspace` variable names strictly ASCII.
- **Auto-Width Calculation**: Measure actual character widths (CJK wide + ASCII narrow) to size subsystem boxes (leaving generous central margin so left/right port labels never collide) and widen `Gain`/`Constant` blocks so parameter expressions (e.g., `R.Tg*R.J0*R.wo^2`) never truncate to `-K-`.
- **CJK Font Safety (Windows)**: Auto-detect an installed Simplified Chinese font (`Microsoft YaHei UI` → `Microsoft YaHei` → `SimHei`) and apply it to `DefaultBlockFontName`, `DefaultAnnotationFontName`, and `DefaultLineFontName`.

## 4. Interactive Chinese Multi-Panel Scopes

- Dedicate a right-side `02 中文示波器观测 (Chinese Scopes)` Area inside `Visualization`.
- Configure each `simulink/Sinks/Scope` via `ScopeConfiguration` (`NumInputPorts`, `LayoutDimensions`, `ShowLegend = true`, `ShowGrid = true`, Chinese `Title` and physical `YLabel`).
- **Critical Mux Legend Rule**: Name each individual signal line entering a `Mux` in Chinese (e.g., `整车负载`, `实际提供功率 (APU+电池)`, `低通需求 LPF`, `净发电 APU`), and leave the `Mux` output line **unnamed (`''`)** so the Scope displays clean per-trace Chinese legends instead of `CombinedName:1 / :2 / :3`.

## 5. MATLAB R2023b Compatibility & Verification Gates

Before finalizing any generated `.slx` model, enforce all five gates (see [R2023b Checklist & Snippets](./references/r2023b_checklist.md) for exact parameters):

1. **R2023b API Safety**: Do not use R2024b-only APIs (`Simulink.connectBlocks`, PID `extAW` port). Create Variant Subsystems directly via `add_block('simulink/Ports & Subsystems/Variant Subsystem', ...)` rather than setting read-only `'Variant','on'`; disable `FastRestart` when sweeping Variant choices.
2. **Static Code & Layout Audit**: Run `checkcode` (zero warnings) and run a static bounding-box overlap check across **every** subsystem page (0 overlaps).
3. **Compile & Algebraic-Loop Gate**: Set `AlgebraicLoopMsg = 'error'`, configure `PreLoadFcn` to auto-initialize parameters and Buses, and verify `set_param(mdl,'SimulationCommand','update')` succeeds cleanly.
4. **Independent Numerical Cross-Check**: Verify Simulink traces against an independent MATLAB reference solver (target RMSE `< 1e-4` on core states) whenever refactoring layout or wiring.
5. **Visual Screenshot Inspection**: Export PNG diagrams of the top level, wide architecture pages, `Visualization` Scopes, and representative leaf subsystems (`print('-s...', '-dpng', '-r200', ...)`) and visually inspect them for label collisions, truncation, or garbled CJK glyphs.
