# 千知端侧大模型 🤖

千知大模型中心，在本地、信息安全地运行强大的大语言模型。

这是一款面向端侧大模型聊天与图像生成的开源移动应用，同时支持 Android 和 iOS 平台。它针对移动端场景做了深度优化，支持 CPU/GPU/NPU 全链路硬件加速，并兼容多种主流模型格式，让你可以自由选择适配自己设备的模型运行。

---

🚀 核心功能

🛠️ AI 工具套件

| 工具 | 说明 |
| --- | --- |
| 💬 智能对话 | 支持多轮对话，内置 RAG 全局记忆、联网搜索、TTS 自动朗读与多模态输入 |
| 🤖 自定义人设生成器 creAItor | [新增功能] 几秒钟内即可通过专属系统提示词（PCTF）设计自定义 AI 角色 |
| 💻 Vibe 代码助手 | [新增功能] 描述你的应用创意，即可实时生成代码并提供 HTML/JS 在线预览效果 |
| ✍️ 写作辅助 | 完成内容总结、扩写、改写、语法优化，也可通过自然语言描述直接生成代码 |
| 🎨 图像生成器 | 基于 Stable Diffusion 1.5 从文本生成图像，支持左右滑动浏览生成的图片画廊 |
| 🌍 离线翻译器 | 支持 50 种以上语言的文本、图片（OCR）与音频翻译，全程离线可用 |
| 🎙️ 语音转写 | 完全在端侧完成处理，将语音实时转换为文字 |
| 🛡️ 诈骗检测 | 自动分析消息和图片内容，识别钓鱼信息并给出风险评估结果 |
| 🗣️ VibeVoice 语音对话 | [新增功能] 完全免手持的 AI 语音交互体验 |

🔐 隐私优先设计

- 100% 端侧运行：推理全程无需联网
- 零数据收集：所有对话内容永远不会离开你的设备
- 无账号、无追踪：完全匿名，全程保护隐私
- 完全开源：所有代码透明可审计

⚡ 进阶能力

- GPU/NPU 硬件加速，实现移动端高速推理
- 内置文本转语音，支持对话内容自动朗读
- 搭载带全局记忆能力的 RAG 系统，大幅提升回答质量
- 支持导入自定义模型，兼容 .task、.litertlm、qnn、.mnn、.gguf 等主流格式
- 支持直接从 HuggingFace 下载模型
- 提供 16 种语言的界面显示

---

快速上手

1. 从 Google Play 或 App Store 下载安装，也可直接通过源码自行编译构建
2. 打开应用设置 → 进入模型下载页面 → 下载或导入你需要的模型
3. 选中模型即可开始对话或生成图像

---

技术架构

- Android 端：基于 Kotlin + Jetpack Compose（Material 3）开发，集成 Nexa SDK
- iOS 端：基于 Swift + SwiftUI 开发，接入 Run Anywhere SDK 与苹果基础模型框架
- 大语言模型运行时：MediaPipe、LiteRT、基于 Run Anywhere SDK 封装的 Llama.cpp
- 图像生成模块：基于高通 QNN 框架实现加速

---

致谢

- Nexa SDK — 提供 GGUF 模型推理能力支持，相关说明已在应用内“关于”页面标注 ⚡
- Run Anywhere SDK — 提供 iOS 端模型运行时与大模型执行框架支持 🚀
- Google、OpenAI、Meta、Microsoft、IBM、LiquidAI、Mistral、Primsm ML、HuggingFace — 提供模型资源与开发工具支持

---

开发环境配置

Android 本地开发（Android Studio + Gradle）

```bash
git clone https://github.com/yuanzhongqiao/qianzhi.git  ---  //   https://github.com/open-embodied/llmstor
cd qianzhi/android
./gradlew assembleDebug
./gradlew installDebug
```

Android 专属本地配置

配置开发用 Hugging Face 令牌

如需使用私有或 gated 访问的模型，请将你的 HuggingFace 令牌添加到 `android/local.properties` 文件中（请勿将此文件提交到版本库）：

```properties
HF_TOKEN=hf_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

保存后在 Android Studio 中同步 Gradle，应用将在构建时自动读取 `BuildConfig.HF_TOKEN` 配置项。

开发版高级功能标识

如需在本地跳过广告、解锁所有高级功能，无需真实应用内购买，请在 `android/local.properties` 中添加以下配置：

```properties
DEBUG_PREMIUM=true
```

在构建正式发布包前，请务必将该值改回 `false`。

模型许可协议确认

HuggingFace 上的部分模型（尤其是来自 Google 和 Meta 的模型）在下载前需要你手动确认许可协议。在本地构建应用时：

1. 确保你已在 `local.properties` 中配置有效的 HuggingFace 读取令牌
2. 针对每一个你需要下载的模型：
   - 访问该模型的 HuggingFace 主页，例如 `https://huggingface.co/google/gemma-3n-E2B-it-litert-lm`
   - 点击“访问仓库”或许可协议确认按钮
   - 同意该模型对应的许可条款
3. 返回应用内重新尝试下载模型即可

注意：该操作仅对本地开发构建版本生效。Google Play 分发版本使用了不同的鉴权机制，无需手动逐个确认模型许可。

---

iOS 本地开发（macOS + Xcode）

前置依赖

- 安装了 Xcode 的 macOS 设备，Xcode 版本需要与你的 iOS 设备系统版本匹配
- 在 Xcode 中登录 Apple ID，免费的个人开发者账号即可完成真机测试
- 如果你在实体设备上运行应用，请提前在 iPhone 中开启开发者模式

在 iPhone 上构建并运行

克隆仓库并打开 iOS 项目：

```bash
git clone https://github.com/yuanzhongqiao/qianzhi.git
cd qianzhi
open ios/LLMHub/LLMHub.xcodeproj
```

在 Xcode 中选择 `LLMHub` 目标，进入「签名与能力」页面：
- 选择你的开发团队
- 设置一个唯一的 Bundle Identifier，例如 `com.yourname.llmhub`
- 保持「自动管理签名」选项开启

选择你的 iPhone 作为运行目标，点击运行按钮即可。

Xcode Beta 版本适配

如果你的手机升级到了较新的 iOS 测试版，需要使用 Xcode Beta 提供支持，可以切换命令行工具路径：

```bash
sudo xcode-select -s /Applications/Xcode-beta.app/Contents/Developer
xcodebuild -version
```

iOS 开发常见问题排查

- 如果签名失败，请重新检查目标设置中的开发团队与 Bundle Identifier 配置
- 如果构建缓存异常，可以清理 DerivedData 目录：
  ```bash
  rm -rf ~/Library/Developer/Xcode/DerivedData/qianzhi-*
  ```
- 查看构建日志：使用快捷键 Cmd+9 打开报告导航器
- 查看运行时日志：使用快捷键 Cmd+Shift+Y 打开调试控制台

---

贡献指南

项目贡献流程为：Fork 仓库 → 创建功能分支 → 提交 Pull Request。详细规则请参考 `CONTRIBUTING.md` 文件，如有不确定的地方可以直接提交 Issue 或开启讨论。

---

开源许可

本项目源代码采用 PolyForm 非商业许可 1.0.0 协议发布。
你可以自由地使用、学习、基于本项目进行二次开发，但仅限非商业用途。
未经作者书面许可，禁止将本项目用于任何商业场景，包括但不限于重新分发应用、付费售卖、通过广告或应用内购买进行变现。
商业授权相关咨询请联系：kaifa@gitcc.com

---

支持渠道

- 联系邮箱：kaifa@gitcc.com
- 问题反馈与社区讨论：GitHub Issues & Discussions

---

说明

本 README 刻意保持了简洁风格，所有精确的模型变体、大小与格式细节请查阅项目中的 `ModelData.kt` 文件。



---
需要我把这份译文整理成可直接下载使用的 .md 文件，并帮你补充中文 README 适配的项目简介段落吗？<br><br>百度AI生成，内容仅供参考
