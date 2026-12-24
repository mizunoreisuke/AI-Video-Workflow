<div align="center">

# AI Video Workflow

<a href="https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-V09-Reference.zip"><img src="reference.svg" width="310" alt="下载案例包 · Download V09 reference ZIP"></a> <a href="https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/AI-Video-Creator.zip"><img src="creator.svg" width="310" alt="下载通用创作包 · Download universal creator ZIP"></a>

**案例包** · 复现《宫门独行》约 47 MB　 /　 **通用创作包** · 自由创作约 6 KB

[中文使用指南](#中文使用指南) · [English guide](#english-guide) · [Release](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/tag/v3.4.0)

</div>

## 中文使用指南

**下载一个 ZIP → 上传给支持解压的 AI → 复制下方提示词。** 无需创建仓库或运行 Actions。代码框右上角可复制。

### 通用创作包 · 换成你的创意

把方括号里的文字换成你想拍的画面。默认目标为固定机位、真人电影质感、10 秒、4K60。需要其他时长或画幅时直接写进创意里。

**分步确认**

~~~text
请读取附件中的 START_HERE.md。我的创意是【深冬，一个人站在山顶，望着远方战火中的城市】。先写100–150字场景描述，等我确认后生成一张静帧。静帧确认后再制作视频。
~~~

**直接制作**

~~~text
请读取附件中的 START_HERE.md。我的创意是【填写一句话】。跳过两次创意确认，直接制作视频并交付成片与可编辑工程。
~~~

### 案例包 · 复现《宫门独行》

~~~text
请读取 START_HERE.md，在云端用 Gate-V09 主版默认参数执行 bash run.sh main，从源码重新渲染。核对600帧、4K60及声音，与随附原片对比。请单独交付重渲染结果。
~~~

[![宫门独行 · The Palace Gate](Palace-Gate.jpg)](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/tag/v3.4.0)

[720p 预览 · 1.35 MB](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-720p.mp4) · [4K60 原片 · 29.4 MB](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-4K60.mp4)

只想看完全相同的文件，可直接打开案例包内的 Original-4K60.mp4。此前从源码渲染的 600 帧平均 SSIM 为 0.999881，工具链差异可能影响像素与编码结果。

通用包包含制作规范与分块坐标，不含视频模型或渲染引擎。实际出图和视频制作取决于助手的云端图像工具、代码执行能力及算力。案例重渲染需要 g++ 和 FFmpeg。若 AI 不支持 ZIP，请解压后上传其中的文件。

<details><summary>高级用法 · 私有仓库中运行 GitHub Actions</summary>

[创建个人副本](https://github.com/mizunoreisuke/AI-Video-Workflow/generate)，选择 **Private**，在副本打开 **Actions → AI Video Package Generator → Run workflow**。输入创意，选择模式并运行，完成后从 **Artifacts** 下载专属任务包。公开仓库跳过打包，勿提交私人创意。副本的协作者可能看到运行信息。

</details>

## English guide

Choose the [reference ZIP](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-V09-Reference.zip) to reproduce the film or the [creator ZIP](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/AI-Video-Creator.zip) to make your own. Upload one ZIP to a file-capable AI assistant, then copy a prompt below. No repository setup is required.

**Creator kit · review first**

~~~text
Read START_HERE.md and ENGLISH.md. My idea is [your idea]. Wait for my approval of the scene description, then show a still. Wait for approval again before producing the video.
~~~

**Creator kit · direct production**

~~~text
Read START_HERE.md and ENGLISH.md. My idea is [your idea]. Skip both creative reviews and deliver the finished video and editable project.
~~~

**Reference kit · The Palace Gate**

~~~text
Follow START_HERE.md. In a fresh Gate-V09 directory, run bash run.sh main in the cloud. Verify 600 frames at 4K60 with sound, compare against the supplied master and deliver the new render separately.
~~~

[Preview](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-720p.mp4) · [Original 4K60 film](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/download/v3.4.0/Palace-Gate-4K60.mp4)

The reference ZIP includes a byte-exact master. Rebuilding requires g++ and FFmpeg. Toolchains may produce small differences. The creator kit contains instructions and a tile layout. Output depends on the assistant’s image tools, execution environment and compute. If ZIP support is unavailable, extract the files before uploading.

<details><summary>Advanced · Private GitHub Actions</summary>

[Create a private copy](https://github.com/mizunoreisuke/AI-Video-Workflow/generate). Select **Actions → AI Video Package Generator → Run workflow**, enter an idea and choose a mode. Download the completed task from **Artifacts**. Public repositories skip this job. Keep personal prompts out of public runs.

</details>

## Credits and usage

The showcase film and poster are provided for viewing. No additional redistribution rights are granted by this showcase. See the [release notes](https://github.com/mizunoreisuke/AI-Video-Workflow/releases/tag/v3.4.0) for motion credits. Contact the repository owner before reusing material outside its applicable license.
