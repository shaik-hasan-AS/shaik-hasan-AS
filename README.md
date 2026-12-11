<div align="center">

<!-- Animated Wave Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e1b4b,100:0e7490&height=210&section=header&text=A%20S%20Shaik%20Hasan&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=ECE%20%40%20VIT%20Chennai%20%E2%80%A2%20Edge%20AI%20%26%20ML%20%E2%80%A2%20Cloud%20%26%20Zero-Trust%20Systems&descAlignY=62&descSize=16&animation=fadeIn" />

<!-- Typing SVG -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1100&color=38BDF8&center=true&vCenter=true&width=720&lines=B.Tech+Electronics+%26+Computer+Engineering+%40+VIT+Chennai;Lightweight+CNN+%26+Edge+AI+Researcher;Cloud+%26+Serverless+Architect+(AWS+%2B+GCP);Zero-Trust+Security+%26+Full-Stack+SaaS+Builder;Decentralized+ESP32+V2V+Mesh+%26+Embedded+Systems" alt="Typing SVG" />
</a>

<br/>

<!-- Profile Views + Followers -->
<img src="https://komarev.com/ghpvc/?username=shaik-hasan-AS&style=for-the-badge&color=0284c7&label=PROFILE+VIEWS" alt="Profile Views" />
&nbsp;
<a href="https://github.com/shaik-hasan-AS?tab=followers">
  <img src="https://img.shields.io/github/followers/shaik-hasan-AS?style=for-the-badge&color=6366f1&labelColor=0f172a&label=FOLLOWERS" alt="GitHub Followers" />
</a>

</div>

---

## ⚡ About Me

```python
class ShaikHasan:
    def __init__(self):
        self.name        = "A S Shaik Hasan"
        self.location    = "Chennai, India 🇮🇳"
        self.email       = "shaik.hasan.2006@gmail.com"
        self.education   = "B.Tech Electronics & Computer Engineering @ VIT Chennai (2028)"
        self.experience  = [
            "Software Engineering Intern @ Future Vineto AI Technologies",
            "Summer Research Intern @ VIT Chennai",
            "Research Intern @ Centre for Nanoelectronics & VLSI Design (CNVD)",
        ]
        self.leadership  = [
            "Technical Lead @ Biosphere Club, VIT Chennai",
            "UI/UX Designer @ AI Club (AIC), VIT Chennai",
        ]
        self.focus       = [
            "Edge-Deployable CNNs (Medical Histopathology & Audio DSP)",
            "Zero-Trust Microservices & Real-Time Fraud/Risk Engines",
            "Serverless Cloud Systems (AWS SAM / GCP) & Full-Stack SaaS",
            "Embedded ESP32 Mesh Networking & Computer Vision",
        ]
        self.available   = True  # Open to internships, research & high-impact builds

    def say_hi(self):
        print("Engineering end-to-end systems from silicon to cloud. Let's build! 🚀")

me = ShaikHasan()
me.say_hi()
```

---

## 🚀 Flagship Projects

### 🔬 [MedLite-CRC (`CRC_Classification`)](https://github.com/shaik-hasan-AS/CRC_Classification) — Edge-Deployable Histopathology CNN
An attention-free, ultra-lightweight CNN (**0.482M params**, **0.726 GFLOPs**) engineered for 9-class colorectal cancer tissue classification under cross-site stain and scanner shifts.
- Pairs a 6-parameter `LearnableStainNorm` RGB adaptation layer with parallel multi-scale depthwise kernels (`3×3`, `5×5`, `7×7`), `DWResBlock` modules, and Knowledge Distillation.
- **96.47% ± 0.22%** 3-seed mean accuracy on external `CRC-VAL-HE-7K` (7,180 images / 50 patients); quantized to a **0.60 MB** static INT8 ONNX model at **5.45 ms** CPU latency.
> `PyTorch` · `ONNX Runtime` · `INT8 Quantization` · `Knowledge Distillation`

### 🔊 [MR-AFCNN (`ESC_Classification`)](https://github.com/shaik-hasan-AS/ESC_Classification) — Multi-Resolution Audio-Frequency CNN
A novel CNN architecture built specifically for time-frequency mel-spectrogram representations on ESC-50 environmental sound classification.
- Uses **3-channel Δ/ΔΔ inputs**, asymmetric multi-scale depthwise kernels (`3×3`, `1×5`, `5×1`), Dual Attention (SE + Frequency-Spatial), Supervised Contrastive Loss (`SupCon`), SWA, and TTA.
- Achieves **84.20%** 5-fold mean accuracy (**90.00%** best fold) at **3.53M params**, surpassing the **81.30%** human baseline.
> `PyTorch` · `Audio DSP` · `SupCon` · `SWA` · `Grad-CAM`

### 🚗 [Decentralized EV V2V Platform (`V2V`)](https://github.com/shaik-hasan-AS/V2V) — Cloudless Safety Mesh & Edge Vision
A full-stack decentralized Vehicle-to-Vehicle safety ecosystem combining ESP32 mesh firmware, computer vision road-hazard detection, and real-time simulation.
- **Dual-Protocol Firmware (`C++`)**: Peer-to-peer **ESP-NOW** mesh + **LoRa SX1278** long-range bridge fusing OBD-II/CAN telemetry with MPU6500 IMU and NEO-6M GPS.
- **Intelligence & Visualization**: **YOLOv8-nano** pothole & lane detector, Time-to-Collision Risk Engine, sliding-window ML anomaly filter, Tkinter HIL simulator, and a live `aiohttp` WebSocket + Leaflet.js map.
> `ESP32` · `C/C++` · `ESP-NOW` · `LoRa` · `YOLOv8` · `Python` · `Scikit-learn` · `WebSocket` · `Leaflet.js`

### 🔐 [ZeroTrustStyle](https://github.com/shaik-hasan-AS/ZeroTrustStyle) — NIST SP 800-207 FinTech Microservices
A containerized Zero-Trust reference architecture enforcing *"Never Trust, Always Verify"* across every internal and external network hop.
- **Layer 4 mTLS (`TLS 1.3`)** cryptographic workload identity (`gateway` → `account-service` → `ledger-service`) paired with **Layer 7 JWT + Open Policy Agent (OPA)** Rego ABAC rules.
- **Immutable Ledger & Verification**: SHA-256 hash-chained ledger entries, automated rogue-service/untrusted-client rejection tests, and Wireshark packet-level handshake verification.
> `FastAPI` · `Open Policy Agent (Rego)` · `mTLS` · `TLS 1.3` · `Docker Compose` · `Wireshark`

### 📄 [VinentoAI (`ResumeParserAI`)](https://github.com/shaik-hasan-AS/ResumeParserAI) — AI ATS Simulator & Resume SaaS
Production full-stack ATS optimization platform engineered end-to-end across Next.js, FastAPI, Celery/Redis, and PostgreSQL.
- Async **Celery + Redis** parsing pipeline (`PDF / DOCX / Scanned Images` → `Tesseract OCR` → `Gemini 2.5 Flash`) with automatic **PII redaction** prior to LLM evaluation and structured Pydantic scoring.
- **OAuth2 + JWT** refresh-token rotation, **Alembic** migrations, candidate & recruiter portals, AI mock interview prep, and live multi-template PDF/DOCX export.
> `Next.js` · `TypeScript` · `FastAPI` · `PostgreSQL` · `Celery` · `Redis` · `Tesseract OCR` · `Gemini AI` · `Docker`

### ☁️ [FinShock Quant (`FinShock`)](https://github.com/shaik-hasan-AS/FinShock) — 10-Service Serverless AWS Risk Lab
Quantitative portfolio risk and macroeconomic stress-testing engine built with full AWS SAM IaC on a **100% Free-Tier 10-service AWS topology**.
- Computes covariance matrices across an empirical 2008–2024 crisis dataset (11 asset classes), parametric/empirical **VaR & CVaR**, and **2,000-path Cholesky Monte Carlo** simulations.
- Orchestrates Lambda, API Gateway, DynamoDB, S3, SQS, SNS breach alerts, EventBridge nightly crons, SSM Parameter Store, CloudWatch, and AWS X-Ray tracing.
> `Python` · `AWS SAM` · `Lambda` · `DynamoDB` · `SQS / SNS` · `EventBridge` · `AWS X-Ray`

### 🛡️ [Hybrid Fraud Detection Engine](https://github.com/shaik-hasan-AS/Hybrid-Fraud-Detection-Engine) — SQL Rules + Isolation Forest
Real-time transaction anomaly detection platform pairing deterministic explainability with unsupervised machine learning.
- Fuses **8 PostgreSQL Window Function & Geospatial SQL rules** with a calibrated **9D Isolation Forest** ensemble (`scikit-learn`), streaming live threat alerts over WebSockets to a React 19 analyst console.
> `FastAPI` · `PostgreSQL` · `scikit-learn` · `React 19` · `WebSockets` · `Docker`

### 📊 [Indian Cities Air Pollution Study (`AirPollutionReport`)](https://github.com/shaik-hasan-AS/AirPollutionReport) — Statistical Modeling in R
A comprehensive statistical investigation of $PM_{2.5}$ dynamics across **29 major Indian cities** from **August 2022 to November 2025**.
- Evaluates a balanced panel of **842,160 hourly records** (35,090 daily observations) across 9 reproducible R scripts covering distribution fitting, MLR diagnostics, ANOVA (CRD/RBD), and 21 publication figures.
> `R` · `Statistical Modeling` · `ANOVA` · `Regression Diagnostics`

---

## 🛠️ Tech Arsenal

<div align="center">

### 💻 Languages
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)

### 🤖 AI / ML & Edge Research
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini_AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

### 🌐 Backend, Web & Databases
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)

### ☁️ Cloud, Security & Embedded
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Open Policy Agent](https://img.shields.io/badge/OPA-7D9199?style=for-the-badge&logo=openpolicyagent&logoColor=white)
![Espressif](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">

<img height="180em" src="https://github-readme-stats.zcy.dev/api?username=shaik-hasan-AS&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117" alt="GitHub Stats" />
&nbsp;
<img height="180em" src="https://github-readme-stats.zcy.dev/api/top-langs/?username=shaik-hasan-AS&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" />

</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=shaik-hasan-AS&theme=tokyonight&hide_border=true&background=0d1117" alt="GitHub Streak" />
</div>

<br/>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=shaik-hasan-AS&theme=tokyonight" alt="Profile Summary & Activity" />
</div>

---

## 🔬 Current Focus

```
🧠  Lightweight & Edge AI
     ├─ MedLite-CRC: Sub-1MB INT8 quantized CNNs for clinical histopathology
     └─ MR-AFCNN: Multi-resolution audio-frequency representation learning

☁️  Cloud, FinTech & Security
     ├─ Zero-Trust microservices with mTLS & OPA Rego policy enforcement
     └─ Serverless quantitative risk & hybrid SQL+ML fraud detection

🚗  Embedded Systems & Edge Vision
     └─ Cloudless ESP32 V2V safety mesh (ESP-NOW + LoRa SX1278 + YOLOv8)
```

---

## 📬 Contact Me

<div align="center">

Open to internships, research collaborations, and interesting engineering builds — feel free to reach out!

<a href="https://linkedin.com/in/shaik-hasan-a-s" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-shaik--hasan--a--s-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
&nbsp;
<a href="mailto:shaik.hasan.2006@gmail.com">
  <img src="https://img.shields.io/badge/Email-shaik.hasan.2006%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
&nbsp;
<a href="https://github.com/shaik-hasan-AS" target="_blank">
  <img src="https://img.shields.io/badge/GitHub-shaik--hasan--AS-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>

---

<div align="center">

*"Engineering reliable systems — from low-level silicon & edge sensors to cloud-scale intelligence."*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0e7490,50:1e1b4b,100:0f172a&height=120&section=footer&animation=fadeIn" />

</div>
