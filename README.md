# KMITL IT Curriculum Assistant

![Curriculum banner](docs/assets/curriculum-banner.svg)

ผู้ช่วยตอบคำถามหลักสูตรคณะเทคโนโลยีสารสนเทศ สจล. (KMITL) จากเล่มหลักสูตร PDF โดยแปลงเอกสารเป็นฐานข้อมูล SQLite แล้วตอบคำถามด้วย SQL และ LLM แบบ local พร้อมอ้างอิงหน้า PDF ต้นฉบับทุกคำตอบ

A question-answering assistant for KMITL IT curricula. It turns official curriculum PDFs into a structured SQLite database, then answers questions with SQL and a local LLM, citing the exact source page for every answer.

🎬 [Demo video](https://youtu.be/OTSBKJYc6Uw?si=ReGGyieV87JbqYrY) · 📑 [Slides](https://drive.google.com/drive/folders/1zR3gXenBN80gGYxDo9qSUGFWHfCaAz5l?usp=sharing) · 📘 [Full setup guide (Thai)](docs/SETUP_GUIDE.md)

---

## Highlights

- **PDF → database pipeline**: hybrid extraction that reads native PDF text with reviewed Thai font decoding first, and falls back to image OCR (Typhoon OCR) when the text layer is unreadable.
- **13 curriculum profiles**: AI 2566, DSBA, IT and BIT (2560 / 2565, co-op and non co-op plans), plus a legacy catalog, stored as 14 versioned SQLite snapshots.
- **Grounded answers**: facts come only from the selected SQLite build. Every answer shows the PDF page and printed book page it came from.
- **Local and private**: answering runs on Ollama (`qwen3:4b`) on the user's own machine, with no external API calls.
- **Reliable operations**: atomic build switching, DB backups, integrity and SHA-256 checks, and a one-command evaluation runner that saves per-question logs and evidence.
- **Accessible Thai UI**: plain HTML/CSS/JS front end with a self-hosted Noto Sans Thai font, mobile-friendly tables, and clickable source citations.

## Results

| Check | Result |
|---|---|
| Credit Q&A rebuilt from PDF | **105 / 105** correct |
| Course name and credit lookup | **26 / 26** correct |
| Profiles rebuilt from source PDFs | **13 / 13** |
| Web app start / restart | ~5.3 s / ~4.6 s |

Measured on Windows 11, Python 3.11.9, i7-13620H, RTX 5050 Laptop GPU. Scope limits and full evidence are in the [setup guide](docs/SETUP_GUIDE.md#ขอบเขต-ไฟล์-และผลวัด).

## Tech stack

**Python** · FastAPI · Uvicorn · SQLite · PyMuPDF · pdfplumber · OpenCV · EasyOCR · PyThaiNLP · PyTorch · **Ollama** (Qwen3, Typhoon OCR) · HTML / CSS / JavaScript · PowerShell

## How it works

```text
Curriculum PDFs ──► Native text + Thai font decoding ──┐
                    (fallback: image OCR)              ├─► Parser ──► SQLite (versioned builds)
                                                       ┘                    │
User question ──► FastAPI ──► SQL retrieval ──► Qwen3 (Ollama) answer ◄─────┘
                                   │
                                   └─► Web UI with PDF page citations
```

## Project structure

```text
ocr_final/
├── scr/ocr_system/    OCR, parser and SQLite builder
├── lab10_fastapi/     FastAPI back end
├── frontend/          Web UI and PDF source viewer
├── scripts/           restore, rebuild, launcher and evaluation scripts
├── data/              reviewed sources and evaluation ground truth
└── tests/             unit and Q&A tests
docs/                  design notes, handoff reports and evaluation evidence
```

## Quick start

Requires Windows, Python 3.11 and [Ollama](https://ollama.com). Download `runtime-data.zip` (databases and PDFs) from the [instructor-v9 release](https://github.com/thanapat6954/isd-2026-cooltone/releases/tag/instructor-v9) and extract it to `supplied-artifacts/`, then:

```powershell
cd ocr_final
py -3.11 -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements-web-tested.txt
ollama pull qwen3:4b
.\venv\Scripts\python.exe scripts/runtime_bundle.py restore --bundle ../supplied-artifacts/runtime-data --app-root .
.\scripts\start_web.ps1 -Port 8000
```

Open http://127.0.0.1:8000. To rebuild the database from the PDFs yourself, see [REBUILD_FROM_PDF.md](ocr_final/REBUILD_FROM_PDF.md).

## About

Team project for **Intelligent System Development (P2)**, Faculty of Information Technology, KMITL, 2026. Copied from the team repository [thanapat6954/isd-2026-cooltone](https://github.com/thanapat6954/isd-2026-cooltone) with full commit history.

Curriculum PDFs belong to KMITL and are included only as course project material.
