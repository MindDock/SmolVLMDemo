# SmolVLM 实时视觉演示 🔮

<div align="center">

**一个基于浏览器的实时视觉语言模型演示项目**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![llama.cpp](https://img.shields.io/badge/powered%20by-llama.cpp-green.svg)](https://github.com/ggml-org/llama.cpp)
[![SmolVLM](https://img.shields.io/badge/model-SmolVLM-purple.svg)](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct)

</div>

---

## 📖 项目简介

这是一个开箱即用的实时视觉分析演示，通过摄像头实时捕获画面并使用 **SmolVLM** 或 **SmolVLM2** 视觉语言模型进行智能分析。项目采用纯前端实现，配合 llama.cpp 后端，无需复杂的深度学习框架配置。

### ✨ 核心特性

- 🎥 **实时视觉分析** - 通过摄像头实时捕获并分析画面内容
- 🤖 **多模型支持** - 支持 SmolVLM 和 SmolVLM2 两代模型
- 🎨 **炫酷 UI** - 赛博朋克风格的交互界面，带扫描线动画
- 🔍 **AR 叠加层** - 可选的实时目标检测（基于 TensorFlow.js Coco-SSD）
- ⚡ **可调参数** - 灵活配置刷新频率、系统指令等参数
- 📝 **历史记录** - 实时显示分析历史，方便回溯
- 🚀 **零依赖部署** - 纯 HTML + JavaScript，直接在浏览器中运行

---

## 🚀 快速开始

### 前置要求

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - 推理后端
- 现代浏览器（Chrome/Firefox/Safari/Edge）
- 摄像头设备

### 安装步骤

#### 1️⃣ 安装 llama.cpp

```bash
# 克隆仓库
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp

# 编译（根据你的平台选择）
make

# 或使用 CMake
cmake -B build
cmake --build build --config Release
```

#### 2️⃣ 启动模型服务器

**选择方式 A：SmolVLM（第一代）**
```bash
llama-server -hf ggml-org/SmolVLM-500M-Instruct-GGUF -ngl 99
```

**选择方式 B：SmolVLM2（第二代，推荐）**
```bash
llama-server -hf ggml-org/SmolVLM2-500M-Instruct-GGUF -ngl 99
```

> 💡 **参数说明：**
> - `-hf` - 从 Hugging Face 自动下载模型
> - `-ngl 99` - 启用 GPU 加速（适用于 NVIDIA/AMD/Intel GPU）
> - 首次运行会自动下载模型文件（约 500MB）

#### 3️⃣ 运行演示

```bash
# 克隆本项目
git clone https://github.com/quyangminddock/SmolVLMDemo.git
cd SmolVLMDemo

# 在浏览器中打开 index.html
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

#### 4️⃣ 开始使用

1. 允许浏览器访问摄像头
2. 点击右上角 ⚙ 图标打开配置面板
3. 确认 API 地址为 `http://localhost:8080`（默认）
4. 点击 **"初始化系统"** 按钮
5. 享受实时视觉分析！

---

## 🎮 使用指南

### 界面说明

- **主画面区** - 显示摄像头实时画面和 AR 检测框
- **左侧历史面板** - 显示最近 10 条分析记录
- **底部终端** - 显示当前分析结果和系统状态
- **右上角配置** - 调整 API 地址、系统指令、刷新频率等

### 高级配置

#### 自定义系统指令

在配置面板中修改"系统指令"可以改变模型的输出格式：

```
示例 1（默认）：Describe what you see briefly.
示例 2（中文）：用中文简短描述你看到的内容
示例 3（JSON）：Describe the scene in JSON format with keys: objects, actions, colors
示例 4（计数）：Count how many people and objects you see
```

#### 调整刷新频率

- **极速 (100ms)** - 最流畅，GPU 要求高
- **标准 (500ms)** - 推荐，平衡性能和体验
- **节能 (1s)** - 降低资源占用
- **缓慢 (3s)** - 最低负载

#### AR 目标检测

开启 AR 模式后，界面会叠加 TensorFlow.js Coco-SSD 的实时目标检测结果，在画面中用高光边框标注识别到的物体。

---

## 🛠️ 技术栈

- **后端推理**: [llama.cpp](https://github.com/ggml-org/llama.cpp) - 高性能 C++ 推理引擎
- **视觉模型**: [SmolVLM](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) / [SmolVLM2](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Instruct) - 轻量级视觉语言模型
- **前端框架**: 原生 HTML/CSS/JavaScript
- **目标检测**: [TensorFlow.js](https://www.tensorflow.org/js) + [Coco-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd)
- **字体**: Google Fonts (Orbitron, Rajdhani)

---

## 📚 模型信息

### SmolVLM-500M-Instruct
- **参数量**: 500M
- **上下文**: 支持图像 + 文本输入
- **优势**: 轻量级，推理速度快
- **适用场景**: 实时场景理解、物体识别、简单视觉问答

### SmolVLM2-500M-Instruct
- **参数量**: 500M（优化架构）
- **改进**: 更好的理解能力和响应质量
- **推荐**: 作为首选模型

> 📖 更多关于 SmolVLM 的信息，请访问 [Hugging Face Model Card](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct)

---

## 🔧 常见问题

<details>
<summary><b>Q: 摄像头无法访问？</b></summary>

确保：
1. 浏览器已授予摄像头权限
2. 其他应用没有占用摄像头
3. 使用 HTTPS 或 localhost（部分浏览器要求）
</details>

<details>
<summary><b>Q: 连接 API 失败？</b></summary>

检查：
1. llama-server 是否正常运行（默认端口 8080）
2. API 地址配置是否正确
3. 浏览器控制台是否有 CORS 错误
4. 尝试运行 `curl http://localhost:8080/health` 测试服务
</details>

<details>
<summary><b>Q: 推理速度很慢？</b></summary>

优化建议：
1. 确保启用了 GPU（`-ngl 99` 参数）
2. 降低刷新频率到 1s 或 3s
3. 关闭 AR 目标检测
4. 使用性能更好的硬件
</details>

<details>
<summary><b>Q: 想使用其他模型？</b></summary>

llama.cpp 支持多种多模态模型：
- LLaVA 系列
- BakLLaVA
- Obsidian
- MobileVLM

查看完整列表：[llama.cpp multimodal docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md)

修改启动命令中的模型名称即可。
</details>

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

如果这个项目对你有帮助，请考虑给个 ⭐ Star！

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - 强大的推理后端
- [SmolVLM](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) - 优秀的视觉语言模型
- [TensorFlow.js](https://www.tensorflow.org/js) - 浏览器端机器学习

---

<div align="center">

**Made with ❤️ for the Open Source Community**

[报告问题](https://github.com/quyangminddock/SmolVLMDemo/issues) · [请求功能](https://github.com/quyangminddock/SmolVLMDemo/issues) · [讨论交流](https://github.com/quyangminddock/SmolVLMDemo/discussions)

</div>
