# 开发与任务管理

本目录维护开发任务与专项修复入口。业务任务按可验收的结果划分，记录需求、实现、验证和交接。

CraftFlow 前端后续修复按清单中的复现步骤、通过标准与回归检查开展。 [CraftFlow 前端后续问题清单](<CraftFlow 前端后续问题清单.md>)

## 当前记录

[T-038 图片上传与查阅界面优化](tasks/T-038-attachment-and-review-ui.md) 覆盖表单上传、聊天历史阅读、后台举报队列和订单状态反馈。 [测试记录](../testing/T-038-attachment-and-review-ui.md)

[T-037 聊天输入与发送](tasks/T-037-chat-composer-send.md) 覆盖隐藏输入框滚动条、键盘发送和选图直发。 [测试记录](../testing/T-037-chat-composer-send.md)

[T-036 历史返回与聊天相册入口](tasks/T-036-contextual-navigation-chat-icon.md) 覆盖详情回退、列表上下文恢复和聊天选图图标。 [测试记录](../testing/T-036-contextual-navigation-chat-icon.md)

[T-035 交易会话界面](tasks/T-035-conversation-chat-ui.md) 涵盖头像续签、时间分组、交易卡片与聊天附件操作。 [测试记录](../testing/T-035-conversation-chat-ui.md)

[T-034 演示页面交互与订单导航](tasks/T-034-craftflow-demo-ui-feedback.md) 涵盖筛选、独立订单资料页、会话返回及创作者工作台。 [测试记录](../testing/T-034-craftflow-demo-ui-feedback.md)

[T-033 CraftFlow 前端审查问题修复](tasks/T-033-craftflow-frontend-followup.md) 覆盖布局、交互、路由的修复和逐项验收。 [测试记录](../testing/T-033-craftflow-frontend-followup.md)

[T-028 现货普通售后与恢复直购](tasks/T-028-stock-refund-recovery.md) 对应后端专项审查第一批。

[T-029 现货快照图片与后台查证](tasks/T-029-stock-snapshot-evidence.md) 对应后端专项审查第二批。

[T-030 存量品类与定标截止](tasks/T-030-category-continuity-quote-deadline.md) 对应后端专项审查第三批。

[T-031 评论锁序与图片输入](tasks/T-031-comment-lock-image-validation.md) 对应后端专项审查第四批。

[T-032 订单日期、交易通知与资金看板](tasks/T-032-trade-dates-notifications-dashboard.md) 对应后端专项审查第五批。 [测试记录](../testing/T-032-trade-dates-notifications-dashboard.md)

[T-027 CraftFlow 第 7 批](tasks/T-027-craftflow-cutover.md)覆盖全站联验、新版切换和旧书签兼容。 [测试记录](../testing/T-027-craftflow-cutover.md)

[T-025 CraftFlow 第 5 批](tasks/T-025-craftflow-after-sale-reviews-consent.md)覆盖定制普通售后、模拟结算查询、订单评价和定制成品案例。 [测试记录](../testing/T-025-craftflow-after-sale-reviews-consent.md)

[T-023 CraftFlow 第 3 批](tasks/T-023-craftflow-requests-quotes-messages.md)覆盖定制需求、报价定标、会话与系统通知。 [测试记录](../testing/T-023-craftflow-requests-quotes-messages.md)

[T-024 CraftFlow 第 4 批](tasks/T-024-craftflow-orders-payment-fulfillment.md)覆盖现货直购、现货与定制订单、模拟支付与履约。 [测试记录](../testing/T-024-craftflow-orders-payment-fulfillment.md)

[T-022 CraftFlow 第 2 批](tasks/T-022-craftflow-account-works.md)覆盖个人中心、创作者入驻、品类与审核、作品管理和互动。 [测试记录](../testing/T-022-craftflow-account-works.md)
[T-021 CraftFlow 第 1 批](tasks/T-021-craftflow-auth-discovery.md)覆盖认证、公共导航、作品广场及详情，复用现有会话、作品和交易接口。 [测试记录](../testing/T-021-craftflow-auth-discovery.md)

已有 [T-001 后端账号注册、登录与找回密码](tasks/T-001-backend-auth.md)及 [T-002 认证页面联调](tasks/T-002-frontend-auth.md)，覆盖真实接口、会话与登录/注册/找回页面；QQ/163 公网收件及找回密码补充验收已由用户于 2026-11-23 手动验证通过，保留原实现与回归。后续业务功能按[任务模板](tasks/TASK_TEMPLATE.md)创建独立验收任务。

[T-003 个人资料与收货地址](tasks/T-003-personal-center.md)已完成前后端、MySQL、浏览器及真实 OSS 云端联调，状态为已完成；实际结果维护在同一测试记录。

[T-004 创作者入驻与管理员审核](tasks/T-004-creator-onboarding.md)覆盖申请撤回与补正、私有图片、收款资料加密、审核与历史比较、两级品类、身份切换和系统通知；任务内维护接口及交接，实际结果见对应测试记录。

[T-005 作品发布、审核与浏览](tasks/T-005-work-publication.md)已完成创作者草稿与发布、管理员审核、首页、作品详情及基础创作者主页；后端完整测试 122 项、浏览器回归 29 项通过，结果见[测试记录](../testing/T-005-work-publication.md)。交易设置即时更新，图文修改重新审核；交易按后续任务接入。

[T-006 作品互动与个人收藏、关注](tasks/T-006-work-interactions.md)实现点赞、收藏、图文评论、关注及个人列表；2026-11-19已按用户要求整合到当前业务分支，保留T-007—T-011。后端230项、0失败/错误、5项真实OSS条件跳过，全量浏览器58/58、前端类型/lint/构建及独立复审通过；用户已明确授权完成合并提交及推送。最终接口与集成结果见任务，验证证据见[测试记录](../testing/T-006-work-interactions.md)。

## 任务约定

[T-014 普通售后与管理员退款裁定](tasks/T-014-refund-adjudication.md)已完成普通申请、双方补证、撤回、管理员查证与原子退款。最终后端verify311项、0失败/错误、7项真实云端条件跳过，订单/退款真实OSS另行2/2、全量浏览器86/86、前端类型/lint/构建及独立复审通过，详见[测试记录](../testing/T-014-refund-adjudication.md)。已确认补证及退回核验规则同步V1.5；V7未主动迁移开发库，改动未提交。下一步为需求4.6模拟结算与收入记录，现货与评价保持后续范围。

[T-016 现货直购建单与模拟支付](tasks/T-016-stock-order.md)已完成：作品详情直购、单件库存占用、现货支付、履约定时扫描和既有发货流程已接通；真实 MySQL、订单回归、浏览器专项及前端检查通过，见[测试记录](../testing/T-016-stock-order.md)。

[T-008 前后台导航与工作区交互修复](tasks/T-008-navigation-layout.md)已完成，按用户指定原型调整后台双栏、普通用户导航、独立需求与消息中心；沿用现有接口与权限，最终浏览器 36/36、类型/lint/构建通过，见[测试记录](../testing/T-008-navigation-layout.md)。

[T-007 定制需求、需求大厅、定向邀约与沟通会话](tasks/T-007-custom-requests.md)已完成，包含前后端需求管理、大厅筛选、单人邀约、私有图片和一对一图文会话；该阶段后端verify 148项、0失败/错误、3项云端开关跳过，本任务真实OSS另行2项通过，浏览器32/32通过，见[测试记录](../testing/T-007-custom-requests.md)。与互动的集成回归见T-006；报价、对比与定标建单由T-009沿用现有会话实现。

[T-009 报价对比与定标建单](tasks/T-009-quote-award.md)已完成报价提交、撤回、私有方案图、买家对比、唯一待付款订单及取消/超时，沿用T-007会话并保持中标沟通。该阶段后端verify188项、0失败/错误、4项云端开关跳过；报价图真实OSS另行1项通过，全量浏览器44/44、前端类型/lint/构建通过，详见[测试记录](../testing/T-009-quote-award.md)。定制付款由T-011承接，履约继续独立验收。

[T-010 聊天连接可靠性与查询优化](tasks/T-010-chat-reliability.md)已完成心跳超时与有限重连、按会话合并刷新和每轮凭证查询复用。后端verify 149项、0失败/错误、3项云端开关跳过；前端检查/构建通过，36项原有浏览器流程及5项聊天专项经回归和复测验证。隔离验证范围、测试时序失败及复测结果见[测试记录](../testing/T-010-chat-reliability.md)。

[T-011 定制订单模拟支付与支付后初始化](tasks/T-011-order-payment.md)已完成付款确认、成功流水、待结算快照及固定五节点，进入PAID待开工。后端verify209项，0失败/错误、4项云端开关跳过；付款浏览器7/7，全量51/51，前端类型/lint/构建及独立复审通过，实际结果见[测试记录](../testing/T-011-order-payment.md)。确认开工、制作节点、发货履约及未开工退款由T-013承接，普通售后由T-014承接；结算执行仍待后续任务验收。

[T-012 主流程演示反馈修复](tasks/T-012-demo-feedback.md)已完成详情离页空编号请求、管理员聊天未读查询、需求与订单状态提示及订单字段排版修复，相关 25 项浏览器用例经复测通过，前端检查及构建通过；详情维护在[主流程演示报告](../testing/demo-main-flow.md)。

[T-013 定制订单履约与制作进度](tasks/T-013-order-fulfillment.md)已完成开工、五节点与补充、原子发货及更正、手动/自动收货、未开工全额退款、私有图与节点会话引用、超期提醒和需求完结。该阶段后端verify 261项、0失败/错误、6项云端条件跳过；订单图片真实OSS另行1/1、履约专项5/5、全量浏览器66/66、前端类型/lint/构建及独立审查通过，实际验证见[测试记录](../testing/T-013-order-fulfillment.md)。普通售后已由T-014接通；下一步从当前需求4.6继续模拟结算，现货和评价仍待后续任务。

- 命名为 `T-编号-英文主题.md`，编号在本目录中保持唯一。
- 需求讨论或修订、文案格式调整、目录整理、协作规则调整、技术选型、框架初始化、纯数据库或架构设计不创建任务及对应检查记录；直接修改已有需求、设计、README 或 AGENTS.md。
- 状态使用：待开始、进行中、受阻、待验收、已完成。已完成必须有实际验证记录。
- 需求引用相关章节或已有 `UC-*` 验收编号；新增规则先补充明确依据。
- 任务只维护该业务功能的目标、边界、实现、实际验证和交接，不加入无关工作日志、聊天摘要或工具操作过程。
- 任务或功能点的详细测试结果直接放在 [docs/testing/](../testing/README.md)，按日期简记测试项、通过或失败及必要说明；任务中只写总体结果和记录链接，不重复维护详细表格。
- 计划中的步骤要指向具体交付物和验证方式，任务开始后按实际情况更新。
- 完成后默认保留工作区改动，只有用户明确要求提交代码时才创建 Git 提交。未提交时记录“未提交”和相关文件，不能编造提交编号。

## 执行方式

```text
读取依据 → 明确验收 → 局部设计与计划 → 实现和检查
        → 审查与修正 → 记录证据与交接
```

业务功能任务内的常规工作连续推进。遇到无法确定且影响正确性的业务问题时记录并澄清，同时继续不依赖该结论的工作。业务缺陷先复现、定位，再修复。文档及格式修改按需检查，不另建任务或测试记录。

新聊天从任务文件恢复上下文。交接至少指出实际完成内容、执行的检查、遗留问题和下一步入口。
