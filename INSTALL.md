# Install and use in every AI agent

This skill is one folder with a `SKILL.md` file (the open Agent Skills format). Put the folder where your agent looks for skills, restart the agent, and ask for a language switcher.

Repo URL used below: `https://github.com/phonenyinge-art/google-translate-web-js`

> Paths and features change between agent versions (checked 2026-12-29). If a path below does not work, check your agent's docs for "skills".

## Quick table
| Agent | Personal (all projects) | One project only |
|---|---|---|
| Claude Code (CLI, desktop, IDE) | `~/.claude/skills/google-translate-web-js/` | `.claude/skills/google-translate-web-js/` |
| Claude.ai / Claude desktop chat | Upload the zip (see below) | (none) |
| OpenAI Codex (CLI, IDE, app) | `~/.codex/skills/google-translate-web-js/` | `.agents/skills/` (some versions: `.codex/skills/`) |
| GitHub Copilot (VS Code, Visual Studio, JetBrains, CLI, cloud agent) | `~/.copilot/skills/google-translate-web-js/` | `.github/skills/google-translate-web-js/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` (older: `~/.gemini/antigravity/skills/`) | `.agents/skills/` (older: `.agent/skills/`) |
| Cursor | Reads `~/.claude/skills/` and `~/.codex/skills/` | `.cursor/skills/` or `.agents/skills/` |
| Agents without skills (ChatGPT web, Windsurf, Cline, Aider, others) | Attach or reference `SKILL.md` (see the end) | |

Tip: `~/.agents/skills/` is a shared location that several agents read (Gemini CLI, Antigravity workspaces, Cursor, VS Code Copilot). Install there once and link it into the others.

## Install commands
`~` means your home folder: `C:\Users\<you>` on Windows, `/Users/<you>` on macOS, `/home/<you>` on Linux. You need [git](https://git-scm.com/).

### Claude Code
macOS / Linux:
```bash
git clone https://github.com/phonenyinge-art/google-translate-web-js ~/.claude/skills/google-translate-web-js
```
Windows (PowerShell):
```powershell
git clone https://github.com/phonenyinge-art/google-translate-web-js "$HOME\.claude\skills\google-translate-web-js"
```
For one project only, clone into `<project>/.claude/skills/google-translate-web-js` instead. Restart Claude Code. It uses the skill on its own when you ask for a translator, or you can type `/google-translate-web-js`.

### Claude.ai and the Claude desktop chat
1. Get a zip whose top level is a folder named exactly `google-translate-web-js` with `SKILL.md` inside it. Claude rejects a zip with `SKILL.md` at the root or a folder name that does not match the skill name.
   - Easiest: download `google-translate-web-js.zip` from the [latest release](https://github.com/phonenyinge-art/google-translate-web-js/releases/latest). It already has this layout.
   - With git: clone the repo, then inside it run `git archive --prefix=google-translate-web-js/ -o google-translate-web-js.zip HEAD`
   - Without git: on GitHub click **Code > Download ZIP**, unzip it, rename the folder `google-translate-web-js-main` to `google-translate-web-js`, and zip that folder again.
2. In Claude, open **Customize > Skills** (older layout: **Settings > Capabilities**). Code execution / "Create and edit files" must be on.
3. Click **+ > Create skill > Upload a skill** and choose the zip.
4. Turn the skill on. Uploaded skills are private to your account.

### OpenAI Codex
macOS / Linux:
```bash
git clone https://github.com/phonenyinge-art/google-translate-web-js ~/.codex/skills/google-translate-web-js
```
Windows (PowerShell):
```powershell
git clone https://github.com/phonenyinge-art/google-translate-web-js "$HOME\.codex\skills\google-translate-web-js"
```
Restart Codex. Newer Codex versions may not show skill descriptions to the model by default, so name the skill in your request: "Use the google-translate-web-js skill to ...".

### GitHub Copilot
Personal, macOS / Linux:
```bash
git clone https://github.com/phonenyinge-art/google-translate-web-js ~/.copilot/skills/google-translate-web-js
```
Personal, Windows (PowerShell):
```powershell
git clone https://github.com/phonenyinge-art/google-translate-web-js "$HOME\.copilot\skills\google-translate-web-js"
```
For a repository (shared with your team and the Copilot cloud agent), copy the folder to `.github/skills/google-translate-web-js/` and commit it. Use Copilot in **agent mode**: it picks the skill when your request matches.

### Gemini CLI
macOS / Linux:
```bash
git clone https://github.com/phonenyinge-art/google-translate-web-js ~/.gemini/skills/google-translate-web-js
```
Windows (PowerShell):
```powershell
git clone https://github.com/phonenyinge-art/google-translate-web-js "$HOME\.gemini\skills\google-translate-web-js"
```
Restart Gemini CLI. It may ask permission before it activates the skill.

### Google Antigravity
Global, macOS / Linux:
```bash
git clone https://github.com/phonenyinge-art/google-translate-web-js ~/.gemini/config/skills/google-translate-web-js
```
Global, Windows (PowerShell):
```powershell
git clone https://github.com/phonenyinge-art/google-translate-web-js "$HOME\.gemini\config\skills\google-translate-web-js"
```
For one workspace, clone into `<workspace>/.agents/skills/google-translate-web-js`. If the agent does not notice a global skill, use the older global path `~/.gemini/antigravity/skills/`, or give it the full path to `SKILL.md` in your request.

### Cursor
Cursor also reads `~/.claude/skills/` and `~/.codex/skills/`, so an install for Claude Code or Codex already works. Otherwise clone into `.cursor/skills/google-translate-web-js` in your project. Type `/` in Agent chat to run it by name.

### One copy for many agents
Clone once, then link the folder into each agent's skills folder, so one `git pull` updates them all.

macOS / Linux:
```bash
git clone https://github.com/phonenyinge-art/google-translate-web-js ~/skills/google-translate-web-js
for d in ~/.claude/skills ~/.codex/skills ~/.copilot/skills ~/.agents/skills; do
  mkdir -p "$d" && ln -s ~/skills/google-translate-web-js "$d/google-translate-web-js"
done
```
Windows (PowerShell; junctions need no admin rights):
```powershell
git clone https://github.com/phonenyinge-art/google-translate-web-js "$HOME\skills\google-translate-web-js"
foreach ($d in "$HOME\.claude\skills","$HOME\.codex\skills","$HOME\.copilot\skills","$HOME\.agents\skills") {
  New-Item -ItemType Directory -Force $d | Out-Null
  New-Item -ItemType Junction -Path "$d\google-translate-web-js" -Target "$HOME\skills\google-translate-web-js" | Out-Null
}
```

### Agents without skills support
- **ChatGPT (web or desktop chat), or any chat AI:** attach `SKILL.md` to the chat (or add it to a Project's files) and say: "Follow the attached SKILL.md to add a language switcher to my site."
- **Windsurf, Cline, Aider and other coding agents:** copy `SKILL.md` into the project (for example `docs/google-translate-web-js.md`) and add one line to the agent's rules file (`AGENTS.md`, `.windsurfrules`, `.clinerules`, `CONVENTIONS.md`): "For website or app translation widgets, follow docs/google-translate-web-js.md."

## Update
```bash
git -C ~/.claude/skills/google-translate-web-js pull
```
Use the folder you cloned into. For Claude.ai, download the newest release zip (or build it again) and upload it.

## How to use it
Once installed, ask in plain words. Examples:
- "Add a language switcher with English, Thai and Burmese buttons to index.html. Hide Google's toolbar."
- "Add the free Google Translate widget to my Next.js app layout and fix the removeChild crash."
- "My Electron app shows an HTML page. Add a language toggle that remembers the choice."
- "Add Burmese/English translation to my Android WebView app (APK)."
- "ကျွန်တော့် website မှာ English / မြန်မာ ဘာသာပြောင်းခလုတ် ထည့်ပေးပါ။"

The agent should then follow the skill's verification checklist (switch languages, reload, reset, phone width). Ask it for the results.

## Safety
Read `SKILL.md` before installing any skill from the internet, this one included. This skill is plain Markdown and HTML, with no scripts to run.
