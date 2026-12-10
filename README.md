<div align="center">
  <img src="assets/logo.png" alt="Lushu TTS Studio Logo" width="110" />
  <h1>Lushu TTS Studio · 鹿蜀幻音离线语音工作站</h1>
  <p><strong>六大主流开源语音大模型 · Windows 绿色便携整合包与全流程演播工作台</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%2064--bit-0078D6?style=flat-square" alt="Windows" />
    <img src="https://img.shields.io/badge/Deploy-100%25%20Offline%20%E7%BB%BF%E8%89%B2%E5%85%8D%E5%AE%89%E8%A3%85-10B981?style=flat-square" alt="Offline" />
    <img src="https://img.shields.io/badge/Studio-%E5%A4%9A%E8%A7%92%E8%89%B2%E6%BC%94%E6%92%AD%E5%AE%A4%20%2B%20SRT%E5%AD%97%E5%B9%95-6366F1?style=flat-square" alt="Studio" />
    <img src="https://img.shields.io/badge/Audio%20Tools-13%E6%AC%BE%E5%90%8E%E5%A4%84%E7%90%86%E5%B7%A5%E5%85%B7-F59E0B?style=flat-square" alt="Audio Tools" />
  </p>
</div>

---

## 📖 项目简介

**Lushu TTS Studio（鹿蜀幻音）** 是针对当前热门开源 TTS（语音合成 / 声音克隆）项目深度定制的 **Windows 绿色便携桌面工作站系列**。

针对原版开源项目常见的“Python 环境配置报错、原生测试页功能分散、长篇文本容易爆显存、缺少音频后期处理”等痛点，本系列将 **Python 运行环境、推理引擎、FFmpeg、桌面端工作台、长篇演播室与音频工具箱** 完整封装（单包体积最大仅约 1GB 左右），**解压双击即可运行，并在软件内一键下载所需模型到本地**。

### ✨ 全系列通用核心特性

- **轻量开箱即用**：免安装 Python / Conda / CUDA 工具链，单包体积仅约 1GB 左右；解压至非中文路径后双击即可启动，支持软件内一键下载模型权重至本地离线运行。
- **重绘桌面工作台**：直观的浅色现代化界面，支持即时合成、波形试听、语速/音量调节与历史记录回溯。
- **长篇多角色演播室**：导入整篇小说、课件或剧本，支持自动智能分句、多角色分别绑定音色、后台按段排队推理防爆显存，**一键导出整轨音频与精准对齐的 SRT 字幕**。
- **内置录音棚参考干声**：预置多套高保真男女声参考音频及对应文本，免去用户自行搜集干声素材的麻烦。
- **13 款音频后处理工具箱**：内置 EBU R128 响度标准化、空间卷积混响、静音切除、人声伴奏混音、格式转换、音频裁剪与拼接等实用工具。

---

## 💡 版本说明与核心价值

市面上常见的整合包大多只是“把开源项目的原始网页打包进压缩包”，本质上仍停留在**开发者测试 Demo** 的体验。**Lushu TTS Studio 的核心价值，在于基于热门开源基座，对前端界面与创作工作流进行了全面 UI 重构：**

| 维度 | 原版开源项目（Demo 页） | Lushu TTS Studio（本地私人工作台） |
| :--- | :--- | :--- |
| **底层基座** | 单个热门开源推理代码 | 精选 6 大热门开源底座（累计超 130k+ ⭐），统一封装标准 |
| **界面体验** | 简陋的 Gradio 演示页，功能分散、无历史管理 | **全面 UI 重构**，现代化浅色桌面工作台，支持历史回溯与波形试听 |
| **创作能力** | 仅支持单句测试，长文本易爆显存或中断 | **多角色长篇演播室**：自动分句、角色绑音、后台排队防爆显存、直出 **SRT 字幕** |
| **音频后期** | 需自行另找 Audition / PR 处理响度与混响 | 内置 **13 款音频后处理工具箱**（响度标准化、混响、去静音、混音等） |
| **部署成本** | Python / Conda / CUDA 依赖地狱，报错难排查 | 单包约 **1GB**，绿色免安装，软件内一键下载模型到本地，**100% 离线隐私运行** |

**当前版本说明**：全系列 6 款工作站均已完成工作台 UI 重构与工具链对齐，让原本偏实验性质的开源 Demo 真正蜕变为开箱即用、高频可靠的**本地化私人语音工作台**。

---

## 🧭 六大分包选型对比

> 以下参数均按各分包实际集成能力与实测硬件门槛整理，请根据您的电脑配置与创作场景按需选择：

| 分包名称 | 开源底座（GitHub Star） | 内置系统音色 | 支持语种 | 合成方式 | 最低配置要求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Qwen3-TTS](#-1-qwen3-tts全能多语种旗舰包)** | [QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (`14.8k ⭐`) | 9款官方音色 + 4套参考干声 + 4款设计模板 | 中文、英文、日、韩、德、法、俄、葡、西、意等 **10 国语言** | 预置合成 / 声音克隆 / 音色设计（3种） | 轻量版 **2GB** 显存 / 旗舰版 **6GB** 显存，**8GB** 内存 |
| **[Kokoro-82M](#-2-kokoro-82m纯-cpu-轻薄本英文包)** | [hexgrad/kokoro](https://github.com/hexgrad/kokoro) (`10.5k ⭐`) | 7款官方经典声线 | 地道美音、英音及中文等多语种 | 轻量纯 CPU 预置语音合成（1种） | **无需独立显卡**（核显即可），**4GB** 内存 |
| **[CosyVoice-300M](#-3-cosyvoice-300m多方言与长篇有声书包)** | [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice) (`24.6k ⭐`) | 7款官方声线 + 4套参考干声（共11款） | 中、英、日、韩及 **粤语 / 川渝 / 河南等方言** | 预置合成 / 零样本声音克隆（2种） | **2GB** 显存，**8GB** 内存 |
| **[Index-TTS 2.5](#-4-index-tts-25短剧高拟真克隆包)** | [index-tts/index-tts](https://github.com/index-tts/index-tts) (`25.3k ⭐`) | 4套录音棚参考干声（支持自定义上传） | 中文、英文及中英双语混合 | 高拟真零样本声音克隆（1种） | **4GB+** NVIDIA 独立显卡，**12GB** 内存 |
| **[VoxCPM2-48kHz](#-5-voxcpm2-48khz48khz-母带级大模型包)** | [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) (`43.2k ⭐`) | 4套参考干声 + 4款声音设计模板 | **30 国语言 + 9 大方言**（48kHz） | 声音克隆 / 自然语言音色设计（2种） | **8GB+** NVIDIA 独立显卡，**16GB** 内存 |
| **[F5-TTS](#-6-f5-tts非自回归零漏字包)** | [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) (`15.7k ⭐`) | 4套录音棚参考干声（支持自定义上传） | 中文、英文 | 非自回归流匹配零样本声音克隆（1种） | **4GB+** NVIDIA 独立显卡，**8GB** 内存 |

---

## 📦 分包详情与封面预览

### 1. Qwen3-TTS（全能多语种旗舰包）
![Qwen3-TTS Cover](assets/covers/qwen3.png)
- **适用人群**：自媒体博主、影视解说、多语种内容创作者。
- **核心优势**：功能最全面，同时覆盖官方音色直出、参考干声克隆、自然语言音色设计三种模式，支持 10 国语言。
- **分包检索关键词**：`Qwen3-TTS本地离线AI配音绿色整合包`

---

### 2. Kokoro-82M（纯 CPU 轻薄本英文包）
![Kokoro-82M Cover](assets/covers/kokoro.png)
- **适用人群**：无独立显卡的办公笔记本用户、英语听力课件制作、跨境电商出海口播。
- **核心优势**：82M 超轻量模型，纯靠 CPU 即可流畅运行，4GB 内存秒开，英美原声连读自然。
- **分包检索关键词**：`Kokoro-82M纯CPU离线英文AI配音绿色包`

---

### 3. CosyVoice-300M（多方言与长篇有声书包）
![CosyVoice-300M Cover](assets/covers/cosyvoice.png)
- **适用人群**：有声小说主播、播客创作者、地方方言探店短视频博主。
- **核心优势**：2GB 显存即可运行，支持粤语、四川话、河南话等方言，长文本演播室分句排队稳定不爆显存。
- **分包检索关键词**：`CosyVoice离线AI配音绿色包`

---

### 4. Index-TTS 2.5（短剧高拟真克隆包）
![Index-TTS 2.5 Cover](assets/covers/indextts.png)
- **适用人群**：微短剧配音、广播剧制作、有声故事多角色演绎。
- **核心优势**：高拟真零样本声音克隆，语调自然富于代入感，结合多角色剧本演播室与混响工具可高效完成分轨配音。
- **分包检索关键词**：`Index-TTS 2.5离线声音克隆绿色包`

---

### 5. VoxCPM2-48kHz（48kHz 母带级大模型包）
![VoxCPM2 Cover](assets/covers/voxcpm2.png)
- **适用人群**：商业宣传片、高端纪录片解说、对高频齿音与空气感有严苛要求的音质发烧友。
- **核心优势**：20 亿参数底座驱动，原生输出 **48kHz 高采样率**音频，支持 30 国语言与 9 大方言，音质细腻通透。
- **分包检索关键词**：`VoxCPM2 48kHz离线配音绿色整合包`

---

### 6. F5-TTS（非自回归零漏字包）
![F5-TTS Cover](assets/covers/f5tts.png)
- **适用人群**：网课讲师、知识科普作者、技术文档与严谨讲义配音。
- **核心优势**：采用非自回归流匹配架构，文稿写什么就严格念什么，有效避免传统模型常见的吞字、漏字与复读现象。
- **分包检索关键词**：`F5-TTS离线声音克隆绿色整合包`

---

## 🖥️ 工作台界面与功能展示

| 工作台概览与模型管理 | 长篇演播室与工具箱 |
| :---: | :---: |
| ![UI 01](assets/screenshots/Win-Packer-TTS-01.png) | ![UI 02](assets/screenshots/Win-Packer-TTS-02.png) |
| ![UI 03](assets/screenshots/Win-Packer-TTS-03.png) | ![UI 04](assets/screenshots/Win-Packer-TTS-04.png) |
| ![UI 05](assets/screenshots/Win-Packer-TTS-05.png) | ![UI 06](assets/screenshots/Win-Packer-TTS-06.png) |
| ![UI 07](assets/screenshots/Win-Packer-TTS-07.png) | ![UI 08](assets/screenshots/Win-Packer-TTS-08.png) |

---

## 📋 使用须知（必读）

![使用须知](assets/usage-guide.jpg)

---

## 📥 获取方式与技术支持

由于各分包完整打包了独立 Python 运行环境、推理引擎、FFmpeg 及桌面工作台（单包最大仅约 1GB 左右，不内置冗余模型权重，支持在软件内一键高速下载模型到本地离线运行），且提供配套的使用指南与基础配置支持，目前绿色便携整合包已统一整理至作者 **某🐠 主页**（账号：**鹿蜀幻音**）：

<div align="center">
  <table>
    <tr>
      <td align="center" width="260">
        <img src="assets/store-qr.png" alt="鹿蜀幻音某🐠主页二维码" width="190" /><br />
        <strong>手机打开 某🐠 扫码直达主页</strong><br />
        <sub>账号：鹿蜀幻音</sub>
      </td>
      <td align="center" width="260">
        <img src="assets/qq-group-qr.jpg" alt="鹿蜀幻音技术交流 QQ 群二维码" width="190" /><br />
        <strong>手机 QQ 扫码加入交流群</strong><br />
        <sub>使用答疑 · 版本更新 · 隐藏彩蛋 🎁</sub>
      </td>
    </tr>
  </table>
</div>

- **获取方法**：打开 **某🐠** 扫描上方左侧二维码直达主页，或在 **某🐠** 搜索账号 **鹿蜀幻音** / 对应分包检索关键词（如 `Qwen3-TTS本地离线AI配音绿色整合包`），自动发送网盘链接与使用说明。
- **问题反馈**：使用前请务必核对上方「最低配置要求」；如遇视频演示未覆盖的问题，欢迎扫码加入交流群沟通。

<details>
<summary>🎁 隐藏彩蛋：技术交流群专属惊喜（点击展开）</summary>

扫码加入上方 **鹿蜀幻音技术交流群**，除了获取日常使用答疑、显存调优建议与新版本优先体验外，群内还为入群朋友准备了 **隐藏彩蛋：免费试用 Kokoro-82M 纯 CPU 离线分包** 🎉

</details>

---

## 💡 关于分发方式的说明

**1. 为什么不在社交平台评论区/私信直接发送网盘链接？**
- **平台风控与账号安全**：主流社交平台（如 B 站、小红书、抖音等）对私信或评论区发送外部网盘链接、引导词有严格的自动化审核机制，极易触发限流、删评甚至封号风险。
- **版本维护与链接时效**：整合包会随底层模型与工作台功能持续迭代，分散在各平台私信中的链接一旦更新或失效极难逐一同步。统一通过 **某🐠** 与 **交流群** 分发，能确保大家拿到的始终是最新版本与有效资源。

**2. 为什么不免费提供所有整合包？**
- **工程封装与兼容适配成本**：本项目并非简单搬运原始开源代码，而是对桌面端交互工作台进行了独立重构，并完成了 Python 环境、推理引擎、FFmpeg 及多型号显卡/纯 CPU 环境的深度打包与开箱即用适配，前期研发与测试投入了大量精力。
- **持续维护与技术支持**：为了保障后续新模型适配、国内模型高速下载源维护以及群内日常答疑的长期可持续运转，我们需要通过适度收费来覆盖时间与维护成本。
- **先体验再决定**：为了让大家零门槛感受工作台的交互与合成效果，我们在 **交流群** 中提供了 **Kokoro-82M 纯 CPU 分包免费试用**，觉得顺手后再按需获取其他大模型分包即可。

---

## ❓ 常见问题 FAQ

**1. 解压后双击无法启动怎么办？**
- 请确保解压目录路径**不包含中文、空格或特殊符号**（建议直接解压到 `D:\lushu-tts\`）。
- 若被 Windows Defender / 第三方安全软件误拦截，请将解压文件夹加入信任白名单后重新运行。

**2. 运行长文本时提示显存不足怎么办？**
- 打开工作台右上角/左侧「偏好设置」，调小「单段切分最大字数」（例如从 200 调至 80~100）后保存，即可让后台以更低显存峰值逐段完成全部渲染。

**3. 克隆音色时为什么建议填写参考文本？**
- 在使用 `CosyVoice` 等零样本克隆音色时，提供与参考音频内容一致的文字转录（`ref_audio_text`），能帮助模型精准对齐音素与语调，避免出现吞字或跨语种幻觉。系统内置的 4 套录音棚干声均已预先配齐参考文本，开箱即可直接调用。

---

## 🙏 开源致谢

本桌面工作站系列基于以下优秀开源项目进行封装与前端工作流重构，向所有开源社区贡献者致以诚挚感谢：

- [QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)
- [hexgrad/kokoro](https://github.com/hexgrad/kokoro)
- [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice)
- [index-tts/index-tts](https://github.com/index-tts/index-tts)
- [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)
- [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS)
