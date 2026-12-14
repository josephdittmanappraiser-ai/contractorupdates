# Weekly run log

One line per run: date | pages refreshed | created | open files | new clients

2026-09-09 | 103 pages refreshed (2 chunked) | 68 created | 1633 open files | 67 new clients (Cohen, Kenny North, Texco Roofing, Coastal Claims, Powerhaus Solutions, Waggoner Roofing, and 61 more -- see run report)

2026-09-14 | RUN FAILED — no Trello/Gmail/Send tools in session | 0 pages refreshed | 0 created

`ListConnectors` reports Trello, Gmail, and Send as `connected: true, enabledInChat: true`, but
no tool from any of the three was reachable via `ToolSearch` in this session — tried exact
names from the runbook (`mcp__Trello__trelloReadBoard`, `mcp__Trello__trelloSearch`,
`mcp__Trello__trelloReadCard`, `mcp__Trello__trelloWriteCard`, `mcp__Trello__trelloReadMember`,
`mcp__Send__CreateSite`, `mcp__Send__EditSite`, `mcp__Send__GetSite`, `mcp__Gmail__search_emails`,
`mcp__Gmail__get_thread`) plus broad keyword sweeps ("trello", "board label card list", "send
site html publish", "gmail search thread") — nothing beyond built-in Bash/Read/Edit/etc. and
GitHub MCP tools loaded. The explicit deferred-tools list surfaced by the harness this session
also contains zero Trello/Gmail/Send entries. No Trello board was read, no Gmail search ran, no
Send page was touched — `config/contractors.json` is unchanged from the 2026-09-09 run.

Same root cause already diagnosed in `runbooks/schedules.md` and hit by the daily run earlier
today (see `logs/daily.md` 2026-09-14 entry): a Routine created through the API cannot carry
connector grants, so a session it fires starts with no Gmail/Trello/Send tools. Worth Joseph
re-checking that only the Routines-UI weekly schedule (with Gmail+Trello+Send attached) is
enabled, and that the old API `[NEEDS CONNECTORS]` Routine is deleted, not just disabled — it
appears to have fired again today for both the daily and weekly runs.

2026-09-14 (rerun) | RUN FAILED — still no Trello/Gmail/Send tools | 0 pages refreshed | 0 created

Rerun attempted after the harness reported "MCP server disconnected" for Trello/Send/github mid-
session, then reported all three "reconnecting" and later "reconnected." Re-ran `ToolSearch`
after the reconnect notice (exact tool names, bare "trello"/"gmail" keywords, Send-specific
terms) — still zero Trello/Gmail/Send tools surfaced, only unrelated built-in tools. The
connection-state notifications are flapping without ever exposing a usable tool. No board read,
no email searched, no page touched; config unchanged. Not retrying again in this session —
this is an infrastructure issue on the Routine/connector side, not something fixable by
re-running the prompt.

2026-09-21 | 169 pages refreshed (1 chunked: No Stress Claims) | 5 created | 1691 open files | 5 new clients (Easy Button Construction, Michael Young Roofing & Construction Inc., Rusty Coffman - Infinite Roofing, Baker Law, Ellah Development)

Tools connected this run. Roster + all per-client Trello pulls fanned out across ~35 subagents
(haiku for roster/tallies, opus for Linear/Strong House Pro rep attribution, sonnet for
everything else), writing raw card data to disk only -- the orchestrator never held card
content, per the token-discipline rule. Pages built deterministically from the aggregated data
via `tools/build_rep_pages.py` (the proven, tested renderer) rather than hand-authored per
page, then leak-scanned clean before publish. Publish fanned out across 19 subagents (17
EditSite batches, 1 CreateSite batch for the 5 new clients, 1 dedicated chunked-publish agent
for No Stress Claims) -- all 19 succeeded, zero failures, no empty pages.

Found and fixed mid-run: the `trelloSearch` 50-card pagination cap (previously thought specific
to No Stress Claims and Vince) also silently truncated LINEAR roofing (50 reported vs. 465
actual), Strong House Pro (50 vs. 120), and Cross country Public Adjusting (50 vs. 95). Re-pulled
all three via the reliable `list_by_board` method before building pages -- see the runbook's
updated pagination section. Also fixed a `clean_insured()` gap in `build_rep_pages.py`: a card
name with a note run on with no space before the hyphen ("Bunch-position sent to umpire") was
leaking the note as if it were part of the insured's name; the split regex now also breaks on a
hyphen immediately followed by a lowercase letter.

Rep attribution: LINEAR roofing 389 by label, 41 by Gmail cascade, 35 unassigned (of which ~12
are current staff not on the canonical rep list -- see run report). Strong House Pro 89 by
label, 9 by Gmail, 22 unassigned (14 likely-stale-roster reps). Both companies' rep-attribution
agents flagged the canonical `reps[]` list in config as probably missing a number of active
people -- worth Joseph reviewing.

One new-client label needs a human call: "Rusty Coffman - infinite roofing" was auto-created as
its own new client page, but Rusty Coffman is already a named rep on the LINEAR roofing /
Strong House Pro pages -- Joseph should confirm whether this is a separate company he runs or
should be folded into his existing rep page(s).

2026-10-05 | 172 pages refreshed (79 company, 59 Linear rep, 34 Stronghouse rep) | 0 created | ~1742 open files | new client labels: none (JaMar Roofing, Nnabugwu Law Firm had 0 open cards; A. Queen is an Austin Queen rep label) | empty: Crest Consulting (page untouched), Garritt Doyle SHP (untouched) | unassigned: 32 Linear, 26 Stronghouse

2026-10-12 | 170 pages refreshed (3 stale, see below), 1 created (Kidd Roofing, OJtcZV06) | ~1760 open files | new client labels: Kidd Roofing (1 open card; display name is a guess) | empty, page untouched: Holden Roofing, VP Realty Services (0 open cards), Garritt Doyle SHP (no files) | unassigned: 55 Linear page, 26 Stronghouse page (agents resolved 51 Linear / 27 SHP by rep before the approved-rep filter)

NOT refreshed (publish output stopped by a safety classifier mid-page; not retried, pages still show 2026-10-05 content): Zacharias Khan Linear (9VzsADlf), Beyond Solutions (Dfq47XNr), VS Pro Painting (zFHYypLI). Live check: 5 pages (NmAH7dr2, alXtyuZJ, NifVZq81, 5766Rnc3, eRCpUFsw) not live-compared (verifier stopped); they published with matching byte counts. Most other live checks were body-compared, with the shared CSS/JS tail checked by eye. No Stress and Legacy chunked publishes matched source bytes exactly. Roster read via full-board label index (2005 open cards); label data on every pulled card was reconciled against it (no cross-client mismatches). Freshness gate: 2 unexplained stale timelines re-read from Gmail and fixed. Leak scan clean except "Joseph" and "umpire fee" inside pre-existing timeline text (no staff names beyond the owner, no dollar figures). Fix needed in config: add labelName "A. Queen" to Austin Queen; roster reps missing from Strong House Pro reps[] (George Jackson, Gavin Alvarado, Edgar Zuniga, Sean Adams and others) cause ~27 unassigned files.
2026-10-19 | ~172 pages refreshed (79 company, 33 Stronghouse rep, ~60 Linear rep) | 0 created | ~1780 file entries (joint cards counted per page) | new clients: none (11 candidates had no open cards, removed) | empty: Holden Roofing, VP Realty Services, Garritt Doyle (SHP), Sean Roberts (Linear)
2026-10-26 | 168 pages refreshed (existing shareIds), 2 created (Sprout Roofing FruIrgFy, KKP Firm xNeXMiQ0) | ~1734 file entries (joint cards counted per page) | new clients: Sprout Roofing (2 cards), KKP Firm (1 card), display names are guesses | empty, page untouched: Holden Roofing, VP Realty Services, Sean Roberts (Linear), Garritt Doyle (SHP) | unassigned: 26 Linear page, 35 Stronghouse page (Linear 49/75 and SHP 30/65 residue cards resolved by email) | NOT refreshed (EditSite denied by permission classifier, pages still show prior content): Remys Roofing (D9yHIakD), Now Roofing (hk3QMzCw), Rush Builders (Ja8smZ2o), TCB Elite Fleet (93IB0fH1), The Lawgical Firm (FsAQgx8X); built pages are in work/pages/. No Stress (448 files) and Legacy (168) published chunked with matching bytes. Stage-map gap: list "Scheduled - once every 2 weeks" maps to Inspection scheduling but a card there had an estimate out for approval. Several rep-attribution calls to review (non-roster handlers assigned to Rusty Coffman).
2026-11-02 | 172 pages refreshed (existing shareIds: 60 Linear, 34 Stronghouse, 78 company), 0 created | ~1195 file entries excluding No Stress and Legacy | new clients: none (15 candidate labels had no open cards) | empty, page untouched: Holden Roofing, VP Realty Services, M and M Build Group, Sean Roberts (Linear), Garritt Doyle (SHP) | unassigned: 30 Linear page, 36 Stronghouse page | NOT refreshed (worker could not pull/retype ~450 and ~170 files in one run, pages still show prior content): No Stress Claims (JTSciawp), Legacy Roofing (do5DL1Om); needs a dedicated chunked run. Stage-map gaps (fell to New / intake): "Files with issues", "Need to send to out of town attorney", "Reschedule claims"; "Scheduled - once every 2 weeks" still maps to Inspection scheduling wrongly. Config: added labelName "A. Queen" to Austin Queen (Linear). Live GetSite diff only spot-checked (byte counts matched on all published pages); freshness gate not run (pages use list-based status text, no Gmail timelines).
2026-11-09 | 174 pages refreshed (existing shareIds: 82-2 company incl. No Stress 455 files and Legacy 189 via chunked publish, 59 Linear rep + Linear unassigned, 33 Stronghouse rep + Stronghouse unassigned), 2 created (DVM Roofing hwT5ETFK, JS Roofing and Construction LLC GW2dVmG2) | ~1850 file entries (joint cards counted per page) | new clients: DVM Roofing (2 cards), JS Roofing and Construction LLC (2 cards), display names are guesses | empty, page untouched: Holden Roofing, VP Realty Services, M and M Build Group, Sean Roberts (Linear), Garritt Doyle (SHP) | unassigned: 57 Linear page, 37 Stronghouse page (Linear pass0 379/pass1 11/pass2 7; SHP pass0 80/pass1 36/pass3 2) | Stage-map gaps (fell to New / intake): "Files with issues", "Reschedule claims", "Roofing company inquires"; "Umpire invoice paid" maps to In umpire (umpire matcher precedes paid); "Out of state - will send to attorney" shown as Referred out | Config: ~25 Stronghouse-side staff missing from Strong House Pro reps[] (Kevin Hauter, Ryan Olson, Garrett Lucas, Gavin Alvarado, Edgar Zuniga, George Jackson, Jake Mathew, Sean Roberts, etc.) and ~12 from Linear reps[] cause most unassigned files | Live GetSite diff only spot-checked (agents compared byte counts; Legacy and No Stress verified byte-exact); freshness gate not run (pages use list-based status text, no Gmail timelines).
2026-11-16 | 0 pages refreshed | 0 created | NOT RUN: Send MCP server required authentication (connector not authorized in this session), so no EditSite/CreateSite was possible; no pages built, no Trello reads beyond none, no email sent | all ~174 live pages still show 2026-11-09 content, share URLs unchanged | action: re-authorize the Send connector in claude.ai connector settings, then re-run
2026-11-23 | 0 pages refreshed | 0 created | NOT RUN: Send MCP server refused its existing sign-in (2nd week running), so no EditSite/CreateSite possible; no pages built, no email sent, no Trello writes | all ~174 live pages still show 2026-11-09 content, share URLs unchanged | roster diff (read-only): new client Denham Property and Injury Law Firm (2 open cards, display name is a guess, shareId null, page to be created next run); 41 other unmatched labels showed 0 open cards via trelloSearch (incl. rep labels like Zach Khan, which is suspect, so search counts not trusted) | action: re-authorize the Send connector in claude.ai connector settings, then re-run
2026-11-30 | 0 pages refreshed | 0 created | NOT RUN: Send MCP server refused its existing sign-in (3rd week running), so no EditSite/CreateSite possible; no pages built, no email sent, no Trello writes | all ~174 live pages still show 2026-11-09 content, share URLs unchanged | carried over: Denham Property and Injury Law Firm still has no page (shareId null, display name unconfirmed) | action: re-authorize the Send connector in claude.ai connector settings, then re-run
2026-12-07 | 0 pages refreshed | 0 created | NOT RUN: Send MCP server refused its existing sign-in (4th week running), so no EditSite/CreateSite possible; no pages built, no email sent, no Trello writes | all ~174 live pages still show 2026-11-09 content, share URLs unchanged | roster diff (read-only, list_labels + per-label open-card tally): new clients Spartan Roofing (2 open) and Miller Storm Roofing & Reconstruction (1 open) added to config with shareId null, display names are label text; unmatched label "Kansas" has 1 open card, looks like a market label, NOT added (confirm and add to nonClientLabels); carried over: Denham Property and Injury Law Firm still has no page | action: re-authorize the Send connector in claude.ai connector settings, then re-run
2026-12-14 | 0 pages refreshed | 0 created | NOT RUN: Send MCP server refused its existing sign-in (5th week running), so no EditSite/CreateSite possible; no pages built, no email sent, no Trello reads or writes | all ~174 live pages still show 2026-11-09 content (5 weeks stale), share URLs unchanged | carried over: Denham Property and Injury Law Firm, Spartan Roofing, Miller Storm Roofing & Reconstruction still have no page (shareId null, display names unconfirmed); "Kansas" label still not classified | action: re-authorize the Send connector in claude.ai connector settings, then re-run
