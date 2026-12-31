# 2027 Personal OS — Life Tracker + Trading Journal

Two independent workspaces in one Vercel-ready static web app.

## Included
- **Life Tracker:** monthly habit matrix, editable habit list, daily check-ins, monthly completion, weekly consistency chart, top habits, daily reflection, CSV export.
- **Trading Journal:** manual simulated-trade logging, Futures/CFD/Crypto/Perps/Stocks/Forex categories, closed/open status, P&L, win rate, profit factor, cumulative result chart, January daily calendar, review notes, trade history, CSV export.
- Responsive desktop/mobile layout. Data persists in the browser using localStorage.

## Deploy to Vercel
1. Extract this folder.
2. Push the folder to a GitHub repository.
3. In Vercel choose **Add New → Project**, import the repository.
4. Framework preset: **Other**. Build command: leave empty. Output directory: `.` (or leave default if Vercel detects the static site).
5. Deploy.

You can also deploy the folder using Vercel CLI: `vercel`.

## Notes
- The two workspaces are reached from the left navigation.
- Data is stored locally in the browser where you use the app. It does not sync between devices or browsers and is not backed up to a server. Export CSV regularly if you want a backup.
- The trading journal is a manual educational paper-trading log. It does not connect to brokers, place orders, provide signals, or fetch live prices.
