# Changelog / 更新日志

Notable user-facing changes to Select AI are recorded here. For installation packages and complete release notes, see [GitHub Releases](https://github.com/EndlessGr1ef/select_ai/releases).

这里记录解语面向用户的重要更新。安装包与完整发布说明请前往 [GitHub Releases](https://github.com/EndlessGr1ef/select_ai/releases) 查看。

## [v1.0.0] - 2027-01-02

### Changed / 改进

- Steadier subtitle export: exports reuse translations cached during playback, and toggling Merge sentences resets the export state cleanly. / 字幕导出更稳更快：导出复用播放时的译文缓存，切换「合并整句翻译」时自动重置导出状态。
- Settings layout and accessibility refresh: consistent column width and headings, tidier narrow-screen and RTL wrapping, inline save status with retry, keyboard model reordering, and more accurate speaking-rate validation. / 设置页排版与无障碍焕新：统一栏宽与标题层级、改善窄屏与 RTL 换行、卡片内保存状态与失败重试、模型键盘重排、语速校验更准确。

### Fixed / 修复

- Lighter subtitle failure prompts: a compact bottom-right pill auto-hides after about 3 seconds, and the diagnostic-log copy button is removed. / 字幕加载失败提示更轻量：右下角紧凑状态胶囊约 3 秒后自动收起，移除「复制诊断日志」按钮。

## [v0.25.4] - 2026-12-31

### Added / 新增

- Bilibili video AI Summary: on Bilibili video pages, once the video's native captions load, an AI Summary capsule appears at the player's top right; one click gives a TL;DR, importance-ranked highlights and key terms, and it hides automatically when no captions are available. / B 站视频 AI 总结：在 B 站普通视频页识别视频原生字幕后，播放器右上角会出现「AI 总结」胶囊，点一下即可生成一句话总结、按重要度排序的精选高光与术语解释；没有可用字幕时自动隐藏。
- Follow-up selection inside panels: select unfamiliar text inside the AI Summary panel or an image recognition result to ask a follow-up explanation; closing the follow-up returns to the original result unchanged. / 面板内二次划词追问：在 AI 总结面板和图片识别结果中选中不理解的词句即可继续追问解释；关闭追问后原结果保持不变。
- Kimi adds `kimi-k3.2-flash`: 1M context, usable for both chat and image recognition; `kimi-k3.1-pro` remains the default. / Kimi 模型新增 `kimi-k3.2-flash`：支持 1M 上下文，对话与 AI 识图均可使用；默认模型仍为 `kimi-k3.1-pro`。

### Changed / 改进

- Fullscreen and input polish: extension overlays stay visible across fullscreen transitions, and input-box translation no longer mistakes the video summary / image result panel for an input. / 全屏体验优化：视频全屏切换时扩展浮层保持可见；输入框划词翻译不会把视频总结 / 图片结果面板误判为输入框。

### Fixed / 修复

- No new selection dots appear while an answer is generating, and follow-up selection is not triggered before the AI Summary panel finishes loading. / 生成回答期间不再弹出新的划词圆点，避免流式输出中被误触打断；AI 总结面板尚未加载完成时也不会触发二次划词。

## [v0.25.3] - 2026-12-30

### Added / 新增

- New YouTube video AI Summary: click the top-right video button to grasp the video in 20 seconds — based on native captions, tap the sparkle capsule after captions load for a TL;DR, 3–6 highlights ranked by importance and key terms; the panel adapts to wide screens, drags freely, resizes in 8 directions with remembered size, maximizes / goes fullscreen and copies everything in one click. / 新增 YouTube 视频 AI 总结功能：点击视频右上角按钮，20 秒看懂视频内容——基于原生字幕，待字幕加载完成后点击星辉胶囊即可获得一句话总结、按重要度排序的 3–6 条高光与术语解释；面板宽屏自适应、可自由拖拽、8 向调整大小并记住尺寸，支持最大化 / 全屏和一键复制。
- 11 interface languages: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Spanish, French, German, Portuguese (Brazil), Russian and Arabic — with RTL (right-to-left) layout for Arabic and unified interface copy. / 界面语言扩充至 11 种：简体中文、繁體中文、English、日本語、한국어、Español、Français、Deutsch、Português (Brasil)、Русский、العربية，阿拉伯语支持从右到左（RTL）布局，全界面文案统一国际化。
- Settings live previews: selection explanations support a collapsible live preview (Esc to close) that reflects detail level, heading color, trigger mode, kana ruby and model; the translation preview stays live and updates with the selected style. / 设置页实时预览：划词解释支持折叠 / 展开的实时预览（Esc 收起），随详细程度、标题颜色、触发方式、假名标注与模型切换即时更新；翻译预览按所选风格常驻实时更新。
- YouTube bilingual subtitles add "Merge sentences" (on by default for styled modes such as Idiomatic) and progressive highlighting of the source cues during playback; plain-text export now collapses duplicate sentences. / YouTube 双语字幕新增「合并整句翻译」（地道中文等风格默认开启），并支持按播放进度逐段高亮原文短句；导出纯文本会自动折叠重复句子。

### Changed / 改进

- Cleaner UI: removed the pixel-size badge while selecting a screenshot, and the right-click menu now shows only Screenshot Recognition. / 界面精简：移除截图框选时的像素尺寸角标，右键菜单精简为「截图识别」一项。
- Video subtitle style default: when output language is Simplified Chinese and no style was manually picked, YouTube and X video subtitles now default to "Idiomatic Chinese" (matching web page translation); other languages keep "Standard" and manual choices stay saved. / 视频字幕默认风格调整：输出语言为简体中文且未手动选择风格时，YouTube 与 X 视频字幕默认使用「地道中文」（与网页翻译一致）；其他语言仍默认「标准直译」，手动选择保持不变。

### Fixed / 修复

- Fixed YouTube native caption parsing failures and retry deadlocks: captions are captured reliably from page start and reloaded in a controlled way when needed; a redacted diagnostic log can be copied when loading still fails. / 修复 YouTube 原生字幕解析失败与重试死锁：页面启动阶段稳定捕获原生字幕并在需要时受控重载，加载异常时可复制脱敏诊断日志辅助排查。
- YouTube bilingual subtitle translation is more stable: abnormal translations are split and retried automatically, and long videos use tighter styled chunks with read-only prior context to reduce drift. / YouTube 双语字幕翻译更稳定：译文异常时自动拆分并重试，长视频分块更紧凑并携带前文只读参考，降低长视频译文漂移。

## [v0.25.2] - 2026-12-26

### Added / 新增

- The Help tab adds an illustrated "Pin to toolbar" walkthrough and a collapsible "Tips you may have missed" list (hide each tip, restore them all, and jump straight to the matching setting). / 设置页帮助标签新增「把解语固定到浏览器工具栏」图解步骤卡与「你可能没发现的实用技巧」可折叠清单（可逐条隐藏、一键恢复并直达对应设置）。

### Changed / 改进

- Shortcuts page redesigned: global shortcuts and in-panel actions are now grouped separately, with notes for maximizing the Panel (F11 / ⌘⇧F, double-click the title bar) and closing it. / 设置页快捷键页改版：拆分为「全局快捷键」与「面板内快捷操作」两组，补充面板最大化（F11 / ⌘⇧F、双击标题栏）与关闭面板说明。
- Help is now Guide, and the tips list starts folded. / 设置页「帮助」标签更名为「使用指引」，「你可能没发现的实用技巧」默认折叠。
- Settings polish: a one-click "Enable separate vision model" button when the main model lacks image support, and one shared rose accent across Settings and Popup. / 界面细节优化：主模型不支持图片识别时新增「开启独立识图模型」一键按钮并定位到对应设置；设置页与弹窗强调色统一为玫红色系。

### Fixed / 修复

- X video no-captions notice: now a compact single-line pill that fades out after 3.5 seconds (paused on hover or focus, dismissed on click). / X 推文视频无字幕轨提示优化：改为单行紧凑胶囊并在 3.5 秒后自动淡出（悬停 / 聚焦暂停，点击立即关闭）。

## [v0.25.0] - 2026-12-25

### Added / 新增

- Input-box translation: select text inside an input, text area or editable surface — including rich-text editors such as Confluence and Slack / Teams web, plus same-origin / `srcdoc` editable frames — and a blue dot appears; trigger follows your explanation hover / click setting (hover by default) to replace it in place with the translation, while text already in your target language is polished instead. Supports one-click undo, copy fallback, a separate on/off switch and an independent target-language setting (English by default). / 输入框划词翻译：在输入框、文本域或可编辑区域（含 Confluence、Slack / Teams 网页版等主流富文本编辑器与同源 / `srcdoc` iframe 内嵌编辑框）选中文字后出现蓝色小圆点，触发方式跟随划词解释的悬停 / 点击设置（默认悬停触发）；触发后原位替换为译文，所选文字已是目标语言时改为地道润色，支持一键撤销与复制兜底，并可单独开关与设置目标语言（默认英语，独立于界面语言）。

### Changed / 改进

- Model lineup updated: Google Gemini now defaults to Gemini Helium; GPT-5.3 Codex, the Kimi K2 line and Gemini 4 Argon are removed, and saved selections of retired models fall back to the default. / 模型阵容更新：Google Gemini 默认模型切换为 Gemini Helium；移除已下线的 GPT-5.3 Codex、Kimi K2 系列与 Gemini 4 Argon，已选旧模型的会自动切回默认。
- The Pro-only model is now DeepSeek V4.1 Flash (Pro) (`deepseek-v4.1-flash`): its thinking switch now works (off by default, enabling deeper reasoning only when turned on), and saved selections of DeepSeek V4.1 Flash Fast fall back to the default model. / Pro 专属模型更新为 DeepSeek V4.1 Flash (Pro)（`deepseek-v4.1-flash`）：思考开关已生效，默认关闭、打开后才启用深度思考；此前选中旧版 DeepSeek V4.1 Flash Fast 的会自动切回默认模型。
- More accurate IPA in explanations: phonetic hints now appear only for words and short phrases, not full sentences. / 划词解释音标更准确：只在选中单词、词组等术语类内容时显示音标，整句解释不再附带音标。

## [v0.24.5] - 2026-12-23

### Added / 新增

- Select to Explain adds a one-click "Plain" switch: tap it beside the first heading for concise direct answers, short terms show IPA, and follow-ups in the Panel stay aligned. / 划词解释新增「说人话」一键切换：首行标题旁点一下切到精简直答，短词会显示音标，面板内追问也同步对齐。
- Webpage images offer one-click AI recognition: hover an image for the recognition button, with image-fit output, table rendering and a collapsible original-text drawer. / 网页图片支持悬停浮标一键 AI 识图：鼠标停在图片上出现识图按钮，输出按图片类型自适应，支持表格渲染与原文折叠。
- Bilingual subtitles for X (Twitter) videos: reads the video's own native caption track and layers AI translations inside the player in sync with playback, toggled right in the player, with bilingual SRT and plain-text export. / X（Twitter）推文视频新增双语字幕：读取视频自带的原生字幕轨，AI 译文叠在播放器里跟随播放进度出现，可在播放器里直接开关，并能导出双语 SRT 与纯文本文稿。

### Changed / 改进

- Click the model name atop the Panel to switch saved models; steadier skeleton transitions, page-style isolation, and a generating beam on the floating translate button. / 划词面板点顶部模型名可快速切换常用模型，面板骨架屏与网页样式隔离更稳定；悬浮翻译按钮新增生成中流光动效。
- The built-in free service now defaults to DeepSeek V4.1 Flash. / 免费服务默认模型统一升级为 DeepSeek V4.1 Flash。
- Settings account tab redesigned: account info, cloud backup and redemption cards now share the new design system, with a tidier collapsed redemption entry. / 设置页账号标签页改版：账号信息、云备份与兑换卡片统一为新的设计样式，兑换入口收起后更清爽。

### Fixed / 修复

- When your output language matches the X video's caption language, no AI translation is requested and the native captions stay on screen. / 输出语言与 X 视频字幕原语言相同时不调用 AI 翻译，保留原生字幕直接观看。
- X video subtitles now size themselves separately for window and fullscreen playback, stay clear of player controls in short windows, and hold steady through fullscreen changes and player re-renders. / X 视频字幕在窗口与全屏下分别适配字号与位置，短窗口里不再被播放器控件遮挡，全屏切换与播放器重绘后字幕保持稳定。
- X captions load more reliably: videos without a caption track say why, failed or delayed loads offer a retry button, and the pre-playback hint no longer sticks once the video is playing. / X 视频字幕加载更稳：没有字幕轨时直接说明原因，加载失败或暂时取不到字幕时可点击重试，已经开始播放后不再卡在「播放视频后加载」提示。

## [v0.24.0] - 2026-12-20

### Added / 新增

- Settings rebuilt: feedback, help, translation, basic settings, voice, image recognition and experimental pages share one new layout, easier to scan and operate. / 设置页全面改版：反馈、帮助、翻译、基础设置、朗读、识图与实验性功能页统一新的视觉与布局，反馈和帮助更易浏览。
- Full-page translation covers YouTube comments: comment bodies are translated with the page, including newly loaded ones, while author names and timestamps stay as-is. / 整页翻译支持 YouTube 评论区：评论正文随页面一起翻译，滚动加载的新评论也会自动跟上，作者名与时间保持原文。
- Model lineup updated: GLM-5.4, MiniMax-M4 / M4-Highspeed, Gemini Helium and Gemini 4 Neon are selectable; Kimi now defaults to kimi-k3.1-pro. / 模型阵容更新：新增 GLM-5.4、MiniMax-M4 / M4-Highspeed、Gemini Helium、Gemini 4 Neon；Kimi 默认切换为 kimi-k3.1-pro。
- Output language adds Spanish, French, German, Portuguese (Brazil), Russian and Arabic; choosing them leaves the interface language unchanged. / 输出语言新增西班牙语、法语、德语、葡萄牙语（巴西）、俄语、阿拉伯语；选择这些语言时界面语言保持不变。
- Output language now uses a grouped picker, with interface-linked languages listed separately from output-only languages. / 输出语言改为分组选择：与界面联动的语言和仅输出语言分开列出。

### Changed / 改进

- DeepSeek V4.1 Flash display name now shows the 1214 revision. / DeepSeek V4.1 Flash 的显示名版本标注更新为 1214。

### Fixed / 修复

- Full-page translation no longer re-translates the extension’s own AI subtitles, status toast and control buttons. / 整页翻译不再重复翻译扩展自己注入页面的 AI 字幕、状态提示与控制按钮。
- YouTube bilingual subtitles: captions no longer stall or fail to load while the player is not ready or an ad is playing, and failed loads retry automatically. / YouTube 双语字幕修复：播放器未就绪或播放广告时不再卡住或加载失败，失败后会自动重试。

## [v0.23.0] - 2026-11-28

### Added / 新增

- Explained text keeps an underline on the page: click it to bring back the earlier answer without waiting for the model again. / 划词解释过的内容会在网页上留下下划线，点一下就能回看之前的解释，不用再等 AI 重新回答。
- New models: GPT-6.2, Claude Fable 5.2 and the Gemini 4 family, selectable in settings. / 新增 GPT-6.2、Claude Fable 5.2、Gemini 4 等新模型，可在设置页自行切换。
- A RedNote community group is now available in settings. / 设置页新增小红书交流群。

### Fixed / 修复

- Full-page translation fixes: long paragraphs translate paragraph by paragraph, row labels line up, and narrow containers no longer collapse. / 整页翻译修复：长段落按自然段分别翻译，导航行标签不再错位，窄容器不再被压成竖条。

## [v0.22.2] - 2026-10-26

### Added / 新增

- Gemini 4 Argon is now selectable: the Gemini 4 flagship with a 1M context and image understanding, while the cheaper Gemini 3.8 Flash stays the default. / 新增 Gemini 4 Argon：Gemini 4 旗舰可选，1M 上下文并支持图片理解；默认仍为更便宜的 Gemini 3.8 Flash。

### Fixed / 修复

- YouTube bilingual subtitle fix: videos with native captions no longer report empty caption content. / YouTube 双语字幕修复：有原生字幕的视频不再提示“字幕内容为空”。

## [v0.22.1] - 2026-10-26

### Added / 新增

- Model lineup update: GPT-6, Claude 5.5, Gemini 3.8 and MiMo V2.6 are available with refreshed defaults, while older ids such as Gemini 3.7, MiniMax M2.7 and MiMo V2.5 are gone; DeepSeek now lists only V4.1 Flash and V4 Pro. / 模型阵容更新：GPT-6、Claude 5.5、Gemini 3.8、MiMo V2.6 等新款上线，默认模型同步升级；Gemini 3.7、MiniMax M2.7、MiMo V2.5 等旧型号不再显示；DeepSeek 精简为 V4.1 Flash 与 V4 Pro。

### Fixed / 修复

- A typed custom model name is no longer reset after a restart, and Enter or a click outside saves it. / 自定义模型修复：手填的模型名重启后不再被重置，按 Enter 或点击框外都会保存输入内容。
- Guests no longer hit an invalid-token error when submitting a suggestion after a week. / 反馈提交修复：游客使用超过 7 天后，提交建议不再报凭证无效。

## [v0.22.0] - 2026-10-25

### Added / 新增

- Custom prompts: write translation rules per group in the settings page and scope them to specific sites; term, style and rule types. / 自定义提示词：在设置页按分组写下翻译规则，可限定只在某些网站生效；支持术语、风格、规则等类型。

### Changed / 改进

- Settings refresh: a section index that jumps to any setting and follows the scroll, segmented buttons for output language and translation style, and a dedicated Language card. / 设置页改版：新增区块导航，可一键跳到对应设置并跟随滚动高亮；输出语言、翻译风格等选项改为分段按钮，语言设置独立成卡片。
- Full-page translation starts sooner: on content-heavy pages, the wait between clicking translate and the first translated text is noticeably shorter. / 整页翻译提速：内容多的网页，点翻译后到开始出译文之间的等待明显缩短。

### Fixed / 修复

- Clicking the output language you already use now re-syncs the interface language, so the two no longer drift apart. / 语言设置修复：再次点击当前输出语言时，界面语言会重新同步，不再出现界面语言与输出语言不一致。

## [v0.21.6] - 2026-10-22

### Fixed / 修复

- The explanation now follows the text you selected instead of occasionally explaining the page title. / 划词解释修复：解释内容严格对应你划选的文字，不再偶尔解释成网页标题。
- On a double- or triple-click the dot stays at the selection's top-left corner, and it no longer flashes during a drag. / 划词浮标修复：双击、三击时浮标固定在选区左上角，框选时不再先闪一下再跳到末端。
- A paragraph that contains a link is translated as a whole instead of only its link. / 网页翻译修复：段落里带链接时整段都能翻译，不再只剩链接被翻译。
- Captions for long videos no longer fail on a timeout, and the page keeps the reason and the retry button. / 视频双语字幕修复：长视频字幕解析不再超时失败，出错时保留原因与重试按钮。

## [v0.21.5] - 2026-10-11

### Added / 新增

- Translate a whole web page from the right-click menu, without opening the toolbar first. / 网页翻译新增右键入口：在页面上右键选择「网页翻译」即可翻译整页，不必先打开工具栏。

### Changed / 改进

- The selection dot now sits beside your selection instead of covering the text, and repeated clicks are no longer read as a drag. / 划词浮标位置优化：浮标落在选区附近、不再遮挡文字，连续点击也不会被误判成拖动。

### Fixed / 修复

- Paragraphs inside clipped containers (some documentation sites and galleries) are no longer left untranslated. / 网页翻译修复：被裁剪容器内的整段文字不再停留在原文。
- A translation no longer picks up fragments of the source text when it is written back. / 对照翻译修复：译文回填时不再把原文片段漏进译文。
- Signing in with Google from the popup no longer breaks when the popup closes. / Google 登录修复：从工具栏弹窗发起的登录不再中断。
- Requests made with a favorite model now use the base URL saved with that model. / 常用模型修复：使用常用模型时会带上它自己保存的地址。
- A failed upstream request now reports a readable one-line explanation. / 报错更好读：上游请求失败时给出一行可读的错误说明。

## [v0.21.2] - 2026-09-20

### Fixed / 修复

- Full-page translation fix: body paragraphs on some documentation sites are no longer left untranslated — the whole paragraph is translated now. / 网页翻译修复：部分文档网站的正文段落不再漏译，现在整段正常翻译。
- Replace display mode fix: when a translation fails or is interrupted, the page goes back to the original text instead of keeping a half-written one. / 替换显示模式修复：译文生成失败或中断时恢复原文，不再留下半截译文。

## [v0.21.1] - 2026-09-19

### Fixed / 修复

- Auto-translate on sites that load content as you browse (like Reddit): text that appears a moment after you move between pages is no longer skipped and gets translated. / 自动翻译修复：在 Reddit 等边浏览边加载内容的网站上，站内跳转后稍晚出现的正文不再被漏掉，会自动补译。
- Clicking a link inside an already translated X/Twitter post no longer drops that post's translation. / X/Twitter 修复：点击已翻译推文正文里的链接，不再丢掉这条推文的译文。
- Free-tier model fix: turning thinking off no longer returns reasoning text, so image recognition and explanations respond faster. / 免费档模型修复：关闭思考后不再返回思考内容，识图与解释的响应更快。

## [v0.21.0] - 2026-09-13

### Added / 新增

- Translation styles for web page translation and video subtitles separately — Standard, Idiomatic Chinese, LinkedIn Speak, Formal, Casual or Classical Chinese — so the model rewrites the register instead of translating literally; Chinese output uses Idiomatic Chinese by default. / 翻译风格：网页翻译与视频字幕可分别选择标准直译 / 地道中文 / LinkedIn 黑话 / 正式书面 / 口语随意 / 古文，模型会改写译文语气而不只是逐字直译；中文输出默认使用「地道中文」。
- An "Off" option for the selection trigger, so selecting text no longer pops up the pink-purple dot; Ctrl+E still explains the current selection. / 划词触发方式新增「关闭」选项：选中文字不再弹出粉紫色小圆点，Ctrl+E 仍可解释选中文本。
- Per-site auto-translate: after browsing several pages on a site, one click makes it translate automatically. The prompt appears at most three times, and "Don't ask again" turns it off for good. / 站点自动翻译：同一网站浏览多个页面后可一键设为自动翻译，询问最多出现 3 次，也可一键「以后不再提醒」。

### Improved / 改进

- The translation filter switches now really work: turning off the CSS blacklist stops every hidden filter, and the header, footer and sidebar rules are separate switches. / 翻译过滤开关真正生效：关闭 CSS 黑名单后不再残留隐藏过滤，页眉、页脚、侧边栏规则改为各自独立的开关。

## [v0.20.0] - 2026-09-11

### Added / 新增

- Google quick sign-in from the settings page or the popup; accounts with the same email are linked automatically, with your Google name and picture shown after sign-in. / Google 快捷登录：设置页与扩展弹窗可直接用 Google 账号登录，同邮箱账号自动关联，登录后显示姓名与头像。

### Improved / 改进

- The DeepSeek provider now defaults to V4.1 Flash with native image understanding. / DeepSeek 提供商默认模型升级为 V4.1 Flash（原生支持图片理解）。
- Automatic incremental translation on long feed pages like Reddit. / Reddit 等长信息流页面支持自动增量翻译。

### Fixed / 修复

- Shorter selections ending in a period are still explained as terms, and X/Twitter-style post bodies are no longer mistaken for code. / 划词解释修复：以句号结尾的短词条仍按词语解释，X/Twitter 等页面正文不再被误判为代码。
- Images already in your output language no longer show a duplicate translation column. / 图片识别修复：原文与输出语言相同的图片不再显示重复的译文列。
- Expanding a long source text in the panel now scrolls, so the collapse button and the explanation stay reachable. / 面板修复：展开较长的原文后可正常滚动，折叠按钮与解释内容不再被挤走。

## [v0.19.0] - 2026-09-06

### Added / 新增

- Longer-lasting sign-in: stay signed in with automatic recovery after network hiccups, no frequent re-logins. / 登录状态更持久：长期保持在线，网络波动后自动恢复，无需频繁重新登录。

### Improved / 改进

- Zhipu AI default model updated to GLM-5.3-Flash, with image understanding support. / 智谱 AI 默认模型更新为 GLM-5.3-Flash，并支持图片理解。
- Faster image recognition: deep thinking is now off by default for image recognition, so results arrive noticeably sooner. / 图片识别提速：识图默认关闭深度思考，等待时间明显缩短。
- Full-page translation improvements: supports more page layouts, skips banners and fixed chrome, and fixes duplicate link translations and leftover blank lines. / 整页翻译体验提升：适配更多网页排版、自动跳过横幅导航等固定内容，并修复链接译文重复与多余空行。
- Faster extension UI loading. / 扩展界面加载更快。

## [v0.18.3] - 2026-09-03

### Improved / 改进

- Smarter explanations: words, sentences, headings and code are told apart more accurately, so explanations match your selection. / 划词解释更智能：更准确区分词语、句子、标题与代码，解释更贴合所选内容。

### Fixed / 修复

- Selecting a single word inside a heading now explains it as a term instead of the whole heading. / 选中标题中的个别词语时，改为按词语给出术语解释，不再误当整段标题。

## [v0.18.2] - 2026-08-30

### Improved / 改进

- Web page translation is faster: concurrent requests are planned more evenly, so long pages finish noticeably sooner. / 网页翻译提速：并发请求分配更均衡，长网页的翻译等待时间明显缩短。

## [v0.18.1] - 2026-08-28

### Added / 新增

- Customize your subtitle style: background opacity is freely adjustable (0% for a fully blank background), with bold text and text outline toggles, all grouped in a new "Subtitle style" submenu. / 字幕样式自定义：AI 字幕设置新增「字幕样式」二级菜单，背景不透明度可自由调整（调至 0% 即完全无背景），并支持字体加粗与文字描边。

### Improved / 改进

- Subtitle position is now a global preference shared across all sites; existing per-site settings migrate automatically. / 字幕位置改为全局生效，所有网站共享同一偏好，旧版按站点保存的设置自动迁移。

## [v0.18.0] - 2026-08-23

### Added / 新增

- Export and download YouTube bilingual subtitles: missing translations are filled in with one click while progress is shown live, as dual-language SRT files or a plain-text transcript. / YouTube 双语字幕支持导出下载：一键补翻并实时显示进度，可下载双语对照的 SRT 字幕文件或纯文本文稿。
- The extension now shows a one-time update notice after each update, with a link to the website changelog; future notices can be turned off. / 新增版本更新提示，扩展更新后自动展示本次更新内容，可一键查看官网更新日志，也能关闭后续提醒。
- Added a DeepSeek vision model that can read images, with a refreshed model lineup. / 新增 DeepSeek 视觉模型，可识图；模型列表已按官方最新调整刷新。

### Improved / 改进

- Full-page translation now skips hidden menus and skip links, so results stay clean. / 整页翻译自动跳过隐藏菜单和页面跳转链接，翻译结果更干净。
- Translation backgrounds now align to the left edge; the colored strip is gone. / 设置译文背景色后，译文文字贴左对齐，不再出现左侧色条。
- Clicking translated text no longer triggers accidental navigation; inverted results on some pages are fixed. / 整页翻译译文不再被包进页面链接里，点击译文不会误触跳转；修复部分页面译文倒置显示。

### Fixed / 修复

- Translation reliability improved: missed items are auto-filled, interrupted batches retry and refund quota, and error messages are more accurate. / 翻译可靠性提升：漏译自动补译、中断自动重试并退还配额，错误提示更准确。

## [v0.16.1] - 2026-07-26

### Fixed / 修复

- Bilingual Translation and YouTube Bilingual Subtitles now show clearer error messages in your output language. / 对照翻译和 YouTube 双语字幕的错误提示会随输出语言显示，提示更清晰易懂。
- When the daily request limit is reached, next steps are tailored to your account status. / 用完每日额度时，会根据账号状态提供更合适的下一步操作。
- Bilingual Translation no longer briefly shows streamed content identical to the original. / 对照翻译不再短暂显示与原文相同的流式内容，阅读更连贯。
- YouTube Bilingual Subtitles stop retrying after the daily request limit is reached, avoiding repeated notices. / YouTube 双语字幕在每日额度用完后会停止重复请求，避免反复弹出提示。

## [v0.16.0] - 2026-07-23

### Added / 新增

- Bilingual Translation now processes long pages in parallel. / 对照翻译会自动并行处理长页面。
- YouTube Bilingual Subtitles now support Shorts and embedded players. / YouTube 双语字幕现已支持 Shorts 和嵌入式播放器。
- Image Recognition now supports the free MiMo Vision model and auto-configures vision-capable selections. / 图片识别支持免费 MiMo Vision 模型，并在选择支持图片理解的模型时自动完成配置。
- Image Recognition explanations now separate long source text from the explanation, with side-by-side source and translation columns. / 图片识别解释不再重复堆叠长篇原文，原文与译文支持左右对照显示。
- Select AI branding and extension icons have been refreshed for clearer display at small sizes. / 解语品牌 Logo 与扩展图标完成更新，小尺寸场景显示更清晰。
- Selection Explain floating button and settings interactions are smoother and easier to control. / 划词解释的浮动按钮和设置交互更顺畅，拖动、展开与收起更容易控制。

### Improved / 改进

- Bilingual Translation now uses model-specific output limits for more reliable long results. / 对照翻译按模型使用独立输出上限，长内容结果更稳定。
- YouTube Bilingual Subtitles keep the correct font size in windowed playback. / YouTube 双语字幕在窗口化播放时保持正确字号。
- The website About page and product introduction have been refreshed. / 官网 About 页面与产品介绍内容完成更新。

## [v0.15.5] - 2026-07-14

### Improved / 改进

- YouTube subtitles now load and display more reliably, with less flicker during playback and switching. / 提升 YouTube 字幕加载与显示稳定性，减少播放和切换字幕时的闪烁。
- Added a Microsoft Edge Add-ons store entry to the installation guide. / 安装指南新增 Microsoft Edge Add-ons 商店入口。

## [v0.15.2] - 2026-07-09

### Added / 新增

- Added a bilingual translation shortcut to the extension popup. / 弹窗新增对照翻译快捷入口。
- Added a Firefox Add-ons installation entry to the website. / 官网新增 Firefox Add-ons 商店安装入口。

### Improved / 改进

- DeepSeek requests now use the official API for improved reliability. / DeepSeek 请求改用官方 API，提升稳定性。

### Fixed / 修复

- Fixed duplicate content in bilingual translation results. / 修复对照翻译结果中出现重复内容的问题。
- Fixed permission validation for DeepSeek Pro models. / 修复 DeepSeek Pro 模型权限校验问题。

## [v0.15.1] - 2026-07-04

### Added / 新增

- Added per-provider API concurrency settings. / 新增按 AI 提供商配置的 API 并发数量设置。
- Added replacement translation mode alongside bilingual translation. / 翻译新增替换原文模式，并保留对照翻译模式。

### Fixed / 修复

- Fixed an unrelated layout filter appearing in selection explanation settings. / 修复划词解释设置中误显示布局过滤器的问题。
- Hid API concurrency settings where they do not apply to the built-in free provider. / 免费内置 AI 不再显示不适用的 API 并发数量设置。

[v0.16.0]: https://github.com/EndlessGr1ef/select_ai/releases/tag/v0.16.0
[v0.16.1]: https://github.com/EndlessGr1ef/select_ai/releases/tag/v0.16.1
[v0.15.5]: https://github.com/EndlessGr1ef/select_ai/releases/tag/v0.15.5
[v0.15.2]: https://github.com/EndlessGr1ef/select_ai/releases/tag/v0.15.2
[v0.15.1]: https://github.com/EndlessGr1ef/select_ai/releases/tag/v0.15.1
