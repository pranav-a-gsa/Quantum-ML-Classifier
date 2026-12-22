# Quantum Machine Learning Classifier

**Quantum Kernel SVM and Variational Quantum Classifier (VQC) vs classical SVMs**

Project for the Quantum Computing Virtual Internship (Project 20 of the Quantum Computing Projects Handbook, Intermediate level), built in Python with Qiskit.

[Open the notebook in Google Colab](https://colab.research.google.com/drive/12ghxUe0TPEUAcYcD4WukSDjmckYIT12m?usp=sharing)

## Problem

Many datasets cannot be separated by a straight line. Classical SVMs solve this with a kernel, a score for how similar two rows are. A quantum circuit can produce a different similarity score by encoding data into quantum states and measuring their overlap. This project checks, fairly, how well quantum classifiers do against classical ones.

## What it does

- **Quantum kernel SVM:** a ZZ feature map (H, phase and CNOT gates) encodes each row; a compute-uncompute circuit measures similarity between rows.
- **VQC:** the same encoding followed by a trainable RealAmplitudes circuit, optimized with COBYLA.
- **Fair comparison:** settings tuned by cross-validation on training data only, and results averaged over 20 random train/test splits.
- **Extension:** projected quantum kernel on the wine data.
- **Noise test:** 6,825 circuits on a noisy simulator (1.5% CNOT error, 3% readout error, 2,048 shots).

## Results

Average test accuracy over 20 random splits:

| Dataset | Linear SVM | RBF SVM | Quantum SVM (default) | Quantum SVM (tuned) | VQC |
|---|---|---|---|---|---|
| Moons | 86.5% | 98.5% | 76.8% | 96.3% | 71.2% |
| Circles | 45.5% | 99.2% | 79.3% | 97.2% | 91.0% |
| Wine (real data) | 94.1% | 95.5% | 75.2% | 95.2% | 86.1% |

- Tuning the bandwidth raised the quantum SVM by 18 to 20 points.
- After tuning it came close to the classical RBF SVM, and level with it on the wine data.
- No quantum advantage on these small datasets, which is expected.
- Noise lowered a row's similarity with itself from 1.00 to 0.88, and cost one test row out of 30 on the split tested.

![Model comparison](figures/fig_comparison.png)
![Decision boundaries](figures/fig_boundaries.png)

## Files

| File | Contents |
|---|---|
| `Quantum_ML_Classifier_Project.ipynb` | Full code, explanations and outputs |
| `Quantum_ML_Classifier_Project.pdf` | Project presentation |
| `figures/` | All charts and circuit diagrams |
| `results/` | Result tables as CSV |
| `requirements.txt` | Python packages |

## How to run

**Colab:** open the link above, then Runtime > Run all (about 5-10 minutes, no GPU or IBM account needed).

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook Quantum_ML_Classifier_Project.ipynb
```

## Tools

Python, Qiskit 2.6.3, Qiskit Aer 0.18.4, Qiskit Machine Learning 0.9.1, scikit-learn, NumPy, SciPy, pandas, Matplotlib, Google Colab.

## Acknowledgements

- Developed with AI assistance from Claude (Anthropic) for code, explanations and slides.
- Project idea: Quantum Computing Projects Handbook, Project 20.
- Data: Wine recognition data (UCI Machine Learning Repository, through scikit-learn).
- V. Havlíček et al., "Supervised learning with quantum-enhanced feature spaces", *Nature* 567 (2019).
- H.-Y. Huang et al., "Power of data in quantum machine learning", *Nature Communications* 12 (2021).
