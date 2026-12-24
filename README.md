<div align="center">

<a href="https://github.com/mizunoreisuke/AI-Video-Workflow/releases/tag/v3.4.0"><img src="cinema.jpg" width="100%" alt="AI Video Workflow · 宫门独行 The Palace Gate"></a>

<a href="https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/AI-Video-Creator.zip"><img src="creator.svg?v=34" width="49%" alt="下载通用创作包 · Creator kit"></a> <a href="https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-V09-Reference.zip"><img src="reference.svg?v=34" width="49%" alt="下载案例包 · V09 reference"></a>

[中文](#开始创作)　 ·　 [English](#quick-start)　 ·　 [观看案例 / Preview](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-720p.mp4)　 ·　 [4K60](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-4K60.mp4)

</div>

## 开始创作

下载 **通用创作包**，把 ZIP 上传给支持解压的 AI 助手。复制下面的提示词，换掉括号里的创意即可。无需注册 GitHub。

~~~text
请读取附件中的 START_HERE.md。
我的创意是【填写自己想要的场景，例如：深冬，一个人站在山顶，望着远方战火中的城市】。
先写100–150字场景描述，等我确认后生成一张静帧。
静帧确认后再制作视频。
~~~

<details>
<summary><strong>直接制作 · 跳过两次确认</strong></summary>

~~~text
请读取附件中的 START_HERE.md。
我的创意是【填写自己想要的场景，建议对提示词写出详细的描述】。
跳过两次创意确认，直接制作视频并交付成片与可编辑工程。
~~~

</details>

<details>
<summary><strong>复现《宫门独行》 · 使用案例包</strong></summary>

下载 **案例包**，上传给有 C++ 编译器和 FFmpeg 的云端助手，再发送以下提示词。

~~~text
请读取 START_HERE.md，在云端用 Gate-V09 主版默认参数执行 bash run.sh main，从源码重新渲染。
核对600帧、4K60及声音，与随附原片对比。
请单独交付重渲染结果。
~~~

包内 Original-4K60.mp4 是原片。不同编码环境会影响重渲染结果。

</details>

<details>
<summary><strong>制作规格与工具要求</strong></summary>

默认目标为 10 秒、4K60、固定机位和电影实拍质感。可在创意里指定时长与画幅。通用包提供制作规范与分块坐标，成片依赖助手的云端图像与代码工具。若不支持 ZIP，解压后上传其中的文件。

</details>

<details><summary>高级用法 · 私有仓库中运行 GitHub Actions</summary>

[创建个人副本](https://github.com/mizunoreisuke/AI-Video-Workflow/generate)，选择 **Private**，在副本打开 **Actions → AI Video Package Generator → Run workflow**。输入创意，选择模式并运行，完成后从 **Artifacts** 下载专属任务包。公开仓库跳过打包，勿提交私人创意。副本的协作者可能看到运行信息。

</details>

## Quick start

Download the **Creator kit**, upload the ZIP to a file-capable AI assistant and replace the bracketed idea below. No GitHub account is required.

~~~text
Read START_HERE.md and ENGLISH.md.
My idea is [your idea].
Wait for my approval of the scene description, then show a still.
Wait for approval again before producing the video.
~~~

<details>
<summary><strong>Direct production · Skip creative reviews</strong></summary>

~~~text
Read START_HERE.md and ENGLISH.md.
My idea is [your idea].
Skip both creative reviews and deliver the finished video and editable project.
~~~

</details>

<details>
<summary><strong>Recreate The Palace Gate · V09 reference ZIP</strong></summary>

~~~text
Follow START_HERE.md.
In a fresh Gate-V09 directory, run bash run.sh main in the cloud.
Verify 600 frames at 4K60 with sound, compare against the supplied master and deliver the new render separately.
~~~

The original master is included. Rendering requires g++ and FFmpeg. Different encoders may produce small differences.

</details>

<details>
<summary><strong>Output and requirements</strong></summary>

The creator kit provides instructions and a tile layout. It targets a locked 10-second shot at 4K60. Results depend on available image tools and cloud compute. If ZIP support is unavailable, extract the files before uploading.

</details>

<details><summary>Advanced · Private GitHub Actions</summary>

[Create a private copy](https://github.com/mizunoreisuke/AI-Video-Workflow/generate). Select **Actions → AI Video Package Generator → Run workflow**, enter an idea and choose a mode. Download the completed task from **Artifacts**. Public repositories skip this job. Keep personal prompts out of public runs.

</details>

---

The showcase film and poster are provided for viewing. No additional redistribution rights are granted by this showcase. See the [release notes](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/tag/v3.4.0) for motion credits. Contact the repository owner before reusing material outside its applicable license.
