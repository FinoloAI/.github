# 🌐 Welcome to FinoloAI

🚀 **Understand the risk in your portfolio, with quantitative models you can inspect.**

Finolo AI is an open-source portfolio risk analytics platform for Indian investors. It connects to a user's
Groww account (read-only) and measures their holdings with market beta, GARCH(1,1) volatility and
LSTM-based volatility models. It also offers a screener the user drives and a Strategy Lab that replays the
models on past markets.

---

## 🧠 What Finolo does

- 📊 **Portfolio risk analytics**: beta, realised and GARCH volatility, Sharpe ratio, max drawdown, per-holding risk share, correlation heatmap and sector mix, compared with NIFTY 50
- 🔍 **User-driven screener**: filter NIFTY 50 stocks by historical risk and return, with your own filters and sort order
- 🧪 **Strategy Lab**: fit the Beta / GARCH / LSTM models on a past window (e.g. the 2022 bear phase) and measure what each selection rule actually returned next
- 📚 **Transparent methodology**: every metric is documented and the research code is public

> ⚖️ Finolo is an educational analytics tool. It is **not** registered with SEBI as an investment adviser or
> research analyst and does not give buy/sell/hold recommendations, ratings or price forecasts.
> Market-wide data is delayed as SEBI requires for educational content.

---

## 📦 Repositories

| Repo | What's inside |
|---|---|
| [**finoloai-ml**](https://github.com/FinoloAI/finoloai-ml) | `finolo-engine`: beta, GARCH, LSTM volatility, portfolio analytics, screener and backtests, plus the original research scripts and data |
| [**finoloai-app**](https://github.com/FinoloAI/finoloai-app) | FastAPI backend: accounts, Groww integration (encrypted credentials), analytics API, background worker |
| [**finoloai-dashboard**](https://github.com/FinoloAI/finoloai-dashboard) | Next.js web app: portfolio risk dashboard, screener, Strategy Lab, methodology |
| [**finoloai-infra**](https://github.com/FinoloAI/finoloai-infra) | Docker Compose, Caddy (HTTPS), deploy and backup scripts, CI/CD |

---

## 🛠️ Tech stack

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind CSS v4, Recharts
- **Backend**: Python 3.12, FastAPI, SQLAlchemy, Alembic, PostgreSQL
- **Models**: NumPy, pandas, statsmodels-style OLS, `arch` (GARCH), scikit-learn, TensorFlow/Keras (LSTM)
- **Data**: Groww Trade API (holdings), Yahoo Finance (prices)
- **DevOps**: Docker, GitHub Actions, GitHub Container Registry, Caddy

---

## 🤝 Get involved

We welcome developers, data scientists and fintech enthusiasts!

- 🐛 Report bugs with an issue in the relevant repo
- 🔐 Report security issues privately (see [SECURITY.md](https://github.com/FinoloAI/.github/blob/main/SECURITY.md))
- 📥 Open pull requests (see [CONTRIBUTING.md](https://github.com/FinoloAI/.github/blob/main/CONTRIBUTING.md))
- 🌟 Star the repos you find useful

---

## 📜 License

All code is released under the MIT License (see each repository's `LICENSE`), unless noted otherwise.

### 🚀 Let's make investing more transparent, together.
