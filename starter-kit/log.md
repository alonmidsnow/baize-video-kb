# 知识库变更日志（只追加，不覆盖）

> 每次完成资料入库（`ingest`）、结构体检修复（`lint`）、复盘复利沉淀（`compound`）或月度清淤（`review`）后，在文末追加一条记录。  
> 格式：`## [YYYY-MM-DD] <ingest|lint|compound|review> | 一句话摘要`

## [2026-12-14] init | 初始化 baize-video-kb/starter-kit 极简底座
- 建立 3 层核心目录（`00-收件箱/`、`01-原始资料/`、`02-知识库/`）与 2 个缓冲隔离区（`98-暂存/`、`99-归档/`）。
- 初始化 `AGENTS.md`、`CLAUDE.md`、`知识库总索引.md` 与零依赖体检脚本 `scripts/kb.py lint`。
- 下一步：在 `AGENTS.md` 填入 2–3 条当前主线，往 `00-收件箱/` 丢进第 1 篇这周真要用的资料跑通入库闭环。
