<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-14（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **346,364 ★**（+689）· Top10 合计 **4,878**（203.2 星/小时，**+1.18%**）· 🎯 **预测 15/19**
> 🔥 **`heygen-com/hyperframes` +2,583（+2.60%）破 10 万**：双 release + 一天多修；**HeyGen 官方 AI 视频编辑器（HTML→MP4）**，直接对口抖音/口播「素材→成片」
> 🎯 **`ponytail` 第三天 +1,399，还在加速**（888→1,214→1,399）→ **复合脉冲模型 4/4 验证通过**
> 🎯 `context-mode` **+1,212**（12-13 三连发 v2.2.18/19/20），压缩类连续第五天领涨
> 🕳️ **发现矩阵又漏 3.8 万星**：`VoltAgent/claude-code-skills` ★38,067（1000+ skills 目录）→ 建议当索引源每天扫
> 📊 **清单层首次压过技能仓**：`agency-agents` 175,101、`awesome-llm-apps` 148,002 → 技能层 Top10 与纯星数榜分开列
> ⚠️ `cloudflare/security-audit-skill` 第四天 +753 开始减速，仓库侧仍无动作 → 待核实
> 🎯 `hindsight` +577（较昨 −50%）：**同类不同命**——压缩类有发版、记忆类无事件就回落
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
