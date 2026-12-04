# 神秘学小窗

基于 `PyQt6` 开发的 Windows 桌面角色小工具。角色可以悬浮在桌面上、执行入场与待机动画、响应敲击和技能操作，并提供聊天语音、锁定状态、时钟与本地音乐组件。

> 当前版本：`v1.0.4`

## 功能

- 桌面角色：拖动角色、敲击角色头部、触发眩晕与入场动画。
- 角色切换：内置角色，并记住当前选择。
- 技能互动：长按角色唤出技能卡片，拖动鼠标到技能卡片上释放。
- 聊天语音：鼠标移至角色可唤出聊天菜单，包含问候、天气、闲谈等语音。
- 待机与休眠：可检测系统空闲状态、随机播放待机语音，并设置角色休眠倒计时。
- 锁定模式：锁定后角色不可拖动；悬停角色可呼出时钟和音乐组件。
- 时钟组件：显示时、分、秒、日期和星期，可自定义字体与背景颜色。
- 音乐组件：播放 `songs` 目录中的本地音乐，支持上一首、下一首、暂停、音量和播放顺序切换。
- 更新检测：启动后检查 GitHub Release，并可点击版本信息跳转下载页。
- 系统托盘：支持显示角色窗口和退出应用；程序只允许启动一个实例。

## 角色切换与自定义

右键角色，选择“自定义”，可以：

- 在角色页面切换角色。
- 在组件页面设置组件主题。
- 查看基础操作说明、更新日志和相关链接。

角色选择与主题保存在 Windows 用户配置中，之后会自动恢复。

## 本地音乐

将歌曲放入项目根目录的 `songs` 文件夹：

```text
songs/
├── 歌曲1.mp3
├── 歌曲2.flac
└── 这里放入歌曲.txt
```

支持的格式：

`mp3`、`wav`、`flac`、`m4a`、`aac`、`ogg`、`wma`

在音乐组件中双击菜单按钮（`☰`）可以直接打开 `songs` 文件夹。

## 环境要求

- Windows 10 或 Windows 11
- Python 3.12（项目资源与打包配置基于 CPython 3.12）
- `PyQt6`

后面两项为代码编写需求，已打包的程序在相应系统下可以直接运行。

## 源码运行

在项目根目录执行：

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install PyQt6
python show.py
```

如果资源仍无法加载，请确认程序从项目根目录启动，并保留以下目录结构：

```text
reverse_window/
├── show.py
├── individuation.py
├── clock.py
├── music.py
├── ArcanistsHuman/
├── songs/
├── operate_intro.txt
├── update_log.txt
└── 神秘学小窗.spec
```

## 打包为可执行文件

项目已提供 PyInstaller 的 spec 文件：

```powershell
pip install pyinstaller
pyinstaller 神秘学小窗.spec
```

打包完成后，可执行文件位于：

```text
dist\神秘学小窗\神秘学小窗.exe
```

## 字体说明

部分界面使用了字体图标或特殊字体，但**不包含、不再分发**任何字体文件：

- 时钟组件：`Arial Rounded MT Bold`
- 聊天栏和音乐组件图标：`Segoe MDL2 Assets`

上述字体的版权归 Microsoft/Monotype 及其许可方所有缺少字体时，使用前请阅读并遵守各自的字体许可条款。若系统未安装相应字体，文字或图标可能显示异常；缺失字体不会影响主要功能，如有需求请自行从官方渠道下载。

## 项目结构

```text
show.py              角色主窗口、交互、托盘和锁定逻辑
individuation.py     自定义窗口、角色选择、主题和更新检查
clock.py             桌面时钟组件
music.py             本地音乐播放器组件
ArcanistsHuman/      角色资源、GIF 动画、图片与语音
songs/               本地歌曲目录
operate_intro.txt    基础操作说明
update_log.txt       更新日志
神秘学小窗.spec       PyInstaller 打包配置
```

## 已知限制

- 高频切换角色可能使入场动画短暂卡顿。
- 系统卡顿时，角色与锁定状态下的组件可能出现位置偏差，可通过解锁后重新锁定刷新。
- 入场动画刚结束时立即进行互动可能出现轻微卡顿。
- 更新检查依赖 GitHub 网络。
- 推荐从项目根目录运行源码；资源加载同时兼容 PyInstaller 打包后的 `_MEIPASS` 目录。

## 许可与资源说明

项目源代码采用自定义的非商业使用许可，详见 [LICENSE.md](LICENSE.md)。代码许可不包含角色、游戏、语音、图片、GIF 等第三方资源，衍生作品不得用于商业用途。

- 与《重返未来：1999》角色相关的图片、GIF、语音等资源版权属于深蓝互动及对应权利方。下载来源于[merui](https://uttu.merui.net/)，本项目不声明拥有其版权，也不以商业授权为目的提供或分发。
- 项目中部分资源来自 [Pixabay](https://pixabay.com/)，可在遵守 [Pixabay 许可条款](https://pixabay.com/service/license/) 的前提下使用或分发。
- 下载、使用或分发本项目时，请自行确认所包含资源的授权范围及使用合规性。

## 致谢

- [merui](https://uttu.merui.net/)：感谢八咫烏_Merui提供的角色 GIF 等相关资源的下载来源。
- [Pixabay](https://pixabay.com/)：感谢提供部分可分发资源。
- 深蓝互动及《重返未来：1999》：感谢提供项目所致谢的角色及原始内容。
- 特别感谢所有参与测试、反馈问题和提出建议的用户。

本项目持续更新中，非常感谢下载该项目并提供支持的各位，你们的支持是我更新最大的动力！