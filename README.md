<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-22（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **354,695 ★**（+806）· Top10 合计 **4,310**（179.58 星/小时，**+4.56%**）· 预测 **21/25 · 84.0%**
> 📈 **大盘反弹 +4.56%**（4,122 → 4,310），四连跌终止，回到 12-20 水平
> 🔥 **`cinetic` 连涨第四天 +1,998（+28.60%）** → 8,985 ★（Trending 在榜 **1,926** 交叉验证；36h 无提交/无 release，靠导流曝光）
> 🆕 **Trending 恢复（16 条）** → 新增 2 仓入池：`scenario-labs/skills`（5,721★，Scenario 官方生成类）· `MengTo/Skills`（12,496★，DesignCode 设计类）—— 池 **104 → 106**
> 📌 `Decepticon` +794、`hyperframes` +531（v0.10.59）、`context-mode` +435、`sickn33` +635（v23.0.0）
> ⚠️ 预测 21/25：4 条落空（mattpocock +9 / cloudflare +11 / hindsight +27 / openai/plugins +27）→ 新增 **§71 衰减/退潮上界 ×1.0 → ×1.2**，回算 25/25；判决题 3/4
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
