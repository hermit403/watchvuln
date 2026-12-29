# WatchVuln 个人飞书推送

基于 [zema1/watchvuln](https://github.com/zema1/watchvuln) 的 GitHub Actions 定时漏洞采集与飞书推送仓库（私有）。

## 配置参数

- 信息源（全部 9 源）：`avd,ti,oscs,threatbook,seebug,struts2,kev,venustech,chaitin`
- 定时排班：北京时间每日 `07:30` 至 `24:00` 每 30 分钟运行一次（共 34 次/天，约 1,020 分钟/月，在 GitHub Free 2,000 分钟/月免费额度内）
- 去重状态库：单提交快照存于独立 `state` 分支 `data/vuln_v3.sqlite3`，不膨胀主分支历史

## 所需 Actions Secrets

在仓库 `Settings → Secrets and variables → Actions` 配置两项 Secret：

- `LARK_ACCESS_TOKEN`：飞书自定义机器人 Webhook 地址（或 `/open-apis/bot/v2/hook/` 后的 token）
- `LARK_SECRET`：飞书自定义机器人安全设置勾选「签名校验」后的加签密钥

## 手动运行

在 `Actions → WatchVuln Feishu Push → Run workflow` 可选择：

- `test`：立即发送 3 条测试消息验证飞书连通性
- `auto`：首次无库时初始化基线并发送启动提示，之后增量推送新漏洞
- `reinit`：重建基线数据库
