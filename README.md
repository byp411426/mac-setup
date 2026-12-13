# Mac 装机清单 · Java 开发

[下载 Markdown](https://github.com/byp411426/mac-setup/releases/download/v1.0/Mac-Setup.md) · [文件暂存架 DMG（Apple 芯片）](https://github.com/byp411426/GlassShelf/releases/download/v1.4/GlassShelf-1.4-arm64.dmg)

[右键新建与默认软件](#1-右键新建与默认软件) · [文件暂存架](#2-文件暂存架) · [系统手感](#3-系统手感) · [主力软件](#4-主力软件) · [Java 开发](#5-java-开发) · [项目依赖命令](#6-项目依赖命令) · [验收](#7-验收)

## 准备工作

- [ ] 完成公司设备注册、SSO、双重验证、IM、邮箱、内网、证书和指定 VPN。问 IT 软件中心在哪、能否自装 Homebrew、访达扩展和本地编译的 App。
- [ ] 找团队要仓库入口、工作邮箱、IDEA 授权、JDK 发行版与版本、Maven 配置、测试命令、开发环境和启动参数。等待权限时先调第 3 节。
- [ ] 软件中心已装的直接用。确认公司允许的 AI 客户端、服务商、代码范围、截图和剪贴板工具后，再装对应项。不要迁移个人账号、SSH 私钥、浏览器资料、剪贴板历史、代理订阅、AI 配置库或个人云盘。
- [ ] **常用组合**：Chrome、IDEA、Snipaste、Clipy、iRightMenu、Keka、文件暂存架、Quiet / Typora、Codex、Antigravity、Claude Code、CC Switch。最后再根据仓库补数据库和消息队列。

### 所有安装命令的前提

先在「终端」检查。以下按 macOS 默认 zsh 编写。**每个代码块独立，按需选行**。旧机版本用于识别，Homebrew 默认装当前版本。若整段复制带 # 注释的命令，先在当前 zsh 窗口单独执行一次 `setopt interactivecomments`。

```bash
uname -m                   # arm64 选 Apple 芯片版，x86_64 选 Intel 版
xcode-select -p            # 能返回开发工具路径即可
git --version
command -v brew
```

缺开发工具时执行 `xcode-select --install`，等安装完成。允许自装时从 [Homebrew 官网](https://brew.sh/zh-cn/) 安装，可选官网提供的 macOS 安装包。按安装器 Next steps 把 shellenv 那一行写入 ~/.zprofile 一次。若新终端还找不到 brew，按实际路径在当前窗口加载：

```bash
if [[ -x /opt/homebrew/bin/brew ]]; then
  eval "$(/opt/homebrew/bin/brew shellenv)"
elif [[ -x /usr/local/bin/brew ]]; then
  eval "$(/usr/local/bin/brew shellenv)"
fi
brew --version
brew --prefix
```

## 1. 右键新建与默认软件

### 1.1 先恢复访达右键新建 Markdown、Excel 和文件夹

**旧机用的是 [iRightMenu 普通版 1.1.7](https://apps.apple.com/cn/app/id1542347829?mt=12)**。普通版内置 17 种文件模板，以下优先配置 Markdown 和 Excel。

| 公司电脑情况 | 采用的办法 |
| --- | --- |
| 软件中心可装，或允许登录 App Store | 优先装上面的同款普通版。只需商店分发时，不必开启个人 iCloud 同步 |
| 不允许登录个人 Apple 账号 | 先让 IT 分发普通版。另有 [官网 iRightMenu Pro DMG](https://rm.byteage.com/zh/download)，可直接下载安装，需另行授权或付费，界面可能不同 |
| 不能装扩展，也不想购买 | 使用本节下方的本地模板法，保留 MD、Excel 新建能力 |

- [ ] 打开一次 iRightMenu。进入「系统设置 → 通用 → 登录项与扩展」，在扩展中找「访达」或「按 App」下的 iRightMenu，打开访达扩展。旧系统可在设置里搜“扩展”。[Apple 设置说明](https://support.apple.com/zh-hans/guide/mac-help/mtusr003/mac)
- [ ] 普通版打开「新建文件 → 启用新建文件」。勾选 **Markdown.md、Excel.xlsx、Word.docx、TXT.txt、PPT.pptx**。按住名称拖动排序，建议 MD、Excel 排前面。想建完就输入内容选「新建后打开」，想先命名选「新建后选中」。
- [ ] 更多内置模板有 RTF、XML、Pages、Numbers、Keynote、WPS 文字/表格/演示、Python、Shell、CSS、JavaScript。按需勾选。
- [ ] 「其他菜单 → 启用其他菜单」里可按需放复制路径、在终端打开、用 IntelliJ IDEA 打开。新建文件夹本来就有，访达空白处右键或 ⇧⌘N。复制完整路径也可以选中文件按 ⌥⌘C。
- [ ] **验收**：访达 → 下载，新建一个空文件夹并进入，在空白处双指轻点 → 新建文件 → Markdown，再建 Excel。确认文件名没有多出 .txt，表格能打开、输入、保存。最后测试桌面。桌面项目隐藏时，先在访达窗口内验证。
- [ ] 若菜单不出现，先确认点的是本地可写文件夹空白处，退出并重开 iRightMenu，再核对扩展。下列只读命令查普通版，旧机输出前有 `+`。没有结果时先确认版本，Pro 的插件标识可能不同。

```bash
pluginkit -m -A -D | grep -i 'irightmenu'
```

**不用账号的替代办法**：在访达建「文稿/模板」，用 Quiet 或 Typora 保存「空白.md」，用获准的 Excel 或 WPS 保存真正的「空白.xlsx」。把模板文件夹拖到访达侧栏。选模板 ⌘C，到目标目录 ⌘V 后回车改名。这样保留了有效的 Excel 工作簿格式。只建 Markdown 时，在目标目录打开终端：

```bash
touch "开发记录.md"
open "开发记录.md"
```

### 可选：不装 iRightMenu 也保留右键新建

公司允许用系统「自动操作」时，可以自己做两个[访达快速操作](https://support.apple.com/zh-cn/guide/mac-help/mchl97ff9142/mac)。区别在于要**右键目标文件夹图标**，空白处不会出现这个入口。

1. 先准备上面的「文稿/模板/空白.md」和「文稿/模板/空白.xlsx」，文件名要一致。
2. 打开「自动操作」（Automator）→ 新建文稿 → 快速操作。设为在「访达」接收「文件夹」。添加「运行 Shell 脚本」，Shell 选 /bin/zsh，传递输入选「作为自变量」。
3. 粘贴下方代码，保存为「新建 Markdown」。复制这个工作流程，把第一行改成 `ext=xlsx`，另存为「新建 Excel」。
4. 访达右键目标文件夹 → 快速操作 → 新建 Markdown。重复运行会自动编号，保留已有文件。

```zsh
ext=md
template="$HOME/Documents/模板/空白.$ext"
[[ -f "$template" ]] || { echo "找不到空白模板" >&2; exit 1; }
for dir in "$@"; do
  [[ -d "$dir" && -w "$dir" ]] || continue
  dest="$dir/未命名.$ext"
  n=2
  while [[ -e "$dest" || -L "$dest" ]]; do
    dest="$dir/未命名 $n.$ext"
    (( n++ ))
  done
  /bin/cp -n "$template" "$dest" || exit 1
done
```

### 1.2 Markdown、Office 与默认打开方式

旧机实际用 macOS 文件关联查询，并用临时文件复核。**Quiet 已安装，双击 .md 实际启动 Typora**。想用 Quiet 就把它改成默认。

```bash
brew install --cask quiet-md     # Quiet，旧机 0.2.11
brew install --cask typora       # 复刻旧机默认时选它，需要相应许可
```

- [ ] [Quiet 下载](https://github.com/s1dashu/quiet-md/releases) · [Typora 下载](https://typora.io/)。旧机 Typora 浅色主题 Github，深色 Night，开启独立深色主题。
- [ ] 选中一个 .md → ⌘I 显示简介 → 打开方式 → 选 Quiet 或 Typora → **全部更改**。再双击另一个 .md 验证。只想临时切换用右键「打开方式」。
- [ ] 旧机 .xlsx、.docx、.pdf 交给 WPS，.java 交给 IDEA，.txt 交给文本编辑，网页交给 Chrome。新机按公司授权选 Excel / Word 或 WPS。可把 .json、.yaml 也关联到 IDEA，避免为了打开配置文件多装编辑器。

### 1.3 Keka 压缩与解压

```bash
brew install --cask keka
open -a Keka
```

- [ ] 旧机 Keka 1.5.2。[官网下载 DMG](https://www.keka.io/zh-cn/) 可跳过 App Store。打开 Keka 选 ZIP（便于跨平台）或 7Z，把文件夹拖到窗口压缩；将压缩包拖到 Keka 图标解压。
- [ ] **旧机真实关联**：ZIP、7Z 由系统归档实用工具打开，RAR 由 WPS 打开。如果希望这些都用 Keka，分别对 .zip、.7z、.rar 执行一次 ⌘I → 打开方式 → Keka → 全部更改。用普通文本先压再解，核对内容。

## 2. 文件暂存架

### 直接安装（Apple 芯片）

- [ ] [下载 GlassShelf 1.4 DMG](https://github.com/byp411426/GlassShelf/releases/download/v1.4/GlassShelf-1.4-arm64.dmg) · [发布说明与校验文件](https://github.com/byp411426/GlassShelf/releases/tag/v1.4)。适用于 macOS 15 及以上的 Apple 芯片 Mac，不用装 Swift 或登录 GitHub。
- [ ] 双击 DMG，把「文件暂存架.app」拖入「Applications（应用程序）」文件夹。推出磁盘映像，从「应用程序」启动。按 ⌘⌥T 显示面板。
- [ ] 这个版本使用本地临时签名，没有 Apple 开发者 ID 签名和公证。macOS 或公司管理策略可能阻止启动，遇到限制时请交给 IT 审核。公开版使用独立应用标识，不附带个人数据。

### 可选：从源码构建

[GlassShelf 源码](https://github.com/byp411426/GlassShelf) 支持 macOS 15 及以上。Intel Mac 或需自行编译时，准备 Swift 6 工具链和 Git。构建需要访问 GitHub 下载 HotKey 依赖。已安装 DMG 版可跳过。

```bash
swift --version
mkdir -p "$HOME/Developer"
cd "$HOME/Developer"
git clone https://github.com/byp411426/GlassShelf.git
cd GlassShelf
git checkout --detach ec29d10a6558cad7212a0d73d9ea42e7cb001848
git rev-parse --short HEAD       # 本次验证版本 ec29d10
./check.sh && ./build-app.sh && open .build
```

- [ ] 看到 7 行 PASS 且构建成功，访达会打开 .build。把「文件暂存架.app」拖到「应用程序」再打开。无写入权限时按公司规定用个人「应用程序」目录。如果系统阻止运行，交给 IT 核验。
### 使用习惯

- [ ] **恢复旧手感**：⌘⌥T 呼出/收起，Esc 隐藏；设置 → 玻璃透明度 **7%**。首次启动会尝试注册登录项，在「系统设置 → 通用 → 登录项与扩展」核对状态。右键菜单栏图标可添加文件或退出。
- [ ] 访达选中文件 → 右键 → 服务 → 加入文件暂存架。若服务未出现，直接拖进面板，或复制文件后在面板按 ⌘V。⇧⌘N 新建集合。
- [ ] **验收**：把刚建的 .md 和一个普通文件夹都放进来，按住 ⌘ 多选，从任一项拖到测试文件夹，确认两项都传过去。再收起并重新呼出面板。
- [ ] 直接粘贴截图会写入「图片/文件暂存架」，本机还会保留文件引用和使用记录。涉及敏感内容时按公司规定处理。下载仓库不会恢复你个人电脑暂存过的文件。

## 3. 系统手感

**先试三指拖窗口，再试四指左右滑。** 旧机三指水平、垂直轻扫均关闭，三指拖移开启。新机的手势选项会随拖移方式改变，按下面的顺序设置。

### 先改这些常见差异

下表用普通新账户的常见状态作参考。具体菜单和选项随 macOS 版本、设备型号和管理策略而变。

| 项目 | 新机常见状态 | 你的旧机与设置入口 |
| --- | --- | --- |
| 三指拖移 | 未开启 | 系统设置 → 辅助功能 → 指针控制 → 触控板选项 → 使用触控板进行拖移 → 三指拖移 |
| 桌面与全屏 App | 三指或四指 | 触控板 → 更多手势 → 在全屏 App 之间轻扫，选四指左右。调度中心用四指上滑，App 窗口用四指下滑 |
| 轻点来点按 | 常需手动开 | 触控板 → 光标与点按 → 轻点来点按开启，辅助点按选双指。用力点按开启，点按力度中档 |
| 程序坞 | 常驻、放大关闭 | 桌面与程序坞 → 放底部、自动隐藏和放大均开。旧值大小 47、放大 89，滑块调到接近即可 |
| 扩展名、路径栏 | 常隐藏 | 访达 → 设置 → 高级 → 显示所有文件扩展名。访达 → 显示 → 显示路径栏，快捷键 ⌥⌘P |
| 搜索与视图 | 常搜整台 Mac | 访达 → 设置 → 高级 → 执行搜索时选“搜索当前文件夹”。⌘2 列表视图，⌘J 可设为默认 |
| 磁盘与新窗口 | 按版本核对 | 访达 → 设置 → 通用，桌面显示硬盘、外置磁盘和可移除媒体。新窗口指向启动磁盘根目录 /，可选“其他”后按 ⇧⌘G 输入 / |

### 通常只需核对

- [ ] **自然滚动开**。触控板 → 滚动缩放、鼠标 → 自然滚动。旧机跟踪速度是触控板 1.5、鼠标 1.0，滚轮 0.4412，均为内部值。接上鼠标实测，旧机另装有 iScroll，未确认其独立反转设置。
- [ ] 双指捏合、旋转、双指轻点两下智能缩放均开。双指从右缘向左滑出通知中心。右下角触发角为快速备忘录。
- [ ] 键盘 → 输入法保留 ABC 和简体拼音。⌃空格切换输入源，⌘空格打开聚焦。菜单栏时钟显示星期、上午或下午。
- [ ] 旧机访达开启“30 天后移除废纸篓中的项目”。这会自动删除文件，新机自行决定是否启用。

[Apple 三指拖移](https://support.apple.com/zh-cn/102341)　·　[触控手势](https://support.apple.com/zh-cn/102482)　·　[访达设置](https://support.apple.com/zh-cn/guide/mac-help/mchlp2803/mac)

### 桌面、菜单栏与窗口

- [ ] 系统设置 → 桌面与程序坞 → 桌面与台前调度。旧机**台前调度关闭**，点按墙纸显示桌面设为「仅在台前调度中」，避免点一下背景就移走窗口。「在桌面上显示项目」关闭，桌面小组件保留。想让右键新建的文件立即可见，可改为显示项目。[Apple 桌面设置](https://support.apple.com/zh-cn/guide/mac-help/mchl534ba392/mac)
- [ ] 访达里的「显示硬盘」控制允许显示哪些磁盘，系统的「显示桌面项目」控制桌面整体。看不到新建文件时先用 ⇧⌘D 打开桌面目录。旧机「桌面与文稿」未同步到 iCloud。
- [ ] 双击窗口标题栏设为缩放或最大化。菜单栏显示电池百分比，在系统设置搜索「电池百分比」。Dock 固定 Chrome。旧机速度值是偏好文件内部刻度，无需写入系统。
- [ ] 新机如果不习惯鼠标滚动，先只调系统的自然滚动，分别试触控板和外接鼠标。旧机有 iScroll 和登录组件，未查到它的反向规则，暂不自动恢复。
- [ ] 只读复查下面几项，依次期望为 1、1、1、2、1、1、1。尚未写入的偏好可能提示不存在，最终以手势和界面为准。

```bash
defaults read -g com.apple.swipescrolldirection
defaults read com.apple.AppleMultitouchTrackpad Clicking
defaults read com.apple.AppleMultitouchTrackpad TrackpadThreeFingerDrag
defaults read com.apple.AppleMultitouchTrackpad TrackpadFourFingerHorizSwipeGesture
defaults read -g AppleShowAllExtensions
defaults read com.apple.finder ShowPathbar
defaults read com.apple.dock autohide
```

## 4. 主力软件

### 浏览器、截图、剪贴板

```bash
brew install --cask google-chrome
brew install --cask snipaste
brew install --cask clipy
```

- [ ] [Chrome](https://www.google.com/chrome/) → 单独建工作资料 → 设为默认浏览器。测试公司登录、文档和代码库。旧机网页和 .html 都由 Chrome 打开。
- [ ] [Snipaste](https://formulae.brew.sh/cask/snipaste) 旧版 2.10.8。开启登录启动，取消「按 Esc 取消截图时询问」。按系统提示在隐私与安全性 → 屏幕与系统音频录制，允许需要的屏幕录制权限，重开应用。偏好设置 → 快捷键确认「截图」「贴图」；若显示 F1/F3 且键盘控制亮度，按 fn+F1 / fn+F3。旧配置未记录自定义键，功能键以新机界面为准。先截图复制，再贴到窗口上，最后 Esc 收起。系统备用 ⇧⌘4，附加 ⌃ 复制到剪贴板。
- [ ] [Clipy](https://github.com/Clipy/Clipy) 旧版 1.2.1。勾选登录时启动。主菜单 **⇧⌘V**，历史 **⌃⌘V**，片段 **⇧⌘B**。登录后检查菜单栏图标。先复制 A、再复制 B，调历史选 A；不能自动粘贴时按需检查辅助功能。IDEA 内 ⇧⌘V 可能冲突，保留常用的一边。
- [ ] 剪贴板会保留复制内容。禁止记录历史时跳过 Clipy。公司不允许第三方截图时用系统截图。

### AI 编程和网络

先在空目录检查登录和版本。系统预装或公司分发的客户端优先，避免重复装到不同路径。首次使用先核对企业账号、服务地址和代码权限。

| 名称 | 安装方式 | 装完怎么查 |
| --- | --- | --- |
| [Codex 桌面](https://developers.openai.com/codex/app/) | 旧机使用 ChatGPT 桌面端。根据官方入口或公司软件中心选择桌面端，ChatGPT 对应 `brew install --cask chatgpt` | 登录后确认账号有 Codex 工作区入口 |
| [Codex CLI](https://github.com/openai/codex) | `brew install --cask codex` | `codex --version`，旧机 0.177.3 |
| [Antigravity](https://antigravity.google/download/) | `brew install --cask antigravity` | 打开空目录，旧机桌面 2.35.2 |
| [Antigravity CLI](https://antigravity.google/docs/getting-started/) | `brew install --cask antigravity-cli` | `agy --version`，旧机 1.5.30 |
| [Claude Code](https://code.claude.com/docs/en/overview) | `brew install --cask claude-code` | `claude --version`，旧机 2.1.326。无需为它另装 Claude 桌面端 |
| [CC Switch](https://github.com/farion1231/cc-switch/releases) | `brew install --cask cc-switch` | 旧机公共应用目录 4.0.47、个人目录 3.8.3。新机只装一份。先验证原生 CLI，再新增获准的配置 |
| [FlClash](https://github.com/chen08209/FlClash/releases) | 旧版 0.9.5。仅在允许时从官方发布页选 macOS 对应架构包 | 先用公司指定 VPN。未确认可用的官方 Brew 包，因此保留手动下载入口。不要复制个人订阅或默认接管系统代理 |

```bash
which -a codex claude agy       # 核对实际命中的路径，尤其检查 npm 版和独立版重复
codex --version
claude --version
agy --version
```

## 5. Java 开发

### 先装 IDEA

```bash
brew install --cask intellij-idea
open -a "IntelliJ IDEA"
```

[IDEA 官方下载](https://www.jetbrains.com/idea/download/) · 旧机 2025.1.7。公司固定版本时用软件中心或指定安装包。先导入团队格式化、检查规则和编码配置。旧机控制台自动换行，Code Vision 的引用计数关闭；设置搜索 Soft Wraps、Code Vision 即可调整。插件在 Settings → Plugins → Marketplace 按需搜 Alibaba Java Coding Guidelines、Apipost、VO2DTO、Claude Code，先看是否兼容并获准。

**旧机有三套答案。** jenv 选中 17，系统 java_home 默认返回 24，终端和 Maven 实际运行在 Homebrew 25.0.4。旧机的 .zshrc 两次初始化 jenv，随后又写死 JDK 25 并把它放在 PATH 前面。新机只保留一种切换方式。

### 工具与身份

- [ ] 终端执行 `uname -m` 看芯片，`arm64` 对应 Apple 芯片。运行 `xcode-select -p` 和 `git --version`。缺命令行工具且允许自装时执行 `xcode-select --install`。
- [ ] 优先用软件中心。允许使用 [Homebrew](https://brew.sh/zh-cn/) 时按官网安装并执行安装器给出的 shellenv 提示，重开终端用 `brew --version` 检查。旧机前缀为 /opt/homebrew。
- [ ] 用企业 SSO 或新建的工作密钥拉仓库。进入仓库后，用 `git config --local user.name "工作姓名"` 和 `git config --local user.email "公司邮箱"` 设置真实值。用 `git var GIT_AUTHOR_IDENT` 核对。

### 跟项目选 JDK 和构建工具

先查 README、CI、pom.xml、.java-version 和工具链要求。**下面仅以团队要求 JDK 17 为例**。已有合适 JDK 就跳过安装。旧机临时指定 17 后，实测 Maven 3.9.11 已切到 Temurin 17.0.16。

```bash
brew install --cask temurin@17
/usr/libexec/java_home -V
export JAVA_HOME="$(/usr/libexec/java_home -v 17)"
export PATH="$JAVA_HOME/bin:$PATH"
java -version
javac -version
```

- [ ] 以上 export 只在当前终端生效。单版本确认无误后才把两行放入 ~/.zshrc。多项目可统一用 jenv，启用 export 插件并初始化一次，别再写死 JAVA_HOME。重开终端复查。
- [ ] 有 mvnw 用 `./mvnw -v`，有 gradlew 用 `./gradlew --version`。没有 Wrapper 且团队允许当前版本时再用 `brew install maven` 和 `mvn -v`，核对 Java version 和运行路径。
- [ ] 向团队领取 ~/.m2/settings.xml 和内部证书。旧文件根节点为 mirror，标准根节点应为 settings，层级为 settings → mirrors → mirror。不要照搬旧文件或整个 .m2 仓库。

### 让 IDEA 和终端一致

- [ ] Project Structure → Project SDK 选项目 JDK。Settings → Build Tools → Maven 选 Wrapper 或指定版本，核对 User settings file、Importing 的 JDK、Runner 的 JRE。Gradle 项目核对 Gradle JVM。
- [ ] 在开发环境按团队命令跑指定测试，再到 IDEA 跑同一测试。遇到 401/403 先核对登录和私服权限，PKIX 错误找 IT 核实证书链。最后按团队配置启动，确认接口可用。

[Temurin 17](https://formulae.brew.sh/cask/temurin%4017)　·　[Maven 安装](https://formulae.brew.sh/formula/maven)　·　[Maven 镜像配置](https://maven.apache.org/guides/mini/guide-mirror-settings)

### 多 JDK 项目选项

旧机还装了 Oracle 17.0.12、Temurin 24.0.2、Homebrew 27，以及 **x86_64 的 Temurin 8u462**。如果团队要求 8，先确认是否有公司认可的原生 arm64 发行版。JDK 21 是可选示例。切换工具和固定 JAVA_HOME 两种方案选一种。

```bash
brew install --cask temurin@21       # 仅项目需要 21
brew install jenv
mkdir -p "$HOME/.jenv/versions"
```

使用 jenv 时，在 ~/.zshrc 只保留一份下面的初始化，移除自己写死 JDK 版本的两行后再开新终端。不要把旧机整份 shell 配置复制过来。

```bash
export PATH="$HOME/.jenv/bin:$PATH"
eval "$(jenv init -)"
```

```bash
jenv enable-plugin export
jenv add "$(/usr/libexec/java_home -v 17)"   # 仅已安装 17 时
jenv add "$(/usr/libexec/java_home -v 21)"   # 仅已安装 21 时
jenv versions
jenv shell 17                              # 当前窗口示例，版本名以列表为准
jenv version
which java
echo "$JAVA_HOME"
java -version
```

### Maven 私服、构建和测试

- [ ] 先看仓库有没有 mvnw / gradlew。旧机全局 Maven 3.9.11，IDEA 内置 3.9.9。若要求 Maven 3.9.x，先选项目 Wrapper 或团队固定包，直接 brew install maven 可能装到更高版本。
- [ ] 在仓库根目录运行下方对应的一组命令。多模块项目先询问要跑的模块和单测，别在未确认环境时直接启动整套服务。

```bash
mkdir -p "$HOME/.m2"
# 用团队提供的文件放到 ~/.m2/settings.xml，已有文件先核对，避免覆盖
xmllint --noout "$HOME/.m2/settings.xml"
xmllint --xpath 'local-name(/*)' "$HOME/.m2/settings.xml"  # 应为 settings，仅检查根节点

# Maven Wrapper 项目
./mvnw -v
./mvnw -DskipTests compile
./mvnw -Dtest=ExampleTest test           # 把 ExampleTest 换成项目中的单测类名

# 无 Wrapper 且团队允许当前版本
brew install maven
mvn -v
mvn -DskipTests compile
mvn -Dtest=ExampleTest test

# Gradle Wrapper 项目
./gradlew --version
./gradlew test --tests '包名.测试类名'
# 确无 Wrapper 且团队需要全局 Gradle 时
brew install gradle
gradle --version
```

首次下载卡住先查 VPN、仓库地址、证书和权限。Wrapper 下载本身也可能需要内部镜像。IDEA 重新加载 Maven 后，在同一个测试方法点运行，与终端结果对照。临时指定 JDK 17 只跑一条命令可用 `JAVA_HOME="$(/usr/libexec/java_home -v 17)" mvn -v`。

## 6. 项目依赖命令

**先看项目现成的 Compose 和开发环境。** 旧机 Brew 报告 PostgreSQL 17.10、Redis 8.4.0、Kafka 4.3.1、RabbitMQ 4.3.4 在运行，MySQL 9.6.0 已安装但不由 Brew 启动。新机先按项目版本选，不必全部开启。

### 6.1 容器与本地服务二选一

```bash
brew install --cask docker-desktop   # 公司允许 Docker Desktop 时
open -a Docker
# 等 Docker 启动，在仓库提供的 compose 文件目录内执行
docker version
docker compose version
docker compose config --services     # 先看有哪些服务
docker compose up -d redis           # 示例，仅在项目服务名叫 redis 时运行
docker compose ps
docker compose stop redis
```

下表用于**需要在 Mac 本机运行**的服务。安装与启动分开。运行 `brew services run` 后不注册登录启动；确认以后每天都需要才使用 `brew services start`。同名服务不要同时在 Docker 和 Brew 启动。

| 服务 | 安装 | 临时启动 | 验证 | 停止 |
| --- | --- | --- | --- | --- |
| Redis | `brew install redis` | `brew services run redis` | `redis-cli ping` 预期 PONG | `brew services stop redis` |
| PostgreSQL 17 | `brew install postgresql@17` | `brew services run postgresql@17` | `"$(brew --prefix postgresql@17)/bin/pg_isready"` | `brew services stop postgresql@17` |
| MySQL 8.4 示例 | `brew install mysql@8.4` | `brew services run mysql@8.4` | `"$(brew --prefix mysql@8.4)/bin/mysqladmin" -u root -p ping` | `brew services stop mysql@8.4` |
| Kafka | `brew install kafka` | `brew services run kafka` | `kafka-topics --bootstrap-server localhost:9092 --list` | `brew services stop kafka` |
| RabbitMQ | `brew install rabbitmq` | `brew services run rabbitmq` | `"$(brew --prefix rabbitmq)/sbin/rabbitmq-diagnostics" -q ping` | `brew services stop rabbitmq` |

- MySQL 第一次启动先阅读 `brew info mysql@8.4`，按提示执行 `"$(brew --prefix mysql@8.4)/bin/mysql_secure_installation"` 设置本地密码，再验收。项目需要别的版本时按团队版本走。
- **pgvector**：先 `brew info pgvector`。编写时 Brew 的构建依赖为 PostgreSQL 18、19。项目是 17 时选团队提供的兼容镜像或对应版本构建，不直接假设 `brew install pgvector` 就能让 17 加载。可在目标库查 `SELECT name, default_version, installed_version FROM pg_available_extensions WHERE name='vector';`。
- 核对端口和服务状态，发现端口被占用时先查是谁在用。

```bash
brew services list
lsof -nP -iTCP:3306,5432,6379,9092,5672,15672 -sTCP:LISTEN
```

### 6.2 前端联调

旧机 nvm 管理 Node 22.18.0、24.15.0，pnpm 10.15.0。按项目 .nvmrc 和 package.json 的 packageManager 选择。只有需要本地跑前端时才装。

```bash
brew install nvm
mkdir -p "$HOME/.nvm"
# 这两行也可放到 ~/.zshrc 一次
export NVM_DIR="$HOME/.nvm"
source "$(brew --prefix nvm)/nvm.sh"

# 在有 .nvmrc 的仓库
nvm install
nvm use
# 没有 .nvmrc 且需要复刻旧机时，从以下两行挑一行
nvm install 22.18.0
nvm install 24.15.0
node -v
npm -v
npm install -g pnpm@10.15.0       # 仅项目需要该版本且未用 Corepack 管理时
pnpm -v
pnpm install --frozen-lockfile    # 在 pnpm 项目根目录运行，先配置团队 npm 源
```

### 6.3 其他工具速查

| 需要做什么 | 命令或入口 |
| --- | --- |
| 更换终端、远程连接 | `brew install --cask iterm2`、`brew install --cask termius`；已用堡垒机则照团队规范 |
| 接口调试、数据库 | `brew install --cask apipost`、[Navicat 官方下载](https://www.navicat.com.cn/download/navicat-premium)；公司提供客户端优先 |
| Git、GitHub、终端看差异 | 系统已有 Git 时可跳过。按需 `brew install git gh git-delta lazygit` |
| 搜索与目录 | `brew install fzf tree yazi`，项目目录试 `tree -L 2` |
| 命令行提示与画图 | `brew install starship plantuml`；用 Starship 时在 ~/.zshrc 末尾放 `eval "$(starship init zsh)"` |
| Kubernetes | `brew install kind helm`，检查 `kind version` 和 `helm version`，需要集群时再配置 |
| Python、Go | `brew install uv python@3.11`；`brew install go` 会安装当前版本，旧机 1.23，项目指定版本优先 |

## 7. 验收

- [ ] **右键**：新建 MD → 默认编辑器打开 → 新建 Excel 可保存 → Keka 压缩、解压。
- [ ] **桌面**：三指拖移、四指切桌面、双指右键、点按墙纸不弹开所有窗口，外接鼠标方向正确。
- [ ] **文件**：Snipaste 截图并贴图，Clipy 能找回上一条，⌘⌥T 反复调出文件暂存架并拖出一组文件。
- [ ] **开发**：公司身份拉取仓库，终端和 IDEA 的 JDK 符合项目要求，指定单测都通过，开发环境可访问。只开启本项目需要的服务。
- [ ] **记录**：JDK ______　构建命令 ______　测试类 ______　待开权限 ______　联系人 ______

### 验证范围

公开仓库的 ec29d10 已从 GitHub 匿名克隆并复核，7 组测试通过，Release 构建和本地签名检查通过。测试期间有系统沙盒扩展权限警告，未阻断断言。未在公司机器测试权限、登录项和真实拖放。Homebrew 包名按 [Cask](https://formulae.brew.sh/cask/) 和 [Formula](https://formulae.brew.sh/formula/) 清单核对，安装前可用 `brew info --cask 包名` 或 `brew info 包名` 查当前版本。没有在旧机批量执行安装或启动服务。
