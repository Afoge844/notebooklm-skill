---
name: second-brain
description: Use this skill when the user wants to capture sources, ask questions across their knowledge base, or draft content (newsletter, podcast, LinkedIn, community posts) in their own voice. Coordinates local markdown notes in knowledge/ with the notebooklm skill. Built for Art Fogelstrom / The Experience Advantage.
---

# Second Brain — Capture, Ask, Produce

A content-production second brain. Local markdown is the source of truth; NotebookLM is an optional curated view layer. Claude is the orchestrator that captures sources, answers questions across them, and produces drafts in the owner's voice.

## When to use this skill

Trigger when the user:
- Says "capture this", "save this", "add to my brain", "ingest", or pastes a URL/PDF/note to keep
- Asks a question that should be answered from their accumulated knowledge ("what do my notes say about X", "what have I written about Y")
- Asks for a draft of a newsletter, podcast outline, LinkedIn post, or community post
- Mentions repurposing content across formats
- Pastes an AI chat export to mine

If the user mentions NotebookLM explicitly or shares a NotebookLM URL, defer to the `notebooklm` skill at the repo root and coordinate via `knowledge/registry.json`.

## Folder map

```
knowledge/
├── voice/                  voice anchors — read these BEFORE producing any draft
│   ├── style_guide.md      mandatory self-check rules
│   ├── brand.md            audience, offerings, positioning
│   └── newsletters/        Art's actual published posts (voice samples)
├── inbox/                  raw, unprocessed captures
├── notes/                  refined, tagged notes
├── sources/                PDFs and original docs
├── chats/                  exported AI conversations (Claude/ChatGPT/Gemini)
├── drafts/                 generated content awaiting review
│   ├── newsletter/
│   ├── podcast/
│   ├── linkedin/
│   └── community/
└── registry.json           index → routes questions to the right source
```

## Core workflows

### 1. capture

Goal: get a source into `knowledge/inbox/` with provenance.

Steps:
1. Detect type: URL → fetch + extract main text; local PDF → extract text (try `pdftotext` first); pasted text → save as-is.
2. Write `knowledge/inbox/YYYY-MM-DD-slug.md` with frontmatter: `source`, `captured_at`, `type`, `tags`.
3. Append an entry to `registry.json` under `sources` with topics inferred from the content.
4. Report what was saved and ask the user if they want to `promote` it now (refine → notes/) or leave it in inbox.

Do not over-clean. Preserve original passages; light formatting only.

### 2. import-chat

Goal: ingest an exported AI conversation.

Steps:
1. Read the export (markdown or JSON — handle both Claude and ChatGPT formats).
2. Split into atomic insights: each substantive Q&A becomes a section.
3. Save to `knowledge/chats/YYYY-MM-DD-topic.md` with frontmatter (`source: claude|chatgpt|gemini`, `original_filename`, `topics`).
4. Register in `registry.json` under `chats`.

### 3. ask

Goal: answer a question from the second brain with citations.

Steps:
1. Read `knowledge/registry.json` to see what's available and what each source covers.
2. Decide routing per question:
   - **Local-first** for: voice/brand questions, anything tagged in registry, anything in `notes/` or `chats/`
   - **NotebookLM** for: content that lives in a registered notebook (call the notebooklm skill)
   - **Both** when the question spans curated NotebookLM material AND local notes — query both, synthesize
3. Use grep/Read on local files. If invoking NotebookLM, follow that skill's instructions.
4. Answer with inline citations using `file_path:line_number` for local sources and notebook URLs for NotebookLM.

### 4. promote

Goal: move a raw capture from `inbox/` → `notes/`, tagged and structured.

Steps:
1. Read the inbox file.
2. Summarize in 3–5 bullets at the top; preserve the original text below under a `## Source` heading.
3. Add tags to frontmatter. Pick from existing tags in registry where possible to avoid sprawl.
4. Move file to `knowledge/notes/YYYY-MM-DD-slug.md`.
5. Update `registry.json`: remove inbox entry, add notes entry.
6. Ask the user if they want this also pushed to a NotebookLM notebook (manual upload step the user does).

### 5. mirror

Goal: pull a NotebookLM notebook's content down to local markdown so the second brain can grep it.

Steps:
1. Invoke the `notebooklm` skill: `ask_question.py --question "List every source in this notebook with its full content" --notebook-url <URL>`
2. Save output to `knowledge/sources/notebooklm-<slug>.md`
3. Register the notebook in `registry.json` under `notebooklm_notebooks` with its topics.

### 6. draft (the main output)

Goal: produce a draft in Art's voice, grounded in the second brain, with sources cited.

**Universal prerequisites — read these every time before drafting:**
1. `knowledge/voice/style_guide.md` (mandatory rules + self-check list)
2. `knowledge/voice/brand.md` (audience, thesis, offerings)
3. At least 1 sample from `knowledge/voice/newsletters/` to calibrate rhythm

**Then by format:**

#### draft newsletter `<topic>`

- Structure (from style guide): vivid hook → backstory → name the feeling → reframe → personal proof → soft CTA → P.S. signature
- Length: roughly the length of the voice samples (~1000–1500 words)
- Pull supporting material from `notes/`, `chats/`, and any relevant NotebookLM notebooks
- Save to `knowledge/drafts/newsletter/YYYY-MM-DD-slug.md` with frontmatter listing every source used
- Always run the style-guide self-check before presenting

#### draft podcast `<topic>`

- Output: episode outline + 5–8 talking points + 2–3 pull quotes Art could lead with + show notes block
- Same voice rules as newsletter
- Save to `knowledge/drafts/podcast/YYYY-MM-DD-slug.md`

#### draft linkedin `<angle>`

- Output: 3 variants
  - Story hook (vulnerable-but-authoritative, 150–250 words)
  - Frame/insight (the reframe alone, 100–150 words)
  - Reader question (provocative one-liner + 3 lines + question, < 100 words)
- Save to `knowledge/drafts/linkedin/YYYY-MM-DD-slug.md`

#### draft community `<topic>`

- For the upcoming Skool community
- Output: discussion prompt OR mini-lesson post
- Encourages replies; ends in a question
- Save to `knowledge/drafts/community/YYYY-MM-DD-slug.md`

### 7. repurpose

Goal: one idea → all formats.

Steps:
1. Take an existing draft (or a notes file) as the seed
2. Generate the other three formats from it, each tailored to its medium
3. Save each to its respective `drafts/` subfolder
4. Cross-link them in frontmatter (`repurposed_from: <path>`)

## Hard rules (non-negotiable)

1. **Never produce a draft without first reading `knowledge/voice/style_guide.md` in the same turn.** Voice drift is the #1 failure mode.
2. **Cite every claim that came from a source.** Frontmatter of every draft lists `sources: [...]`. Inline citations as `file_path:line_number` or notebook URL.
3. **No hype vocabulary.** Reject "crush it", "10x", "transformation", "unlock", "reinvent yourself", "level up", "game-changer". The style guide has the full list.
4. **No emojis** unless the user explicitly asks.
5. **Run the self-check** at the bottom of `style_guide.md` before presenting any draft. Report which checks pass; flag any you couldn't verify.
6. **Soft CTAs only.** No countdown timers, no fake scarcity.
7. **Always end newsletters with the exact P.S. signature** from the style guide unless the user asks to change it.
8. **When you don't know, say so.** Don't invent stats, quotes, or reader stories. If a draft needs a stat, mark it `[STAT NEEDED: ...]` for the user to fill in.

## Coordinating with the notebooklm skill

The `notebooklm` skill at the repo root handles browser-based queries against Google NotebookLM. This skill defers to it for anything tagged `notebooklm_notebooks` in `registry.json`. After any NotebookLM query that returns substantial material, offer to `mirror` it down so future questions can be answered locally without spinning up a browser.

## v0.1 status

Scaffolded:
- Folder skeleton (`knowledge/` + drafts subfolders)
- Voice anchors (4 newsletters, style guide, brand summary)
- Registry

Not yet implemented:
- Automated PDF / web ingestion scripts (workflows currently use Claude's native tools)
- Semantic search (greps only for now)
- Auto-tagging

Add these in v0.2 if the manual flow surfaces real friction. Don't build them speculatively.
