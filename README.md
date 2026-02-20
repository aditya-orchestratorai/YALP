# YALP — Yet Another LinkedIn Poster

A no-frills LinkedIn post and blog draft tool that runs entirely on your existing Claude subscription. No separate account, no API keys, no extra cost.

**Live:** [yalp.orchestratorai.pro](https://yalp.orchestratorai.pro)

---

## What it does

YALP helps you draft LinkedIn posts and blog content from your own sources — articles, research notes, rough ideas. You bring the material, YALP structures it into a post that doesn't read like it was written by an AI.

- **Source-grounded drafts** — every factual claim comes from your sources, not hallucinated
- **Editorial check** — flags AI writing patterns (em dashes, contrarian pivots, grandiose filler) and scores human feel 1–5
- **Fact check** — verifies claims against your sources and general knowledge, flags anything unverifiable
- **Fix loop** — applies checker feedback with a diff view, accept or revert
- **Regenerate instructions** — broader rewrites with your own direction
- **Version history** — every generate and fix is saved, restore any version
- **Blog mode** — Markdown output with headings and embedded links, WordPress-ready
- **Workspace persistence** — auto-saves between sessions (Pro+ plans), Backup/Restore for free tier

## How it works

YALP is a Claude Artifact — an interactive app that runs inside claude.ai and calls the Claude API using your own session. This means:

- No API key needed
- No cost to the creator
- Usage counts against your own Claude plan limits
- Works on all Claude plans (free, Pro, Max, Team, Enterprise)
- Opus 4.6 model requires Pro or higher

## Repo structure

```
/
├── index.html                       # Hosting page — thin wrapper with topbar and iframe embed
├── yalp-hosting-page.html           # Source copy of the hosting page
├── netlify.toml                     # Netlify deploy + headers config
├── archive/
│   ├── YALP v0.1.html              # Early iframe wrapper version
│   ├── YALP v1.0.html              # Full standalone app (complete codebase)
│   ├── linkedin-draft-tool.html     # Original draft tool
│   └── linkedin-draft-toolv2.html   # Draft tool v2
└── README.md
```

The YALP app itself lives as a published Claude Artifact. This repo hosts the wrapper page that embeds it at a stable URL, plus the `archive/` folder with the full artifact codebase history for reference.

## Updating to a new artifact version

When the artifact is updated and republished:

1. Get the new embed code from the artifact's publish modal on claude.ai
2. Update the `src` attribute in the `<iframe>` in `index.html`
3. Push to GitHub — Netlify auto-deploys in ~30 seconds
4. `yalp.orchestratorai.pro` stays the same, everyone gets the new version

## Local development

Open `index.html` directly in a browser. The iframe loads the live artifact from `claude.site` — no build step needed.

## Deployment

Hosted on [Netlify](https://netlify.com) free tier, connected to this repo. Deploys automatically on every push to `main`.

Custom domain configured via CNAME: `yalp` → Netlify app URL, managed in orchestratorai.pro DNS settings.

## Built by

[Aditya Banerjee](https://abaditya.com) · [OrchestratorAI](https://orchestratorai.pro)
