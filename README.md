# 蓝牙广播接收端

把手机采集的 BLE 广播存进自己的 Cloudflare D1 数据库，用浏览器查看最近 72 小时的记录、按设备筛选和导出 CSV。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/kidkunlazy/BLE-Receiver)

## 部署

1. 点击上面的按钮，登录自己的 Cloudflare 账号，按提示连接 GitHub 或 GitLab。使用新的 Worker 和新的 D1 数据库，绑定名保留为 `DB`。
2. 用密码管理器分别生成两串不同的 64 位随机英文字母和数字，保存到自己的密码管理器。将 `INGEST_KEY` 用于手机上传，将 `VIEW_KEY` 用于网页登录。不要把密钥提交到仓库或发给他人。
3. 检查部署命令为 `npm run deploy`，然后点击 Deploy。脚本会在 D1 创建数据表并发布 Worker。如果页面没提示输入密钥，请在 Worker 的 Settings → Variables and Secrets 中添加两个同名 Secret 并部署。
4. 在 Worker 中确认 Bindings 里有 `DB`，定时触发器里有 `*/5 * * * *`。每 5 分钟清理一次已满 72 小时的记录，首次执行也会清理已有过期记录。导出的 CSV 需自行保管。

## 连接手机

复制部署完成后显示的 HTTPS 地址。假设根地址为 `https://ble-receiver.example.workers.dev`，请将示例换成你自己的实际地址。

| 位置 | 填写内容 |
| --- | --- |
| 手机 API URL | `https://ble-receiver.example.workers.dev/ingest` |
| 手机 App Key | 自己的 `INGEST_KEY` |
| 手机 App ID | 留空 |
| 浏览器看板 | 打开根地址，输入自己的 `VIEW_KEY` |

选择已获授权的设备，点「手动发送广播数据」，输入 `02 01 06` 并发送一次。看到 HTTP 201 后在看板点击刷新，确认出现新记录。

如果手机返回 401，请核对上传密钥。返回 503 时，检查密钥、D1 绑定和建表步骤。浏览器直接访问 /ingest 得到 405 属于正常现象。

[Cloudflare 一键部署说明](https://developers.cloudflare.com/workers/platform/deploy-buttons/)
