# Pixida AI Sales Intelligence

A local AI-powered sales intelligence tool built with Streamlit. It discovers and profiles B2B target companies by combining web search, document analysis, and a locally-running LLM (Llama 3 via Ollama) — all without sending your data to the cloud.

---

## What It Does

1. **Layer 1 — Configure:** Define your target segment, describe your service offering, set sales signals to watch for, and optionally whitelist specific companies you already want to profile.
2. **Layer 2 — Discover:** The app automatically searches the web (via DuckDuckGo) to discover relevant companies in your target market.
3. **Layer 3 — Synthesize:** Each company is profiled by the local LLM, producing a scored priority matrix with fit scores, detected sales signals, pain points, contact suggestions, and a personalized outreach draft.
4. **Layer 4 — Export:** Download the full enriched dataset as a `.csv` file.

---

## Prerequisites

Before you begin, make sure you have the following installed:

- **Python 3.9 or higher** — [Download](https://www.python.org/downloads/)
- **Ollama** — [Download](https://ollama.com) (runs the AI model locally on your machine)
- **Git** (optional, for cloning the repo)

---

## Installation

### Step 1 — Extract the project files

Extract the provided zip file to a folder of your choice, then open a terminal and navigate into it:

```bash
cd path/to/extracted-folder
```

### Step 2 — Create a Python virtual environment

A virtual environment keeps the project's dependencies isolated from the rest of your system.

```bash
python -m venv venv
```

Activate it:

- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```
- **Windows (Command Prompt):**
  ```bash
  venv\Scripts\activate.bat
  ```
- **Windows (PowerShell):**
  ```bash
  venv\Scripts\Activate.ps1
  ```

You should see `(venv)` appear at the start of your terminal prompt.

### Step 3 — Install Python dependencies

```bash
pip install streamlit pandas requests PyPDF2 duckduckgo_search
```

| Package | Purpose |
|---|---|
| `streamlit` | Web UI framework |
| `pandas` | Data processing and CSV export |
| `requests` | HTTP calls to the local Ollama API |
| `PyPDF2` | Parsing uploaded PDF documents |
| `duckduckgo_search` | Web research for company discovery |

---

## Setting Up Ollama (Local AI Engine)

The app uses **Llama 3** running locally via Ollama. Your data never leaves your machine.

### Step 1 — Install Ollama

Download and install Ollama for your operating system from [ollama.com](https://ollama.com).

### Step 2 — Pull the Llama 3 model

Open a terminal and run:

```bash
ollama pull llama3
```

This downloads the model weights (~4–5 GB). You only need to do this once.

### Step 3 — Start Ollama

Ollama runs as a background service. On most systems it starts automatically after installation. You can verify it's running by opening your browser and visiting:

```
http://localhost:11434
```

You should see a message like `Ollama is running`. If not, start it manually:

```bash
ollama serve
```

> **Note:** Keep Ollama running in the background whenever you use this app. The app connects to it at `http://localhost:11434`.

---

## Running the App

Make sure your virtual environment is activated and Ollama is running, then launch the Streamlit app:

```bash
streamlit run app.py
```

Your browser will automatically open to `http://localhost:8501`.

---

## How to Use the App

### Layer 1 — Inputs & Configuration

| Field | Description |
|---|---|
| **Target Use Case Template** | A short name for your scouting session (e.g. "China QM Scouting") |
| **Target Segments** | Industries, regions, and company sizes to focus on |
| **Service Description** | Free-text description of what you're selling or offering |
| **Offer Document (optional)** | Upload a PDF or TXT file describing your service instead of typing |
| **Reference Documents (optional)** | Upload ICP definitions, specs, or any additional context files (PDF/TXT) |
| **Sales Signals** | Keywords or events to look for (e.g. "Hiring Quality Manager in China"). Add as many as needed. |
| **Whitelist Seeds (optional)** | Specific company names or website domains you want to always include (e.g. `maxonmotor.com`) |

### Starting the Analysis

Click **START COMPREHENSIVE MARKET SCOUTING**. The app will:

1. Search the web to discover relevant companies in your target segment
2. Combine discovered companies with your whitelist
3. Run each company through the AI engine to generate a full profile
4. Display a prioritized matrix and individual company cards

### Layer 3 — Reading the Results

- **Priority Tier:** A Tier (best fit), B Tier, or C Tier
- **Fit Score:** 0–100 rating of how well the company matches your criteria
- **Detected Sales Signals:** Specific signals found for that company
- **Outreach Draft:** A pre-written personalized message ready to send
- **Contacts:** Suggested relevant contacts by role (Quality, Procurement, COO, etc.)

### Exporting Data

Click **📥 Export Total Market Scope Data to CSV** to download the full enriched dataset including all profile fields, scores, contacts, and outreach drafts.

---

## Project Structure

```
project-folder/
│
├── app.py          # Main application file
├── README.md       # This file
└── venv/           # Virtual environment (created by you, not included in the zip)
```

---

## Offline / Fallback Mode

If Ollama is not running or returns an error, the app automatically falls back to a built-in simulation engine. This generates realistic-looking synthetic profiles so you can still explore the UI and test the workflow without the AI model active. Simulated profiles are clearly distinguishable from live AI output.

---

## Troubleshooting

**`ModuleNotFoundError` when running the app**
Make sure your virtual environment is activated (you should see `(venv)` in your terminal) and that you ran the `pip install` step.

**`Connection refused` error / AI not responding**
Ollama is not running. Start it with `ollama serve` in a separate terminal window.

**`ollama pull llama3` is very slow**
The model file is several gigabytes. This is a one-time download — subsequent runs use the cached version.

**Browser doesn't open automatically**
Manually navigate to `http://localhost:8501` in your browser.

**DuckDuckGo search returns no results**
This can happen due to temporary rate limiting. Wait a moment and try again, or reduce the number of targets being processed at once.

---

## Requirements Summary

```
Python >= 3.9
streamlit
pandas
requests
PyPDF2
duckduckgo_search
Ollama (with llama3 model)
```
