<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-10（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **343,684 ★**（+758）· Top10 合计 **4,750**（197.9 星/小时，**−10.6%**）· 🎯 **预测 9/11**
> 🕳️ **Trending 停摆 4 天后复通，第一天就暴露发现矩阵第五个洞**：12 条里 3 个从未被抓到（`ruvnet/ruflo` 83k / `hindsightai/hindsight` 68k / `mksglu/context-mode` 35k）→ 补 **M 组 `topic:claude-code-skill`**（4,966 个仓库），一次挖出 6 个未跟踪仓库，跟踪池 **82 → 88**
> ⭐ **本期新增里三个正中你的主场景**：`claude-obsidian`（17,063，Obsidian 第二大脑）/ `claude-seo`（35,297，SEO 审计）/ `claude-ads`（11,671，付费媒体诊断，但**不含巨量/千川**）
> 🎯 **`archify` 第四天 +589 首破模型下界**（849/905/826/589）→ SEO 矩阵「边际递减」假设，窗口期约 3~4 天、上限约 2,600 星，明天判决
> 🎯 **`janestreet` 退潮判定成立**：+262（+1.47%），三连 <2%，仓库最后提交 11-30、零 release
> 📉 大盘同步降温：Top10 十个仓库**全部低于昨日**，无回收事件，是真实量能下降
> ✅ 名次连续第 24 日零变动，全池 88 仓库（+6）零负增长第 4 天
> ⚙️ 全程 **10.1 秒**（Trending 4.5s 首次成功 + repos 5.3s + search 4.5s）
> 🕳️ `web_search` 后端仍 502 → 无仓库内证据的归因一律「待核实」
> 连续四十三日无断档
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
