# Arinzu Code — Complete Usage Guide

Welcome to **Arinzu Code**, your on-device AI coding workbench for Android. This guide walks through setup, daily workflows, Arinzu Studio, GitHub Pages deployment, Skills, MCP, and slash commands.

---

## 1. Installation & First-Time Setup

1. Download **`Arinzu-Code-v1.0.0.apk`** from the [Latest Release](https://github.com/neloydev/arinzu-code/releases/latest).
2. Install the APK on your Android device (Android 7.0 / API 24 or higher).
3. Grant **Notifications** permission when prompted so background tasks can show live progress and notify you on completion.
4. *(Recommended for long tasks)* Open **App Info → Battery → Unrestricted** so Android does not pause background runs when the screen turns off.

---

## 2. Connecting Your AI Provider (BYOK)

Arinzu Code connects directly to your chosen provider with zero middleman markup:

1. Tap the **Menu (⋮)** → **Settings**.
2. Select a provider (**DeepSeek**, **Anthropic**, **Google Gemini**, **OpenAI**, **OpenRouter**, **Z.ai**, **Ollama**, or **Custom API**).
3. Paste one or more API keys (adding multiple keys enables automatic **rate-limit / quota key rotation**).
4. Tap the model selector in the chat bar to fetch and choose live models from your provider.

> **Security Tip:** Your API keys are saved locally on your device only (`allowBackup="false"`). Never share screenshots containing your raw keys.

---

## 3. Agent Modes

Tap the **Mode** pill in the bottom toolbar to switch modes anytime:

| Mode | Best For |
| :--- | :--- |
| **Agent** *(Default)* | Building full web apps, Android projects, editing files, running shell commands, and deploying automatically |
| **Plan** | Read-only exploration and architecture planning — reviews your workspace and proposes a plan for your approval before editing |
| **Goal** | Complex, multi-step autonomous projects with extended step budgets and structured todo tracking |
| **Chat** | Fast Q&A, explanations, and brainstorming without file/tool modifications |

---

## 4. Isolated Project Workspaces

- Every **New Chat** automatically gets its own isolated project folder named after what you are building (e.g., `portfolio_website`, `notes_app`, etc.).
- Previous projects are never overwritten or mixed into new sessions.
- Tap the **Folder icon** in the top bar to browse, preview, copy, or manage files inside your project.
- Tap the **Terminal icon** to run shell commands directly inside the active project folder.

---

## 5. Using Arinzu Studio (`/studio`)

Tap the **Studio** button in the chat toolbar (or type `/studio`):

- **If your chat input is empty**, tapping **Studio** opens the full 3-tab **Arinzu Studio** sheet:
  1. **Create Tab**:
     - **Prompt Refiner**: Enter a rough idea, choose a focus (**General**, **Web App**, **Android**, **UI Canvas**, **Design System**, **Architecture**), tap **Refine**, then **Insert** or **Run**.
     - **Studio Blueprints**: 1-tap cards for *Interactive UI Canvas*, *Brand Design System*, *Architecture Map*, *Web Site + Deploy*, *SVG Icon & Asset Pack*, and *Pro UI & Code Polish*.
  2. **Artifacts Tab**: Filter and open generated HTML canvases, design systems, SVG assets, diagrams, and reports directly in Chrome.
  3. **Automations Tab**: Schedule recurring timers, workspace folder watchers, AI review checks, or HTTP webhooks.
- **If you already typed text** in the chat input, tapping **Studio** immediately refines your draft prompt in place (long-press **Studio** to open the full sheet anytime).

---

## 6. Automatic 1-Tap GitHub Pages Deployment

Deploy static websites (`HTML/CSS/JS/SVG`) live to the web directly from your phone — no `git` binary needed:

1. Go to **Settings → GitHub Token** and save a GitHub Personal Access Token with **`repo`** scope.
2. Ask Arinzu Code to build any website (e.g., *"Build a modern portfolio website with dark mode and smooth animations"*).
3. Once files are created and self-audited, Arinzu Code automatically creates a GitHub repository, uploads all files via the GitHub API, enables GitHub Pages, and posts your live `https://<username>.github.io/<repo>/` URL right in chat.

---

## 7. Skills Manager & MCP Servers

- **Skills (`/skills`)**: Enable or disable specialized engineering rules:
  - `unslop` — Clean, human-crafted UI without AI visual clichés
  - `vibe-to-production` — Replaces stubs/dead handlers with real end-to-end logic
  - `performance-and-stability` — Eliminates leaks, jank, and main-thread stalls
  - `deep-debugger` — Root-cause debugging without guesswork
  - `security-code-auditor` — Checks for hardcoded secrets, injection, and unsafe configs
  - Import your own `SKILL.md` repos from GitHub or local folders.
- **MCP Servers (`/mcp`)**: Connect external Model Context Protocol servers to give the agent custom tools.

---

## 8. Slash Commands Reference

| Command | Action |
| :--- | :--- |
| `/studio` | Open Arinzu Studio (Prompt Refiner, Blueprints, Artifacts, Automations) |
| `/preview` | Start live local preview server (`http://127.0.0.1:<port>`) in Chrome |
| `/review` | Run a thorough code & security review of your current workspace |
| `/fix` | Automatically find and fix bugs in your project |
| `/apk` | Build and sign an Android APK from your project |
| `/arena` | Compare 2–3 AI models side-by-side |
| `/skills` | Open the Skills Manager |
| `/mcp` | Manage MCP tool servers |
| `/tasks` | View live background tasks and build logs |
| `/rewind` | Open turn-by-turn checkpoint timeline |
| `/git` | Inspect workspace status and checkpoint diffs |
| `/goal` / `/plan` | Switch directly to Goal or Plan mode |
| `/doctor` | Run API & environment health diagnostics |

---

## 9. Troubleshooting

- **Task paused when screen turned off?** Open Android **App Info → Battery → Unrestricted** for Arinzu Code and ensure Notifications are allowed.
- **Model rate-limited (429)?** Add a second API key for that provider in Settings — Arinzu Code rotates keys automatically.
- **Want to polish an existing project?** Open **Studio → Create → Pro UI & Code Polish** to automatically fix layout overlaps, raw inputs, and logic bugs.
