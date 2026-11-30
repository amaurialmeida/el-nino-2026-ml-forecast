# 🌊 El Niño 2026 — ML Impact Forecast

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://el-nino-2026-ml-forecast.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Applied data science — climate forecasting**
Fernandópolis, SP, Brazil · forecast dated **May 2026** · README updated Nov 2026
**Author:** Amauri Almeida de Souza Junior

---

## ❓ Project Question

> "Could the 2026 El Niño become one of the strongest events of the modern instrumental record, and which regions would face the most severe impacts on precipitation, temperature and extreme weather through 2026–2027?"

**Answer as of May 2026:** the app compiles a 6-model view (IRI/CPC, ECMWF, NOAA CFSv2, UK Met Office, BoM and the project's own model) pointing to a Strong El Niño (Niño 3.4 anomaly of +1.5 to +2.5 °C) peaking around October–November 2026, with Northeast Brazil, Indonesia and Australia flagged for drought risk and Peru/Ecuador for flooding.

**This is deliberately a dated forecast.** The app keeps the May 2026 outlook as it was made, before the event. A **Trends → Forecast vs. reality** view now compares it with NOAA CPC observations (Oct 8 and Nov 12, 2026): forecast +2.5 / +2.6 °C vs. observed +2.1 / +2.5 °C for October / November. It is a partial check with two points, not a validation of the model.

---

## 📊 Data Summary

| Indicator | Value |
|---|---|
| Regions monitored | 9 (Niño 1+2, 3, 3.4, 4, PDO-North, Warm Pool, 2 TAO buoys, Kelvin wave) |
| ONI series shown | 1950–2026 |
| Forecast models compared | 6 |
| Niño 3.4 anomaly, May 2026 (cited from IRI) | +0.9 °C |
| El Niño probability shown (IRI/CPC, May–Jul 2026) | 98% |
| Regional impact zones mapped | 10 |
| Model skill shown in app (RMSE) | 0.28 °C vs 0.45 °C climatology (reported, see limitations) |

---

## 🔵 Key Findings (as of May 2026)

- **Ensemble pointed to Strong-to-Super El Niño** for late 2026, with a meaningful chance of passing +2.0 °C, a tier reached in 1982/83, 1997/98 and 2015/16.
- **Subsurface Kelvin-wave anomaly** (up to +6 °C at 50–150 m) was shown as the precursor signal.
- **Northeast Brazil** flagged for drought risk based on historical El Niño correlations.
- **Atlantic hurricanes:** El Niño years tend to suppress activity, as in NOAA's seasonal outlook cited in the app.

---

## 🔬 Methodology

1. **Inputs:** Niño-region SST, SOI, ocean heat content and Indian Ocean Dipole series.
2. **Pipeline described:** lagged features, rolling means, a short-horizon tree model and a long-horizon LSTM, with a 70/15/15 time split.
3. **2026 outlook:** weighted comparison across the six models' published/assumed values.
4. **Regional impacts:** historical El Niño–precipitation/temperature correlations for 10 regions.
5. **Optional live SST:** NOAA ERDDAP fetch, refreshed hourly, with fallback to estimated values (labelled "Est. ERA5").

---

## 🖥️ Dashboard Overview

Seven tabs: **Map & Analysis** · **Methodology & Pipeline** · **What We Found** · **Trends** (ONI 1950–2026, monthly Niño 3.4, Super El Niño comparison, forecast vs. reality) · **Parameters** (Niño 3, 1+2, SOI, OHC) · **Raw Data** (per-model table, CSV export) · **Sources & Credits**.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Language selector at the top; the choice is kept in the URL (`?lang=xx`). Arabic is rendered right-to-left. All texts live in `translations.py`.

---

## ⚠️ Known Limitations / Transparency

> ⚠️ **This is a portfolio-scale exercise, not an official forecast.** For current ENSO status always use [NOAA CPC](https://www.cpc.ncep.noaa.gov/) or [IRI](https://iri.columbia.edu/).

- **The XGBoost + LSTM model is not trained in this repository.** `app.py` contains no model-fitting code and `requirements.txt` does not include XGBoost or a deep-learning library. The architecture, the RMSE (0.28 vs 0.45 °C), the Brier skill score and the 2023–25 validation figures are descriptive values written into the app, not outputs you can reproduce from this code.
- **Much of the data is illustrative.** The Niño 3.4 value for May 2026 (+0.9 °C) and the headline probability come from IRI/CPC; the monthly series for 2024–2026, regional anomalies and parameter charts (SOI, OHC) are partly set by hand or generated with a fixed random seed (e.g. noise added to SOI/OHC), and parts of the historical ONI series are synthetic.
- **The "98%" probability** is the IRI/CPC figure quoted in May 2026, not a result of this project's model.
- **Live SST** is optional; when the NOAA feed fails, values are estimates and the source label reads "Est. ERA5", although the fallback is not ERA5 data.
- **Verification is partial:** the forecast-vs-reality view has only two observed points (NOAA CPC Oct and Nov 2026), and the October value is the figure quoted in the bulletin, whose averaging period may differ from the app's monthly series.
- Impact probabilities (e.g. ~85% drought in Northeast Brazil) are historical-correlation summaries, not model outputs.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy · Requests (NOAA ERDDAP, optional live SST) · scikit-learn (listed in requirements)

---

## 📁 Repository Structure

```
el-nino-2026-ml-forecast/
├── app.py              # Dashboard (7 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
└── README.md · README.pt-BR.md · README.es.md
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/el-nino-2026-ml-forecast.git
cd el-nino-2026-ml-forecast
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [el-nino-2026-ml-forecast.streamlit.app](https://el-nino-2026-ml-forecast.streamlit.app/)

---

## 📚 References

- NOAA CPC / IRI ENSO outlooks (May 2026) · ECMWF · NOAA CFSv2 · UK Met Office · Bureau of Meteorology · NOAA ERDDAP (OISSTv2) · TOGA-TAO array · literature on ENSO teleconnections.

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2026 · Amauri Almeida de Souza Junior · Portfolio Project
