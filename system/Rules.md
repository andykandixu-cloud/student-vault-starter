---
Type: "note"
---
# 一件事只维护一处

## 该放哪里？

- **一条作业只有一个文件**：`tasks/` 下以 `TaskID`（云谷课堂的 `taskPublishId`）为身份，文件名 `tasks/<TaskID> - <短标题>.md`。
- **截止日期变更**：找到原任务文件，改 frontmatter 的 `Due`，并在「变更记录」表追加一行（日期 / 旧值 / 新值 / 来源）。**不新建文件、不新建第二个任务。**
- **反馈**：一条任务/课程一份 `feedback/` 文件，写下「下一步做什么」，并链接到任务。
- **课程**：长期信息（老师、上课时间、作业入口）放 `courses/`，不要重复写在每个任务里。
- **人**：只记角色、协作事项和待确认；不写成绩、联系方式、健康、家庭等隐私。
- **可复用资料**：只存一份到 `resources/`，其他地方链接它。
- **不确定**：进 [[Capture]]，周五再分。建页前先搜索 `TaskID` 和标题，避免重复。

## 属性速查

| 字段 | 含义 |
|---|---|
| `Type` | task / feedback / course / person / note |
| `Status` | Todo → Doing → Waiting → Done（不再做用 Dropped） |
| `TaskID` | 云谷课堂 taskPublishId，唯一身份，不可改 |
| `Course` | 课程名 |
| `Due` | 截止时间 YYYY-MM-DD HH:MM |
| `Priority` | High / Medium / Low |
| `Updated` | 最后核对日期 YYYY-MM-DD |
| `Source` | 原始消息/课堂页面链接或消息 ID |

日期统一 `YYYY-MM-DD`；不确定就留空，不要猜。

## 信息边界

- 这个库是要分享的模板：只用占位符，不放真实姓名、成绩、课堂消息、聊天记录、账号密码。
- 分享 = 从空目录挑内容，而不是把真实库打包。

返回 [[Start Here|使用指南]]
