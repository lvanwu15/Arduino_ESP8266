# 貢獻指南（Contributing Guide）

感謝您對 `Arduino_ESP8266` 專案的關注與參與！本專案透過 Arduino 搭配 ESP8266 Wi-Fi 模組（AT 韌體模式）建立 TCP Socket Server，並由 PHP Socket Client 進行遠端控制與通訊測試。

## 開發與硬體測試環境準備

1. **硬體接線與 ESP8266 AT 韌體確認**：
   - 使用 Arduino（預設腳位透過 `SoftwareSerial` 連接 ESP8266，請對照 `Socket_server/Socket_server.ino` 內定義之 RX/TX 腳位與鮑率）。
   - 確認 ESP8266 已燒錄穩定的 AT 指令韌體，且供電電流充足（建議使用獨立 3.3V 穩壓電源並共地，避免直接使用 Arduino 3.3V 腳位導致模組重啟）。
   - 將繼電器或感測器接線至對應腳位，並先透過 Arduino Serial Monitor 確認 AT 初始化指令（如 `AT+CWJAP`、`AT+CIPMUX=1`、`AT+CIPSERVER`）皆回應 `OK`。

2. **PHP Socket Client 測試環境**：
   - 安裝支援 `sockets` 擴充套件之 PHP 環境（確認 `php.ini` 已啟用 `extension=sockets`）。
   - 確認執行 PHP 的主機與 ESP8266 位於同一區域網路（LAN），並更新 `PHP/Socket_Client.php` 內的目標 IP 位址與連接埠。
   - 透過終端機執行或本機網頁伺服器進行指令收發與實機反應測試。

## 如何回報問題或提交修改

1. **Issue 回報**：請先確認是否已有相關 Issue，並附上硬體型號、ESP8266 AT 韌體版本、PHP 版本與序列埠除錯輸出（請遮蔽真實 Wi-Fi SSID 與密碼）。
2. **Pull Request 流程**：
   - Fork 本儲存庫並從 `master` 分支建立您的功能或修正分支。
   - 修改 `Socket_server/Socket_server.ino` 或 `PHP/Socket_Client.php` 時，請維持清晰的繁體中文或英文註解，並勿將個人 Wi-Fi 名稱、密碼或內網固定 IP 直接提交進版控。
   - 提交 PR 前請先於實體硬體完成連線、斷線重連與指令控制測試。
   - 填寫 PR 範本中的變更摘要與實測檢查清單後送出審查。
