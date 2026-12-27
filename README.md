<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-27（10:27，窗口 24h10m）**
> Top 1 `mattpocock/skills` **358,094 ★**（+558）· Top10 合计 **4,506**（186.4 星/小时，**−12.57%**）· 预测 **24/25 · 96%**
> 📉 **大盘跌至 12-22 以来最低**（5,154 → 4,506）；十仓 4 升 6 降；名次连续第 41 日零变动
> 🔥 **`Agent-Reach` +1,573** → 125,234 ★（36h 无提交、无 release → 原因待核实）；`ui-ux-pro-max` +1,209（5 提交）· `cinetic` +786（v3.1.0，信息边界）· `Decepticon` +581 · `hyperframes` +567（v0.10.75）
> ⚠️ Trending 不可用（预检 000）· 抓取 1,555 秒延迟 27 分钟，新增 **§76 抓取延迟口径**；119 正/1 零/0 负；无新增 ≥2k 候选；预测 24/25，判决题 1/4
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
