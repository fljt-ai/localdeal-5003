# 项目进度与后续交付

更新时间：2026-12-06。方向为课程 Track 1：数据库应用开发。

## 当前完成

LocalDeal 已有连接 SQLite 的网页和 Python 后端，支持访客浏览、密码登录、顾客注册、收藏、点评、个人资料、模拟购买、个人券包、授权商户核销与本人数据导出。应用结构为 16 张表和 3 个视图，包含键、外键、检查约束、索引、事务和历史保护触发器。

完成可解释推荐、群体聚餐匹配、商户经营分析、FastAPI 与 Swagger 接入、账号聚餐状态隔离、新建丰富数据的 18 家门店和商户库存调整。已通过本地回归与实际浏览器验证。并发事务实验完成 15 次独立验证。完整范围见 [架构升级](ARCHITECTURE-UPGRADE.md)、[智能功能设计与验证](SMART-FEATURES.md) 和 [原验证记录](../database/docs/VALIDATION.md)。

启动、示例账号、备份和重新运行步骤见 [README](../README.md)；操作顺序见 [演示指南](DEMO-GUIDE.md)。

## 最终交付状态

| 工作 | 当前状态 | 需要的材料或结果 |
| --- | --- | --- |
| 本机 SQL 性能评价 | 已完成 | 三档模拟数据、21 组对照、原始样本、查询计划及图表，见 [性能评价](../evaluation/README.md) |
| 页面加载与智能推荐 | 已完成 | 三档数据、新版分数与理由的 [分页评价](../evaluation/results/insights-pagination-2026-11-27/summary.md)；仍非生产负载评价 |
| 群体聚餐与经营分析 | 已完成 | 真实 SQL 查询、前端操作、API 回归与权限检查，见智能功能说明 |
| 事务并发评价 | 已完成 | [15 次本地事务实验](../evaluation/results/transactions-2026-11-27-125150/summary.md)，每次 100 买家、10 张券；无超卖且重试不重复扣库存 |
| GitHub 仓库 | 已公开 | [fljt-ai/localdeal-5003](https://github.com/fljt-ai/localdeal-5003) 于 2026-12-06 再次验证匿名访问和下载；应用提交 `a6d100c` 的 [Project checks #35](https://github.com/fljt-ai/localdeal-5003/actions/runs/46007032806) 六项任务通过。 |
| 5–8 分钟视频 | 已完成 | [Google Drive 演示视频](https://drive.google.com/file/d/1AhjHA-QAynZ_A9GHgSM4RuOE_eB-Bt5J/view?usp=sharing)，时长 7 分 34 秒，已验证未登录可播放 |
| 课程 PDF 报告 | 已准备提交 | `LocalDeal-report.pdf` 包含问题、架构、ER、规范化、索引、查询、评价、挑战、参考及交付链接 |
| 组员资料与贡献 | 已整理 | 四位组员姓名、专业及分工见 [贡献记录](CONTRIBUTIONS.md)，学号在课程报告首页 |

说明文档和源码仓库不替代最终课程报告。提交文件 `LocalDeal-report.pdf` 通过课程平台提交，已包含仓库与视频链接；评阅期间保持两项链接可访问。

代码和报告需要由组员理解、核验，并按课程规则如实标注引用与辅助工具使用。
