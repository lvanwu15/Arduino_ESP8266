# 安全性政策（Security Policy）

## 區域網路（LAN）Socket 通訊安全注意事項

本專案之 `Socket_server/Socket_server.ino` 與 `PHP/Socket_Client.php` 採用原始 TCP Socket 進行裝置控制通訊，預設設計用於**受信任的區域網路（LAN）實驗與學習環境**。使用與部署時請務必注意以下風險：

1. **切勿直接暴露於公網（Public Internet）**：
   - 原始 TCP Socket 通訊未內建 TLS 加密或強身分驗證機制。
   - 請勿透過路由器 Port Forwarding 將 ESP8266 的 TCP Socket 連接埠直接對外網開放。若需遠端存取，請務必透過 VPN、SSH Tunnel 或受驗證保護的內網閘道器進行隔離。

2. **繼電器與硬體控制安全**：
   - 若繼電器或輸出腳位連接高壓交流電（AC）或大功率負載，請嚴格遵守電氣隔離與絕緣規範，並考量斷線、ESP8266 異常重啟或異常封包觸發時的預設安全狀態（Fail-safe）。

3. **敏感資訊保護**：
   - 提交程式碼、Issue 或截圖前，請務必移除 Wi-Fi SSID、密碼、真實內網/公網 IP 與任何測試憑證。

## 安全漏洞回報

若您發現專案程式碼或建議設定中存在潛在安全風險（例如緩衝區溢位風險、指令注入或 PHP Socket 處理漏洞），請依下列方式回報：

- 請於本儲存庫建立 GitHub Issue（若涉及高風險可利用細節，請先簡述問題類型並透過 GitHub 帳號頁面聯繫維護者 `@lvanwu15` 進行私下溝通）。
- 我們將於收到通知後儘速檢視與修正。
