<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0b3a5b,100:1f6feb&height=190&section=header&text=Tanav%20Gosala&fontSize=58&fontColor=e6edf3&animation=fadeIn&desc=Early%20College%20Junior%20%C2%B7%20Evaluated%2C%20Human-in-the-Loop%20AI%20Systems&descSize=18&descAlignY=70&descAlign=50" width="100%" alt="Tanav Gosala — Early College Junior · Evaluated, Human-in-the-Loop AI Systems" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=800&color=58A6FF&center=true&vCenter=true&width=760&height=50&lines=Self-Driving+Simulation+%26+ML+Evaluation;Cost-Aware+Quant+Research+Engines;Grounded+Research+Agents+with+Citations;Local-First+AI+on+macOS" height="40" alt="Self-driving simulation and ML evaluation · Cost-aware quant research engines · Grounded research agents with citations · Local-first AI on macOS" />

**Charlotte, NC · UNC Charlotte Early College (Class of 2028)**

[![GitHub](https://img.shields.io/badge/GitHub-@TanavG223-0d1117?style=for-the-badge&logo=github&logoColor=58a6ff)](https://github.com/TanavG223)

</div>

I build AI systems that are **measured before they are trusted**: paired ablations with confidence intervals, fail-closed data checks, citation verification, and negative results written down as carefully as positive ones.

---

## Featured Systems

### 1. [ML Learning Brain Autopilot](https://github.com/TanavG223/ml-learning-brain-autopilot) &nbsp;[![CI](https://github.com/TanavG223/ml-learning-brain-autopilot/actions/workflows/ci.yml/badge.svg)](https://github.com/TanavG223/ml-learning-brain-autopilot/actions/workflows/ci.yml)

A four-camera self-driving brain that pairs learned models with a safety-checked planner, built sim-first. The brain runs as a separate process behind a one-line-per-message JSON protocol, and tests enforce that boundary.

[![Seven seconds of a simulated drive with four camera views](https://raw.githubusercontent.com/TanavG223/ml-learning-brain-autopilot/main/docs/media/drive.gif)](https://github.com/TanavG223/ml-learning-brain-autopilot)

| Result | Measured |
|---|---|
| 2,573 real NHTSA crashes replayed at recorded speeds (development set) | **0** crashed; a simple scripted baseline crashed in 340 |
| 200 generated worlds on never-used seeds | crashed in **10**; the baseline crashed in 86 |
| Unseen, hazard-packed exam drives (the hardest test) | about **29 crashes per 100 drives** |
| Value of the learned motion forecaster | **5.0 fewer crashes per 100 drives** (95% CI 0.8 to 10.8) |
| Cost of pixel perception vs. geometric cameras | crash rate **1.0% → 12.2%** |
| Pictures to driving command, Apple M5 Pro | **91 ms** p99 |
| Shadow mode on recorded human driving | 39 scored minutes, 0 emergency calls, nothing sent to a car |

`Python` · `PyTorch` · `ONNX` · `pytest` · simulation · evaluation

### 2. [quant-research-replay](https://github.com/TanavG223/quant-research-replay) &nbsp;[![CI](https://github.com/TanavG223/quant-research-replay/actions/workflows/ci.yml/badge.svg)](https://github.com/TanavG223/quant-research-replay/actions/workflows/ci.yml)

Cost- and T+1-settlement-aware intraday backtesting: a Pine-to-Python strategy replay engine with a fail-closed NYSE/Nasdaq market-data validator. It models slippage, fees, next-bar fills and T+1 cash settlement, and marks windows without verified coverage as unavailable instead of flat. The Python replay passes synthetic tests but has not yet been reconciled trade by trade against the TradingView ledger. Most variants lost money after costs, and those results are reported too.

`Python` · `Pine Script` · `pytest` · `exchange_calendars` · 22 tests

### More projects

| Project | What it does | Engineering & eval signal | Stack |
|---|---|---|---|
| [**protocol-mirror**](https://github.com/TanavG223/protocol-mirror) · [Live Demo](https://protocol-mirror.vercel.app) | Checks whether clinical trials published the outcomes they registered, across ClinicalTrials.gov and PubMed | Grounding benchmark on 24 real NCT/PMID pairs, human-in-the-loop review, 93 commits, CI, security model doc | TypeScript, Next.js, WebMCP |
| [**research-agent**](https://github.com/TanavG223/research-agent) | Grounded research agent with bounded tool steps and strict citation verification | **+7.5 pt accuracy** (47.5% → 55.0%) and **10% → 0% hallucination** on a fixed 50-question benchmark | Python, FastAPI, Ollama, ChromaDB |
| [**PresentCoach**](https://github.com/TanavG223/PresentCoach) | Local-first macOS presentation coach for delivery, posture and speech feedback | 30-case adversarial LLM eval suite, on-device processing, CI | Python, MediaPipe, whisper.cpp, Ollama, React |
| [**Softer**](https://github.com/TanavG223/Softer) | Private native macOS mental-wellbeing app with local adaptation and scoreless focus games | Native macOS releases, architecture and threat-model docs, CI | Swift, SwiftUI |
| [**breast-cancer-classifier**](https://github.com/TanavG223/breast-cancer-classifier) | Research classifier for the Wisconsin Diagnostic Breast Cancer dataset with a local web UI | Nested cross-validation, probability calibration, automated tests | Python, scikit-learn |

---

## Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=58a6ff)
![PyTorch](https://img.shields.io/badge/PyTorch-0d1117?style=flat-square&logo=pytorch&logoColor=ee4c2c)
![ONNX](https://img.shields.io/badge/ONNX-0d1117?style=flat-square&logo=onnx&logoColor=e6edf3)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=58a6ff)
![Next.js](https://img.shields.io/badge/Next.js-0d1117?style=flat-square&logo=nextdotjs&logoColor=e6edf3)
![React](https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=58a6ff)
![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=3fb950)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0d1117?style=flat-square&logo=scikitlearn&logoColor=f0883e)
![Swift](https://img.shields.io/badge/Swift-0d1117?style=flat-square&logo=swift&logoColor=f0883e)
![Ollama](https://img.shields.io/badge/Ollama-0d1117?style=flat-square&logo=ollama&logoColor=e6edf3)
![pytest](https://img.shields.io/badge/pytest-0d1117?style=flat-square&logo=pytest&logoColor=58a6ff)

</div>

---

## Contributions & Activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=TanavG223&theme=tokyonight" width="100%" alt="TanavG223 GitHub contribution graph" />

<br />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=TanavG223&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" height="165" alt="TanavG223 top languages" />
<img src="https://streak-stats.demolab.com?user=TanavG223&theme=tokyonight&hide_border=true&background=0d1117" height="165" alt="TanavG223 GitHub streak" />

</div>
