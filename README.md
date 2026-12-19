# kzt · QQ 官方机器人网页控制台

![版本](https://img.shields.io/badge/version-1.8.6-blue.svg)
![框架](https://img.shields.io/badge/框架-咔咔珂%20kakake-0f766e.svg)
![平台](https://img.shields.io/badge/platform-QQ%20Official%20Bot-green.svg)
![Node](https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

**kzt**（插件 ID `GF-kzt`）是一个运行在 **[咔咔珂（kakake）](https://github.com/tc-404/kakake)** 上的 **QQ 官方机器人网页控制台插件**：
不响应任何聊天指令，只负责记录消息、提供统计，并在控制台里给出可视化管理界面。

> 运行框架：**咔咔珂 kakake** — <https://github.com/tc-404/kakake>
> 本插件按它的插件规范开发：目录前缀 `GF-`（QQ 官方机器人）、`package.json` + `plugin.json` + ESM 入口 + 文档，
> 后台页面用 `ctx.router.page` 以远程 React 模块（`webuiModule`）形式挂载。

## 📦 下载与安装

**方式一：发布包（推荐）**

到 [Releases](https://github.com/3671656786/GF-kzt/releases) 下载最新的 `GF-kzt-*.zip`，解压后得到一个 `GF-kzt/` 文件夹，整个放进框架根目录的 `plugins/` 下：

```
kakake/plugins/GF-kzt/
├── index.mjs
├── package.json
├── plugin.json
├── README.md
└── webui/
```

然后在控制台完成三步：

1. **插件管理**里打开 `kzt` 的总开关；
2. 在对应的 **QQ 官方连接**上打开它的连接开关（框架会按账号生成运行副本 `plugins_two/<AppID>/GF-kzt/`）；
3. 打开它的后台页面，用初始密码 `12345678` 登录，**立刻到「系统设置 → 登录与安全」改掉**。

**方式二：克隆源码**

```bash
git clone https://github.com/3671656786/GF-kzt.git kakake/plugins/GF-kzt
```

> 目录名**必须**是 `GF-kzt`：框架按前缀识别插件类型（`GF-` = QQ 官方机器人，`kakake-` = OneBot，`WX-` = 微信，`ss-plugin-` = KOOK），
> 而目录名就是插件 ID，同时决定数据目录 `data/<AppID>/GF-kzt/` —— 改名会让已有日志、密码、置顶数据全部对不上。

## ✅ 兼容性

| 项 | 要求 |
| --- | --- |
| 运行框架 | [咔咔珂 kakake](https://github.com/tc-404/kakake)（插件系统：`plugins/` + `plugins_two/<账号>/`） |
| Node.js | **≥ 20**（推荐 22 LTS，与框架便携包内置运行时一致） |
| 连接类型 | QQ 官方机器人（Gateway WebSocket / HTTPS Webhook） |
| 插件类型前缀 | `GF-` |
| 运行时依赖 | 无强制依赖；`sharp` 由「系统设置 → 安装 Sharp 依赖」按需装到 `data/<AppID>/GF-kzt/runtime-deps/` |

## ✨ 功能

### 登录控制台

打开控制台先要输密码，密码保存在插件配置里（`data/<AppID>/GF-kzt/auth.json`，只存 scrypt 加盐哈希，不存明文）。

- **初始密码 `12345678`**，且登录页会把它**醒目地显示出来**（大号等宽字 + 一键「填入」），登录后顶部也一直提醒
- **新密码规则**：≥ 8 位，且同时包含**大写字母、小写字母、阿拉伯数字、特殊符号**，不能含空格、不能沿用初始密码
- **连续错误锁定**：同一 IP 连续 3 次密码错误 → 锁定该 IP **24 小时**，写入 `auth-security.log`；
  控制台「登录锁定」里可逐个或一键**手动解除**，插件配置里也能解除
- 登录凭证是随机令牌（服务端只存 sha256），默认 7 天有效；改密码后**其他设备立即掉线**
- 侧栏底部「退出登录」可立即注销当前令牌

### 仪表盘
- 按日期查看群聊 / 私聊消息量、消息时段分布曲线
- 群聊使用排行 Top5、用户使用排行 Top5
- Bot 名称、头像、AppID、运行状态

### 使用排行
- 按日期看完整的群聊 / 用户使用排行
- 口径：私聊消息、群里 @机器人 的消息、按钮互动；群里普通闲聊不计入

### 查看消息
- 按会话浏览历史消息，支持关键字搜索、群聊/私聊筛选、会话星标置顶
- **消息渲染**（默认开启）：
  - **实时渲染 Markdown**：标题、加粗/斜体/删除线、行内代码与代码块、列表、引用、分割线、链接、图片、表格，换行原样保留
  - **内嵌按钮还原**：消息附带的键盘会渲染成蓝色按钮，点击行为与 QQ 一致——
    指令按钮**填入输入框**（可改再发）、链接按钮**直接打开**、回调按钮需真实用户点击（控制台会提示无法模拟）
  - **@ 提及**：官方事件里的 `<@member_openid>` / `<@all>` 会按 `mentions` 展开成 `@昵称` / `@全体成员`，并渲染成蓝色胶囊，不再丢失
  - **相关样式**：引用块 `> ` 使用灰色字体；删除线 `~~…~~`、加粗斜体 `***…***`、下划线加粗 `__…__` 均按官方 Markdown 语法渲染
  - **其他机器人的按钮**：这类"蓝色文字"是 markdown 里的 `mqqapi://aio/inlinecmd` 内联指令链接，
    或 `<qqbot-cmd-input text="…" show="…" />` 标签，两种都会还原成可点击的蓝色文字，
    点一下就把指令填进输入框（参数支持 `cmd=` / `command=` / `text=`）
  - ⚠️ **限制**：QQ 客户端底部那排「按钮网格」来自消息的 `keyboard` 字段，而开放平台**不会**把其他机器人消息的
    `keyboard` 下发给事件（已核对原始事件的全部字段），所以控制台无法还原那排网格；好在按钮对应的指令通常也以蓝色文字写在正文里，
    现在都能点。
- **发文字**：输入框上方「文本 / Markdown」分段开关（选择会被记忆）；`Enter` 发送、`Shift + Enter` 换行
- **发按钮**：点「按钮」展开编辑区，一行一个 `文字|指令`；带按钮的消息自动按 Markdown 发送
  （官方限制：按钮只在 Markdown 消息里生效，文字最多 10 字、每行 3 个、最多 5 行，超出会被裁剪）
- **发图片 / 文件**：同一行的「图片」「文件」按钮，选文件即发；
  输入框里已写的文字会作为这条媒体的说明文字，发完自动清空
  - 单次上限 **5MB**（QQ 官方二进制直传硬限制，超限需改用分片上传），超限会直接提示
  - 图片按 `file_type=1`、文件按 `file_type=4` 上传；群聊与私聊各走自己的上传接口
- **消息菜单**：对消息**右键**（手机**长按 0.6 秒**）唤出菜单，可「撤回」或「回复（引用）」
  - 撤回：官方限制发送超过 2 分钟不可撤回；群内撤回他人消息需要机器人是群管理员
  - 回复（引用）：官方 `message_reference.message_id`，输入区会显示引用条；支持官方给的 `msg_idx` / `ref_idx`

### 群聊备注
群聊会话标题旁点「备注」可写 ≤40 字备注，会话列表和聊天页都会显示；留空保存即清除。备注存在插件数据目录 `chat-notes.json`。

### 系统设置
- **外观主题**：6 套内置（极光青绿 / 温暖纸张 / 深海夜航 / 晨雾青竹 / 极简石墨 / 暮色暖橙），点选即切换并记住；桌面/平板/手机自动适配
- **消息渲染**：实时渲染 Markdown / 内嵌按钮可点击，默认开启
- **消息记录保留**：默认**永久保留**；可选 7 / 30 / 90 / 180 / 365 天或自定义天数。
  设了天数后，超出范围的日志文件在写入新消息时自动删除（每小时最多清理一次），也可「立即清理过期记录」；
  面板上实时显示现有文件数、占用体积与日期范围
- **登录与安全**：修改密码（带五条规则即时校验）、已锁定 IP 列表与手动解锁
- **插件自动更新**：版本检测、多下载源、备份与一键安装，带阶段状态提示
- **Sharp 运行时依赖**：检测、一键安装与安装进度轮询

## 🔄 插件自动更新

「系统设置 → 插件自动更新」面板会显示当前版本与最新版本，可手动检查、切换下载源、指定版本安装：

- **版本检测**：查 `3671656786/GF-kzt` 的最新 Release，只认 `GF-kzt-<版本>.zip` 资产；结果缓存 5 分钟，避免控制台轮询打爆 GitHub API。**每次更新都必须升版本号**，同版本重装和降级会被明确拒绝。
- **实时进度**：更新过程按阶段显示百分比与当前阶段，失败也保留进度
- **GitHub API Token（可选）**：面板里可填 Token 解除匿名 60 次/小时限制（认证后 5000 次/小时），并显示核心配额；Token 只存插件数据目录，仅发给 GitHub 官方域名，不会发给第三方下载加速源，留空保存即清除。
- **下载**：支持 GitHub 直连 / 官方 API / gh-proxy / catmak 四个源，首选失败按顺序降级；每个源都先试 `fetch` 再试 Node `https`，带 90 秒超时。
- **官方签名验证**：安装前查 Release 对应 commit 的 GitHub 验签结果与作者；验签通过且作者是官方账号才直接装。否则面板会显示风险，必须点「我已了解风险，继续安装」才会继续（接口返回 409 + `需要风险确认`）。
- **安装**：先在内存里解压并校验（必须含 `index.mjs` / `package.json` / `plugin.json` / `webui/remote.js`，且包内版本与 Release 标签一致），再备份，然后同时覆盖 `plugins/GF-kzt/`（宿主重载的复制来源）与 `plugins_two/<账号>/GF-kzt/`（当前运行副本），最后回读磁盘版本确认。
- **异常处理**：每个阶段（检查版本 / 下载 / 解压 / 校验 / 备份 / 安装 / 回读校验）失败都会停止写入并把阶段和原因写到状态里；面板直接显示错误，不会「假装成功」。下载失败时现有文件不动。
- **回滚备份**：备份放在 `plugins/GF-kzt/update-backups/`（**不写 data 目录**）。它是插件目录的子目录，不会被宿主当成新插件；控制台插件列表删掉 kzt 时备份会一起消失，不用登录服务器。保留最近 3 份，出问题可手动拷回。
- **状态提示**：安装期间面板每 1.5 秒刷新阶段状态；完成后延迟 2.5 秒调用 `ctx.pluginManager.reloadPlugin('GF-kzt')` 自动重载，日志会记录重载结果。
- **下载源偏好**：存在插件数据目录的 `update-config.json`，不随插件更新被覆盖；GitHub API 未认证限流 60 次/小时，通常够用。

> 自动更新只替换插件代码文件（发布包里有哪些就覆盖哪些），不会删除本地 `data/`、日志、备份或你没有提交到包里的文件。

## ⚙️ 插件配置弹窗

控制台插件列表里点「插件配置」，可以直接改这几项（保存即生效，不需要重载）：

| 配置项 | 作用 |
| --- | --- |
| 渲染 Markdown / 内嵌按钮可点击 | 同控制台「系统设置」里的两个开关 |
| 消息记录保留天数 | `0` = 永久；大于 0 时保存即清理过期日志 |
| **解除登录锁定** | 填 IP 解锁单个；填 `*` 解锁全部；保存后该栏自动清空 |
| **重置控制台密码** | 留空不修改；填写则按强度规则校验后立即重置，所有已登录设备掉线 |

## 🔐 忘记密码 / 被锁死了怎么办

1. **首选**：控制台插件列表 →「插件配置」，用「重置控制台密码」或「解除登录锁定」（不需要进控制台）。
2. **忘记密码且进不去配置**：删掉 `data/<AppID>/GF-kzt/auth.json`，重启插件后会恢复初始密码 `12345678`（同时所有登录失效）。
3. **IP 被锁**：控制台「系统设置 → 登录锁定」点「解除」；或删 `data/<AppID>/GF-kzt/auth-locks.json` 再重载插件。
4. 锁定与登录事件都写在 `data/<AppID>/GF-kzt/auth-security.log`，可直接查看。

## 📊 数据与日志

| 路径 | 内容 |
| --- | --- |
| `log/gf/group/<YYYY-MM-DD>.jsonl` | 群聊消息日志（按天追加） |
| `log/gf/private/<YYYY-MM-DD>.jsonl` | 私聊消息日志（按天追加） |
| `log/gf/nicknames.json` | 昵称缓存 |
| `data/<AppID>/GF-kzt/auth.json` | 控制台密码（scrypt 哈希 + 盐） |
| `data/<AppID>/GF-kzt/auth-sessions.json` | 登录令牌（只存 sha256） |
| `data/<AppID>/GF-kzt/auth-locks.json` | 各 IP 的失败次数与锁定截止时间 |
| `data/<AppID>/GF-kzt/auth-security.log` | 登录 / 锁定 / 改密 / 解锁审计日志 |
| `data/<AppID>/GF-kzt/chat-pins.json` | 会话置顶状态 |
| `data/<AppID>/GF-kzt/settings.json` | 渲染开关、消息保留天数、设置版本 |
| `data/<AppID>/GF-kzt/昵称记录/` | 每个用户的昵称记录 |
| `data/<AppID>/GF-kzt/runtime-deps/` | Sharp 运行时依赖 |

`log/gf/` 是控制台唯一的数据源：删掉日志，仪表盘、排行、查看消息都会变空。设了「保留天数」后，旧日志会被自动清理，**这是不可恢复的**。

## 🔌 后端接口

全部挂在 `/kzt` 前缀下（由 `ctx.router` 注册，走框架的 `/api/Plugin/ext/<id>/...` 链路）。
除 `/kzt/auth/status` 与 `/kzt/auth/login` 外，**所有接口都要求登录令牌**
（请求头 `X-Kzt-Token`，或查询参数 `?token=`），否则返回 `401 { needLogin: true }`。

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/kzt/auth/status` | 登录状态（`{已登录, 默认密码, 初始密码, 可尝试次数, 锁定剩余毫秒, ip}`） |
| POST | `/kzt/auth/login` | 登录（`{password}` → `{token}`） |
| POST | `/kzt/auth/logout` | 注销当前令牌 |
| POST | `/kzt/auth/password` | 改密（`{oldPassword,newPassword}` → 新 `token`） |
| GET | `/kzt/auth/locks` | 被锁定的 IP 列表 |
| POST | `/kzt/auth/unlock` | 解除锁定（`{ip}`，传 `*` 解除全部） |
| GET | `/kzt/dashboard` | 仪表盘数据（`?date=YYYY-MM-DD`） |
| GET | `/kzt/rankings` | 使用排行（`?date=`） |
| GET | `/kzt/chats` | 会话列表（`?days=&q=`） |
| GET | `/kzt/chats/messages` | 会话消息（`?scope=group\|private&id=&days=&limit=&offset=`） |
| POST | `/kzt/chats/send` | 发文字（`{scope,id,content,format:'text'\|'md',keyboard?}`，带 keyboard 时强制 md） |
| POST | `/kzt/chats/send-media` | 发图片/文件（`{scope,id,kind:'image'\|'file',name,dataBase64\|url,caption?}`） |
| POST | `/kzt/chats/recall` | 撤回消息（`{scope,id,msgId}`） |
| POST | `/kzt/chats/pin` | 切换置顶（`{key}` 或 `{scope,id}`） |
| GET | `/kzt/settings` | 读取设置（`{Markdown渲染, 按钮可点击, 保留天数}`） |
| POST | `/kzt/settings` | 保存设置（布尔开关 + `保留天数`，0 表示永久） |
| GET | `/kzt/storage` | 日志体积统计（`{文件数, 字节, 最早, 最晚, 保留天数}`） |
| POST | `/kzt/storage/clean` | 立即按保留天数清理 |
| GET | `/kzt/update/status` | 更新状态（当前/最新版本、阶段、错误、下载源、发布页） |
| POST | `/kzt/update/check` | 检查 GitHub 最新 Release |
| POST | `/kzt/update/install` | 安装更新（`{version?,source?}`；成功后延迟重载） |
| POST | `/kzt/update/source` | 保存下载源偏好（`{source}`） |
| GET | `/kzt/sharp-deps/status` | Sharp 依赖状态 |

`send-media` 也可以直接传公网 `url`（`file_data` 与 `url` 二选一）。失败时统一返回 `{ code: -1, message: "…" }`，前端会直接把 `message` 展示出来。

## 🧩 代码结构

- `index.mjs`：插件入口。导出 `plugin_init` / `plugin_onmessage` / `plugin_cleanup`，以及宿主插件配置用的
  `plugin_config_ui` / `plugin_get_config` / `plugin_set_config`；`plugin_onmessage` 仅做「把消息写进日志」一件事。
- `lib/update.mjs`：自动更新模块（版本检测 / 下载降级 / 内存解压校验 / 备份 / 双目录覆盖 / 状态落盘），零第三方依赖。
- `webui/remote.js`：控制台前端（React 远程模块，`kind: module`），内含登录页、仪表盘、排行、消息、设置四个页面。
- `webui/static/`：静态资源目录。


## 🌍 跨平台运行约定（Windows / Ubuntu 22）

- **路径**：磁盘路径全部走 `node:path`，日志在 `<项目根>/log/gf/{group,private}/`，数据走 `ctx.dataPath`；模块 ID / URL 片段走 `统一相对路径()`，恒为 `/`，不依赖宿主 OS。
- **换行**：日志与展示文本统一用 LF（`规范换行()` 把 CRLF / CR 归一为 `
`）；读取兼容 CRLF。
- **Sharp**：插件不再执行 `npm install` / `npm.cmd` / `taskkill` / `rm -rf`，安装完全交给宿主。插件只检测宿主 Sharp；可用时消息图片走缩略代理，不可用时回退原图。插件自身不再声明 `sharp` 依赖，避免 Ubuntu 上触发原生模块编译。
- **权限**：解压安装只写普通文件（0644 由 umask 决定），不依赖可执行位；若宿主 Sharp 原生二进制权限不正确，请在宿主侧修复。
- **环境变量**：不读取 `USERPROFILE` / `APPDATA` 等 Windows 专属变量；只使用宿主传入的 `ctx.frameworkEnv.projectRoot` / `ctx.dataPath` / `ctx.pluginPath`。
- **自动更新**：zip 内路径统一按 `/` 解析并做 `..` / 绝对路径 / 盘符校验；备份用 `os.tmpdir()` 与 `path.sep`，两端一致。

### 部署后验证清单

- **Ubuntu 22**：Node ≥20；确认 `ctx.dataPath` 目录可写；`log/gf/` 可写；宿主 Sharp 可用（系统设置显示“已就绪”）；在线更新后重载正常；多机器人消息按 AppID 隔离。
- **Windows**：同样确认 Node ≥20、数据目录可写；无需 npm / cmd；消息列表右键与手机长按菜单正常；路径中带空格或中文也能正常读写。
- **两端共同**：发送/撤回、Markdown 渲染、图片缩略与原图放大、分页加载、排行榜与仪表盘统计、多机器人隔离、自动更新进度与签名校验。
## 🔄 更新记录

见 [CHANGELOG.md](CHANGELOG.md)。所有发布包都在 [Releases](https://github.com/3671656786/GF-kzt/releases)，
每个资产附 SHA-256 校验值。

## 📄 开源协议

MIT。请在遵循 [QQ 官方机器人开发规范](https://bot.q.qq.com/wiki/) 与 [咔咔珂](https://github.com/tc-404/kakake) 插件规范的前提下使用和修改。
