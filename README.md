<p align="center">
  <img src="docs/images/letero.png" width="72" height="72" alt="Letero 图标">
</p>

<h1 align="center">Letero</h1>

<p align="center"><strong>在 macOS 和 Windows 上检索论文、整理文献，对照原文阅读中文译文。</strong></p>

<p align="center">
  <a href="https://github.com/Jie-su/Letero/releases/latest">下载 macOS / Windows 版</a>
  · <a href="#检索与下载">检索与下载</a>
  · <a href="#安装与更新">安装与更新</a>
</p>

![Letero 阅读器，左侧是英文 PDF 的原始版面，右侧是同一篇文献的中文译文](docs/images/reader.png)

*图中使用专门编写的示例文献与译文，展示双栏阅读时的效果。*

## 对照原文阅读

打开一篇论文，左侧保留 PDF 的原始版面，右侧可以在「全文翻译」「论文总结」「解析原文」之间切换。读到方法或实验部分时，可以对照原文核查术语、公式和数字。

| 右栏 | 可以看什么 |
| --- | --- |
| 解析原文 | SoMark 将 PDF 解析为 Markdown，阅读器排版正文和 LaTeX 公式。开启自动解析后，首次打开论文会将 PDF 提交给 SoMark，再次打开时直接读取本机保存的结果。 |
| 全文翻译 | 按原文顺序阅读中文译文。可在设置中配置 DeepSeek API、已登录的 Codex CLI，或兼容的本地 Codex MCP 服务。 |
| 论文总结 | 梳理论文要解决的问题、方法和各模块的设计理由，列出实验使用的对比基线与数据集。 |

本地 PDF 可以离线阅读。启用在线解析或翻译时，所选服务会收到相应的 PDF 或正文。生成的译文和总结会保存在本机，方便下次接着读。

## 检索与下载

首次检索前，在「设置 → 账号与下载」完成 ACM、IEEE 和 Springer Nature 的访问配置。每次启动后，刊会默认留空。先勾选关心的刊会，再输入题名、关键词或 DOI。

- **限定检索范围。** 固定刊会池包含 9 本期刊和 17 个会议。期刊从检索当天回溯两年，会议取最近两届已有论文的主会目录。可单独勾选 UbiComp、CVPR、ICLR、IJCV 等刊会。
- **按需查看摘要。** 会议检索结合正式目录、OpenAIRE、arXiv 和论文页面补充元数据。打开详情时会再尝试获取摘要，可用内容取决于来源。
- **批量获取全文。** 勾选多条结果，可以让 Letero 自动选择途径，也可以指定仅从出版社官网下载，或接受包含作者稿的公开全文。官网下载沿用所选浏览器的访问权限，PDF 成功下载后自动入库。已有 PDF 可以直接导入。

<details>
  <summary>查看深色模式下的刊会筛选界面</summary>
  <p><img src="docs/images/venues.png" alt="检索筛选窗口，示例中勾选了 CVPR、ICLR 和 UbiComp"></p>
</details>

## 整理文献，接着上次读

「我的文献」分为三栏。左侧按文件夹和标签归档，中间按未读、在读、已读筛选，右侧查看选中文献的来源、阅读页码和摘要。需要快速判断一篇文章是否值得精读时，可以先翻译摘要。准备细读时，点「继续阅读」即可回到上次的页码。

![三栏文献库，左侧列出文件夹和标签，中间显示每篇论文的阅读进度，右侧展示英文摘要和中文译文](docs/images/library.png)

首页汇总馆藏、正在阅读和已读篇数，列出最近文献。下次打开应用，可以从「回到上次阅读的位置」接着读。

<details>
  <summary>查看研究概览和阅读分布</summary>
  <p><img src="docs/images/workspace.png" alt="研究概览首页，包括继续阅读入口、馆藏统计、最近文献和阅读分布"></p>
</details>

## 安装与更新

在 [GitHub Releases 最新版本](https://github.com/Jie-su/Letero/releases/latest) 的 **Assets** 中选择对应安装包。

| 平台 | 安装包 |
| --- | --- |
| macOS 14 及以上 | 下载以 `-macOS-universal.dmg` 结尾的文件，打开后将 Letero 拖入「应用程序」。同一安装包支持 Apple 芯片和 Intel Mac。 |
| Windows x64 | 下载以 `-Windows-x64-setup.exe` 结尾的文件，运行安装程序。 |

从 **0.1.15** 起，Letero 每次启动都会检查更新。发现新版后会显示版本号和发布说明，可以选择「安装更新并重启」或「稍后提醒」。也可以随时打开「设置 → 应用更新」手动检查。
