# JETTY & CLOVER — V15.1.12.2
**Bulletin form stability fix / 公告发布表单稳定性修复** · 2026-12-16

> Every element has a purpose. Every interaction has a meaning.
> 每一个元素都有存在的意义，每一次交互都有实际的价值。

以用户验收通过的 V15.1.10.6 为基线，累积发布 V15.1.11 与 V15.1.12。

- Feedback：登录成员提交建议、问题反馈或其他意见；查看本人历史、处理状态与管理员回复，或撤回。内容建议不要填写私人信息。管理员可处理反馈。无附件、邮箱或 IP 收集，无公开反馈列表。
- Bulletin：所有访客查看公告；管理员可发布、编辑、置顶、归档（仍公开可读）、移除。首次显示最多 20 条置顶与 20 条最新公告，其他历史分页可读。正文纯文本转义；不执行 HTML。
- 新增首页与页脚入口；保留 Blue Hour、圣诞树、四套主题、双语以及现有全部账户与社区功能。
- 管理权限通过 Function 服务端环境变量 JC_ADMIN_USER_IDS 按验证过的账户 ID 判断。未设置时无管理员，客户端不能自行获取权限。
- 新增 feedback、bulletins 两张表，复用原数据库、Bucket 和 Function，保持原权限与旧数据。部署前必须按 DEPLOYMENT.md 配置。
- 本地 Node 语法检查、既有社区模拟测试、治理模块双账户模拟及完整前端 VM 测试通过。真实 Appwrite Console、实际权限和浏览器/移动端仍需用户验收；未部署。

下阶段：V15.1 全量封版验收；V15.2 主题体验及成员关注系统。

## V15.1.12.1
About 新增 Friends / 友情网站：[Whistling Snow](https://whistling-snow.github.io)。该链接在新标签页打开。仅前端与文档更新，沿用 V15.1.12 Function；原配置与验收要求不变。

## V15.1.12.2
修复 Community Bulletin 发布表单触发的 JavaScript TypeError。公告发布、反馈提交和管理员处理表单改为显式分支，字段读取前进行存在性检查。仅更新 `index.html` 与文档；沿用现有 V15.1.12 Function、数据库表和权限配置。部署及验收步骤见 `DEPLOYMENT.md`。本版本尚待真实线上 Appwrite 验收。
