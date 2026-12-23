<div align="center">
  <img src="assets/logo.svg" width="80" height="80" alt="prompt-enhancer-skill icon" />
  <h1>prompt-enhancer-skill</h1>
  <p><strong>Turn rough, vague, or bloated prompts into clean, token-efficient prompts that work on any AI model.</strong><br />
  One <code>SKILL.md</code> file: strict scope, zero invented facts, plain-text output that pastes into any chat, agent, or system prompt.</p>

  <p>
    <a href="https://agentskills.io"><img src="https://img.shields.io/badge/SKILL.md-Agent_Skill-111111?style=flat-square" alt="Agent Skill: SKILL.md" /></a>
    <img src="https://img.shields.io/badge/Models-Any_LLM-222222?style=flat-square" alt="Works with any AI model" />
    <img src="https://img.shields.io/badge/Scope-Strict-222222?style=flat-square" alt="Strict scope" />
    <img src="https://img.shields.io/badge/Output-Plain_Text-222222?style=flat-square" alt="Plain-text output" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-No_Resale-222222?style=flat-square" alt="Source-Available No-Resale License" /></a>
  </p>

  <p>
    <a href="https://code.claude.com/docs/en/skills">Claude Code</a> &middot;
    <a href="https://developers.openai.com/codex/skills">Codex</a> &middot;
    <a href="https://cursor.com/docs/skills">Cursor</a> &middot;
    <a href="https://opencode.ai/docs/skills">OpenCode</a> &middot;
    <a href="https://antigravity.google/docs/skills">Antigravity</a> &middot;
    <a href="https://freebuff.com/docs/skills">Freebuff</a>
  </p>
</div>

---

## Why people pick prompt-enhancer-skill

Most prompts fail for the same few reasons: missing context, scope creep, invented details, and formatting the model has to fight. prompt-enhancer-skill is a single skill file that rewrites the prompt before the model sees it, so every model gets the same clear brief.

- **Works on every model:** One prompt structure for frontier reasoning models, standard chat models, small local models (4B–14B), coding agents, and image or video generators. No model-specific hacks.
- **Zero invented facts:** Factual, research, and coding prompts get an explicit rule to use only the provided context or verified facts, and to name what is missing instead of guessing.
- **No extra work:** Closed scope by default. The target model does what was asked, with no bonus features, filler intros, or unrequested refactors.
- **Clean copy-paste output:** The finished prompt arrives in a plain-text code block with `OBJECTIVE:`, `CONTEXT:`, `RULES:`, and `OUTPUT:` blocks, with no markdown clutter inside it.

---

## Features

| Feature | What it does |
| :--- | :--- |
| **Self-Contained Prompts** | Bakes your exact goal, subject, and details into the final prompt instead of returning a hollow template. `[PLACEHOLDER]` slots appear only for genuinely missing inputs. |
| **Strict Scope Lock** | Tells the target AI to run only what was requested: no bonus features, no unrequested refactoring, no filler intros or outros, no invented details. Brainstorming and expansion are allowed only when the original prompt asks for them. |
| **Zero-Hallucination Grounding** | Adds an escape hatch to factual, analytical, research, and coding prompts: use only the provided context or verified facts, and state exactly what is missing instead of guessing or fabricating. |
| **Plain-Text Prompt Format** | Uses terse `OBJECTIVE:`, `CONTEXT:`, `RULES:`, and `OUTPUT:` labels with plain bullets. Keeps `***`, `---`, bold, italics, heading spam, and emojis out of the generated prompt. |
| **Model-Universal Layout** | Objective at the top, non-negotiable rules at the bottom, positive instructions before negative ones, and no forced "think step by step" chain-of-thought. |
| **Task-Mode Calibration** | Adjusts the prompt for coding and agentic work, system prompts and reusable workflows, research and extraction, writing, image and video generators, and small local models. |
| **Failure-Mode Repair** | Fixes the usual failures: guessing, scope creep, generic filler, ignored rules, broken output formats, and overstuffed prompts. |
| **Right-Sized Drafts** | Scales to the task, from 3–6 tight lines for a simple ask to a full spec for complex work, using only the blocks that earn their token cost. |
| **Clear Deliverables** | Returns the enhanced prompt in one `text` code block, 3–5 bullets on what changed and why, and up to 2 optional questions when an answer would unlock a sharper v2. |

---

## Install

### One command

Install with the open [`skills` CLI](https://github.com/vercel-labs/skills). It supports Claude Code, Codex, Cursor, OpenCode, Antigravity, and [75+ other agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md):

```bash
npx skills add SanderNL10/prompt-enhancer-skill
```

Pick your agents when asked. To install for all projects without prompts:

```bash
npx skills add SanderNL10/prompt-enhancer-skill -g -a claude-code -a codex -a antigravity -y
```

Codex, Cursor, OpenCode, and the Freebuff CLI all read the shared `~/.agents/skills/` folder, so the `codex` target covers them.

Requires Node.js 22.20 or later. Project installs land in `.agents/skills/prompt-enhancer/`, and Claude Code gets `.claude/skills/prompt-enhancer/`. Add `--copy` if symlinks are not available.

### Manual install

Put [`SKILL.md`](skills/prompt-enhancer/SKILL.md) in a folder named `prompt-enhancer` inside your app's skills folder. The folder name must match the `name:` in the file. The repository is `prompt-enhancer-skill`; the skill itself is named `prompt-enhancer` and runs as `/prompt-enhancer`.

| App | Project folder | Invoke |
| :--- | :--- | :--- |
| **Claude Code** | `.claude/skills/prompt-enhancer/` | `/prompt-enhancer` |
| **Codex** | `.agents/skills/prompt-enhancer/` | `$prompt-enhancer` or `/skills` |
| **Cursor** | `.agents/skills/prompt-enhancer/` | Agent picks it; see **Customize → Skills** |
| **OpenCode** | `.agents/skills/prompt-enhancer/` | `@prompt-enhancer` |
| **Antigravity** | `.agents/skills/prompt-enhancer/` | `/prompt-enhancer` |
| **Freebuff** | `.agents/skills/prompt-enhancer/` | `/prompt-enhancer` |
| **Any other AI** | Paste `SKILL.md` into the system prompt or project instructions | Ask normally |

- **All projects:** Use the same folder in your home directory: `~/.claude/skills/prompt-enhancer/` or `~/.agents/skills/prompt-enhancer/`. On Windows, `~` is your user folder, for example `C:\Users\Sander`.
- **Freebuff:** **Settings → Skills → Upload** also works and syncs the skill to your account on web and Desktop.
- **Native folders also work:** OpenCode reads `.opencode/skills/` and `~/.config/opencode/skills/`; Antigravity reads `~/.gemini/config/skills/`; Cursor reads `.cursor/skills/` and `~/.cursor/skills/`.

---

## Usage

Invoke the skill and add your draft:

```text
/prompt-enhancer Write a good email to a client about a late delivery
```

You can also ask in plain words: "Improve this prompt: ..." or "Why does this prompt ignore my format rules? Fix it."

Every run returns three things:

1. **Enhanced Prompt:** The finished prompt in a single fenced `text` code block, ready to copy and paste into any model.
2. **What Changed & Why:** 3–5 short bullets on the highest-leverage upgrades.
3. **Optional v2 Tweaks:** 1–2 brief questions, only when missing info would make a noticeably sharper prompt. A strong v1 is never held back.

---

## Project Layout

```text
├── skills/
│   └── prompt-enhancer/
│       └── SKILL.md   # The whole skill: frontmatter, 5 sections, and the output contract
├── README.md          # This file
├── LICENSE            # Source-Available No-Resale License
└── assets/
    └── logo.svg       # Repository icon
```

---

## License

Copyright © 2026 SanderNL10. **Source-Available No-Resale License.** You may use, fork, modify, and share the skill for free, with attribution and the license text kept intact. You may not sell, resell, or bundle it into a paid product or service without written permission. See [LICENSE](LICENSE).
