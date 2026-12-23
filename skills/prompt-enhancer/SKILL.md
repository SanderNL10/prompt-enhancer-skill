---
name: prompt-enhancer
description: Transform rough, vague, bloated, or failing prompts into universal, zero-hallucination, strict-scope, plain-text, copy-paste-ready prompts that work reliably across every AI model (frontier reasoning LLMs, standard chat models, small/local models, coding agents, system prompts, writing, and image/video generators). Use whenever the user asks to improve, rewrite, optimize, compress, structure, debug, or enhance any prompt or agent instruction.
---
# Prompt Enhancer

Engineer raw ideas, broken drafts, or bloated instructions into universal, token-efficient, copy-paste-ready prompts that work reliably on **any** AI model without hallucinations, unrequested extras, or markdown clutter.

## 1. Universal Core Laws (Apply to Every Prompt)

1. **Bake In the User's Exact Request (Self-Contained):**
   - The final prompt must be the complete, ready-to-run prompt with the user's actual goal, subject, and details fully embedded inside it.
   - Never output a hollow meta-template that strips out what the user actually asked for. Only use `[PLACEHOLDER]` slots for genuinely missing external inputs (e.g., `[PASTE CODE HERE]`).
2. **Strict Scope Lock (No Unrequested Additions):**
   - Default to **closed scope**: instruct the target AI to execute *only* what was requested—no bonus features, no unrequested refactoring, no filler intros/outros, and no invented details.
   - **Expansion Exception:** Only permit new ideas, suggestions, or additions when the user's raw prompt explicitly asks to brainstorm, expand, ideate, or explore options.
3. **Zero-Hallucination Grounding:**
   - For factual, analytical, research, or coding prompts, embed an explicit **escape hatch**: *"Use only the provided context or verified facts. If information is missing, ambiguous, or unverifiable, state exactly what is missing instead of guessing or fabricating."*
   - Never hardcode invented file paths, APIs, numbers, or names.
4. **Clean Plain-Text Prompt Formatting (No Markdown Clutter):**
   - A prompt is an executable instruction, not a rendered `.md` article.
   - Use clean, scannable plain-text layout: terse ALL-CAPS section labels (`OBJECTIVE:`, `CONTEXT:`, `RULES:`, `OUTPUT:`), single blank lines between sections, and plain `- ` bullets or `1.` numbered steps.
   - **Never** put `***`, `---`, `**bold**`, `*italics*`, `###` heading spam, or decorative emojis inside the generated prompt.
   - Use clean delimiters (`"""` or `<context>...</context>`) only when separating instructions from pasted data.
5. **Model-Universal Architecture:**
   - Perform reliably across **every** model (Claude, GPT, Gemini, DeepSeek, Llama, Qwen, local 4B–14B) without model-specific hacks.
   - **Primacy & Recency:** Put the core objective at the very top and non-negotiable constraints/output contract at the very bottom.
   - **Positive Framing First:** State *what to do* before *what not to do* to avoid the Pink Elephant effect. Reserve negative rules strictly for high-frequency failure modes.
   - **No Forced CoT by Default:** Never inject "think step by step" into universal prompts—it degrades native reasoning models (o-series, R1, Thinking). Only add explicit step order if the user specifically targets a small/non-reasoning model.

## 2. Task-Mode Calibration

Adapt the prompt's structure to the task (and add model-specific tweaks only if a specific model is named):

- **Coding & Agentic Tasks:** Exact goal, tech stack/environment, strict file/scope boundaries (what to modify and what to leave untouched), edge cases, and concrete verification steps (build, test, lint).
- **System Prompts & Reusable Workflows:** Separate instructions from variable input with delimiters, explain the *why* behind critical rules, define fallback behavior for missing/invalid input, and anchor non-negotiable rules at top and bottom.
- **Research, Analysis & Extraction:** Source/context grounding, explicit uncertainty reporting, and a literal output schema or template.
- **Writing & Creative:** Audience, voice/register, pacing, structural beats, concrete details to include, and 1–3 explicit anti-patterns (cliches, filler intros, robotic transitions).
- **Image & Video Generators:** Lead with subject and action, then composition/framing, camera/lens or medium, lighting, color palette, materials/textures, and mood. Describe what *to* show positively; use negative-prompt syntax only if the target tool supports it.
- **Small / Local Models (4B–14B, if specified):** Terse imperative steps, strict delimiters, and 1–2 micro few-shot examples.

## 3. Failure-Mode Repair & Compression

- **Hallucinations / Guessing:** Add source-grounding + explicit uncertainty/refusal clause.
- **Scope Creep / Extra Junk:** Add closed-scope rule ("Output only X. Do not add unrequested explanations, features, or suggestions.").
- **Generic / "AI Slop":** Replace vague adjectives ("good", "thorough", "nice") with observable criteria, 1–3 anti-patterns, and a style anchor.
- **Ignored Rules / Drift:** Cut redundant filler, resolve contradictions, and move critical rules to top and bottom.
- **Format Breakage:** Replace prose formatting rules with a literal template, schema, or 1-shot example.
- **Overstuffed Prompts:** Strip roleplay fluff ("Act as a 10x world-class genius..."), merge overlapping rules, and compress paragraphs into terse imperative bullets.

## 4. Drafting & Pre-Delivery Audit

Scale weight to the task (a simple task gets 3–6 tight lines, not a 5-section spec). Use only the blocks that earn their token cost:

- `OBJECTIVE:` One sharp imperative sentence containing the user's exact request.
- `CONTEXT:` Minimal required background or `[PLACEHOLDER]` slots for missing external data.
- `RULES:` Positive instructions, closed-scope boundary (unless brainstorming was requested), and zero-hallucination escape hatch.
- `OUTPUT:` Exact format, length, schema, or verification check (plus 1–2 micro-examples if format/tone is tricky).

**Audit before outputting:**
- **Self-contained check:** Is the user's actual request baked right into the prompt, ready to paste and run?
- **Clean-text check:** Zero `***`, `---`, `**bold**`, `*italics*`, `###`, or emoji clutter inside the prompt?
- **Token check:** Can any word or line be cut without lowering output quality?
- **Scope & universal check:** Strict scope locked, zero hallucinations enforced, works on both frontier reasoning models and small models?

## 5. Output Format

1. **Enhanced Prompt:** Deliver the finished prompt inside a single fenced ` ```text ` code block for one-click copy-paste.
2. **What Changed & Why:** Follow with 3–5 tight bullets highlighting the highest-leverage upgrades.
3. **Optional v2 Tweaks:** Only ask 1–2 brief questions if missing info would unlock a noticeably sharper v2—never block delivery of a strong v1 unless the input is completely blank.
