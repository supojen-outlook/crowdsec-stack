# CrowdSec Security Engine Ansible Role

一個用於自動化安裝和配置 CrowdSec 安全引擎的 Ansible 角色，提供入侵檢測和防護功能。

## 這個角色在做什麼？

本角色會自動完成以下工作：

1. **安裝 CrowdSec 安全引擎**
   - 從官方倉庫下載並安裝最新版本
   - 配置基本的安全引擎設定

2. **安裝安全 Collections**
   - **必要 Collections** (總是安裝)：
     - `crowdsecurity/linux` - Linux 系統防護
     - `crowdsecurity/sshd` - SSH 服務防護
   - **可選 Collections** (根據變數控制)：
     - `crowdsecurity/nginx` - Web 伺服器攻擊檢測
     - `crowdsecurity/postgresql` - PostgreSQL 資料庫暴力破解防護
     - `crowdsecurity/whitelist-good-bots` - 白名單好機器人

3. **配置防火牆 Bouncer**
   - 安裝 `crowdsec-firewall-bouncer-nftables`
   - 啟動並配置 nftables 服務
   - 自動阻擋惡意 IP

4. **日誌監控配置**
   - 根據安裝的 collections 動態配置 `/etc/crowdsec/acquis.yaml`
   - 監控對應的服務日誌檔案

5. **服務管理**
   - 自動啟動並啟用所有必要服務
   - 包含錯誤處理和失敗回報

## 系統需求

- Ansible 2.9+
- Ubuntu 20.04+ / Debian 11+ / RHEL 8+
- 具有 sudo 權限的用戶

## 可用參數

### Collections 安裝控制

| 參數名稱 | 預設值 | 描述 |
|-----------|--------|------|
| `crowdsec_install_collections.nginx` | `true` | 是否安裝 nginx collection (Web 伺服器防護) |
| `crowdsec_install_collections.postgresql` | `false` | 是否安裝 postgresql collection (資料庫防護) |
| `crowdsec_install_collections.whitelist_good_actors` | `false` | 是否安裝 whitelist-good-actors collection (白名單好機器人) |

**必要 Collections** (無法關閉)：
- `crowdsecurity/linux` - Linux 系統日誌分析
- `crowdsecurity/sshd` - SSH 服務攻擊檢測

### 通知功能配置

| 參數名稱 | 預設值 | 描述 |
|-----------|--------|------|
| `crowdsec_install_notifications.discord` | `false` | 是否啟用 Discord 通知 |
| `crowdsec_install_notifications.telegram` | `false` | 是否啟用 Telegram 通知 |
| `crowdsec_install_notifications.file` | `false` | 是否啟用檔案通知 |
| `crowdsec_discord_webhook_url` | `""` | Discord Webhook URL (建議使用 Ansible Vault) |
| `crowdsec_telegram_bot_token` | `""` | Telegram Bot Token (建議使用 Ansible Vault) |
| `crowdsec_telegram_chat_id` | `""` | Telegram Chat ID (建議使用 Ansible Vault) |
| `crowdsec_file_log_path` | `"/var/log/crowdsec_alerts.json"` | 檔案通知儲存路徑 |

## 使用範例

### 基本安裝 (僅 nginx + 必要 collections)

```yaml
- hosts: servers
  roles:
    - crowdsec_stack
```

### 完整安裝 (包含 PostgreSQL 和好機器人白名單)

```yaml
- hosts: servers
  vars:
    crowdsec_install_collections:
      nginx: true
      postgresql: true
      whitelist_good_actors: true
  roles:
    - crowdsec_stack
```

### 僅系統防護 (不安裝 nginx)

```yaml
- hosts: servers
  vars:
    crowdsec_install_collections:
      nginx: false
      postgresql: false
      whitelist_good_actors: false
  roles:
    - crowdsec_stack
```

### Web 伺服器 + 資料庫防護

```yaml
- hosts: web_servers
  vars:
    crowdsec_install_collections:
      nginx: true
      postgresql: true
      whitelist_good_actors: false
  roles:
    - crowdsec_stack
```

### 完整通知配置 (Discord + Telegram + File)

```yaml
- hosts: servers
  vars:
    crowdsec_install_collections:
      nginx: true
      postgresql: true
      whitelist_good_actors: true
    crowdsec_install_notifications:
      discord: true
      telegram: true
      file: true
    # 通知配置參數 (建議使用 Ansible Vault)
    crowdsec_discord_webhook_url: "{{ vault_discord_webhook_url }}"
    crowdsec_telegram_bot_token: "{{ vault_telegram_bot_token }}"
    crowdsec_telegram_chat_id: "{{ vault_telegram_chat_id }}"
    crowdsec_file_log_path: "/var/log/crowdsec_alerts.json"
  roles:
    - crowdsec_stack
```

### 僅 Discord 通知

```yaml
- hosts: servers
  vars:
    crowdsec_install_collections:
      nginx: true
    crowdsec_install_notifications:
      discord: true
      telegram: false
      file: false
    crowdsec_discord_webhook_url: "{{ vault_discord_webhook_url }}"
  roles:
    - crowdsec_stack
```

## 日誌監控配置

Role 會根據安裝的 collections 自動配置日誌監控：

- **Nginx** (如果安裝 nginx collection)：
  - 監控：`/var/log/nginx/*.log`
  - 類型：`nginx`

- **系統日誌** (總是監控)：
  - 監控：`/var/log/auth.log`, `/var/log/syslog`
  - 類型：`syslog`

- **PostgreSQL** (如果安裝 postgresql collection)：
  - 監控：`/var/log/pgsql/*.log`
  - 類型：`postgres`

## 安裝的服務

安裝完成後會啟動以下服務：

| 服務名稱 | 描述 | 狀態 |
|---------|------|------|
| crowdsec | CrowdSec 安全引擎 | 啟動並開機執行 |
| crowdsec-firewall-bouncer | nftables 防火牆阻擋器 | 啟動並開機執行 |
| nftables | 網路過濾框架 | 啟動並開機執行 |

## CrowdSec 互動指南

與 CrowdSec 互動主要透過其強大的命令行工具 **`cscli`** (CrowdSec Command Line Interface)。你可以把它想像成伺服器的「安全儀表板」。

以下是你在日常維運中，最常使用的互動指令與情境：

### 1. 監看：誰被封鎖了？
這是你最常跑的指令，用來確認目前的戰果。

```bash
# 查看目前的封鎖清單
sudo cscli decisions list
```
這會列出目前所有正在生效的 Ban（包含來源 IP、原因、剩餘時間）。

```bash
# 查看歷史告警資訊
sudo cscli alerts list
```
這會顯示過去所有的攻擊行為紀錄，即使封鎖時間已經結束。

### 2. 管理：手動「救人」或「抓人」
有時候你會誤封自己，或者想手動封鎖某個可疑分子。

```bash
# 解除封鎖 (救回自己)
sudo cscli decisions delete --ip 1.2.3.4
```

```bash
# 手動封鎖某個 IP (抓人)
sudo cscli decisions add --ip 1.1.1.1 --reason "我看到他在掃描" --duration 24h
```

### 3. 診斷：效能與狀態監測
既然你已經有 **GoAccess** 做視覺化，`cscli` 的 metrics 能提供更深層的後端數據。

```bash
# 查看數據統計 (非常有成就感)
sudo cscli metrics
```
這會告訴你：
- **Acquisition**: 警衛讀了幾行日誌？(如果 Nginx 行數是 0，代表沒接成功)
- **Parsers**: 成功解析了幾行？
- **Scenarios**: 哪些攻擊場景被觸發次數最多？

```bash
# 查看已安裝的組件
sudo cscli hub list
```
檢查你的 Nginx、SSH、Whitelist 等 Collection 是否為最新狀態。

### 4. 維護：保持警衛的「戰力」
就像手機要更新系統一樣，CrowdSec 的大腦也需要更新攻擊特徵碼。

```bash
# 更新特徵碼與升級
sudo cscli hub update    # 更新清單
sudo cscli hub upgrade   # 升級所有已安裝的 Collection
sudo systemctl reload crowdsec
```

### 5. 高階技巧：與 GoAccess 聯動思考
當你看到 **GoAccess** 顯示某個國家的流量異常高時：
1. 先去 `cscli decisions list` 看看那個國家的 IP 是不是已經被 CrowdSec 自動擋掉了。
2. 如果還沒被擋掉，你可以用 `cscli alerts inspect <ID>` 來深入研究該 IP 做了什麼，進而判斷是否要手動封鎖整個 IP 段。

### 總結
你可以把這幾個常用指令做成 **alias** 或是寫進你的維運小筆記中。對於一個開發者來說，CrowdSec 最迷人的地方在於它的 **可視化數據與高透明度**——你不再是盲目地開啟防火牆，而是清楚知道「誰、為什麼、被關多久」。

**建議：** 安裝後先跑 `sudo cscli metrics`，看看它有沒有成功讀到你的 Nginx 日誌了！

## 授權

本角色使用 **BSD-3-Clause** 授權。

## 作者資訊

- **作者**：supojen
- **網站**：supojen.dev
- **GitHub**：https://github.com/supojen/crowdsec-stack

## 支援

如有問題或建議，請在 GitHub Issues 中回報：
https://github.com/supojen/crowdsec-stack/issues
