# JETTY & CLOVER V15.1.9.5 — 配置、部署与验收
2026-12-15 · 累积发布 V15.1.9.1–V15.1.9.5 · 基线 V15.1.8.3（用户验收通过）

## 1. Appwrite 数据库（先完成全部配置）
保持现有数据库、表、数据与 Bucket。不要删除任何旧行，不要重建 likes / comments / profiles。

### 新建 handles 表
Databases → Jetty & Clover → Create table:
- Name: handles；**Table ID: handles**（准确输入，不自动生成）。
- Columns: `handle` → Varchar/String，Size 24，Required = Yes，Array = No。
- Indexes → Create index: Key `unique_handle`，Type **Unique**，Column handle，ASC。等待 Available；唯一索引不可省略。
- Security → Row level security (RLS) = ON；Table permissions: **Any 只勾 Read**。不授予任何客户端 Create、Update、Delete。函数以服务端权限写入；行 ID 等于经 JWT 验证的 Auth 用户 ID。
- 旧成员在 Profile 页面自行认领用户名，不迁移、覆盖或删除现有昵称。首次注册检查用户名，创建 Auth 账户后再通过服务端唯一索引认领；并发抢占时保留已创建的账号，请在 Profile 中另选。

### 现有 comments 表
Table ID: 6b1f63a300265e84fdc6
Columns → Create column：
| Key | Type | Size | Required | Array |
|---|---|---:|---|---|
| image_id | Varchar/String | 36 | No | No |
| mention_refs | Varchar/String | 512 | No | No |

两个字段默认留空，不设必填。原字段 post_id、author_id、content、parent_comment_id 保持不变。等到 Available。
Security：RLS ON；Any = Read（公开留言）。**客户端不可 Create/Update/Delete**，这些操作已由 V15.1.8.3 的 Function 处理。检查旧行的权限：新留言只含 read(any)，若发现旧行有客户端写权限，先备份并单独人工审核，不批量覆盖；否则可能绕过作者验证、伪造 @ 链接或附件引用。保留现有 post_id 索引和 likes 索引。
Notifications：保留现有仅收件人可读 RLS；kind 为字符串时无需改表。如使用 Enum 而非原有字符串，追加 comment_mention（不得删除旧枚举值）。不开放客户端写权限。

### Storage
继续使用 **post_images**（Bucket ID post_images），不用额外 Bucket。File Security 开启；维持既有上传许可（已登录用户 Create）。不得给所有用户 Bucket 级 Update/Delete；图片文件权限为公开 Read + 上传者 Delete。继续允许 JPEG，最大文件大小至少 2 MiB。留言原图接受 JPEG/PNG/WebP ≤5 MiB，浏览器压缩为 JPEG ≤2 MiB、长边 ≤1600 px。图片公开；不得上传敏感信息。每条文字留言最多一张图片；已发布后可改文字，不替换图片。

## 2. 部署 Function（原有 Function，不创建新的）
Functions → profile-initializer (6b20a5c7002d0b898fc0) → Settings / scopes：
- 保留原来的 rows.read / rows.write 和业务必需 scope。
- **新增 files.read、files.write**（动态 API key 用于验证及清理留言附件，包括删除故事时其他成员的附件）。不创建或公开新 API key；保持 Execute 权限仅已登录用户。
- Deployments → Create deployment → Manual；上传 profile-initializer-V15.1.9.5.tar.gz（不解压）。
- Runtime: 保留已验收 Node.js 24；Entry point src/main.js；Build command npm install。
- 确认 Active，保留上一版 Deployment 以便回滚。

## 3. GitHub Pages
上传 index.html、CHANGELOG.md、README.md 到原仓库根目录；DEPLOYMENT.md 可同时归档到仓库根目录（不是运行必需）。Function tar.gz 仅传 Appwrite。

Commit message:
`release: V15.1.9.5 community conversations and nested replies`

Description:
```
Complete V15.1.9.1–V15.1.9.5 community interaction upgrades.
Add unique case-insensitive usernames, verified @mentions and private notifications,
single-image comments, expandable nested reply threads, and thread-aware comment sorting.
Preserve legacy data and existing seasonal themes, stories, Clovers, bookmarks and profile settings.
Reuse the existing Appwrite database, Storage bucket and Function; add a secure handles table
and optional comment metadata. Synchronize site and repository changelogs.
Local syntax and mocked regression checks passed; live Appwrite acceptance pending.
```

## 4. 两账户验收（上线后执行）
1. 旧账户 A 正常登录、原昵称、头像、简介、故事、私藏仍在。Profile 认领用户名 alice_1；B 尝试 ALICE_1 应失败；B 保存 bob_1。再测试修改、刷新持久化、格式错误；注册时测试重复用户名。
2. A 在 B 故事下输入 @bob_1：验证候选、链接到 B 的主页；B 收到一条私人提及通知（若同时为故事/回复作者仅一条，回复优先）。@不存在的名字只显示普通文字；A 不应收到自己的提及消息。B 改名后旧链接仍指向 B。
3. A 上传一张含文字的留言（JPG、PNG 或 WebP），检查本地预览、存储新增 ci_ 文件、留言显示、点击图片打开大图、刷新后仍显示。测试超限文件、取消、网络失败后原样重试。删除该留言后验证 ci_ 文件清理，回复保留。
4. A/B 互相回复三层以上，测试展开/收起、最热/最新/最早排序、消息跳转到已收起的深层留言；同一个主题下顺序不能将回复移到别的对话串。测试删除父留言后仍可读子留言。
5. 核对故事与留言 Clover、通知未读和已读、收藏、个人精选、社区微光、Discover、首页、四套主题、秒级倒计时、中英切换和手机布局。检查 Function Executions，无需分享 JWT、API key 或个人 IP。
6. 用非所有者账号和无登录状态确认无法直接写 handles、comments 或 notifications，无法删除别人图片；如发现旧行拥有写权限，先暂停发布并审核。

## 5. 回滚
恢复原 index.html、CHANGELOG.md、README.md；必要时重新激活 V15.1.8.3 Function。保留新表和可选列，不删除任何新旧数据。旧前端不认识 mention 通知类型，若出现通知列表加载失败，优先回到新版本或由管理员备份后处理该类型通知；旧前端不会显示图片附件。孤立的 ci_ 文件可能需要后台人工核对；绝不能仅根据文件名前缀批量删除。恢复原 Function 后不要删除新数据或索引。

## 6. 实际验证范围
- Node.js 语法检查：前端完整 inline JavaScript 与全部 Function JS。
- Node 可执行 Mock 测试：现有通知四种事件、收件人权限、去重、读状态、失败重试；新增用户名大小写和重复约束模拟、提及解析、改名链接稳定、附件所有权及删除、楼中楼回复保留。
- 前端完整脚本 VM 测试：模拟 Appwrite，真实 Canvas 库渲染主题，公开首页及 Discover，登录态通知与退出清理；新增纯逻辑与模拟 DOM 测试详见压缩包 tests。
- 本机 Chromium 启动失败（浏览器二进制缺失），未通过真实浏览器 UI 测试。Appwrite Cloud 数据库唯一索引、SDK、权限、真实网络图片上传、实际账户注册、跨账户并发、移动端视觉与 GitHub Pages 均未实测。请完成步骤 4 后才标记正式验收。
- 功能设计针对 Free 配额：一个已有数据库、Bucket、Function，增加一张表；用量仍受 Free 计划限制。照片公开存储，未确认的上传/删除、批量故事清理失败可能留下孤立文件；保留原有有限批次清理与警告。图片发布后不可替换，必须含文字。每条留言最多解析 5 个独立用户名；不补发旧留言通知。点赞排序依当前已加载数据，不是全站实时排行榜。

官方参考：https://appwrite.io/pricing ; https://appwrite.io/docs/advanced/security/permissions ; https://appwrite.io/docs/partners/project/api-keys
