<div align="center">

<img src="screenshots/app-icon.png" width="112" height="112" alt="Beat Drum App Icon" />

# Beat Drum

**专为吉他初学者打造的轻量级 macOS 节拍器、鼓机与脚踏板节奏训练工具**  
**A lightweight macOS Metronome, Drum Machine & Foot-Pedal Timing Trainer built for guitar beginners**

<p>
  <a href="https://github.com/JohnTitorSama/BeatDrum/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.0.1%20DMG-FF7838?style=for-the-badge&logo=apple&logoColor=white" alt="Download v1.0.1 DMG" />
  </a>
  <a href="https://ko-fi.com/johntitoor">
    <img src="https://img.shields.io/badge/Support%20on-Ko--fi-29ABE0?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Platform-macOS%2012.0%2B%20(Apple%20Silicon)-1C1E26?style=flat-square" alt="macOS 12.0+ Apple Silicon" />
  <img src="https://img.shields.io/badge/Language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%20%7C%20English-2B90D9?style=flat-square" alt="Bilingual Chinese & English" />
  <img src="https://img.shields.io/badge/Version-v1.0.1-38D996?style=flat-square" alt="Version v1.0.1" />
</p>

**[🇨🇳 中文说明](#-中文说明)** &nbsp;·&nbsp; **[🇬🇧 English](#-english)** &nbsp;·&nbsp; **[📦 前往 Releases 下载](https://github.com/JohnTitorSama/BeatDrum/releases)** &nbsp;·&nbsp; **[☕ Ko-fi 赞助支持](https://ko-fi.com/johntitoor)**

</div>

---

## 🇨🇳 中文说明

### 💡 软件背景与初衷

我在练习吉他的时候，一直想找一款顺手的鼓机与节拍器软件：

- **App Store 里的免费工具**大多过于简陋，只能机械地“滴答”响，既没有律动感，也很难满足日常练琴和编排鼓点的需求；
- **Logic Pro 等专业 DAW** 又过于庞大复杂，打开一次就要等半天，各种轨道与插件对吉他新手非常不友好。

于是我开发了 **Beat Drum**——一款专为吉他初学者打造的轻量、易用、开箱即用的桌面悬浮节拍器与鼓机软件。

希望它能陪大家更轻松地**日常练琴、疯狂给老师交作业**；如果你接上一个便宜的 **USB 单键脚踏板**，就能**一边弹吉他、一边用脚踩拍子**，屏幕上会实时画出你的踩踏波形与毫秒级偏差，录屏交作业时能极其直观地向老师展示自己的脚拍子打得对不对！

---

### ✨ 核心功能亮点

- 🥁 **自由增删自定义 Slot & 本地 WAV 采样库**
  - 最多支持 **16 个自定义鼓组 Slot**，可自由新增、删除、重命名、调色、单独调节音量增益，并配置 GM MIDI 音符映射。
  - 内置侧边栏 **本地 WAV 采样浏览器**，一键将自己收藏的鼓组 `.wav` 采样绑定到任意 Slot；未绑定时自动无缝回退到内置合成音色。
- 🎛️ **按风格分组的自动加花池与步进编辑器**
  - 独立的 **加花池与步进编辑器**，内置 `Rock / Funk / Jazz / Metal` 等风格分组（支持自由新建风格目录）。
  - 支持 **1 拍 / 2 拍 / 1 小节** 加花长度、**16 / 32 步进网格** 编辑，以及直接**拖拽 `.mid` 文件导入**（自动按各 Slot 的 `midi_note` 映射鼓点）。
  - 支持 **权重随机（防连续重复）/ 循环轮播 / 固定单个** 三种加花策略，配合 **前奏 Intro / 加花 Fill / 段落切换 Transition / 尾奏 Outro** 演奏流程控制，一个人练琴也能弹出乐队感。
- 🦶 **外接 USB 脚踏板 & MIDI 控制器 + 实时节奏示波器**
  - 支持 **USB 脚踏板 / 键盘踏板一键按键学习**（默认 `U` 键），全局只监听、不拦截，不影响正常打字。
  - 实时计算踩踏与目标拍点/底鼓的**毫秒级误差**（支持踩下 `0→1` 与抬脚 `1→0` 双沿对比），配合 **实时 OLED 风格波形示波器**、**连击烈焰舞台（Combo Stage）** 与 **小节拍点追踪器**，脚拍子偏快偏慢一目了然。
  - 内置独立 **MIDI 控制设置窗**，支持外接 MIDI 踏板/控制器一键 MIDI Learn 绑定，并可保存多套映射方案。
- ⏱️ **专业节拍器 & 练琴数据统计**
  - 支持 `1/1 ~ 16/8` 自定义拍号、**9 种录音室音色**（原木、传统、脉冲、滴声、电子、数码、响棒、牛铃、木鱼）、全套切分/附点/三连音/摇摆细分，以及逐拍重音独立调节。
  - 自动统计 **今日 / 本周 / 累计练琴时长与踩拍次数**，打开练琴历史即可查看每日明细与周趋势图表。
- 🌐 **中英双语 & 轻量暗色悬浮窗**
  - 原生 macOS SwiftUI 暗色毛玻璃悬浮窗，支持精简/完整视图切换与自由缩放，悬停在曲谱或教学视频旁边完全不遮挡。
  - 完整支持 **简体中文 / English** 一键实时切换。

---

### 📸 功能截图展示

#### 1. 步进鼓机、自定义 Slot 与本地 WAV 采样库
> 支持自由增删自定义 Slot、侧边栏一键绑定本地 WAV 采样、多轨步进编辑与底部实时鼓点示波器。

![Beat Drum 鼓机主界面](screenshots/01-drum-machine.png)

#### 2. 节拍器 + USB 脚踏板实时踩拍与连击舞台
> 边弹吉他边踩脚踏板，实时显示连击反馈与毫秒级偏差波形，录屏交作业直观展示脚拍子准确度。

![Beat Drum 节拍器与脚踏板实时反馈](screenshots/02-metronome-pedal.png)

#### 3. 按风格分组的自动加花池与步进编辑器
> 按音乐风格管理加花池，支持 16/32 步进编辑、权重随机/循环播放，以及拖拽 `.mid` 自动映射鼓点。

![Beat Drum 加花池与步进编辑器](screenshots/03-fill-pool-editor.png)

#### 4. 外接 USB 脚踏板 & MIDI 控制器设置
> 支持单键学习、全局非拦截监听，以及外接 MIDI 踏板/控制器的完整 MIDI Learn 映射管理。

![Beat Drum 脚踏板与 MIDI 设置](screenshots/04-pedal-midi-control.png)

#### 5. 中英双语切换 & 小节拍点追踪视图
> 一键切换全英文界面，并可在「连击舞台」与「小节拍点追踪器」两种视觉模式间自由切换。

![Beat Drum 英文界面与小节拍点模式](screenshots/05-english-ui.png)

---

### ⬇️ 下载与安装

- 👉 **立即下载最新安装包**：前往 **[Releases 页面](https://github.com/JohnTitorSama/BeatDrum/releases)** 下载 **`BeatDrum-v1.0.1-macOS-arm64.dmg`**
- **系统要求**：macOS 12.0 及以上（Apple Silicon / M 系列芯片）
- **安装步骤**：
  1. 双击打开 `.dmg` 镜像，将 **`BeatDrum.app`** 拖入 **`Applications`（应用程序）** 文件夹。
  2. 首次启动时，若 macOS 提示“无法验证开发者”，请在访达中 **右键点击 `BeatDrum.app` → 打开**，或在 **系统设置 → 隐私与安全性** 中点击 **仍要打开**。
  3. 如需在后台使用 USB 脚踏板全局踩拍，请根据应用内引导在 **系统设置 → 隐私与安全性 → 辅助功能** 中勾选授权 `Beat Drum`（仅只读监听踏板按键，不拦截输入）。

> **说明**：本仓库仅用于 **Beat Drum** 软件展示、版本更新说明与安装包分发，不包含源代码。

---

### ❤️ 作者与赞助支持

- **作者**：**John-Titoor**（GitHub: [@JohnTitorSama](https://github.com/JohnTitorSama)）
- **赞助请我喝杯咖啡**：[![Ko-fi](https://img.shields.io/badge/Ko--fi-johntitoor-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/johntitoor) → **[https://ko-fi.com/johntitoor](https://ko-fi.com/johntitoor)**

> **「希望大家能坚持下去，坚持才会有改变。」**

如果 Beat Drum 陪你度过了愉快的练琴时光、帮你顺利交出了满意的吉他作业，欢迎点击右上角 **Star ⭐️** 支持，也可以通过 [Ko-fi](https://ko-fi.com/johntitoor) 请我喝一杯咖啡！

---

## 🇬🇧 English

### 💡 Background & Motivation

When I started practicing guitar, I wanted a reliable drum machine and metronome to practice along with:

- Most **App Store tools** were far too bare-bones — just a plain click with no musical groove or customization.
- Full-blown DAWs like **Logic Pro** were way too heavy and complex for guitar beginners who just want to pick up their instrument and play.

So I built **Beat Drum** — a lightweight, beginner-friendly macOS metronome and drum machine made for daily guitar practice and recording homework for your teacher. Pair it with an affordable **USB foot pedal**, and you can **play guitar while stomping the beat**: Beat Drum plots your foot-tap timing and millisecond accuracy live on screen, making it effortless for your teacher to see whether your foot timing is right on the groove!

---

### ✨ Key Features

- 🥁 **Dynamic Custom Drum Slots & Local WAV Sample Library**
  - Add, remove, rename, color-code, and level-balance up to **16 custom drum Slots**, each with configurable GM MIDI note mapping.
  - Built-in **local WAV browser sidebar** to bind your own `.wav` drum samples in one click, with seamless fallback to synthesized drum voices.
- 🎛️ **Genre-Grouped Auto-Fill Pool & Step Editor**
  - Dedicated **Fill Pool & Step Editor** organized by musical style (`Rock / Funk / Jazz / Metal`, plus your own custom styles).
  - Supports **1 Beat / 2 Beats / 1 Bar** fill lengths, **16 / 32-step grids**, and **drag-and-drop `.mid` import** (automatically mapped to Slots via `midi_note`).
  - Playback strategies include **Weighted Random (anti-repeat) / Round-Robin Cycle / Single Pinned**, alongside live performance flow controls (**Intro / Fill / Transition / Outro**).
- 🦶 **External USB Foot Pedal & MIDI Control + Live Timing Oscilloscope**
  - One-click **USB / Keyboard Pedal Key Learn** (defaults to `U`), using listen-only global capture so normal typing is never blocked.
  - Real-time **millisecond timing comparison** for both pedal press (`0→1`) and optional release (`1→0`), visualized with an **OLED-style live oscilloscope**, **Combo Flame Stage**, and **Bar Beat Tracker**.
  - Dedicated **MIDI Control** panel with one-click MIDI Learn and saveable controller profiles.
- ⏱️ **Studio Metronome & Practice History**
  - Custom time signatures (`1/1` to `16/8`), **9 studio timbres** (Wood, Tradition, Pulse, Blip, Electro, Digital, Claves, Cowbell, Woodblock), full subdivisions/syncopation/swing, and per-beat accent gains.
  - Tracks **today / weekly / all-time practice duration and foot-stomp counts** with visual charts.
- 🌐 **Bilingual UI (中文 / English) & Floating Studio Panel**
  - Native macOS SwiftUI dark floating window with Compact/Full layouts that stay neatly beside your tabs or lesson videos.
  - Instant one-click switching between **Simplified Chinese** and **English**.

---

### ⬇️ Download & Installation

- 👉 **Download the latest release**: Visit the **[Releases page](https://github.com/JohnTitorSama/BeatDrum/releases)** and grab **`BeatDrum-v1.0.1-macOS-arm64.dmg`**.
- **System Requirements**: macOS 12.0+ (Apple Silicon / M-series Mac).
- **How to Install**:
  1. Open the `.dmg` file and drag **`BeatDrum.app`** into your **`Applications`** folder.
  2. On first launch, if macOS displays an unverified developer prompt, **Right-click `BeatDrum.app` → Open** (or allow it in **System Settings → Privacy & Security → Open Anyway**).
  3. To enable global USB foot-pedal listening while practicing in other windows, grant **Accessibility** permission to `Beat Drum` in **System Settings → Privacy & Security → Accessibility** (read-only monitoring; never intercepts typing).

> **Note**: This repository is dedicated exclusively to showcasing **Beat Drum** and distributing compiled releases. Source code is not hosted here.

---

### ❤️ Author & Sponsor

- **Author**: **John-Titoor** (GitHub: [@JohnTitorSama](https://github.com/JohnTitorSama))
- **Buy me a coffee on Ko-fi**: **[https://ko-fi.com/johntitoor](https://ko-fi.com/johntitoor)**

> **"Keep going — persistence is what brings change."**  
> *「希望大家能坚持下去，坚持才会有改变。」*

If Beat Drum helps you stay consistent with your guitar practice, feel free to leave a **Star ⭐️** or support the project on [Ko-fi](https://ko-fi.com/johntitoor)!
