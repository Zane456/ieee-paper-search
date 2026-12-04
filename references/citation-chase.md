# Citation chase (seed paper → its references and its citing papers)

One hop from one seed paper, through the same paper-search backend as step 2. Run both directions every time.

## Commands

Seed = DOI or OpenAlex work ID, never a title. Seed given only as a title → get its DOI from the cards already shown, or from a step-2 search, first.

```bash
# backward: what the seed cites
uv run --directory ~/paper-search-mcp paper-search tool get_referenced_papers "<doi>" --max-results 30

# forward: who cites the seed — one call per IEEE DOI prefix
uv run --directory ~/paper-search-mcp paper-search tool get_citing_papers "<doi>" --max-results 10 --filter "doi_starts_with:10.1109"
uv run --directory ~/paper-search-mcp paper-search tool get_citing_papers "<doi>" --max-results 10 --filter "doi_starts_with:10.23919"
```

- Results come most-cited first, in both directions.
- Two forward calls: one filter holds one prefix. `doi_starts_with:10.1109|10.23919` returned 0 hits (measured).
- Backward call has no prefix filter; the step-3 IEEE filter runs on its output.
- Year limit ("last 3 years", "latest"): append to the forward filter, comma-separated — `--filter "doi_starts_with:10.1109,publication_year:>2022"`. Without it the top of a heavily cited seed is all old anchor papers.

## Output

JSON with `papers[*]` in the step-2 shape (`title`, `authors`, `abstract`, `doi`, `published_date`, `citations`) plus `total_available`, `truncated`, `stop_reason`.

1. Tell the user the counts first: "cites `<total_available>` papers, cited by `<total_available>` IEEE papers, showing the top N of each by citations". `truncated: true` on the backward call means the reference list is longer than what was fetched — say so.
2. Continue from step 3: IEEE filter, dedup by DOI across the three calls, drop off-domain hits, rank, cards.
3. Two card groups, headed `References of <seed title>` and `Cited by`.

## Failure

- `"status": "error"` with `OpenAlex work was not found (HTTP 404)` → the DOI is wrong or not indexed. Say so; never retry with a title guess.
- Backward list empty with `stop_reason: complete` → OpenAlex holds no reference data for this paper. It does not prove the paper has no references; say that.
- Command cannot run → the stop rule of step 2 applies unchanged.

## Measured

Seed `10.1109/28.67533` (De Doncker 1991, three-phase DAB): backward 11 papers, all IEEE; forward 1763 with prefix `10.1109`, 102 with `10.23919`, 478 with `10.1109` + `publication_year:>2022`. Abstracts present on every returned paper.
