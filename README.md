# 热点选题工作台

[**直接下载最新版 ZIP**](https://github.com/gg786103324-star/hot-topic-workbench/releases/latest/download/hot-topic-workbench.zip)

下载并解压整个 ZIP 后，先打开「开始使用.html」。工作台在本机运行，连接公开来源和所选模型。安装 Python 3.9+ 后即可启动，无需安装 Python 第三方依赖，建议使用 3.11+。

| 版本 | macOS 双击 | Windows 双击 | Linux 或命令行 | 模型准备 |
| --- | --- | --- | --- | --- |
| 普通 AI | 普通AI版.command | 普通AI版.cmd | `python3 start.py api` | 默认 DeepSeek，输入自己的 API Key。也可填写兼容 Chat Completions 的接口和模型 |
| Codex | Codex版.command | Codex版.cmd | `python3 start.py codex` | 使用自己的 Codex CLI 和 ChatGPT 登录，模型及额度以账号可用情况为准 |

macOS 如提示需确认来源，可在终端进入解压目录运行对应 Python 命令。Codex CLI 可通过 `codex login` 登录，使用 `codex login status` 检查。工作台在 macOS 也会尝试使用已安装的 ChatGPT 桌面端内置 CLI。普通版模型设置中填写 Key 后保存，随后测试连接。也支持环境变量 `DEEPSEEK_API_KEY`，仅官方 DeepSeek API 地址启用该变量。连接返回 401 时检查密钥，402 时检查账户余额，429 时等待限流恢复。安装和登录说明见 [Codex CLI](https://developers.openai.com/codex/cli/) 与 [DeepSeek API](https://api-docs.deepseek.com/)。

把浏览器停在已打开的页面，点「立即采集」，看采集记录和线索，再点「生成选题批次」。可筛选、采纳并导出当批内容。只需采集时可以先不接模型。关闭启动窗口会停止本机服务。默认地址为 127.0.0.1 的 8766 或 8767，冲突时运行 `python3 start.py api --port 8876` 并使用启动时显示的地址。Windows 可把 `python3` 换成 `py -3`。

## 数据与 App 库

- 两版共用 `data/shared/hot_topics.db`，分别保存模型配置到 `runtime/api` 和 `runtime/codex`。推荐先退出两版程序，再备份或移动数据。不要把 `runtime`、SQLite 库、WAL 或配置发到公开仓库。
- 首次启动自动建库。包内 App 为演示目录，仅包含公开品牌名称和示例分类、ID。需要真实匹配时，关停后用自己的 CSV 替换 `data/app_catalog.csv`，保留当前列名。启动时按 App ID 导入或更新。同 ID 原记录会更新，移除种子行不会删除已经导入的 App。想用一份全新目录时，请在新的解压目录启动。
- 默认先采百度热搜、首页、文娱，再采微博的今日热榜转接、今日热榜晚报、今日头条和 RSS。站点可用性随网络和源站变化，单站失败可在采集记录查看。用途与规则见 `docs/工作流与采集规则.md`。

## 从早期分享包迁移

如需保留历史，请先关闭两个版本，备份旧解压目录的业务库，再将旧的 SQLite 数据库复制到新目录的 `data/shared/hot_topics.db`。模型配置可在新目录重新填写。
