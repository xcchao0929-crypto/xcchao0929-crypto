<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-05（10:00，标准 24h 窗口）**
> Top 1 `mattpocock/skills` **339,579 ★**（+939）· Top10 合计 **3,799**（剔 gstack 后 4,674，195 星/小时）· 🎯 **预测 8/12（贴边 2 条）**
> 🔍 **发现矩阵第 4 次修正**：`skill in:name` 门槛 50,000 → **15,000**，一次挖出 **11 个**从未跟踪的 skill 仓库（最大 `reverse-skill` **45,761**，89 个 SKILL.md；含 **OpenAI / Google / Vercel 三个官方目录**）→ 跟踪池 69 → **81**
> ⚠️ **`gstack` 十九日来首次负增长 −875**（142,518），但今天刚发 v1.108.0.0、12 小时 5 个提交、fork +326，**其余 68 个仓库无一负增长** → 判「单仓库回收」，非平台级、非降温，原因待核实
> 🔥 `Claude-BugHunter` 十一连爆 +808（35,322），但增量下台阶：1,283 → 808
> 🔴 `janestreet/agent_skills` +751（+4.91%），唯一提交仍是 11-30 的 CONTRIBUTING
> 📌 新观察品类：MCP server 层（`context7` 65,890 · `chrome-devtools-mcp` 60,621）· agent 人格库 `msitarzewski/agency-agents` **173,141**（22 个部门、0 个 SKILL.md，单列不入榜）
> 🧠 教训：前四天「零发现」只是「>3 万星没有」——「没发现」不等于「没有」，先查门槛盲区再下结论
> 连续三十八日无断档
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
