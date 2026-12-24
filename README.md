<div align="center">

# AI Video Workflow

**一句话，生成一份视频制作包。**  
Turn a single sentence into a portable video production brief.

[中文使用指南](#中文使用指南)　·　[English guide](#english-guide)　·　[Release v3.4.0](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/tag/v3.4.0)

**[下载参考工程 · Reference ZIP](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-V09-Reference.zip)**　 /　 **[创建个人副本 · Create your copy](https://github.com/mizunoreisuke/AI-Video-Workflow/generate)**

[![宫门独行 · The Palace Gate — a lone figure in crimson approaches through snow](Palace-Gate.jpg)](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-V09-Reference.zip)

**宫门独行　/　THE PALACE GATE**  
V09　 ·　 10 s　 ·　 3840 × 2160　 ·　 60 fps

[下载预览 / Preview MP4 · 1.4 MB](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-720p.mp4)　 ·　 [下载原片 / Original MP4 · 30 MB](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-4K60.mp4)

</div>

---

## 中文使用指南

《宫门独行》是早期 V09 工程的实拍风格参考片。镜头始终停在门外，朱红门扇框住雪中的大殿。看人物走近时披风如何向一侧扬起，脚下的雪如何随落步散开。

### 复现原片

[下载《宫门独行》唯一参考包 · 约 47 MB](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-V09-Reference.zip)。无需填写提示词。解压后先看 START_HERE.md。

- **原样播放**　打开 Original-4K60.mp4。可用 ORIGINAL.sha256 核实与原片完全一致。
- **重新制作**　把完整 ZIP 交给支持解压、C++ 编译和 FFmpeg 的云端助手，发送「请读 START_HERE.md，用主版默认参数从源码重渲染，并与原片对比。」也可进入全新解压的 Gate-V09 运行 `bash run.sh main`，Windows 选 RUN-Windows.cmd 的第 5 项。
- **实测**　600 帧重渲染的平均 SSIM 为 0.999881。工具链不同可能使像素或编码结果略有不同。参考包保留原项目的素材、源码、音轨、动作和署名。

### 创作自己的视频

### 第一次使用

首次使用请[从模板创建副本](https://github.com/mizunoreisuke/AI-Video-Workflow/generate)，填写仓库名，选择 **Private**，点击 **Create repository**。在自己的私有仓库打开 **Actions**，如有提示请启用工作流。以后只需在副本中输入创意。公开仓库跳过打包，请勿在公开仓库提交个人提示词。副本的协作者可能看到运行记录和包内内容。

### 快速开始

1. 打开仓库的 **Actions → AI Video Package Generator → Run workflow**，保留 `main` 分支。
2. 在「一句话创意」输入你的想法。也可以只填「完整场景提示词」。两栏至少填一栏。请勿填写密码或密钥。
3. 选择「制作模式」。首次使用建议选「分步确认」。其余参数可用默认值，目标为 10 秒、4K、16:9、60 fps，人物按提示词判断，声音开启。
4. 点击表单底部的 **Run workflow**。出现绿色对勾后，打开这次运行记录，在 **Artifacts** 下载 `AI-Video-Project-数字-数字.zip`。下载包保留 7 天。
5. 将 ZIP 上传到支持解压的 AI 对话中，并发送下面这句话。

> 请先读 START_HERE.md，按照包内选择的制作模式执行任务。

### 示例 · 宫门独行

> 深冬，大雪纷飞，一位身披暗红色斗篷的皇帝独自从大殿前走向宫门。镜头固定在宫门外，透过敞开的朱红大门望向雪中的宫殿。

需要空镜时，将 **Characters** 设为 **None**。想控制画面细节，可以在「完整场景提示词」补充前中远景、光线与环境动效，在「一句话创意」写人物和动作。

| 制作模式 | 上传 ZIP 后的流程 |
| --- | --- |
| 分步确认 | AI 先写 100–150 字中文场景描述。回复「确认场景」后查看静帧，回复「确认静帧，开始制作」后进入视频制作。每次确认前都可以提出修改。 |
| 直接生成 | AI 跳过两次创意确认，自行检查构图与静帧后继续制作。 |

### 制作范围

GitHub 生成的是任务 ZIP。绿色对勾表示打包成功。包内要求接收任务的 AI 在云端制作 8K 空镜、分层环境动效和可选人物表演，再统一调色与编码。流程禁止使用视频生成模型、AI 补帧和三维建模，无需用户本地安装软件。

实际出图、渲染和交付规格取决于 AI 的图像工具、代码执行环境和算力。若助手无法读取 ZIP，请解压并上传包内文件。重新运行工作流可以生成新的制作包。

## English guide

**The Palace Gate** is a reference film from the earlier V09 project. The camera stays outside the gate as a lone figure approaches. Notice how the cloak catches the wind while the doorway stays perfectly still.

[Download the preview](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-720p.mp4) · [Download the original 4K60 film](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-4K60.mp4)

### Reproduce the film

[Download the complete V09 reference ZIP · about 47 MB](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-V09-Reference.zip). No prompt is required. Read START_HERE.md. The included Original-4K60.mp4 matches the source file exactly. Verify it using ORIGINAL.sha256.

To render from source, upload the ZIP to a cloud assistant with C++ and FFmpeg support and ask it to follow START_HERE.md using the main preset. Alternatively run `bash run.sh main` in a fresh Gate-V09 folder or choose option 5 in RUN-Windows.cmd. The measured mean SSIM across all 600 frames was 0.999881. Different toolchains may change individual pixels or encoded bytes.

### First visit

[Create a copy from this template](https://github.com/mizunoreisuke/AI-Video-Workflow/generate), name it, select **Private** and click **Create repository**. Open **Actions** in your own copy and enable workflows if prompted. Use this private copy for future prompts. Public repositories skip the build. Never submit personal prompts to a public repository. Collaborators with access to your copy may see its runs and files.

### Quick start

1. Open **Actions → AI Video Package Generator → Run workflow**. Keep the `main` branch selected.
2. Enter your idea in the first text field (short prompt), the text field below the mode selector (detailed scene), or both. Leave passwords and API keys out of the form.
3. Choose a production mode from the dropdown below the short prompt. Defaults target 10 seconds, 4K, 16:9 and 60 fps, with automatic character selection and audio enabled.
4. Click **Run workflow** at the bottom of the form. Once the run has a green check, open it and download the ZIP under **Artifacts**. Downloads are retained for 7 days.
5. Upload the ZIP to an AI assistant that can extract archives. Send this message with it.

> Read START_HERE.md first and follow the production mode selected in the package.

### Example · The Palace Gate

> In heavy winter snow, a lone emperor in a dark crimson cloak walks from the palace hall toward the gate. A fixed camera outside the open red gates frames the snow-covered palace beyond him.

For an unoccupied scene, set **Characters** to **None**. When using both prompts, describe composition, lighting and environmental motion in the detailed scene field. Use the short prompt for the story and character actions.

| Mode | What happens after upload |
| --- | --- |
| Step-by-step review (first option) | The assistant drafts a scene description in 100–150 Chinese characters. Reply "Approve scene" to see a still, then "Approve still and produce the video" to proceed. Request changes at either stage. |
| Direct production (second option) | The assistant reviews the scene and still internally and proceeds without waiting for creative approvals. |

### What the package does

A green check confirms that GitHub built the ZIP. The brief asks the receiving assistant to create an 8K clean background, composite separate environmental effects and optional character performances, then grade and encode the video in the cloud. It excludes video generation models, AI frame interpolation and 3D modeling. No local software installation is required.

Actual output depends on the assistant's image tools, code execution environment and computing resources. If it cannot open the ZIP, extract and upload the files individually. Run the workflow again whenever you need a fresh package.

## Credits and usage

The showcase film and poster are provided for viewing. No additional redistribution rights are granted by this showcase. See the [release notes](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/tag/v3.4.0) for motion credits. Contact the repository owner before reusing material outside its applicable license.
