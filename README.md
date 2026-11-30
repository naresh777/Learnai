# Learnai Academy

A personal AI learning academy that replaces a paid course: 20 weeks, 100 one-hour sessions (5 a week), about 30% theory and 70% hands-on. It runs from the history of AI through big data, machine learning, deep learning, LLMs and RAG to agentic AI (MCP, multi-agent systems, evals, security, deployment), seen through an Azure architect's eyes.

The whole site is one static file, `site/index.html`. No build step.

## What's inside

- **Today view**: route map of the 8 phases, next session, streak, and a planned-vs-actual pace chart.
- **Syllabus**: all 100 sessions with a weekly build project each. Pick a career path to highlight its focus weeks.
- **Career paths**: AI Solutions Architect (Azure), AI Agent Engineer, Forward Deployed Engineer, AI Platform / LLMOps Engineer, AI Governance & Security.
- **Lessons** (Week 1 built so far): concept, animated diagram, slide deck, interactive demo, step-by-step lab with copyable code, quiz, notes, and video/reading links.

When opened as a Claude artifact, the page also has a live AI tutor, spoken narration, and progress synced to your Claude account. When hosted anywhere else, those three features hide themselves and progress is kept in your browser's local storage.

## Run locally

Open `site/index.html` in a browser, or:

```bash
cd site && python3 -m http.server 8000
```

## Deploy

### GitHub Pages (workflow included)

1. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
2. Merge to `main`. The workflow in `.github/workflows/pages.yml` publishes `site/`.

Note: GitHub Pages on a private repo needs a paid GitHub plan.

### Azure Static Web Apps (free tier)

`site/staticwebapp.config.json` is included. Either connect the repo in the Azure portal (app location `site`, no build, output location blank), or deploy from your machine:

```bash
npm install -g @azure/static-web-apps-cli
swa deploy ./site --env production --deployment-token <token from the portal>
```

## Adding lessons

Lessons live in the `LESSONS` object in `site/index.html`, keyed `w<week>-d<day>`. Lab code sits in `<script type="text/plain" id="code-...">` blocks so it needs no escaping.
