# JETTY & CLOVER — Changelog / 更新日志

## V15.1.12.2 — 2026-12-16 · Bulletin form stability fix / 公告表单稳定性修复

- Route bulletin publishing, feedback submission, and feedback-review forms through separate explicit branches; validate named controls before reading values. Prevents a bulletin submission from falling through to feedback-review fields (`status` / `response`) and throwing `Cannot read properties of undefined (reading 'value')`. Frontend-only patch; Function and database schema unchanged.
  - 将公告发布、意见提交和管理员处理表单分别路由，并在读取字段前校验控件。避免公告提交误入意见处理分支，读取不存在的 `status` / `response` 字段而触发 `Cannot read properties of undefined (reading 'value')`。仅修复前端，Function 与数据库结构不变。

## V15.1.12.1 — 2026-12-16 · Friends of the community / 友情网站

- Add a Friends section to About with a link to Whistling Snow. No backend or database changes.
  - 在关于我们页面新增友情网站栏目，提供 Whistling Snow 链接。不修改后端及数据库。

## V15.1.12 — 2026-12-16 · Community Bulletin / 社区公告

- Public announcements with administrator publishing, editing, pinning, archiving and removal. Reuse the existing Function and add two tables for governance. Local verification documented; cloud acceptance pending.
  - 访客可阅读公告，管理员可发布、编辑、置顶、归档及移除。复用原云函数，新增两张社区管理表。本地测试见部署文档，云端验收待完成。

## V15.1.11 — 2026-12-16 · Feedback / 心声信箱

- Private feedback with categories, personal history, withdrawal and administrator status and responses. Server verifies every identity and admin action.
  - 私密意见箱支持分类、个人历史、撤回及管理员处理状态与回复。服务端逐次验证身份及管理权限。

### Deployment and verification / 部署与验收

- Feedback and bulletins reuse the original database and Function. Feedback is server-only with no client permissions; published announcements are publicly readable. Configure JC_ADMIN_USER_IDS server-side and preserve existing scopes, storage and rows. Node syntax, mock and frontend VM tests passed; live browser and Appwrite remain pending. Next: V15.1 final acceptance; V15.2 themes and following.
- 意见箱与公告牌复用原数据库和云函数。反馈表禁止客户端直接访问；正式公告公开可读。服务端配置 JC_ADMIN_USER_IDS，原权限、存储及数据保持不变。Node 语法、本地模拟和前端 VM 测试通过，真实浏览器和云端验收待完成。下一步：V15.1 封版验收；V15.2 主题体验与关注系统。

## V15.1.10.6 — 2026-12-16 · Discover release consolidation / 探索体验整合

- Reuse existing Appwrite resources, improve stale-result handling and synchronize both changelogs. Local tests documented; cloud acceptance pending. Next: V15.1 regression, then V15.2 feedback and bulletin.
  - 复用原 Appwrite 资源，改进过期请求处理并同步站内外日志。本地测试见部署文档，云端验收待完成。下一步：V15.1 回归验收，再进入 V15.2 意见箱与公告牌。

## V15.1.10.5 — 2026-12-16 · Personal spaces / 同行者的小天地

- Improve public member navigation and paginated timelines; respect statistics and timeline visibility and show profile creation month only when stats are enabled.
  - 优化成员主页入口与时间线分页；尊重统计及时间线展示设置，仅在允许统计时展示资料建立月份。

## V15.1.10.4 — 2026-12-16 · Community Pulse / 社区微光

- Browse public members by name or weekly activity; hide individual activity when statistics are disabled.
  - 按昵称或本周微光探索公开成员；关闭统计展示时不展示个人活跃值。

## V15.1.10.3 — 2026-12-16 · Stories in bloom / 故事绽放

- Offer weekly and all-time popularity by distinct reactions and commenters; fall back to newest when data is unavailable.
  - 提供本周与累计热度，按独立点赞者、留言者计算；数据不可用时按最新发布呈现。

## V15.1.10.2 — 2026-12-16 · Find your next story / 寻觅故事

- Search titles, text, display names and @usernames; combine topic, publication window and sorting.
  - 支持标题、正文、昵称与 @用户名搜索，可组合主题、发布时间与排序。

## V15.1.10.1 — 2026-12-16 · Discover, reimagined / 探索新章

- Separate story and member discovery views with weekly highlights and responsive controls.
  - 故事与同行者分栏探索，新增本周绽放栏目与响应式操作区。

## V15.1.10 — Implementation and verification / 实施与验证

- Baseline V15.1.9.5 accepted by owner; preserve all prior history below. Backend implementation unchanged, archive metadata and regression harness updated. No new tables, schemas, buckets, functions or permissions. Mocked Node tests passed; Chromium runtime missing, no live deployment.
- 以用户确认验收的 V15.1.9.5 为基线；保留全部历史。后端业务代码未修改，重新打包并更新测试。无新增表、字段、Bucket、Function 或权限。本地 Node 模拟通过，Chromium 缺少可执行文件，未真实部署。

## V15.1.9.5 — 2026-12-15 · Conversations in order / 留言秩序

- Sort root comments and sibling replies by most Clovers, newest or oldest without breaking their thread structure. Preserve existing story interactions and seasonal themes. Local mock verification completed; live acceptance pending. Next: V15.1.10 Discover refinements.
  - 按四叶草数量、最新或最早排序主留言及同级回复，保持对话串结构。保留既有故事互动和季节主题。本地模拟验收通过，云端验收待完成。下一步：V15.1.10 探索体验优化。

## V15.1.9.4 — 2026-12-15 · Threads of conversation / 楼中楼

- Replies are grouped beneath their original conversation, with bounded visual indentation and expand/collapse controls; deleted parents do not erase replies. Notification links expand the target thread.
  - 将回复归入原本的对话串，支持逐层缩进和展开收起；删除父留言不抹去后续回复，消息链接可展开并定位原留言。

## V15.1.9.3 — 2026-12-15 · A photo alongside words / 图文回响

- Attach one photo to a text comment with local preview and JPEG compression. Reuse the existing Storage bucket; validate file ownership and clean up attached files on deletion where possible.
  - 留言可附一张照片，本地预览并压缩为 JPEG；复用原存储桶，校验图片归属，删除留言时尽可能同步清理附件。

## V15.1.9.2 — 2026-12-15 · Across the conversation / 回响与提及

- Type @username for suggestions and mention links. Verified mentions create private, deduplicated inbox receipts; existing links keep their original member target after a rename.
  - 输入 @用户名可获得候选提示与成员链接；经服务端核验的提及将发送私人通知，并防止重复提醒。用户名更改后，旧留言链接仍指向原成员。

## V15.1.9.1 — 2026-12-15 · A name of your own / 专属用户名

- A case-insensitive unique @username, distinct from your display name. Claim or change it from Profile; new registrations check availability. Existing members can opt in without renaming their profiles.
  - 新增不区分大小写的唯一 @用户名，与中文昵称分离。注册时检查是否可用，个人主页可认领或修改；旧用户无需改动原昵称。

### Deployment & verification / 部署与验收

- One new `handles` table with unique index; two optional comment columns; no new database, Storage bucket or Function. Retain previously accepted database rows and permissions except where the deployment guide requires server-only writes.
  - 一张新增 `handles` 表、一个唯一索引、两个留言可选字段；不新建数据库、存储桶或云函数。保留旧记录。按部署说明检查服务端写入权限。
- One image per text comment; image replacement after posting is not supported in this release. Upload uncertainty may leave orphan files for administrative review. No historical mention backfill.
  - 每条文字留言最多一张图片，发布后暂不支持替换图片；结果未确认时可能留下需管理者核对的孤立文件。不补发历史提及通知。
- Verification: local Node syntax checks, mock service tests and VM frontend smoke tests. Live Appwrite and real-browser acceptance pending.
  - 已运行 Node 语法检查、模拟服务测试及前端 VM 冒烟测试，真实浏览器与 Appwrite 云端仍待验收。

## V15.1.8.3 — 2026-12-15 · Personal Space & Story Timeline / 个人空间与创作时间线

### Added / 新增

- Public member pages now support optional activity statistics, a featured published story, and a chronological story timeline.
  - 公开成员主页新增可选互动统计、个人精选故事与按时间排列的创作时间线。
- Members can choose whether public visitors see their activity statistics and story timeline. Saved-story totals remain private and appear only in the owner’s own profile.
  - 成员可以自主决定是否向访客展示互动统计与故事时间线；私藏数量始终仅本人可见。
- Add a private personal overview with published-story, received story Clover and saved-story counts, plus controls to feature or unfeature one of the member’s own published stories.
  - 个人资料页新增仅本人可见的故事、获赞与私藏概览，并可将自己已发布的公开故事设为精选或取消精选。

### Privacy & deployment / 隐私与部署

- Add optional `profiles` attributes `show_stats`, `show_timeline` and `featured_post_id`. Existing rows default to showing public statistics and timelines; no saved-story IDs or private bookmark data are exposed.
  - `profiles` 表新增可选字段 `show_stats`、`show_timeline`、`featured_post_id`。旧资料默认展示公开统计与时间线；不会公开私藏记录或收藏列表。
- Reuse the existing Appwrite Function and Storage bucket. Create the three optional profile attributes before deploying the matching website and Function.
  - 继续复用现有 Appwrite Function 与 Storage Bucket；部署前需为 `profiles` 表创建三个可选字段，再更新网页与 Function。

### Next / 下一步

- Proceed to the five agreed community modules: interaction refinements, Discover experience, suggestion box, community bulletin and further personal-space polish.
  - 下一阶段按已确定的五个模块推进：社区互动优化、探索体验、意见箱、公告牌与个人空间完善。


> Every element has a purpose. Every interaction has a meaning.
> 每一个元素都有存在的意义，每一次交互都有实际的价值。

## V15.1.8.2 — 2026-12-15 · Collections & Keepsakes / 时光集与私藏篇章

### Added / 新增

- Turn Collections into living themed shelves: A Blue Hour Winter, Campus Diaries, Everyday Notes, Somewhere Far Away and A Way of Seeing. Each shelf draws from real published community stories and updates as new stories arrive.
  - 将时光集升级为真实主题小集：冬日蓝调、校园手记、日常拾光、在远方与光影之间。每本小集均从社区已发布故事中动态选取，并随新故事持续更新。
- Add private bookmarks to story cards and story detail pages. Members can save and remove stories, then revisit them in My saved stories.
  - 故事卡片与详情页新增私藏入口。成员可以收藏或移除故事，并在「私藏时光」中随时重读。
- Use one private bookmarks table and the existing authenticated Function; no additional bucket or Function is required.
  - 仅新增一张私有 bookmarks 表并复用现有身份验证 Function，无需新增 Bucket 或 Function。

### Privacy & verification / 隐私与验收

- Bookmark rows are readable only by their owner. Curated shelves contain only published public stories; bookmarks do not alter Clover counts or Community Pulse scores.
  - 私藏记录仅本人可读；主题小集只展示公开故事。收藏不会改变四叶草数量，也不会影响社区微光积分。
- Create the bookmarks table with owner_id and post_id, add the owner and unique owner/post indexes, enable row-level security, deploy the updated Function and upload the website files. Cloud acceptance is pending.
  - 创建 bookmarks 表及 owner_id、owner_id + post_id 索引，开启行级安全，部署更新后的 Function 并上传网站文件；云端验收待完成。

### Next / 下一步

- Next: privacy controls, mobile refinement and final V15 verification.
  - 下一步：隐私设置、移动端细节优化与 V15 最终验收。

## V15.1.8.1 — 2026-12-15 · Community Pulse & Echoes / 社区微光与消息回响

### Added / 新增

- Show the seven-day Community Pulse member list on Home, with public profile links, distinct participation counts, tied ranks and expandable members.
  - 首页新增「社区微光」七日活跃榜，展示成员公开主页、去重参与次数、并列名次及可展开名单。
- Score published stories at 3 points each, commenting on distinct other authors’ stories at 2 points each, and lighting another author’s story or comment at 1 point per story. Exclude self-interactions and orphan records.
  - 每篇公开故事 +3；在他人的不同故事中留言 +2；每篇故事下点亮他人的故事或留言 +1。排除自我互动、重复对象和失效关联。
- Add a private notification inbox for story likes, story comments, comment likes and replies, with an unread badge, refresh, read controls and deep links to the original story or comment.
  - 新增私人「消息回响」中心，接收故事点亮、故事留言、留言点亮及回复；支持未读提醒、刷新、已读操作与原文定位。

### Security & reliability / 安全与稳定性

- Recipient-only row permissions, authenticated read-state updates, deterministic duplicate protection, and no notifications for self-interactions. Repeated unlight/re-light does not spam the recipient. A separate notification failure does not undo a saved interaction.
  - 通知记录仅收件人可读，通过已验证账户修改已读状态；防止重复及自我通知，反复点亮不会刷屏。通知单独失败不会撤销已保存的互动。
- Reuse the existing Function, bucket and database; add only the private notifications table. Keep all original seasonal themes, countdown and story interactions.
  - 复用现有 Function、Bucket 和数据库，仅新增私有 notifications 表。保留原季节主题、倒计时和故事互动。

### Verification & next / 验收与下一步

- Create notifications with recipient-only RLS, activate the new Function, and test from two accounts. Inbox updates approximately once per minute while visible; no historical backfill, email or system push notifications in this release. Cloud acceptance remains pending.
  - 建立仅收件人可读的 notifications 表并激活新 Function，使用两个账户验收。站内通知在页面可见时约每分钟检查一次；本版不补发历史互动、不发送邮件或系统推送，云端验收待完成。
- Next: themed and personal collections, followed by privacy and final V15 verification.
  - 下一步：主题时光集与个人收藏，随后推进隐私设置与 V15 最终验收。

## V15.1.7.7 — 2026-12-15 · Clover reliability & Chinese editorial refinement / 四叶草稳定性与中文润色

### Fixes / 修复

- Replace the legacy unique_post_author index on (post_id, author_id) with a non-unique Key index on post_id. The old index prevents the same member from lighting a story and its comments; deterministic reaction row IDs retain per-target duplicate protection.
  - 将旧的 unique_post_author（post_id + author_id 唯一索引）替换为 post_id 的普通 Key 索引。旧索引会阻止同一个成员分别点亮故事和留言；确定性的互动行 ID 继续防止同一对象被重复点亮。

- Reconcile story and comment Clover writes against the returned receipt and stored state. Preserve reaction intent when retrying; lock pending requests to prevent double submission. Successful writes no longer depend on a separate count query.
  - 故事与留言的四叶草以实际保存结果和数据状态为准；锁定进行中的操作，按原意重试，避免重复提交。计数查询异常不再被误当成点赞失败。
- Normalize legacy empty or null comment references, count distinct authors, preserve existing reactions, and show actionable diagnostics for configuration and permission errors.
  - 兼容旧记录中为空或缺失的留言引用，按不同作者计数，保留既有四叶草；配置或权限出错时给出明确提示。

### Improvements / 优化

- Refine simplified Chinese navigation, topics, homepage writing, profile and conversation copy; use clear wording for privacy, errors and destructive controls. Chinese timestamps retain seconds and place the time zone after the time.
  - 统一中文导航、分类、首页、个人主页和留言文案，温柔自然；隐私、错误与删除操作仍清晰明确。中文时间精确到秒，时区移至时间之后。
- Preserve the open Nordic landscape, original festive particle trees, countdown and the existing free-tier architecture.
  - 保留冰岛开阔山水、原版节日粒子树、倒计时及免费版架构。

### Verification & next / 验收与下一步

- Deploy the updated existing Function, then the matching website files; confirm the optional comment_id column and verify story/comment reactions from two accounts. Live Appwrite verification is pending.
  - 先部署现有 Function 的新版本，再上传对应网站文件；确认 comment_id 为可选字段，并用两个账户实测故事与留言互动。正式云端验收待完成。
- Next: themed and personal collections after reaction stability is confirmed.
  - 四叶草稳定后，继续推进主题时光集和个人收藏。

## V15.1.7.6 — 2026-12-15 · Open horizons / 开阔画境

### Improvements / 优化

- Remove the illustrated jetty from Blue Hour and Spring. Both themes now use an open mountain-and-water background with a centered brand composition and generous space.
  - 移除蓝调冰岛与春日主题中的栈桥插画，采用开阔的山水背景、居中品牌布局与充足留白。
- Retain the original Christmas and New Year particle trees, countdown, community interactions and Discover. No backend or database change is required from V15.1.7.5.
  - 保留圣诞和新年原版粒子树、倒计时、社区互动与发现功能。由 V15.1.7.5 升级无需后端或数据库变更。

## V15.1.7.5 — 2026-12-15 · Blue Hour & festive themes / 蓝调冰岛与节日主题

### Changes / 本次更新

- The default Blue Hour theme features a self-contained illustrated Nordic jetty in place of the seasonal tree. The original particle Christmas tree remains in selectable Christmas and New Year themes. Spring remains available.
  - 默认蓝调冰岛主题在原季节树位置呈现独立绘制的北欧栈桥；圣诞暖夜和新年微光保留原粒子圣诞树，可自由切换，春日主题继续保留。
- A seconds-resolution Christmas / New Year countdown uses UTC+8 midnight. Theme selection is saved locally, and all four themes remain available through the theme menu.
  - 首页加入圣诞与新年秒级倒计时，采用 UTC+8 零点；主题选择保存在本机，四款主题均可通过主题菜单切换。

### Next & verification / 下一步与验收

- Verify the comment_id column migration, real reactions, seven-day ranking, navigation, search, countdown and theme switching. Next: public themed and personal collections.
  - 验收 comment_id 字段迁移、真实互动、七日热度、分类导航、搜索、倒计时与主题切换；下一步：公开主题合集与个人收藏。

## V15.1.7.4 — 2026-12-15 · Real stories on Home / 首页真实动态

### Changes / 本次更新

- In Bloom and Just Shared replace the three static placeholder cards with up to three real published stories, including images, author links and interactions.
  - 正在绽放与最新分享以至多三篇真实已发布故事取代三个静态卡片，保留配图、作者主页及互动。

## V15.1.7.3 — 2026-12-15 · Discover search and sorting / 发现搜索与排序

### Changes / 本次更新

- Search story titles, text and public author names; sort newest, In Bloom or oldest and load more results.
  - 可搜索故事标题、正文与公开作者名；支持最新、正在绽放、最早排序及加载更多。

## V15.1.7.2 — 2026-12-15 · Live topic discovery / 真实分类探索

### Changes / 本次更新

- Discover displays published stories matching the selected topic.
  - 发现页面显示符合选定主题的真实已发布故事。

## V15.1.7.1 — 2026-12-15 · Purposeful homepage shortcuts / 首页快捷分类

### Changes / 本次更新

- Photography, Travel, Campus and Everyday open their corresponding Discover topic directly.
  - 摄影、旅行、校园与日常入口直接打开对应发现分类。

## V15.1.6.7 — 2026-12-15 · In Bloom / 正在绽放

### Changes / 本次更新

- Rank published stories by reactions from distinct non-author accounts in the previous seven days: one point per story Clover, two per distinct commenter; comment Clovers do not inflate story score.
  - 按最近七天不同非作者账户的真实互动对已发布故事热度排序：一枚故事四叶草一分，一位有效留言者两分；评论四叶草不重复增加故事热度。

## V15.1.6.6 — 2026-12-15 · Comment sorting and cleanup / 留言排序与清理

### Changes / 本次更新

- Comments can be sorted by most lit, newest or oldest; deleting a comment attempts to clean up its individual reactions while preserving replies.
  - 留言支持最多点亮、最新、最早排序；删除留言时尝试清理相关四叶草并保留回复。

## V15.1.6.5 — 2026-12-15 · Comment Clovers / 留言四叶草

### Changes / 本次更新

- Light or unlight comments using a compact signature Clover. Store comment_id separately in the existing likes table, preserving story reactions and authenticated server-side writes.
  - 使用轻量专属四叶草点亮或取消点亮留言；在既有 likes 表中通过 comment_id 区分留言点赞，保留故事点赞与服务端认证写入。

## V15.1.6.4 — 2026-12-15 · Community interaction management / 社区互动管理

### Changes / 本次更新

- Authors can edit or remove their own comments. Story deletion also attempts to clean up associated Clovers and comments.
  - 评论作者可编辑或删除自己的留言；删除故事时尝试清理对应四叶草与留言。
- All interaction mutations go through the existing authenticated Function; no additional bucket or Function is required.
  - 互动写操作经现有 Function 验证身份执行，无需新增 Bucket 或 Function。

### Next & verification / 下一步与验收

- Verify persistence, duplicate prevention, two-account permissions and story-deletion cleanup. Next: make more homepage modules functional.
  - 验收数据持久化、防重复点亮、双账号权限及删除故事后的清理。下一步：继续实现首页模块功能。

## V15.1.6.3 — 2026-12-15 · Conversation & identity / 留言与身份

### Changes / 本次更新

- Comments show public profile names, avatars, author links and timestamps to the second; replies reference the original comment.
  - 留言显示公开名称、头像、作者主页链接和精确到秒的时间；回复引用原留言。

## V15.1.6.2 — 2026-12-15 · Real conversations / 真实留言

### Changes / 本次更新

- Published stories have a comment section with a persistent comment count, sign-in prompt, reply composer and retry states.
  - 已发布故事拥有真实留言区、持久化评论数量、登录引导、回复及重试状态。

## V15.1.6.1 — 2026-12-15 · Light a Clover / 点亮四叶草

### Changes / 本次更新

- A signature four-leaf Clover replaces the generic Like: an emerald fill, warm gold glow and a brief bloom after a confirmed reaction; tap again to unlight.
  - 以专属四叶草代替普通点赞：翡翠绿叶片、淡金微光，并在数据库确认后短暂绽放；再次点击可取消点亮。
- Clover counts and your reaction state persist on story cards, member pages and story details.
  - 故事卡片、成员主页与故事详情显示真实四叶草数量及当前账户点亮状态。

## V15.1.5.4 — 2026-12-15 · Story media management / 故事图片管理

### Changes / 本次更新

- Authors can edit story photos. Removing photos or deleting a story also attempts to remove their files after the database commit. The existing Function checks ownership and commits story/image rows together.
  - 作者可编辑故事配图；移除图片或删除故事后尝试清理对应文件。现有 Function 验证归属并事务化保存故事与图片关联。

### Next & verification / 下一步与验收

- Verify Function deployment, transactions, photo access and cleanup on two accounts. Next: community interactions.
  - 验收 Function 部署、数据库事务、双账号图片权限和文件清理；下一步：社区互动。

## V15.1.5.3 — 2026-12-15 · Photo galleries / 故事图片浏览

### Changes / 本次更新

- Ordered photo grids on Stories, member pages and My Stories; large gallery with keyboard navigation in story detail.
  - 故事列表、成员主页及我的故事展示有序图片网格；详情页支持大图查看与键盘切换。

## V15.1.5.2 — 2026-12-15 · Multi-photo editing / 多图与排序

### Changes / 本次更新

- Add up to six photos, rearrange or remove them before publishing and when editing existing stories.
  - 每篇故事最多六张图片；发布前及编辑已发布故事时可增删和排序。

## V15.1.5.1 — 2026-12-15 · Visual stories / 图文故事

### Changes / 本次更新

- Preview and compress JPG, PNG or WebP locally before publishing. Reuse post_images storage and its database association table.
  - 发布前本地预览、压缩 JPG、PNG 或 WebP，复用 post_images 存储桶和图片关联表。

## V15.1.4.2 — 2026-12-15 · Unified media storage / 统一媒体存储

### Improved / 优化

- Reuse the existing post_images Storage bucket for avatars, so no additional bucket is required on the Free plan.
  - 头像复用现有 post_images 存储桶，适配免费版单 Bucket 限制。

### Safety / 文件安全

- Avatar IDs use the av_ namespace. Automatic avatar cleanup skips unrelated file IDs; per-file permissions still control access.
  - 头像 ID 使用 av_ 前缀；自动清理跳过其他文件 ID，访问仍由文件级权限控制。

### Verification / 验收

- Configure the existing bucket and confirm avatar upload, replacement and cross-account viewing. Next: story photos using the same bucket.
  - 配置现有 Bucket 后验收头像上传、更换与跨账户查看。下一步：复用同一 Bucket 接入故事配图。

## V15.1.4.1 — 2026-12-15 · Public avatars / 公开头像

### Added / 新增

- Preview, publish, replace or remove a public avatar from Profile.
  - 在个人资料页预览、上传、更换或移除公开头像。

### Improved / 优化

- Images are center cropped locally to 512 × 512 JPEG. Public profiles and story bylines share the same photo.
  - 本地居中裁剪为 512 × 512 JPEG。公开主页与故事署名共同使用当前头像。

### Fallbacks / 异常处理

- Missing images fall back to initials. Failed old-file removal shows a warning.
  - 图片不可用时显示昵称首字；无法删除旧文件时提示用户。

### Next / 下一步

- Verify uploads and two-account access on mobile and desktop, then refine cropping.
  - 在手机和桌面端实测上传与双账户权限，再优化裁剪。

## V15.1.3.4 — 2026-12-15 · Owner controls & readability / 本人操作与可读性

### Changes / 本次更新

- Owners can edit their profile or manage stories from their public page. Improved Read buttons and headings. The theme switch now appears only on Home.
  - 本人可从公开主页编辑资料或管理故事。加深阅读按钮和页眉小标题，主题切换仅在首页显示，避免遮挡时间。

### Next / 下一步

- V15.1.3.5: mobile and two-account testing, then avatars.
  - V15.1.3.5：移动端及双账户实测，之后接入头像。

## V15.1.3.3 — 2026-12-15 · Author archive / 作者故事集

### Changes / 本次更新

- Public profiles show a bio and published stories, newest first. Counts include all retrieved pages.
  - 公开主页展示简介、已发布故事总数与倒序故事列表，跨页统计。

## V15.1.3.2 — 2026-12-15 · Public profiles / 公开主页

### Changes / 本次更新

- Open a member page from a byline or preview your own from Profile. Account email is excluded.
  - 从故事署名进入成员主页，也可在资料页预览自己的主页；不展示账户邮箱。

## V15.1.3.1 — 2026-12-15 · Consistent bylines / 统一故事署名

### Changes / 本次更新

- Resolve current names by account ID. Keep the original byline when a profile is unavailable, without rewriting older posts.
  - 按账户 ID 读取当前昵称，资料不可用时保留旧署名，不改写历史故事。

## V15.1.2.2 — 2026-12-15 · Profile Integration & Precise Time / 个人资料接入与时间精度

### V15 direction / V15 方向

- Every element has a purpose. Every interaction has a meaning.
  - 每一个元素都有存在的意义，每一次交互都有实际的价值。

### Added / 新增

- Signed-in members automatically initialize or recover a single profile linked to their account ID; no duplicate rows are created by repeated initialization.
  - 登录后自动建立或恢复与账户 ID 对应的唯一个人资料；重复初始化不会新增资料行。
- Display name and biography are read and saved in the profiles table. New stories use the saved profile name.
  - 显示名称和简介统一由 profiles 表读写；新投稿使用已保存的资料名称。
- Story timestamps now show seconds and the viewer’s local time zone.
  - 故事时间精确到秒，并显示浏览者本地时区。

### Fixed & improved / 修复与优化

- Fixed direct loading of account routes and added loading, failure and retry states for profile synchronization.
  - 修复直接打开账户相关页面时的初始化顺序，并增加资料同步的加载、失败、重试状态。
- Removed email-derived fallback names for profile creation and publishing; added a public-profile notice. Older stories without stored names use a consistent community label.
  - 去除初始化和投稿时使用邮箱前缀补昵称的逻辑，并标明资料公开范围；无历史署名的旧故事统一显示社区成员。
- Hardened the profile initializer and retained the original homepage and particle tree.
  - 强化资料初始化服务，完整保留原首页与粒子圣诞树。

### Next & verification / 下一步与验证

- Appwrite deployment, table permissions and a two-account live test are required before acceptance.
  - 正式验收前仍需部署 Appwrite Function、检查表权限并使用两账户实际测试。
- Next: V15.1.3 — consistent author identity and public member profiles. Optional province/city IP attribution is planned separately; no IP data is collected in this release.
  - 下一步：V15.1.3 统一作者身份与公开成员资料页。可选省市 IP 属地另行推进；本版本不采集 IP 数据。

## V15.1.2.1 — 2026-12-15 · Profile Backend Foundation / 个人资料后端基础

### Milestone / 阶段成果

- Prepared the profiles table and deployed the authenticated initializer Function; the deployment status was confirmed active.
  - 建立 profiles 表并部署需要登录的初始化 Function；已确认部署状态为 Active。
- The initial deployment had not yet been end-to-end verified by the website.
  - 首次部署尚未通过网站端到端验收。

## V14 — 2026-12-14 · Consistent Author Names / 作者名称跨用户一致显示

### Fixed / 修复

- New stories now save the author's Appwrite account name in author_name alongside author_id.
  - 新故事在保存 author_id 的同时，也会将作者的 Appwrite 账户名称保存到 author_name。
- Story cards and detail pages now prefer the saved author_name for every visitor, so different signed-in users see the same author name.
  - 故事卡片和详情页对所有访客优先显示已保存的 author_name，不同登录用户看到的作者名称保持一致。
- The V13 author_id identity and per-row permissions remain unchanged.
  - 保留 V13 的 author_id 身份标识和逐行权限设置。

### Database requirement / 数据库要求

- Add an optional String column named author_name to the Posts table before deploying this version. Existing rows without author_name continue to show a fallback label; new stories will store the author's name.
  - 部署本版本前，请在 Posts 表新增一个非必填 String 字段 author_name。没有该字段值的旧记录会继续显示默认名称；新故事会保存作者名称。

## V13 — 2026-12-14 · Publishing Compatibility & Community Polish / 投稿兼容性修复与社区体验完善

### Fixed / 修复

- Removed author_name from the create-row payload because that attribute is not present in the current Posts table schema.
  - 由于当前 Posts 表中不存在 author_name 字段，已从新建记录的数据中移除该字段，修复投稿失败。
- Kept author_id as the required author identity field and retained row-level read, update, and delete permissions.
  - 保留必填作者身份字段 author_id，并继续为故事设置行级读取、修改和删除权限。
- The current user's account name is used when displaying their own stories; older records remain compatible.
  - 展示自己的故事时使用当前账户名称，旧记录仍保持兼容。

### Compatibility / 兼容性

- No new Posts columns are required for publishing. Profile photos and story cover uploads are not enabled until a Storage bucket and matching image fields are configured.
  - 投稿不需要新增 Posts 字段。头像和故事封面上传需要先配置 Storage Bucket 及对应图片字段，因此本版本不会显示无法使用的上传入口。

## V12 — 2026-12-14 · My Stories Library / 我的故事管理

### Added / 新增

- Members can view the stories associated with their account in a dedicated My Stories page.
  - 新增“我的故事”页面，成员可以集中查看自己账户发布的故事。
- Authors can edit a story's title, category, and content.
  - 作者可以编辑故事标题、分类和正文。
- Authors can delete their own stories, with a confirmation step.
  - 作者可以删除自己发布的故事，删除前会再次确认。

### Note / 说明

- Editing and deletion depend on the Posts table's row-level permissions. If Appwrite rejects an action, review the table and row permissions. Avatar and cover uploads are not enabled yet; they require a confirmed Storage bucket ID and access rules.
  - 编辑和删除功能取决于 Posts 数据表的行级权限。如果 Appwrite 拒绝操作，请检查数据表及记录权限。头像和封面上传暂未启用，需要先确认 Storage Bucket ID 与访问规则。

## V11 — 2026-12-14 · Member Profiles / 成员个人资料

### Added / 新增

- Added a dedicated Profile page for signed-in members.
  - 新增独立的个人资料页面，登录成员可以查看和编辑资料。
- Members can update their display name and a short biography.
  - 成员可以修改显示名称并填写简短的个人简介。
- New stories save the author's display name so it can appear on story cards and detail pages.
  - 新发布的故事会保存作者显示名称，并展示在故事卡片和详情页中。

### Compatibility / 兼容性说明

- Publishing uses the existing required author_id field. It does not require an author_name column; the signed-in account name is shown for your own stories, with a community label for other authors unless a display name is already stored.
  - 投稿只使用现有必填字段 author_id，不再要求新增 author_name 列。自己的故事会显示当前账户名称；其他作者在未保存显示名称时使用社区成员作为默认名称。

### Next / 下一步

- Cover-image upload is deferred until the Appwrite Storage bucket ID and its access permissions are confirmed.
  - 封面图片上传暂缓，待确认 Appwrite Storage 的 Bucket ID 与访问权限后再接入。

## V10 — 2026-12-14 · Story Detail Pages / 故事详情页

### Added / 新增

- Stories now open in a dedicated detail view with a clear return path to the Stories feed.
  - 点击故事卡片即可进入独立详情页，并可随时返回故事列表。
- Detail pages display the published title, category, author context, publication date, and full story text.
  - 详情页展示已发布故事的标题、分类、作者说明、发布时间与完整正文。
- Only published posts are accessible through the public detail route.
  - 详情页仅允许访问已发布的故事。

### Note / 说明

- The current publishing form does not collect author display names or cover images, so the detail view uses a community author label and omits a cover image until those fields are added.
  - 当前投稿表单尚未收集作者昵称或封面图片，因此详情页暂以“社区成员”作为作者说明，并在后续增加相应字段后再展示封面。

## V9 — 2026-12-14 · Publishing Identity Fix / 投稿身份字段修复

### Fixed / 修复

- Included the signed-in user's Appwrite ID as the required author_id field when creating a story, resolving the missing required attribute error.
  - 创建故事时写入当前登录用户的 Appwrite ID（author_id），修复缺少必填字段导致的投稿失败。

### Next / 后续计划

- Retest publishing and then continue with profile display and image uploads.
  - 重新测试投稿，随后继续完善个人资料展示与图片上传。

## V8 — 2026-12-14 · Refinement & Transparency / 细节优化与透明记录

### Improved / 体验优化

- Retained the original airy spiral particle Christmas tree, as preferred by the community owner.
  - 保留原先更轻盈的螺旋粒子圣诞树效果。
- Softened the horizon and sea-line details to keep the hero area calm.
  - 弱化海平线与海面线条，让首屏更沉静。
- Refined footer spacing and responsive text wrapping.
  - 调整页脚间距与响应式文字换行。

### Added / 新增

- A bilingual Changelog page on the website, synchronized with the repository CHANGELOG.md.
  - 新增中英双语网站更新日志页面，并与仓库 CHANGELOG.md 同步。

### Next / 后续计划

- Continue polishing the experience, then prepare the community publishing and account system.
  - 继续完善体验，随后规划社区投稿与账户系统。

## V7 — 2026-12-14 · Homepage Visual Refinement / 首页视觉优化

### Improved / 体验优化

- Refined the hero composition and particle-tree density.
  - 优化首屏构图与粒子树效果。
- Introduced consistent line icons for the four discovery categories.
  - 为四个内容分类统一线性图标风格。

## V6 — 2026-12-13 · Multi-page Structure / 多页面结构

### Added / 新增

- Created separate Home, Discover, Stories, Collections, and About views.
  - 建立 Home、Discover、Stories、Collections 和 About 独立页面。
- Added bilingual text and seasonal theme switching.
  - 加入中英双语与季节主题切换。

## V5 — 2026-12-13 · Typography & Content Refinement / 字体与内容调整

### Improved / 体验优化

- Removed stock-photo placeholders and kept the initial story areas text-led.
  - 移除图库示例照片，初期内容区域以文字为主。
- Replaced decorative script styling with a cleaner brand wordmark treatment.
  - 去除装饰性花体，采用更简洁的品牌字体呈现。

## V1–V4 — 2026-12 · Brand Identity & First Homepage / 品牌识别与首版首页

### Milestones / 阶段成果

- Established the JETTY & CLOVER name, clover-inspired mark, and Icelandic Blue Hour visual direction.
  - 确定 JETTY & CLOVER 名称、四叶草灵感标识与冰岛蓝调视觉方向。
- Built and published the first static homepage on GitHub Pages.
  - 完成首版静态首页，并通过 GitHub Pages 发布。

