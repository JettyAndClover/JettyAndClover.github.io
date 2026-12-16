# V15.1.12.2 · 公告发布表单修复

本补丁针对线上控制台报错：
`Uncaught TypeError: Cannot read properties of undefined (reading 'value')`
原提交监听器在未识别为反馈提交或公告发布的情况下，会将匹配到的表单继续按管理员反馈处理表单读取 `status`、`response`。修复后改为三个明确分支，并通过 `form.elements.namedItem()` 获取字段；字段缺失时显示提示或安全退出，不再直接读取未定义对象。

## 部署步骤

1. 先备份 GitHub 仓库当前 `index.html`。
2. 用本版本 `index.html` 替换仓库根目录的 `index.html`。
3. 同步替换 `CHANGELOG.md`、`DEPLOYMENT.md`、`README.md`。
4. 提交并推送，等待 GitHub Pages 构建完成。
5. 打开 `https://jettyandclover.github.io/#bulletin`，按 `Ctrl + Shift + R` 强制刷新。

**无需重新部署 Function、修改 Appwrite 表结构、权限、Bucket 或环境变量。** 本次仅修改前端表单事件分发与字段防护。

Commit message: `fix: V15.1.12.2 prevent bulletin form TypeError`

Description: `Route feedback, bulletin, and staff-review submissions explicitly; validate named form controls before access. Fixes the undefined status/response field TypeError on the Community Bulletin page. Frontend-only; no Function or database changes.`

## 验收步骤

- [ ] 登录管理员账号，进入 Community Bulletin。
- [ ] 输入标题与公告正文，点击 Publish / save。
- [ ] 确认出现保存成功提示，公告显示在列表中。
- [ ] 刷新页面，确认公告仍存在。
- [ ] 检查 Console，不再出现 `index.html:2692` 的 TypeError。
- [ ] 进入 Feedback，确认普通提交和管理员回复流程仍可用。
- [ ] 使用普通账号确认只能阅读公告，不能看到管理员发布表单。

## 测试记录与边界

- 已对修改后的内联 JavaScript 执行 `node --check`，语法检查通过。
- 已检查提交监听器分支：公告表单、反馈表单和管理员反馈处理表单均有独立路由；字段读取前有存在性检查。
- 尚未连接真实 Appwrite 环境执行线上发布；GitHub Pages 缓存刷新、管理员权限、Function 返回结果及真实数据库写入仍需部署后验收。
- `favicon.ico 404` 与本次表单异常无关，可另行补充站点图标，不影响公告写入。

---

# V15.1.12.1 · 友情网站小更新

若已完成 V15.1.12 部署，仅需替换仓库 index.html、CHANGELOG.md、DEPLOYMENT.md、README.md；无需新增表、修改权限或再次部署 Function。Function 继续使用原 profile-initializer-V15.1.12.tar.gz。若尚未部署 V15.1.12，继续按下方原完整指南操作。

Commit message: `feat: V15.1.12.1 add friends section to About`

Description: Add a bilingual Friends section to About, link to Whistling Snow in a new tab, synchronize changelogs, preserve all existing community features. No backend changes.

验收：进入 About，切换中英双语，确认 Friends / 友情网站标题、Whistling Snow 链接、移动端不溢出、新标签打开以及站内外最新版本。外部站点内容及可用性未验证。静态结构及原有 JavaScript 无改动；前端 VM 回归通过，真实浏览器待验收。

---

# JETTY & CLOVER · V15.1.12 部署与验收
2026-12-16 · V15.1.11 / V15.1.12 累积版本

## 0. 基线核验与备份
用户已确认 V15.1.10.6 验收通过。开发使用同版实际交付文件：
- index.html 326169 bytes，SHA-256 cc1e98a6b712bba8cfa83e915fdb0fe1c2899bf876a2f5f35874bf4d583fc08b
- profile-initializer-V15.1.10.6.tar.gz 21109 bytes，SHA-256 53ddc02fc686afaae4c074e26db350ef89cb1471c0c678b4a92d5a38c31df57e
备份线上仓库及原 Function Deployment，原表、Bucket、数据不要删除。新增功能需要先配置两张表和管理员 ID，再部署 Function 与网页。

## 1. Appwrite Console：在原数据库新增两张表
数据库 ID 6b1f58ff0014435d7f91。**不要新建数据库、Bucket 或 Function。**
使用准确的 Table ID，不是自动生成的 ID。新表不要尝试修改当前业务表。

### 表一 feedback
Name：Feedback；Table ID：feedback。
Settings: Row Security ON；Table Permissions **全部留空**（不向 Any、Users 或其他客户端角色授予读取/创建/修改/删除）。Function 使用既有 rows.read/rows.write 服务端权限；由经过 JWT 验证的身份筛选本人反馈和管理员。所有新反馈行 permissions=[]，必须通过 Function 读取。禁止手动给反馈行添加公开权限。

| 列名 | 类型 | 长度 | Required | Default |
|---|---|---:|---|---|
| owner_id | Varchar | 36 | Yes | 无 |
| category | Varchar | 16 | Yes | 无 |
| title | Varchar | 100 | Yes | 无 |
| content | Varchar | 1500 | Yes | 无 |
| status | Varchar | 16 | Yes | 无 |
| response | Varchar | 1000 | No | 留空 |

全部非 Array。创建 Key index `feedback_owner`，字段 owner_id ASC；等待 Available。系统 $createdAt 用于排序，无需创建同名列。分类 suggestion/bug/other、状态 received/reviewing/resolved/closed 由服务端限定。不要使用邮箱作为 owner_id。

### 表二 bulletins
Name：Bulletins；Table ID：bulletins。
Settings: Row Security ON；Table Permissions 只允许 **Any: Read**；不要授予任何客户端角色 Create / Update / Delete。这个表只保存正式公开公告（含历史公告），不存草稿、私密公告或管理员 ID。新增行也设置 read(any)。

| 列名 | 类型 | 长度 | Required |
|---|---|---:|---|
| title | Varchar | 120 | Yes |
| content | Varchar | 3000 | Yes |
| pinned | Boolean | — | Yes |
| archived | Boolean | — | Yes |

全部非 Array。创建 Key index `bulletins_pinned`，字段 pinned ASC；等待 Available。系统 $createdAt 用于排序。归档公告仍公开可读，自动取消置顶；不需要为归档新增表。

若 Appwrite Console 实际版本要求显式组合索引来执行 owner_id/pinned 筛选与创建时间排序，先查看真实错误并按 Console 的索引提示添加支持组合查询的索引（不可自建 $createdAt 列）。本环境未在真实云端验证索引需求。

## 2. Function 管理员配置（必须）
1. Appwrite Console → Auth → Users，找到你自己的现有账户，复制 User ID（不是 Email、昵称、用户名或 project ID）。
2. Functions → 现有 profile-initializer（ID 6b20a5c7002d0b898fc0）→ Settings/Variables，添加：
   - Key: JC_ADMIN_USER_IDS
   - Value: 你的真实 User ID
   - 可选多个管理员，英文逗号分隔，例如 YOUR_ID,OTHER_ADMIN_ID（不要用示例值）。
3. 变量留空或拼错时不会开放管理员功能。管理员权限仅由服务器对已验证账户 ID 判断，不依赖客户端提交的 admin 字段、URL 或昵称。不要把管理员配置写入网页，不需要另建 API Key。变量修改后重新部署才生效。
4. 保留已验收的 Node.js 24、入口 src/main.js、Build command npm install 和原 Execute 权限（已登录用户）；保留现已有的所有 scopes，确认 rows.read、rows.write 仍开启。切勿开放匿名执行或降低旧表 RLS。
5. 在原 Function 手动上传 profile-initializer-V15.1.12.tar.gz（无需解压），等待 Active。保留旧部署以回滚。

官方参考：
- https://appwrite.io/docs/products/databases/tablesdb/permissions
- https://appwrite.io/docs/products/functions/environment-variables
- https://appwrite.io/docs/partners/project/api-keys
- https://appwrite.io/pricing
本次只复用原数据库、一个 Bucket 和一个 Function，无新增付费资源依赖。真实 Free 项目配额和实际使用量仍须在 Console 核查。

## 3. GitHub Pages
替换原仓库根目录 index.html、CHANGELOG.md、README.md、DEPLOYMENT.md；Function 包只上传 Appwrite。确认底部版本 V15.1.12，站内更新日志新两条与仓库同步。

Commit message:
```
release: V15.1.12 feedback and community bulletin
```

Description:
```
Complete V15.1.11 private member feedback and V15.1.12 public community bulletin.
Add server-verified role checks, feedback status and private replies, withdrawal,
and administrator-only bulletin publishing, editing, pinning and archiving.
Reuse the existing database, storage bucket and Function with two new tables.
Preserve V15.1.10.6 functionality, seasonal themes and legacy data.
Synchronize site and repository changelogs; include governance regression tests.
Local syntax and mocked regression passed; live browser and cloud acceptance pending.
```

## 4. 两账户及游客验收
1. 游客打开首页/页脚，能进入 Bulletin 公开浏览；Feedback 提示登录。手机与电脑检查布局、中英切换。
2. 普通账户 B 提交建议、Bug、其他；查看本人历史及“已收到”。输入 HTML 标签确认仅文本呈现。空白、超长、快速重复提交不会产生意外记录。反馈不包含用户名以外的私人联系方式；避免输入敏感信息。
3. 普通用户 B 看不到管理员面板，也不能读取另一用户反馈或修改状态。管理员 A 在 Feedback 下见到管理员区，处理 B 反馈、填写回复；B 看见状态及回复，其他账户不见该记录。A 退出/切换账户后刷新，无上一账户私有列表。B 可撤回本人测试反馈，A 不能通过撤回动作删除 B 记录。不要使用真实私密投诉做测试。
4. A 在 Bulletin 发布测试公告、编辑、置顶、归档（仍公开，置顶自动取消）与移除。B/游客都能读取正式公告，但不能管理。检查列表加载更多；置顶查询最多预取 20 条并与普通分页去重，超出仍可在历史分页中查看。
5. 通过 Appwrite Console 检查 feedback 表无客户端权限，行 permissions=[]；bulletins 表 Any Read only，行 read(any)。不要给普通账户直接写权限。清空测试数据只针对本次测试记录；保留旧数据。
6. 检查登录、注册、退出、原有个人资料、Stories、照片、评论、四叶草、楼中楼、@通知、私藏、Discover、四套主题、站内日志等。完成 V15.1 全量验收再标记封版。
7. 如果 Function 正常但管理员入口未出现，检查 Auth User ID、Function 变量和部署后是否重新登录；如果页面加载失败，查看 Console Function 执行状态、列及索引是否 Available。不要截图或分享 token/API key。

## 5. 本地验证与限制
- 实际执行：Node 24 完整前端及全部 Function JS 语法检查；旧版社区服务 mock；新增治理 mock（认证、授权、跨账户拒绝、服务端 owner、重复请求、回复、分页、撤回、公告发布/编辑/归档/移除）；完整前端 VM + 真实 Canvas 主题测试；新页面游客/普通用户/管理员、XSS 转义、退出清理及重试 ID 测试。
- 沿用 V15.1.10.6 基线源文件；除新增 governance.js 和 main.js 的 action 路由外，其余 Function 业务文件与基线一致。
- 当前未真实连接 Appwrite 项目、未测试真实浏览器 UI、网络异常后的云端实际效果、移动端与真实权限，也没有执行生产部署。
- 反馈仅文本；不提供匿名反馈、附件、邮件、自动推送或反垃圾速率限制；登录用户提交请求具有重试去重机制，但不是完整反滥用防护。关注用量和滥用；后续可加入限流、举报与反馈保留政策。撤回会删除反馈记录，未实现回收站。
- 公告正文当前为单份管理员输入文本，不自动翻译；界面中英双语。归档不是私密隐藏，误发敏感内容要立即移除；公告发布前请审阅。新的管理员以系统变量为准。
- 两表通过控制台手动配置；本次不修改实际云端状态。回滚：恢复原 V15.1.10.6 HTML 和文档，切回原 Function Deployment；保留两个新表的已有数据与限制权限，不删除任何旧表。

## 6. 后续
用户确认 V15.1.12 云端通过后，重新完成 V15.1 最终回归及封版。V15.2 专注主题体验和粉丝/关注系统。
