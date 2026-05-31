# Gold Analysis v4 — XAUUSD Price Action Analysis System

<p align="center">
  <strong>Al Brooks Methodology</strong> · MT5 Data · Algorithmic Structure Extraction · LLM Narrative · Streamlit Dashboard
</p>

---

## What Is This?

A comprehensive **XAUUSD (Gold) price action analysis system** built on the [Al Brooks](https://www.brookspriceaction.com/) methodology. It combines:

1. **Real-time MT5 data acquisition** — Fetches M5/M15/H1/H4 candle data from MetaTrader 5
2. **Algorithmic structure extraction** — Pure Python detection of swing points, price zones, market maker traps, SR flips, trend maturity
3. **Agent-driven LLM narrative** — An AI agent reads the algorithmic context and generates structured market analysis
4. **Streamlit financial dashboard** — "Liquid Metal" dark-theme terminal rendering with real-time charts and narratives

No external LLM API key required — the agent uses its own model.

---

## Screenshots

> The dashboard features a dark financial terminal aesthetic with glass-morphism cards, neon accents, and real-time K-line charts.

```
┌─────────────────────────────────────────────────────────────┐
│  ◈ XAUUSD M5 │ $4,712.35 ▲+0.42% │ ATR: 8.2 │ 🟢 在线   │
├──────────┬──────────────────────────────────────────────────┤
│ 周期方向  │  M5 ▲  M15 ▲  H1 ►  H4 ▼                      │
│ 分析天数  │  [1] [2] [3✓] [5] [7]                          │
│ 自动刷新  │  [✓] 15分钟                                      │
├──────────┴──────────────────────────────────────────────────┤
│                                                         │
│  ╔═══════════════════════════════════════════════════╗   │
│  ║  K线走势图 (Plotly)                                ║   │
│  ║  ~~~price~~~║zone1║~~~~~~~║zone2║~~~~~~~~~~~~       ║   │
│  ╚═══════════════════════════════════════════════════╝   │
│                                                         │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │ 市场结构: 上升趋势 │  │ 趋势阶段: 中期    │              │
│  │ HH ✓ HL ✓      │  │ 回撤 42% 正常     │              │
│  └─────────────────┘  └─────────────────┘              │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │ 关键价位                                        │   │
│  │ 4725.0-4730.0 │ resistance │ 强 │ 3 touches     │   │
│  │ 4695.0-4700.0 │ support    │ 强 │ 5 touches     │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │ AI 市场解读                                      │   │
│  │ > 市场结构分析: 当前处于上升趋势中期...            │   │
│  │ > 关键价位研判: 4725 阻力位多次测试...           │   │
│  │ > 交易参考: 多头方向，入场 4700...               │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## Features

- **9-Section Dashboard**: Price ticker, multi-timeframe display, K-line chart, daily summaries, market structure, key zones, trading signals, trade reference, AI narratives
- **Algorithm-Only Mode**: Full analysis without any LLM — pure Python price action detection
- **Agent-Driven Architecture**: The LLM reasoning step is handled by an external AI agent (Claude Code, etc.) that reads prepared prompts and outputs structured JSON
- **Offline Mode**: Auto-falls back to bundled sample data when MT5 is unavailable
- **Auto-Refresh**: Configurable 10m/15m/30m/1h/4h dashboard refresh
- **Multi-Timeframe**: M5, M15, H1, H4 direction detection
- **7 Brooks Reference Modules**: Market structure, breakouts, MM traps, SR flips, measured moves, trend maturity, reversal signals

---

## Architecture

```
MT5 Terminal (M5 data)
       │
       ▼
data_fetcher.py          → pandas DataFrame
       │
       ▼
price_action_analyzer.py → Algorithmic Analysis (swings, zones, traps, trends)
       │
       ▼
llm_analyzer.py          → Builds system_prompt + user_prompt (no API call)
       │
       ▼
  ┌─────────────────┐
  │  AI Agent       │  → Reads prompts, generates JSON analysis
  │  (Claude Code)  │
  └────────┬────────┘
           │
           ▼
llm_analyzer.py          → parse_response() → GoldAnalysis dataclass
       │
       ▼
dashboard.py             → Streamlit "Liquid Metal" dashboard
```

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Python** | 3.10 or higher |
| **MetaTrader 5** | Optional — required for live data; system falls back to bundled CSV sample data if unavailable |
| **Operating System** | Windows required for MT5 integration; Linux/macOS supported for offline/agent-only usage |
| **LLM API Key** | **Not required** — the agent uses its own model |

---

## Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/enhk2728-ui/gold-analysis-v4.git
cd gold-analysis-v4

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate    # Linux/macOS
# venv\Scripts\activate     # Windows

# Install dependencies
pip install -r assets/requirements.txt
```

### 2. Configure (Optional)

Copy the example environment file and customize:

```bash
cp assets/.env.example .env
```

Edit `.env` as needed — most defaults work out of the box:

| Variable | Default | Description |
|----------|---------|-------------|
| `GOLD_MT5_SYMBOL` | `XAUUSD` | Trading symbol (change if your broker uses a suffix) |
| `GOLD_LOOKBACK_DAYS` | `3` | Days of M5 data to analyze |
| `GOLD_CACHE_STALE_SECONDS` | `300` | Data cache TTL in seconds |
| `GOLD_KNOWLEDGE_DIR` | `references/` | Path to Al Brooks reference files |

### 3a. Offline Demo (No MT5, No LLM)

Launch the dashboard directly — it auto-loads bundled sample data and runs algorithm-only analysis:

```bash
streamlit run scripts/dashboard.py
# Open http://localhost:8501 in your browser
```

### 3b. Live Analysis with MT5

Make sure MetaTrader 5 is running with an XAUUSD M5 chart open, then:

```bash
streamlit run scripts/dashboard.py
```

The dashboard will connect to MT5, fetch live data, and display real-time analysis.

### 3c. Full Pipeline with AI Agent

The recommended workflow for complete analysis (algorithm + LLM narrative):

**Step 1 — Start the dashboard:**

```bash
streamlit run scripts/dashboard.py
```

The dashboard runs the loading pipeline (connect → fetch → algorithmic analysis), displays partial results, and saves prompts to `prompts/system_prompt.md` and `prompts/user_prompt.md`.

**Step 2 — AI Agent reads prompts and generates analysis:**

The agent (Claude Code or any LLM agent) reads the two prompt files and generates a JSON analysis following the schema in `scripts/schema.py`. It then saves the result to `analysis_result.json`.

**Step 3 — Dashboard auto-detects and renders full display:**

The dashboard watches for `analysis_result.json` and automatically renders the complete 9-section dashboard with AI narratives.

---

## CLI Usage

```bash
# Algorithm-only analysis (print to stdout, no MT5 needed if sample_data.csv exists)
python scripts/analysis_engine.py --days 3 --skip-agent --print

# Generate prompts for agent consumption
python scripts/analysis_engine.py --days 3 --prompts-only

# Full help
python scripts/analysis_engine.py --help

# Standalone price action analysis on any CSV file
python scripts/price_action_analyzer.py your_data.csv
```

---

## Project Structure

```
gold-analysis-v4/
├── SKILL.md                          # Skill definition & full technical docs
├── assets/
│   ├── .env.example                  # Configuration template
│   ├── requirements.txt               # Python dependencies
│   └── sample_data.csv               # Offline demo data (~900 M5 bars)
├── scripts/
│   ├── __init__.py                   # sys.path init + .env auto-loading
│   ├── config.py                     # Global configuration & env vars
│   ├── schema.py                     # 10 dataclasses — JSON contract
│   ├── data_fetcher.py               # MT5 data retrieval & caching
│   ├── price_action_analyzer.py      # Pure algorithm: swings, zones, traps
│   ├── llm_analyzer.py              # build_prompt() + parse_response()
│   ├── analysis_engine.py           # Orchestration: fetch → algo → finalize
│   ├── dashboard.py                  # Streamlit dashboard (18 render functions)
│   └── dashboard_styles.py           # "Liquid Metal" CSS theme
├── prompts/
│   ├── system_prompt.md              # (generated) Brooks refs + JSON schema
│   └── user_prompt.md                # (generated) OHLCV + algo context
├── references/
│   ├── 01-market-structure.md        # HH/HL/LL/LH framework
│   ├── 02-breakouts.md               # Strong/weak/failed breakouts
│   ├── 03-mm-traps.md                # Fake breakouts, weak retracements
│   ├── 04-sr-flips.md                # Support/resistance flips
│   ├── 05-measured-moves.md          # Target projection methods
│   ├── 06-trend-maturity.md          # Three-stage trend lifecycle
│   └── 07-key-reversal-signals.md    # Reversal signal hierarchy
└── evals/
    ├── conftest.py                   # Test fixtures
    ├── test_data_fetcher.py          # DataFetcher tests
    └── test_llm_analyzer.py          # Prompt builder & parser tests
```

---

## Al Brooks Methodology

This system implements seven core concepts from Al Brooks' price action methodology:

| Module | Key Concept |
|--------|-------------|
| Market Structure | HH+HL = uptrend, LL+LH = downtrend, mixed = range/transition |
| Breakouts | "Always assume a breakout will fail unless it shows strength" |
| MM Traps | Identify trapped traders — fake breakouts, weak retracements, triple tests |
| SR Flips | Old support becomes new resistance (and vice versa) |
| Measured Moves | Project spike/range/wedge dimensions for target levels |
| Trend Maturity | Early (shallow pullbacks) → Mid (deeper) → Late (climax) |
| Reversal Signals | Climax > wedge > double top/bottom > doji; wait for confirmation |

---

## Configuration Tutorial

### Setting Up MetaTrader 5 (Optional, for Live Data)

1. **Install MT5** — Download from [MetaTrader 5](https://www.metatrader5.com/)
2. **Open XAUUSD chart** — In MT5, open a XAUUSD M5 chart
3. **Keep MT5 running** — The Python script connects to MT5 via its COM/IPC interface
4. **Symbol suffix** — Some brokers use suffixes like `XAUUSD.m`, `XAUUSD.i`, or `GOLD`. The `DataFetcher` auto-searches for variants, but you can set `GOLD_MT5_SYMBOL` in `.env` to match your broker

> **If MT5 is not available**, the system automatically loads `assets/sample_data.csv` for offline demo analysis. No configuration needed.

### Setting Up the AI Agent (Optional, for LLM Narratives)

The system uses an **agent-driven** architecture — the LLM reasoning step is performed by an external AI agent, not by the Python code itself. This means:

- **No API key configuration** in `.env` — the agent manages its own credentials
- **Compatible with any LLM agent** — Claude Code, GPT-based agents, or any system that can read files and output JSON
- **The contract is simple**: Read `prompts/system_prompt.md` and `prompts/user_prompt.md`, output JSON matching `schema.py`

To use with **Claude Code** (recommended):
1. Start the dashboard: `streamlit run scripts/dashboard.py`
2. In another terminal, point Claude Code to the `prompts/` directory
3. Claude reads the prompts, generates analysis, and saves `analysis_result.json`
4. Dashboard auto-detects and renders

### Environment Variables Reference

```bash
# Copy and edit
cp assets/.env.example .env

# Key variables (all optional — defaults work out of the box)
GOLD_MT5_SYMBOL=XAUUSD           # Trading symbol
GOLD_LOOKBACK_DAYS=3             # Days of M5 data
GOLD_CACHE_STALE_SECONDS=300     # Cache TTL (seconds)
GOLD_KNOWLEDGE_DIR=references/   # Brooks reference files path
```

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| MT5 not connecting | MT5 terminal not running | Auto-fallback to `sample_data.csv`. Start MT5 for live data. |
| Insufficient data (<30 bars) | XAUUSD M5 chart not opened in MT5 | Open XAUUSD M5 chart, wait for bars to load |
| Import errors | Running from wrong directory | Always run from the project root directory |
| Dashboard won't start | Port 8501 in use | `lsof -i :8501` to check, kill the process |
| Fonts not loading | No internet / CDN blocked | Fonts load from Google Fonts CDN; install locally for offline use |
| Agent parse failure | JSON output doesn't match schema | Ensure output matches `LLM_OUTPUT_SCHEMA` in `scripts/schema.py` |

---

## Running Tests

```bash
# Run all tests
python -m pytest evals/

# Run specific test
python -m pytest evals/test_data_fetcher.py -v
python -m pytest evals/test_llm_analyzer.py -v
```

---

## Tech Stack

- **Python 3.10+** — Core language
- **MetaTrader5** — Live market data
- **pandas / numpy** — Data processing
- **Streamlit** — Web dashboard framework
- **Plotly** — Interactive K-line charts
- **Claude Code (Agent)** — LLM reasoning (uses agent's own model, no API key needed)

---

## License

This project is for educational and research purposes. Al Brooks methodology concepts are referenced for analysis; see original publications for detailed theory.

---

## Author

Built as a WorkBuddy AI skill — integrating MT5 data acquisition, algorithmic price action extraction, agent-driven LLM reasoning, and Streamlit visualization into a single analysis pipeline.
