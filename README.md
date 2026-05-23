# Hi, I'm Ryuto 👋

**Economics @ Keio University** · Data Science Intern @ [Nowcast, Inc.](https://nowcast.co.jp/)

I build predictive models on structured & spectral data, with a focus on domain-aware feature engineering and robust cross-validation design.

[![Email](https://img.shields.io/badge/Email-ryuto.okaniwa%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:ryuto.okaniwa@gmail.com)

---

## 🔬 Featured Projects

### [NIR Wood Moisture Prediction](https://github.com/ryutookaniwa-ship-it/nir-wood-moisture) — Signate Competition

> Train/test species are completely disjoint → standard CV is invalid. Designed LOSO-CV and domain-specific preprocessing to generalize across unseen wood species.

- **Pipeline**: MSC → Savitzky-Golay 1st derivative → EPO (species-orthogonalization) → LightGBM
- **Key insight**: EPO removes species-dependent spectral variation; power transform (y^0.27) compresses skewed moisture distribution
- **Result**: RMSE 15.395 — improved from 22.77 (raw) through 100+ systematic experiments

### [Numerai Tournament Models](https://github.com/ryutookaniwa-ship-it/numerai-models) — Live Competition

> Financial prediction tournament where eras (time periods) create severe distribution shift. Naive CV leaks future information.

- **Pipeline**: Era-aware GroupKFold → feature neutralization → automated weekly submission
- **Key insight**: Era-wise validation prevents temporal leakage that inflates offline scores

### [Time Series Forecasting](https://github.com/ryutookaniwa-ship-it/ts-forecasting) — Kaggle

> Multi-step stock price forecasting with data leakage traps in the competition dataset.

- **Pipeline**: Leakage diagnosis → horizon-specific feature engineering → per-horizon models
- **Key insight**: Correctly identifying and removing leakage features before modeling

### [Quant Analysis](https://github.com/ryutookaniwa-ship-it/quant-analysis) — Personal Project

> Automated data collection and quantitative analysis pipeline for market & commodity prices.

- **Pipeline**: Multi-source ingestion → statistical analysis → automated PDF reporting
- **Key insight**: End-to-end automation from raw data to stakeholder-ready reports

---

## 🛠 Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,sklearn,tensorflow,linux,git,github,vscode&theme=light" alt="Tech Stack" />
</p>

| Category | Tools |
|----------|-------|
| **ML / Stats** | LightGBM · scikit-learn · XGBoost · PLS / PCR · Chemometrics (SNV, MSC, EPO) |
| **Data** | pandas · NumPy · SciPy · SQL · Jupyter |
| **Infra / Dev** | Git · GitHub Actions · CLI automation · Agent systems |

---

## 📌 My Approach

```
Hypothesis → Validation Design → Controlled Experiments → Domain Interpretation
```

- **Validation first** — LOSO-CV, GroupKFold, era-aware splits designed before any modeling
- **Domain knowledge driven** — spectral preprocessing, financial regime awareness, not just AutoML
- **Systematic experimentation** — 100+ controlled experiments per competition, curated to key breakthroughs
- **Reproducibility** — every experiment is a self-contained script with fixed seeds and logged metrics

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ryutookaniwa-ship-it&show_icons=true&theme=default&hide_border=true&count_private=true" alt="GitHub Stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ryutookaniwa-ship-it&layout=compact&theme=default&hide_border=true" alt="Top Languages" height="165" />
</p>
