# JETTY & CLOVER — V15.1.10.6 部署与验收
2026-12-16 · 累积发布 V15.1.10.1–V15.1.10.6 · 基线 V15.1.9.5（用户确认通过验收）

## 1. 基线核验
从 Jetty&Clover 已保存文件读取 2026-12-15 同批的真实源文件：
- index(20261215-141056).html：308804 bytes；SHA-256 4b91dd7c1ae2078134f224b3e24949506584f2fe8ccd3307cd8d4099d06c9a69；站内最新日志 V15.1.9.5。
- profile-initializer-V15.1.9.5.tar.gz：19550 bytes；SHA-256 fd94db7a4f19bf73d4472dc3acade86c82cf63078de41cba32050f5903597e8a；package version 15.1.9.5。
- 同期 CHANGELOG、DEPLOYMENT、README；保留日志历史，增量编辑原 HTML，不从模板重建。

## 2. Appwrite：无数据库迁移
保持 V15.1.9.5 已验收的所有配置、数据、RLS、索引、列及权限。不要新建、删除或重建任何资源。
- 数据库 6b1f58ff0014435d7f91；现有 profiles、handles（唯一索引）、posts、likes、comments、notifications、bookmarks 等保持不变。Discover 只使用已有公开读权限；查询 profiles 与 handles 的现有数据。保留通知/私藏私有权限。
- Storage 仍为 post_images，保持文件级安全与原设置。
- Function profile-initializer（6b20a5c7002d0b898fc0）的 src/ 业务代码完全沿用 V15.1.9.5，现有线上版本已兼容新版前端，**无需重新部署 Function**。如希望归档统一，才在原 Function → Deployments → Manual 上传 profile-initializer-V15.1.10.6.tar.gz（不解压）；沿用 Node.js 24、入口 src/main.js、Build command npm install、原有 Execute 权限与 scopes。不要新增 API key 或 Scope。
- 新功能没有引入付费资源依赖；实际 Free 配额/速率仍取决于真实用量。公开故事、成员和互动按现有分页查询读取，20 秒页面缓存、搜索防抖和每屏 12 项渲染；不是服务端全文索引或无限规模方案，数据量增长后需升级分页和服务端聚合。刷新从源重新查询。

## 3. GitHub Pages（人工部署，未执行）
先备份 V15.1.9.5 仓库文件或保存当前 commit SHA。把新版 index.html、CHANGELOG.md、DEPLOYMENT.md、README.md 替换原仓库根目录文件。Function 压缩包不要上传 Pages。检查文件内容不是旧版、底部版本为 V15.1.10.6 且站内 Changelog 最新六条匹配仓库。等待 Pages 构建完成，必要时刷新缓存。

Commit message:
```
release: V15.1.10.6 discover and personal spaces
```

Description:
```
Complete V15.1.10.1–V15.1.10.6 on the accepted V15.1.9.5 baseline.
Rework Discover into story and member views with query/topic/date filters,
weekly and lifetime popularity, and privacy-aware community participation.
Improve member navigation, paginated public timelines and stale-request handling.
Keep Blue Hour and seasonal themes, all existing community interactions and data.
Reuse existing database, bucket and Function; no schema or permission changes.
Synchronize the site and repository changelogs; include updated regression tests.
Local syntax and mocked frontend/backend checks passed. Live cloud and browser
visual acceptance remain pending. No production deployment performed.
```

## 4. 用户验收清单
1. 打开 Discover；切换 Stories / Members；通过首页、分类卡片、成员链接导航，刷新、返回、前进；移动端检查布局与长标题。
2. 用两账户分别发布不同主题公开故事；标题、正文、中文昵称、@用户名（含大小写）搜索；类别、近7天/30天/不限、最新/最早组合；无结果、清除筛选、加载更多和刷新。草稿、未公开故事不出现在搜索。
3. 两账户对故事点亮与留言：本周热度=非作者独立故事点赞人 + 2×非作者独立留言人；累计热门同规则但不限时间；同一人多次评论不重复计分；评论点赞不计入故事热度。无正分时隐藏首页精选区并按最新显示。用旧故事的近期互动验证；不可控历史时间可通过已存在的数据核对。
4. Discover Members 按名称或社区微光排序，带头像、昵称、@用户名、简介摘要；关闭统计后，个人微光与资料建立月份隐藏，首页微光榜也排除该成员；关闭时间线后，主页不显示个人精选或时间线。公开故事依旧公开可访问（此设置不是撤回公开故事）。重新启用并刷新；确认别人看不到私藏和邮箱。
5. 通过作者、@提及、Members 进入个人主页，自己的主页保留编辑/管理入口；超过 12 篇故事点击继续翻阅。缺失/服务异常时不把私密统计误当公开。
6. 真实两账户全回归：登录注册、唯一用户名、发帖、照片、点赞、收藏、Collections、图片评论、嵌套回复、排序、@通知、已读、原有个人资料及退出；检查原 Logo、Blue Hour、Christmas、New Year、Spring、倒计时、中英切换。检查 Appwrite Console 的执行错误及权限，不公开 JWT 或 API key。
7. 刷新、断网重试；检查搜索不显示旧结果、头像及中文文本、没有横向溢出。浏览器 DevTools 检查控制台。

## 5. 测试记录（实际执行）
- Node v24：完整前端脚本以及全部 Function JS 语法检查通过。
- tests/community.cjs：后端 mock 的通知四类事件与隐私权限、用户名、提及、图片归属、清理和嵌套回复等通过。
- tests/frontend.cjs：完整前端 VM + 实际 Canvas；旧功能回归通过。新用例覆盖本周精选、@用户名、分类与发布时间过滤、累计/周热度、草稿排除、成员查询、HTML 转义、隐藏统计和时间线、部分 API 故障和时间线分页。
- HTML 静态检查：无重复 ID，Discover 新控件均存在；站内日志六条与仓库同步。Function src 文件与基线逐字节一致。
- Chromium 尝试启动失败：/usr/bin/chromium 包装器存在，但真实二进制缺失；**未**完成真实浏览器交互、视觉、移动端、无障碍布局及真实 Appwrite SDK/权限/配额测试。所有模拟均不连接生产环境。
- 无生产部署。只有完成第4节后才能确认本版本云端验收通过。
- 会员信息为现有公开资料；统计开关限制站内显示，不改变现有公开故事及数据权限。其他设备的更新受短缓存影响，刷新可重新加载。资料建立月份来自公开 profiles 的创建时间，不是认证账号创建日。

## 6. 回滚
直接恢复 V15.1.9.5 的仓库 HTML 和文档（备份或 revert）。无需调整数据库或数据；若选择部署了新版 Function，可以恢复旧 Deployment，但两个版本业务代码相同。保留所有旧数据和 RLS，不删除任何行。



## 7. 后续
用户验收 V15.1.10.6 后完成 V15.1 整体回归，再推进 V15.2.0 意见箱及 V15.2.1 公告牌。
