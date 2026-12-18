# Beyond Throughput: Detecting Safety Gaps & Early Admission Risk in Emergency Care

An end-to-end **Process Mining**, **Declarative Conformance Checking (LTL)**, and **Early-Prefix Predictive Process Monitoring** project analyzing Emergency Department (ED) event logs (`dataset_for_exam.csv`). Developed for the **Business Information Systems** course at **Università degli Studi di Milano (UniMi)**.

## Key Findings

* **Data Audit & Cleaning (`3.1`):** Raw log contains **25,115 rows** across **1,820 stays**. Due to multiple diagnosis codes per stay, **60.1% of stays (1,093)** had duplicate `Discharge from the ED` events (3,652 total). Removing **1,832 duplicate rows** yielded **23,283 clean events**. Additionally, `reconciliation_nurse_id` contains only 3 values (`1, 2, 3`), indicating an anonymized per-stay index rather than global employee IDs.
* **Variant Analysis (`3.2`):** **1,114 unique variants** across 1,820 stays; the top 5 variants cover only **13.1%**, confirming a highly variable *spaghetti process*.
* **The Acuity 2 Paradox (`1.3`):** Overall median LoS is **5.02 hours** (IQR: 3.24–7.64h). However, **Acuity 2** patients stay longer (**6.10h**) than critical **Acuity 1** patients (**4.58h**), who are stabilized and transferred faster.
* **Comparative PM (`3.3`):** `ADMITTED` patients (n=610, median **5.60h**, **15.0 events**) undergo nearly double the process interactions of `HOME` patients (n=1,096, median **4.60h**, **8.0 events**).
* **Declarative LTL Safety Rule (`3.5`):** Checking whether a `Vital sign check` follows the last `Medicine dispensations` before discharge revealed violations in **299 / 1,218 medicated stays (24.5%)**, including **23.8% (66 / 277)** of high-risk Opioid/Benzodiazepine cases (`ELOPED`: 69.2%, `ADMITTED`: 28.2%, `HOME`: 21.3%, `TRANSFER`: 9.5%).
* **Early-Prefix Trace Encoding (`3.6`):** Predicting `ADMITTED` vs `HOME` at prefix length **k=4** (5-fold CV, Random Forest) achieves **AUC 0.787** for both **Aggregation** (F1 **0.651**) and **Index-based** (F1 0.640) encoding.
* **Pattern-Based Variant Analysis (`Scenario Q5`):** Using the Appendix medical thresholds (`fever >= 100°F`, `HR > 100`, `RR > 20`, `O2 < 90%`, `Acuity 1–3`), each stay is encoded as a 5-bit binary vector (`V10101`). This reduces 1,114 noisy activity-order variants into compact clinical cohorts, revealing which abnormal physiological profiles drive the longest LoS, highest admission rates, and LTL safety violations.

## Repository Structure

```text
ed-process-mining-safety/
├── 01_ed_safety_analysis.ipynb
├── Beyond Throughput - Presentation Slides.pdf
├── Beyond Throughput - ED Process Mining Report.pdf
└── README.md
```

## How to Run

1. Clone this repository.
2. Place `dataset_for_exam.csv` in the same directory as the notebook.
3. Open `notebooks/01_ed_safety_analysis.ipynb` in Jupyter Notebook or Google Colab and run all cells.

## Author

* **Selin Ozkan** - V13840 — Exchange Student in Computer Science, Università degli Studi di Milano 
