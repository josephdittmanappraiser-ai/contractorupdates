# Daily email→Trello brief — run 2026-12-02 (window: 2026-12-01 11:20Z → 2026-12-02 11:23Z)

Read and follow `/home/user/contractorupdates/work/daily/DAILY.md` first. This file adds run-specific rules.

Load tools: `ToolSearch query "select:mcp__Gmail__get_thread,mcp__Trello__trelloSearch,mcp__Trello__trelloReadChecklist,mcp__Trello__trelloWriteChecklist"`

- Board: Insured Appraisals, boardIds `["ari:cloud:trello::board/workspace/65d7eb00496a914bf3ffb423/666e58adc67768660a580af4"]`.
- Read threads ONLY with `messageFormat: "PLAIN_TEXT"`. Never FULL_CONTENT.
- Log only messages dated inside the window above. A message dated AFTER 2026-12-02 11:23Z is an unsent scheduled send — do not log it; report it as `held-scheduled`.
- Dates in item text are America/Chicago (UTC−6).
- Item text: `YYYY-MM-DD — <who> <what happened, one plain sentence, including any ask>`.
  Client-safe: no dollar figures, no negotiation strategy, no staff names (say "our office", never "Joseph"/"Geralden"),
  no internal shorthand (OA, AD, DOA, SOU, ff, CN — spell out: "designation of appraiser", "statement of understanding"),
  no homeowner phone/email. Attachment-only messages count: describe what was sent.
- Card match must be confirmed on claim number OR property address, not surname alone. Ambiguous → unmatched (log nothing).
- Checklist: use the card's existing `📧 Email log`. If the card has more than one, write to the FIRST one. Create a new `📧 Email log` (pos bottom) only if the card has none at all. Never write to `📋 Chain of Events` or any other checklist.
- Read existing items before adding; skip if the same date + sender + substance is already there.
- Trello 429/rate limit: wait, RE-READ the checklist, then retry — never blind-retry an add_item.
- If you accidentally add a wrong/stray item, fix it with `update_item` (rename) and report it.
- NEVER: write card descriptions (`trelloWriteCard`), create cards, move cards, change labels/due/name, send or reply to email.
- Drop (outcome `dropped`): marketing, receipts, auto-acks/auto-replies, portal notices with no content, bare "thanks", self-notes, do-not-reply@trello.com.

## Output
Write your results JSON (shape in DAILY.md; add `"held"` count and outcome `held-scheduled`/`skipped-duplicate` where relevant)
to the path given in your prompt. Then reply with ONE line only:
`batch NN | threads T | logged L (items I) | unmatched U | dropped D | dup S | held H | errors: ...`
