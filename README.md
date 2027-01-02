<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2027-01-02（10:11，窗口 24h02m）**
> Top 1 `mattpocock/skills` **364,915 ★**（24h +1,277）· Top10 24h 合计 **4,958**（206.2 星/小时，较 01-01 48h 日均 5,360 **−7.50%**）· 预测：**24/25 兑现**（唯一落空 `hindsight`：预测 76~382，实际 +1,607）
> 📉 十仓 10 升 0 降，名次与 01-01 一致（按日计连续第 47 日零变动）；120 仓 118 正 / 1 零 / 1 负（零负增长连续 2 日后中断）
> 🔥 **`hindsight` +1,607（+2.08%）→ 79,032 ★**（36h 仅 1 条 chore(deps) 提交、无新 release，原因待核实 → 新增 §80）· **`Decepticon` +1,086（+3.27%）**（36h 289 提交 + v3.0.0）· **`janestreet` +786（+3.36%）**（0 提交）· **`SkillEvaluator` +588（+11.01%）**（60 提交）· **`hyperframes` +615**（83 提交 + v0.10.86）· **`graphify` +538**（18 提交 + v0.9.140）· **`archify` +509**
> ⚠️ Trending 不可用（github.com 预检 000）· 12 组搜索 235 去重 / 142 池外 · 新候选 2 个（`nb3-pixel-craft` 2,356、`P-Accept` 2,089，未入池）· **新入池 `wet-pixels` 5,333（池 120→121）** · 抓取内部 11.3 秒（trending 5.0 / repos 6.4 / search 4.8）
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
