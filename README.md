<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-12（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **345,078 ★**（+601）· Top10 合计 **4,237**（176.5 星/小时，**−12.0%**）· 🎯 **预测 8/10**
> 📉 大盘跌破 12-10 低点 → 高位震荡下沿被击穿，但还没到「连续两天同向」，**明天判决**（<4,000 转势 / >4,600 仍震荡）
> 🎯 **`ponytail` 逆势 +888 当日第一**：新技能 `/ponytail-task-to-pr`（无 release，纯功能发布脉冲）
> ⚠️ **`cloudflare/security-audit-skill` 连两天放量**（+551 → +1,043），仓库侧无动作 → **原因待核实**
> 🎯 记忆/压缩类逆势加速：`hindsight` **+1,135**（v1.3.2 + skill pack）、`context-mode` **+994**（同日 2 次 release）
> 🧾 归因门槛改为**双条件**（绝对 ≥100 且涨幅 ≥8%）——`sf-skills` +154/+11.27% 是小仓噪声
> ✅ 预测 8/10：2 条落空同一个错 → **先预测大盘，个股 = 大盘 × 24 × 个股系数**（METHOD 第 43 节）
> ⚙️ **内部 10.7 秒**（昨天 8m26 墙钟被证实是后台化假象，`total_internal` 打点验证）
> 🕳️ Trending 预检 000 → 覆盖降级；`web_search` 仍 502
> 连续四十五日无断档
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
