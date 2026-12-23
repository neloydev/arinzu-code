<div align="center">

<img src="media/banner.png" alt="Arinzu Code Banner" width="100%" />

<br />

<img src="media/app_icon.png" alt="Arinzu Code Logo" width="84" />

# Arinzu Code

### Autonomous AI Coding Agent, Mobile IDE & On-Device App Builder for Android

Build full-stack web apps, native Android APKs, interactive UI prototypes, and design systems directly from your phone — with **BYOK (Bring Your Own Key)** support for DeepSeek, Claude, Gemini, OpenAI, OpenRouter, and local Ollama models.

[![Latest Release](https://img.shields.io/github/v/release/neloydev/arinzu-code?style=for-the-badge&color=2F5241&label=Download%20APK)](https://github.com/neloydev/arinzu-code/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/neloydev/arinzu-code/total?style=for-the-badge&color=1F2937)](https://github.com/neloydev/arinzu-code/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%E2%80%9336)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/neloydev/arinzu-code/releases/latest)
[![Stars](https://img.shields.io/github/stars/neloydev/arinzu-code?style=for-the-badge&color=EAB308)](https://github.com/neloydev/arinzu-code/stargazers)

[**Download Latest APK (v1.0.0)**](https://github.com/neloydev/arinzu-code/releases/latest) · [**Full Usage Guide**](USAGE_GUIDE.md) · [**Security & Verification**](SECURITY.md) · [**Privacy Policy**](PRIVACY_POLICY.md)

</div>

---

## Why Arinzu Code?

Most mobile AI apps are just text chatboxes. **Arinzu Code** is a real autonomous coding workbench on Android:

- **Isolated Per-Project Workspaces** — Every new chat automatically gets its own clean project folder so projects never overwrite or leak into each other.
- **Arinzu Studio (`/studio`)** — Focus-aware **Prompt Refiner**, 1-tap **Studio Blueprints** (Interactive UI Canvas, Brand Design System, Architecture Map, SVG Assets, Pro UI & Code Polish), live **Artifacts** browser, and **Automations**.
- **1-Tap Direct GitHub Pages Deploy** — Save your GitHub token once in Settings and Arinzu Code automatically publishes static web apps (`HTML/CSS/JS`) to `https://<username>.github.io/<repo>/` via the GitHub REST API — no `git` binary required.
- **Native Android APK Builder** — Compile and sign native Java/Gradle/Kotlin/Flutter Android apps on-device or via cloud build, with a self-healing error loop.
- **Reliable Background Execution** — Android Foreground Service + WakeLock + streaming socket recovery keep long-running coding sessions alive even when you minimize the app or lock your screen.
- **Live Local Preview Server** — Preview generated HTML/CSS/JS apps, SVG graphics, and diagrams instantly in Chrome at `http://127.0.0.1:<port>`.
- **Model Context Protocol (MCP) & Skills Manager** — Connect external MCP servers (`/mcp`), enable curated engineering skills (`/skills`), or install custom `SKILL.md` packages.
- **Voice Input, Wake-Word & Multimodal Vision** — Talk to your coding agent hands-free or attach screenshots and videos for visual debugging.

---

## Supported AI Providers (BYOK — Zero Markup)

Your API keys stay **100% local on your device** and connect directly to the provider you choose:

| Provider | Protocol | Multi-Key Rotation | Thinking / Reasoning | Vision / Media |
| :--- | :--- | :---: | :---: | :---: |
| **DeepSeek** (`deepseek-chat`, `deepseek-reasoner`) | Anthropic / OpenAI | Yes | Yes | Via Vision Bridge |
| **Anthropic Claude** (`claude-sonnet`, `claude-opus`) | Anthropic | Yes | Yes | Images |
| **Google Gemini** (`gemini-2.5-pro`, `gemini-2.5-flash`) | Gemini | Yes | Yes | Images & Video |
| **OpenAI** (`gpt-4.1`, `o3`, `o4-mini`, `gpt-5`) | OpenAI | Yes | Yes | Images |
| **OpenRouter** (200+ free & frontier models) | OpenAI | Yes | Yes | Model-dependent |
| **Z.ai / GLM** | OpenAI | Yes | Yes | Model-dependent |
| **Ollama & Custom APIs** (Self-hosted / Local) | OpenAI / Anthropic | Yes | Optional | Model-dependent |

---

## Quick Start (2 Minutes)

1. **Download the Signed Release APK** from [**Releases → v1.0.0**](https://github.com/neloydev/arinzu-code/releases/latest) (`Arinzu-Code-v1.0.0.apk`).
2. *(Recommended)* **Verify the SHA-256 checksum** (see [Security & Verification](#verify-apk-integrity-sha-256)).
3. **Install** on Android 7.0+ (API 24–36, 16 KB page-size aligned for Android 15/16 devices).
4. Open **Menu → Settings**, choose your AI provider, paste your API key, and pick a model.
5. *(Optional)* Add a **GitHub Personal Access Token (`repo` scope)** in Settings to unlock automatic 1-tap GitHub Pages deployment.
6. Type what you want to build — or tap **Studio** in the toolbar to refine your idea and launch a blueprint.

> Need step-by-step instructions for every feature and slash command? Read the complete [**USAGE_GUIDE.md**](USAGE_GUIDE.md).

---

## Core Capabilities at a Glance

| Feature | How to Access | What It Does |
| :--- | :--- | :--- |
| **Agent / Plan / Goal / Chat Modes** | Mode switcher in chat bar | Switch between autonomous coding, read-only planning with approval, extended Goal execution, or pure chat |
| **Arinzu Studio** | **Studio** button or `/studio` | Refine rough ideas into specs, launch 1-tap blueprints, browse live artifacts, and schedule automations |
| **Workspace & Terminal** | Top-bar folder & terminal icons | Browse/edit project files, run shell commands, and inspect checkpoint diffs (`/git`, `/rewind`) |
| **Model Arena** | Menu → Model Arena or `/arena` | Compare 2–3 models side-by-side on the same prompt and pick the best answer |
| **Skills Manager** | Menu → Skills or `/skills` | Toggle built-in production skills (`unslop`, `vibe-to-production`, `deep-debugger`, `security-code-auditor`) or import custom GitHub skills |
| **MCP Servers** | Menu → MCP or `/mcp` | Connect HTTP/SSE Model Context Protocol tool servers |
| **Direct GitHub Pages Deploy** | Automatic after static web builds | Creates repo, uploads files, enables GitHub Pages, and returns your live URL |

---

## Verify APK Integrity (SHA-256)

To ensure your APK has not been modified or tampered with, verify its SHA-256 checksum against the official release hash:

```bash
sha256sum Arinzu-Code-v1.0.0.apk
```

Expected `v1.0.0` SHA-256:
```text
04ba40d8c3993f8b21bdb3236d3908c06e7cda73fc4a58548c0f1cebabbf9611
```

---

## Security & Privacy Highlights

- **Release-Only Repository**: This repository distributes verified signed release APKs and documentation only — no private source code, signing keystores, or server secrets are exposed.
- **Hardened Release Build**: Compiled with Android 16 (API 36), 16 KB page-size alignment, R8 code shrinking & obfuscation, and stripped debug logs.
- **Local-First Keys**: Your AI API keys and GitHub tokens are stored only on your device (`android:allowBackup="false"`).
- **HTTPS-Only Network Policy**: Cleartext HTTP is blocked globally except `127.0.0.1` / `localhost` for your local live preview server.

See [SECURITY.md](SECURITY.md) and [PRIVACY_POLICY.md](PRIVACY_POLICY.md) for full details.

---

## Community & Support

- **Developer:** Neloy Chandra Deb — **Aura Vibes**
- **Telegram Channel:** [@aura_vibes_itachi](https://t.me/aura_vibes_itachi)
- **Community:** [Team Developer Force BD](https://t.me/TeamDeveloperForceBD)
- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/neloydev/arinzu-code/issues)

If **Arinzu Code** helps you build faster on Android, please **Star this repository** to support future releases!
