<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-21（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **353,889 ★**（+797）· Top10 合计 **4,122**（171.75 星/小时，−3.31%）· 预测 **24/25 · 96.0%**
> 📉 **大盘四连跌**（4,263 → 4,122），创 12-05 以来新低；十仓 7 降 3 升，名次连续第 35 日零变动
> 🔥 **`cinetic` 连续第三天 +1,610（+29.94%）** → 6,987 ★（sickn33 同日 README 换成 Cinetic 片头导流）；`sickn33/agentic-awesome-skills` +641
> ⚠️ `hyperframes` 一天连发 **5 个 release（v0.10.54~.58）** 仍只 +460、未回 500；`janestreet` 无事件反弹 **+205** 打破衰减预测 → 新增 **§70 无事件连涨仓不套衰减带**（回算 25/25）
> ✅ 预测 24/25：唯一落空 janestreet（40~115 → 205，×1.78）；判决题 3/4 兑现
> ⚠️ **Trending 连续第 2 日不可用**（预检 github.com 000）→ 发现降级为 12 组搜索，池 104 仓不变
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
