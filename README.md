# WatchVuln

基于 [zema1/watchvuln](https://github.com/zema1/watchvuln) 的 GitHub Actions 定时漏洞采集与飞书推送。

## 运行配置

- 数据源：`ti`、`oscs`、`threatbook`、`struts2`、`kev`、`chaitin`
- 定时：由 Cloudflare Workers Cron 触发 `workflow_dispatch`，北京时间每日 `07:30` 至次日 `01:30`，每 15 分钟一次
- 状态库：去重数据库快照保存在独立 `state` 分支（`data/vuln_v3.sqlite3`）

## 推送规则

仅在满足全部全局条件且命中对应数据源策略时推送：

全局条件：

- 披露时间在 1 年以内
- 同一漏洞未推送过；开启 `--enable-cve-filter` 后，同一 CVE 已由其他源推送过则不再重复推送
- 首次收录未达标、后续信息更新后达标的漏洞也会补推

各数据源策略（参考原仓库实现）：

- 奇安信威胁情报中心（`ti`）：高危或严重，且含 `奇安信CERT验证`、`POC公开`、`EXP公开`、`技术细节公布` 标签之一
- OSCS 开源安全情报（`oscs`）：高危或严重，且含 `发布预警` 标签
- 微步在线（`threatbook`）：高危清单中同时满足 `有Poc` 与 `有漏洞分析`，且披露时间在 14 天以内
- 长亭漏洞库（`chaitin`）：高危或严重，且标题包含中文
- CISA KEV（`kev`）：全部新收录漏洞均推送
- Struts2 安全公告（`struts2`）：高危或严重

## Secrets

在仓库 `Settings -> Secrets and variables -> Actions` 配置：

- `LARK_ACCESS_TOKEN`：飞书自定义机器人 Webhook 地址或 token
- `LARK_SECRET`：飞书自定义机器人签名校验密钥

## 手动运行

在 `Actions -> WatchVuln Feishu Push -> Run workflow` 选择模式：

- `auto`：首次初始化基线，之后增量推送新漏洞
- `test`：发送测试消息验证飞书推送
- `reinit`：清空并重建基线库
