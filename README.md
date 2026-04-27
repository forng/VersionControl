# mlb-betting-ai

最後更新時間: 2026-03-18 14:59:27 +08:00

這是一個以 Python 撰寫的 MLB 棒球投注平台分析系統 MVP，目標是先建立一個容易閱讀、容易擴充的專案骨架。

目前版本包含：

- 透過公開 MLB API 抓取指定日期比賽資料
- 讀取主客隊與 probable pitchers
- 自動抓取 probable pitcher 的 ERA
- 透過 The Odds API 抓取 moneyline 賠率
- 用簡單 ERA 規則估算主隊勝率
- 計算主隊與客隊的 Expected Value（EV）
- 提供基本回測 placeholder
- 提供 SQLite schema 作為後續資料儲存基礎

## 重要提醒

- 免費 The Odds API 通常只提供目前與未來賽事的 odds
- 歷史 odds 資料通常需要付費方案
- 如果你拿過去日期測試，看到 `no odds events returned`，很可能不是程式錯，而是免費方案沒有提供那天的歷史盤口

## 專案結構

```text
mlb-betting-ai/
├── data/
│   ├── mlb_api.py
│   └── odds_api.py
├── models/
│   └── simple_model.py
├── utils/
│   └── ev.py
├── backtest/
│   └── backtest.py
├── database/
│   └── schema.sql
├── main.py
├── requirements.txt
└── README.md
```

## 安裝方式

建議先建立虛擬環境：

```bash
python -m venv .venv
```

Windows 啟用虛擬環境：

```bash
.venv\Scripts\activate
```

安裝套件：

```bash
pip install -r requirements.txt
```

## 設定 Odds API Key

本專案使用 [The Odds API](https://the-odds-api.com/sports-odds-data/mlb-odds.html) 抓取 MLB 賠率。

你可以用兩種方式設定：

方式 1：命令列暫時設定

Windows `cmd`：

```bash
set ODDS_API_KEY=你的_api_key
python main.py
```

Windows PowerShell：

```bash
$env:ODDS_API_KEY="你的_api_key"
python main.py
```

方式 2：在專案根目錄建立 `.env`

檔案位置：

```text
mlb-betting-ai/.env
```

內容格式：

```env
ODDS_API_KEY=你的_api_key
```

## 執行方式

進入專案資料夾後執行：

```bash
python main.py
```

程式會：

- 抓取今天的 MLB 比賽
- 讀取主客隊與先發投手
- 自動抓投手 ERA
- 嘗試抓取 Odds API 的 h2h 賠率
- 如果抓不到賠率，會清楚顯示 fallback 原因
- 計算勝率、EV、推薦與信心等級

## 回測 placeholder

你也可以先測試簡單的回測模組：

```bash
python backtest/backtest.py
```

## SQLite Schema

資料表定義放在：

```text
database/schema.sql
```

目前至少包含：

- `games`：儲存比賽基本資料
- `odds`：儲存主客隊賠率資料

## 後續可擴充方向

- 將每日抓到的 odds 自動存進 SQLite 或 CSV
- 自建歷史 odds 資料庫，用於 backtest
- 改進模型，加入打線、牛棚、主客場等因素
- 加入真實 historical backtest
- 建立 Web API 或簡易前端介面

這個版本的重點是先讓整體流程跑得起來，並且讓 Odds API 的問題可觀察、可診斷。
