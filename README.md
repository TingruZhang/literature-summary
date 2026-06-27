# Lit Application Summary Skill

This repository contains a Codex skill for turning academic papers into Chinese, grant-oriented literature notes.

The skill is designed for proposal and grant writing. It summarizes papers into a structured note that highlights motivation, challenges, contributions, methods, findings, theoretical and practical value, proposal alignment, and actionable limitations.

## What It Does

- Summarizes one academic paper into a concise Chinese literature note.
- Extracts bibliographic information, keywords, one-sentence overview, research motivation, technical challenges, core contributions, methods, and main findings.
- Reframes papers into NSFC-style proposal language.
- Identifies limitations that can become future research opportunities.

## Installation

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/YOUR-USERNAME/lit-application-summary.git ~/.codex/skills/lit-application-summary
```

If you already have this folder locally, copy it as:

```bash
mkdir -p ~/.codex/skills
cp -R lit-application-summary ~/.codex/skills/lit-application-summary
```

## Contents

- `SKILL.md`: main skill instructions
- `agents/openai.yaml`: optional interface and invocation metadata

## Usage

Ask Codex to use the skill by name:

```text
Use $lit-application-summary to summarize this paper for grant proposal writing.
```

You can provide a PDF path, DOI, title, pasted abstract, paper text, target proposal direction, or preferred output depth.
