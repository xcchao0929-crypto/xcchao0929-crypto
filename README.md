<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-11（10:00，窗口 24h07m）**
> Top 1 `mattpocock/skills` **344,477 ★**（+793）· Top10 合计 **4,815**（199.6 星/小时，**+1.37%**）· 🎯 **预测 8/11**
> 📈 全池回升：昨天 −10.6% 是**单日噪声**，两天合看在 195~200 星/小时震荡，不是转势
> 🎯 **`archify` 判决日 +555**：边际递减成立（峰值 905 → 555），但**「上限 2,600 星」被我自己的数据证伪**（五天 +3,724）→ 真正的天花板来自主题空间耗尽
> ⚠️ **`gstack` +332 破上界**：24h 内 **2 次 release** → 高频发版型必须按发版日算上界
> 🎯 **`janestreet` 退潮深化 +0.69%**：无来源增长的衰减速率首次定标 **≈每 3 天减半**
> 🕳️ Trending 又补两类盲区：官方 skill 仓（`forcedotcom/sf-skills` **269 skills** / Apache-2.0，星数阈值抓不到）与 DSH 插件（`dsh-our-free-model` 96,878★，**NOASSERTION 账号池风险，不建议装**）
> 跟踪池 **88 → 91** · 名次连续第 25 日零变动 · 全池零负增长第 5 天
> ⚙️ 段和 **38.4s**（墙钟异常是后台化假象，已加内部计时）
> 🕳️ `web_search` 后端仍 502 → 无仓库内证据的归因一律「待核实」
> 连续四十四日无断档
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
