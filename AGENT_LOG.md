# Agent Log: google-translate-web-js skill

## 2026-12-29 (+07) | Claude Code, Claude Opus 5.5 | Install guide for all AI agents + release v1.0.0
- Asked: add complete usage/install instructions for all AI agents; also publish a GitHub release.
- Done: INSTALL.md (Claude Code, Claude.ai zip upload, Codex, Copilot, Gemini CLI, Antigravity, Cursor, one copy linked into many agents, ChatGPT/Windsurf/Cline/Aider fallback, update, example requests); README Install section points to it (commit 9f4ea61). Release v1.0.0 created with google-translate-web-js.zip (git archive of 9f4ea61).
- Verified: agent skill paths checked against current vendor docs by web search on 2026-12-29; all 6 PowerShell blocks in INSTALL.md parse; zip has google-translate-web-js/SKILL.md; the releases/latest page and zip download links resolve (zip download HTTP 200). Install commands were not run in each agent.
- Open: agent paths change between versions, so re-check if a user reports one not working. React, WordPress, Tauri, Capacitor, iOS and full CSP are still untested.

## 2026-12-29 (+07) | Claude Code, Claude Opus 5.5 | Record Electron and APK test results
- Asked: owner reports the skill works in their Electron app and Android APK.
- Done: SKILL.md section E status and "Tested facts", README Status, CODE_INDEX row updated to say Electron and APK web view work (owner-reported).
- Verified: owner's own test; not re-run by the agent, wrapper settings used were not recorded.
- Open: React, WordPress, Tauri/WebView2, Capacitor/Cordova, iOS and full CSP still untested.

## 2026-12-29 (+07) | Claude Code, Claude Opus 5.5 | Publish skill as a public repo
- Asked: put the skill in a public repo so anyone can use it.
- Done: made the examples generic (no business or organisation names, no local paths); added README.md, LICENSE (MIT), .gitignore; public GitHub repo google-translate-web-js created and pushed.
- Verified: grep for local paths, user names and business names finds nothing; examples/translate-buttons.html equals SKILL.md section B.
- Open: React, WordPress, app-wrapper and CSP sections still untested.

## 2026-12-29 (+07) | Claude Code, Claude Opus 5.5 | Refine and install google_translate_web_js skill
- Asked: refine the owner's skill file (from Downloads) so it also covers Electron, .exe and .apk apps; then install it with junctions.
- Done: SKILL.md (refined skill) and examples/translate-buttons.html (tested section B page). Junctions to this folder from ~/.claude/skills, ~/.agents/skills, ~/.codex/skills, ~/.copilot/skills. Row added to the owner's local code index. Source and backup stay in the owner's Downloads folder.
- Verified: sections A and B (code copied from SKILL.md) tested in Chromium on localhost: th, th->my, reload keeps the language, localStorage re-applies it after the cookie is lost, en resets, 375px width, unreachable script leaves the page usable. Each junction resolves to SKILL.md.
- Open: sections C (React), D (WordPress), E (Electron/Tauri/APK/iOS) and F (CSP) not tested; record results in SKILL.md "Tested facts" when they are.
