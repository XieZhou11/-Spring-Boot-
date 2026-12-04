# T-038 图片上传与查阅界面测试记录

- **关联任务** [T-038](../development/tasks/T-038-attachment-and-review-ui.md)
- **环境** Node 24.22.2、npm 11.19.1、Edge 和 Chrome。浏览器用例在独立前端端口运行，使用模拟 HTTP、WebSocket 和样图。

| 日期 | 测试项与命令或操作 | 结果 | 简要说明 |
| --- | --- | --- | --- |
| 2026-11-30 | 修改前运行聊天与举报回归 | 失败 | 历史阅读位置由 771 像素跳到 1156 像素。点击第 20 条举报后，详情标题与视口无交集。 |
| 2026-11-30 | `npm run test:e2e -- frontend-audit-interactions.spec.ts frontend-list-navigation.spec.ts frontend-layout-followup.spec.ts conversation-chat-ui.spec.ts chat-keyboard.spec.ts order-detail-navigation.spec.ts` | 57 项通过 | 验证两处滚动问题及相关页面。覆盖选图、拖放、上传失败重选、封面排序、窄窗预览、移除后的焦点、补证草稿隔离和订单状态。 |
| 2026-11-30 | `npm run test:e2e -- frontend-layout-followup.spec.ts --grep '后台举报队列最后一项'` | 1 项复测通过 | 1366 像素下详情、筛选和分页同屏。920 像素单栏中打开第 20 条举报后，焦点和视口落在详情。 |
| 2026-11-30 | Chrome 加载作品与后台举报页面并截屏 | 通过 | 在 1366、390 像素宽度核对作品主图、封面、前移后移和添加入口。在 1366 像素宽度打开队列末项并核对详情位置。 |
| 2026-11-30 | `npm run lint -- --ignore-pattern 'test-results-*/**'`、`npm run build -- --outDir <临时目录>`、`git diff --check` | 通过 | 首次 lint 扫到了历史生成的测试缓存，复测排除该目录。构建包含 TypeScript 检查。 |
| 2026-11-30 | 真实 MySQL、OSS 及全量浏览器业务验收 | 未执行 | 本次验证关注前端上传、状态反馈和阅读位置，相关浏览器场景使用模拟接口。 |
| 2026-12-01 | `node node_modules/@playwright/test/cli.js test frontend-layout-followup.spec.ts frontend-list-navigation.spec.ts --grep '图标互动\|提交结果未知\|无障碍树的互动\|评价举报补证\|所选举报'` | 首次窄窗检查失败，修正后 5 项通过 | 隐藏的附件标题原先撑出 390 像素视口。复测检查 740 × 790 和 390 像素布局、点赞收藏切换、图文发表评论、读取失败重试和举报补证。Edge 使用模拟接口。 |
| 2026-12-01 | `node node_modules/eslint/bin/eslint.js src e2e vite.config.ts playwright.config.ts eslint.config.js --max-warnings 0`、`npm run build`、`git diff --check` | 通过 | 默认 lint 扫到历史生成的浏览器测试缓存，复测覆盖前端源码、测试和配置。构建包含 TypeScript 检查。 |
