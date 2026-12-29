# Cat Cursor：更圆润、更跟手的小猫鼠标

[English](README.md) · **简体中文**

把鼠标指针换成一只追着鼠标跑的小猫。这里是 [brocketdesign/cat-cursor](https://github.com/brocketdesign/cat-cursor) 的 fork：小猫换了新的身形和动作，点击时反应也更快。

![走、跑、伸懒腰、摔倒、醒来、打呼噜，改动前后对比](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-5-moves.gif)

本页所有图片里，Before 是原项目，After 是这个 fork。

> [!NOTE]
> 新版在 [`livelier`](https://github.com/XSGZLS711/cat-cursor/tree/livelier) 分支。`main` 里是原项目的代码，只有这份说明不一样。

## 有什么不同

- **身形：** 头更圆，耳朵边缘平滑，腿和身体连成一体，尾巴更细。
- **动作：** 睡觉会蜷起来，伸懒腰会压得很低，摔倒后仰面躺下，打滚时缩成一个球。
- **跟随：** 指针小幅移动时，小猫只稍微转一点；头会看向指针要去的地方。
- **点击：** 小猫朝着哪边就在哪边抬爪、用力拍下，不用先转身。Mac 上也能立刻听到点击；在 macOS 27 上，原项目最多要晚半秒才发现你点了。

| 在 M4 MacBook Air 上 | 原项目 | 这个 fork |
|---|---|---|
| 从发现点击到爪子落在指针上 | 117 毫秒 | 83 毫秒 |
| 发现点击晚多久（macOS 27） | 最多 500 毫秒，一般约 190 毫秒 | 约 2 毫秒 |
| 显卡，每帧 | 1.7 到 2.5 毫秒 | 0.7 到 1.1 毫秒 |
| 处理器，每帧 | 0.2 毫秒 | 0.8 到 1.5 毫秒 |

处理器用时变多，是因为小猫身上的细线由它来算。

所有角色都换上了新身形，颜色、花纹和服装不变：

![17 个角色，改动前后对比](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-4-characters.png)

<details>
<summary>更多图片：八个朝向、八个动作、打滚、点击</summary>

![小猫的八个朝向，改动前后对比](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-1-angles.png)

![八个动作，改动前后对比](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-2-moves.png)

![打滚的八个瞬间，改动前后对比](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-3-roll.png)

![点击后的画面，改动前后对比](https://raw.githubusercontent.com/XSGZLS711/cat-cursor/pr-images/look-6-tap.png)

</details>

## 试用

这个 fork 没有单独发布安装包。[原项目页面](https://github.com/brocketdesign/cat-cursor#readme)上的安装包也能用，但不含上面这些改动。

### Mac

需要 macOS 14 或更新的系统，以及 Xcode 命令行工具。

```sh
git clone -b livelier https://github.com/XSGZLS711/cat-cursor.git
cd cat-cursor
./build.sh
```

编译完会把 **Cat Cursor** 装进 `~/Applications`，并替换那里已有的版本。只想要安装包就用 `./build.sh --no-install`，文件在 `build/Cat-Cursor.zip`。

用 Swift 6.4.2 编译会停在 `Sources/Studio.swift` 第 140 行，因为编译器处理这一行太久。原项目也有这个问题。

### Windows

需要 Windows 10 或 11，以及 .NET SDK。

```sh
git clone -b livelier https://github.com/XSGZLS711/cat-cursor.git
cd cat-cursor
dotnet build windows
```

也可以登录 GitHub，在[这次测试](https://github.com/XSGZLS711/cat-cursor/actions/runs/52452136014)页面底部下载名为 windows 的文件，里面有编译好的 `Cat Cursor.exe`。GitHub 会保留到 2027 年 3 月 29 日。

## 怎么用

- **打开或关闭小猫：** Mac 按 Control-Option-Command-C，Windows 按 Control-Alt-Shift-C，也可以点菜单栏或时钟旁边的图标。退出应用后，普通箭头会恢复。
- **选角色：** 自带 12 个角色，Mac 上另有 6 个超级英雄。
- **自己做一个：** 可以改颜色、花纹、眼睛、耳朵、尾巴和配饰，也可以用表情符号或自己的图片。
- **玩具：** 几秒不动鼠标，小猫就会自己玩起来。
- **声音：** 在图标菜单里开关，在「光标」标签页里调音量。
- **语言：** English、简体中文、Français、日本語、Español，也可以[添加你的语言](Languages/README.md)。

应用不需要任何权限，也从不联网。这些功能的图片见[原项目页面](https://github.com/brocketdesign/cat-cursor#readme)。

## 分支

| 分支 | 内容 | 提给原项目的 PR |
|---|---|---|
| [`main`](https://github.com/XSGZLS711/cat-cursor/tree/main) | 原项目的代码和这份说明 | |
| [`quicker`](https://github.com/XSGZLS711/cat-cursor/tree/quicker) | 点击后爪子不抬起、50 毫秒落地，显卡更省，样子不变 | [#81](https://github.com/brocketdesign/cat-cursor/pull/81) |
| [`livelier`](https://github.com/XSGZLS711/cat-cursor/tree/livelier) | 在 `quicker` 的基础上加了新身形、新动作和新的拍爪，点击立刻听到 | [#87](https://github.com/brocketdesign/cat-cursor/pull/87) |
| [`windows`](https://github.com/XSGZLS711/cat-cursor/tree/windows) | 用来触发 Windows 测试的副本 | |
| [`pr-images`](https://github.com/XSGZLS711/cat-cursor/tree/pr-images) | 本页和 PR 里用到的图片 | |

## 代码在哪里

Mac 版在 `Sources/`（Swift），Windows 版在 `windows/`（C#），大多数文件两边同名。`livelier` 里主要的文件：

| 文件 | 内容 |
|---|---|
| `Moves` | 动作，写成姿势表 |
| `Pose` | 关节，以及动作之间怎么衔接 |
| `Rig` | 骨骼和细线 |
| `Renderer` | GPU 绘制 |
| `Follower` | 小猫怎么跟随鼠标 |
| `Style` | 自带的角色 |
| `Toys` | 玩具 |
| `SelfTest` | 自检 |

在 Mac 上跑自检，不会动你的指针：

```sh
CATCURSOR_DIR=$(mktemp -d) "build/Cat Cursor.app/Contents/MacOS/CatCursor" --logictest
```

`livelier` 的自检在 M4 MacBook Air 上（210 项）和 GitHub 的 Windows 机器上（228 项）全部通过。目前还没有在真正的 Windows 电脑、Intel Mac、带独立显卡的 Mac 和 120 Hz 屏幕上试过。

## 致谢

- 应用由 [brocketdesign](https://github.com/brocketdesign/cat-cursor) 和那里的贡献者制作。
- 创意来自 [bitan paul (@bitan_builds)](https://x.com/bitan_builds/status/2136065279038029899) 的 “Cat cursor” 概念。这个 fork 的新身形和新动作，是在它的公开试玩页上逐帧量出形状、姿势和时长后做的，没有使用它的代码和美术素材。原作者没有同意过这个 fork，也没有参与。
