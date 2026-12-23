# Robust Conformal Prediction for Building Energy Loads under Metadata Tampering

A reproducible CPU study on lightweight robust conformal prediction for building heating and cooling loads under bounded metadata tampering (glazing fraction), comparing coverage, interval width, and computational cost on the **UCI Energy Efficiency** dataset.

## Overview

Machine learning models deployed in building energy management systems often rely on architectural metadata (such as the glazing fraction). When this metadata is corrupted, misreported, or adversarially tampered with within a bounded range, standard uncertainty quantification methods like **Split Conformal Prediction (CP)** can lose their coverage guarantees.

This repository compares three lightweight CPU-friendly conformal prediction approaches:
1. **Standard Conformal Prediction (Standard CP):** Baseline intervals calibrated on clean data.
2. **Robust-Calibrated Conformal Prediction:** Adjusts calibration quantiles to account for worst-case bounded perturbations.
3. **Exact Range-Expanded Conformal Prediction:** Expands prediction intervals directly over the admissible tampering range of the glazing fraction.

## Repository Structure

```text
├── figures/              # Generated plots and visual results
├── notebook.ipynb        # Main reproducible experiment notebook (update name if needed)
├── requirements.txt      # Python dependencies
├── .gitignore            # Git ignore rules
└── README.md             # Project documentation
```

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Alouach-07/robust-conformal-building-energy.git](https://github.com/Alouach-07/robust-conformal-building-energy.git)
   cd robust-conformal-building-energy
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the notebook:**
   ```bash
   jupyter notebook
   ```

## Results & Figures

*(Replace the filenames below with the exact names inside your `figures/` folder.)*

### 1. Empirical Coverage vs. Tampering Level
![Coverage vs Tampering](figures/coverage_vs_tampering.png)
*Explanation:* Compares the empirical coverage of standard, robust-calibrated, and exact range-expanded conformal intervals as the bounded metadata tampering on glazing fraction increases. It highlights where standard CP drops below the target coverage level ($1 - \alpha$) while robust methods maintain validity.

### 2. Prediction Interval Width (Efficiency)
![Interval Width](figures/interval_width.png)
*Explanation:* Evaluates the conservatism (average interval width) of each method for heating and cooling load predictions, illustrating the trade-off between guaranteed robustness and interval sharpness.

### 3. Computational Cost (CPU Runtime)
![Computational Cost](figures/runtime_comparison.png)
*Explanation:* Benchmarks the CPU execution time of the three conformal strategies, demonstrating that the proposed robustification remains lightweight and practical without requiring GPU acceleration.

## Reproducibility & Integrity

To ensure exact reproducibility of the experiments and results, the following cryptographic checksum is provided:

* **SHA-256:** `3eb371b34400e84f7ec4fcf9938b4e191f74c226fc11e49a8f18f868cecdcf73`

## Dataset

This study uses the **Energy Efficiency Dataset** from the UCI Machine Learning Repository (Tsanas & Xifara, 2012), which models building heating load (HL) and cooling load (CL) from architectural parameters.

## Author

**Abdennour Alouach**  
Ph.D. Student in Mathematics & Computer Science  
Cadi Ayyad University, Morocco  
GitHub: [@Alouach-07](https://github.com/Alouach-07)

## License

This project is open source and available for academic and research use.
