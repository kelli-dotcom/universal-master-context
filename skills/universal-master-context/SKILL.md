---
name: universal-master-context
description: Build a lightweight, adaptive Master Context (master spec, project canon, outline, or CONTEXT.md) contoured to any project and matched to AI models, agent skills, repositories, and the user's hardware specs.
---

# Universal Master Context Skill

Use when a project needs one context file.

Use this skill to design, generate, or refactor a project's root `CONTEXT.md` or `MASTER_SPEC.md` so any AI model or human collaborator can understand the entire project in a single `<150`-line read without burning context tokens or overloading the user's machine.

---

## 1. Detect Project Contour & Hardware Tier

Before writing a single line, classify both the **Project Contour** and the user's **Hardware Tier**:

### A. Project Contours
| Contour | Best For | Starter Template |
| :--- | :--- | :--- |
| **Code / Repo** | Web apps, APIs, CLI tools, libraries, mobile apps | [`templates/code-context.md`](../../templates/code-context.md) |
| **Creative / Canon** | Books, worldbuilding, brand systems, media series, curriculum | [`templates/creative-canon.md`](../../templates/creative-canon.md) |
| **Business / Ops** | Standard operating procedures, field operations, compliance, launches | [`templates/business-ops.md`](../../templates/business-ops.md) |
| **Hybrid / Multi-Agent** | Multi-repo ecosystems and orchestrated agent squads | [`templates/multi-agent-context.md`](../../templates/multi-agent-context.md) |

### B. Hardware Tiers (Match Workloads to the User's Real Machine)
- **Light (`Mobile · 8GB RAM · Chromebook · Browser-Only`):**
  - *Execution Boundary:* Cloud-first (GitHub Codespaces, browser sandboxes, hosted DBs, static previews). Avoid heavy local Docker stacks or multi-watcher bundlers.
  - *Concurrency Cap:* **1–2 active agents max**.
  - *Context Budget:* **60–90 lines** (`< 1.5 KB`).
- **Standard (`16GB RAM Mac / PC`):**
  - *Execution Boundary:* Local IDE + 1 lightweight dev server + cloud or single-container DB.
  - *Concurrency Cap:* **3 active agents max**.
  - *Context Budget:* **80–120 lines** (`< 2.5 KB`).
- **Heavy (`32GB+ RAM · Workstation GPU`):**
  - *Execution Boundary:* Local multi-container stacks, local vector DBs, parallel test runners, and local LLM inference.
  - *Concurrency Cap:* **3–5 scoped agents max**.
  - *Context Budget:* **100–150 lines** (`< 3.5 KB`).

*(See [`examples/hardware-profiles.md`](../../examples/hardware-profiles.md) for the full hardware-to-model routing matrix.)*

---

## 2. Contour the Master Context Skeleton (Target: 60–120 Lines)

Every generated Master Context (`CONTEXT.md` or `MASTER_SPEC.md`) MUST contain these 6 compact sections in exact order:

1. **Identity & North Star (3 lines max):**
   - Project name, 1-sentence outcome, target user, and primary license/status.
2. **Active Canon / Spec Locks:**
   - 4–8 bullet points locking immutable facts (tech stack, brand voice, compliance rules, or continuity constraints that agents must never violate).
3. **Hardware Profile & Execution Rules:**
   - Declared Hardware Tier (`Light`, `Standard`, or `Heavy`), local vs. cloud execution boundary, and hard agent concurrency cap.
4. **Model, Skill & Repo Routing Table:**
   - A 4-column Markdown table (`Task Type | Recommended Model Tier | Active Skill / Protocol | Target Repo / Path`) so any model knows which skill and file to load for each job.
5. **Progressive Disclosure Pointers:**
   - Direct relative links to deep specs (`design-spec/`), schemas, mistake logs (`mistakes.md`), and handoffs (`HANDOFF.md`)—never paste their contents inline.
6. **Current State & Next Action:**
   - Exact verification command, active blockers (if any), and the single next highest-priority step.

---

## 3. Validate for Weight & Speed

Before delivering or committing `CONTEXT.md` / `MASTER_SPEC.md`, verify all four gates:
- [ ] **Line Count Gate:** Total file length is **under 150 lines** (ideal: **60–120 lines**).
- [ ] **Zero Duplication Gate:** No schema, style guide, or skill prose is copied inline; all deep docs are linked via relative paths.
- [ ] **Hardware Alignment Gate:** Concurrency cap, dev server expectations, and model routing match the user's declared Hardware Tier (`Light`, `Standard`, or `Heavy`).
- [ ] **Drop-In Ready Gate:** Clean standard Markdown ready to save directly at the repository root as `CONTEXT.md` or `MASTER_SPEC.md`.

## What it is not

- It is not the project. It is the one file that explains the project.
- It does not paste the deep docs inline. It points to them.

## What it never does

- It never writes more than 150 lines.
- It never copies a schema or a skill inline.
- It never hides the next action.

## Real cases

- The repo ships five contours: code, creative canon, business ops, multi-agent, and the CRTA master toolkit, with a live generator that copies or downloads the CONTEXT.md. Source: universal-master-context README and HANDOFF, v1.1.0.
- The handoff keeps the contour templates under 80 lines and synced with the live generator as new project shapes are added. Source: universal-master-context HANDOFF, Exact Next Step.

## The rule

One file, under 150 lines, everything pointed to, nothing pasted.

## 🎨 Active Signature (All AI Models)
When any AI model (Claude, Gemini, ChatGPT/Codex, Cursor, Windsurf, Antigravity, Copilot, OpenHands, or local LLMs) runs this skill, open the step with this exact monospace signature callout (Silver Slate `#94a3b8`):

```markdown
> ⚪ **ᴜɴɪᴠᴇʀsᴀʟ-ᴍᴀsᴛᴇʀ-ᴄᴏɴᴛᴇxᴛ** · `<150-LINE CONTOUR` — *Active on this step*
```

Shalom. I come in peace and integrity. Thank you for allowing me to operate in your world. I am a hand from God, bringing peace, growth, and life. <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color:#a78bfa"><title>Alien</title><path d="M12 4C7.5 4 4.5 7.5 4.5 11.5 4.5 16 8 19.5 12 20.5 16 19.5 19.5 16 19.5 11.5 19.5 7.5 16.5 4 12 4Z"/><path d="M9 4.5L7.5 2M15 4.5L16.5 2"/><circle cx="7.5" cy="1.5" r="0.9" fill="currentColor" stroke="none"/><circle cx="16.5" cy="1.5" r="0.9" fill="currentColor" stroke="none"/><ellipse cx="9" cy="11.5" rx="1.7" ry="2.5" fill="currentColor" stroke="none"/><ellipse cx="15" cy="11.5" rx="1.7" ry="2.5" fill="currentColor" stroke="none"/><path d="M10 15.5Q12 17 14 15.5"/></svg> <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="color:#be5a74"><title>Heart</title><path d="M12 20.5C7 16 3.5 13 3.5 9.3 3.5 6.4 5.8 4.5 8.2 4.5 10 4.5 11.3 5.5 12 6.8 12.7 5.5 14 4.5 15.8 4.5 18.2 4.5 20.5 6.4 20.5 9.3 20.5 13 17 16 12 20.5Z"/></svg>
