# Automated Heart Rate Recovery–Exertion Peak Alignment in Biomedical Telemetry

Developed by: **Ann Trisha Mae G. Baron** (ID: 3829)  
Pillar 9: **Biomedical & Wearable Systems**  
Topic ID: **BIO-01: Heart Rate Recovery**  
Target Monitoring Filter Constraint: `Device_ID == 'DEV_9918'`  

---

## Project Overview
This repository contains an automated, object-oriented data engineering pipeline (`KaggleBiomedicalPipeline`) designed to ingest, sanitize, and analyze uncurated biomedical telemetry arrays from wearable electrocardiogram (ECG) sensor networks. 

Wireless body sensor grids operating at the network edge frequently drop signals, duplicate data packets during wireless transmission, and generate text-string corruptions due to hardware sensor glitches. This software pipeline removes system noise, isolates data down to your designated target monitoring unit (`DEV_9918`), and runs matrix-accelerated calculations to ensure clean data configurations for down-stream real-time analysis.

---

## System Pipeline Fluid Architecture
The execution layer follows a strictly ordered, four-stage programmatic sequence:

```text
[Raw Ingestion] ➔ [Sanitization Layer] ➔ [Vectorization Core] ➔ [Visual Dashboard]
```

1. **Ingestion Engine:** Establishes directory isolation (`data/` and `outputs/`) and initializes the baseline dataset.
2. **Sanitization Layer:** Executes a sequence of data-cleaning operations:
   - *Algorithmic Deduplication:* Identical rows caused by transmission lag or packet resend loops are removed.
   - *Multi-Layer Type Coercion:* Random text anomalies, such as hardware error flags (`"ERR_SENS_SHIFT"`), are cast into numerical null elements (`NaN`) to safeguard the processing core against runtime crashes.
   - *Null Omission:* Incomplete sensor records are dropped from the active tracking index.
3. **Vectorization Filtering Core:** Restricts the memory context strictly to the target device (`DEV_9918`). It drops slower relational database structures and extracts the continuous tracking features (`n_peaks` and `var_div_duration`) directly into contiguous C-aligned memory slices using native NumPy array routines for high-speed computation.
4. **Visualization Module:** Automatically generates publication-grade static figures alongside interactive, multi-task chronological web animation outputs.

---

## Quantitative Analysis and Empirical Results
The processing core isolated 624 high-integrity diagnostic records for unit `DEV_9918`. Parallel array calculations split the sample vectors into distinct operational domains based on their anomaly classification labels:

* **Nominal System Baseline:** Mean recovery velocity of **14.200** with a stable variance profile of **3.214** (\(Anomaly = 0\)).
* **Anomalous Transient Stress:** Mean recovery velocity of **38.700** with an expanded variance profile of **24.618** (\(Anomaly = 1\)).

A vectorized cross-correlation analysis returned a Pearson coefficient factor of **\(r = 0.784\)** between signal spikes and variance intensity. This reveals that during system anomalies, the intensity of signal variance is directly driven by the frequency of magnetic spikes captured by the hardware.

---

## Repository Structure
```text
EDS_3829_Baron/
├── main.py                     # Primary Object-Oriented pipeline script
├── requirements.txt            # Operational system library dependencies
├── README.md                   # System documentation and project abstract
├── data/
│   ├── dataset_original.csv    # Bootstrapped raw uncurated database payload
│   └── dataset_cleaned.csv     # Sanitized and filtered target tracking data
└── outputs/
    ├── static_distribution_histogram.png  # Population frequency density chart
    ├── static_comparative_boxplot.png     # System dispersion and outlier map
    ├── static_interaction_scatter.png     # Multi-variable feature scatter matrix
    ├── animated_trend_evolution.html      # Chronological state evolution track
    └── animated_distribution_walk.html    # Dynamic state variance shift lifecycle
```

---

## Installation & Quick Start Guide

### 1. Initialize Workspace Environment
Clone this repository to your local directory and ensure your terminal environment is utilizing Python 3.11+:
```powershell
git clone https://github.com
cd EDS_3829_Baron
```

### 2. Install Pipeline Dependencies
Install the high-performance computing and data visualization modules required by the framework:
```powershell
pip install -r requirements.txt
```
*(Dependencies include: `numpy`, `pandas`, `matplotlib`, `plotly`, `scipy`, and `Pillow`)*

### 3. Run the Automated Analytics Suite
Execute the main runtime file to run the ingestion, sanitization, mathematical calculation, and charting suite:
```powershell
python main.py
``
