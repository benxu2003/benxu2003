# Hi, I'm Ben Xu 👋

**M.S. Information Systems Management – Business Intelligence & Data Analytics @ Carnegie Mellon University** (Sept 2026 – Dec 2027)
**B.S. Data Science & Economics @ University of Wisconsin–Madison** (GPA 3.67)

I'm a data scientist who likes building things end to end — from raw logs and messy data to a working model with numbers that hold up. Currently looking for **Summer 2027 Data Science / Machine Learning internships**.

- 🔭 Right now: M.S. at CMU, and shipping ML projects on the side
- 🌱 Interests: LLM agents, anomaly detection, time-series forecasting, distributed data pipelines
- 📫 Reach me: [yimingx4@andrew.cmu.edu](mailto:yimingx4@andrew.cmu.edu) · [LinkedIn](https://www.linkedin.com/in/yiming-xu-135317273)

---

## Featured Projects

### Zero-Shot Log Anomaly Detection
Built during my Database Internship at Shanghai Information2Software. An LLM groups raw system logs into semantic states, and per-trace transition graphs are scored on entropy, complexity, density, and dominance — no labeled anomalies needed.

- First-order Markov model: **82.3% accuracy** vs **61.1%** for a bag-of-templates + XGBoost baseline (**+21 pp**)
- Evaluated on ~**404,000 events over 14 days**, with line-level localization of anomalies

### Scalable Analysis Pipeline for Programming Competition Data
End-to-end distributed pipeline using HDFS, Spark, and Hive on Docker to process 13,000+ problems and **13M+ submissions** from DeepMind CodeContests. Optimized Spark execution plans via caching and Hive bucketing, and built a PySpark MLlib decision-tree model to predict problem difficulty from submission metadata.

### [Multi-Armed Bandit Notification Optimizer](https://github.com/benxu2003/MAB-NOTIFICATION-OPTIMIZER)
Reinforcement learning system that optimizes mobile push notification delivery times using Thompson Sampling and other bandit algorithms, dynamically allocating traffic based on click-through and engagement signals.

---

## Experience

**Database Intern — Shanghai Information2Software Inc.** (May – Jul 2026)
Architected a 5-stage autonomous LLM agent pipeline (DeepSeek V4 Pro) automating raw log parsing, finite-state-machine discovery, synthetic data synthesis, and consistency validation.

**Algorithm Intern — Hangzhou Hikvision Digital Technology Co., Ltd.** (May – Aug 2025)
Built data pipelines for wind-farm SCADA and NWP datasets, trained time-series forecasting baselines evaluated on RMSE/MAE, and deployed an automated regression-testing module for model iteration.

**Algorithm Intern — Lianlian DigiTech Co., Ltd.** (May – Aug 2024)
Engineered a document forgery detection pipeline with MVSSNet on the Tianchi ICDAR 2023 dataset, fine-tuning hyperparameters while preserving low-latency inference.

---

## Skills

- **Languages:** Python, SQL, R
- **ML/AI:** PyTorch, TensorFlow, Scikit-Learn
- **Data & Tools:** Spark, Hive, Docker, Git, Linux, Timeseries Forecasting
