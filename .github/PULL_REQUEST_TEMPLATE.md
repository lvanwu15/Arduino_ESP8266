## 變更摘要
請簡述本次 Pull Request 的修改內容（例如：修正 ESP8266 AT 指令解析、調整 PHP Socket Client 逾時處理、補充文件）。

## 相關 Issue
Closes #

## 變更類型
- [ ] Arduino / ESP8266 韌體程式（`Socket_server/Socket_server.ino`）
- [ ] PHP Socket Client（`PHP/Socket_Client.php`）
- [ ] 文件或範本更新

## 硬體實測確認清單
- [ ] 已於實體 Arduino + ESP8266 裝置上實測 Wi-Fi 連線與 TCP Server 啟動正常。
- [ ] 已使用 `PHP/Socket_Client.php` 測試送出 `DmpPs` 指令（如 pin 10~13 HIGH/LOW 切換）皆正確動作。
- [ ] 已確認未提交真實的 Wi-Fi SSID、密碼或敏感內網 IP 位址。
- [ ] 若調整指令格式或腳位定義，已同步更新 `README.md` 與 `CHANGELOG.md` 說明。
