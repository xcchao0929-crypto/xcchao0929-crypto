<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-25（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **356,952 ★**（+700）· Top10 合计 **5,318**（221.58 星/小时，**+4.95%**）· 预测 **23/25 · 92%**
> 📈 **大盘连续第四日上涨**（5,067 → 5,318），历史第 2 高；十仓 3 升 1 平 6 降
> 🔥 **`ui-ux-pro-max` +1,541（+0.91%）** → 170,140 ★（Trending 1,251 / 5 提交），连涨第三日；`ECC` +669 · `anthropics` +597 · `hyperframes` +520（v0.10.70）· `impeccable` +432 · `cinetic` +688
> 🆕 **§73 首次触发**：8 个 ≥5k 连续 2 期候选入池（池 106 → **114**）——`obsidian-second-brain` 5,783（Obsidian 持久记忆）· `blender-skills` 7,399 · `marketing-engineering-skills` 10,189 等
> ⚠️ 零负增长连续 18 天后中断（`oh-my-openagent` −4）；`gemini-skills` 落空 → 新增 **§74 衰减尾部平台化**；预测 23/25，判决题 1/4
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
