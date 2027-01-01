# gamedev-kb

> **AI-Agent-first, license-verified indie game development knowledge base.**
> 面向独立游戏开发者与 AI Agent 的**实核商用协议**开源工具、免费资产、风格化管线与避坑排雷知识库（零第三方依赖、渐进式低 Token 检索）。

## Why This Repo Exists

收藏的社区链接和开源工具散落在聊天记录里，真到写代码或做美术时根本想不起来用；而直接把整堆文档塞进上下文又浪费 Token。`gamedev-kb` 采用 **一卡一 Markdown + 受控标签词表 + 确定性元数据索引 + 零依赖 CLI**，让人和 AI Agent 都能在 1 秒内精准命中已核验商用安全的轮子与方法论。

## Quick Start for AI Agents (Progressive Disclosure)

AI Agent 请先读根目录 [`llms.txt`](llms.txt)，严格遵循**「先检索元数据 → 仅读 Top 1–3 张原文卡片」**的两步路径，切勿整库灌入上下文：

```bash
# 1. 中英文同义词扩展检索（仅返轻量元数据与一句话摘要，支持 --json）
python3 scripts/kb.py query "水体" --top 5
python3 scripts/kb.py query "模型体积 压缩" --top 5 --json
python3 scripts/kb.py query "风格化 迪士尼" --top 5

# 2. 按 ID 读取命中的完整卡片
python3 scripts/kb.py show cozywater

# 3. 校验全部卡片 Schema、受控标签、隐私脱敏与生成物一致性
python3 scripts/kb.py lint
```

远程只读 Agent（无需本地运行 Python）：直接先读 [`index.json`](index.json) 筛选 1–3 条目标 `path`，再仅拉取对应 `entries/*.md`。

## Repository Layout

- `llms.txt` — AI Agent 唯一渐进式检索入口（自动生成）
- `index.json` — 纯元数据索引，不含长正文（自动生成）
- `INDEX.md` — 人类可读完整分类目录（自动生成）
- `entries/` — 源文件目录，一卡一 Markdown + 强制 YAML frontmatter：
  - `engines/` — Web3D / WebGPU / 物理 / 音频 / 压包 / 桌面原生运行时
  - `water-vfx/` — 风格化水体、焦散、离线流体、天气地表与 VFX
  - `assets/` — 实核 `CC0` / `CC BY` / `Apache-2.0` 免费商用素材与 AI 3D 工具
  - `pipelines/` — 风格化 3D 生产路径、单开关 Look-Dev 调参、零本地占盘存储法
  - `blacklist/` — 实核商用协议雷区（Prosperity 3.0 / 地域限制权重 / NC 权重等）
- `vocab/` — 受控封闭标签词表（`tags.json`）与中英同义词映射（`synonyms.json`）
- `scripts/kb.py` — 纯 Python 3 标准库 CLI（`build` / `query` / `show` / `lint`）

## Adding or Updating Entries

1. 在 `entries/<domain>/<kebab-id>.md` 新增或编辑卡片（`tags` 必须命中 `vocab/tags.json`）。
2. 运行 `python3 scripts/kb.py build && python3 scripts/kb.py lint` 刷新生成物并通过门禁。
3. Push 后 GitHub Actions 会自动校验 Schema、词表、敏感词隔离与生成物一致性。

## License

Knowledge base text & scripts are released under [MIT](LICENSE). Each linked upstream project/asset retains its own verified license documented in its card.
