# Amazon ML Challenge 2025 — Multimodal Learning Solution

## Team: **butterchicken**

**Members:** Vaibhav Tiwari, Abhinav Rajesh Jha, Devguru Tiwari

---

## About the Challenge

The **Amazon ML Challenge 2025** focused on building robust, scalable machine learning systems capable of handling **real-world multimodal data**. The problem required participants to effectively combine **textual and visual information**, optimize model performance under constraints, and generalize well to unseen data.

Our team approached this challenge as a **learning-first, engineering-driven effort**, focusing on correctness, robustness, and experimentation rather than shortcuts.

---

## Our Result

* **Rank:** 812
* **Score:** 49.2194 

While this was not a top leaderboard finish, it represents our **best collective effort**, built entirely from scratch with disciplined experimentation and clean engineering practices.

We are proud of the system we built and the learning outcomes from the challenge.

---

## Our Approach

We designed an **end-to-end multimodal ML pipeline**, structured to mirror production-grade workflows.

### 1. Data Validation & Safety

* Validated text–image alignment
* Handled missing or corrupt image samples using placeholders
* Ensured consistent input formats to avoid silent failures

### 2. Text Representation

* Generated dense embeddings using **Sentence-Transformers** models
* Experimented with multiple encoders to capture semantic richness

### 3. Image Representation (Vision–Language Modeling)

* Used **CLIP (ViT-L/14)** as the primary vision encoder
* Extracted high-level visual features aligned with language semantics
* Supplemented with CNN-based features for robustness

### 4. Multimodal Fusion

* Concatenated text and image embeddings
* Built unified feature vectors for downstream learning

### 5. Hyperparameter Optimization

* Used **Optuna** to systematically tune model parameters
* Focused on stability and generalization rather than overfitting

### 6. Ensemble Learning

* Trained multiple optimized models
* Combined predictions to reduce variance and improve consistency

---

## Tech Stack

* **Python 3**
* **PyTorch**
* **Sentence-Transformers**
* **OpenCLIP**
* **Scikit-learn**
* **Optuna**
* **NumPy / Pandas**
* **PIL / OpenCV**

---

## Project Structure

```
AMLC.ipynb        # Complete multimodal ML pipeline
README.md         # Project documentation
```

---

## Key Learnings
* How Clip works.
* Multimodal systems fail silently without strict data validation
* Ensemble methods consistently outperform single models
* Hyperparameter optimization matters more than model complexity
* Clean pipelines scale better than ad-hoc experimentation

---

## Team Reflection

This project represents **our sincere attempt** at solving a challenging real-world ML problem as a team. We collaborated closely, tested ideas rigorously, and learned deeply from both our successes and limitations.

Reaching the final leaderboard was a milestone for us, and the experience significantly strengthened our understanding of:

* Multimodal learning
* Vision–language models
* Model optimization workflows
* Team-based ML development

---

## Acknowledgment

Thanks to **Amazon ML Challenge 2025** for providing a platform that encouraged practical, large-scale machine learning experimentation.

---

> *We may not have topped the leaderboard, but we built something we’re genuinely proud of — and that’s a win for us.*
