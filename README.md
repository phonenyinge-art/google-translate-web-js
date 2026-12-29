# google-translate-web-js

An AI agent skill (Claude Code, Codex, Copilot, Antigravity and other agents that read `SKILL.md`) for adding a **free language switcher with no API key** to any HTML screen, using Google's Website Translator script.

It covers:
- the basic Google dropdown
- your own language buttons, with Google's toolbar hidden, the choice remembered (cookie + `localStorage`) and a reset to the original language
- protecting text from translation (`translate="no"`, `notranslate`)
- React / Next.js (including the `removeChild` crash), WordPress
- HTML apps in Electron, Tauri / WebView2 (.exe), Android WebView / Capacitor (.apk) and iOS web views
- the CSP hosts to allow, privacy limits, Burmese/Thai notes and a test checklist

## Install
**Full guide for every agent: [INSTALL.md](INSTALL.md)**: Claude Code, Claude.ai, OpenAI Codex, GitHub Copilot, Gemini CLI, Google Antigravity, Cursor, plus ChatGPT, Windsurf, Cline and Aider. It has Windows and macOS/Linux commands and example requests.

Quickest (Claude Code):
```bash
git clone https://github.com/phonenyinge-art/google-translate-web-js ~/.claude/skills/google-translate-web-js
```
Claude.ai: download `google-translate-web-js.zip` from [Releases](https://github.com/phonenyinge-art/google-translate-web-js/releases/latest) and upload it under **Customize > Skills** (steps in [INSTALL.md](INSTALL.md#claudeai-and-the-claude-desktop-chat)).

Want to see it first? Open [`examples/translate-buttons.html`](examples/translate-buttons.html) in a browser (serve it over `http://`, not `file://`).

## Status
Sections A (dropdown) and B (own buttons) were tested in Chromium on 2026-12-29, and the widget was reported working in an Electron app and an Android APK web view. The React, WordPress, Tauri, Capacitor, iOS and full-CSP parts are written from platform documentation and are **not yet tested**: see "Tested facts" at the end of `SKILL.md`.

Google no longer officially supports this widget for new sites. It still works, but may change or stop without warning. It gives no SEO benefit, needs internet, and sends page text to Google. Do not use it on pages with personal data.

## License
MIT. Not affiliated with Google. "Google Translate" is a trademark of Google LLC.
