<h1 align="center">
  <img src="./logo.svg" width="40" height="40" alt="Select AI logo" />
  Select AI (解语)
</h1>

<p align="center">
  <strong>Select it. Understand it in context.</strong><br/>
  Explain what stopped you on a webpage, in a video subtitle, or inside an image — not just an isolated dictionary entry.
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/select-ai-%C2%B7-ai-powered-te/gpcblkadkhgkojljemcaiboceghpjcgi"><img src="https://img.shields.io/badge/Chrome-Web_Store-db2777?style=flat-square&logo=google-chrome&logoColor=white" alt="Chrome Web Store" /></a>
  <a href="https://microsoftedge.microsoft.com/addons/detail/select-ai-explain-tra/ihmkejknobkglabjodamfigdhafohcde"><img src="https://img.shields.io/badge/Edge-Add--ons-1a1718?style=flat-square&logo=microsoftedge&logoColor=white" alt="Edge Add-ons" /></a>
  <a href="https://addons.mozilla.org/en-US/firefox/addon/select-ai-explain-translate/"><img src="https://img.shields.io/badge/Firefox-Add--ons-1a1718?style=flat-square&logo=firefox&logoColor=white" alt="Firefox Add-ons" /></a>
  <a href="https://select-ai.cn"><img src="https://img.shields.io/badge/Website-select--ai.cn-1a1718?style=flat-square&logo=google-chrome&logoColor=white" alt="Website select-ai.cn" /></a>
  <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/version-v1.0.0-db2777?style=flat-square" alt="Version v1.0.0" /></a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/select-ai-%C2%B7-ai-powered-te/gpcblkadkhgkojljemcaiboceghpjcgi"><strong>Install for Chrome</strong></a> ·
  <a href="https://microsoftedge.microsoft.com/addons/detail/select-ai-explain-tra/ihmkejknobkglabjodamfigdhafohcde">Edge</a> ·
  <a href="https://addons.mozilla.org/en-US/firefox/addon/select-ai-explain-translate/">Firefox</a> ·
  <a href="https://select-ai.cn/install">Install guide</a> ·
  <a href="https://github.com/EndlessGr1ef/select_ai/releases/latest">Manual package</a>
  <br/>
  <sub><a href="./README.zh-CN.md">简体中文</a> · English</sub>
</p>

<p align="center">
  <img src="./assets/demo/selection-explain.webp" alt="Select AI selection explanation with structured context-aware sections" width="100%" />
</p>

<p align="center">
  <sub>Selection explanation: reads the surrounding context first, then explains the selected text in sections that fit the scene. Explained text keeps a mark you can click to reopen the answer.</sub>
</p>

## Why Select AI

- **Context-aware explanation, not mechanical translation.** Select a phrase, heading, code snippet, or sentence. Select AI reads the nearby page content, identifies the scene, and explains what it means in that passage with a matching structure. Explained text keeps a mark — click it to reopen the answer without waiting for the model again.
- **Restrained and ready out of the box.** Built-in free AI works after install with no signup or API key; bring your own provider if you prefer. v0.24.0 rebuilt the settings page so model access, language, selection, and voice settings live in one clean place.
- **One extension across reading scenarios.** Selection explanations, full-page Bilingual / Replace translation (v0.24.0 also covers YouTube comment bodies), YouTube bilingual subtitles, Japanese kana ruby, and image / screenshot understanding all happen on the page you are already reading.
- **A fuller set of languages.** Both the interface and output support 11 languages: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Spanish, French, German, Portuguese (Brazil), Russian and Arabic (RTL for the interface).

## New in v1.0.0

- **Steadier subtitle export**: exports reuse translations cached during playback, and toggling Merge sentences resets the export state cleanly.
- **Settings layout and accessibility refresh**: consistent column width and headings, tidier narrow-screen and RTL wrapping, inline save status with retry, keyboard model reordering, and more accurate speaking-rate validation.
- **Lighter subtitle failure prompts**: a compact bottom-right status pill auto-hides after about 3 seconds, and the diagnostic-log copy button is removed.

## New in v0.25.4

- **Bilibili video AI Summary**: on Bilibili video pages, once the video's native captions load, an AI Summary capsule appears at the player's top right — one click gives a TL;DR, importance-ranked highlights and key terms, and it hides automatically when no captions are available.
- **Follow-up selection inside panels**: select unfamiliar text inside the AI Summary panel or an image recognition result to ask a follow-up explanation; closing the follow-up returns to the original panel unchanged.
- **Fullscreen & streaming polish**: overlays stay visible across fullscreen transitions and new selection dots pause while an answer is generating.
- **Kimi adds kimi-k3.2-flash**: 1M context, usable for both chat and image recognition; kimi-k3.1-pro remains the default.

## New in v0.25.3

- **New YouTube video AI Summary: click the top-right video button to grasp the video in 20 seconds** — built on the video's native captions. Once native captions finish loading, tap the sparkle capsule for a TL;DR, 3–6 highlights ranked by importance and key terms. The panel adapts to wide screens, drags freely, resizes and remembers its size, maximizes / goes fullscreen, and copies everything in one click.
- **11 interface languages**: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Spanish, French, German, Portuguese (Brazil), Russian and Arabic — with right-to-left (RTL) layout for Arabic and unified interface copy.
- **YouTube native captions fixed**: resolves native caption parsing failures and retry deadlocks so subtitles load reliably.
- **Cleaner UI**: the screenshot selection no longer shows a pixel-size badge, and the right-click menu is slimmed to a single Screenshot Recognition item.
- **Settings live previews & subtitle upgrades**: collapsible live selection/translation previews; YouTube/X subtitles default to Idiomatic Chinese for Simplified Chinese output; YouTube adds Merge sentences, progressive source highlighting and tidier plain-text export.

## New in v0.25.0

<p align="center">
  <img src="./assets/demo/input-translate.webp" alt="Input-box translation: select text, hover the blue dot to replace in place with one-click undo" width="100%" /><br/>
  <sub><strong>Input-box translation (blue dot)</strong>: Select text inside inputs, text areas, or rich-text editors (including Confluence and Slack / Teams web, plus same-origin / <code>srcdoc</code> iframes). Hover (default) or click the blue dot to replace it in place with the translation — or polish same-language text — with one-click undo and copy fallback.</sub>
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/plain-explain.webp" alt="Plain explanation mode compared with classic structured explanation" width="100%" /><br/>
      <sub><strong>Plain explanations (说人话)</strong>: One-click toggle beside the first heading switches from structured breakdown to a direct takeaway.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/idiomatic-chinese.webp" alt="Idiomatic Chinese full-page translation compared with standard literal translation" width="100%" /><br/>
      <sub><strong>Idiomatic Chinese (地道中文)</strong>: Default for Simplified Chinese webpage translation — trims translationese and long nested modifiers while keeping meaning intact.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/x-video-subtitles.webp" alt="X (Twitter) video bilingual subtitles" width="75%" /><br/>
      <sub><strong>X (Twitter) video bilingual subtitles</strong>: Reuses native caption tracks inside the player, with bilingual SRT and plain-text export.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/image-recognition-table.webp" alt="Hover image AI recognition outputting a structured comparison table" width="100%" /><br/>
      <sub><strong>Hover AI image recognition</strong>: Hover a chart or benchmark image and click recognize to get a one-line conclusion plus a clean Markdown table.</sub>
    </td>
  </tr>
</table>

## In Action

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/translation-bilingual.webp" alt="Full-page bilingual translation" width="100%" /><br/>
      <sub><strong>Full-page translation</strong>: Bilingual keeps source and translation together; Replace swaps the source. Token-aware chunking handles long content, and v0.24.0 also translates YouTube comment bodies.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/youtube-subtitles.webp" alt="YouTube bilingual subtitles" width="100%" /><br/>
      <sub><strong>YouTube bilingual subtitles</strong>: Reuses the video's existing caption track and follows playback; retries automatically while the player is not ready or an ad is playing.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/demo/image-recognition.webp" alt="Image understanding" width="100%" /><br/>
      <sub><strong>Image understanding</strong>: Right-click an image or select a screenshot region to understand charts, UIs, error messages, and text inside images.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/demo/japanese-kana.webp" alt="Japanese kana ruby" width="100%" /><br/>
      <sub><strong>Japanese kana ruby</strong>: Adds kana readings above kanji when you select Japanese text, alongside the context explanation.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>More details: <a href="https://select-ai.cn/features">Features</a> · <a href="https://select-ai.cn/help">Guide</a> · <a href="https://select-ai.cn/features/video-subtitles">Video subtitle scope</a></sub>
</p>

## Settings & Models

<p align="center">
  <img src="./assets/demo/settings-models.webp" alt="The rebuilt v0.24.0 settings page with model provider picker" width="100%" />
</p>

<p align="center">
  <sub>The rebuilt v0.24.0 settings page: model access, language, selection, and voice settings in one place. Built-in free AI needs no key; switch to your own provider whenever you like.</sub>
</p>

**Built-in free AI** (Select AI, ready out of the box)

| Provider | Default model | Other selectable models |
|:--|:--|:--|
| Select AI | DeepSeek V4.1 Flash | DeepSeek V4.1 Flash (Pro) (Pro-only; thinking off by default) |

**Bring your own API key** (providers below; the settings page has the full list)

| Provider | Default model | Other selectable models (current generation) |
|:--|:--|:--|
| DeepSeek | DeepSeek V4.1 Flash (1214) | DeepSeek V4 Pro |
| OpenAI | GPT-6 Luna | GPT-6.2 Astra / Sol, GPT-6.1 Sol / Terra, GPT-5.6, GPT-5.5 |
| Anthropic | Claude Haiku 5.5 | Claude Fable 5.2 / 5.1, Claude Opus 5.5, Claude Sonnet 5.5 |
| MiniMax | MiniMax M3.1-Flash | MiniMax M4-Highspeed, MiniMax M4, MiniMax M3 |
| Gemini | Gemini Helium | Gemini 4 Carbon, Gemini 4 Neon, Gemini 4 Hydrogen, Gemini 3.8 Flash, Gemini 3.6 Flash, and more |
| Z.ai | GLM-5.3-Flash | GLM-5.4, GLM-5.3, GLM-5.2, GLM-5.1, GLM-5, GLM-4.7-Flash |
| Kimi | Kimi K3.1 Pro | Kimi K3.1 Pro Highspeed, Kimi K3.2 Flash, Kimi K3 |
| MiMo | MiMo V2.6 Flash | MiMo V2.6 Pro Ultraspeed, MiMo V2.6 Pro |
| Custom | User-defined | OpenAI / Anthropic-compatible endpoints |

## Languages

**Interface languages (11)**: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Spanish, French, German, Portuguese (Brazil), Russian, Arabic (RTL)

**Output languages (11)**: the same 11 languages, selected in settings. The interface follows your browser language by default and can be changed manually; Arabic interface pages use right-to-left (RTL) layout.

## Install & Honest Boundaries

### Install

- Direct install: [Chrome Web Store](https://chromewebstore.google.com/detail/select-ai-%C2%B7-ai-powered-te/gpcblkadkhgkojljemcaiboceghpjcgi) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/select-ai-explain-tra/ihmkejknobkglabjodamfigdhafohcde) · [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/select-ai-explain-translate/)
- Manual install: download `select-ai.zip` from the [latest Release](https://github.com/EndlessGr1ef/select_ai/releases/latest), unzip it, then open `chrome://extensions` (or `edge://extensions`), enable Developer mode, and load the unpacked extension. On Firefox, load it temporarily from `about:debugging#/runtime/this-firefox`.
- Install guide: [select-ai.cn/install](https://select-ai.cn/install)

### Honest boundaries

- **Video bilingual subtitles only reuse a video's existing caption track** (author-uploaded or platform-generated). There is no speech recognition or transcription; videos without a usable caption track do not get generated subtitles.
- **Bilibili AI Summary only supports regular Bilibili video pages with native captions**; no AI Summary entry is shown when no captions are available.
- When the caption source language already matches the output language, the native subtitles are kept and not translated again.
- Local PDF / EPUB document translation is not supported.
- Built-in free AI has a daily limit. You can also add your own API key and pay the provider you choose. With your own key, requests go directly to that provider and the key stays in local browser storage.
- With built-in free AI, selected text is processed through Select AI's backend. See the [Privacy Policy](./PRIVACY_POLICY.md) for details.

### More capabilities

Input-box translation (select text in an input, Confluence, or Slack / Teams web editor and hover — default — or click the blue dot to translate or polish in place, with one-click undo and its own target language), Plain explanations (one-click concise answers beside the first heading), Idiomatic Chinese webpage translation (default for Simplified Chinese), thinking mode, text-to-speech, custom prompts (per-site rules), automatic site translation, and keyboard shortcuts: `Ctrl+E` explain, `Ctrl+T` translate, `Ctrl+S` screenshot recognition, `Ctrl+M` toggle Bilingual / Replace, `Esc` close the explanation panel. On macOS these map to `⌘ Command` and can be changed on the browser's extension shortcuts page.

## Reading & Community

- Website: [select-ai.cn](https://select-ai.cn)
- Features: [select-ai.cn/features](https://select-ai.cn/features)
- Guide: [select-ai.cn/help](https://select-ai.cn/help)
- Changelog: [CHANGELOG.md](./CHANGELOG.md) · [select-ai.cn/changelog](https://select-ai.cn/changelog)
- Articles: [Immersive Translate vs. Select AI: full-page translation and context-aware AI explanations compared](https://select-ai.cn/articles/immersive-translate-vs-ai-context-explanation) · [AI translation extensions vs. Google Translate: why a pure-AI approach](https://select-ai.cn/articles/why-llm-for-translation) · [Read while you understand](https://select-ai.cn/articles/about)
- Feedback: [GitHub Issues](https://github.com/EndlessGr1ef/select_ai/issues)
- Demo video: [Bilibili](https://www.bilibili.com/video/BV1hcM26qEr2/)

<p align="center">
  <strong>Community & support</strong><br/>
  <sub>A solo indie project with no ads. Scan to join a community group, or buy me a cola if it helped you.</sub>
</p>

<table align="center">
  <tr>
    <td align="center" valign="bottom">
      <img src="./assets/wechat-group-code.png" alt="Select AI WeChat community group QR code" height="180" /><br/>
      <sub>WeChat group</sub>
    </td>
    <td align="center" valign="bottom">
      <img src="./assets/xiaohongshu-group-code.png" alt="Select AI Xiaohongshu community group QR code" height="180" /><br/>
      <sub>Xiaohongshu group</sub>
    </td>
    <td align="center" valign="bottom">
      <img src="./assets/wechat-reward-code.png" alt="WeChat reward code" height="180" /><br/>
      <sub>Buy me a cola</sub>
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
  Built and maintained by <a href="https://github.com/EndlessGr1ef">EndlessGr1ef</a>.<br/>
  If Select AI saved you a tab switch, a star is appreciated.
</p>
