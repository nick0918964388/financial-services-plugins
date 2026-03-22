---
name: tw-etf
description: 查詢台灣 ETF 報價、持倉分析、績效比較
usage: /tw-etf [ETF代號或 "portfolio"]
examples:
  - /tw-etf 00631L
  - /tw-etf portfolio
  - /tw-etf 00965 00738U --compare
---

# /tw-etf 命令

根據輸入決定分析類型：

## 單一 ETF 查詢
當輸入為單一 ETF 代號時：
1. 透過 TWSE MCP 查詢即時報價
2. 拉取近 3 個月走勢
3. 計算技術指標和籌碼面
4. 輸出結構化分析報告

## 投資組合總覽 (portfolio)
當輸入為 "portfolio" 時，分析預設持倉：
- 00631L: 29,000 股（元大台灣50正2）
- 00965: 201,000 股（元大全球航太）
- 00738U: 1,000 股（元大白銀）
- 00708L: 2,000 股（元大黃金正2）

計算：
1. 各 ETF 即時市值
2. 組合總市值和配置比例
3. 各 ETF 漲跌和損益
4. 整體組合報酬率

## ETF 比較 (--compare)
當輸入多個 ETF 且帶 --compare 時：
1. 並列比較報價和技術指標
2. 計算相關性
3. 績效比較（1M / 3M / 6M / 1Y）
