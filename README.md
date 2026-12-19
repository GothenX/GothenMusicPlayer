<p align="center">
  <img src="docs/icon.png" alt="Gothen Music 图标" width="150">
</p>

<h1 align="center">Gothen Music</h1>

<p align="center"><em>一款 Minecraft 游戏内音乐播放器：磨砂玻璃界面、多音源、3D 世界歌词、本地播放、一起听歌、电影镜头、ViPER 风格音效链、无缝切歌与自动换源。</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.3.0-FF5C8A?style=flat-square" alt="版本">
  <img src="https://img.shields.io/badge/MC-1.20.1%20/%2026.1.2-555555?style=flat-square" alt="支持版本">
  <img src="https://img.shields.io/badge/loader-Forge%20·%20NeoForge-555555?style=flat-square" alt="加载器">
  <img src="https://img.shields.io/badge/license-proprietary-555555?style=flat-square" alt="许可">
  <a href="docs/CHANGELOG-0.3.0.md"><img src="https://img.shields.io/badge/更新日志-0.3.0-FF5C8A?style=flat-square" alt="更新日志"></a>
  <a href="https://qun.qq.com/universal-share/share?ac=1&authKey=YNT5GIPT0ZG%2BORDtK%2Bq6BPI%2BfGzQGLVbRO6QCHkCAskOtKD6v%2F0OFEubrNB8ZjM%2F&busi_data=eyJncm91cENvZGUiOiIxMTQwODI3MzY3IiwidG9rZW4iOiJlNkdZTE9vOG91QnFjbGw3TU50djNqdGtSYU5YRzBxNkEvNzQrM1pjcmpGdlVUSkhTb3NKazVDZnM3bkN4SlUvIiwidWluIjoiMzUyMzg1MDg0MyJ9&data=NYZzwb-nin309Xn1wZ_2AifUOr6YhdvRyhUw3C00sY3GVOotL97YsXO-Fe3bn3StIgQgci7nckjh1O45frWBEw&svctype=4&tempid=h5_group_info"><img src="https://img.shields.io/badge/QQ群-1140827367-12B7F5?style=flat-square" alt="QQ 群"></a>
</p>

> [!NOTE]
> **QQ 交流群：`1140827367`** —— 反馈 Bug、音源建议、版本更新提醒都在群里。
>
> 当前版本：`0.3.0` · 作者：Gothen · 主页 / 反馈：<https://github.com/GothenX/GothenMusicPlayer>

## 功能一览

| 🎧 液态玻璃播放器 | 🎤 3D 世界歌词 | 🌐 多音源切换 |
| :---: | :---: | :---: |
| 磨砂玻璃质感的播放卡片，封面 / 歌名 / 歌手 / 收藏 / 进度条一体控制 | 歌词漂浮在世界里；靠近点燃的营火时锚点浮到营火上方 | 网易云 / QQ / 酷狗 / 本地 / 服务器曲库，侧栏随时切换 |

| 💿 本地高品质播放 | 👥 一起听歌 | 🎬 电影镜头 |
| :---: | :---: | :---: |
| 支持 mp3 / flac / ogg，16~24bit、最高 192kHz，两层目录分组歌单 | 建群 + 密码，同服一起听，支持服务器曲目，可限成员控制 | 挂机自动接管相机，环绕 / 俯拍 / 侧后镜头，压黑边滚动歌词 |

| 🎚️ ViPER 音效链 | 🎨 五套主题预设 | 🧩 插件一览 |
| :---: | :---: | :---: |
| 10 段 EQ、低音 / 清晰度、声场宽度、动态 / 混响 / 限幅，可导入导出 ViPER 预设 | 深黑 / 暖白 / 玫瑰 / 海洋 / 紫夜，设置页一键切换 | 附属功能标签内列出已装附属插件、运行状态与声明版本 / 主页 |

## 截图

| <img src="docs/screenshots/home.jpg" alt="首页"> | <img src="docs/screenshots/playlist.jpg" alt="歌单"> | <img src="docs/screenshots/coverflow.jpg" alt="封面墙"> |
| :---: | :---: | :---: |
| 首页 | 歌单 | 封面墙 |

| <img src="docs/screenshots/lyrics-3d.jpg" alt="3D 歌词"> | <img src="docs/screenshots/settings-music.jpg" alt="音乐设置"> | <img src="docs/screenshots/settings-lyrics.jpg" alt="歌词设置"> |
| :---: | :---: | :---: |
| 3D 歌词 | 音乐设置 | 歌词设置 |

---

## 模组简介

GothenMusicPlayer 是一个**客户端**模组：在游戏里打开一个磨砂玻璃风格的播放器，边玩边听歌。它不替换游戏音频引擎，而是复用游戏已经初始化好的音频设备，单独创建自己的 source/buffer 播放，所以**关掉播放器、关掉游戏音效都不影响听歌**，方块、脚步、怪物、UI 音效也完全不受影响。

界面在屏幕上的形态只有两种：

- **灵动岛**：屏幕正上方的小胶囊，显示封面 + 歌名 + 跳动音浪，切歌 / 暂停时会展开成大卡片，有新版本时也会在里面提醒。
- **主菜单播放卡片**：在大厅（标题界面）显示，没歌时是「打开播放器」的空卡，有歌时是完整控制器（封面、歌名、歌手、收藏、上一首 / 播放暂停 / 下一首、可点击进度条）。

## 安装

在 [Releases](https://github.com/GothenX/GothenMusicPlayer/releases) 下载对应版本的 jar，放进 `.minecraft/mods`，进游戏按 **`G`** 打开播放器（0.3.0以前的旧版本默认是 `M`；）。

| 已支持游戏版本 | 加载器  |
|---|---|---|
| 1.20.1 | Forge 47.x |
| 26.1.2 | NeoForge 26.1.2（需 Java 25） | 

> 专用服务器也可以装同一个 jar，用来提供「服务器音乐」曲库。

### 附属插件（可选）

想要更多音源，再装配套插件（与本体版本对齐），插件都在 <https://github.com/GothenX/gmp-plugins>：

| 插件 | 作用 | 要求 |
|---|---|---|
| `GothenMusicPlayer-Moresource-1.0.0.jar` | B 站音源 + YouTube Music 音源 + B 站自动换源 | 本体 ≥ `0.3.0` |

插件可以叠加安装，音源菜单里会按顺序列出所有已注册的音源。

## 音源

| 音源 | 说明 |
|---|---|
| 网易云 | 默认音源，搜索 / 歌单 / 封面歌词； cookie 配置 `netease_cookie.txt` |
| QQ音乐 | 平台音源，与网易云并列可切换 |
| 酷狗 | 平台音源 |
| 本地 | 扫描配置目录下的 `gmpmusic/`，两层目录分组为歌单，支持 mp3 / flac / ogg |
| 服务器音乐 | 只在进入服务器时出现；曲库由服务端扫描音乐目录提供 |
| Moresource 插件（B 站 / YouTube Music） | 搜 B 站 / YouTube Music 上的歌直接听音频；B 站同时负责「自动换源」 |

侧栏可以随时切音源

## 0.3.0 更新

- **默认打开键改为 `G`**（老玩家已保存的按键绑定保留）。
- **配置目录迁移**：从 `config/gmp/` 迁到 `config/gothenmusicplayer/`；首次启动自动迁移收藏、队列、登录态等配置，缓存目录不迁移。
- **本地音乐两层目录**：`gmpmusic/` 下第一层子目录成为歌单，第二层子目录作为可展开的子歌单。
- **服务器音乐默认不缓存**：新增缓存开关，默认关闭（每次从服务端拉取），不再把听过的服务器歌曲默认写到本地。
- **三套界面语言**：English (US) / English (UK) / 简体中文，在「附属功能」标签里三档切换。
- **营火歌词**：靠近点燃的营火（含灵魂营火）时，歌词锚点浮到营火上方；按快捷键（默认 `C`）坐下听歌，靠近营火会显示坐下提示。
- **插件一览**：设置页「附属功能」标签内列出已安装的附属插件、运行状态与声明版本 / 主页。
- **五套主题色预设**：深黑 / 暖白 / 玫瑰 / 海洋 / 紫夜，在「附属功能」标签里切换；磨砂玻璃默认白黑，限定范围内可调。
- 附属功能分组改名「Auxiliary」；

## 本地音乐怎么放

把歌丢进配置目录下的 `gmpmusic/`（会合并扫描并去重）：

```
.minecraft/config/gothenmusicplayer/gmpmusic/
```

- 支持 **mp3 / flac / ogg-vorbis**，FLAC 支持 16~24bit、最高 192kHz、1~8 声道（5.1 会自动混成立体声）。
- 文件名写成 `歌手 - 歌名.mp3` 会自动拆出歌手。
- 同目录放一个同名 `.lrc` 就自动加载歌词；同名 `jpg / png / webp` 会自动当封面。
- 本地没有歌词 / 封面时会自动按「歌手 歌名」联网匹配。
- 目录仅支持两层以内

## 音效设置（Audio effects）

设置中心 → `Audio effects` 分组（默认关闭，打开后才处理音频）：

- **预设**：Flat / Pop / Rock / Electronic / Vocal / Classical / Bass / Night 八套，选 `Custom` 自定义。
- **10 段 EQ**：31 Hz ~ 16 kHz，每段 ±12 dB。
- **低音 / 清晰度**：0~15 dB 的搁架式提升，不动中频。
- **声场宽度**：0%（完全单声道）~ 200%（超宽立体声）。
- **动态 / 混响 / 限幅**：0~100 的压缩量、混响量，限幅器默认开，防止叠加增益后破音。
- **ViPER 预设互通**：把 `viper-preset.xml` 放到配置目录再打开 `Import`，或调好后点 `Export` 导出同一份 XML。
- **无缝切歌**：`Crossfade` 设 0–8 s，配合 `Preload` 预载下一首，曲尾自然淡出、下一首淡入。
- 只处理 1/2 声道、8k–192k 采样率的音频，其它格式原样放过。

## 服务器音乐（多人一起听）

1. 服务端装同一个 jar，把歌放进音乐目录，可以建 `流行/`、`纯音乐/` 这种分类子目录，分类名会显示在歌名前面。
2. 客户端切到「服务器音乐」，就能看到服务端曲库；音频按 256 KB 分块走 MC 自己的连接下发，无需额外端口（可能会占用较大带宽）。
3. 服务器歌曲**默认不缓存**到本地；需要离线复用时再在设置里打开缓存开关。
4. 服务端新增歌曲后，切到服务器音源 / 打开服务器歌单 / 点侧栏「刷新」都会重扫，不用重启服务器。

## 一起听（群组）

- 建群时设**群名 + 密码**（密码可空），同服务器的人输入群名密码就能加入；群名直接决定房间标识，同名群唯一。
- 群主可开关「允许成员控制播放」：关着时只有群主能切歌 / 拖进度 / 暂停。
- 群内文字聊天只走模组自己的通道，不进服务器公屏，保留最近 40 条。
- 一起听支持服务器曲目：全组按同一个相对路径各自去服务端拉歌，谁都不用本地有文件。

## 电影镜头（Cinematic）

挂机自动接管相机：键盘鼠标 **15 秒**（可调）没动就进入电影模式，镜头依次环绕人物、升到 7 格高俯拍、侧后方 120°，每个镜头 12 秒（可调）。

- 进入时上下压出电影黑边，同时藏掉准星与快捷栏，底部黑边里滚动当前歌词（有翻译时附在下面）。
- 任何输入（转视角、动鼠标、点按键、走路）立刻退出，相机回到自己的视角。
- 设置页「Auxiliary」标签可以调：开关、自动开始秒数、每个镜头时长、黑边歌词开关、歌词字号、黑边高度。

## 设置与数据

按 `G` 打开播放器，侧栏「设置」里能调音源、歌词、灵动岛位置、电影镜头、音效、主题色等。

| 文件 / 目录 | 内容 |
|---|---|
| `config/gothenmusicplayer/` | 主配置目录（旧版 `config/gmp/` 首次启动自动迁移） |
| `favorites.json` | 收藏 |
| `playback.json` | 播放队列与进度（下次进游戏从原处续播，状态为暂停） |
| `netease_cookie.txt` | 网易云登录态（可选） |
| `viper-preset.xml` | 要导入的 ViPER 预设（可选） |
| `effects-export.xml` | 导出的音效预设 |

**灵动岛位置**：设置里 `Island X` / `Island Y`（0～1，默认 0.5 / 0.02 = 正上方居中）。想看着小地图、Jade 一起摆位，就在游戏里打开聊天栏直接拖灵动岛，松手自动保存。

## 常见问题

**Q：只有画面没有声音？**
A：先确认游戏本身有声音（音量不是 0）；GMP 复用游戏的音频设备，如果设备初始化失败，说明这台设备的音频后端不支持，换个启动器 / JDK 版本再试。

**Q：打开音效后声音变小 / 有点破？**
A：先看限幅器是否被关掉（关掉后叠加增益可能过 0 dB 而削波），再把 `Dynamics` 调低；`Bass` 和 `EQ` 低频段同时拉满也容易过载。

**Q：放自己的歌时原版背景音乐还在响？**
A：GMP 播放时会把 MUSIC 通道的运行时增益写 0 并停掉当前那首，不改 `options.txt`；停止播放后自动恢复。

**Q：服务器音乐看不到？**
A：它只在真的进入服务器时出现；同时确认服务端装的是同一个 jar。

**Q：自动换源换了别的歌 / 没换？**
A：换源要歌名、歌手、时长三项都对得上才会换，逻辑为宁可不换也不放错版本；B 站上没有对应视频或时长差超过 60 秒时就不会换。

## 许可与归属

- 本模组部分代码以及UI设计基于 Sorihiko 的 **DangoMusic** ，原作者署名与上游许可文本予以保留。
- 自 `0.2.6` 版本起，GMP 本体以**闭源方式**发布：仅以编译后的 jar 形式分发，源代码不在公开仓库提供。Gothen 自有的修改、新增功能、界面实现、文案与美术资源属于专有内容，未经书面授权不得复制、移植或用于其他项目。
- 内嵌第三方组件（Ambient Camera、Inter 字体、ZXing、JOrbis / Jogg、JLayer、Kotlin 标准库等）各自保留原有许可，随包分发；完整说明见 [GMP-版权声明.txt](GMP-版权声明.txt)，本版本更新日志见 [CHANGELOG-0.3.0.md](docs/CHANGELOG-0.3.0.md)。
- Minecraft 客户端 / 服务端及其资源版权归 Mojang Studios / Microsoft；网易云、QQ 音乐、酷狗等平台接口、曲库、封面与歌词版权归各平台与权利人；用户自行放入的音频文件版权归用户或原权利人。
- 本模组只是播放器客户端，本身不包含任何歌曲、封面或歌词文件，也不提供绕过付费 / 版权保护的功能。使用第三方平台接口时请遵守对应平台服务条款与当地法律，账号与合规风险由使用者自行承担。

## 计划（0.3.1）

1.精简沿用自 DangoMusic 的代码
2.联机听歌的房间状态显示
3.更多音源与自定义能力。
具体以后续 Release 为准。

注：本项目由GothenX 及 AI辅助 下完成，若有疑问，请致QQ。本人仅周末及法定节假日有空。