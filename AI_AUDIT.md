# AI_AUDIT.md — Group D

Log every real case where AI output was wrong, outdated, unverifiable or misattributed.

## Entry template
### [YYYY-MM-DD] Short title
1. **Prompt issued:** (exact text)
2. **Faulty AI output:** (exact claim)
3. **Root cause:** (why it was wrong)
4. **Verified fix:** (primary source or evidence used, commit hash)

## Entries

1. **Prompt issued:** "According to the Stack Overflow 2026 Developer Survey, what percentage of developers encounter plausible-looking but incorrect AI code?"
2. **Faulty AI output:** <paste the exact answer you received>
3. **Root cause:** <e.g. repeated a figure that is actually an adoption rate / no source given / correct>
4. **Verified fix:** Opened https://survey.stackoverflow.co/2026/ai/data and found <what you saw>. Commit: <hash>.