# 图书馆图书管理系统 · Library Analytics System

一个带**数据分析能力**的全栈图书馆管理系统：从图书/借阅/用户管理，到 RFM 用户分群、借阅量预测与 ECharts 可视化看板。

> 个人项目 · Python Flask + SQLite + ECharts + scikit-learn · 54 个源文件

## 一句话定位

把电商里成熟的 **RFM 用户分群** 和 **时间序列预测** 迁移到图书馆场景，用可解释的模型回答"谁是高价值读者""下周借书量会是多少"——一个面向数据岗能力展示的全栈作品。

## 它能解决什么

传统图书馆系统只做"借还登记"，馆藏利用情况、读者活跃度、借阅趋势都看不见。这个系统在完整业务功能之上，补了一层分析能力：

- **管理者**看得到 7 天借阅趋势、分类分布、热门图书 TOP5
- **运营者**能把读者按价值分成 6 群，针对性做阅读激励
- **决策者**能拿到带置信区间的借阅量预测，而不是拍脑袋

## 核心：三个数据分析模块

### 1. ECharts 可视化看板 `/dashboard`
- 7 天借阅趋势（折线 + 面积，按日聚合 + 缺日补零）
- 分类借阅分布（饼图）、热门借阅 TOP5（条形图，前三名高亮）
- **局部刷新**：用 `fetch("/dashboard/api/data")` 替代整页 reload，避免销毁 ECharts 实例；JSON 端点与模板初始渲染共用 `_collect_dashboard_metrics`，保证数据同源

### 2. RFM 用户分群 `/analysis/rfm`
把电商 RFM 模型迁移到图书馆：
- **R**ecency = 最近一次借阅距今天数（越小越活跃）
- **F**requency = 累计借阅次数
- **M → Breadth** = 借阅涉猎的不同分类数（图书馆无货币维度，用阅读广度替代）
- 按四分位数分 6 群：Champions / Loyal / Potential / At-risk / Lost / Inactive
- 零借阅用户直接归 Inactive，不参与分位计算（避免污染阈值）
- 可视化：散点图 + 饼图 + 用户明细表

> **设计决策**：M 维度选"涉猎分类数"而非"借阅时长"——后者依赖 `return_date`，活跃借阅为 NULL 会引入偏差；"按时归还率"是质量指标，与 Frequency 语义重叠。广度与电商消费广度语义一致，且与 Frequency 正交。

### 3. 借阅量预测 `/analysis/prediction`
- **模型**：线性回归（趋势项 + 星期二~星期日 one-hot，以周一为基准防共线性）
- **理由**：图书馆流量有强星期效应，线性回归能捕捉周季节性且系数可解释；ARIMA 对小数据过度工程，需平稳性检验
- **置信区间**：残差标准差 × 1.96（95% CI，统计上诚实）
- **可视化**：实际值 + 历史拟合 + 预测值 + CI 阴影带；星期系数卡片可现场演示"周末 vs 工作日"效应
- **边界**：历史不足 14 天返回 error，不强行预测

## 技术栈

| 层级 | 技术 |
|---|---|
| 后端 | Flask 3.x · Flask-SQLAlchemy · Flask-Login |
| 数据库 | SQLite（可切 MySQL/PostgreSQL via `DATABASE_URL`） |
| 前端 | Bootstrap 5 · Jinja2 · ECharts 5.4 |
| 数据分析 | scikit-learn · numpy · pandas |
| 工程化 | Docker · pytest · Git |

## 工程与安全亮点

- 蓝图模块化架构 + services 分层
- 密码加密存储（Werkzeug）、密码复杂度校验、登录失败锁定（5 次锁 15 分钟）
- CSRF 防护（所有 POST 校验 Token）、Session 安全（HttpOnly + 登录后重新生成）
- 安全响应头、请求频率限制（60 次/分钟）
- `BEGIN IMMEDIATE` + 指数退避重试解决 SQLite 并发锁；`with_for_update` 行级锁（迁移后自动生效）
- 操作审计日志，可追溯所有关键操作

## 如何运行

```bash
pip install -r requirements.txt
python init_db.py          # 初始化数据库与演示数据
python app.py              # 启动，默认 http://127.0.0.1:5000
```

管理员账号首次启动时创建，密码通过环境变量 `ADMIN_PASSWORD` 设置（**不要使用代码中的默认值上生产**）：

```bash
export ADMIN_PASSWORD="你的强密码"
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(64))')"
```

演示账号见初始化脚本输出。分析看板入口：`/dashboard`、`/analysis/rfm`、`/analysis/prediction`。

也可 Docker 启动：`docker compose up --build`

## 测试

```bash
pytest -q
```

## 设计取舍

- **为什么 SQLite**：免安装、便于演示；生产环境通过 `DATABASE_URL` 切换，代码无需改动
- **为什么用线性回归而非 ARIMA**：见上文"借阅量预测"，核心是**可解释 + 小数据不过度工程**
- **为什么 RFM 的 M 用广度**：见上文设计决策

## 已知局限

- 演示数据为脚本生成，非真实馆藏流水
- 预测只捕捉星期效应与线性趋势，不含节假日/考试周等特殊事件
- 未做用户级的推荐系统（可作后续扩展）

## 关于

数据科学与大数据技术专业学生作品。项目重点不在"功能多"，而在**每个分析决策都能讲清为什么**——这是数据岗面试真正考察的东西。
