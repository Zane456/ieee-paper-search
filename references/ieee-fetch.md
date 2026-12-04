# ieee-fetch tool

Lives in this skill at `scripts/ieee-fetch`; run it as `bash <skill-root>/scripts/ieee-fetch …`, where `<skill-root>` is the folder holding SKILL.md (Claude Code: `~/.claude/skills/ieee-paper-search`). No install; macOS, Linux, Windows Git Bash. The bare `ieee-fetch` below works only if you copied it onto PATH. Pure curl, no browser.

## Usage

```bash
ieee-fetch 10.1109/tpel.2013.2292026                         # by DOI (bare, or as a https://doi.org/... URL)
ieee-fetch 10374220                                          # by arnumber
ieee-fetch "https://ieeexplore.ieee.org/document/10374220"   # by document URL
ieee-fetch "https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10374220"  # by stamp URL
ieee-fetch 10374220 paper.pdf                                # custom output filename
```

A DOI is resolved by following `https://doi.org/<doi>` to its `/document/<arnumber>` page; only IEEE prefixes `10.1109/` and `10.23919/` are accepted.

Default output: `<skill-root>/downloads/ieee-<arnumber>.pdf`, resolved from the script's own location so it lands beside the skill wherever it is installed (override with `$IEEE_FETCH_DIR`, or pass an explicit path as the second argument).

It auto-appends a line (time / filename / size) to `INDEX.md` in the same directory. To see what has been downloaded, read that INDEX.md — **never `ls` the whole PDF pile into context**.

## Why this script and not `paper-search download`

> Why not `paper-search download`: IEEE does not expose PDFs to paper-search's built-in downloader, even behind an institutional VPN. `ieee-fetch` is a session-warmed curl written specifically for IEEE, ~6 s per paper.
>
> For IEEE preprints **also hosted on arxiv** (search result shows source `arxiv` + DOI `10.1109/...`), the arxiv `pdf_url` is a fallback via plain curl (no VPN needed), but the preferred path is still `ieee-fetch` for the IEEE version of record.

## How it works

1. GET `/document/<arnumber>` — IEEE issues CloudFront-signed cookies based on your IP
2. GET `/stampPDF/getPDF.jsp?arnumber=<arnumber>` — the cookies unlock the PDF

Institutional identity comes entirely from the IP. **No IEEE account, no login, no persistent cookies stored.**

## Hard constraint

⚠️ **Your IP must be inside your institution's IEEE Xplore-registered range** — in practice that means being on the campus network or the institutional VPN. Which journals you can fetch is decided by your institution's own IEEE subscription.

Check whether the VPN is active:

```bash
curl -sS https://ifconfig.me
# the IP shown must be in your institution's range
```

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| `HTTP 502` + short HTML | VPN off / IP not in the institutional range | check the VPN connection |
| `HTTP 200` but content-type `text/html` | institution does not subscribe to that journal | find another access route |
| Timeout | IEEE temporarily refusing service | retry with a sleep |
| File is 4-5 KB | got an HTML error page, not a PDF | the content-type check reports this |
| `could not resolve DOI to an IEEE document` | DOI wrong, not an IEEE paper, or doi.org unreachable | check the DOI; pass the arnumber or the `/document/` URL instead |

## Not supported

- Elsevier (`10.1016`), Springer (`10.1007`), Wiley (`10.1002`) — different access mechanics per publisher
- Content requiring a personal (not institutional) subscription
- IEEE Standards / some very old papers (>30 years)

## Batch download template

```bash
mkdir -p /tmp/survey-<topic>
cd /tmp/survey-<topic>
for AR in 10374220 9876543 ...; do
  ieee-fetch "$AR" "$(printf '%s.pdf' "$AR")" || echo "FAIL $AR"
done
ls -la
```

## After the PDF lands

Pull the full text for summaries / method extraction / comparison, using whatever the host agent offers — a native PDF reader (Claude Code: `Read <path>.pdf`), an installed `pdf` skill, or `pdftotext <path>.pdf -` on the command line.
