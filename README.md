# CodeLens.ai — Code Complexity Analyzer

CodeLens.ai is a Chrome Extension and FastAPI backend that automatically analyzes the time and space complexity of code on coding platforms (LeetCode, HackerRank, CodeChef, Codeforces, GeeksforGeeks, AtCoder) and presents interactive complexity growth charts alongside optimization suggestions.

## Features

- **DOM-Based Extraction**: Auto-extracts code from Monaco Editors, CodeMirror, and standard code blocks on 6 top platforms.
- **AI-Powered Analysis**: Returns Big-O time and space complexities, assumptions, and educational explanations.
- **Optimization Checklist**: Actionable, practical recommendations to reduce complexity (e.g., dynamic programming, sliding window, prefix sums).
- **Interactive Graphing**: Visualizes how your algorithm grows compared to standard curves ($O(1)$, $O(\log n)$, $O(n)$, $O(n \log n)$, $O(n^2)$, $O(2^n)$) using Chart.js on a logarithmic scale.
- **Configurable Settings**: Toggle API endpoints from the extension settings menu.

---

## Repository Structure

```
codelens.ai/
├── backend/          # Python FastAPI application
│   ├── app/          # Core backend logic (config, models, preprocessors, AI service)
│   └── tests/        # PyTest suite (multi-language mock tests)
├── extension/        # Chrome Extension (Manifest V3)
│   ├── popup/        # Popup UI trigger & platform detection
│   ├── content/      # DOM extraction script
│   ├── background/   # Service worker forwarding requests to API
│   ├── results/      # Rich results dashboard (Chart.js graph visualization)
│   ├── icons/        # Bundled extension logos
│   └── lib/          # Bundled chart.min.js & tesseract.min.js (offline OCR stub)
└── docs/             # Sample API request/response docs
```

---

## Getting Started

### 1. Backend Setup

Prerequisites: Python 3.10+ installed.

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up environment variables:
   - Copy `.env.example` to `.env`:
     ```bash
     cp .env.example .env
     ```
   - Open `.env` and fill in your `OPENAI_API_KEY`:
     ```env
     OPENAI_API_KEY=sk-proj-yourOpenAiApiKeyHere
     OPENAI_MODEL=gpt-4o
     ```
4. Start the FastAPI development server:
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```
5. Verify it's running by opening [http://localhost:8000/health](http://localhost:8000/health).

---

### 2. Chrome Extension Installation

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** (toggle in the top-right corner).
3. Click **Load unpacked** (top-left button).
4. Select the `extension/` folder from this repository.
5. CodeLens.ai is now active! Pin it to your toolbar.

---

## How to Use

1. Navigate to any problem on [LeetCode](https://leetcode.com), [HackerRank](https://hackerrank.com), [Codeforces](https://codeforces.com), [CodeChef](https://codechef.com), [GeeksforGeeks](https://geeksforgeeks.org), or [AtCoder](https://atcoder.jp).
2. Open the CodeLens extension popup. The site and programming language will be auto-detected.
3. Click **Analyze Code**.
4. The extension extracts the code, submits it to your FastAPI server, and opens a new **Complexity Report** dashboard tab visualizing your code's growth curve!

---

## Running Backend Tests

Run the backend test suite using `pytest`:
```bash
cd backend
pytest tests/ -v
```
All tests mock the OpenAI API to run instantly without consuming credits.
