# BioFlow Copilot

**A node-based analysis studio for single-cell, spatial, methylation, and bulk omics — where researchers plan, run, analyze, and interpret alongside an AI agent.**

Built for biologists and clinicians who shouldn't have to write code to do rigorous bioinformatics.

🌐 **Live:** https://bioflow-web.vercel.app
🎥 **Demo:** _[link your demo video/GIF here]_

> **Note on source:** BioFlow is a commercial product, so the core source lives in a private repository. This page is a public overview. **I'm happy to grant judges/reviewers read access to the private source on request.**

---

![BioFlow workspace](docs/hero.png)
_[replace with a screenshot of the node canvas]_

## Who it's for

The bioinformatician who's the only "data person" in the lab. The wet-lab scientist with a `.h5ad` file and no pipeline. The clinic that needs reproducible analysis, not a one-off script. BioFlow gives them a visual workflow they can actually reason about — no dead-end chat log, a pipeline they can see and touch.

## What it does

- **Visual node workflows** — ~100 analysis nodes across scRNA-seq, spatial transcriptomics (Xenium/Visium/MERFISH), DNA methylation (Illumina arrays), bulk RNA-seq, and ATAC-seq.
- **Plan → Run → Analyze → Interpret in one place** — load, QC, normalize, cluster, annotate, run DEG / trajectory / cell-cell communication, and generate publication-ready figures.
- **AI Chat that knows your workspace** — ask questions about the current analysis, get parameter explanations, and receive node-level action plans you can apply with one click.
- **Agentic workflows** — the AI can propose and drive multi-step analysis, not just answer questions.

## Built with Claude

BioFlow ships as an **MCP server**, so external LLM platforms — including **Claude** (Desktop, Code) — can drive real analysis directly on the user's local data.

- **`/mcp` HTTP endpoint** + a one-click **`.mcpb` Claude Desktop extension** for zero-config connection.
- Data stays **local** — the model orchestrates; your omics data never leaves your machine.
- An in-app **agentic loop** takes a research goal and moves toward it: design → build nodes → run → verify.

## Architecture

- **Frontend:** React 18 + ReactFlow + Electron (desktop)
- **Backend:** FastAPI + Scanpy + Squidpy (+ pydeseq2, gseapy, celltypist, LIANA, methylprep…)
- **AI layer:** in-app chat + MCP server for external LLM clients
- **Validation:** a 6-tier automated test suite (static consistency → viz regression → template e2e → frozen-build smoke → real-app Electron e2e)

## Scientific grounding

The design is informed by real published work. I'm second author on:

> **Hybrid identity and distinct methylation profiles of incomplete intestinal metaplasia in the stomach.** *Gut* (BMJ), 2025. PMID: **40691053** — where I led the single-cell RNA-seq and spatial transcriptomics analysis.

## About the author

Junseong Kim — Principal Research Engineer (agentic AI) by profession, bioinformatics lead in my research collaborations. Author of three books on LLMs / AI Agents, and co-creator of the [LangChain-OpenTutorial](https://github.com/LangChain-OpenTutorial) (featured by LangChain's official account).
