# dsh-trafficlight

<p align="center">
  <img src="https://raw.githubusercontent.com/2BingLing/dsh-market/master/assets/readme/badge-listed-zh.svg" alt="DSH Market 已收录">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.4.0--fork.8-blue" alt="版本 0.4.0-fork.8">
  <img src="https://img.shields.io/badge/DSH-0.2.2--rc.3-4b6bdb" alt="适用 DSH 0.2.2-rc.3">
  <img src="https://img.shields.io/badge/macOS-13%2B-555555?logo=apple" alt="macOS 13 及以上">
  <img src="https://img.shields.io/badge/arch-arm64-orange" alt="arm64 架构">
  <img src="https://img.shields.io/badge/build-prebuilt-green" alt="已附带构建产物">
  <img src="https://img.shields.io/github/stars/erinwangstudio-art/dsh-trafficlight?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT 许可证">
</p>

<p align="center">
  <img src="./images/readme-hero-v2.svg" width="100%" alt="dsh-trafficlight 功能概览：左侧列出四项核心功能，右侧展示红黄绿任务状态悬浮窗">
</p>

**任务状态灯（dsh-trafficlight）**是 DeepSeek Harness 的会话任务状态监控插件。订阅会话后，可在 macOS 悬浮窗或 DSH 侧栏查看重点项目进度，点击会话即可快速返回对应对话。

## 界面与功能

### 悬浮窗状态卡片

![dsh-trafficlight 悬浮窗，编号对应下方功能说明](./images/overview.png)

1. **拖动柄**：按住拖动窗口，松手后位置会被记住。
2. **订阅摘要**：显示整体状态，以及订阅数、执行中和阻塞数量。
3. **归位**：把面板收进 DSH 侧栏。
4. **折叠**：收成一条标题栏，再点一次展开。
5. **关闭**：取消全部订阅并退出悬浮窗。只想暂时隐藏，可用菜单栏 🚦 里的「隐藏悬浮窗」。
6. **状态灯**：用颜色和文字标出会话状态。
7. **会话标题和状态**：阻塞时显示原因；点击该行可切到 DSH 并打开对应会话。
8. **取消订阅**：只移除当前会话。
9. **缩放边缘**：拖动左右边缘调整宽度；悬停时会高亮并显示 ↔ 提示，宽度会被记住。

菜单栏的 🚦 图标可查看整体状态、显示或隐藏悬浮窗，也可退出红绿灯。

### 状态灯含义

| 指示灯   | 状态      | 什么时候亮              |
| ----- | ------- | ------------------ |
| 🔴 红灯 | 需要处理    | 等待你批准，或插件正在向你提问    |
| 🟡 黄灯 | 执行中     | 当前回合正在运行           |
| 🟢 绿灯 | 已完成     | 当前回合结束             |
| ⚪ 灰灯  | 空闲 / 离线 | 会话尚未开始，或与 DSH 断开连接 |

状态变化时，灯会通过呼吸动效提醒。

### 订阅会话

![dsh-trafficlight 会话顶部的订阅按钮](./images/subscribe-button.png)

打开 DSH 会话，点击顶部的 **「🚦订阅」**。订阅成功后按钮变成 **「已订阅」**；再次点击即可取消订阅。订阅列表会保存在本机，并在 DSH 重启后恢复。

### 折叠悬浮窗

![dsh-trafficlight 折叠后的悬浮窗标题栏](./images/panel-collapsed.png)

点击标题栏的折叠按钮，可将面板收成一条标题栏；再次点击即可展开。折叠状态仍显示订阅摘要和整体状态。

### 固定到 DSH 侧栏

![将 dsh-trafficlight 悬浮窗归位到 DSH 侧栏](./images/dock.png)

把悬浮窗拖到 DSH 侧栏底部的虚线区域，或点击标题栏的归位按钮。侧栏面板中点击会话行可返回对应对话，点击行末按钮可单独取消订阅；点击「悬浮窗」可切回桌面悬浮模式。

### 极简模式与设置

在 DSH 插件设置中的 **「🚦红绿灯悬浮窗」** 可调整透明度、极简模式、状态变化提示、提示音与音量。极简模式只显示拖动柄、关闭按钮和一盏大灯，大灯代表最近一次更新的会话状态。阻塞或完成时可播放系统提示音。

## 安装

在 DSH Desktop 中运行：

```bash
dsh plugin --profile desktop add https://github.com/erinwangstudio-art/dsh-trafficlight.git
```

安装后重启 DSH，打开一个会话并点击顶部的 **「🚦订阅」**。订阅成功后按钮会变成 **「已订阅」**，状态面板会自动出现。

使用命令行 `dsh web` 的用户，请将 `--profile desktop` 换成对应的 profile。

仓库附带已构建的网页代码和 macOS arm64 悬浮窗（macOS 13+），常规安装不需要编译。若当前 DSH 版本不支持 Git 安装，可克隆仓库后按本地路径安装：

```bash
git clone https://github.com/erinwangstudio-art/dsh-trafficlight.git
dsh plugin --profile desktop add ./dsh-trafficlight
```

## 兼容性与限制

- 当前插件版本：**0.4.0-fork.8**
- 适用版本：DSH Desktop `0.2.2-rc.3`、dsh web `0.1.5-rc.1`
- 原生 macOS 悬浮窗目前仅支持 arm64；仓库内版本要求 macOS 13 或更高版本。其他架构需要自行构建。
- macOS 26+ 使用原生 Liquid Glass；较早版本会回退为普通毛玻璃。
- 订阅入口位于会话顶部。DSH 侧栏会话菜单由 DSH 固定，插件无法向其中添加菜单项。

## 隐私与数据

插件通过 DSH 事件获取会话状态。订阅列表与标题保存在本机 `~/.dsh/storages/dsh-trafficlight.json`；悬浮窗与 DSH 页面之间的状态同步仅通过本机服务进行。

 

## 反馈与问题

遇到问题或有改进建议，欢迎在 [GitHub Issues](https://github.com/erinwangstudio-art/dsh-trafficlight/issues) 提交。

为了帮助排查，请附上 DSH 版本、macOS 版本、复现步骤，以及相关截图。悬浮窗显示异常时，也可以说明正在使用悬浮窗、侧栏还是极简模式。

## 反馈与问题

遇到问题或有改进建议，欢迎在 [GitHub Issues](https://github.com/erinwangstudio-art/dsh-trafficlight/issues) 提交。

为了帮助排查，请附上 DSH 版本、macOS 版本、复现步骤，以及相关截图。悬浮窗显示异常时，也可以说明正在使用悬浮窗、侧栏还是极简模式。

## 开发与工作原理

### 工作原理

![dsh-trafficlight 宿主、两个访问入口和两个使用方之间的关系](./images/data-flow.png)

插件在 DSH 宿主里监听 `session/event`，将每个会话归并为四种灯态；订阅列表与标题保存在 `~/.dsh/storages/dsh-trafficlight.json`。同一份状态通过两个入口提供，且仅供本机使用：

| 入口 | 使用方 | 接口 / 更新方式 |
|---|---|---|
| `127.0.0.1:18765`（可用环境变量 `DSH_TL_PORT` 修改） | 悬浮窗（每 0.7 秒轮询 `/state`） | `/state`、`/stream`（SSE）、`/subscriptions`、`/focus`、`/mode`、`/opacity`、`/minimal`、`/breath`、`/sound` |
| DSH 网页服务 `/api/dsh-tl/*` | 订阅按钮每 2 秒同步；侧栏面板每秒刷新并上报心跳 | 同上，另有 `/dockbeat`（侧栏心跳）和 `/events`（SSE） |

端口被占用时，本机桥接服务不会启动，但网页路由仍可用；此时悬浮窗会显示未连接。

### 从源码构建

宿主与网页部分：

```bash
npm install
npm run build
```

上游声明的开发依赖 `@deepseek-ai/dsh-client-runtime@^0.1.5-rc.1` 目前无法从 npm 获取，因此 `npm install` 可能失败。可直接使用仓库内已构建的 `lib/`，或参考 [FORK-NOTES.md](./FORK-NOTES.md) 使用本机 DSH 运行时构建。

macOS 悬浮窗（macOS 13+）：

```bash
bash overlay/build.sh
```

`build.sh` 默认加入 `--disable-sandbox`。若未指定 SDK 且本机安装了 `MacOSX15.4.sdk`，脚本会默认使用它以绕开 SDK 与编译器版本不匹配的问题；也可手动指定：

```bash
DSH_TL_OVERLAY_SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX26.2.sdk bash overlay/build.sh
```

将新编译的悬浮窗替换到已安装插件并重启：

```bash
P="$HOME/.dsh/profiles/desktop/node_modules/@erinwangstudio-art/dsh-trafficlight"
cp overlay/.build/release/TrafficLightOverlay "$P/overlay/.build/release/"
codesign --force --sign - "$P/overlay/.build/release/TrafficLightOverlay"
bash "$P/scripts/trafficlight.sh" --restart
```

### 不启动 DSH 预览悬浮窗

```bash
node mock-bridge.mjs
bash scripts/trafficlight.sh
```

`mock-bridge.mjs` 会模拟几个会话在执行中、阻塞和完成之间切换。`trafficlight.sh` 在 Swift 源码比二进制新时会自动重新编译；日志位于 `~/.dsh/trafficlight-overlay.log`，加 `--restart` 可强制重启。

## 许可证
