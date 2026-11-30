# Learnai Academy

A personal AI learning academy that replaces a paid course: 23 core weeks plus a 5-week career track, 140 one-hour sessions (5 a week), about 30% theory and 70% hands-on. It covers the history of AI, vibe coding and AI-assisted development, data and big data, ML, deep learning, prompt and context engineering, LangChain, LlamaIndex and Semantic Kernel, fine-tuning, RAG, LangGraph, MCP and A2A, multi-agent frameworks (Microsoft Agent Framework, AutoGen, CrewAI), evals and observability (LangSmith, Langfuse), guardrails, cost control and LLMOps, seen through an Azure architect's eyes.

The whole site is one static file, `site/index.html`. No build step.

## What's inside

- **Today view**: route map of the 8 phases, next session, streak, and a planned-vs-actual pace chart.
- **Syllabus**: all 140 sessions, each week with a build project and the tools you'll use.
- **Skills map**: 69 skills in 13 areas, linked to the weeks that teach them. Pick a career path to highlight its focus weeks.
- **Career paths**: AI Solutions Architect (Azure), AI Agent Engineer, Forward Deployed Engineer, AI Platform / LLMOps Engineer, AI Governance & Security.
- **Open models**: recommended open-weight models by task and hardware, and ways to run them. Labs default to free local models via Ollama.
- **Lessons** (Week 1 built so far): concept, animated diagram, slide deck, interactive demo, step-by-step lab with copyable code, quiz, notes, and video/reading links. Finished lessons come back for spaced review after 1, 3, 7 and 21 days.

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
