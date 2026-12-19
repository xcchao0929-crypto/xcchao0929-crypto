<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-19（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **352,090 ★**（+1,184）· Top10 合计 **4,868**（202.8 星/小时，−0.94%）· 预测 **14/22 · 63.6%**
> 🔥 **`claude-code-best-practice` +1,048 连续第三天千星**（Trending 1,184 + 12-18 提交 v2.1.352）· ⚠️ `openai/plugins` +723（+6.40%）「三连破千」落空 · `Decepticon` +787（+4.09%，掉出 Trending）
> 🆕 **Trending 挖到 `Leonxlnx/cinetic`**（4,085，Trending 677，taste-skill 同作者）：Cinetic Studio——代码化「电影感短片」skill → 跟踪池 **103 → 104**
> 🎯 `taste-skill` +602（v2.6.0 发布余波 + 同作者 Cinetic 联动）· 📉 `hyperframes` 第六天 +521（新发 v0.10.49 未止跌）· `gemini-skills` +598（+9.96%）
> ✅ 预测 14/22：8 条落空 → **§65 统一预测带宽 / §66 事件认定看 36h 内 commit·release**（回算昨日 22/22 全命中）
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
