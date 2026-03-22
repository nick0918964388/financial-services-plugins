---
name: tw-futures
description: 台指期策略監控、損益計算、信號檢查
usage: /tw-futures [status|signal|rollover]
examples:
  - /tw-futures status
  - /tw-futures signal
  - /tw-futures rollover
---

# /tw-futures 命令

## status — 持倉狀態
顯示當前期貨持倉的即時損益：
1. 查詢台指期/小台指即時報價
2. 計算未實現損益
3. 顯示保證金維持率

## signal — 策略信號檢查
依照折衷版三大規則檢查：
1. 加碼信號：累積獲利 ≥ 50 萬？
2. 停損信號：跌破歷史高點 30%？
3. 進場信號：從最低點反彈 20%？
4. 輸出信號燈（🟢🟡🔴）

## rollover — 轉倉提醒
1. 查詢近月合約到期日
2. 計算距結算日天數
3. 查詢近遠月價差
4. 建議轉倉時機
