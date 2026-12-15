# JETTY & CLOVER — V15.1.2.2 部署与验收
Release candidate · 2026-12-15

## 本次文件
- index.html：替换 GitHub Pages 根目录原有 index.html。
- CHANGELOG.md：放到同一仓库根目录；内容与网页 Changelog 同步。
- profile-initializer-V15.1.2.2.tar.gz：上传至已存在的 Appwrite Function。不要解压上传，也不要放进 GitHub Pages。

## 一次完成这六项
1. **备份与检查**：保留当前 GitHub 的 index.html 和原先 Active 的 Function deployment。检查 Appwrite → Databases → Jetty & Clover → profiles → Rows。若已经有数据，核对每行 ID 对应合法的 Auth 用户及权限；有可疑行时先停止上线，不要直接删除数据。
2. **收紧 profiles 权限**：profiles → Security，保留 Row Security 开启及 Any 的 Read；取消 All users 的 Create，不设置表级 Update/Delete。只调整 profiles，不改 Posts 表。
3. **上传新 Function**：Functions → profile-initializer (ID: 6b20a5c7002d0b898fc0) → Deployments → Create deployment → Manual；选择 tar.gz，Entry point = src/main.js，Build command = npm install，Node.js 24，等待 Active；保留 All users 执行权限以及 rows.read、rows.write 两项 scopes。无需新建 Function、API key 或环境变量。
4. **上传网页与日志**：把 index.html、CHANGELOG.md 一并提交至 GitHub Pages 原仓库根目录。等 Pages 构建完成，然后 Ctrl+F5 强制刷新。Commit message 建议：release: V15.1.2.2 profile integration and precise timestamps。
5. **单账户验收**：先退出登录，直接打开 #profile 与 #my-stories，确认无脚本错误且显示登录入口；登录账号 A，确认 profiles 出现唯一资料行，行 ID 等于 Auth user ID，权限为公共 Read、该用户 Update。修改昵称/简介后刷新，确认仍是新资料且没有新行；发一条测试故事，检查作者名和时间（本地时区精确到秒），查看网站 Changelog。
6. **双账户验收**：退出 A 后登录 B（已有或新测试账号），确认新增独立资料行，未读取 A 的私有账户页或覆盖 A 的资料；重复刷新不新增行，退出后个人资料与故事管理不可见。确认 Function Executions 中对应执行已完成且 HTTP 200/201。若初始化失败，网页应显示重试而非假成功。A/B 均测试后再宣布正式验收。

## 设计约定
- Profile 行以 Appwrite 用户 ID 为行 ID，昵称/简介以 profiles 为准；旧 Auth 中简介迁移一次，之后不回写 Auth。名称恰等于邮箱或邮箱前缀时，初始化使用 Community member，可由用户重新编辑。
- 昵称和简介是公开资料；邮箱不写入 profiles，此版不记录 IP。新故事使用发布时保存的昵称；旧故事仍保持发布时保存的名称，若无则显示 Community member/社区成员。
- 登录后的新投稿与资料编辑需要成功初始化 Profile；失败可重试，已有故事仍可浏览。
- 时间按浏览设备本地时区显示，精确到秒，原始数据库 ISO 时间不变。

## 回滚
出现异常时先记录 Function Executions 响应及错误（不要截图 JWT/API key），恢复 GitHub 上一版 index.html 与相应 CHANGELOG.md，必要时将上一份 Function deployment 重新设为 Active。不要删除 profiles 行，不要重新开放 profiles 表的公共创建权限。新版本已编辑的 profiles 名称/简介不会同步回旧版 Auth，因此回滚页面可能暂时显示旧昵称，数据本身仍保留。

## 验证状态
本地 JavaScript 语法检查、模拟后端测试（认证、幂等、并发冲突、权限、邮箱回退）和前端状态逻辑测试已通过；原 CSS、粒子树动画及首页静态内容保持不变。执行环境没有可用的完整 Chromium 浏览器二进制，真实浏览器和 Appwrite 云端端到端验收仍待完成。Active 是部署成功，不代表网站端到端测试已通过。
