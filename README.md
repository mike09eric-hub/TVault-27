# TVault 27

TVault 27 is a private, mobile-first trading journal and performance workspace. The interface is a self-contained HTML app shared by the browser preview and the Android WebView build.

## Features

- Overview dashboard with realised P&L, win rate, average R, profit factor and equity progression
- Trade journal for Forex, Crypto, Commodities, Indices and Stocks
- Trade thesis, entry/stop/target, planned reward-to-risk, realised P&L and actual R
- SMC/QMR strategy checklist, execution score, discipline score and psychology notes
- Chart screenshots attached to individual trades
- Trading calendar, setup/session breakdowns and performance analytics
- Weekly trade reviews, reading shelf and risk calculator
- JSON backup/restore and CSV export

## Data and privacy

Trade records, chart screenshots, reviews and reading progress are stored locally in the browser or Android app storage. There is no Supabase, Render, cloud database, broker integration, automatic cloud sync or order execution. Export a backup before clearing browser data, changing phones or uninstalling the Android app.

## Web preview

The web preview is published through GitHub Pages by the workflow at `.github/workflows/deploy-preview.yml`.

**One-time GitHub Pages setup:** open [Repository Settings → Pages](https://github.com/mike09eric-hub/TVault-27/settings/pages), set **Build and deployment → Source** to **GitHub Actions**, and save. Then open the [Publish TVault 27 Preview workflow](https://github.com/mike09eric-hub/TVault-27/actions/workflows/deploy-preview.yml) and rerun the latest run. The project site URL is:

`https://mike09eric-hub.github.io/TVault-27/`

## Android app

Every push to `main` starts the **Build TVault 27 APK** workflow. After a successful run, open the [Android APK workflow](https://github.com/mike09eric-hub/TVault-27/actions/workflows/build-apk.yml), open the latest successful run and download the artifact named **TVault-27-Android-APK**. Install the APK on Android after reviewing Android's install-from-this-source prompt.

## Scope

TVault 27 is a journaling and analytics tool. It does not connect to MT5 or other brokers, place orders, provide investment advice or sync records between devices.
