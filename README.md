This project explores a realistic and resource-efficient approach to detecting multiple types of SQL injection attacks from raw web payloads. It combines classical machine learning models, a neural baseline (MLP), and a compact Transformer-based model (CNN–TinyBERT) under a strictly leakage-free and reproducible pipeline.

The project evaluates:
- Classical ML models (SVM, Random Forest, XGBoost)
- A neural baseline (MLP)
- A proposed CNN–TinyBERT hybrid architecture

All models are trained and tested under the same data splits, ensuring fair and meaningful comparison.

# Key aspects of the repo:
- Character-level TF-IDF (robust to obfuscation)
- Controlled oversampling (to avoid inflated accuracy)
- A lightweight Transformer that fits within limited GPU memory


# What You’ll Find in This Repo
- A full preprocessing pipeline for extracting SQL payloads from raw web requests
- Collapsed semantic labeling for SQL injection attacks
- Classical ML experiments using:
- Linear SVM
- Random Forest
- XGBoost
- A TF-IDF-based MLP baseline
- A CNN–TinyBERT model that combines contextual embeddings with local pattern detection
- Extensive evaluation:
- Macro Precision / Recall / F1
- Precision–Recall (PR) curves
- PR–AUC analysis
- Dataset and model visualizations 
- GPU-accelerated training (compatible with free Colab GPUs)


# Attack Classes Covered
The dataset is organized into four categories:
- Benign — normal SQL or web payloads
- Logic-based — boolean logic attacks (OR 1=1, comments)
- Union-based — UNION SELECT attacks
- Time-based — delay-based attacks (SLEEP, pg_sleep)


# Key Takeaways
- Classical ML models provide strong baselines, especially XGBoost
- The MLP improves performance by learning non-linear feature interactions
- CNN–TinyBERT consistently achieves the best macro-F1 and PR–AUC
- Lightweight Transformers can outperform heavier approaches when paired with good preprocessing
- Careful data handling matters more than model size

# Conclusion:

This project shows that you don’t need massive models to build strong security systems. With thoughtful preprocessing, fair evaluation, and compact architectures, it’s possible to achieve high-quality SQL injection detection that is both practical and extensible.

If you’re interested in extending this work—adversarial attacks, streaming detection, or deployment-oriented optimizations—this repo is a solid starting point.
