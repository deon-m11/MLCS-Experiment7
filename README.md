# Malicious URL Detection — ML-Based Approach

MLCS Lab Experiment 7 | K.J. Somaiya College of Engineering | 2025-26

## Overview
Implementation of a URL classification system that detects **malicious URLs** using feature engineering on URL structure and supervised machine learning models.

## Features Extracted
- URL length, host length, path length
- Dot count, hyphen count, slash count, digit count
- Digit-to-length ratio
- Flags: HTTPS, @ symbol, IP address presence, suspicious TLD (.tk, .ml, .gq, .xyz, .cc), port usage
- Shannon entropy of URL string

## Models Used
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)

## Dataset
Curated dataset of safe and malicious URLs. Malicious samples include phishing, IP-based, and suspicious TLD patterns.

## How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook
```
Open the notebook and run all cells.

## Sample Output
```
[SAFE]       https://www.google.com/search?q=hello
[MALICIOUS]  http://free-prize-winner.tk/claim@now//download
[SAFE]       https://www.github.com/user/repo
[MALICIOUS]  http://192.168.0.1:8080/shell.php
```

## Tech Stack
Python, Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn
