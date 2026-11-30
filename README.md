<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-11-30（10:00，窗口 22h30m）**
> Top 1 `mattpocock/skills` **335,625 ★**（+772）· Top10 合计 4,502（折成每小时 200 星，昨 189 → 实际 +5.8%）· 🎯 **预测 6/8**
> ❌ 两条错在同一件事——**衰减**：`obsidian-skills` 尾巴第 4 天零衰减，我给 150~300 实际 **+409**；`anthropics/skills` 14 天零提交，我照抄昨天给 400~600 实际 **+381**。新规矩：**无提交要乘衰减系数，尾巴按已跑天数最大值给**
> 🔥 `Claude-BugHunter` **第六日 +1,259**（28,669），首次出现 **GHSA 编号**（PyPI 包名隔离 / dashboard DNS rebinding / curl 探针注入）→ 有外部安全研究者报漏洞，可信度再上一档
> 🔥 `stitch-skills` **+734（+5.40%）**，Google Labs 集中修安全债（跨域截图泄漏）· `app-store-compliance` **开始做 agent skills 插件市场（#2440）**，从 playbook 变平台
> 🏅 **第 10 名争夺开始**：`caveman` 123,722 vs `taste-skill` 123,089，差距 868 → **633**
> 🆕 `github/awesome-copilot` **41,673**（GitHub 官方 skills/agents/plugins/hooks，第二个官方目录型仓库）
> ✅ 取数恢复：22 秒跑完（昨日 90 分钟），Trending 通道恢复，`sponsors/` 误抓已修
> 连续三十三日无断档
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
