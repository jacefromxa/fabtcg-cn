# GreasyFork 发布机制（脚本 590163）

状态：生效
适用：`probe/fabtcg-cn.user.js` 发布到 GreasyFork 脚本
[590163 · FABTCG中文悬浮窗](https://greasyfork.org/zh-CN/scripts/590163)

## 结论

每周例行**不需要**登录浏览器、也不需要专门的发布脚本。发布通过仓库里已经配置好的
GitHub webhook 自动完成：只要推送到 `main` 的提交里包含
`probe/fabtcg-cn.user.js` 的改动，GreasyFork 就会自动拉取该文件并发布为新版本。

## 已配置的 webhook

| 项 | 值 |
|---|---|
| 仓库 | `jacefromxa/fabtcg-cn` |
| webhook id | `700723306` |
| Payload URL | `https://api.greasyfork.org/zh-CN/users/1631468-jacefromxa/webhook` |
| 事件 | 仅 `push` |
| Content type | `application/json` |
| Secret | 已设置（GF 按 GitHub 的 `X-Hub-Signature` 校验） |
| 创建 | 2026-10-20，Secret 于同日设置 |

GF 的 webhook 是**用户级**的：它按每个脚本的同步标识（sync identifier）匹配推送里改动的
文件，命中该用户自己的脚本就会发布。本脚本的同步标识是
`https://raw.githubusercontent.com/jacefromxa/fabtcg-cn/main/probe/fabtcg-cn.user.js`，
所以只有改动 `probe/fabtcg-cn.user.js` 的推送才会更新 590163。

## 已验证

- 2026-12-08 推送 `f3ed2f8`（改动了 `probe/fabtcg-cn.user.js`，@version 升到 0.7.47）：
  GF 投递成功，`updated_scripts` 含 590163，GF 上版本随之变为 0.7.47。
- 2026-12-09 推送 `6a208cb`（只有数据/翻译，未改脚本文件）：GF 返回
  `No scripts found`——这是正常的，数据由脚本运行时从 jsDelivr CDN 加载，不需要重发脚本。
- Ping 投递返回 `{"message":"Webhook successfully configured."}`，说明 secret 校验通过。

## 版本号规则

- **数据例行（只动数据/翻译/dist）**：不升 `@version`、不改 `probe/fabtcg-cn.user.js`。
  照常提交并推送即可；这类推送 GF 会回 `No scripts found`，属正常——卡牌数据由脚本运行时
  从 jsDelivr 加载，不需要重发脚本。
- **功能或 bug 修复的周**：把 `probe/fabtcg-cn.user.js` 的 `@version` 按 patch +1
  （例如 0.7.47 → 0.7.48），并同步 `CHANGELOG.md` 对应版本标题；推送后 webhook 自动发布 GF。
- **无差异的周**：不提交、不推送、不升版本号、不发布 GF，只报告「无差异」。

## 发布后核对（例行脚本里执行）

~~~powershell
# 1) GF 当前版本（只在改了脚本、升了版本的那周才需要核对是否变了）
curl.exe -sL "https://api.greasyfork.org/en/scripts/590163.json"

# 2) 最近投递应 status=200；改了脚本的那次应含本脚本
gh api "repos/jacefromxa/fabtcg-cn/hooks/700723306/deliveries?per_page=3"
~~~

推送后等 1~2 分钟再查。只改数据的那周，投递回 `No scripts found` 是预期的，不算故障；
只有「改了脚本、升了版本」的那周，才需要核对 GF 版本是否已变。若没变，写进报告，不要反复重推。

## 风险与注意

- **公开且不可撤回**：推送并触发后，GF 上的新版本对所有人可见；升版本号前确认代码已通过
  `npm test` 与构建。
- **Secret 轮换**：若在 GF 网页「重新生成」了 webhook secret，旧 secret 失效，GitHub webhook
  会被 403 拒绝，需要把新 secret 更新到仓库 webhook（`gh api .../hooks/700723306` 的
  `config.secret`）。平时不要动。
- **只认脚本文件**：只改数据/翻译、不改 `probe/fabtcg-cn.user.js` 的推送不会更新 GF，
  这是预期行为（数据走 CDN）。
- **GitHub 投递记录可查**：投递失败、超时可在 webhook 的 deliveries 里看到，据此判断是否需
  人工处理。
- **浏览器登录方案已废弃**：Edge 运行中会独占锁定 Cookies 数据库，且 cookie 为 Chrome v20
  app-bound 加密（用户级 DPAPI 无法解密），因此不再走「读 cookie / 驱动浏览器登录自动发」
  的路线。
