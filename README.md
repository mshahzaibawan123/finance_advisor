# 🏦 Personal AI Financial Advisor

An interactive, AI-assisted personal finance tool built with **Gradio** and **Plotly**. It analyzes your income, expenses, debts, and investments, then produces a financial health score, risk assessment, debt repayment strategy, and an investment allocation recommendation — all through a rule-based inference engine with light probabilistic and NLP enhancements.

> ⚠️ **Disclaimer:** This is an educational/demo project. It does **not** provide licensed financial advice. The recommendations come from simple heuristics and rule-of-thumb formulas (e.g. the 50/30/20 rule, the 4% rule), not from a certified financial planner. Do not make real financial decisions based solely on this tool.

---

## ✨ Features

- **📋 Guided data entry** — input your age, risk tolerance, market outlook, income, monthly expenses, savings, emergency fund, up to 3 debts, and investment holdings.
- **🧠 Rule-based inference engine** — a forward-chaining engine evaluates 5 financial rules (budget deficit, low savings, high debt, low investment, insufficient emergency fund) and fires the relevant recommendations.
- **📊 Financial Health Score (0–100)** — a weighted score built from five factors: monthly surplus, emergency fund coverage, debt-to-income ratio, housing-cost ratio, and savings rate.
- **🎲 Probabilistic risk assessment** — a small Bayesian-style lookup table estimates a *debt risk* and *investment risk* probability based on income/expense levels and your age, risk tolerance, and market outlook.
- **💳 Debt repayment optimizer** — compares the **Avalanche** method (highest interest rate first) against the **Snowball** method (smallest balance first) and recommends whichever results in lower total interest.
- **📈 Investment allocation optimizer** — suggests a Stocks/Bonds/Cash split based on age and risk tolerance, then further adjusts it for market outlook and your debt-to-income ratio (e.g. more conservative if you're carrying high debt).
- **📊 Interactive visualizations** (Plotly):
  - Financial Health gauge/bar with Poor/Average/Good zones
  - Monthly Budget Overview (Income vs Expenses vs Surplus/Deficit)
  - Investment Allocation donut chart
- **🤖 AI Assistant tab** — ask a free-text question ("How can I pay off debt faster?"); a sentence-embedding model (`paraphrase-MiniLM-L6-v2`) classifies your question into an intent (debt management, investment, budgeting, retirement, or general) and returns tailored general guidance.

---

## 🖥️ How It Works

The app has three tabs:

| Tab | Purpose |
|---|---|
| **💰 Input Financial Data** | Enter your personal info, income, expenses, savings, debts, and investments |
| **📈 Analysis Results** | View your generated report, recommendations, and three interactive charts |
| **🤖 AI Financial Assistant** | Ask open-ended financial questions and get general (non-personalized) guidance |

### Under the hood

1. **`FinancialAdvisor`** is the main orchestrator. It calculates derived facts (total income, total expenses, debt-to-income ratio, savings rate, financial health score, etc.) from your raw inputs.
2. **`EnhancedInferenceEngine`** runs forward-chaining rules against your data, plus:
   - **`BayesianFinancialModel`** — a static conditional-probability lookup table for debt and investment risk.
   - **`FinancialSearchSpace`** — compares debt repayment strategies and computes a baseline investment allocation.
3. **`FinancialNLP`** encodes your free-text question with a sentence-transformer model and compares it (via cosine similarity) against example phrases for each intent category to classify what you're asking about.
4. Results are rendered as styled HTML cards plus three Plotly figures.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- pip

### Installation

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
pip install -r requirements.txt
```

If you don't have a `requirements.txt` yet, create one with:

```
gradio
plotly
numpy
sentence-transformers
scikit-learn
```

### Running the app

```bash
python finance_advisor.py
```

This launches a local Gradio web server (Gradio will print a local URL, typically `http://127.0.0.1:7860`, in the terminal — open it in your browser).

> **Note:** This project was originally developed in Google Colab. If running locally, make sure there's no leftover machine-specific path appended to `sys.path` (see [Known Issues](#-known-issues--limitations) below) — it's wrapped in a `try/except` so it won't crash on other machines, but it also won't do anything useful outside the original author's setup and can be safely deleted.

---

## 📂 Project Structure

This is currently a single-file project:

```
finance_advisor.py      # Entire app: NLP, inference engine, optimizer, Gradio UI
```

If you plan to expand it, consider splitting into modules, e.g.:

```
finance_advisor/
├── nlp.py            # FinancialNLP
├── risk_model.py      # BayesianFinancialModel
├── optimizer.py        # FinancialSearchSpace
├── engine.py          # EnhancedInferenceEngine
├── advisor.py          # FinancialAdvisor
├── visualizations.py     # Plotly chart builders
└── app.py            # Gradio interface
```

---

## 🧮 How the Financial Health Score Is Calculated

The score (0–100) is a weighted sum of five components:

| Factor | Max Points | Logic |
|---|---|---|
| Monthly surplus | 25 | Higher surplus relative to income → higher score |
| Emergency fund | 20 | Scored against a 6-month expense target |
| Debt-to-income ratio | 20 | Best at or below a 0.36 ratio |
| Housing cost ratio | 15 | Best at or below 28% of income |
| Savings rate | 20 | Maxed out at a 20% savings rate |

---

## 🛣️ Roadmap / Ideas for Contribution

- [ ] Connect the AI Assistant tab to the user's actual entered financial data instead of giving generic intent-based responses
- [ ] Persist user data between sessions (currently everything resets on reload)
- [ ] Support more than 3 debts dynamically instead of fixed hidden rows
- [ ] Add unit tests for the inference engine and optimizers
- [ ] Replace the static Bayesian lookup tables with a more rigorous model or configurable parameters
- [ ] Add authentication/multi-user support if deploying publicly

Contributions welcome! Feel free to open an issue or PR.

---

## ⚠️ Known Issues & Limitations

- **Hardcoded local path:** The script appends a Windows-specific path (`C:\Users\...\Scripts`) to `sys.path` at the top. It's safely wrapped in a `try/except`, but should be removed for a clean public release.
- **Investment allocation key mismatch:** The display logic in `analyze_finances` looks for `results['optimization']['investment_allocation']`, but the analysis pipeline actually stores the engine's computed allocation under `results['optimization']['investment']`. As a result, the displayed allocation may fall back to a separately-computed default rather than reflecting the dynamic, debt-adjusted allocation the inference engine actually produced. Worth fixing if you want the "Investment Allocation" card to match the donut chart.
- **Broad exception handling:** Many methods use bare `except:` blocks that silently fall back to default values. This keeps the demo from crashing but can hide real bugs during development — consider logging caught exceptions.
- **AI Assistant is not personalized:** Despite being in the same app, the AI Assistant tab's responses (`get_ai_response`) are intent-based templates and don't use the financial data entered in the Input tab.
- **Static risk model:** The Bayesian-style risk tables are fixed lookup values, not a learned or dynamically calibrated model — treat the risk percentages as illustrative, not statistically rigorous.
- **No persistence:** All data lives only in the current session; closing the browser tab loses your inputs.

---

## 🛠️ Built With

- [Gradio](https://www.gradio.app/) — web UI framework
- [Plotly](https://plotly.com/python/) — interactive charts
- [Sentence-Transformers](https://www.sbert.net/) — semantic intent detection (`paraphrase-MiniLM-L6-v2`)
- [scikit-learn](https://scikit-learn.org/) — cosine similarity for intent matching
- [NumPy](https://numpy.org/)

---

## 📄 License

Add a license of your choice (e.g. [MIT](https://choosealicense.com/licenses/mit/)) so others know how they can use your code. If you're not sure which one, MIT is a common, permissive default for personal/demo projects.

---

## 🙋 Author

Built by [Your Name] — feel free to connect or open an issue with questions or suggestions.
