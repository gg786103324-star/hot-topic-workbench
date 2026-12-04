# 热点选题工作台

在本机浏览器中采集公开热榜和 RSS，生成可审核的选题，按证据和实际用途关联 App，并按批次导出 CSV。普通 AI 版和 Codex 版共用采集与选题规则。

## 下载与启动

将仓库中的 `hot-topic-workbench.zip` 完整解压，打开目录里的「开始使用.html」。需要 Python 3.9 或更新版本，推荐 Python 3.11+。工作台使用 Python 标准库。

| 版本 | macOS 双击启动 | Windows 双击启动 | Linux 或终端 | 默认地址 |
| --- | --- | --- | --- | --- |
| 普通 AI | `普通AI版.command` | `普通AI版.cmd` | `python3 start.py api` | http://127.0.0.1:8766/ |
| Codex | `Codex版.command` | `Codex版.cmd` | `python3 start.py codex` | http://127.0.0.1:8767/ |

从终端启动前先进入解压目录。Windows 可用 `py -3` 代替 `python3`。运行期间请保留启动窗口。端口被占用时，可执行 `python3 start.py api --port 8876`，再打开终端显示的地址。Codex 版将命令中的 `api` 改为 `codex`。macOS 无法双击启动时也可使用终端命令。

## 普通 AI 版配置

1. 在工作台的模型设置中选择 `deepseek`，接口地址填写 `https://api.deepseek.com`。包内默认模型为 `deepseek-chat`，可修改为账号可用的兼容模型。
2. 输入自己的 API Key，点「保存配置」和「测试连接」。也可在启动工作台的环境中设置 `DEEPSEEK_API_KEY`，此变量只用于官方 DeepSeek 接口。
3. 连接返回 401 时检查密钥，402 时检查余额，429 时等待限流恢复。其他服务商可填写兼容 Chat Completions 的接口地址、模型名和对应的密钥。

[DeepSeek API 官方文档](https://api-docs.deepseek.com/)

## Codex 版配置

1. 安装 Codex CLI，运行 `codex login`，用自己的 ChatGPT 账号登录。用 `codex login status` 检查登录状态。macOS 已安装 ChatGPT 桌面端时，工作台也会尝试使用内置 CLI。
2. 启动 Codex 版，选择当前账号可用的模型，点击「测试连接」。
3. 生成选题消耗当前账号的 Codex 额度。连接失败时检查 CLI 安装、登录状态、模型权限和额度。

[Codex CLI 官方文档](https://developers.openai.com/codex/cli/)

## 使用流程

1. 点「立即采集」，可在采集记录中查看百度、微博转接榜单、今日热榜晚报、今日头条和 RSS 等启用来源的结果。
2. 采集完成后，点「生成选题批次」。工作台对近期线索评分，做情绪和适合度过滤、原文研读与 App 匹配。
3. 按批次查看选题、来源和关联 App，逐条采纳、待定或放弃。
4. 「导出当前筛选 CSV」沿用选题筛选条件。「导出本批次已采纳」只导出所选批次的采纳项，含批次、标题、关联 App、来源和简介。

两版共用解压目录的 `data/shared/qumiao.db`，模型配置分别写入 `runtime/api` 和 `runtime/codex`。压缩包带有示例 App 目录，可按 `data/app_catalog.example.csv` 的表头创建自己的 `data/app_catalog.csv`，然后重启。详细规则见压缩包里的 `docs/工作流与采集规则.md`。

请将运行时配置、业务数据库、个人 App 目录、导出数据和密钥保留在本机。
