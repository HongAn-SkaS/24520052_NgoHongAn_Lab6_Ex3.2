# project-rules.md — Group D

## Scope
Documentation-only repository: one analysis document plus the required process docs.

## Writing rules
- Every statistic carries a source URL, or is explicitly labelled "per Lab 6 slide (not independently verified)".
- Never present a slide statistic as verified unless the primary source was opened and checked.
- Paraphrase sources in my own words; keep quotations short and attributed.
- Every "proof" in the skills table must point to a real file, test or commit that I can open during the live defense.
- No placeholders (`TODO`, `TBD`, `<hash>`) in the final version.
- Do not claim skills I have not demonstrated; list them as gaps instead.

## Verification before each push
1. Placeholder scan returns nothing.
2. Every URL in the sources table opens and supports the claim attached to it.
3. Every file or commit mentioned as proof exists.

## Commit convention
Atomic Conventional Commits: `docs:`, `chore:`.