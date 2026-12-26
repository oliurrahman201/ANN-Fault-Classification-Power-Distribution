#  ANN-Based Fault Classification in Power Distribution Systems

A MATLAB/Simulink and Machine Learning project that models a power distribution system, simulates single-phase faults (Phase A, B, and C) under varying fault resistances, and uses an **Artificial Neural Network (ANN)** to classify the fault types.

---

##  Project Overview

Fault detection and classification are critical for maintaining the reliability and safety of electrical power distribution systems. In this project, a distribution system network is modeled in **MATLAB/Simulink** to generate fault data across different phases (Phase A, Phase B, and Phase C) and multiple fault resistance values. The collected simulation data is analyzed and fed into an **ANN classifier** built in **MATLAB** to automatically identify the faulted phase.

---

##  Tools & Technologies
* **Simulation:** MATLAB/Simulink (Simscape Electrical)
* **Data Analysis & ML:** MATLAB (Deep Learning / Neural Network Toolbox)
* **Algorithm:** Artificial Neural Network (ANN)

---

##  Methodology / Workflow

1. **System Modeling:** Built a three-phase power distribution system model in MATLAB/Simulink.
2. **Fault Simulation:** Simulated **Phase A**, **Phase B**, and **Phase C** faults across different fault resistance values to represent diverse operating conditions.
3. **Data Extraction & Analysis:** Extracted fault current/voltage measurements from the simulation and preprocessed the dataset for classification.
4. **ANN Classification:** Designed and trained an Artificial Neural Network (ANN) in MATLAB to classify the faulted phase.
5. **Evaluation:** Assessed model performance using training and testing accuracy metrics.

---

##  Results & Observations

| Metric | Accuracy |
| :--- | :---: |
| **Training Accuracy** | 100% |
| **Testing Accuracy** | 83.33% |

### Key Observation (Overfitting)
* The model achieved **100% training accuracy** and **83.33% testing accuracy**, indicating **overfitting**.
* This gap is primarily due to the **limited size of the dataset**, which allowed the network to memorize training samples rather than generalize fully to unseen fault conditions.

---

##  Future Improvements
* Expand the dataset by simulating more fault resistance values, fault locations, and additional fault types (e.g., LL, LLG, LLL, LLLG).
* Apply regularization techniques (e.g., L2 regularization, dropout) or k-fold cross-validation to reduce overfitting.
* Compare ANN performance against other classifiers such as Decision Tree, Random Forest, or SVM.
