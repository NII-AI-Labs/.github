![NII AI Labs · Nothing is impossible. Everything is open.](https://github.com/user-attachments/assets/1216e85a-ea79-40d4-ab22-51650952b652)

<p align="center">
  <strong>让手边的设备，跑起自己的 AI 助理。</strong><br>
  We build AI tools for hardware you already own.
</p>

<p align="center">
  <a href="https://github.com/NII-AI-Labs/personal-agent-live-in-TV">项目主页</a>　·　<a href="https://github.com/NII-AI-Labs/personal-agent-live-in-TV/blob/main/INSTALL.md">安装指南</a>　·　<a href="https://github.com/NII-AI-Labs/personal-agent-live-in-TV/tree/main/sdk">开发者 SDK</a>　·　<a href="https://github.com/NII-AI-Labs/personal-agent-live-in-TV/blob/main/README.en.md">English</a>
</p>

我们是 **NII AI Labs**，一支关注 AI 软件与开源硬件的团队。我们想让更多人能用现成的设备搭建个人助理，也能自己动手给它加上新工具。

## Roomii · 一个住在你家里的 AI。

[![Roomii · Personal Agent](https://raw.githubusercontent.com/NII-AI-Labs/personal-agent-live-in-TV/main/docs/roomii.webp)](https://nii-ai-labs.com/roomii/)

[认识 Roomii](https://nii-ai-labs.com/roomii/) · [开箱使用手册](https://nii-ai-labs.com/roomii/guide/) · [下载安卓 App](https://nii-ai-labs.com/roomii/android/) · [连接我的盒子](https://nii-ai-labs.com/go/)

**一台闲置的电视盒子，能不能当一台常开的 AI 工作站？** 我们在一台 4 GB 内存的 RK3528 盒子上搭起了一个手机和电脑都能访问的工作台。

在手机上告诉**助理**「周末去露营，等大家定好日期，再提醒我买菜」。想直接做一份装备分工表，也可以打开**任务**，点「新任务」。关掉网页，盒子继续工作。回到电脑前，打开同一个任务就能接着改、下载文件。

<a href="https://github.com/NII-AI-Labs/personal-agent-live-in-TV"><img width="100%" alt="Roomii 桌面工作台，骑行任务和可下载的清单" src="https://raw.githubusercontent.com/NII-AI-Labs/personal-agent-live-in-TV/main/docs/assistant.png"></a>

手机工作台有三个入口。**助理**负责对话和跟进，**任务**用来直接开工、查进度和找成果，**工具**集中管理资源、知识库、频道、自动任务和设置。AI 浏览器打开就能操作。

<p align="center">
  <img width="31%" alt="助理" src="https://raw.githubusercontent.com/NII-AI-Labs/personal-agent-live-in-TV/main/docs/followup.png">
  <img width="31%" alt="任务" src="https://raw.githubusercontent.com/NII-AI-Labs/personal-agent-live-in-TV/main/docs/tasks.png">
  <img width="31%" alt="工具" src="https://raw.githubusercontent.com/NII-AI-Labs/personal-agent-live-in-TV/main/docs/tools.png">
</p>

<sub>截图使用演示数据。对话、文件和长期记忆保存在盒子上。推理由你配置的模型服务完成，该服务会收到任务所需的内容。</sub>

## 从哪里开始？

| 手边有什么 | 可以试试 |
| :--- | :--- |
| 一台电视盒子 | [检查设备要求](https://github.com/NII-AI-Labs/personal-agent-live-in-TV/blob/main/INSTALL.md) · 需要兼容的 ARM64 Linux，原厂 Android 无法直接安装。 |
| 一台电脑 | [跑通第一个 MCP 工具](https://github.com/NII-AI-Labs/personal-agent-live-in-TV/tree/main/sdk) · 用 Node.js 22.16+ 验证 25°C → 77°F，无需盒子或模型密钥。 |
| 一块不同的开发板 | [分享适配结果](https://github.com/NII-AI-Labs/personal-agent-live-in-TV/issues) · 欢迎附上板卡型号、系统版本和复现步骤。请隐去密钥、访问码和私人数据。 |

[设备工具](https://github.com/NII-AI-Labs/personal-agent-live-in-TV/tree/main/device/rk3528)、安装脚本和 SDK 采用 [MIT 许可](https://github.com/NII-AI-Labs/personal-agent-live-in-TV/blob/main/LICENSE)。社区版工作台与助理引擎为闭源应用，[个人非商业使用免费](https://github.com/NII-AI-Labs/personal-agent-live-in-TV/blob/main/PERSONAL-LICENSE.txt)。
