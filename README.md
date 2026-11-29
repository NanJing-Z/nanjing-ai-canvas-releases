# 南京 AI 画布 · 官方发布与自动更新通道 (`nanjing-ai-canvas-releases`)

本仓库仅存放 **南京 AI 画布** 的正式安装程序、绿色免安装压缩包、独立引擎轻量编排补丁与自动更新清单（`update-manifest.json`），不含源码。

## 最新版本：`v0.2.2`（`20261130-v022-hotfix-1`）

前往 [Releases 页面下载 v0.2.2](https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/tag/v0.2.2)：

| 发布资产 | 用途 | 大小 | SHA-256 |
| :--- | :--- | ---: | :--- |
| `NanjingAICanvas-0.2.2-x64-setup.exe` | **推荐** · Windows x64 用户态安装器（含离线 WebView2 按需安装、防强杀保护与非破坏卸载） | `454.20 MB` | `3a821bd1783067fbf6ccab406dcb126d2d9b9e6b5dc6c204a179b0a705612b11` |
| `NanjingAICanvas-0.2.2-x64-portable.zip` | Windows x64 绿色免安装压缩包（解压即用，含离线 WebView2 与 GPL/AGPL 对应源码包） | `456.80 MB` | `e3aea77ce20e4707ab1627b12d16326e8bdffeac99cf2b4d6c94ef1b7aaae580` |
| `NanjingAICanvas-Engine-L2-Patch-v0.1.1-wf-20261129.zip` | 独立本地引擎 L2 轻量编排补丁（165 个纯文本工作流/适配器/绑定/四档/执行器，0 模型权重） | `793.46 KB` | `dc83371126187fb4eac0c8a8baaa6eda8ef7d7cc50a33714a5e37ea011f05d66` |

## 架构说明

- **独立主程序**：零捆绑 ComfyUI 运行时与大模型权重，零残留本机项目数据与 API 密钥，安装后直接支持在线 API 渠道、CPU 本地工具链与悬浮节点交互。
- **本地大引擎包（双子包解耦）**：工具引擎子包（档位 A，20 卷分卷包）与生成引擎子包共享 Core 运行时、独立版本维护，详见 [ENGINE-SPLIT-GUIDE.md](./ENGINE-SPLIT-GUIDE.md)。
- **自动更新清单**：客户端通过 [`update-manifest.json`](./update-manifest.json) 分别检测主程序与本地引擎版本更新。
