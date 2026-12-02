<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-02（10:00，标准 23h59m 窗口）**
> Top 1 `mattpocock/skills` **337,207 ★**（+758）· Top10 合计 **4,177**（折 174 星/小时，昨 221）· 🎯 **预测 8/10**
> ⚠️ **三十五日来第一次掉星**：`obra/superpowers` 330,872 → **330,620（−252）**，而 Trending 今日显示 **+1,022** → 真实增长约 1,270、**回收约 1,300**；`anatomy` −94、`knowledge-work` −16 同日负增长 → 疑平台级账号清理（待核实）
> 📌 **新纪律：Trending 只看新增、看不见回收** —— 两边偏差 >5% 就当场查，别当误差
> 🔥 `Claude-BugHunter` 八连爆 +1,553（31,822），今天仍零代码、只刷新星数曲线图 → GHSA 传播第四天
> 🔥 `diagram-design` +937（版号 2.6.192）：**十天 +7,344、23 个版本** → 高频小版本胜过大版本
> 🔴 `janestreet/agent_skills` **+1,037（+8.13%）** 触发归因门槛查无原因：八天 +59.6%，唯一提交是 CONTRIBUTING.md → 疑刷星
> 🏅 第 10 名差距 **359 → 63**：`caveman` 124,244 vs `taste-skill` 124,181，明天几乎必换位
> 连续三十五日无断档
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
