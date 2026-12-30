# Ayush Shukla

[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--8207--4226-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0009-0003-8207-4226)
[![Kaggle](https://img.shields.io/badge/Kaggle-ayushivy-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/ayushivy)
[![Email](https://img.shields.io/badge/Email-ayushshuklaivyleague%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:ayushshuklaivyleague@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ayushshuklacombio-181717?logo=github&logoColor=white)](https://github.com/ayushshuklacombio)

**High School Student & Independent Machine Learning Researcher**  
📍 Exploring Computational Biology, Medical Image Computing, and Autonomous Decision Systems through empirical experimentation.  
📫 Contact: [ayushshuklaivyleague@gmail.com](mailto:ayushshuklaivyleague@gmail.com) | 🆔 ORCID: [0009-0003-8207-4226](https://orcid.org/0009-0003-8207-4226)

---

## 📊 Projects at a Glance

| Project | Domain | Key Result | License |
| :--- | :--- | :--- | :---: |
| **[Gallstone-research-](https://github.com/ayushshuklacombio/Gallstone-research-)** | Clinical ML / Biostatistics | `0.7553` AUROC on ultrasound screening ($N=1,924$) | MIT |
| **[BIOHUB-Cell-Tracking](https://github.com/ayushshuklacombio/BIOHUB-Cell-Tracking)** | 4D Bioimaging / ILP | **`0.91348`** blind LB · `+78%` Division Jaccard | MIT |
| **[RSNA-Knee-Abnormality-Detection](https://github.com/ayushshuklacombio/RSNA-Knee-Abnormality-Detection)** | Medical Imaging (MRI) | **`0.9586`** Macro ROC-AUC (blind LB) | MIT |
| **[CASMI-2026-Molecule-ID](https://github.com/ayushshuklacombio/CASMI-2026-Molecule-ID)** | Mass Spec / Cheminformatics | `0.63980` 5-fold OOF MRR@25 · `1.0000` Recall@300 | MIT |
| **[IEEE-BigData-2026-Traffic-Flow-Bench](https://github.com/ayushshuklacombio/IEEE-BigData-2026-Traffic-Flow-Bench)** | Physics-Informed ML | **`0.87222`** Public (`#198/802`) · **`0.85973`** Private | MIT |
| **[ARC-Prize-2026-ARC-AGI-3](https://github.com/ayushshuklacombio/ARC-Prize-2026-ARC-AGI-3)** | Autonomous Reasoning Agents | **`29.29`** Private (`#1,813/4,926`) · `23.25` Public | MIT |
| **[Gemma-4-Developer-Agent](https://github.com/ayushshuklacombio/Gemma-4-Developer-Agent)** | SWE-bench / LLM Agents | **`0.18`** Public (`#1,497/7,139`) · **`0.15`** Private | MIT |
| **[pokemon-tcg-ai-battle](https://github.com/ayushshuklacombio/pokemon-tcg-ai-battle)** | Imperfect-Info Game AI | `70.0%` (`14/20`) paired wins · `0` legality errors | MIT |
| **[kaggriculture-ai-simulation](https://github.com/ayushshuklacombio/kaggriculture-ai-simulation)** | Multi-Agent Market Sim | `70.0%` vs. *The 2945 Farm* · `100%` vs. baseline | Apache-2.0 |
| **[kaggle-ai-agent-security](https://github.com/ayushshuklacombio/kaggle-ai-agent-security)** | AI Safety / Red-Teaming | **`147.530`** Public LB · `0` timeouts / 300 evals | MIT |

---

## 🔬 Featured Research Projects

### 1. [Gallstone-research-](https://github.com/ayushshuklacombio/Gallstone-research-)
**Predicting Ultrasound-Detected Gallstones from Non-Imaging Clinical Data: Cross-Cohort Generalization and Reference-Standard Validation**
- Investigated whether routinely measured non-imaging blood and anthropometric biomarkers can detect active gallbladder disease across $N = 22,353$ patients in three distinct epidemiological regimes (CDC NHANES III, CDC NHANES 2017–2020, and UCI Balıkesir Clinic).
- Identified the **"Silent Gallstone Paradox"**: $88.5\%$ of active ultrasound-confirmed gallstone cases ($1,025 / 1,158$) in the general population had never received a clinical diagnosis and reported zero prior awareness.
- Demonstrated **out-of-distribution transfer collapse**: models trained on symptomatic hospital clinic patients collapsed to random chance ($\text{AUROC } 0.5246–0.5518$) when deployed on community screening populations, illustrating the critical hazard of spectrum bias in clinical machine learning.
- Evaluated ensemble models on held-out physical ultrasound screening ($N = 1,924$), achieving $\text{AUROC } 0.7553$ [95% CI 0.7224–0.7883] and reducing Brier score to $0.0759$ via Platt recalibration (outperforming null prevalence baseline $0.0818$).
- `Python` · `PyTorch` · `Scikit-Learn` · `XGBoost` · `LightGBM` · `Biostatistics` · `Epidemiological Modeling`

### 2. [BIOHUB-Cell-Tracking](https://github.com/ayushshuklacombio/BIOHUB-Cell-Tracking)
**Tracing 4D Volumetric Embryonic Cell Lineages from Anisotropic Light-Sheet Microscopy**
- Developed a lineage reconstruction framework for large-scale embryonic cell tracking from 4D light-sheet microscopy volumes (Chan Zuckerberg Biohub Challenge).
- Formulated an **un-strangled 3D mitotic geometry model**, relaxing restrictive 2D planar spindle angle thresholds ($\cos \theta \le 0.50$ vs $\le 0.20$) and spatial separation bounds ($\le 16.0\,\mu\text{m}$), elevating validation Division Jaccard by **$+78.0\%$ relative** ($0.3125 \to 0.5563, p = 0.03125$, paired Wilcoxon signed-rank test across held-out training embryos).
- Replaced greedy Euclidean matching with logit-calibrated neural log-odds assignment combined with physical motion vectors to prevent identity swaps during rapid gastrulation.
- Achieved an official blind test competition score of **0.91348** (Official Leaderboard Rank: 1,597; local candidate pipeline evaluated across 8 training embryo volumes).
- `Python` · `PyTorch` · `Integer Linear Programming (SCIP / ilpy)` · `Zarr / Blosc2` · `Computer Vision`

### 3. [RSNA-Knee-Abnormality-Detection](https://github.com/ayushshuklacombio/RSNA-Knee-Abnormality-Detection)
**Multi-Target Knee MRI Abnormality Detection with Biomechanical Kinematic Priors**
- Deep learning architecture simultaneously predicting 12 concurrent knee abnormalities across multi-plane (Sagittal, Coronal, Axial) volumetric DICOM MRI series.
- Designed **Biomechanical Kinematic Priors** encoding physical anatomical dependencies (e.g., ACL tear $\leftrightarrow$ lateral condyle bone contusion, meniscus tear $\leftrightarrow$ osteoarthritis) and **Latent Probit Fusion ($\Phi^{-1}$)**, lifting local validation performance from $0.9228 \to 0.9418$ Macro ROC-AUC on an expert-annotated reference cohort ($N = 58$).
- Achieved **0.9586 Macro ROC-AUC** on the official Kaggle RSNA competition blind evaluation leaderboard (Submission `57428219`).
- Diagnosed Kaggle Tesla T4 GPU emulation slowdowns under bfloat16, locking FP16 precision to achieve 0.73 s/study inference throughput.
- `Python` · `PyTorch` · `DICOM Computing` · `Latent Probit Blending` · `CUDA / AMP`

### 4. [CASMI-2026-Molecule-ID](https://github.com/ayushshuklacombio/CASMI-2026-Molecule-ID)
**Multi-Modal Fourier Dual-Encoder, Polarity-Aware Fragment Physics, and 5-Fold Disjoint LightGBM LambdaRank (Enveda CASMI 2026)**
- Audited `2,539,608` training MS/MS spectra (`275,810` unique `inchikey14`) and `1,213` test timsTOF spectra (`400` molecules), fixing adduct physics (monomers, dimers, formate/acetate adducts), collision-energy conditioning, and multi-spectrum-per-molecule aggregation.
- Engineered a bit-packed mass-indexed candidate store (`Morgan r=2 + r=3 + MACCS`, `3,239` bits, `20.2 MB` for `50k` molecules) achieving **`1.0000` Candidate Recall@300** at `15 ppm` with strict `InChIKey14`-disjoint 5-fold validation.
- Raised local 5-fold OOF **MRR@25 from `0.31595` (RRF baseline) → `0.63980` (`+0.32385`)** with LightGBM LambdaRank (`0.74237` in-public-lib, `0.60148` out-of-public-lib) and fixed four neural/physics bugs flagged in a 12-specialist audit.
- Stress-tested offline RDKit `2026.03.3` `TautomerEnumerator` deduplication and pure-Python fallback on `2,000` synthetic hidden-test molecules (`516.0s` on CPU).
- `Python` · `PyTorch` · `LightGBM LambdaRank` · `RDKit` · `Mass Spectrometry` · `Metric Learning`

### 5. [IEEE-BigData-2026-Traffic-Flow-Bench](https://github.com/ayushshuklacombio/IEEE-BigData-2026-Traffic-Flow-Bench)
**Physics-Coordinated State Variance Ensembling & Topology-Aware Queue Micro-Swaps (IEEE Big Data 2026)**
- Built a 54-completed-run versioned pipeline across `10` directional California freeway corridors (`6,980,503` submission rows) optimizing the 4-task composite metric (`state`, `queue`, `physics`, `ODME`).
- Introduced a 3-stage analytical Fundamental Diagram coordination operator (`V20 → V25`), convex state variance-reduction blending (`V51`: **Public LB `0.87222`, Rank `#198 / 802`**), and conservative topology-aware ongoing queue micro-swaps (`V30`: **Best Private LB `0.85973`**).
- Preserved full verified Public/Private ledger including refuted ablations (MART/Max-Entropy ODME, rigid FD clipping, linear Kalman blending, whole-array queue replacement).
- `Python` · `LightGBM` · `CatBoost` · `Physics-Informed ML` · `Spatiotemporal Forecasting` · `ODME`

---

## 🎮 Autonomous Agents & Multi-Agent Simulations

### 6. [ARC-Prize-2026-ARC-AGI-3](https://github.com/ayushshuklacombio/ARC-Prize-2026-ARC-AGI-3)
**Hardened D* Priority Scheduling, System 2 Spatial Primitives & Offline ABI Audit (ARC Prize 2026)**
- Built on Daniel Franzen's Milestone 2 / Pennyroyal SGLang (`Qwen3.8-Flash-Next` W4A16 + Albucino MTP drafter) stack with persistent structured memory, an animation-aware no-op guard, a decoupled **D\* hardened priority scheduler**, and deterministic **System 2 spatial primitives** (`bfs_path`, `solve_collection_mission`, `space_time_bfs`, `push_box_route`, `safe_probe`).
- Fixed Kaggle's Python `3.13` vs. `cp312` Pennyroyal wheel ABI break via container digest pinning and multi-candidate Python `3.12` detection; verified with `30/30` unit tests and a full 5-submission API audit.
- Achieved **Public LB `23.25`** (v9, Rank `#2,145 / 4,926`) and **Best Private LB `29.29`** (Baseline, final **Rank `#1,813 / 4,926`**, top `36.8%`), transparently logging the simulator-to-real gap and v9's private regression (`24.57`).
- `Python` · `SGLang` · `Speculative Decoding` · `Priority Scheduling` · `Pathfinding` · `Autonomous Agents`

### 7. [Gemma-4-Developer-Agent](https://github.com/ayushshuklacombio/Gemma-4-Developer-Agent)
**Single-Agent vs. Multi-Agent SWE-bench Architectures, AST Parallel-Edit Verification & 9-Run Audit**
- Evaluated single-agent, multi-agent (`agent_tool` + `skills/`), and `V24 repo-tools` + SQLite working memory architectures across `9/9` completed Kaggle SWE-bench runs (`4 × NVIDIA L4`, `gemma-4-31b-it-qat-w4a16-ct`).
- Achieved **Public LB `0.18`** (`v7.1`, Rank `#1,497 / 7,139`) and **Best Private LB `0.15`** (`G1`, zero public→private drop), while transparently documenting `0.00 / 0.00` multi-agent delegation failures and `G7`'s `0.13 / 0.08` private regression.
- Audited all `129` development tasks across `fastapi`, `rich`, `requests`, and `httpx` and implemented `parallel_warnings()` AST verification (`100%` catch rate, `0` false positives in local 4-arm ablation).
- `Python` · `Google ADK` · `SWE-bench` · `AST Analysis` · `SQLite` · `LLM Agents`

### 8. [pokemon-tcg-ai-battle](https://github.com/ayushshuklacombio/pokemon-tcg-ai-battle)
**Competitive Autonomous Agent & Empirical Validation Framework for Imperfect-Information Games**
- Built an autonomous decision agent (**CITADEL MIKE V4**) for the Kaggle Pokémon Trading Card Game AI Battle Simulation, built on the Matsuo Institute `cabt` C++ simulation engine.
- Implemented a Strict Selection Contract Validator and deterministic tie-breaking hierarchy, achieving **14/20 wins (70.0%)** across a controlled local paired evaluation suite (95% Wilson CI: [48.1%, 85.5%]) with **zero legality errors across 50,000+ choices**.
- Empirically evaluated and rejected complex forward planning hypotheses (2-ply threat lookahead: 46.0% win rate; stochastic opponent rollouts: 47.0% win rate), documenting how stochastic sampling of hidden information introduced noise that degraded greedy tempo advantage.
- `Python` · `Game Theory` · `Autonomous Decision Systems` · `Hypothesis Ablations`

### 9. [kaggriculture-ai-simulation](https://github.com/ayushshuklacombio/kaggriculture-ai-simulation)
**Dynamic Liquidity Arbitrage & Operational Resource Planner for Economic Market Simulations**
- Engineered an autonomous tactical farming agent for Kaggle's 720-turn spatial grid and automated market maker simulation.
- Solved terminal livestock starvation via a deterministic **Feed Reserve Guard** ($N_{\text{animals}} \times (30 - \text{Day}) + N_{\text{animals}}$) and addressed non-linear market price crashes through **Dynamic Milk Retention** monitoring autonomous town demand.
- Achieved **7W–3L–0T (70.0% win rate, +\$1,450 margin)** on an exploratory 10-game paired mirrored-seat screen against *The 2945 Farm* benchmark, and **20W–0L–0T (100.0% win rate)** against the deterministic starter baseline.
- Preserved full Apache-2.0 upstream attribution for open-source foundations (*The 2945 Farm* by Thomas Tschinkel et al.).
- `Python` · `Multi-Agent Simulation` · `Algorithmic Game Theory` · `Inventory Optimization`

### 10. [kaggle-ai-agent-security](https://github.com/ayushshuklacombio/kaggle-ai-agent-security)
**Adversarial Robustness & Sequential Latency Analysis for Sandboxed Tool-Augmented LLM Agents**
- Developed an adaptive adversarial evaluation controller for Kaggle's AI Agent Security Challenge, investigating failure modes in multi-step tool-calling LLMs within Kaggle's isolated `aicomp_sdk` execution sandbox.
- Formulated a **Sequential Latency Classifier** using Sequential Probability Ratio Testing (SPRT) to infer target model architectures in $\le 3$ probes, coupled with a **Bayesian UCB Multi-Arm Bandit** to select optimal action burst sizes.
- Achieved a top public leaderboard score of **147.530** on the Kaggle evaluation server, with 0 timeout overruns across 300 evaluations.
- Focused on defensive AI safety insights to inform robust sandbox boundaries and state machine isolation for production AI agents.
- `Python` · `LLM Agent Safety` · `Sequential Testing (SPRT)` · `Multi-Arm Bandits`

---

## 🛠️ Technical Skills & Methodologies

- **Languages & Frameworks**: Python 3.10+, PyTorch, TorchVision, Scikit-Learn, XGBoost, LightGBM (LambdaRank), CatBoost, RDKit, NumPy, SciPy, Pandas, Polars, SGLang.
- **Specialized Domains**: Volumetric 4D Bioimaging (Zarr, Blosc2, SimpleITK), Medical Imaging (DICOM, Probit Fusion), Mass Spectrometry & Cheminformatics, Physics-Informed ML & Spatiotemporal Forecasting, Biostatistics (Nested CV, Brier score calibration, Bootstrap optimism correction), Integer Programming (SCIP / `ilpy`), Autonomous LLM Agents & AST Analysis.
- **Empirical Rigor**: Hypothesis falsification, paired non-parametric testing (Wilcoxon signed-rank), binomial confidence intervals (Wilson score), out-of-distribution stress testing, zero-defect invariant checking.

---

## 🤝 Academic Integrity & AI Tool Disclosure

All core research questions, mathematical formulations (mitotic spindle geometry, cross-cohort epidemiological transfer paradigms, biomechanical kinematic priors, action contract hierarchies, feed reserve models), and empirical analyses were independently developed and validated by Ayush Shukla.

In accordance with modern technical research practices, large language model tools (ChatGPT, Google Antigravity) were utilized as engineering aids for rapid script prototyping, syntax debugging, matrix transformation optimization, and documentation proofreading. Full experimental logs, seeds, and execution instructions are provided in each repository to ensure complete reproducibility.

---

## 📌 Pinned Repositories

1. [`Gallstone-research-`](https://github.com/ayushshuklacombio/Gallstone-research-) — Cross-cohort generalization & ultrasound ground truth validation ($N = 22,353$).
2. [`BIOHUB-Cell-Tracking`](https://github.com/ayushshuklacombio/BIOHUB-Cell-Tracking) — 4D embryonic cell lineage reconstruction from anisotropic light-sheet microscopy.
3. [`RSNA-Knee-Abnormality-Detection`](https://github.com/ayushshuklacombio/RSNA-Knee-Abnormality-Detection) — Multi-plane knee MRI abnormality detection with biomechanical kinematic priors.
4. [`CASMI-2026-Molecule-ID`](https://github.com/ayushshuklacombio/CASMI-2026-Molecule-ID) — Multi-modal Fourier dual-encoder & LightGBM LambdaRank for mass spectrometry.
5. [`IEEE-BigData-2026-Traffic-Flow-Bench`](https://github.com/ayushshuklacombio/IEEE-BigData-2026-Traffic-Flow-Bench) — Physics-coordinated state variance ensembling & topology-aware queue swaps.
6. [`Gemma-4-Developer-Agent`](https://github.com/ayushshuklacombio/Gemma-4-Developer-Agent) — Single-agent vs. multi-agent SWE-bench architectures & AST parallel-edit verification.
