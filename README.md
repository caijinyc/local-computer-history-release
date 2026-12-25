# Computer History (Local Computer History)

一款轻量、纯本地、默认不截屏的 macOS 工作轨迹采集与复盘工具。采用双进程低内存架构（后台守护进程仅占约 15–20 MB，关窗即释放全部界面内存）和经典 Mac OS X Aqua 界面。这里提供经过 Apple 公证的安装包与自动更新源。

**[下载最新版](https://github.com/caijinyc/local-computer-history-release/releases/latest)**（需要 macOS 14 及以上、Apple Silicon 芯片）

## 安装与上手

1. 在 [最新版本](https://github.com/caijinyc/local-computer-history-release/releases/latest) 中下载 `.dmg` 文件。
2. 打开 `.dmg`，把 `LocalComputerHistory.app` 拖进「应用程序」。
3. 首次打开后，在 **系统设置 → 隐私与安全性 → 辅助功能** 中勾选 `LocalComputerHistory`，几秒内即开始自动录制。
4. 在应用内 **采集与设置 → 软件更新与系统集成** 中，可一键开启「开机自动启动」与安装 `lch` 命令行工具到 `~/.local/bin/lch`。

> 安装包已通过 Apple Developer ID 签名与 Apple 公证。后续发布新版本时，窗口左下角和菜单栏都会自动提示，点击即可在校验 SHA-256 与签名后一键热更新并重启（已安装的 `lch` 也会自动同步升级）。

## 主要页面

| 页面 | 用途说明 |
| :--- | :--- |
| **工作摘要** | 每 10 分钟明细与整点小时汇总卡片，支持点击「当日文档」或「预览 .md」独立浏览 Markdown 总结 |
| **时间分布** | Dayflow 风格垂直专注块日程、分类时长分布与 Top 应用耗时，自动折叠长时间锁屏与休眠 |
| **今日时间线** | 连续同窗口合并时间线，可切换隐藏 `< 3 秒` 路过闪切 |
| **实时事件流** | 查看近期捕获事件，支持关键词全文检索历史记录 |
| **采集与设置** | 录制开关、辅助功能权限、软件自动更新、`lch` 安装、开机自启、按类精简同步与 Aqua 主题切换 |

## 接入 AI 自动生成「工作摘要」

应用本体仅做零成本纯本地采集；「工作摘要」通过 `lch` CLI 开放给任意本地 AI Agent（Antigravity、Codex、Claude Code 或自定义定时脚本）写入：

```bash
# 若终端提示找不到 lch，将下面一行加入 ~/.zshrc 后重开终端：
export PATH="$HOME/.local/bin:$PATH"

# 1. 零 Token 门卫检查（有待总结时段退出码为 0，静默期返回 1）
lch pending-summary --window 10 --no-lark --check

# 2. 导出待总结时段紧凑 JSON（不需要同步聊天工具时保留 --no-lark）
lch pending-summary --window 10 --no-lark --json --compact

# 3. 将 AI 生成的摘要 JSON 数组管道写回，界面实时刷新并生成 .md 文档
cat <<'EOF' | lch save-summary --model your-model
[
  {
    "id": "2026-12-25_10-00_10m",
    "title": "简短标题（建议 18 字以内）",
    "summary": "2–3 句概括这段时间完成了什么、正在推进什么。",
    "priorContext": "可选：承接前一段工作的背景",
    "keyContext": ["可选：关键路径或结论"],
    "details": "可选：Markdown 分主题细节"
  }
]
EOF
```

## 常用 CLI 命令

```bash
lch status [--json]                     # 查看录制状态、权限与最新分段
lch pause / lch resume                  # 暂停或恢复后台录制
lch timeline [YYYY-MM-DD] [--json]      # 查看指定日期的合并时间线
lch summaries [YYYY-MM-DD] [--json]     # 查看指定日期的工作摘要
lch recent [20]                         # 查看最近 20 条事件
lch search <关键词> [--date YYYY-MM-DD] # 全文检索历史分段事件
lch export-md [YYYY-MM-DD]              # 按摘要卡片重建当日 .md 文档
lch update [check] [--json]             # 检查 GitHub Releases 最新版本
lch doctor [--coverage]                 # 诊断权限或体检各应用采集覆盖率
```

## 数据与隐私

- 所有采集数据默认仅存储在你本机的 `~/.local/share/local-computer-history/`，默认不截屏、不上传云端。
- 设置中的 iCloud 备份默认关闭；如需开启，支持按 6 类数据独立勾选，且自动剥离 `< 3 秒` 闪切和本机索引。在办公设备上请遵守所在组织的云同步与信息安全规范。

---

Computer History is a lightweight, local-first macOS activity recorder and work review app with a classic Aqua interface and ~15 MB background memory footprint. [Download the latest notarized `.dmg`](https://github.com/caijinyc/local-computer-history-release/releases/latest) (macOS 14+, Apple silicon), drag `LocalComputerHistory.app` into Applications, grant Accessibility permission, and updates will install automatically from inside the app.
