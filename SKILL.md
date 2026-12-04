---
name: ieee-paper-search
description: IEEE literature survey (first-choice paper-finding skill in IEEE-heavy domains). Given a topic, keywords, or a seed paper, search IEEE-only papers (DOI prefix 10.1109 / 10.23919) via OpenAlex + Semantic Scholar for abstracts, triage by recommendation, present as cards with abstracts translated into the user's language, then after user confirmation download PDFs with ieee-fetch and parse with a built-in PDF reader or poppler. Priority — in power electronics / power supply / DAB / converter / Simulink / MATLAB / signal processing / IEEE journals (TPEL, TIE, TIA, SPL, etc.) this skill outranks the generic paper-search skill (same tool class, this one is narrower and smarter). deep-research is out of scope for comparison — that is a survey/meta-analysis pipeline, not a paper lookup tool; only use it when the user explicitly says "write a survey / lit-review / meta-analysis". Triggers - 查论文、找论文、文献调查、文献调研、找 X 方面的工作、找 IEEE 上的论文、找 paper、survey papers about X、find papers on X、literature survey、look up papers、引用追踪、被引.
---

# IEEE Paper Survey Skill

## What it does

When asked "what papers are out there on X", run this pipeline: search → de-noise → rank → present cards → user picks → fetch full text.

## What it does NOT do

- Does not write survey articles (that is `deep-research`, if installed)
- No citation-graph drawing, no meta-analysis; following citations is one hop from one seed paper only
- Never bulk-downloads dozens of PDFs without user confirmation

## Main flow

### 1. Confirm the search with the user (**3 questions, before any search**)

Send these three in one message, in the user's language, then **wait for the reply — run no search command first**. Pre-fill what the request already states so the user only confirms; still send all three.

1. **Target** — what to find. Propose the query you would run: keywords too broad ("DAB converter") get one qualifier ("DAB converter ZVS modulation"); a more specific query means less noise.
2. **Method** — keyword search, or follow one paper's references and citing papers, or both. Following needs the seed's DOI: title only → run the keyword search first to get it. Both → keyword search first, then the seed.
3. **Scope** — years (all / last 3 years / since a year), and whether to search arXiv too (only entries carrying an IEEE DOI survive step 3).

Skip this step only when the user hands over a DOI / arnumber / IEEE URL and asks for its PDF → go to step 7.

### 2. Search (**hard constraint**)

```bash
uv run --directory ~/paper-search-mcp paper-search search "<query>" \
  -n 8 -s openalex,semantic [-y <year>]
```

(Adjust `--directory` if paper-search-mcp is cloned elsewhere — see README.)

**If this command cannot run** — sandboxed or read-only environment, `uv` missing, backend not installed (note `uv run` writes a venv cache, which a read-only policy blocks) — **say so and stop**. Never silently substitute hand-rolled API calls: the source choice below is load-bearing, and a quiet fallback discards it without the user ever knowing. One source failing (`errors` in the JSON, e.g. Semantic Scholar HTTP 429) is not a stop: triage what the other returned and name the failed source ([failure-modes.md](references/failure-modes.md) §1).

Parameters:
- `-n 8`: 8 hits per source (after dedup usually 8-15 papers, enough to triage)
- `-s openalex,semantic`: **hard constraint** — do not use `-s all`, do not run crossref alone (rationale in [references/sources.md](references/sources.md))
- `-y <year>`: year filter (Semantic Scholar side). Add proactively when the user says "last 3 years" / "latest" / "since 2022". Format `2022` or `2020-2024`

Special case: add `arxiv` when preprints are wanted (`-s openalex,semantic,arxiv`).

**Seed-paper variant** — the user names one paper and asks what it cites or who cites it ("按这篇的引用继续搜", "谁引用了它", "papers citing X"): read [references/citation-chase.md](references/citation-chase.md), run its commands in place of the search above, then continue from step 3.

### 3. De-noise + dedup + **IEEE-only filter**

**Hard filter**: keep only papers whose DOI prefix ∈ {`10.1109/`, `10.23919/`}, drop everything else. Rationale — the only reliable full-text path in this skill is `ieee-fetch`; a non-IEEE paper survives triage but its PDF is unreachable, wasting the user's time.

Then on the survivors:
- Drop off-domain hits (a DAB search must not include Cuk converters or NLP "converter" papers)
- Dedup by DOI (the same IEEE paper may appear once each in openalex + semantic + arxiv; keep any one)

**Tell the user**: if too much got filtered (>50% of candidates dropped), proactively say "IEEE coverage of this direction is thin — switch to the generic `paper-search` skill for Elsevier/Springer?"

### 4. Rank

Priority order: citation count → venue tier → year → authors/affiliation.

**Before ranking, read [references/triage.md](references/triage.md)** — the citation bands and venue tiers live only there.

### 5. Card-style presentation (**critical — never use tables**)

**Before writing the first card, read [references/output-template.md](references/output-template.md)** — card skeleton, translation rules, verdict words, the closing paragraph for dropped papers. One card per recommended paper.

Requirements:
- **List only the recommended ones** (already triaged); dropped papers get a one-line dismissal at the end
- **Always translate** the abstract into the user's conversation language — never paste the raw English abstract
- Link as `https://doi.org/<doi>` (directly clickable)

### 6. Wait for the user to pick
**No proactive bulk download.** After the cards, ask "which ones do you want in full text / change keywords / follow one paper's references and citing papers?"

### 7. Fetch full text

**Single path**: `bash <skill-root>/scripts/ieee-fetch <doi|arnumber|url>` — the script [scripts/ieee-fetch](scripts/ieee-fetch) inside this skill; `<skill-root>` is the folder holding this SKILL.md (Claude Code: `~/.claude/skills/ieee-paper-search`). Pass the card's DOI as is. No install; macOS, Linux, Windows Git Bash.

- PDFs land in `<skill-root>/downloads/`, logged in its `INDEX.md`. To see what has been downloaded, read that INDEX.md — **never `ls` the whole PDF pile into context**.
- The machine's IP must be inside the institution's IEEE Xplore range (campus network or VPN).
- Any non-PDF result, HTTP 502, a batch of papers, or "why not `paper-search download`" → read [references/ieee-fetch.md](references/ieee-fetch.md).

### 8. Read the PDF, then offer the next step (**recommend proactively**)

After a PDF lands, read [references/after-download.md](references/after-download.md) — which PDF reader to use, and how to offer a follow-up skill. Never name a skill you have not confirmed is installed, and never act silently.

## Common pitfalls

A command errors, results look wrong, or triage has no abstracts → read [references/failure-modes.md](references/failure-modes.md).

## Golden case

A full end-to-end run kept as the reference benchmark: [references/golden-case-dab-zvs.md](references/golden-case-dab-zvs.md) ("DAB converter ZVS modulation" → 17 candidates → 12 IEEE papers).
