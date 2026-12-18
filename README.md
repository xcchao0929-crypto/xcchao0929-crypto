<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-18（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **350,906 ★**（+1,230）· Top10 合计 **4,914**（204.8 星/小时，−1.76%）· 预测 **19/22 · 86.4%**
> 🔥 **`openai/plugins` +1,141（+11.23%）连续第二天放量**（两天 +2,062，Daybreak 0.1.14/0.1.15 两连发）· `mattpocock` +1,230（Trending 1,347）· `hyperframes` 第五天 +1,000（五连降）
> 🆕 **Trending 挖到 Google 官方 `google-gemini/gemini-skills`**（6,002）；搜索矩阵补 4 仓：`vercel-labs/skills` 44k（npx skills 本体）· `video-shotcraft` 27.7k（AI 视频→剪映导出）· `NVIDIA/SkillSpector` 30k（skill 安全扫描）· `microsoft/SkillOpt` 20k → 池 **98 → 103**
> ⚠️ `hindsight` +498 破上界（12-17 三提交，含 dsh memory 修复 #7680）；`janestreet` +760 无事件 → 待核实
> ✅ 预测 19/22：3 条落空同根因（未套 §57）→ **§63 机械套规则 / §64 衰减前提=无新提交**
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
