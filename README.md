<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-24（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **356,252 ★**（+759）· Top10 合计 **5,067**（211.13 星/小时，**+3.18%**）· 预测 **25/25 · 100%**
> 📈 **大盘 +3.18%**（4,911 → 5,067），十仓 4 升 6 降，历史第 3 高
> 🔥 **`ui-ux-pro-max` +1,200（+0.72%）** → 168,599 ★（Trending 1,249 / 5 提交）；`hyperframes` +689（v0.10.67）· `ECC` +603 · `ponytail` +497 · `MengTo/Skills` +489
> 🆕 **23 个 ≥3k ★ 技能仓历史报告 0 次出现**：`obsidian-second-brain` 5,772（Obsidian 持久记忆，MIT）最贴你的库里工作流；`marketing-engineering-skills` 10,158 等 → 只登记不入池（§73）
> ✅ 预测 25/25；判决题 2/4；更正 12-23「无新的 ≥3k ★ 技能仓」说法；Trending 恢复 23 条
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
