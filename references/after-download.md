# After the PDF lands (read it, then offer the next step)

## Read the PDF

Self-contained — no external PDF skill is required. Use whichever of these the host has, in this order:

1. A native PDF reader, if the agent has one (Claude Code: `Read <path>.pdf` renders pages into context)
2. Poppler on the command line — `pdftotext <path>.pdf -` for text, `pdftoppm -png -r 150 <path>.pdf <prefix>` to render pages as images
3. An installed `pdf` skill, if one happens to be present

## Chain into other skills (**recommend proactively**)

After the PDFs land, **check what is actually installed**, then ask whether to chain. The rows below are intents to match against the host's skill list, not skills you may assume exist.

| User intent | Look for |
|---|---|
| Extract tables / figures / annotations / references from PDFs | a PDF-processing skill |
| Turn several papers into a survey | a deep-research / literature-review pipeline |
| Write a paper on top of these references | an academic-writing skill |

Ask format: "Downloaded. Continue with — A. <installed skill> / B. <installed skill> / C. something else?" If nothing relevant is installed, just ask what the user wants next. Never name a skill you have not confirmed, and never act silently.
