<div align="center">

<img src="./assets/logo.png" alt="南京 AI 画布 Logo" width="96" height="96" />

# 南京 AI 画布 · Nanjing AI Canvas

**面向多模态内容创作者的本地优先 AI 工作流画布**

在线 API 零门槛直连 × 可选独立本地引擎 · 一张画布打通「文 / 图 / 视 / 音 / 3D / 工具链」

<p>
  <a href="https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/tag/v0.3.18">
    <img src="https://img.shields.io/badge/最新版本-v0.3.18-10b981?style=flat-square" alt="最新版本 v0.3.18" />
  </a>
  <img src="https://img.shields.io/badge/平台-Windows%20x64-2563eb?style=flat-square" alt="Windows x64" />
  <img src="https://img.shields.io/badge/技术栈-Rust%20%2B%20Tauri%202%20%2B%20React-475569?style=flat-square" alt="Rust + Tauri 2 + React" />
  <img src="https://img.shields.io/badge/原生协议-Built--in%20MCP%20(stdio)-7c3aed?style=flat-square" alt="Built-in MCP" />
  <img src="https://img.shields.io/badge/开源协议-AGPL--3.0-f59e0b?style=flat-square" alt="AGPL-3.0" />
</p>

<p>
  <a href="#positioning">软件定位</a> ·
  <a href="#showcase">界面实景</a> ·
  <a href="#features">核心功能</a> ·
  <a href="#architecture">解耦架构</a> ·
  <a href="#download">立即下载</a> ·
  <a href="#quickstart">快速上手</a> ·
  <a href="#mcp">MCP 接入</a>
</p>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark-obsidian.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light-porcelain.png" />
  <img src="./assets/hero-dark-obsidian.png" alt="南京 AI 画布界面全景" width="100%" />
</picture>

<sub><i>界面随系统明暗模式自适应预览：深色为「玄瓷墨韵」护眼夜行版，浅色为「瓷与墨」日间工作台。</i></sub>

</div>

---

> [!NOTE]
> **仓库说明**：本仓库为 **南京 AI 画布** 的官方公开发布与自动更新通道，提供正式安装程序、绿色免安装版、引擎轻量编排补丁与 [`update-manifest.json`](./update-manifest.json) 自动更新清单（不含应用源码，随包内附符合开源协议要求的对应源码压缩包）。

---

<a id="positioning"></a>

## 🎯 软件定位

**南京 AI 画布** 不是又一个聊天对话框，也不是必须折腾几十 GB 环境才能启动的复杂底层界面。它是一款以 **「无限节点画布 + 可控 AI 助手 + 在线/本地双轨自由切换」** 为核心的 Windows 桌面创作工作台，专为影视分镜、视觉设计、电商出图、短视频制作与 AI 自动化创作者打造：

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔗 告别碎片化网页切换</h4>
      把脚本撰写、提示词反推、文生图、图生视频、配音配乐、抠图超分、画面对比与 3D 预览放进同一张可连线的可视化画布，上下文自动流转、历史产物永久回溯。
    </td>
    <td width="50%" valign="top">
      <h4>⚡ 轻装开箱，算力随需扩展</h4>
      <b>独立主程序零捆绑大模型权重</b>，下载即可直连在线 API 与内置 CPU 工具；需要本地隐私推理或批处理时，再按需挂载「独立本地大引擎包」，互不绑架。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🤖 真能操作画布的透明 AI 助手</h4>
      助手可读取当前画布节点、素材库与工作流，支持 <code>@</code> 引用素材与 <code>/</code> 调用 Skill，展示每步规划与工具执行进度，并在<b>产生任何扣费前强制确认</b>。
    </td>
    <td width="50%" valign="top">
      <h4>🔐 本地优先、成本透明、隐私留机</h4>
      项目文件与素材库全部保存在你指定的本地目录；API 密钥仅写入 Windows 凭据管理器，绝不写入项目文件；公开价格参考、本地预算与服务商实时回执清晰分离。
    </td>
  </tr>
</table>

---

<a id="showcase"></a>

## 🎨 界面实景

### 双主题光学美学：玄瓷墨韵（深色） × 瓷与墨（浅色）

专为长时间高强度视觉创作调校的 5 阶深浅明度体系，按媒体品类（蓝=文本 / 绿=图片 / 珊瑚橙=视频 / 紫=音频 / 青=工具）统一节点身份色，一眼看清复杂工作流的数据脉络：

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./assets/hero-dark-obsidian.png" alt="玄瓷墨韵深色模式" width="100%" />
      <br />
      <b>玄瓷墨韵 · 深色护眼模式</b>
      <br />
      <sub>温润青墨底色 + 5 阶层级景深 + 去眩光色彩校准，夜间长时间修图与排分镜不刺眼</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./assets/hero-light-porcelain.png" alt="瓷与墨浅色模式" width="100%" />
      <br />
      <b>瓷与墨 · 浅色日间模式</b>
      <br />
      <sub>通透点阵画布 + 悬浮节点参数浮窗（Composer）+ 多模态连线一眼直达</sub>
    </td>
  </tr>
</table>

### 核心交互场景一览

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/feature-agent-dark.png" />
        <source media="(prefers-color-scheme: light)" srcset="./assets/feature-agent-light.png" />
        <img src="./assets/feature-agent-dark.png" alt="AI 画布助手思考规划与扣费前确认" width="100%" />
      </picture>
      <br />
      <b>AI 画布助手 · 透明规划 + 扣费前确认</b>
      <br />
      <sub>逐步展示思考、节点操作进度与预估积分消耗，未经确认绝不静默扣费</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./assets/feature-workflows.png" alt="创作工作流模板与 Skill" width="100%" />
      <br />
      <b>创作工作流模板 & 按任务 Skill</b>
      <br />
      <sub>导演分镜闭环、文生图、图生视频一键搭好结构并保留人工核对节点，一步可撤销</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/feature-command-dark.png" />
        <source media="(prefers-color-scheme: light)" srcset="./assets/feature-command-light.png" />
        <img src="./assets/feature-command-dark.png" alt="全局快捷命令面板 Ctrl+K" width="100%" />
      </picture>
      <br />
      <b>全局快捷命令面板（<code>Ctrl + K</code>）</b>
      <br />
      <sub>键盘瞬间定位画布节点、新建多模态节点、切换明暗主题或呼出助手</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./assets/feature-local-engine.png" alt="独立本地引擎自由挂载" width="100%" />
      <br />
      <b>独立本地引擎 · 自由挂载管理</b>
      <br />
      <sub>在设置页指定本机引擎目录即可即插即用；未挂载时在线能力与基础工具照常运行</sub>
    </td>
  </tr>
</table>

---

<a id="features"></a>

## 🧩 核心功能全景

| 能力板块 | 核心亮点 | 是否需要本地引擎 |
| :--- | :--- | :---: |
| **🎨 多模态节点画布** | 文本 / 图片 / 视频 / 音频 / 3D / 分镜脚本全节点自由拖拽连线；连线流光动画、小地图导航、项目自动保存与版本回溯 | 无需 |
| **☁️ 多服务商在线 API** | 默认推荐 **Astra 星流**，同时支持自定义 OpenAI / Gemini 兼容服务商；按账户保存密钥（Windows 凭据库）与模型显示偏好，支持实时积分账单与预算拦截 | 无需 |
| **🔎 图片 / 视频智能反推** | 统一图片与视频反推工作台，支持指定视频时间区间分段分析与音轨副本提取，结果自动落入独立文本节点并保留原任务续跑能力 | 无需（在线模型） |
| **✂️ 内置轻量媒体工具** | 软件内置 FFmpeg / gifski / Potrace 工具链：图片裁剪与调色、视频抽帧/拆音轨/导出 GIF、双图滑块对比、音频波形编辑与格式转换、图片转 SVG | 无需（开箱内置） |
| **🛠️ 工具引擎子包能力** | 挂载「独立工具引擎子包」后解锁本地 GPU 批量处理：一键主体抠图、图层拆分转 PSD、图片超分、视频超分补帧、去字幕/水印、图片与视频深度图、参考调色、人声/伴奏分离、中文语义素材检索 | 挂载工具引擎子包 |
| **⚡ 生成引擎子包能力** | 挂载「本地生成引擎子包」后支持托管式 ComfyUI 工作流（本地文生图、图生图、图生视频、声音克隆等），支持 16GB 显存配方与参数快照冻结 | 挂载生成引擎子包 |
| **🤖 可控 AI 创作助手** | 支持 `@` 引用画布节点 / 素材库 / 工作流、`/` 装载 Skill；原生支持多步骤建节点与连线、结果核验防丢失、扣费前确认卡片 | 无需（在线对话模型） |
| **🔌 原生 MCP 协作接口** | 内置标准 `stdio` 协议（`南京AI画布.exe --mcp`），外部 AI 客户端（如 Claude / Codex / Antigravity）可直接读画布、查参数、换模型与提交创作任务 | 无需 |

---

<a id="architecture"></a>

## 🏗️ 解耦架构

**南京 AI 画布** 采用 **「独立主程序 + 统一本地大引擎包（双子包解耦）」** 架构，彻底告别动辄数十 GB 的臃肿捆绑与重复环境安装：

```mermaid
flowchart LR
    App["南京 AI 画布 · 独立主程序 (~454 MB)<br/>Rust / Tauri 2 + React + 内置 CPU 工具链 + MCP"]

    App -->|"即装即用"| Online["在线 API 渠道<br/>Astra 星流 / 自定义 OpenAI · Gemini 兼容接口"]
    App -->|"即装即用"| Builtin["内置轻量媒体工具<br/>FFmpeg · gifski · Potrace · 对比 · 音频编辑"]
    App -.->|"按需挂载（可选）"| Engine["统一本地大引擎包（共享 1 份 CUDA/ComfyUI Core）"]

    Engine --> ToolsSub["工具引擎子包（档位 A · 独立版本）<br/>抠图 · 转PSD · 图片/视频超分补帧 · 去字幕 · 深度 · 调色 · 人声分离 · 语义检索"]
    Engine --> GenSub["生成引擎子包（按需扩展 · 独立版本）<br/>托管式 ComfyUI 文生图 / 图生视频 / 声音克隆 + L2 轻量工作流热补丁"]
```

- **主程序与引擎互不干扰**：升级主程序（如 `v0.2.1 → v0.2.2`）仅需覆盖约 `454 MB` 的主程序包，无需重下或重装任何本地引擎与模型权重。
- **双通道自动更新**：软件内置 SemVer 2.0.0 自动更新检测，读取本仓库 [`update-manifest.json`](./update-manifest.json) 分别提示主程序与引擎工作流补丁更新。
- 更多分层维护细节详见 [ENGINE-SPLIT-GUIDE.md](./ENGINE-SPLIT-GUIDE.md)。

---

<a id="download"></a>

## 📥 立即下载 `v0.3.18`

[查看 v0.3.18 更新说明](https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/tag/v0.3.18) · 构建号 `20261219-v0318-1`

| 下载文件 | 适用场景 | 大小 | 下载地址 |
| --- | --- | ---: | --- |
| **Windows 安装包**<br/>`NanjingAICanvas-0.3.18-x64-setup.exe` | 首次安装或 `<= v0.3.17` 升级（含离线 WebView2，无需先卸载） | 455.05 MiB | [官方下载](https://astraxingliu.com/downloads/nanjing-canvas/app/v0.3.18/NanjingAICanvas-0.3.18-x64-setup.exe) / [GitHub](https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/download/v0.3.18/NanjingAICanvas-0.3.18-x64-setup.exe) |
| **Windows 便携包**<br/>`NanjingAICanvas-0.3.18-x64-portable.zip` | 完整解压至可写目录，运行 南京AI画布.exe | 255.99 MiB | [官方下载](https://astraxingliu.com/downloads/nanjing-canvas/app/v0.3.18/NanjingAICanvas-0.3.18-x64-portable.zip) / [GitHub](https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/download/v0.3.18/NanjingAICanvas-0.3.18-x64-portable.zip) |
| **应用增量补丁**<br/>`NanjingAICanvas-0.3.18-app-patch.7z` | 供 `>= v0.3.18` 应用内自动更新（Ed25519 签名 + 自动回滚） | 9.66 MiB | [官方下载](https://astraxingliu.com/downloads/nanjing-canvas/app/v0.3.18/NanjingAICanvas-0.3.18-app-patch.7z) / [GitHub](https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/download/v0.3.18/NanjingAICanvas-0.3.18-app-patch.7z) |
| **应用源码**<br/>`NanjingAICanvas-0.3.18-application-source.zip` | 查看或构建此版画布应用（AGPL-3.0） | 8.75 MiB | [官方下载](https://astraxingliu.com/downloads/nanjing-canvas/app/v0.3.18/NanjingAICanvas-0.3.18-application-source.zip) / [GitHub](https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/download/v0.3.18/NanjingAICanvas-0.3.18-application-source.zip) |

<details>
<summary><b>查看 SHA-256 校验值与 v0.3.18 更新要点</b></summary>

- **内置免重装增量补丁更新器**：后续常规更新仅下载约 `9.7 MiB` 的 `.7z` 增量补丁（比全量包小 **`97.9%`**），经 Ed25519 数字签名、SHA-256 与基础组件指纹三重校验后原子替换并重启；若新版启动失败则自动回滚旧版。
- **自动回退与 AGPL 合规**：基础工具链变更、目录只读或组件缺失时自动回退完整安装包；更新弹窗与清单保留同版本 `application-source.zip` 直链。
- **迁移说明**：`<= v0.3.17` 用户本次覆盖升级**最后一次**（保留全部项目、引擎与密钥），后续即享受应用内增量更新。沿用工具子包 `v0.3.5`，44 卷本机引擎包未改动。

#### [SHA-256 校验表](./SHA256SUMS.txt)
```
b8885c17088f23b14c6929187571dc32d747a77b817b65ad6c3e2678768422f3  NanjingAICanvas-0.3.18-x64-setup.exe
88142af5b1580f53c8d0deaf1c126e09352f49aa804c9e3effcff9a621077bc3  NanjingAICanvas-0.3.18-x64-portable.zip
6d80bb1d4af3a77a927d1a5d4527ddccf8f41e693a2e8b3f9b0230375fbed1a6  NanjingAICanvas-0.3.18-application-source.zip
cee0ebc4e1ca3b010c02195e00e47a19cedb462faedcebe12fbc0eb464291060  NanjingAICanvas-0.3.18-app-patch.7z
```

用 PowerShell 核对安装包的 SHA-256 值。
```powershell
Get-FileHash -Algorithm SHA256 .\NanjingAICanvas-0.3.18-x64-setup.exe
```

</details>

---

<a id="quickstart"></a>

## 🚀 快速上手

1. **安装并启动**：运行 `NanjingAICanvas-0.3.18-x64-setup.exe`（或解压绿色版后双击 `南京AI画布.exe`）。若系统缺少 WebView2，安装器会提示并可离线安装随包附带的微软官方组件。
2. **设定本地目录**：首次启动按引导选择下载、缓存、项目与公共素材四个本地目录，你的全部作品均保存在自己掌控的硬盘位置。
3. **配置在线 API（即可开用）**：打开「API 设置」，填入服务商 Key（默认推荐 **Astra 星流**，也支持自定义 OpenAI / Gemini 兼容服务商），即可立即体验文/图/视/音生成、智能反推与 AI 画布助手。
4. **按需获取或挂载本地工具引擎（可选）**：打开 **「设置 → 本机引擎」** 可按需勾选安装单个工具模块或「一键全装」（官方直连支持断点续传），也可挂载已有本地引擎目录，画布将自动识别热插拔模块并解锁本地 GPU 节点。

---

<a id="mcp"></a>

## 🤖 原生 MCP 接入

画布自带标准 MCP `stdio` 服务端，无需额外配置端口或 Node 环境，即可让外部 AI Agent 直接操控当前打开的画布项目：

```json
{
  "mcpServers": {
    "nanjing-canvas": {
      "type": "stdio",
      "command": "C:/你的安装目录/南京AI画布.exe",
      "args": ["--mcp"]
    }
  }
}
```

> 画布内支持随时一键「停止自动化控制」中止外部调用；所有在线生成均沿用画布中你已配置的账户与费用边界。

---

<div align="center">

<sub><b>南京 AI 画布 · Nanjing AI Canvas</b> — 本地优先，双轨自由，让每一次多模态创作清晰可控</sub>

</div>
