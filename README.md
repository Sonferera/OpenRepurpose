# OpenRepurpose

**Reproducible In-Silico Drug Repurposing & Multi-Drug Safety Studio for Neglected Tropical Diseases**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](requirements.txt)
[![Next.js 15](https://img.shields.io/badge/Web_Studio-Next.js_15-000000.svg)](web/)
[![Seed: 42](https://img.shields.io/badge/Deterministic_Seed-42-2E7D32.svg)](artifacts/run_manifest.json)

> **Clinical Safety Notice:** OpenRepurpose is a pre-clinical computational triage workbench for research prioritization only. Model 1 drug–target binding affinity ($pK_d = -\log_{10} K_d$, $A \to P$) and Model 2 pairwise drug–drug interaction risk ($A \leftrightarrow B$) are evaluated strictly separately; no composite mixture $pK_d$ or clinical proof of safety is claimed. Unrecorded DrugBank pairs are **not** clinical proof of safety, and corticosteroids are immunosuppressive and clinically contraindicated as monotherapy for infectious diseases. Never use predictions for clinical diagnosis, treatment selection, or self-medication.

Built for **AI for Medicine: A Global Student Hackathon on the Future of Care** (Open Health AI Collective). This repository is open-source and publicly available at [github.com/Sonferera/OpenRepurpose](https://github.com/Sonferera/OpenRepurpose) under the MIT License.

---

## Why OpenRepurpose?

Academic and public-health laboratories studying Neglected Tropical Diseases (NTDs) such as Tuberculosis, Malaria, Dengue, Chagas disease, and Visceral Leishmaniasis face three practical bottlenecks when prioritizing approved drugs for wet-lab testing:

1. **Assay Budget Constraints:** Exhaustively testing `2,249` approved small-molecule therapeutics in biochemical $K_d$ assays costs roughly `$337,350` per target at `$150 / compound`.
2. **Single-Target Literature Reporting Bias:** In public affinity repositories (`BindingDB_Kd`), **70.3%** of compounds are measured on only a single target without cross-family negative controls, causing standard DTI models to rank promiscuous scaffolds (such as topical corticosteroids) artificially high on every protein.
3. **Combination Regimen Safety:** Real-world NTD treatments (e.g., Tuberculosis and Malaria regimens) rely on multi-drug combinations where pharmacokinetic and toxicity interactions must be audited alongside target affinity.

**OpenRepurpose** solves all three in an open, deterministic (`SEED = 42`), consumer-GPU-friendly (`4 GB VRAM fp16` or CPU) dual-engine pipeline paired with a zero-backend-capable **Editorial Molecular Triage Studio v2**, an optional security-hardened **FastAPI Bridge**, and a **6-Tool MCP Server** (Streamable HTTP `/mcp` + Local Stdio).

---

## How to Run

OpenRepurpose can be run in three ways: as a **zero-backend web application**, with the **local FastAPI + Remote MCP server** for live custom scoring, or as a **full end-to-end ML training & evaluation pipeline**.

### 1. Zero-Backend Web Studio (Recommended Quickstart)

All precomputed screening results (`2,249` approved drugs across `8` UniProt targets, `470` light/dark RDKit 2D attribution SVGs, `235` 3D MMFF94 SDF conformers, `528` live NCBI PubMed novelty queries, and full Model 1 DTI + Model 2 DDI benchmark artifacts) are committed in `web/public/data/` so the Studio works immediately without a GPU or backend server:

```bash
git clone [https://github.com/Sonferera/OpenRepurpose.git](https://github.com/Sonferera/OpenRepurpose.git)
cd OpenRepurpose/web
npm install
npm run dev
# Or build & serve the static export bundle (also Vercel-ready via root vercel.json):
# npm run build && npx serve out -l 3000
```

Open `http://localhost:3000/` for the Editorial Landing Page or `http://localhost:3000/studio/` for the Molecular Triage Studio v2.

#### Static Cloud Deployment (Zero-Backend Demo)

Because `web/` exports a self-contained static site (`web/out/`) with all precomputed screening, 2D SVG, 3D SDF, and benchmark assets in `web/public/data/`, the repository ships with a root **`vercel.json`** (`outputDirectory: "web/out"`, `trailingSlash: true`, and security headers). Import the repository directly in Vercel (or point Cloudflare Pages / Netlify to build `cd web && npm ci && npm run build` with output `web/out`) for an instant public demo.

### 2. Local FastAPI Bridge & Grounded MCP Server (Optional Live Inference)

To unlock **Full-DB live search (`13,239` drugs / `1,453` targets)**, **live Mix & Regimen Lab (`1–4` drugs × `1–2` targets)**, **custom `FASTA + SMILES` scoring**, and the **Remote Streamable HTTP `/mcp` server**:

```bash
# From repository root:
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt

# Start the security-hardened local FastAPI & Remote HTTP MCP bridge:
python -m uvicorn api.server:app --host 127.0.0.1 --port 8000
```

To connect AI agents via **Local Stdio MCP** without HTTP keys:

```bash
python -m api.mcp_server
```

> **Remote / Tunneled Deployments:** By default `/api/mcp/keys` is restricted to direct loopback callers and `/mcp` enforces DNS-rebinding protection (`127.0.0.1` / `localhost`). If exposing the bridge behind a tunnel or reverse proxy, configure `OPENREPURPOSE_ADMIN_TOKEN` and `MCP_ALLOWED_HOSTS` in `.env` (see `.env.example`) and enter the Admin Token in Studio → **MCP** → *Admin Token (Optional)*.

### 3. Full End-to-End ML Pipeline Reproduction (`SEED = 42`)

Zero metrics, ranks, molecular structures, or PubMed counts are hardcoded in the UI. Every downloaded upstream archive is SHA-256 verified against `PINNED_RAW_DATASET_SHA256` before processing:

```bash
# 1. Run the 45-test zero-leakage, cheminformatics, DDI, FastAPI, MCP & security suite
pytest ml/tests/ -v

# 2. Reproduce Model 1 (9-model DTI dual-benchmark & 58,847-pair combined ensemble)
python scripts/reproduce_eval.py

# 3. Reproduce Model 2 (order-invariant DrugBank DDI benchmark & 175,785-pair lookup)
python scripts/train_ddi.py

# 4. Reproduce 2,249-drug NTD screening, 32-protein Delta-pKd, 2D/3D structures, & PubMed audit
python scripts/precompute_screening.py
```

---

## Core Technical Contributions

- **Model 1 — Drug–Target Affinity (`2,541`-Dim Protein–Ligand Fusion):**
  - Combines attention-masked mean-pooled `facebook/esm2_t6_8M_UR50D` protein embeddings (`320` dims, `fp16`) with chirality-aware RDKit Morgan fingerprints (`2,048` bits, `radius = 2`), `166` MACCS keys, and `7` standardized physicochemical descriptors.
  - Validation-selected **5-Model Cross-Family Simplex Ensemble** (`Ridge Linear`, `LightGBM`, `XGBoost CUDA`, `CatBoost`, `PyTorch Two-Tower Residual MLP`) trained over `58,847` deduplicated experimental $K_d$ pairs (`Davis` + `BindingDB_Kd`), achieving the lowest mean validation RMSE across all 6 anti-leakage splits (**`0.7050`** vs. `0.7596` for 2-model hybrid) with `4 / 4 PASS` Y-Randomization checks.
- **32-Protein Target Selectivity Normalization ($\Delta pK_d$):**
  - Scores every drug against a disjoint 32-protein cross-family reference panel (`5-mer Jaccard < 0.40` from all 8 targets) to compute $\Delta pK_d = \widehat{pK_d}(d, t) - \mu_{\text{bg}}(d)$.
  - On the `human_abl1` positive control, $\Delta pK_d$ recovers **all 5/5 FDA clinical BCR-ABL1 inhibitors in the Top 20 of 2,249 approved drugs** (`Bosutinib #1`, `Dasatinib #2`, `Imatinib #4` [+451 ranks], `Ponatinib #11`, `Nilotinib #20` [+574 ranks]) while demoting ubiquitous corticosteroids across 7 of 8 targets.
- **Model 2 — Order-Invariant Multi-Drug Interaction Safety (DrugBank DDI):**
  - Curated `175,785` clean unordered drug pairs (`191,808` raw TDC DrugBank DDI rows across `1,569` organic drugs & `1,036` Bemis-Murcko scaffolds) across 6 clinical risk categories plus exact DrugBank mechanism lookup.
  - Mathematically symmetric **Cross-Regime Ensemble** (`max |P(A,B) - P(B,A)| = 0.00e+00`) blending PyTorch GPU `fp16` Siamese Two-Tower MLP (`48.19%`), LightGBM (`35.51%`), XGBoost CUDA (`8.42%`), and CatBoost (`7.89%`) evaluated across Warm-Pair, Cold-Drug S1 (1 unseen drug), Cold-Drug S2 (both unseen drugs), and Y-Randomization (`0.5028` ROC-AUC null collapse).
- **Full-DB Mix & Regimen Lab (`1–4 Drugs × 1–2 Targets`):**
  - On-demand local search across `13,239` organic drugs (FDA, DrugBank IDs, INN/USAN synonyms like `acetaminophen -> Paracetamol` and `rifampicin -> Rifampin`, or raw SMILES) and `1,453` protein targets (`1,455` cached ESM-2 embeddings or custom FASTA).
  - Strictly separates Model 1 single-drug affinity (`Lab Kd` ground truth vs. `AI Predicted`) from Model 2 pairwise DDI safety, with bidirectional workflow chaining between Screening and Mix Lab.
- **Editorial Molecular Triage Studio v2 (`web/`):**
  - **Editorial Landing Page (`/`)** with framed sculpture hero and verified benchmark overview + **Triage Studio v2 (`/studio/`)** featuring a calm 60px top bar (`Screening`, `Mix Lab`, `Benchmarks`, `Errors & Risks`) and an equal-height 2-column Screening split (`ScreeningTablePane` / `BranchingGraphStage` + `MoleculeDossierPane` with inline `2D Attribution | 3D Conformer`).
  - Zero-glare **Warm Archival Paper** (`#EFECE4` / `#F6F3EC`, Prussian Cobalt `#1E3A6D`, Burnished Terracotta `#9A4322`) and **Obsidian Lab Dark** (`#111317` / `#181B22`, Steel Cobalt `#7AA6F0`, Burnished Copper `#E08A5E`) themes with `Newsreader` editorial typography and seamless RDKit 2D SVG integration.
  - Includes **Platform Guide**, **10-Step Interactive Spotlight Live Tour**, **Margin-Safe A4 Wet-Lab Triage PDF Sheet**, live assay budget simulator (`$50–$500 / compound`), and **Connect MCP** modal.
- **Grounded MCP Server (Remote Streamable HTTP `/mcp` + Local Stdio):**
  - Exposes 6 scientific tools (`list_targets_and_search_db`, `get_precomputed_candidates`, `score_drug_target`, `check_drug_pair_ddi`, `evaluate_regimen_mix`, `check_pubmed_novelty`) with structured provenance metadata so AI agents retrieve deterministic local ML predictions instead of hallucinating pharmacological numbers.
- **Security Audit & Runtime Hardening (`docs/security-audit/`):**
  - Hardened against all 6 source-level audit leads: loopback / `OPENREPURPOSE_ADMIN_TOKEN` (`X-Admin-Token`) protection and proxy/origin guards on `/api/mcp/keys`, fail-closed `_AuthenticatedMcpASGIApp` mount wrapper, default-on DNS-rebinding protection (`Host` + `Origin` validation via `TransportSecuritySettings`), `threading.RLock` + OS lockfile + atomic `mkstemp` writes in `MCPKeyStore`, sanitized `503` error responses (zero path disclosure), and pinned SHA-256 dataset download verification (`PINNED_RAW_DATASET_SHA256`).

---

## Evaluation

### Clinical Units, Stated Assay Cost & Measurement Methodology

- **Biochemical & Clinical Potency Units ($pK_d$ and $K_d$):** Binding affinity is predicted and evaluated in logarithmic dissociation constant units, $pK_d = -\log_{10}(K_d \text{ in Molar})$, where higher $pK_d$ denotes tighter target binding (e.g., $pK_d = 7.0$ corresponds to $K_d = 100\text{ nM}$, and $pK_d = 8.0$ corresponds to $K_d = 10\text{ nM}$). Active hits for enrichment and triage cost evaluation are defined at the standard biochemical potency threshold of **$pK_d \ge 7.0$ ($K_d \le 100\text{ nM}$)**.
- **Stated Assay Cost Metric (`USD per Active Hit`):** Wet-lab screening expenditure is measured at **`$150` per compound** (standard single-concentration/dose-response biochemical $K_d$ assay cost, totaling `$337,350` to exhaustively screen all `2,249` approved drugs on one target). For a Top-5% prioritized screening triage ($N_{\text{tested}} = \lceil 0.05 \times N_{\text{test}} \rceil$), cost per recovered active hit is computed as:
  $$\text{Model Cost / Hit} = \frac{N_{\text{tested}} \times \$150}{\text{Hits @ Top 5\%}}, \qquad \text{Random Cost / Hit} = \frac{N_{\text{test}} \times \$150}{\text{Total Active Hits}}$$
- **How We Measured It (Leakage-Free Protocol, `SEED = 42`):**
  1. **Zero-Leakage Splits:** All `58,847` DTI pairs (`Davis` and `BindingDB_Kd`) and `175,785` DDI pairs (`DrugBank DDI`) were partitioned into disjoint train/validation/test sets (`SEED = 42`) with `0` pair overlap, `0` shared `InChIKey14` / Bemis-Murcko scaffolds in `Cold-Drug` splits, and `0` shared protein sequences in `Cold-Target` splits.
  2. **Null-Model Sanity Checks:** Target labels were shuffled (`Y-Randomization`) to verify that predictive signal collapses to random chance (`4 / 4 PASS` on Model 1; `0.5028` ROC-AUC on Model 2).
  3. **Clinical Positive-Control Recovery:** On `human_abl1`, we measured rank recovery of all 5 FDA-approved BCR-ABL1 inhibitors (`Bosutinib`, `Dasatinib`, `Imatinib`, `Ponatinib`, `Nilotinib`) across `2,249` approved drugs before and after 32-protein $\Delta pK_d$ selectivity calibration.

Full tables, simplex weights, per-target top candidates, and worst-case error audits are documented in **[docs/EVALUATION_REPORT.md](docs/EVALUATION_REPORT.md)** and **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

### Model 1 — Drug–Target Affinity (`openrepurpose_ensemble`)

| Benchmark & Split | Val RMSE ($pK_d$) | Test RMSE ($pK_d$) | CI | ROC-AUC | PR-AUC | EF@5% | Hits @ Top 5% | Model Cost / Hit (`$150`) | vs. Random Cost / Hit |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BindingDB_Kd · Cold-Target** | 0.9950 | **0.8950** | **0.7900** | 0.8509 | 0.5865 | **4.99x** | 269 / 1,078 (24.9%) | **\$193** | \$962 (**-80.0%**) |
| **BindingDB_Kd · Cold-Drug** | 0.9723 | **1.0145** | **0.7201** | 0.8152 | 0.6201 | **4.82x** | 297 / 1,231 (24.1%) | **\$175** | \$843 (**-79.3%**) |
| **BindingDB_Kd · Warm** | 0.6200 | **0.6072** | **0.8794** | 0.9555 | 0.8600 | **5.46x** | 338 / 1,238 (27.3%) | **\$154** | \$838 (**-81.7%**) |
| **Davis Kinase · Cold-Target** | 0.5945 | **0.5741** | **0.8315** | 0.9036 | 0.5129 | **9.18x** | 107 / 233 (45.9%) | **\$272** | \$2,495 (**-89.1%**) |
| **Davis Kinase · Cold-Drug** | 0.5912 | **0.7201** | **0.6269** | 0.7021 | 0.1655 | **5.08x** | 43 / 169 (25.4%) | **\$663** | \$3,364 (**-80.3%**) |
| **Davis Kinase · Warm** | 0.4568 | **0.4482** | **0.8933** | 0.9579 | 0.7078 | **10.79x** | 143 / 264 (54.2%) | **\$204** | \$2,197 (**-90.7%**) |

### Model 2 — Multi-Drug Safety (`ddi_ensemble`, Order-Invariant DrugBank DDI)

| Regime (DrugBank DDI · `175,785` Unique Pairs) | Val ROC-AUC | Test ROC-AUC | Test PR-AUC | Test Log-Loss | Test F1 (Val Thr.) | Leakage & Symmetry Audit |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Warm-Pair** (Known Drugs, Unseen Pairs) | 0.9974 | **0.9976** | **0.9978** | 0.0580 | 0.9809 | `0` pair overlap |
| **Cold-Drug S1** (1 Unseen Scaffold Drug / Pair) | 0.8597 | **0.8530** | **0.8413** | 0.4956 | 0.7818 | `0` InChIKey14 & scaffold overlap |
| **Cold-Drug S2** (Both Drugs Unseen Scaffolds) | 0.6989 | **0.7200** | **0.6926** | 0.6210 | 0.7080 | `0` InChIKey14 & scaffold overlap |
| **Y-Randomization Null Check** (`Cold-Drug S1`) | — | **0.5028** | 0.5004 | 0.6948 | 0.5021 | **PASS** (null collapse) |

---

## Who Benefits, and Who Could Be Harmed

### Who Benefits
- **Academic & Public-Health NTD Research Laboratories:** Teams investigating Tuberculosis (`mtb_pknb`, `mtb_inha`), Malaria (`pf_cdpk1`, `pf_dhfr`), Dengue (`denv2_ns3`), Visceral Leishmaniasis (`ld_crk3`), and Chagas disease (`tc_gsk3`) can reduce wet-lab biochemical screening expenditure per active hit by **79.3%–90.7%** (`$154–$272` vs. `$838–$2,495` random screening) and prioritize existing FDA-approved drugs with established human safety profiles.
- **Medicinal Chemists & Translational Researchers:** Gain transparent 2D atom-level attribution maps, 3D conformers, automated NCBI PubMed novelty audits, and pairwise DrugBank DDI risk checks before procuring compounds for combination assays.
- **Patients & Communities Affected by Neglected Tropical Diseases:** Indirectly benefit from accelerated, lower-cost pre-clinical discovery pipelines for diseases historically underfunded by commercial pharmaceutical R&D.

### Who Could Be Harmed (Risks & Clinical Boundary Conditions)
- **Patients or Clinicians Misusing Pre-Clinical Scores for Treatment:** Computational affinity ($pK_d$) does not guarantee intracellular membrane permeability, *in vivo* pharmacokinetics, or clinical efficacy. Conversely, prodrugs requiring pathogen enzymatic bioactivation (such as mycobacterial `KatG` activation of Isoniazid) may score low as parent molecules. *Mitigation:* OpenRepurpose enforces strict pre-clinical research-only disclaimers across the UI, API, README, and exported A4 PDF sheets, and prohibits clinical diagnosis or self-medication use.
- **Malaria or Infectious-Disease Patients if Corticosteroid Hits Are Misinterpreted:** Although 32-protein $\Delta pK_d$ demotes promiscuous topical corticosteroids across 7 of 8 targets (e.g., `Prednisolone-tebutate` drops from raw `#5` to `#644` on `mtb_pknb`), hydrocortisone esters remain near the top of `pf_cdpk1`. Because corticosteroids suppress host immunity and are clinically contraindicated as monotherapy for malaria and systemic infections, acting on those hits without clinical domain filtering would be harmful. *Mitigation:* Both the Studio UI and evaluation report display an explicit immunosuppressive contraindication warning on corticosteroid candidates.
- **Downstream Researchers Over-Trusting Out-of-Domain Targets or Unrecorded Drug Pairs:**
  1. **Out-of-Domain Non-Kinase Targets:** While `mtb_pknb`, `pf_cdpk1`, `ld_crk3`, `tc_gsk3`, and `human_abl1` lie inside kinase sequence homology, `denv2_ns3`, `pf_dhfr`, and `mtb_inha` are non-kinase enzymes outside primary kinase training density; purchasing compounds solely on 1D/2D scores could waste wet-lab funds. *Mitigation:* These targets are explicitly flagged as `Out-of-Domain (High Uncertainty)` requiring 3D structure-based docking before wet-lab purchase.
  2. **Separate Model 1 vs. Model 2 Boundaries:** Model 1 estimates single-drug $\times$ single-target binding affinity ($pK_d$) and Model 2 estimates pairwise drug–drug interaction risk ($A \leftrightarrow B$); neither models physical mixture synergy, host off-target ADMET/cardiotoxicity, or cellular permeability, and unrecorded DrugBank pairs are negative proxies rather than clinical proof of safety. *Mitigation:* Model 1 and Model 2 outputs are strictly decoupled in the UI, API, and MCP responses.

---

## Repository Structure

```text
OpenRepurpose/
├── .github/workflows/ci.yml     # Automated 45-test pytest (ML + API + MCP + Security) & Next.js build CI
├── vercel.json                  # One-click static export deployment config with security headers
├── api/
│   ├── server.py                # Hardened FastAPI bridge (/api/predict, /api/mix, /api/catalog, /mcp)
│   ├── services.py              # Shared Model 1 DTI + Model 2 DDI inference service layer
│   ├── catalog.py               # 13,239-drug & 1,453-target Full-DB search & synonym resolver
│   ├── mcp_server.py            # 6-tool grounded MCP server (Stdio + Streamable HTTP, DNS-rebinding safe)
│   └── mcp_keys.py              # Process-locked, atomic SHA-256 hashed MCP API key store
├── artifacts/run_manifest.json  # SHA-256 hashes & reproduction metadata (heavy models gitignored)
├── docs/
│   ├── ARCHITECTURE.md          # Feature specification, leakage protocol, and system design
│   ├── EVALUATION_REPORT.md     # Complete 9-model DTI tables, Y-randomization, and 8-target results
│   └── security-audit/          # Source-level security audit ledger, findings & architecture analysis
├── ml/                          # SHA-256 verified loaders, splits, ESM-2/RDKit, DTI & DDI models, PubMed
│   └── tests/                   # 45 unit, anti-leakage, DDI symmetry, API, MCP & security regression tests
├── scripts/                     # Single-command DTI eval, DDI training, & FDA screening scripts
├── web/                         # Static-exportable Next.js 15 Editorial Landing Page & Triage Studio v2
│   └── public/
│       ├── images/              # Editorial hero artwork
│       ├── data/                # Verified DTI/DDI JSONs, 235 3D SDFs, and 470 Paper/Dark 2D RDKit SVGs
│       └── vendor/              # Self-hosted 3Dmol.js & BSD-3-Clause license
├── pyproject.toml               # Python package & pytest configuration
├── requirements.txt             # Python dependencies
└── LICENSE                      # MIT License
```

---

## Attribution & Third-Party Resources

- **Protein Language Model:** Meta AI ESM-2 (`facebook/esm2_t6_8M_UR50D`, MIT License).
- **Benchmark & Repurposing Datasets:** Davis et al., *Nature Biotechnology* (2011), BindingDB $K_d$, and DrugBank DDI accessed via Therapeutics Data Commons (Harvard Dataverse, verified by pinned SHA-256 digests); Broad Institute Drug Repurposing Hub (`2020-03-24` Launched clinical collection).
- **Biological & Literature Databases:** UniProtKB (curated target FASTA sequences) and NCBI Entrez PubMed E-utilities (automated literature co-occurrence verification).
