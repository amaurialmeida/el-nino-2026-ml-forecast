# 🌊 El Niño 2026 — Pronóstico de Impactos con ML

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://el-nino-2026-ml-forecast.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Ciencia de datos aplicada — pronóstico climático**
Fernandópolis, SP, Brasil · pronóstico fechado en **mayo de 2026** · README actualizado en nov. 2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pregunta del proyecto

> "¿Podría el El Niño de 2026 convertirse en uno de los más fuertes del registro instrumental moderno, y qué regiones enfrentarían los impactos más severos en precipitación, temperatura y eventos extremos durante 2026–2027?"

**Respuesta en mayo de 2026:** la app reúne una visión de 6 modelos (IRI/CPC, ECMWF, NOAA CFSv2, UK Met Office, BoM y el modelo propio del proyecto) que apuntaba a un El Niño Fuerte (anomalía del Niño 3.4 de +1,5 a +2,5 °C) con pico en octubre–noviembre de 2026, con el Nordeste de Brasil, Indonesia y Australia señalados por sequía y Perú/Ecuador por inundaciones.

**Este es, a propósito, un pronóstico fechado.** La app mantiene la perspectiva de mayo de 2026 tal como se hizo, antes del evento. Una vista **Tendencias → Pronóstico vs. realidad** ahora lo compara con las observaciones de NOAA CPC (8/oct y 12/nov de 2026): previsto +2,5 / +2,6 °C vs. observado +2,1 / +2,5 °C en octubre / noviembre. Es una verificación parcial con dos puntos, no una validación del modelo.

---

## 📊 Resumen de datos

| Indicador | Valor |
|---|---|
| Regiones monitoreadas | 9 (Niño 1+2, 3, 3.4, 4, PDO-Norte, Warm Pool, 2 boyas TAO, onda de Kelvin) |
| Serie ONI mostrada | 1950–2026 |
| Modelos de pronóstico comparados | 6 |
| Anomalía Niño 3.4, mayo/2026 (citada del IRI) | +0,9 °C |
| Probabilidad de El Niño mostrada (IRI/CPC, may–jul 2026) | 98% |
| Zonas de impacto regional mapeadas | 10 |
| Desempeño del modelo en la app (RMSE) | 0,28 °C vs 0,45 °C de la climatología (informado, ver limitaciones) |

---

## 🔵 Hallazgos principales (a mayo de 2026)

- **El conjunto de modelos apuntaba a un El Niño Fuerte a Súper** para fines de 2026, con una probabilidad relevante de superar +2,0 °C, nivel alcanzado en 1982/83, 1997/98 y 2015/16.
- **Anomalía subsuperficial de la onda de Kelvin** (hasta +6 °C a 50–150 m) se presentó como señal precursora.
- **Nordeste de Brasil** señalado por sequía según correlaciones históricas de El Niño.
- **Huracanes en el Atlántico:** los años de El Niño tienden a suprimir la actividad, como en la perspectiva estacional de la NOAA citada en la app.

---

## 🔬 Metodología

1. **Entradas:** TSM de las regiones Niño, SOI, contenido de calor del océano y series del Dipolo del Océano Índico.
2. **Pipeline descrito:** variables rezagadas, medias móviles, un modelo de árboles de corto plazo y una LSTM de largo plazo, con división temporal 70/15/15.
3. **Perspectiva 2026:** comparación ponderada entre los valores publicados/asumidos de los seis modelos.
4. **Impactos regionales:** correlaciones históricas El Niño–precipitación/temperatura para 10 regiones.
5. **TSM en vivo (opcional):** consulta a NOAA ERDDAP, actualizada cada hora, con contingencia a valores estimados (etiqueta "Est. ERA5").

---

## 🖥️ Resumen del tablero

Siete pestañas: **Mapa y Análisis** · **Metodología y Pipeline** · **Qué encontramos** · **Tendencias** (ONI 1950–2026, Niño 3.4 mensual, comparación de Súper El Niño, pronóstico vs. realidad) · **Parámetros** (Niño 3, 1+2, SOI, OHC) · **Datos brutos** (tabla por modelo, exportación CSV) · **Fuentes y créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Selector de idioma arriba; la elección se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda. Todos los textos están en `translations.py`.

---

## ⚠️ Limitaciones conocidas / Transparencia

> ⚠️ **Este es un ejercicio a escala de portafolio, no un pronóstico oficial.** Para el estado actual del ENSO use siempre [NOAA CPC](https://www.cpc.ncep.noaa.gov/) o [IRI](https://iri.columbia.edu/).

- **El modelo XGBoost + LSTM no se entrena en este repositorio.** `app.py` no contiene código de ajuste de modelos y `requirements.txt` no incluye XGBoost ni una librería de deep learning. La arquitectura, el RMSE (0,28 vs 0,45 °C), el Brier skill score y las cifras de validación 2023–25 son valores descriptivos escritos en la app, no salidas reproducibles con este código.
- **Parte de los datos es ilustrativa.** El valor del Niño 3.4 de mayo/2026 (+0,9 °C) y la probabilidad destacada provienen de IRI/CPC; las series mensuales 2024–2026, anomalías regionales y gráficos de parámetros (SOI, OHC) están en parte fijados a mano o generados con semilla aleatoria fija (p. ej., ruido sumado a SOI/OHC), y partes de la serie ONI histórica son sintéticas.
- **La probabilidad de "98%"** es la cifra de IRI/CPC citada en mayo de 2026, no un resultado del modelo de este proyecto.
- **La TSM en vivo** es opcional; cuando el feed de NOAA falla, los valores son estimaciones y la etiqueta de la fuente dice "Est. ERA5", aunque la contingencia no son datos de ERA5.
- **La verificación es parcial:** la vista pronóstico vs. realidad tiene solo dos puntos observados (NOAA CPC, oct y nov/2026), y el valor de octubre es el citado en el boletín, cuyo período de promedio puede diferir de la serie mensual de la app.
- Las probabilidades de impacto (p. ej., ~85% de sequía en el Nordeste de Brasil) son resúmenes de correlación histórica, no salidas del modelo.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy · Requests (NOAA ERDDAP, optional live SST) · scikit-learn (listed in requirements)

---

## 📁 Estructura del repositorio

```
el-nino-2026-ml-forecast/
├── app.py              # Dashboard (7 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
└── README.md · README.pt-BR.md · README.es.md
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/el-nino-2026-ml-forecast.git
cd el-nino-2026-ml-forecast
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [el-nino-2026-ml-forecast.streamlit.app](https://el-nino-2026-ml-forecast.streamlit.app/)

---

## 📚 Referencias

- Perspectivas ENSO de NOAA CPC / IRI (mayo/2026) · ECMWF · NOAA CFSv2 · UK Met Office · Bureau of Meteorology · NOAA ERDDAP (OISSTv2) · red TOGA-TAO · literatura sobre teleconexiones del ENSO.

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2026 · Amauri Almeida de Souza Junior · Proyecto de portafolio
