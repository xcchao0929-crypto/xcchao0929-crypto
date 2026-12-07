<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-07（10:00，窗口 23h38m）**
> Top 1 `mattpocock/skills` **341,299 ★**（+756）· Top10 合计 **4,472**（189 星/小时）· 🎯 **预测 9/10**
> 🎯 **`archify` +849（★104,610）——涨的是「推荐位」不是功能**：发版后提交是 `docs(website): pause the Kimi Work featured listing and keep Devin`，官网自己在维护赞助/精选位名单 → 分发位机制第 2 类证据
> 🔥 `obsidian-skills` **三日加速 +156 → +207 → +340**（★56,808），仓库已 **11 天零提交**；连续四期低估的根因是模型错了：不该按「通道尾巴衰减」，应按「已知宿主数量」建模
> 📋 清单层首次完整登记：`VoltAgent/awesome-design-md` **135,855（+970）**，比 Top10 里 9 个对象增量都高
> ✅ 名次连续第 21 日零变动，**全池 82 仓库零负增长**
> ⚙️ 瓶颈平移：查询并发后 **Trending 独占 93%** 耗时 → 超时 60→30s + 三段并发，**2m15s → 1m10s**
> 🕳️ `web_search` 后端 502 + Trending 失败 → 无仓库内证据的归因一律「待核实」
> 连续四十日无断档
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
