# grandmotherresarch

# Grandparent Caregiving & Early Childhood Vulnerability in Rural West Java

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Methodology](https://img.shields.io/badge/Methodology-Mixed--Methods%20Computational%20Epidemiology-2a9d8f)
![Frameworks](https://img.shields.io/badge/Frameworks-WHO%20NCF%20%C3%97%20COM--B%20%C3%97%20Bronfenbrenner-457b9d)
![License](https://img.shields.io/badge/License-MIT-green)

> **When grandmothers raise rural Indonesia's toddlers:** A Python-based computational epidemiology pipeline combining **Hierarchical Clustering**, **Crisp-Set Qualitative Comparative Analysis (csQCA)**, and **NLP Co-occurrence Networks** to map child morbidity and caregiver vulnerability across 11 skipped-generation households and 1,256 verbatim caregiver utterances in Garut, West Java.

---

## Overview

In rural Indonesia, labor migration, divorce, and maternal mortality increasingly shift primary toddler care onto grandmothers (*custodial grandparenting*). Because traditional parametric statistics lack statistical power in deep qualitative Small-$N$ studies ($N = 11$), this repository implements a **Mixed-Methods Computational Epidemiology** pipeline designed for peer-reviewed public health publication.

The analysis operationalizes three theoretical frameworks:
* **WHO/UNICEF Nurturing Care Framework (NCF):** Good Health, Adequate Nutrition, Responsive Caregiving, Early Learning, and Security & Safety.
* **COM-B Behavioral Model:** Capability, Opportunity, and Motivation determinants of caregiving practices.
* **Bronfenbrenner's Ecological Systems Theory:** Mapping micro-, meso-, and exosystemic barriers (e.g., *Posyandu* access, *BPJS* administrative fragmentation, and rural snack economies).

---

## Dataset Summary

| File | Scope | Structure | Description |
| :--- | :--- | :--- | :--- |
| `data/ncfvar_anonymized.csv` | $N = 11$ cases (`P1`–`P11`) | 11 rows × 32 variables | Structured household demographics, NCF pillars, COM-B determinants, BPJS status, and clinical morbidity outcomes. |
| `data/ncf_anonymized.csv` | 2,520 transcript turns | 2,520 rows × 13 columns | Verbatim Indonesian–Sundanese interview corpus (**1,256** grandmother utterances, 1,263 interviewer turns, 1 family member turn). |

> **Data Ethics & Privacy:** To comply with human-subjects research ethics, personally identifiable information (`nama_informan`, `nama_cucu`, `wilayah_desa`) is stripped from public releases. Only de-identified participant codes (`P1`–`P11`) are retained.

---

## Key Empirical Findings

### 1. Composite Vulnerability Index (CVI) & Caregiver Typology
Binarizing five core NCF × COM-B risk indicators yields a **Mean CVI of 3.64** ($\text{SD} = 1.29$, $\text{Median} = 4.0$, range $1–5$):

| Risk Indicator | Cases ($n/11$) | Prevalence (%) |
| :--- | :---: | :---: |
| **Non-Exclusive Breastfeeding** (Formula / UHT / Sweetened Condensed Milk) | 10 | 90.9% |
| **Geriatric Risk** (Hypertension, knee OA, vertigo, chronic fatigue) | 9 | 81.8% |
| **Nutrition / Picky-Eating Risk** (GTM, vegetable refusal) | 8 | 72.7% |
| **Passive Maternal & Child Health Book (Buku KIA)** | 8 | 72.7% |
| **Outcome: Severe / Chronic Child Morbidity** (Hospitalization, asthma, TB eval, febrile seizure, stunting risk) | 7 | 63.6% |
| **BPJS / Civil Registry (KK) Administrative Barriers** | 5* | 45.5%* |

*\*Data Audit Note: In `ncfvar.csv`, `P11` is coded as active PBI, whereas verbatim field transcripts document blocked maternal contact preventing child BPJS verification. Harmonizing `P11` raises BPJS barrier prevalence to **54.5% (6/11)**.*

**Hierarchical Clustering (`Jaccard` distance, average linkage)** splits caregivers into two distinct typologies (`fig1_caregiver_typology_clustermap.png`):
* **Cluster 1 — High-Burden Geriatric Caregivers (`P1–P6, P8, P11`):** Overlapping geriatric morbidity, picky-eating challenges, and passive Buku KIA use, including an **Extreme Vulnerability Triad (`P1, P6, P8`)** scoring **5/5** on the CVI.
* **Cluster 2 — Productive/Proactive Caregivers (`P7, P9, P10`):** Younger grandmothers (40–49 years) or Posyandu cadres with proactive Buku KIA engagement. Notably, **100% still experienced severe acute infant morbidity** (typhoid, measles-bronchopneumonia, acute gastroenteritis), demonstrating that caregiver youth alone cannot buffer against non-exclusive breastfeeding and referral delays.

### 2. Crisp-Set Qualitative Comparative Analysis (csQCA)
Evaluating causal pathways to **Severe Child Morbidity** ($n = 7$):
* **Near-Necessary Condition:** `Non_ASI_Eksklusif` achieved a **Necessity Consistency of 0.857** (6/7 severe morbidity cases).
* **Highest Policy Relevance:** `BPJS_Barrier` recorded the highest **Relevance Coverage (0.800)**—4 out of 5 households with administrative BPJS/KK barriers experienced severe morbidity or hospitalization (`P1, P6, P9, P10`).

### 3. NLP Co-occurrence Network (`N = 1,256` Grandmother Utterances)
Constructing a concept co-occurrence graph across thematic interview segments (edge threshold $\ge 8$ segments, `fig2_nlp_cooccurrence_network.png`) reveals:
* **Posyandu as the Structural Bridge:** `Faskes: Posyandu` holds the highest **Degree Centrality (0.909)** and **Betweenness Centrality (0.267)**, naturally linking structural barriers (`BPJS/KK`) to clinical illness and rural nutrition.
* **Rural Nutrition Paradox:** `Ekonomi: Jajan Warung` (ultra-processed kiosk snacks) co-occurs heavily with both `Klinis: Sakit/Infeksi` (10 segments) and `Faskes: Posyandu` (10 segments).

### 4. NCF Thematic Density & TF-IDF Lexical Profiling
* **Verbalized Burden vs. Intuitive Care:** `Good Health` and `Adequate Nutrition` dominate caregiver discourse (peaking at 27.2% and 17.3% of utterances in `P7`), whereas `Responsive Caregiving` shows the lowest verbal density (2.0%–11.1%)—reflecting *Automatic Motivation* (COM-B) where emotional attachment operates intuitively rather than as a perceived burden (`fig3_ncf_thematic_density_heatmap.png`).

---

## Repository Structure

```text
├── data/
│   ├── ncfvar_anonymized.csv            # Structured N=11 NCF x COM-B dataset
│   └── ncf_anonymized.csv               # De-identified 2,520-row verbatim corpus
├── scripts/
│   ├── 01_cvi_clustering_csqca.py       # Feature binarization, CVI, Clustermap, csQCA
│   └── 02_nlp_network_tfidf.py          # Co-occurrence graph, NCF heatmap, TF-IDF
├── figures/
│   ├── fig1_caregiver_typology_clustermap.png
│   ├── fig2_nlp_cooccurrence_network.png
│   └── fig3_ncf_thematic_density_heatmap.png
├── requirements.txt
└── README.md
