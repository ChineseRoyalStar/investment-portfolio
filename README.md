# 投资组合（Investment Portfolio）

投资组合管理与分析系统：跟踪持仓、记录交易、计算收益表现，并对资产进行配置分析。

> 项目处于初始化阶段，目录骨架已建立，具体技术栈与实现待补充。开发约定见 [AGENTS.md](AGENTS.md)。

## 目录结构

```
.
├── AGENTS.md     # AI 代理工作约定
├── README.md     # 本文件
├── src/          # 源代码
│   ├── data/         # 数据模型与访问层
│   ├── portfolio/    # 投资组合核心逻辑（持仓、配置）
│   ├── performance/  # 绩效计算（收益、风险指标）
│   ├── trading/      # 交易记录与撮合逻辑
│   └── reporting/    # 报表与可视化输出
├── tests/        # 测试用例
├── data/         # 数据文件（持仓快照、行情等）
├── docs/         # 设计文档与说明
└── scripts/      # 辅助脚本
```

## 核心领域概念

| 概念 | 说明 |
|------|------|
| Account（账户） | 资金与持仓的容器 |
| Asset（资产） | 可投资标的（股票、基金、债券、加密货币等） |
| Position（持仓） | 某账户在特定时间点持有的某资产数量与成本 |
| Trade（交易） | 买入 / 卖出 / 分红 / 拆股等带时间戳的事件 |
| Performance（绩效） | 收益率、年化、最大回撤、夏普比率等派生指标 |

## 报表与工具

- [登录 / 注册页](src/reporting/login.html)：站点入口。使用 Supabase Auth 验证邮箱与密码，支持注册、忘记密码（邮件重置）；登录成功后自动进入配置计算器。未登录访问计算器会跳回登录页；认证服务不可用时可离线以本地模式使用。
- [投资组合配置计算器](src/reporting/portfolio-allocation.html)：单文件网页，浏览器直接打开。填入总资产与四类资产比例，自动计算各类资产数额；权益类再按各基金输入值换算比例并计算数额。支持将结果导出为 JSON / CSV 文件、从 JSON 导入恢复，或保存到浏览器（localStorage）以便下次打开自动恢复。
- 在线访问：已部署到 GitHub Pages（`https://<用户名>.github.io/investment-portfolio/`）。
- 云端同步（可选）：计算器内置 Supabase 登录与「保存到云端 / 从云端加载」，按用户隔离（RLS）。启用步骤与建表 SQL 见 [docs/supabase-setup.md](docs/supabase-setup.md)。

## 待决策项

技术栈、数据存储方式、支持的资产类别与市场、绩效指标口径、行情/汇率数据来源、测试与运行命令等，详见 [AGENTS.md](AGENTS.md) 的「待补充 / 决策项」。
