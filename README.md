<div align="center">

# 🛡️ CIVICSHIELD AI

### AGENTIC STRATEGIC INTELLIGENCE & SITUATIONAL AWARENESS SYSTEM

**From Scattered Information to Structured Intelligence.**

An AI-powered multi-agent intelligence platform designed to help authorised Defence and Government Authorities understand developing regional situations through information collection, investigation, evidence analysis and strategic assessment.

<br>

<a href="https://civicshieldd.vercel.app/"><img src="https://img.shields.io/badge/%E2%96%B6%20WATCH%20PROJECT%20DEMO-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Project Demo"></a>
<br>
<a href="https://civicshieldd.vercel.app/"><img src="https://img.shields.io/badge/%F0%9F%8C%90%20LIVE%20DEPLOYMENT-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Deployment"></a>

<br><br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-6D28D9?style=flat-square)

</div>

---

## 🧠 1. What is CIVICSHIELD AI?

**CivicShield AI** is a public-interest intelligence and situational awareness platform built on **FastAPI**, **SQLite**, and a modern **Obsidian Intelligence Console** frontend. It queries open public sources, organizes findings across nine specialist processing stages, correlates candidate event relationships, and produces structured HTML and PDF intelligence reports.

- **Live Deployment:** https://civicshieldd.vercel.app/
- **Local-First & Cloud-Ready:** Runs locally via `run_windows.bat` / `run_windows.ps1` (with optional local **Ollama** LLM summarization) and deploys cleanly to **Vercel** via `api/index.py` and `vercel.json`.

---

## 🤖 2. Nine Specialist Workspaces

| # | Workspace | Role |
|---|---|---|
| 1 | **Open-Source Discovery** | Fetches public news articles and openly indexed media metadata. |
| 2 | **Source Verification** | Checks link presence and provider/source metadata (does not certify publisher truth). |
| 3 | **Visual Evidence Review** | Displays accessible Wikimedia Commons media metadata and thumbnails. |
| 4 | **Media Forensics** | Reports current forensic capability boundaries; does not generate deepfake verdicts. |
| 5 | **Event Correlation** | Identifies repeated terms and candidate overlap links as discovery leads. |
| 6 | **Geospatial Context** | Records location context and named place mentions without person tracking. |
| 7 | **Context & Contradiction Review** | Flags duplicate headlines and review cautions for human verification. |
| 8 | **Historical Context** | Searches prior investigations stored in the local SQLite archive. |
| 9 | **Independent Evidence Auditor** | Audits evidence counts, URLs, collection errors, and confidence limitations. |

> **Transparency note:** The nine workspaces are separate, visible processing stages rather than nine independent LLMs. When running locally with Ollama at `http://127.0.0.1:11434`, the first installed model is used optionally for the executive summary; without Ollama, reports still complete with a transparent notice.

---

## 🌐 3. Public Sources

- **GDELT DOC API** — public news article discovery.
- **Google News RSS** — public news search results.
- **Wikimedia Commons API** — openly indexed media records and thumbnails.

Sources may be unavailable, rate-limited, incomplete, or change response formats. Collection errors are transparently recorded in the final report.

---

## 🚀 4. Windows Quick Start

1. Clone or extract the `CIVICSHIELD` repository folder.
2. Double-click `run_windows.bat` (or run `.\run_windows.ps1`).
3. Wait for dependencies in `requirements.txt` to install.
4. Open http://127.0.0.1:8000 (or visit the live deployment at https://civicshieldd.vercel.app/).

Python 3.10+ and internet access are required for dependency installation and public-source queries.

---

## 📄 5. PDF Reports & Tests

### PDF Export
After an investigation finishes, click **Export PDF Report** to generate a formatted report with charts and an evidence register using **ReportLab**.

### Running Tests
```powershell
.\.venv\Scripts\Activate.ps1
python -m unittest discover -s tests -v
```

---

## 🛡️ 6. Safety & Limitations

- Public information only — no account intrusion, paywall bypass, private-media access, individual tracking, profiling, or threat prediction.
- Media search is currently Wikimedia Commons metadata only; thumbnails are not forensic authenticity assessments.
- No deepfake classifier or video-frame analysis is included in this release.
- A retrieved source link does not prove the linked claim — independent human verification is required.
- When running locally, keep the server bound to `127.0.0.1` unless authentication and security controls are added.
