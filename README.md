<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-15（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **347,245 ★**（+881）· Top10 合计 **4,925**（205.2 星/小时，**+0.96%**）· 🎯 **预测 18/19**
> ✅ **Trending 停 3 天后恢复**：一次挖回 6 个大仓（hermes-agent 272k · free-claude-code 80k · shannon 54k · llmfit 40k · openai/skills 29.9k · cursor/plugins 24.8k）
> ⚠️ **`openai/skills` 已官方弃用** → 当前入口 `openai/plugins`（8.8k）——高星 ≠ 可用
> 🔥 **`hyperframes` 第二天 +2,300**（两天 +4,883），趋势确认；Trending 1,514 与自算差 34%（UTC 自然日口径）
> 🎯 `ponytail` 第四天 +1,148（开始减速）· `context-mode` 第五天 +1,211 · `cloudflare` 第五天 +607（单峰衰减）
> 🆕 **`doorlessai/stickman-video-director` 11,783**：脚本→火柴人动画视频（配音/字幕/音效/20 风格，MIT）→ 抖音/口播链路直接可用
> ⚠️ `free-claude-code` 80k：61 家 provider + 免费额度，与 `dsh-our-free-model` 同类风险 → 建议一起审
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
