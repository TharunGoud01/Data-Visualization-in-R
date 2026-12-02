# Santa 2026: Deep Forensic X-Ray at Verified Open Frontier **LB 125,260**

A complete, 100% exact-replay-verified structural audit of **ALL 1,000 scored puzzles** and **ALL 26,898 non-seed targets** of **Kaggle Santa 2026 (The Elf Calculator)** at the latest verified open frontier (**125,260 instructions**, exact 48-register replay PASS).

---

## 4 Headline Discoveries at LB 125,260

1. **Every Big Frontier Drop Is a Full Basin Jump (`Jaccard 0.14–0.30`), Not a Local Tweak:**
   Across the 12 puzzles that compressed **`125,283 → 125,260 (-23 ops)`** (see `frontier_cascades_125283_to_125260.csv`), every `-2` to `-4` breakthrough replaced **55%–86% of the entire program DAG** (`scored_0206: -4, Jaccard=0.14`; `scored_0895: -4, Jaccard=0.18`; `scored_0294: -2, Jaccard=0.27`; `scored_0205: -2, Jaccard=0.29`).
2. **Compression Trades Register Slack for Shorter DAGs:**
   In **9 of the 12** frontier cascades, peak live register pressure *increased* — with 4 puzzles (`scored_0206`, `scored_0294`, `scored_0632`, `scored_0853`) slamming directly into the **48-register hardware ceiling (`peak = 48`)**.
3. **The `7.0–7.3 bits/op` Entropy Wall vs `~9.5 bits/op` Theoretical Ceiling:**
   Over **90% of the entire competition score (`~113,000` ops across ~750 puzzles in `40–60b`)** sits right at `7.0–7.3 bits/op` (and only **1 single rematerialization** exists across all 1,000 programs: `scored_0470`). Lifting efficiency by just `+0.15 bits/op` (`7.20 → 7.35`) is worth **-1,500 to -2,000 instructions** — explaining the gap to the `#1` leaderboard (`123,300`).
4. **Even Removing the 48-Register Limit Only Shaves `-2` on 10 Giant 60-bit Puzzles:**
   Our `triwalk_leap --unconstrained` ablation (`Arch A1`) proved that **frozen shared hubs (`fanout >= 2`)**, not register pressure alone, are the dominant bottleneck — while our rematerialization packer (`Arch A2: pack_remat.cpp`) proved peak-49 DAGs can be packed into `<= 48` regs in 1 surgical split once `|V|` drops by `-2+`.

---

## Files Included

| File | Rows × Cols | What's Inside |
|---|---:|---|
| **`forensic_1000_puzzles.csv`** | `1,000 × 61` | Exact 48-reg peak liveness, recomputation tax, fanout, dead-zone (`58–92% B`) vs half-width (`35–58% B`) ratios, MST savings, GCD structure, 7 archetypes (`G1..G7`), and `136,809 → 125,260` trajectory. |
| **`targets_26898_shapley_xray.csv`** | `26,898 × 16` | Exact per-target private-cone cost, closing op, dead-zone helper count, and **Shapley amortized instruction share** (summing cleanly to `125,260.01`). |
| **`frontier_cascades_125283_to_125260.csv`** | `12 × 12` | Exact node-turnover (`nodes_removed`, `nodes_added`, `value_jaccard`) and register-peak shift (`peak_125283 → peak_125260`) for every single puzzle improved between `125,283` and `125,260`. |
| **`ablation_benchmarks.csv`** | `11 × 8` | Honest quantitative results of **11 optimization probes** (50B L1d-Bloom MITM, TDIFF, CF/GCD, RB-WRS, Potential-Hcub, Tiered Sniper, Horner LNS, Hybrid Crossover, Arch A1 Unconstrained, Arch A2 Remat Packer, Arch B Macro Ruin). |

---

## Companion Open Resources (Apache-2.0)
- **Verified `LB 125,260` Showcase Notebook:** [Santa 2026 | Verified Open Frontier | LB 125,260](https://www.kaggle.com/code/sefacicek46/santa-2026-verified-open-frontier-lb-125-260)
- **Programs & C++20 Engine (`12.3K+` downloads):** [sefacicek46/santa-2026-hyperwalk-programs-127988](https://www.kaggle.com/datasets/sefacicek46/santa-2026-hyperwalk-programs-127988)
- **551 Verified Alternative Lineages Pool:** [sefacicek46/santa-2026-verified-excess0-lineages-pool](https://www.kaggle.com/datasets/sefacicek46/santa-2026-verified-excess0-lineages-pool)

# Data Visualization Using R

## Project Overview
This project demonstrates data cleaning and visualization using R programming.

## Tools Used
- R Programming
- RStudio

## Project Activities
1. Data Importing
2. Data Cleaning
3. Bar Chart Visualization
4. Pie Chart Visualization

## Output
The project includes bar chart and pie chart visualizations.

## Conclusion
This project helps understand data analysis and graphical representation using R.
