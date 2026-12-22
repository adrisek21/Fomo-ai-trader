FOMO AI TRADER — PAPER BUILD 0.2.0

This is a browser-based Progressive Web App (PWA) project, not a native iPad app.
The HTML file is the web page source; users should access the deployed website URL,
not open index.html in the Files app.

DEPLOY:
1. Upload the contents of this folder to a static host such as Netlify or Cloudflare Pages.
2. The published HTTPS URL opens the app in Safari.
3. On iPad: Safari > Share > Add to Home Screen.

PAPER FEATURES:
- Configurable virtual starting balance and session duration
- Simulated price stream (clearly labelled SIMULATED)
- Demo momentum signal and automatic virtual buy/sell
- Virtual balance, P/L, multiple, trade log, win rate
- Risk-size setting
- Responsive dark UI inspired by the supplied Fomo screenshot

IMPORTANT LIMITATIONS:
- No live market data/API is connected.
- The strategy is a demonstration heuristic, not a validated predictive model.
- No wallet is connected and no real transactions can occur.
- Before live trading, implement live data ingestion, historical storage, realistic
  fees/slippage/failed transaction modelling, walk-forward backtests, calibrated
  signal probabilities, hard risk limits, transaction signing, and security review.
