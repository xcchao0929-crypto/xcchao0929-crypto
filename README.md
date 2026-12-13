<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-13（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **345,675 ★**（+597）· Top10 合计 **4,821**（200.9 星/小时，**+13.8%**）· 🎯 **预测 10/16**
> 📈 大盘反弹回 4,821 → 昨天的判决日判完：**震荡，未转势**；四天形态 4,750/4,815/4,237/4,821 是高波动区间
> 🎯 **`ponytail` +1,214 破 1,200 门槛**：新技能 → **v5.4.0 release** → README 流程图/多语言，三天 +2,102（事件第三段：文档扩散期）
> 🎯 **`archify` 反弹 +1,038**：真机制是 **Yuzuapi 成为第二家付费赞助商** + 三条 SEO 页——「赞助位是分发证据」第二例，且可货币化
> ⚠️ **`cloudflare/security-audit-skill` 连续第三天放量**（+551 → +1,043 → +1,032），仓库侧无动作 → **原因待核实**
> ⚠️ **`karpathy` +518，但最后提交 2026-04-20（7 个月前）** → 纯外部驱动，待核实
> 🎯 记忆/压缩类继续：`hindsight` **+1,167**（无事件）、`context-mode` **+1,059**（12-12 三连发）
> 🎯 落空的 6 条同根：事件脉冲是 **2~3 天复合脉冲**，不是次日回落；大盘区间要给 ±15%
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
