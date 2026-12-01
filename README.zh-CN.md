# Madis JSON

[English](README.md) | [简体中文](README.zh-CN.md)

Madis JSON：跨平台大文件 JSON 查看与分析工具。无需把整份文件读入内存即可浏览，支持精确搜索、多文件并排对比和格式导出，把杂乱的数据整理成你要看的模样。

官方网站：<https://madis.top>

## 下载

- 从 [GitHub Releases](https://github.com/MadisTop/madis-json/releases) 或 [Gitee 发行版](https://gitee.com/Madis/madis-json/releases) 获取最新安装包。
- 测试版本会标记为 **Pre-release**。安装前请使用随版本提供的 `SHA256SUMS.txt` 校验文件。
- Windows SmartScreen 或 macOS Gatekeeper 弹出提示时，请先确认下载来源、发布者与校验信息；应用内更新使用的 `.sig` 是 Minisign 验签文件，不是平台代码签名证书。

## 功能亮点

### 大文件也能从容打开

- 字节级扫描器按需读取文件区间；64 位平台不设 4 GiB 人为上限。
- 树形视图使用虚拟滚动，子节点按页加载（每页最多 512 项），不在界面里拼出一棵完整内存树。
- 文件选择器、拖放、文件关联都可以打开文档；也可以直接粘贴 JSON 文本、文件路径或文件本体。

### 对比差异，一眼看清

- 2～8 个文件共用一棵对齐树，展开、收起、选择和纵向滚动全部联动。
- 可在“显示全部”与“只看差异”之间切换；变化的值做字符级红绿高亮，精确指出改了哪几个字符。
- 文件可拖入空的基准列或任意对比列，一次拖入多份会自动从左到右装入；列宽可拖动或用键盘统一调整。

### 找到真正关心的值

- 搜索对象属性名和叶子值，并可逐条定位命中结果。
- 搜索框切换到 JSONPath 模式后，可用 `$.store.book[*].title`、`$..price`、`$[?(@.price > 10)]` 等表达式查询并直接跳到对应节点。
- 右键叶子值即可识别时间戳、ISO 日期、图片、链接、颜色、Cron、HTML、JWT、URL 编码、Base64、Unicode 转义和嵌套 JSON，并复制解码结果。

### 观察窗持续盯住关键字段

- 可固定对象或数组作为观察主目录，输入 `user.profile.name` 或从主树拖入属性；支持跟随选择，也可锁定一条记录逐项翻阅。
- 多条观察路径合并成轻量树，对象和数组只在展开时加载子节点。
- 图片与网页链接可在观察窗内直接预览，脚本、表单和弹窗均受限。

### 杂乱数据进得来，结果出得去

- 直接打开 YAML、TOML、XML、CSV/TSV、INI、properties、`.env`、Markdown 表格、查询串、JSON Lines 和多文档 YAML，自动转换为 JSON 且保留数字精度。
- 粘贴智能提取覆盖 Java/Go/Python/TypeScript/Ruby/PHP/MongoDB 对象打印、Map、日志、代码围栏、JSONP、带注释 JSON、中文全角标点、cURL、JWT、Protobuf 文本和保守修复的未闭合 JSON。
- “文件 → 导出为其他格式”支持 22 种格式：YAML、TOML、XML、CSV/TSV、INI、properties、Markdown，TypeScript、Java、Go、Python、Rust、C#、Kotlin、Swift、Dart、PHP 代码，以及 SQL、Protobuf、GraphQL、JSON Schema；可预览、复制和保存。
- 导出默认开启脱敏，覆盖手机号、身份证、邮箱、银行卡、IP、车牌、统一社会信用代码、护照、数据库连接串和指定字段；等长遮蔽并显示命中次数。

### 日常使用更顺手

- 单安装包内置中英文，默认跟随系统语言，也可在“视图 → 语言”即时切换。
- 浅色、深色、跟随系统三种主题；打开文件、搜索、对比窗、观察窗和窗口置顶都有快捷键。
- 支持 Windows、macOS 和 Linux。安装版静默下载并验证更新，便携版提示手动下载。

## 快速上手

1. 打开 JSON 或受支持的文本文件，也可以把内容粘贴或拖进窗口。
2. 按 `Alt+C`（或点击 `+`）添加对比列，再拖入另一份文件查看差异树。
3. 按 `Ctrl+F` 搜索；切换 JSONPath 模式可按路径查询。
4. 按 `Ctrl+W` 打开观察窗，添加 `id,name,orders.0.price` 等属性。
5. 通过“文件 → 导出为其他格式”预览、脱敏并导出文档。

macOS 下请使用 `Cmd` 代替 `Ctrl`，`Option` 代替 `Alt`。

## 平台安装包

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | NSIS `.exe`、`.msi` |
| Linux x64 | `.AppImage`、`.deb`、`.rpm` |
| macOS Intel | `.dmg` |
| macOS Apple Silicon | `.dmg` |

## 安装与数据（简要）

- Windows NSIS/MSI 新安装默认使用 `%LOCALAPPDATA%\Programs\Madis\JSON`；用户数据根目录在 Windows 为 `%LOCALAPPDATA%\Madis\JSON`，macOS 为 `~/Library/Application Support/Madis/JSON`，Linux 为 `~/.local/share/Madis/JSON`。`Data` 保存持久内容，`State/version-policy` 保存已签名策略与可信时间，`Cache/paste` 保存粘贴临时文件；原始文件仍在原位置。
- Windows/Linux 可传入 `--portable`，或在程序旁放置内容为 `{"version":1}` 的 `portable.json` 启用便携模式。数据保存在程序旁的 `Data` 目录，更新需手动完成。macOS 不支持便携模式，`WKWebView` profile 由系统管理。
- 普通卸载会保留用户数据；在 NSIS 与 MSI 之间切换前请先卸载。

## 版本支持策略

官方版本在仍是最新版时持续可用；发布新版后，旧版最多再使用一个自然月，且不超过自身发布满一年；已验证的策略最多支持 14 天离线使用。过期或被撤销的版本需要更新。

## 数据与隐私

观察窗中可见的网络链接会自动发起访问，可能向目标站点披露 IP 等常规请求信息。网页预览限制脚本、表单、弹窗和同源权限；部分网站会拒绝嵌入。

## 问题反馈

安装或使用中遇到问题，请通过本仓库 Issues 页面反馈；请勿在附件或截图中包含私密 JSON 数据。
