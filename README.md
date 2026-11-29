# 南京 AI 画布 · 官方发布与自动更新通道 (`nanjing-ai-canvas-releases`)

本仓库仅存放 **南京 AI 画布** 的正式安装程序、绿色免安装压缩包、独立引擎轻量编排补丁与自动更新清单（`update-manifest.json`），不含源码。

## 最新版本：`v0.2.1`（`20261129-v021-release-1`）

前往 [Releases 页面下载 v0.2.1](https://github.com/NanJing-Z/nanjing-ai-canvas-releases/releases/tag/v0.2.1)：

| 发布资产 | 用途 | 大小 | SHA-256 |
| :--- | :--- | ---: | :--- |
| `NanjingAICanvas-0.2.1-x64-setup.exe` | **推荐** · Windows x64 用户态安装器（含离线 WebView2 按需安装、防强杀保护与非破坏卸载） | `454.20 MB` | `f76cebc3947a291727944cf6b5eac6f3a73432feaaddd8333d008bb4d128cd24` |
| `NanjingAICanvas-0.2.1-x64-portable.zip` | Windows x64 绿色免安装压缩包（解压即用，含离线 WebView2 与 GPL/AGPL 对应源码包） | `458.10 MB` | `a36d79720152cef6bcb7ba804136a7f5add43dbfd9fbbf71c6b09400f2afe38c` |
| `NanjingAICanvas-Engine-L2-Patch-v0.1.1-wf-20261129.zip` | 独立本地引擎 L2 轻量编排补丁（165 个纯文本工作流/适配器/绑定/四档/执行器，0 模型权重） | `793.46 KB` | `dc83371126187fb4eac0c8a8baaa6eda8ef7d7cc50a33714a5e37ea011f05d66` |

## 架构说明

- **独立主程序**：零捆绑 ComfyUI 运行时与大模型权重，安装后直接支持在线 API 渠道、CPU 本地工具链与悬浮节点交互。
- **三层独立本地引擎**：详见 [ENGINE-SPLIT-GUIDE.md](./ENGINE-SPLIT-GUIDE.md)（L1 基础运行时 / L2 轻量编排补丁 / L3 按需模型模块）。
- **自动更新清单**：客户端通过 [`update-manifest.json`](./update-manifest.json) 分别检测主程序与本地引擎版本更新。
