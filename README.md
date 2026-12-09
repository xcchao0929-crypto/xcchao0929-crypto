<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-09（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **342,926 ★**（+834）· Top10 合计 **5,316**（221.5 星/小时）· 🎯 **预测 9/11**
> ⚠️ **`pushed_at` 陷阱第二例，并修正了自己昨天的错**：`superpowers` `pushed_at` 12-08 但 **main 自 11-03 零提交（36 天）**——昨天写的「恢复提交」其实是**分支**提交（仓库 100+ 分支）。Top 3 里两个中招（ECC 18 天 / superpowers 36 天）→ **「增量大 + pushed_at 新」必须先查默认分支**
> 🎯 **`archify` 第三天 +826**：三天 +849 / +905 / +826 = **+2,580，同期功能提交 0**；SEO 矩阵从「AI 编码工具」扩到 **LangGraph / MCP TypeScript SDK / OpenAI Codex**（同一模板换主题）→ 资产型分发模型连续三天命中，但「能证明动作、不能证明因果」
> 🎯 **`obsidian-skills` 第二样本贴边落空**：预测 280~480、实际 **+273**（差 7 星），340 → 342 → 273 **在减速** → 宿主模型**不立住**；同时查出仓库已迁到 **`obsidianmd/obsidian-skills`**（官方组织，旧名 301）
> `ui-ux` +628 **回到真实修复**（`fix(cli)` / `fix(design-system)`）——与 archify 的 SEO 提交形成对照
> 📋 清单层 `VoltAgent/awesome-design-md` **137,579（+706）** 回落，仍清单第一
> ✅ 名次连续第 23 日零变动，全池 82 仓库零负增长第 3 天
> ⚙️ Trending **连续第四天**不可达，5 秒预检生效，全程 **10.8 秒**
> 🕳️ `web_search` 后端 502 → 无仓库内证据的归因一律「待核实」
> 连续四十二日无断档
<!-- LATEST:END -->

---

## 📬 GitHub 最火 AI 插件 / Skill 日报

每天北京时间 **10:00** 自动跑一次：抓 GitHub 上最火的 Agent Skill / 插件，附安装命令与可用性判断，然后归档成一篇带日期的 markdown。

- **口径**：仓库总 star 数（非期间增量），每期标注抓取时间戳
- **范围**：以 skill / 插件为主题的仓库；纯 awesome 清单另列
- **判断**：区分 `已验证`（安装命令取自 README）与 `待核实`（未实测或依赖第三方额度）

> 仓库目前为 **private**：日报会持续积累，内容稳定后考虑公开。

---

## 🧭 关注方向

| 方向 | 说明 |
|---|---|
| Agent Skills | 可组合的 SKILL.md 技能包、插件市场、harness 兼容性 |
| 内容与投放 | 营销类 skill、去 AI 味写作、短视频选题研究 |
| 知识管理 | Obsidian / 结构化笔记 / 增量归档工作流 |

---

## 🛠 本地起一套

```bash
# 只要榜单，不用装任何东西：每天 10:00 来看这个主页的「最新一期」
# 想自己复现一期：
curl -s "https://api.github.com/search/repositories?q=agent+skills+in:name,description&sort=stars&order=desc&per_page=15"
```

---

<sub>自动更新 · 数据源 GitHub Search API</sub>
