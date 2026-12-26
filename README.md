<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-26（10:16，窗口 24h16m）**
> Top 1 `mattpocock/skills` **357,536 ★**（+584）· Top10 合计 **5,154**（214.75 星/小时，**−3.08%**）· 预测 **25/25 · 100%**
> 📉 **大盘连涨四日后回落**（5,318 → 5,154），仍为历史第 3 高；十仓 4 升 6 降
> 🔥 **`ui-ux-pro-max` +1,704（+1.00%）** → 171,844 ★（5 提交；Trending 不可用），连涨第四日；`ECC` +794 · `hyperframes` +447（v0.10.73）· `Decepticon` +352 · `stickman` +351 · `impeccable` +305
> 🆕 **§73 二次触发**：6 仓入池（池 114 → **120**）——`prompt-master` 17,450 · `Agent-Skills-for-Context-Engineering` 18,583 · `Skill_Seekers` 15,552 等；今日新候选 `gamedev-skills/awesome-gamedev-agent-skills` 18,122 · `Visualize` 3,028
> ⚠️ Trending 不可用（预检 000）；新增 **§75 候选登记门槛 ≥3k → ≥2k**；预测 25/25，判决题 2/4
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
