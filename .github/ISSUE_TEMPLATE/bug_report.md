---
name: 問題回報（Bug Report）
about: 回報 Arduino / ESP8266 Socket Server 或 PHP Socket Client 的連線與控制問題
title: "[Bug] "
labels: bug
assignees: ''
---

## 問題描述
請簡潔清楚地說明遇到的問題（例如 ESP8266 無法連上 Wi-Fi、Socket 斷線、PHP 送出 `DmpPs` 指令後繼電器無反應等）。

## 硬體與軟體環境
- **Arduino 型號**：例如 Arduino Uno / Mega
- **ESP8266 模組與 AT 韌體版本**：（請填寫 `AT+GMR` 回應版本）
- **ESP8266 供電方式**：獨立 3.3V 電源 / 其他
- **PHP 版本與執行環境**：例如 PHP 8.x CLI / Apache（請確認已啟用 `sockets` 擴充套件）

## 連線與指令錯誤訊息
請貼上 Arduino Serial Monitor 輸出或 PHP 錯誤訊息（**請務必遮蔽真實 Wi-Fi SSID、密碼與敏感 IP**）：

```
在此貼上紀錄...
```

## 重現步驟
1. 燒錄 `Socket_server/Socket_server.ino` 並設定 SSID / PASSWORD / `SERVER_PORT`
2. 執行 `php PHP/Socket_Client.php` 或透過 URL 傳入 `?pin=...`
3. 觀察到的錯誤或非預期行為...

## 預期行為
請說明預期應該出現的連線回應與腳位動作。
