# 🌊 El Niño 2026 — Previsão de Impactos com ML

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://el-nino-2026-ml-forecast.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Ciência de dados aplicada — previsão climática**
Fernandópolis, SP, Brasil · previsão datada de **maio de 2026** · README atualizado em nov/2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pergunta do projeto

> "O El Niño de 2026 pode se tornar um dos mais fortes do registro instrumental moderno, e quais regiões enfrentariam os impactos mais severos em precipitação, temperatura e eventos extremos ao longo de 2026–2027?"

**Resposta em maio de 2026:** o app reúne uma visão de 6 modelos (IRI/CPC, ECMWF, NOAA CFSv2, UK Met Office, BoM e o modelo próprio do projeto) apontando um El Niño Forte (anomalia do Niño 3.4 de +1,5 a +2,5 °C) com pico em outubro–novembro de 2026, com o Nordeste do Brasil, a Indonésia e a Austrália sinalizados para seca e Peru/Equador para inundações.

**Esta é, de propósito, uma previsão datada.** O app mantém a perspectiva de maio de 2026 como foi feita, antes do evento. Uma visão **Tendências → Previsão vs. realidade** agora a compara com as observações da NOAA CPC (8/out e 12/nov de 2026): previsto +2,5 / +2,6 °C vs. observado +2,1 / +2,5 °C em outubro / novembro. É uma verificação parcial com dois pontos, não uma validação do modelo.

---

## 📊 Resumo dos dados

| Indicador | Valor |
|---|---|
| Regiões monitoradas | 9 (Niño 1+2, 3, 3.4, 4, PDO-Norte, Warm Pool, 2 boias TAO, onda de Kelvin) |
| Série ONI exibida | 1950–2026 |
| Modelos de previsão comparados | 6 |
| Anomalia Niño 3.4, maio/2026 (citada do IRI) | +0,9 °C |
| Probabilidade de El Niño exibida (IRI/CPC, mai–jul 2026) | 98% |
| Zonas de impacto regional mapeadas | 10 |
| Desempenho do modelo no app (RMSE) | 0,28 °C vs 0,45 °C da climatologia (relatado, veja as limitações) |

---

## 🔵 Principais achados (em maio de 2026)

- **O conjunto de modelos apontava um El Niño Forte a Super** para o fim de 2026, com chance relevante de passar de +2,0 °C, patamar atingido em 1982/83, 1997/98 e 2015/16.
- **Anomalia subsuperficial da onda de Kelvin** (até +6 °C a 50–150 m) foi apresentada como sinal precursor.
- **Nordeste do Brasil** sinalizado para seca com base em correlações históricas de El Niño.
- **Furacões no Atlântico:** anos de El Niño tendem a suprimir a atividade, como na perspectiva sazonal da NOAA citada no app.

---

## 🔬 Metodologia

1. **Entradas:** TSM das regiões Niño, SOI, conteúdo de calor do oceano e séries do Dipolo do Oceano Índico.
2. **Pipeline descrito:** variáveis defasadas, médias móveis, um modelo de árvores para curto prazo e uma LSTM para longo prazo, com divisão temporal 70/15/15.
3. **Perspectiva 2026:** comparação ponderada entre os valores publicados/assumidos dos seis modelos.
4. **Impactos regionais:** correlações históricas El Niño–precipitação/temperatura para 10 regiões.
5. **TSM ao vivo (opcional):** consulta à NOAA ERDDAP, atualizada de hora em hora, com contingência para valores estimados (rótulo "Est. ERA5").

---

## 🖥️ Visão geral do painel

Sete abas: **Mapa e Análise** · **Metodologia e Pipeline** · **O que descobrimos** · **Tendências** (ONI 1950–2026, Niño 3.4 mensal, comparação de Super El Niño, previsão vs. realidade) · **Parâmetros** (Niño 3, 1+2, SOI, OHC) · **Dados brutos** (tabela por modelo, exportação CSV) · **Fontes e créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Seletor de idioma no topo; a escolha fica na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda. Todos os textos ficam em `translations.py`.

---

## ⚠️ Limitações conhecidas / Transparência

> ⚠️ **Este é um exercício em escala de portfólio, não uma previsão oficial.** Para o estado atual do ENSO, use sempre a [NOAA CPC](https://www.cpc.ncep.noaa.gov/) ou o [IRI](https://iri.columbia.edu/).

- **O modelo XGBoost + LSTM não é treinado neste repositório.** O `app.py` não tem código de ajuste de modelo e o `requirements.txt` não inclui XGBoost nem biblioteca de deep learning. A arquitetura, o RMSE (0,28 vs 0,45 °C), o Brier skill score e os números de validação 2023–25 são valores descritivos escritos no app, não saídas reproduzíveis a partir deste código.
- **Parte dos dados é ilustrativa.** O valor do Niño 3.4 de maio/2026 (+0,9 °C) e a probabilidade de destaque vêm do IRI/CPC; as séries mensais de 2024–2026, anomalias regionais e gráficos de parâmetros (SOI, OHC) são em parte definidos à mão ou gerados com semente aleatória fixa (p. ex., ruído somado a SOI/OHC), e partes da série ONI histórica são sintéticas.
- **A probabilidade de "98%"** é o valor do IRI/CPC citado em maio de 2026, não resultado do modelo deste projeto.
- **A TSM ao vivo** é opcional; quando o feed da NOAA falha, os valores são estimativas e o rótulo da fonte diz "Est. ERA5", embora a contingência não sejam dados do ERA5.
- **A verificação é parcial:** a visão previsão vs. realidade tem apenas dois pontos observados (NOAA CPC, out e nov/2026), e o valor de outubro é o citado no boletim, cujo período de média pode diferir da série mensal do app.
- As probabilidades de impacto (p. ex., ~85% de seca no Nordeste do Brasil) são resumos de correlação histórica, não saídas do modelo.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy · Requests (NOAA ERDDAP, optional live SST) · scikit-learn (listed in requirements)

---

## 📁 Estrutura do repositório

```
el-nino-2026-ml-forecast/
├── app.py              # Dashboard (7 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
└── README.md · README.pt-BR.md · README.es.md
```

---

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/el-nino-2026-ml-forecast.git
cd el-nino-2026-ml-forecast
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [el-nino-2026-ml-forecast.streamlit.app](https://el-nino-2026-ml-forecast.streamlit.app/)

---

## 📚 Referências

- Perspectivas ENSO da NOAA CPC / IRI (maio/2026) · ECMWF · NOAA CFSv2 · UK Met Office · Bureau of Meteorology · NOAA ERDDAP (OISSTv2) · matriz TOGA-TAO · literatura sobre teleconexões do ENSO.

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2026 · Amauri Almeida de Souza Junior · Projeto de portfólio
