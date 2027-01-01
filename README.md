# 爱弥斯 · 星辉终端（dsh-aemeath-theme）

《鸣潮》爱弥斯主题的 DeepSeek Harness 插件：像素窗框、透明玻璃全息卡、圆形头像、可替换壁纸、4K 开屏，以及一整套星辉粉紫 UI。

An unofficial, non-commercial fan theme for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) — pixel window frame, clear glass dock cards, circular clickable portraits, a wallpaper / avatar manager, a 4K splash and a starlight pink/cyan skin. Forked from [EITAOT/dsh-yeermu-theme](https://github.com/EITAOT/dsh-yeermu-theme).

[![Listed on ValtersIT IT Projects](https://www.valtersit.com/it-projects/badge.svg)](https://www.valtersit.com/it-projects/)

## 装之前

- DSH `>= 0.2.2-rc.1`，已兼容 `0.4.0-rc.2`（`engines.dsh` 已声明）
- 仓库约 30 MB，其中开屏与背景视频约 25 MB：**首次安装会克隆整个仓库**，慢是正常的
- 装完**需要重启一次**宿主，主题才会加载

## 安装

从仓库装：

```sh
dsh plugin --profile <profile> add https://github.com/Lin-Liszt/dsh-aemeath-theme
```

或者用 Release 里的预构建包（免克隆）：

```sh
dsh plugin --profile <profile> add https://github.com/Lin-Liszt/dsh-aemeath-theme/releases/latest/download/dsh-aemeath-theme.tgz
```

桌面端也可以直接在插件市场里搜「爱弥斯」一键安装。

## 装上以后

| 模块 | 说明 |
|---|---|
| 像素窗框 | 顶部标题栏 + 三边框，纯浮层实现，不改应用视口 |
| 侧栏 | 圆形立绘、台词与三个小按钮：◇ 切换壁纸、◐ 切换透明/白底卡片、＋ 打开壁纸与头像管理面板 |
| 输入框下三块 | 左「时间 · 天气」、中「全息终端」（圆形头像点击轮换、余额、联络键、tok/s、上下文进度）、右「星语」（爱弥斯台词轮换） |
| 玻璃卡片 | ◐ 在「白底」与「液态玻璃」之间切换；液态玻璃通过 SVG 位移滤镜做真实背景折射，标题栏与卡片同透、无独立白膜 |
| 输入框 | 新会话首页的 hero 输入框与会话内输入框统一套用粉紫青渐变玻璃样式，按钮、占位文字一并配色 |
| 壁纸 / 头像管理 | 点 ＋ 打开面板，分「壁纸」「头像」两个模块，可自行添加或删除；壁纸支持 mp4/webm 视频，头像支持 png/jpg/webp/gif |
| 视频背景 | 内置 3 段（花海 1 / 爱弥斯-梦 / Anchored in love），走 Host 的 Range 流式路由，可在管理面板增删 |
| 头像轮换 | 内置 3 张（紫色原图 / 猫耳兜帽 / 心形手势），点击圆形头像轮换，可在管理面板增删 |
| 开屏动画 | 花海 4K 开屏，可点击或按键跳过 |
| 消息气泡 | 粉紫青渐变描边 + 外发光，跟随深浅模式 |
| 设置分区 | 设置 → 爱弥斯：界面不透明度、背景视频强度与压暗、影片选择、固定台词、开屏动画与声音，以及角色扮演开关 |
| 上下文压缩面板 | 设置 → 爱弥斯 末尾；**需另装 [`billion-context-dsh`](https://www.npmjs.com/package/billion-context-dsh)**，未装则不渲染 |
| 余额芯片 | 读 DSH 登录账号的钱包余额（Host 路由 `/aemeath-theme/balance`） |
| 天气 | 固定坐标（广东东莞）的真实预报，来自 [Open-Meteo](https://open-meteo.com)，Host 侧缓存 10 分钟 |

Host 侧路由（`index.js`）：`/aemeath-theme/{bg-1..3.mp4,boot.mp4,side-figure.png,pixel-font,metrics,weather,balance,preset,persona,open-card,acp-config,library,library/upload,library/delete,library/file}`。视频与字体走 Range 流式响应，不做整文件读入。

## 自定义壁纸与头像

- 打开方式：侧栏左下角 **＋**
- 壁纸：添加 `mp4` 或 `webm` 视频；头像：添加 `png`、`jpg`、`webp` 或 `gif` 图片
- 自定义文件保存在 `<DSH_HOME>/aemeath-theme/library/`（默认 `~/.dsh/aemeath-theme/library`），清单在同目录的 `library.json`
- 删除内置项只在当前浏览器记住（`localStorage`），不会删掉包内资产；删除自定义项会同时删除磁盘文件
- 每类至少保留一项

## 换天气坐标

默认查东莞。想换城市，不需要改代码：把坐标写进 `~/.dsh/aemeath-theme/weather.json`

```json
{ "latitude": 23.0207, "longitude": 113.7518, "label": "星炬学院" }
```

文件优先于内置默认值，每次拉取（10 分钟一次）重新读取；文件损坏或坐标越界时静默回退。

## 素材、署名与许可

- 角色、世界观、台词与官方美术 © 库洛游戏（Kuro Games）
- 背景视频、开屏与「爱弥斯-梦」底图取自 Wallpaper Engine 创意工坊（应用 431960），其中视频作者为 B站 UP 主 **@炑月烟火**
- 逐条工坊 ID 与署名见 [CREDITS.md](CREDITS.md)
- 本插件代码与样式：Fork 自 [EITAOT](https://github.com/EITAOT/dsh-yeermu-theme) 的曳尔沐主题，由 Evelyn 改造
- 许可：[CC BY-NC 4.0](LICENSE) —— **禁止任何商业使用**

完整声明（含下架联系方式）见 [NOTICE.md](NOTICE.md)。

## 已知限制

- 目前没有仓库内的截图（商店页从 README 抽取，抽不到就只显示图标）
- 仓库体积主要来自视频；不想要可以在装好后自行替换 `assets/` 里的同名文件，或在管理面板里换掉
- 自定义上传文件存在本机 `~/.dsh/aemeath-theme/library/`，不会随仓库同步

## 开发

资源都在仓库根：`index.js`（Host 半）、`client.js`（Client 半，单文件预构建，无构建步骤）、`cordis.patch.yml`（bundle 补丁层）、`locale/`（插件卡片文案）、`assets/`。

发布新版本：

```sh
node scripts/pack-release.mjs    # 产出 dist/dsh-aemeath-theme.tgz 与 sha256
```

`dist/dsh-aemeath-theme.tgz` 保持不带版本号，这样 Release 的 `latest/download/` 链接不会在下次发版后 404。
