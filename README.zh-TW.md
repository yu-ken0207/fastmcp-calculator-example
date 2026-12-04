# FastMCP Calculator Example

[English](README.md) | **繁體中文**

[![Tests](https://github.com/yu-ken0207/fastmcp-calculator-example/actions/workflows/test.yml/badge.svg)](https://github.com/yu-ken0207/fastmcp-calculator-example/actions/workflows/test.yml) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

一個計算機 MCP server 範例（FastMCP），示範怎麼在內網安全地開放 MCP server：API key 或 bearer token 驗證、Host／Origin／來源 IP 白名單（支援反向代理），每次呼叫工具都留下一筆帶追蹤編號的 JSONL 稽核紀錄。也附上 Claude Desktop、Codex 的連線設定和 Nginx HTTPS 反向代理範例。

![沒帶金鑰和 Host 不對的請求被擋下，帶 token 呼叫工具拿到結果，並留下稽核紀錄](docs/demo.gif)

<sub>沒帶金鑰、或 Host 不在白名單裡，請求會被擋下；帶 token 用 `fastmcp call` 才拿得到結果，稽核紀錄裡也有同一個追蹤編號。用的是[本機設定與啟動](#本機設定與啟動)那組設定。</sub>

提供的工具：

- `add(a, b)`
- `subtract(a, b)`
- `get_server_status()`

程式入口只有一個：`server.py`

## 主要檔案

- `server.py`：啟動 MCP HTTP server
- `mcp_server/config.py`：讀取 `config.production.env`
- `mcp_server/security.py`：驗證 API key、Host、Client IP
- `mcp_server/audit.py`：寫入 `logs/tool_calls.jsonl`
- `mcp_server/tools.py`：計算機工具
- `config.production.example.env`：設定檔範本
- `nginx.conf`：Ubuntu / Nginx HTTPS 反向代理範例

## 安裝

### Windows 11

在 Anaconda Prompt 或 `cmd`：

```cmd
conda create -n calculator python=3.11
conda activate calculator
pip install -r requirements.txt
mkdir logs
copy config.production.example.env config.production.env
```

### Ubuntu

```bash
sudo apt update
conda create -n calculator python=3.11
conda activate calculator
pip install -r requirements.txt
mkdir -p logs
cp config.production.example.env config.production.env
```

## 本機設定與啟動

先編輯 `config.production.env`，本機測試可用：

```dotenv
MCP_HOST=127.0.0.1
MCP_PORT=8000
MCP_PATH=/mcp
MCP_BEARER_TOKENS=test-token
MCP_API_KEYS=test-api-key
MCP_ALLOWED_HOSTS=localhost,127.0.0.1
MCP_ALLOWED_ORIGINS=
MCP_ALLOWED_CLIENT_CIDRS=127.0.0.1/32
MCP_TRUSTED_PROXY_CIDRS=127.0.0.1/32
MCP_AUDIT_LOG=./logs/tool_calls.jsonl
```

`config.production.env` 已被 `.gitignore` 排除。正式環境請更換 token / API key。

啟動方式：

Windows `cmd`

```cmd
python .\server.py
```

Windows PowerShell

```powershell
python .\server.py
```

Ubuntu

```bash
python server.py
```

只要專案目錄裡有 `config.production.env`，`server.py` 會自動讀取它。  
如果你要改用別的設定檔，才需要另外指定 `MCP_CONFIG_FILE`。

預設 endpoint：

```text
http://127.0.0.1:8000/mcp
```

用瀏覽器打開，如果看到：

```json
{"error": "missing_or_invalid_token"}
```

代表 server 已正常啟動。

## MCP Client 設定

以下以本機與 `X-API-Key: test-api-key` 為例。

### Claude Desktop

```json
{
  "mcpServers": {
    "calculator": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp",
      "headers": {
        "X-API-Key": "test-api-key"
      }
    }
  }
}
```

### Codex

`~/.codex/config.toml`

```toml
[mcp_servers.calculator]
url = "http://127.0.0.1:8000/mcp"
http_headers = { "X-API-Key" = "test-api-key" }
```
或是
```toml
[mcp_servers.calculator]
url = "http://遠端主機IP位置:8000/mcp"
http_headers = { "X-API-Key" = "test-api-key" }
```

連線成功後應能列出：

- `add`
- `subtract`
- `get_server_status`

## 內網使用

### 1. 先做直連測試

如果只是想先確認另一台電腦連得到，還不想設定 HTTPS 和反向代理，可以直接開放 `8000` 埠。

把 `config.production.env` 改成：

```dotenv
MCP_HOST=0.0.0.0
MCP_PORT=8000
MCP_PATH=/mcp
MCP_BEARER_TOKENS=
MCP_API_KEYS=test-api-key
MCP_ALLOWED_HOSTS=localhost,127.0.0.1,伺服器主機Tailscale的IP位置
MCP_ALLOWED_ORIGINS=
MCP_ALLOWED_CLIENT_CIDRS=100.64.0.0/10,127.0.0.1/32, 允許連線主機Tailscale的IP位置/32 , 允許連線主機的IP位置/32
MCP_TRUSTED_PROXY_CIDRS=127.0.0.1/32
MCP_AUDIT_LOG=./logs/tool_calls.jsonl
```

如果只想放行某一台電腦，把 `MCP_ALLOWED_CLIENT_CIDRS` 改成那台電腦的實際 IP 和 Tailscale IP，後面加上 `/32`，例如：

```dotenv
MCP_ALLOWED_CLIENT_CIDRS=100.101.102.103/32,192.168.1.50/32,127.0.0.1/32
```

Windows 防火牆放行 8000 埠：

```powershell
New-NetFirewallRule -DisplayName "Calculator MCP 8000" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8000
```

確認規則：

```powershell
Get-NetFirewallRule -DisplayName "Calculator MCP 8000"
```

Ubuntu 如果使用 `ufw`：

```bash
sudo ufw allow 8000/tcp
sudo ufw status
```

直連測試網址：

```text
http://遠端主機Tailscale的IP位置:8000/mcp
```

如果瀏覽器看到：

```json
{"error": "missing_or_invalid_token"}
```

代表網路、Host 和來源 IP 的檢查都通過了。

### 2. 正式部署

正式使用建議不要直接開 `8000`，而是：

1. `MCP_HOST=127.0.0.1`
2. 讓程式只監聽本機的 `127.0.0.1:8000`
3. 前面放 HTTPS 反向代理
4. 對外提供：

```text
https://mcp.intra.example.com/mcp
```

Ubuntu 可用 `nginx.conf` 當範例。  
Windows 可用 IIS、Caddy 或 Windows 版 Nginx。

正式部署時要另外準備：

- 內網 DNS
- TLS 憑證
- 防火牆 `443`
- 正式 API key

## 驗證與排錯

### 先確認有沒有讀到設定檔

Windows `cmd`

```cmd
python -c "from mcp_server.config import load_settings; s=load_settings(); print(s.host); print(s.allowed_hosts); print(s.allowed_client_cidrs)"
```

Windows PowerShell

```powershell
python -c "from mcp_server.config import load_settings; s=load_settings(); print(s.host); print(s.allowed_hosts); print(s.allowed_client_cidrs)"
```

Ubuntu

```bash
python -c "from mcp_server.config import load_settings; s=load_settings(); print(s.host); print(s.allowed_hosts); print(s.allowed_client_cidrs)"
```

### 先確認是不是有對外監聽

Windows：

```cmd
netstat -ano | findstr :8000
```

Ubuntu：

```bash
ss -ltnp | grep 8000
```

直連測試時，應該看到：

```text
0.0.0.0:8000
```

如果看到的是：

```text
127.0.0.1:8000
```

代表 server 只綁本機，別台電腦一定連不到。

### 用 curl 做最簡單的測試

這個 server 使用 MCP streamable HTTP，所以 `curl` 也要帶：

```text
Accept: text/event-stream
```

Windows PowerShell：

```powershell
curl.exe -H "X-API-Key: test-api-key" -H "Accept: text/event-stream" http://Tailscale的IP位置:8000/mcp
```

Ubuntu：

```bash
curl -H "X-API-Key: test-api-key" -H "Accept: text/event-stream" http://Tailscale的IP位置:8000/mcp
```

如果沒有帶 `Accept`，常見回應是：

```json
{"jsonrpc":"2.0","id":"server-error","error":{"code":-32600,"message":"Not Acceptable: Client must accept text/event-stream"}}
```

這不是 server 壞掉，而是測試方式不符合 MCP 協定。

### 常見錯誤

- 設定檔不在專案目錄，卻直接執行 `python .\server.py` 或 `python server.py`
  目前程式會自動讀取專案目錄裡的 `config.production.env`。如果你把設定檔放到別的路徑，才需要另外指定 `MCP_CONFIG_FILE`。

- `MCP_HOST` 仍是 `127.0.0.1`
  只有本機連得到，別台電腦會逾時（timeout）。

- `MCP_ALLOWED_HOSTS` 沒包含實際連線的 Host
  例如對方連 `http://100.101.102.104:8000/mcp`，那 `MCP_ALLOWED_HOSTS` 至少要包含 `100.101.102.104`。

- `MCP_ALLOWED_CLIENT_CIDRS` 沒放進對方真正的來源 IP
  經過 Tailscale 時，server 常看到的是對方的 `100.x.x.x` 位址，不一定是 `192.168.x.x`。

- 防火牆已開，但 server 還是只在 `127.0.0.1` 監聽
  防火牆放行不等於可連線，還要確認 `MCP_HOST=0.0.0.0` 且 server 已重啟。

- 瀏覽器或普通 `curl` 的錯誤被誤判成 server 壞掉
  `missing_or_invalid_token` 通常表示 endpoint 已經連得到；`Not Acceptable: Client must accept text/event-stream` 通常表示 endpoint 和 API key 都沒問題。

### 常見回應

- `missing_or_invalid_token`
  連得到 endpoint，但沒有帶有效的 API key 或 Bearer token。

- `host_not_allowed`
  `MCP_ALLOWED_HOSTS` 沒包含實際連線的 Host。

- `client_ip_not_allowed`
  `MCP_ALLOWED_CLIENT_CIDRS` 沒包含對方實際來源 IP。

- `origin_not_allowed`
  client 有帶 `Origin`，但不在允許清單中。

- TLS 錯誤
  憑證或信任鏈尚未設定完成。

## 測試

```bash
pip install pytest
python -m pytest -q
```

`tests/test_server.py` 會實際啟動 server，用 MCP 客戶端連上去檢查：沒帶或帶錯金鑰回 401、Host 與 Origin 不在白名單回 403、三個工具都在、呼叫後稽核紀錄有寫入同一個 trace id。`tests/test_config.py` 檢查設定檔讀取。每次 push 會在 GitHub Actions 自動跑。

## 成功標準

- server 啟動後建立 `logs/tool_calls.jsonl`
- MCP client 能看見三個 calculator tools
- 呼叫 tool 後 audit log 會寫入 tool name、trace id 與結果

## 目前還沒做到的

- 還沒有內建背景常駐機制
  目前仍是手動執行 `python server.py` 啟動，尚未做成 Windows Service、systemd service 或其他自動常駐方式。

- 還沒有正式的 HTTPS 反向代理成品
  repo 內有 `nginx.conf` 範例，但實際的網域、憑證、DNS 與反向代理部署仍需依環境完成。

- 還沒有使用者分級或金鑰管理機制
  目前是以 `MCP_API_KEYS` / `MCP_BEARER_TOKENS` 做基本驗證，尚未整合更完整的權限管理、金鑰輪替或 SSO。

## License

Apache-2.0，見 [LICENSE](LICENSE)。
