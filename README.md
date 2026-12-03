<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-03（10:00，标准 24h 窗口）**
> Top 1 `mattpocock/skills` **337,940 ★**（+733）· Top10 合计 **5,398**（折 225 星/小时，昨 174）· 🎯 **预测 9/10**
> 🏁 **名次零变动纪录停在十九天**，一天换两处位：`ponytail` 反超 `anthropics/skills`（**只差 24 星**，未预测到）、`taste-skill` 反超 `caveman`（差 254，已预测）
> ✅ `obra/superpowers` **+865** 证实昨天的 −252 是一次性「回收」而非降温（Trending 今日 973，仓库仍零提交）
> 🔥 `Claude-BugHunter` 九连爆 +1,409（33,231），今天 6 个提交**全是门面活**（banner 重渲染 / 文档死链 / 许可证 / CI 断言），无功能无安全修复、release 仍 v2.1 → **爆红后第一反应是补外部可见性**
> 🆕 唯一新发现：`ScrapeCreators/social-media-research-skills` 8,638（13 个社媒研究技能：广告库拆除 / 爆款帖 / 达人筛选；**需付费 API + 3 个月未更新**，先读结构别急着装）
> 🔴 `janestreet/agent_skills` 三日减速：+1,037 → +450（+3.16%）
> 连续三十六日无断档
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
