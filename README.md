<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-23（10:00，窗口 24h00m）**
> Top 1 `mattpocock/skills` **355,493 ★**（+798）· Top10 合计 **4,911**（204.63 星/小时，**+13.94%**）· 预测 **24/25 · 96.0%**
> 📈 **大盘 +13.94%**（4,310 → 4,911），十仓 8 升 2 降，回到 4,900 上方
> 🔥 **`ui-ux-pro-max` +905（+0.54%）** → 167,399 ★ —— 预测唯一落空（204~612），事件型上界 ×1.5 被击穿 → 新增 **§72 事件型上界 → ×2.5**（回算 25/25）
> 🆕 **`cinetic` 连涨第五天 +1,514（+16.85%）** → 10,499 ★（36h 无提交/无 release；12-21 起 37 条社区 PR/issue）
> 📌 `sickn33` +769（v23.1.0）· `Decepticon` +743 · `hyperframes` +626（v0.10.63）· `anthropics/skills` +359（claude-api 更新 Opus 5.6）
> ⚠️ Trending 不可用（12-21 后再次）→ 发现降级 12 组搜索、池 106 不变；2 只新入池仓首日（scenario 5,974 · MengTo 13,192）
> ⚠️ 判决题 0/4：4 条实际都在区间内，阈值设在区间中上部 → 下期阈值贴边界/区间外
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
