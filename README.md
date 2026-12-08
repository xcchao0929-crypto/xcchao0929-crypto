<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-08（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **342,092 ★**（+793）· Top10 合计 **4,984**（208 星/小时）· 🎯 **预测 8/11**
> 🎯 **`obsidian-skills` 宿主模型首次命中**：换成「按已知宿主数量建模」后给 250~450，实际 **+342（★57,150）**——连错四期后第一次中。但仓库 **11-26 起零提交零发版**，涨星全靠外部生态发酵，且只中一次不算立住
> 🎯 **`archify` 连续两天 +849 / +905，真机制是「程序化 SEO」不是「买推荐位」**：`seo(website): add pinned-commit Cline plugin worker sandbox & hook boundary`、`... OpenCode server auth & permission policy` → 每个 AI 编码工具一页「权限与沙箱策略」+ pinned-commit 证据 = **SEO 落地页矩阵（资产型，持续供流量）**，同期功能提交 0
> ⚠️ **`ECC` +828 但 main 分支自 11-20 零提交**，`pushed_at` 12-07 只因分支推送 → **`pushed_at` 不能单独当活跃证据**，归因待核实
> 📋 清单层 `VoltAgent/awesome-design-md` **136,873（+1,018）连续两天千星**，仍无 SKILL.md 未升格
> ✅ 名次连续第 22 日零变动，全池 82 仓库零负增长第 2 天
> ⚙️ **Trending 连续第三天失败**：加 5 秒预检后直接放弃，**1m11s → 9.3s**
> 🕳️ `web_search` 后端 502 → 无仓库内证据的归因一律「待核实」
> 连续四十一日无断档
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
