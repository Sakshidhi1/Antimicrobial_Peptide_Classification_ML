# Antimicrobial_Peptide_Classification_ML
## 📌 Overview
This project focuses on classifying *Antimicrobial Peptides (AMPs)* and *Non-Antimicrobial Peptides (Non-AMPs)* using machine learning techniques.  
The model uses *Amino Acid Composition (AAC)* as feature representation and compares performance of *Random Forest* and *SVM classifiers*.



## 🎯 Objective
To build a simple, interpretable ML pipeline for biological sequence classification that can distinguish antimicrobial peptides from non-antimicrobial peptides.


## 📊 Dataset
- AMP sequences: 500  
- Non-AMP sequences: 500  
- Total samples: 1000  
- Labels:
  - AMP → 1  
  - Non-AMP → 0  

Sequences consist of standard amino acids:A, C, D, E, F, G, H, I, K, L, M, N, P, Q, R, S, T, V, W, Y



## ⚙️ Methodology

### 1. Data Preprocessing
- Merging AMP and Non-AMP datasets
- Handling missing values
- Converting sequences to uppercase
- Filtering invalid amino acid sequences



### 2. Feature Extraction (AAC)
Each protein sequence is converted into a 20-dimensional feature vector using:

- Amino Acid Composition (AAC)
- Frequency of each amino acid in the sequence



### 3. Model Training
Two machine learning models were used:

- Random Forest Classifier  
- Support Vector Machine (RBF kernel)



### 4. Train-Test Split
- 80% training data  
- 20% testing data  
- Stratified sampling for balanced classes  



## 📈 Results

| Model            | Accuracy | ROC-AUC |
|------------------|----------|---------|
| Random Forest    | ~0.91    | **0.95** |
| SVM (RBF Kernel) | ~0.87    | **0.91** |



## 🏆 Key Findings
- Random Forest performed better than SVM for this dataset
- AAC is a strong baseline feature for peptide classification
- The model effectively distinguishes AMP vs Non-AMP sequences



## 💡 Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  



## 🚀 Future Improvements
- Dipeptide composition features  
- Deep learning models (CNN / LSTM)  
- Feature explainability using SHAP  
- Larger biological datasets (DBAASP / APD3)



## 🧠 Conclusion
This project demonstrates a complete machine learning pipeline for bioinformatics sequence classification using real peptide data and interpretable features.



## 👤 Author
Sakshi Dhiman  
MSc Biotechnology | AI/ML in Bioinformatics, Chemoinformatics
