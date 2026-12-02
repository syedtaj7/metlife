<a id="readme-top"></a>

<div align="center">

<a href="https://github.com/syedtaj7/metlife"><img src="docs/readme/hero.svg" width="100%" alt="MetLife Health Risk Portal: Upload a medical report, get a cardiovascular risk score"></a>

<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">&nbsp;<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">&nbsp;<img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase">&nbsp;<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">

Sign in, upload a medical report, and the portal pulls out the numbers that matter and scores your **heart-attack and health risk** with a trained model.

[**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quick start**](#-quick-start)

</div>

<img src="docs/readme/divider.svg" width="100%" alt="">

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔐 Sign in
Firebase email/password and Google sign-in with protected routes.

</td>
<td width="50%" valign="top">

### 📄 PDF data extraction
Reads cholesterol, blood pressure, smoking and diabetes values from reports (see **[pdfdecrypter](https://github.com/syedtaj7/pdfdecrypter)**).

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 Risk models
A Python service with trained heart-attack and health-risk models (`.joblib`).

</td>
<td width="50%" valign="top">

### 📊 Dashboard
Your results on a dashboard, plus a gamified health section.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🧭 How it works

```mermaid
flowchart LR
  U[User]:::a --> L[Firebase login]:::b --> UP[Upload report]:::a
  UP --> API[Next.js API route]:::b
  API --> X[PDF extractor]:::a
  X --> ML[metlife-ai · Flask + joblib models]:::b
  ML --> D[Risk on dashboard]:::a
  classDef a fill:#0ea5e922,stroke:#0ea5e9
  classDef b fill:#a855f722,stroke:#a855f7
```

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🚀 Quick start

```bash
git clone https://github.com/syedtaj7/metlife
cd metlife
npm install
npm run dev                          # web app on :3000

# ML service (new terminal)
cd metlife-ai
pip install -r requirements.txt
python app.py
```

<details>
<summary><b>🔐 Environment variables</b></summary>

<br>

| Variable | What it's for |
|---|---|
| `PYTHON_BACKEND_URL` | URL of the PDF extraction service |
| `ML_MODEL_ENDPOINT` | URL of the risk model service |
| `API_TOKEN` | token sent to the model endpoint |

</details>

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```text
metlife-ai/                     # Flask service with the trained models
public/
python-backend/
src/                            # Next.js app (login, dashboard, data extraction, API routes)
ENDPOINT_INTEGRATION_README.md  # endpoint contract
ML_INTEGRATION_GUIDE.md         # how the web app talks to the model
next.config.ts
package.json
README.md
start_servers.bat
tsconfig.json
```

</details>

<details>
<summary><b>🧱 Tech stack</b></summary>

<br>

<p align="center">
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
<img src="https://img.shields.io/badge/scikit----learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit--learn">
<img src="https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=white" alt="GSAP">
</p>

</details>


<img src="docs/readme/divider.svg" width="100%" alt="">

<div align="center">
<sub>Made by <a href="https://github.com/syedtaj7">@syedtaj7</a> · <a href="#readme-top">Back to top ↑</a></sub>
</div>
