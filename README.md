<!--
  个人主页 README。只有在本仓库同时满足下列条件时 GitHub 才会渲染：
  1) 仓库名为 xcchao0929-crypto（与用户名完全一致）
  2) 仓库为 public
  3) 根目录存在 README.md
  维护方式：直接改文件 → python3 tools/gh_sync.py ...（见 workspace 说明）
-->

### 每天一份 AI 插件 / Skill 观察

<!-- LATEST:START -->
> **最新一期 · 2026-12-04（10:00，标准 24h 窗口）**
> Top 1 `mattpocock/skills` **338,640 ★**（+700）· Top10 合计 **4,974**（折 207 星/小时，昨 225）· 🎯 **预测 10/12**
> ❌ **我又用两个数据点推趋势，错了**：昨天给 `janestreet/agent_skills` 预测「涨幅回落 <2.5%」（凭 +8.13% → +3.16%），今天它 **+1,058（+7.43%）** 反弹回前天量级 → 第四次同类错误
> 📌 已立硬规则：判断减速要 **3 个连续同向点 + 累计降幅 >30%**；无提交无曝光的对象**只给方向 + 失效条件，不给数值区间**
> 🔥 `Claude-BugHunter` 十连爆 +1,283（34,514），12-03 那 6 条是**真安全修复**（leak guard / HackerOne 路径转义 / scope 截断 / Burp 配置 / diff 大小写），与前两天的门面活形成对比
> 🔥 三个「闷声涨」：`diagram-design` **+686**（**停版两天仍在涨**）· `hyperframes` +591 · `last30days` +644
> 🏁 两场缠斗都拉开：#5/#6 差距 24 → **253**，#10/#11 差距 254 → **485**——昨天的换位是震荡瞬间，不是趋势起点
> 🔴 `janestreet/agent_skills` 30 天 15,303 星、仓库仅 4 个提交、1,022 fork、78 watch
> 🔍 连续三天零新发现 → 查询矩阵覆盖率稳定，下一步防「新品类盲区」（纯 CLI 工具 / MCP server / 非英语赛道）
> 连续三十七日无断档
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
