# Minicheme Agent Instructions

Populate the conceptual chemical process dashboard (`process.json`) via `minicheme.py`; follow [`.agents/skills/minicheme/SKILL.md`](.agents/skills/minicheme/SKILL.md).

## Quick Path (Token-Optimized)
1. **Do NOT propose or invent process decisions.** Base every block strictly on user input, **Tier 1** `./references/` bibliography, physical properties, and verified heuristics. If required data is missing, call `python minicheme.py block <ID> ...` so the block stays **🔴 Red & Blocked**, then stop.
2. **Tier 2 Base Precedents (`minicheme.py precedents`) are analogy/baseline hints ONLY.** Never use a Turton base precedent to substitute for missing project data or unblock a Red card.
3. **Complete blocks strictly in Douglas order** (`BP-01` → `BP-02` → `RX-*` → `SP-*` → `HX-*` → `SM-01`): 🔴 Pending → 🔵 Processing (`start`) → 🟢 Solved (`finish`), continuing automatically until all blocks are Green or one hits Red (Blocked).
4. **Do NOT read `resources/heuristics/heuristics.json` or `resources/reference_processes/processes.json` directly.** Use `python minicheme.py next -p <folder>`, `heuristics`, and `precedents`.
5. **Do NOT edit `process.json` manually.** Every transition goes through `python minicheme.py <command>`.
6. Keep outputs strictly conceptual — no detailed stream balance matrices, piping lists, metallurgy schedules, or simulator convergence guides. Watch the live dashboard with `python minicheme.py serve`.
