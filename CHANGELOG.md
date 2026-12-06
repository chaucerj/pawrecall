# Changelog

所有显著变更记录在本文件。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [1.3.0] - 2026-12-07

### Added 新增

- **Google Antigravity 数据源**：读取 `~/.gemini/antigravity/conversation_summaries.db`
  - 走其 FTS5 表（`conversations_fts`）：会话全文按 chunk 存于 `user_body` / `agent_body`
    列，`chunk=-1` 行是标题元数据，作为会话入口行入库
  - 项目路径取自 `workspace_uris`（`file:///d%3A/opple/x` → `d:/opple/x`），退回 FTS 的
    `workspace` / `project` 名称
  - 时间戳：FTS 的 Unix 纳秒与 summaries 的 7 位小数秒 ISO 两种格式都归一为本地时区 ISO 秒
  - 无 FTS 内容的会话用 `conversation_summaries` 的标题兜底成 `[Antigravity会话]` 行
  - 每个会话自己的 `conversations/*.db` 是 protobuf 格式，不解析（正文已全部在 summaries 库）
- **`read` CLI 子命令**：`index.py read --session <id> | --file <path> [--limit N]`，
  与 MCP 的 `paw_read` 对齐——Antigravity 会话没有独立文件，这是回读全文的唯一途径；
  对 claude / codex / zcode 等同样可用
- `--source` / `sessions` 的源枚举与 MCP server 的 schema 加入 `antigravity`

### Fixed 修复

- **隔离模式 Python 下语义/事实层失效**：`python3XX._pth` 配置的 Python（嵌入式发行版
  常见）不会把脚本目录放进 `sys.path`，导致 `index.py` 惰性导入 `embed` / `facts` 报
  `No module named` —— 现在脚本顶部显式插入自身目录（`server.py` 原有同款修复）
- **Windows 路径缺失**：OpenCode / Cursor / Qoder / Open Design 的数据路径原本只探测
  macOS 的 `~/Library/Application Support/...`，Windows 上永远 0 条 —— 现在各源
  `%APPDATA%` 与 macOS 候选并存，索引时取第一个存在的

### Changed 变更

- 索引汇总输出列宽对齐 11 字符（容纳 `antigravity`）

### Docs 文档

- README：数据流图、FAQ 数据源清单、对比表补入 Antigravity 与 Open Design；
  FAQ 注明 Windows/macOS 双路径探测
- `skill/SKILL.md`：Antigravity 数据源说明、`read` 用法、`._pth` 提示
- `docs/zh-CN.md`：Roadmap 数据源清单更新

[1.3.0]: https://github.com/chaucerj/pawrecall/compare/v1.2.0...v1.3.0
