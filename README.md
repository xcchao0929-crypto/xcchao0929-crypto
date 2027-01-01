<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2027-01-01（10:09，窗口 48h09m；⚠️ 12-31 缺报）**
> Top 1 `mattpocock/skills` **363,638 ★**（48h +2,748，日均 1,374）· Top10 48h 合计 **10,720**（日均 5,360；222.6 星/小时，日均较 12-30 **−9.3%**）· 预测：⚪ **无法核验**（缺 12-31 快照，不计命中率）
> 📈 48h 窗口两日累计：十仓 10 升 0 降；名次与 12-30 完全一致（跨缺报日，按日计连续第 46 日零变动）；120 正 / 0 零 / 0 负
> 🔥 **`cursor/plugins` +3,389（+11.09%）** → 33,943 ★（9 提交，第三方插件 Twinkle AI / Financial Datasets / testee.ai / Fixus / OpenRush；无新 release）· **`mattpocock` +2,748（+0.76%）**（48h 0 提交，原因待核实）· **`Decepticon` +2,739（+8.98%）** → 33,226 ★（64 提交，无新 release）· **`impeccable` +1,627**（3 提交 + skill/cli-v4.13.23）· **`ui-ux` +1,558** · **`Agent-Reach` +1,447** · **`ponytail` +1,321** · **`hyperframes` +1,263**（94 提交 + v0.10.83/84/85）· **`janestreet` +1,194**（0 提交待核实）· **`cinetic` +1,167**
> ⚠️ Trending 不可用（github.com 预检 000）· 12 组搜索 235 去重 / 142 池外 · 新候选 1 个 `DeadInternetStudios/wet-pixels` 3,943（未入池）· 抓取内部 36.6 秒（trending 29.4 / repos 32.0 / search 4.6）· 12-31 缺报 → 窗口 48h09m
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
