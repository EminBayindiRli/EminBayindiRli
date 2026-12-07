<h1 align="center">Emin Bayındırlı</h1>

<p align="center">
  <b>AI / ML Engineer</b> · ML systems & backend architecture · İzmir, Türkiye
</p>

<p align="center">
  <a href="https://codeb.tech">codeb.tech</a> ·
  <a href="https://www.linkedin.com/in/emin-bay%C4%B1nd%C4%B1rl%C4%B1-88a124346/">LinkedIn</a> ·
  <a href="mailto:eminmiyimki@gmail.com">eminmiyimki@gmail.com</a>
</p>

---

I'm an AI engineer with a mathematics background and about two years of industry ML work.
I build ML systems end to end: from messy real-world data, to calibrated models, to the
backend services that put them in front of people.

I care about **honest measurement**: strong baselines, leakage-free evaluation and
calibrated uncertainty. A model that beats a weak baseline proves nothing.

- 🔭 Forecasting on data from **500K+ users**, NLP and computer-vision pipelines, and an **EU-funded** crop-yield platform
- 🧪 Research in cancer genomics, EEG neuroscience and quantum field theory
- 🏁 Competing on Kaggle: combinatorial optimisation and computer vision
- 🛠️ Python · Go · TypeScript · PyTorch · LightGBM · FastAPI · Docker · PostgreSQL

## 📌 Featured work

| Project | What it shows | Stack |
|---|---|---|
| **[CycleCast](https://github.com/EminBayindiRli/cyclecast)** | Calibrated forecasting on short, noisy personal time series. Six strong baselines vs. LightGBM and a BiLSTM with attention, leakage-free rolling-origin evaluation, online conformal calibration. **Within 0.10 days of an oracle floor; 79.6% coverage for 80% intervals on unseen users.** | PyTorch · LightGBM · FastAPI · Docker · CI |
| **[Candidate Matching Engine](https://github.com/EminBayindiRli/ats-headdunt)** | Normalises, de-duplicates and ranks candidate profiles. Explainable 0–100 scores whose per-criterion breakdown sums exactly to the total. No personal data persisted. | Python · FastAPI · pytest |
| **[PrivacyVision](https://github.com/EminBayindiRli/privacyvision)** | Local-first batch video redaction: detects and blurs faces and licence plates with temporal smoothing for flicker-free output, behind a job-based REST API. | OpenCV · MediaPipe · YOLOv8 · FastAPI |

### 🔒 Closed-source products

Commercial products I designed and built end to end. The repositories are private for licensing reasons; architecture walkthroughs and demos are available on request.

| Product | What it is | Stack |
|---|---|---|
| **cvtohire** · [live](https://isial.vercel.app) | Production AI CV builder: parses uploaded PDF/DOCX résumés, generates tailored CVs with an LLM and renders them to PDF. Payment webhooks and redeemable access codes for paid plans. | Next.js · TypeScript · Supabase · Gemini API |
| **Blindly** | Mobile dating app for university students built around blind matching and gradual reveal: matching rounds, three-phase anonymous chat, moderation and an admin panel. | Expo (React Native) · Supabase (Postgres + RLS, Realtime, Edge Functions, pg_cron) · Next.js |
| **Aikombin** | AI stylist: extracts garments from outfit photos, builds the user's wardrobe, scores outfits and learns personal taste to recommend outfits for a place and the weather. | Expo · Python vision service (GPU) · Supabase + pgvector |
| **Shoplan** | Shopping planner that scans receipts, learns prices from them and estimates the cost of the next list before you shop. | Expo · Supabase Edge Functions · RevenueCat |

> 💼 **Beyond what's listed here:** I've built dozens of other projects for the companies I've worked at and for freelance clients. They are covered by confidentiality agreements, so I can't publish or name them here, but I'm happy to talk through the problems, approaches and results in conversation.

## 🏁 Kaggle competitions

| Competition | Type | My approach | Status |
|---|---|---|---|
| **Santa 2026: The Elf Calculator** | Combinatorial optimisation (shortest straight-line programs) | Independent Go verifier cross-checked against a Python one, large-neighbourhood search and CP-SAT recombination, a full research log including negative results | 🟡 In progress |
| **ROGII 2: Wellbore Curve Tracing** | Computer vision (curve extraction from scanned well logs) | Reframed as multi-target tracking along depth, since every curve is a function x(y); metric-aware decision rule for emitting curves | 🟡 In progress |

> Code and experiment write-ups will be published here after each competition closes, in line with Kaggle's rules on sharing during a competition.

## 💼 Experience

**AI Developer (NLP & Image Processing)** · Phasegrowth, Estonia (remote) · *Jul 2024 – Apr 2026*
- EU-backed **EIT Food** innovation projects, including **POTENTIAL**, an AI crop-yield prediction platform fusing satellite, climate and sensor data
- Transformer-based NLP pipelines for production text processing; OpenCV pipelines for preprocessing, detection and feature extraction

**AI Engineer Intern** · Pepapp (women's-health app) · *Mar 2025 – Aug 2025*
- Menstrual-cycle forecasting (BiLSTM + Bahdanau attention) on data from **500K+ users**: RMSE 2.81 / MAE 2.08 days
- Probabilistic prediction pipeline with a continuous-learning feedback loop that adapts forecasts to each user

**AI Intern** · adesso Turkey · *2026, 1 month*
- Web-scraping systems feeding heterogeneous sources into ML workflows with automated cleaning

**Software Engineer (Test Engineering)** · RateLTech · *Aug 2021 – Jun 2022*
- Automated and manual test suites; caught critical bugs before release

## 🔬 Research

| Lab | Field | Work |
|---|---|---|
| **Ekiz Lab** | Cancer Immunology | ML models for gene-expression analysis on high-dimensional TCGA data; contributed to the TCGEx visualisation interface |
| **Didikoğlu Lab** | Cognitive Neuroscience | Statistical modelling of EEG time series to study sleep patterns and the effects of blue light |
| **Zoe Lab** | Quantum Field Theory | Machine-learning methods for high-dimensional quantum-tunnelling simulations |

## 🎓 Education

**B.Sc. Mathematics**, İzmir Institute of Technology (İYTE) · *2020 –*
Senior-year coursework completed; remaining courses deferred to work full-time in industry.

---

<p align="center">
  Open to <b>AI / ML engineering</b> roles (remote or İzmir) and freelance ML projects.<br/>
  <a href="mailto:eminmiyimki@gmail.com">Get in touch →</a>
</p>
