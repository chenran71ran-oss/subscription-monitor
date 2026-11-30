<div align="center">

# 📊 订阅监控面板

**一个 Worker，看清所有订阅的流量、到期与节点状态**

部署在 Cloudflare Workers + KV 上的自托管面板：汇总多个订阅的已用 / 剩余流量、到期时间、今日用量和节点 TCP 建连情况。<br>无需服务器、数据库或代理内核，复制一个文件即可上线。

[![Stars](https://img.shields.io/github/stars/chenran71ran-oss/subscription-monitor?style=flat-square&logo=github)](https://github.com/chenran71ran-oss/subscription-monitor/stargazers)
[![CI](https://img.shields.io/github/actions/workflow/status/chenran71ran-oss/subscription-monitor/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/chenran71ran-oss/subscription-monitor/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-v01-6d5ce7?style=flat-square)](CHANGELOG.md)
[![Runtime](https://img.shields.io/badge/runtime-Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![License](https://img.shields.io/github/license/chenran71ran-oss/subscription-monitor?style=flat-square)](LICENSE)

[🚀 快速开始](#-快速开始) · [📖 使用指南](docs/user-guide.md) · [🧩 解析兼容](docs/parsing.md) · [🔌 API](docs/api.md) · [🛠 问题排查](docs/troubleshooting.md) · [English](README.en.md)

</div>

![桌面端订阅概览（模拟数据）](docs/assets/desktop-light.png)

> [!NOTE]
> 本项目只**观察**订阅，不转换订阅、不运行代理协议。流量数据完全来自订阅响应或你导入 / 推送的内容，上游没给的字段会显示为未知，不会被猜测补齐。

## 📖 简介

订阅分散在不同客户端和服务商面板里：哪个快用完、哪个快到期、节点还连不连得上，往往要逐个打开才知道。订阅监控面板把这些信息集中到一个你自己掌控的网页里，手机上紧凑、桌面上信息更丰富，关掉浏览器后也可以靠 Cron 持续采集。

**适合：** 个人集中查看多个订阅的额度与节点端点状态。<br>
**不适合：** 订阅转换 / 分流规则管理（请看 [Sub-Store](https://github.com/sub-store-org/Sub-Store)）、通用服务可用性监控（请看 [Uptime Kuma](https://github.com/louislam/uptime-kuma)）。

## ✨ 功能特性

### 📈 额度与用量

- [x] 已用、剩余、总量、到期时间、订阅状态、节点数量与检测时间
- [x] **今日用量**：按 Asia/Shanghai 自然日，从额度快照差值计算，历史不足时明确标记为不完整
- [x] 抓取失败时保留带时间戳的旧快照，并标明数据未更新
- [x] 手动流量校准：填写服务商面板确认过的总量与剩余

### 📥 数据来源

- [x] HTTPS 订阅链接拉取（手动检测或 Cron 定时）
- [x] UTF-8 YAML / JSON / 文本文件导入，适合 Worker 拉取受限的订阅
- [x] 外部推送：由受信任设备采集后写入，附带 [推送脚本样例](examples/push-file.mjs)

### 🧩 支持的输入格式

- [x] 节点 URI：VMess、VLESS、Trojan、SS、SSR、Hysteria / Hysteria2、TUIC
- [x] Base64（标准 / URL-safe / 无补位）
- [x] Clash YAML / JSON（`proxies`）
- [x] sing-box JSON（`outbounds`）
- [x] 文本配置中的 `[Proxy]` 段（部分语法）

### 🔢 流量字段识别

- [x] `subscription-userinfo` 响应头（兼容缺少 upload 的写法）
- [x] 正文注释与 JSON 元数据
- [x] Quantumult X 风格 `bytes_used` / `bytes_remaining` / `expire_date`
- [x] Shadowrocket `STATUS` 行
- [x] 节点名称或文本中的流量 / 到期备注

### 🌐 节点观察

- [x] Cloudflare → 节点端点的 TCP 建连耗时与结果分类
- [x] 协议分布、按节点名称推断的地区与点阵地球展示
- [x] UDP / QUIC 节点单独标记，不误判为离线

### 🎨 界面与交互

- [x] 详细 / 紧凑 / 磁贴 / 表格 四种布局，白天 / 跟随系统 / 黑夜 三种主题
- [x] 卡片拖动排序、液态按钮反馈、底部导航与手机安全区适配
- [x] 中控大屏（可全屏）、采集记录、异常摘要、JSON 状态快照
- [x] 遵循系统“减少动态效果”设置，构建产物不依赖任何线上 CDN

## 📸 界面预览

所有截图均使用仓库内生成的模拟数据。

<div align="center">
<table align="center">
<thead>
<tr><th align="center">手机端 · 白天</th><th align="center">手机端 · 黑夜</th></tr>
</thead>
<tbody>
<tr><td align="center"><img src="docs/assets/mobile.png" width="300" alt="手机端白天模式"></td><td align="center"><img src="docs/assets/mobile-dark.png" width="300" alt="手机端黑夜模式"></td></tr>
</tbody>
</table>
</div>

<div align="center">
<table align="center">
<thead>
<tr><th align="center">详细布局</th><th align="center">表格布局</th></tr>
</thead>
<tbody>
<tr><td align="center"><img src="docs/assets/layout-detail.png" alt="详细布局"></td><td align="center"><img src="docs/assets/layout-table.png" alt="表格布局"></td></tr>
</tbody>
</table>
</div>

更多布局见 [界面预览](docs/screenshots.md)。

## 🚀 快速开始

### 方式一：Cloudflare 网页编辑器（推荐，无需本地环境）

1. 在 Cloudflare 控制台创建一个 **Worker**，把根目录 [worker.js](worker.js) 的全部内容粘贴进编辑器，保存并部署。<br>
   <sub>GitHub 上不方便复制时可用内容完全相同的 [worker.txt](worker.txt)。</sub>
2. 创建一个 Workers KV namespace，在 Worker 设置中绑定，**变量名必须为 `SUB_KV`**。
3. 在 Worker 的变量与机密中添加加密 Secret **`ADMIN_TOKEN`**，值为你自己生成的长随机口令，然后重新部署。
4. 打开 Worker 地址，输入口令，添加订阅链接或导入文件。
5. （可选）添加 Cron Trigger，例如 `*/30 * * * *`，让面板在浏览器关闭时也持续采集。

### 方式二：Wrangler CLI

需要 Node.js 22+。

```bash
git clone https://github.com/chenran71ran-oss/subscription-monitor.git
cd subscription-monitor
npm ci
cp wrangler.example.toml wrangler.toml
npx wrangler login
npx wrangler kv namespace create SUB_KV
```

把返回的 namespace ID 填入 `wrangler.toml` 的 `[[kv_namespaces]]`，然后：

```bash
npm run check
npx wrangler deploy
npx wrangler secret put ADMIN_TOKEN
```

PowerShell 中用 `Copy-Item wrangler.example.toml wrangler.toml` 代替 `cp`。升级、自定义域名与旧版迁移见 [部署与升级](docs/deployment.md)。

## ⚙️ 配置项

<div align="center">
<table align="center">
<thead>
<tr><th align="center">名称</th><th align="center">类型</th><th align="center">必填</th><th align="center">说明</th></tr>
</thead>
<tbody>
<tr><td align="center"><code>SUB_KV</code></td><td align="center">KV 绑定</td><td align="center">✅</td><td align="center">保存订阅列表、快照与历史</td></tr>
<tr><td align="center"><code>ADMIN_TOKEN</code></td><td align="center">Secret</td><td align="center">✅</td><td align="center">管理口令，拥有添加、删除、检测与导出全部权限</td></tr>
<tr><td align="center"><code>INGEST_TOKEN</code></td><td align="center">Secret</td><td align="center">❌</td><td align="center">仅旧版 Windows 采集接口 <code>/api/ingest</code> 使用，请与管理口令不同</td></tr>
<tr><td align="center">Cron Trigger</td><td align="center">触发器</td><td align="center">❌</td><td align="center">定时检查全部订阅；表达式使用 UTC</td></tr>
</tbody>
</table>
</div>

> [!WARNING]
> 口令只能存为 Secret，不要写进 `[vars]`、命令行参数或任何提交到 Git 的文件。

<details>
<summary><b>内置限制</b></summary>

<br>

<div align="center">
<table align="center">
<thead>
<tr><th align="center">项目</th><th align="center">上限</th></tr>
</thead>
<tbody>
<tr><td align="center">订阅数量</td><td align="center">30 条</td></tr>
<tr><td align="center">每条保留节点</td><td align="center">200 个</td></tr>
<tr><td align="center">文件导入</td><td align="center">1 MB（UTF-8）</td></tr>
<tr><td align="center">拉取预览</td><td align="center">256 KiB</td></tr>
<tr><td align="center">推送请求</td><td align="center">约 1.5 MB</td></tr>
<tr><td align="center">流量补充请求冷却</td><td align="center">30 分钟</td></tr>
<tr><td align="center">用量历史</td><td align="center">约 8 天</td></tr>
</tbody>
</table>
</div>

</details>

## 🔌 API 示例

所有接口与页面同源，使用 Bearer 鉴权：

```bash
curl -H "Authorization: Bearer $ADMIN_TOKEN" https://your-worker.example.com/api/status
```

```bash
curl -X POST -H "Authorization: Bearer $ADMIN_TOKEN" https://your-worker.example.com/api/check
```

新建订阅、文件导入、手动配额、推送等全部接口见 [API 参考](docs/api.md) 与 [推送接入](docs/push.md)。

## ❓ 常见问题

<details>
<summary><b>节点都解析出来了，为什么流量显示未知？</b></summary>

<br>节点解析与额度解析是两条独立链路。只有上游返回可识别的流量字段（响应头、正文元数据、QX / Shadowrocket 格式等）时才会显示额度。可以尝试文件导入时附带 <code>userinfo</code>、手动校准，或从受信任设备推送。详见 <a href="docs/parsing.md">解析与流量</a>。
</details>

<details>
<summary><b>延迟和我在客户端里测的不一样？</b></summary>

<br>面板测的是 <b>Cloudflare → 节点端点</b> 的 TCP 建连耗时，不是本机 → 节点，也不验证代理密码、TLS / Reality 握手或网页出口。它适合判断端点是否可达，不能替代客户端测速。详见 <a href="docs/latency.md">节点与延迟</a>。
</details>

<details>
<summary><b>拉取订阅返回 403 怎么办？</b></summary>

<br>部分服务商会拦截来自 Cloudflare 的请求，这不一定能靠更换 UA 解决。可以改用文件导入（静态快照，需要手动重新导入）或外部推送。详见 <a href="docs/troubleshooting.md">问题排查</a>。
</details>

<details>
<summary><b>打开着页面，数据为什么不更新？</b></summary>

<br>浏览器每 60 秒只<b>读取</b>已有快照，不会触发检查。自动采集需要配置 Cron 或外部推送，也可以手动点击检测。
</details>

<details>
<summary><b>一次性 / 永久流量套餐能显示吗？</b></summary>

<br>可以，只要上游提供总量、已用或剩余中的可识别字段。没有到期字段时显示未知，不会伪造“永久”；只给剩余时不会推算总量。
</details>

<details>
<summary><b>支持登录服务商官网抓取余额吗？</b></summary>

<br>目前不支持，也不会保存账号密码或 Cookie。全部能力边界见 <a href="docs/limitations.md">当前能力边界</a>。
</details>

## 📚 文档

<div align="center">
<table align="center">
<thead>
<tr><th align="center">上手</th><th align="center">深入</th><th align="center">维护</th></tr>
</thead>
<tbody>
<tr><td align="center"><a href="docs/deployment.md">部署与升级</a></td><td align="center"><a href="docs/parsing.md">解析与流量</a></td><td align="center"><a href="docs/architecture.md">架构与数据</a></td></tr>
<tr><td align="center"><a href="docs/user-guide.md">使用指南</a></td><td align="center"><a href="docs/latency.md">节点与延迟</a></td><td align="center"><a href="docs/development.md">开发指南</a></td></tr>
<tr><td align="center"><a href="docs/troubleshooting.md">问题排查</a></td><td align="center"><a href="docs/api.md">API 参考</a></td><td align="center"><a href="docs/design-decisions.md">设计决策</a></td></tr>
<tr><td align="center"><a href="docs/limitations.md">能力边界</a></td><td align="center"><a href="docs/push.md">推送接入</a></td><td align="center"><a href="docs/roadmap.md">路线图</a></td></tr>
<tr><td align="center"><a href="docs/migration.md">旧版迁移</a></td><td align="center"><a href="docs/screenshots.md">界面预览</a></td><td align="center"><a href="CHANGELOG.md">版本记录</a></td></tr>
</tbody>
</table>
</div>

完整目录见 [docs/README.md](docs/README.md)。

## 🛠 本地开发

```bash
npm ci
npm run build
npm run check
npx playwright install chromium
npm run test:ui
```

```text
src/worker.js   Worker 后端（API、采集、解析、TCP 探测）
web/            前端 index.html / styles.css / app.js
scripts/        确定性构建与文档链接检查
tests/          离线解析 / API 测试与响应式 UI 测试
worker.js       构建产物（与 worker.txt 内容一致），请勿直接修改
```

修改 `src/` 或 `web/` 后运行 `npm run build` 重新生成根目录的 `worker.js` / `worker.txt`。本地运行可复制 `.dev.vars.example` 为 `.dev.vars` 后执行 `npm run dev`。详见 [开发指南](docs/development.md)。

## 🤝 参与贡献

欢迎提交解析样例、界面问题和文档修正，请使用 [Issue 模板](https://github.com/chenran71ran-oss/subscription-monitor/issues/new/choose) 并阅读 [贡献指南](CONTRIBUTING.md)。

> [!CAUTION]
> 提交前务必脱敏：**不要上传真实订阅链接、token、节点凭证、管理口令或 KV 备份。** 安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。

## ⚠️ 免责声明

本项目仅用于个人查看自己合法持有的订阅额度与节点连通性。请遵守所在地法律法规以及服务商、Cloudflare 的使用条款。使用本项目产生的一切后果由使用者自行承担。

## ⭐ Star History

<a href="https://star-history.com/#chenran71ran-oss/subscription-monitor&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=chenran71ran-oss/subscription-monitor&type=Date&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=chenran71ran-oss/subscription-monitor&type=Date">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=chenran71ran-oss/subscription-monitor&type=Date">
  </picture>
</a>

## 🙏 致谢

- [Uptime Kuma](https://github.com/louislam/uptime-kuma)、[Komari](https://github.com/komari-monitor/komari)、[Sub-Store](https://github.com/sub-store-org/Sub-Store)：文档组织与项目呈现方式参考
- [KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX)：流量字段兼容性研究参考（本仓库未打包或执行其远程脚本）

## 📄 许可证

[MIT License](LICENSE) · 第三方项目保留各自许可，商标与产品名称归各自权利人所有 · [来源说明](NOTICE.md)
