<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-06（10:22，窗口 24h22m）**
> Top 1 `mattpocock/skills` **340,543 ★**（+964）· Top10 合计 **4,633**（190 星/小时）· 🎯 **预测 9/11**
> 🔥 **`Claude-BugHunter` 十二连爆终结，断崖 −67%**：+808 → **+266**（35,588），十二天累计 +19,366。归因查得实——12-03 后提交退化为 `chore: regenerate skill index` / `docs/lint` / `docs(changelog)`，release 仍 v2.1 → **安全类爆红靠「每个新 GHSA」，不靠声誉**
> 📌 **发现矩阵第 5 次修正**：清单层结构性缺口——`VoltAgent/awesome-design-md` **★134,885**（134 个 DESIGN.md，topics 明写 `awesome-list`）此前完全没进视野，新增 **L 组 `awesome in:name stars:>50000`**
> 🆕 K 组第一个真收获：`hugohe3/ppt-master` **★82,591**（Claude Code plugin marketplace，PDF/DOCX → **原生可编辑** PPTX + 模板 + 旁白音频）
> ✅ `gstack` +95 且发 v1.109.0.0 → 昨日 −875 确认为**单仓库回收**
> 🔴 `janestreet/agent_skills` +662（+4.12%）连续第七天异常，全部提交只有 3 个
> ⚙️ 取数 9m20s 事故 → 定位为串行查询 + 单条 40s×3 重试叠加，改 5 路并发 + 分阶段计时，实测 **13 秒**
> 连续三十九日无断档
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
