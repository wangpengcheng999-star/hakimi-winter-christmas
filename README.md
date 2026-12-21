# Hakimi Winter Christmas

**v5.0.2** · [Antigravity App v2.42.0+](https://antigravity.google/docs/themes/) · `/theme` · [MIT](LICENSE) · Paul

雪落在松枝上，哈基米和戴着圣诞帽的小星星沿着输入框散步。抬头看看，也许能遇见圣诞老人的驯鹿雪橇。

Snow settles on the pines as Hakimi and a little star in a Santa hat stroll across your chat box. Look up now and then to catch Santa’s sleigh.

| 浅色 · Light | 深色 · Dark |
| :---: | :---: |
| [![浅色主题，粉彩松枝与初雪 · Pastel pines and fresh snow](docs/preview-light.png)](docs/preview-light.png) | [![深色主题，靛蓝夜空与极光 · Indigo sky and northern lights](docs/preview-dark.png)](docs/preview-dark.png) |

点击图片查看大图。预览图使用随附的主题素材在模拟对话界面中渲染，实际取景随窗口大小而变化。

Click either preview to enlarge it. Both use the bundled artwork in a sample chat layout. Framing varies with window size.

## 冬日细节 · Winter details

| 中文 | English |
| --- | --- |
| 白天是暖白与莓红，夜晚换成靛蓝与青紫极光。两种模式均提供首页壁纸、对话背景和代码高亮配色。 | Warm ivory and berry red give way to indigo and a teal aurora. Both presets include Home and chat wallpapers with matching syntax colors. |
| 哈基米会敲键盘、挥舞荧光棒、扑向弹起的毛球，玩累了就在圣诞树旁枕着星星打盹。树上有 29 颗闪烁的彩灯。 | Hakimi types, dances with glow sticks and pounces on a bouncing ball of yarn. When she tires, she naps on a star pillow beside 29 twinkling tree lights. |
| 动画由 SVG 内的 CSS 驱动。每个 SVG 均不超过 512 KiB，插画随文件内嵌，无需外部脚本。开启系统的“减少动态效果”即可暂停动画。 | Each SVG is at most 512 KiB and contains its own artwork and CSS. No external scripts are needed. Turn on reduced motion in your system settings to pause the animations. |

## 安装 · Install

本主题适用于 Antigravity 桌面应用。以下两种方式任选其一。

Use either method below to install the theme for the Antigravity desktop app.

**本地安装 · Local folder**

解压 `hakimi-winter-christmas-v5.0.2.zip`，将整个 `hakimi-winter-christmas` 文件夹复制到 `~/.gemini/config/plugins/`。请确认清单文件的路径如下，避免多套一层同名目录。

Unzip `hakimi-winter-christmas-v5.0.2.zip` and copy the entire `hakimi-winter-christmas` folder into `~/.gemini/config/plugins/`. Check that the manifest sits directly inside the plugin folder.

```text
~/.gemini/config/plugins/hakimi-winter-christmas/plugin.json
```

**从 GitHub 安装 · Install from GitHub**

也可以使用 Antigravity CLI。请将 `<your-username>` 替换为发布此插件的 GitHub 用户名或组织名。

Alternatively, use the Antigravity CLI. Replace `<your-username>` with the GitHub user or organization hosting the plugin repository.

```sh
agy plugin install https://github.com/<your-username>/hakimi-winter-christmas
```

## 应用主题 · Apply the theme

**中文**

1. 在 Antigravity 的 **Plugins → Installed** 中启用 [Hakimi Winter Christmas](customization://hakimi-winter-christmas)，在 **Themes** 下找到当前模式的主题卡片，点击 **Apply**。
2. 打开 **New chat** 查看首页壁纸，再进入对话，看看输入框上方的哈基米。
3. 在 **Settings → Appearance → Preset** 中可切换主题或恢复 **Default**。浅色和深色预设使用相同的名称。

**English**

1. In **Plugins → Installed**, enable [Hakimi Winter Christmas](customization://hakimi-winter-christmas). Under **Themes**, choose the card for your current mode and click **Apply**.
2. Open **New chat** to see the Home wallpaper, then enter a conversation to meet Hakimi above the composer.
3. Use **Settings → Appearance → Preset** to switch themes or return to **Default**. The light and dark presets share the same name.

## 提交到 Marketplace · Marketplace submission

发布者请将 `plugin.json` 置于公开仓库根目录，在该目录运行以下命令。解决所有错误和警告，并在本地试用这两个预设后，按 [Google 发布指南](https://antigravity.google/docs/build-plugins.md)填写 [Marketplace 合作伙伴申请表](https://forms.gle/2EX5RFYPoJe1UgxR9)。

For publishers, place `plugin.json` at the root of the public repository and run the check below from that directory. Resolve any errors or warnings and test both presets locally. Then follow [Google’s publishing guide](https://antigravity.google/docs/build-plugins.md) and complete the [Marketplace partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9).

```sh
agy plugin validate --strict .
```
