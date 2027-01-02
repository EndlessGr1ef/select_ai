<h1 align="center">
  <img src="./logo.svg" width="40" height="40" alt="解语 logo" />
  解语
</h1>

<p align="center">
  <strong>选中即读懂上下文里的意思。</strong><br/>
  在网页、视频字幕和图片里解释清楚你卡住的地方，而不是给一个孤立词义。
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/select-ai-%C2%B7-ai-powered-te/gpcblkadkhgkojljemcaiboceghpjcgi"><img src="https://img.shields.io/badge/Chrome-Web_Store-db2777?style=flat-square&logo=google-chrome&logoColor=white" alt="Chrome Web Store" /></a>
  <a href="https://microsoftedge.microsoft.com/addons/detail/select-ai-explain-tra/ihmkejknobkglabjodamfigdhafohcde"><img src="https://img.shields.io/badge/Edge-Add--ons-1a1718?style=flat-square&logo=microsoftedge&logoColor=white" alt="Edge Add-ons" /></a>
  <a href="https://addons.mozilla.org/en-US/firefox/addon/select-ai-explain-translate/"><img src="https://img.shields.io/badge/Firefox-Add--ons-1a1718?style=flat-square&logo=firefox&logoColor=white" alt="Firefox Add-ons" /></a>
  <a href="https://select-ai.cn"><img src="https://img.shields.io/badge/Website-select--ai.cn-1a1718?style=flat-square&logo=google-chrome&logoColor=white" alt="官网 select-ai.cn" /></a>
  <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/version-v1.0.0-db2777?style=flat-square" alt="Version v1.0.0" /></a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/select-ai-%C2%B7-ai-powered-te/gpcblkadkhgkojljemcaiboceghpjcgi"><strong>安装到 Chrome</strong></a> ·
  <a href="https://microsoftedge.microsoft.com/addons/detail/select-ai-explain-tra/ihmkejknobkglabjodamfigdhafohcde">Edge</a> ·
  <a href="https://addons.mozilla.org/en-US/firefox/addon/select-ai-explain-translate/">Firefox</a> ·
  <a href="https://select-ai.cn/install">安装教程</a> ·
  <a href="https://github.com/EndlessGr1ef/select_ai/releases/latest">手动安装包</a>
  <br/>
  <sub>简体中文 · <a href="./README.md">English</a></sub>
</p>

<p align="center">
  <img src="./assets/demo/selection-explain.webp" alt="解语划词解释：结合上下文分节说明选中句子的含义" width="100%" />
</p>

<p align="center">
  <sub>划词解释：先读上下文，再按场景分节说明；解释过的内容会留下标记，点一下即可回看。</sub>
</p>

## 为什么是解语

- **结合上下文解释，而不是机械翻译。** 选中词句、标题、代码或普通句子，解语会读取附近的页面内容判断场景，再用对应的结构解释它在这段话里的意思。解释过的文本会留下标记，点一下即可回看，不用等模型重新回答。
- **克制、开箱即用。** 内置免费 AI，安装后无需注册或配置 API Key；也可以接入自己的模型服务。v0.24.0 全面改版设置页，模型、语言、划词与朗读设置集中在一处，界面简洁不冗余。
- **全场景覆盖。** 网页划词、整页对照 / 替换翻译（v0.24.0 起覆盖 YouTube 评论区正文）、YouTube 双语字幕、日语假名标注、图片与截图识别，都在当前页面完成。
- **语言覆盖更完整。** 界面与输出均支持 11 种语言：简体中文、繁體中文、English、日本語、한국어、Español、Français、Deutsch、Português (Brasil)、Русский、العربية（界面支持 RTL 从右到左）。

## v1.0.0 新功能

- **字幕导出更稳更快**：导出复用播放时的译文缓存，切换「合并整句翻译」时自动重置导出状态。
- **设置页排版与无障碍焕新**：统一栏宽与标题层级、改善窄屏与 RTL 换行、卡片内保存状态与失败重试、模型键盘重排、语速校验更准确。
- **字幕加载失败提示更轻量**：右下角紧凑状态胶囊约 3 秒后自动收起，移除「复制诊断日志」按钮。

## v0.25.4 新功能

- **B 站视频 AI 总结**：在 B 站普通视频页识别视频原生字幕后，播放器右上角会出现「AI 总结」胶囊，点一下即可生成一句话总结、按重要度排序的精选高光与术语解释；没有可用字幕时自动隐藏。
- **面板内二次划词追问**：在 AI 总结面板和图片识别结果中选中不理解的词句，即可继续追问解释；关闭追问后原结果保持不变。
- **全屏与流式体验优化**：视频全屏切换时扩展浮层保持可见；生成回答期间不再弹出新的划词圆点。
- **Kimi 新增 kimi-k3.2-flash**：支持 1M 上下文，对话与 AI 识图都能用；默认模型仍为 kimi-k3.1-pro。

## v0.25.3 新功能

- **新增 YouTube 视频 AI 总结功能：点击视频右上角按钮，20 秒看懂视频内容**——基于视频原生字幕，待原生字幕加载完成后点击星辉胶囊，即可获得一句话总结、按重要度排序的 3–6 条高光与术语解释；面板宽屏自适应、可自由拖拽、8 向调整大小并记住尺寸，支持最大化 / 全屏和一键复制。
- **界面语言扩充至 11 种**：简体中文、繁體中文、English、日本語、한국어、Español、Français、Deutsch、Português (Brasil)、Русский、العربية，阿拉伯语支持从右到左（RTL）布局，全界面文案统一国际化。
- **修复 YouTube 原生字幕问题**：修复原生字幕解析失败与重试死锁，字幕加载更稳定。
- **界面精简打磨**：移除截图框选时的像素尺寸角标，右键菜单精简为「截图识别」一项。
- **设置页实时预览与字幕升级**：划词解释与翻译支持实时预览；简体中文输出时 YouTube / X 字幕默认「地道中文」，YouTube 新增合并整句、逐段高亮原文短句，导出的纯文本更干净。

## 新功能实拍

<p align="center">
  <img src="./assets/demo/input-translate.webp" alt="输入框划词翻译：选中文字后蓝色小圆点原地替换并支持撤销" width="100%" /><br/>
  <sub><strong>输入框划词翻译（蓝色小圆点）</strong>：在输入框、文本域及富文本编辑器（含 Confluence、Slack / Teams 网页版及同源 / <code>srcdoc</code> iframe 内嵌编辑框）选中文字后，悬停（默认）或点击蓝色小圆点即可原地替换为译文；同语言自动地道润色，支持一键撤销与复制兜底。</sub>
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/plain-explain.webp" alt="说人话模式与原版分节解释对比" width="100%" /><br/>
      <sub><strong>划词「说人话」</strong>：首行标题旁一键切换，从结构化拆解切到大白话结论。</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/idiomatic-chinese.webp" alt="全文翻译地道中文与标准直译对比" width="100%" /><br/>
      <sub><strong>全文「地道中文」</strong>：简体中文网页翻译默认开启，拆开长定语、去翻译腔且不丢信息。</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/x-video-subtitles.webp" alt="X（Twitter）视频双语字幕" width="75%" /><br/>
      <sub><strong>X（Twitter）视频双语字幕</strong>：读取原生字幕轨叠加双语译文，支持导出双语 SRT 与纯文本文稿。</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/image-recognition-table.webp" alt="悬停 AI 识图输出结构化对比表格" width="100%" /><br/>
      <sub><strong>悬停 AI 识图</strong>：鼠标停在跑分图或架构图上点「识图」，先给结论再直出清晰对比表格。</sub>
    </td>
  </tr>
</table>

## 实景效果

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/translation-bilingual.webp" alt="整页对照翻译" width="100%" /><br/>
      <sub><strong>整页翻译</strong>：对照保留原文，替换直接替代原文；长文分块翻译不截断，v0.24.0 起也会翻译 YouTube 评论区正文。</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/youtube-subtitles.webp" alt="YouTube 双语字幕" width="100%" /><br/>
      <sub><strong>YouTube 双语字幕</strong>：复用视频已有字幕轨，译文跟随播放进度；播放器未就绪或广告时自动重试。</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/image-recognition.webp" alt="图片识别" width="100%" /><br/>
      <sub><strong>图片识别</strong>：右键图片或框选截图，直接看懂图表、界面、报错与图中文字。</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/japanese-kana.webp" alt="日语假名标注" width="100%" /><br/>
      <sub><strong>日语假名标注</strong>：在日文汉字上方标出假名读音，结合上下文解释更顺手。</sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>更多说明：<a href="https://select-ai.cn/features">功能总览</a> · <a href="https://select-ai.cn/help">使用指南</a> · <a href="https://select-ai.cn/features/video-subtitles">视频字幕边界</a></sub>
</p>

## 设置与模型

<p align="center">
  <img src="./assets/demo/settings-models.webp" alt="v0.24.0 全新设置页与模型提供商选择" width="100%" />
</p>

<p align="center">
  <sub>v0.24.0 全新设置页：模型接入、语言、划词与朗读设置集中在一处；内置免费 AI 无需 Key，也可切换自有模型服务。</sub>
</p>

**内置免费 AI**（解语，开箱即用）

| 提供商 | 默认模型 | 其他可选 |
|:--|:--|:--|
| 解语 | DeepSeek V4.1 Flash | DeepSeek V4.1 Flash (Pro)（Pro 专属，思考开关默认关闭） |

**自有 API Key**（支持以下服务商；完整列表以设置页为准）

| 提供商 | 默认模型 | 其他可选（当前代） |
|:--|:--|:--|
| DeepSeek | DeepSeek V4.1 Flash (1214) | DeepSeek V4 Pro |
| OpenAI | GPT-6 Luna | GPT-6.2 Astra / Sol、GPT-6.1 Sol / Terra、GPT-5.6、GPT-5.5 |
| Anthropic | Claude Haiku 5.5 | Claude Fable 5.2 / 5.1、Claude Opus 5.5、Claude Sonnet 5.5 |
| MiniMax | MiniMax M3.1-Flash | MiniMax M4-Highspeed、MiniMax M4、MiniMax M3 |
| Gemini | Gemini Helium | Gemini 4 Carbon、Gemini 4 Neon、Gemini 4 Hydrogen、Gemini 3.8 Flash、Gemini 3.6 Flash 等 |
| 智谱 AI | GLM-5.3-Flash | GLM-5.4、GLM-5.3、GLM-5.2、GLM-5.1、GLM-5、GLM-4.7-Flash |
| Kimi | Kimi K3.1 Pro | Kimi K3.1 Pro Highspeed、Kimi K3.2 Flash、Kimi K3 |
| MiMo | MiMo V2.6 Flash | MiMo V2.6 Pro Ultraspeed、MiMo V2.6 Pro |
| 自定义 | 用户自定义 | OpenAI / Anthropic 兼容接口 |

## 支持语言

**界面语言（11）**：简体中文、繁體中文、English、日本語、한국어、Español、Français、Deutsch、Português (Brasil)、Русский、العربية（支持 RTL 从右到左）

**输出语言（11）**：与界面相同的 11 种语言，可在设置中选择；界面语言默认跟随浏览器，也可手动切换；阿拉伯语界面使用从右到左（RTL）布局。

## 安装与边界

### 安装

- 直接安装：[Chrome Web Store](https://chromewebstore.google.com/detail/select-ai-%C2%B7-ai-powered-te/gpcblkadkhgkojljemcaiboceghpjcgi) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/select-ai-explain-tra/ihmkejknobkglabjodamfigdhafohcde) · [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/select-ai-explain-translate/)
- 手动安装：从 [最新 Release](https://github.com/EndlessGr1ef/select_ai/releases/latest) 下载 `select-ai.zip`，解压后在 `chrome://extensions`（Edge 为 `edge://extensions`）开启开发者模式并加载已解压的扩展程序；Firefox 可在 `about:debugging#/runtime/this-firefox` 临时加载。
- 安装教程：[select-ai.cn/install](https://select-ai.cn/install)

### 诚实边界

- **视频双语字幕只复用视频已有字幕轨**（作者上传或平台自动字幕），不做语音识别转写；没有可用字幕轨的视频不会生成字幕。
- **B 站 AI 总结只支持 B 站普通视频页且需要视频自带原生字幕**；没有可用字幕时不会显示 AI 总结入口。
- 当字幕源语言与输出语言一致时，保留原生字幕，不再重复翻译。
- 不提供本地 PDF / EPUB 文档翻译。
- 内置免费 AI 有每日额度；也可以添加自己的 API Key，按所选服务商计费。使用自有 Key 时，请求直连所选提供商，API Key 仅保存在浏览器本地。
- 使用内置免费 AI 时，选中文本会经解语后端处理；详见 [隐私政策](./PRIVACY_POLICY.zh-CN.md)。

### 更多能力

输入框划词翻译（在输入框及 Confluence、Slack / Teams 网页版编辑器中选中文字，悬停默认或点击蓝色小圆点原地翻译或润色，可一键撤销并单独设置目标语言）、说人话模式（首行标题旁一键切换精简直答）、地道中文翻译（简体中文网页翻译默认开启）、思考模式、文字转语音、自定义提示词（可按站点限定规则）、站点自动翻译，以及快捷键：`Ctrl+E` 解释、`Ctrl+T` 翻译、`Ctrl+S` 截图识别、`Ctrl+M` 切换对照 / 替换显示、`Esc` 关闭解释面板。macOS 上对应 `⌘ Command`，可在浏览器扩展快捷键页自行修改。

## 相关阅读与社区

- 官网：[select-ai.cn](https://select-ai.cn)
- 功能总览：[select-ai.cn/features](https://select-ai.cn/features)
- 使用指南：[select-ai.cn/help](https://select-ai.cn/help)
- 更新日志：[CHANGELOG.md](./CHANGELOG.md) · [select-ai.cn/changelog](https://select-ai.cn/changelog)
- 文章：[沉浸式翻译和解语怎么选？整页翻译与 AI 划词解释对比](https://select-ai.cn/articles/immersive-translate-vs-ai-context-explanation) · [AI 翻译插件 vs 谷歌翻译：为什么选纯 AI 方案](https://select-ai.cn/articles/why-llm-for-translation) · [一边阅读 一边理解](https://select-ai.cn/articles/about)
- 反馈：[GitHub Issues](https://github.com/EndlessGr1ef/select_ai/issues)
- 演示视频：[Bilibili](https://www.bilibili.com/video/BV1hcM26qEr2/)

<p align="center">
  <strong>交流群与支持</strong><br/>
  <sub>独立开发，没有广告。扫码加入交流群，或者请我喝瓶可乐。</sub>
</p>

<table align="center">
  <tr>
    <td align="center" valign="bottom">
      <img src="./assets/wechat-group-code.png" alt="解语微信交流群二维码" height="180" /><br/>
      <sub>微信交流群</sub>
    </td>
    <td align="center" valign="bottom">
      <img src="./assets/xiaohongshu-group-code.png" alt="解语小红书交流群二维码" height="180" /><br/>
      <sub>小红书交流群</sub>
    </td>
    <td align="center" valign="bottom">
      <img src="./assets/wechat-reward-code.png" alt="微信赞赏码" height="180" /><br/>
      <sub>请我喝瓶可乐</sub>
    </td>
  </tr>
</table>

## Star History

<p align="center">
  <a href="https://star-history.com/#EndlessGr1ef/select_ai&Date">
    <img src="https://api.star-history.com/svg?repos=EndlessGr1ef/select_ai&type=Date" alt="Star History Chart" width="80%" />
  </a>
</p>

<p align="center">
  由 <a href="https://github.com/EndlessGr1ef">EndlessGr1ef</a> 独立开发与维护。<br/>
  如果解语帮你少切了一次页面，欢迎点个 Star。
</p>
