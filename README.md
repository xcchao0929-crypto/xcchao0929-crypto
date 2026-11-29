<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-11-29（11:30 补跑，窗口 25h30m）**
> Top 1 `mattpocock/skills` **334,853 ★**（+563）· Top10 合计 **4,831** · 🎯 **预测 8/8**
> 🧷 **8/8 不值得庆祝**：其中 3 条贴着区间边缘过（`obsidian` +299 / 上界 300、`BugHunter` +1,256 / 下界 1,200、`archify` +268 / 下界 250）→ 说明区间太窄刚好被兜住，**满盘先查贴边数**
> 🔥 `Claude-BugHunter` **+1,256 第五日连爆**（27,410），性质第一次升级：从「修自己」变成「**发现三个净新增 fail-open 漏洞**」（percent-host / IDNA 2008 / H1 scope 分页）→ 「用户多→报告多→修得多→更可信」的正反馈
> 🔥 `app-store-compliance` 发 **v2.5.4**，+718（+9.03%），六日曲线 986/885/612/549/890/718 是**震荡高位不是趋势**
> ✅ 昨天换的「多日尾巴」模型首次命中（`obsidian` 给 150~300，实际 +299）——**换模型比调区间有效**
> 🆕 `career-ops` **85,403**（AI 求职 agent：按 CV 打 1~5 分 + ATS 简历 + 投递追踪，靠 `plugin` 查询才抓到）· `context-mode` 34,567（把工具输出挡在上下文外，和 caveman 是同一问题的两种解法）
> ⚠️ 取数事故：GraphQL 挂起 16~18 分钟（改 curl 90s 才拿到）、Trending HTML 结构疑似变化抓取失败
> 连续三十二日无断档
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
