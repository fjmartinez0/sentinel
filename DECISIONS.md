# Decisions log (continued)

Continues the numbered "Key decisions log" in PROJECT_HANDOFF.md (items 1-12). Newest last.
A decision here is only ever changed by adding a NEW entry that says it supersedes the old one.

13. **2026-09-20: The single-day price-move threshold for tracked names stays at 15%.** Decided by you
    when Tier 1 was built (Phase 6). The caveat from item 8 stands: NYT's real deterioration surfaced at a
    12-15% one-day drop, right at the edge, so a move like that would not escalate. The 10% earnings-surprise
    threshold is unchanged. Instead of changing the number, Tier 1 logs every near miss (80% or more of a
    threshold) so this can be revisited with evidence. Revisit after one earnings season of history; if 12-15%
    moves keep mattering, prefer adding a second trigger (guidance cut, repeated target cuts) over lowering the
    number. The rule and its reasoning also live in `tier1_rules.yaml`.

14. **2026-09-20: Funnel B (screen candidates) starter rule: dislocation AND conviction, capped per run.**
    PROPOSED by Claude and built as the default; not yet reviewed by you, so tune freely. A NEW candidate
    escalates to Tier 2 only if it shows at least one dislocation signal (52-week drawdown of 30% or more, or a
    one-day drop of 10% or more in the last 30 days) AND at least one conviction signal (an open-market insider
    buy in 90 days, an analyst upgrade in 30 days, or a consensus target 25% or more above the price), with at
    most 5 escalations per run. Reason: the earlier sketch ("insider buy, or upgrade, or no target cuts") would
    have escalated almost everything, since the screen already requires insider buying and buy-rated analysts.
    Resolves open item 1 of the handoff (Funnel B escalation depth) provisionally.

15. **Sep 2026: The scripts stay separate and are linked through shared files, not merged.** The calendar,
    the Finviz scanner, and (later) the analysis step share only `positions.yaml`, `research_log.yaml`,
    `research.db`, and small helper modules. Each database table has one writer. Stated by you when the
    database was designed.

16. **Sep 2026: `positions.yaml` is the master for structured position data; the ledger markdown stays the
    narrative.** When a trade fills or a target changes, edit `positions.yaml` first.

17. **Sep 2026: Phase 0 prep (Finviz Canadian-ticker check, Custom view, framework/scorecard text) is deferred.**
    Still open, and still needed before Phase 7: the sleeve definitions and the scoring rubric behind "18/20"
    were not in the handoff and must be supplied as `framework.md`.

18. **2026-09-20: Funnel B thresholds get a 10% tolerance band.** Requested by you after GEHC (29% below its
    52-week high) was rejected against a 30% rule. A signal within 10% of its threshold now counts, marked
    "borderline", and ranks below full-strength signals; set `borderline_ratio: 1.0` in `tier1_rules.yaml` to
    switch it off. Funnel B only: the Funnel A thresholds (15% move, 10% surprise) are unchanged, per item 13, and
    a value just under them is logged as a near miss. If you want a tolerance on Funnel A too, say so and add it
    as a new entry here.

19. **2026-09-20: Open question, target gap as the only conviction signal.** In the first real run OLED escalated
    on a consensus target 46% above its price alone. Sell-side targets lag a falling price, so that gap is close
    to automatic for a stock that has fallen a lot. Recommendation: set `target_upside_counts_alone: false`
    (a target gap can support and rank a candidate but not qualify it). Left as `true` until you decide.

20. **2026-09-20: Daily prices come from Finviz, not FMP.** `--fmp-check` showed the FMP plan serves quotes and
    daily history only for a few symbols (AAPL answered; NYT, QTWO and ATRL.TO were refused as "not available
    under your current subscription"). `scan_finviz_candidates.py --quotes` fetches Price and the day's change
    for all US tracked names and NEW candidates in about two requests, and stores them in `price_history`.
    FMP is still used for the earnings calendar. Canadian names have no daily price source until one is found.

## Design decisions taken during the build (Sep 2026)

These were made while building Phases 1-6 and were not written down at the time. Each was either instructed by
you, agreed by you when proposed, or (marked "Claude's default") built as a sensible default for you to change.

21. **The ledger snapshot is Aug 28, 2026 and is the latest one; refreshing it was deferred.** `positions.yaml`
    carries an `as_of` date and the calendar warns when it is more than 14 days old. Several dated gates in it
    (CHWY Sep 2-10, HUBS Sep 17) have already passed with no outcome recorded.

22. **One database file, `research.db`, in the project folder.** It must stay out of iCloud, Dropbox and OneDrive
    (sync clients can corrupt SQLite; `db.py` warns). WAL mode. Schema changes are additive numbered migrations in
    `schema.sql`, each in one transaction; a database newer than the code is refused. Tickers are keyed by the
    FMP-style symbol (`ticker`) with the Finviz spelling kept (`finviz_symbol`); no symbol overrides are guessed.

23. **Ingestion stores what was observed, uninterpreted.** Scanner rows and dossiers are stored as raw strings
    (Finviz's own formatting). Judgment (routine vs discretionary insider selling, "is this a dislocation") belongs
    to Tier 1 rules and the future Tier 2, never to ingestion.

24. **One writer per table**, with one honest exception: `price_history` is written by the scanner (`--quotes`,
    Finviz, the default) and, only if you opt in with `--fmp-history`, by the calendar (FMP).

25. **The CSV stays as the human copy; the database is the machine path.** The CSV is written first and a database
    failure never blocks it (same for the calendar page). Nothing reads the CSV except you (and `--import-csv`).

26. **Scanner tagging.** Every hit is tagged HELD / WATCH (from `positions.yaml`) or a `research_log.yaml` status, else
    NEW. `positions.yaml` wins any conflict. Runs imported from old CSVs are not tagged automatically (today's
    ledger applied to an old run would mislead); use `--retag`. "New / dropped since last run" compares like for
    like (same filter string) and flags an imported-CSV baseline as weaker.

27. **`research_log.yaml` is seeded from ledger sections 2-6 (73 names)** and is your judgment record, only
    transcribed. Not seeded because the handoff never names them: the July 2026 semiconductor/AI-capex basket (19
    names) and the gold/silver miners (10). SOFI and RDDT are on the ledger's reject lists AND the watch list; watch
    wins. Only CSGP was seeded for "CSGP/CSGO". Canadian tickers use the `.TO` suffix.

28. **The Finviz dossier stage** reads a quote page per name. Off unless asked (`--dossier` / `--dossier-only`);
    NEW names only by default (`--tracked`, `--held`, `--watch`, `--tickers` widen it); at most 12 pages per run; a
    good snapshot under 7 days old is reused; it stops after two unreadable pages in a row; failed parses are stored
    with `parse_ok = 0` and the page saved to `dossier_debug/`; Canadian tickers are skipped (Finviz is US-only).
    The parser lives in its own module (`finviz_quote.py`) and recognises tables by their contents, not CSS classes.

29. **Calendar and the database.** The calendar reads scanner results (NEW candidates as a fourth event kind,
    dossier summaries, "changed since last snapshot" badges, FMP date-move flags) and saves its own history for
    tracked names only (not the S&P 500). `--share` never reads or writes the database and never includes positions.
    `--offline` never writes and reads a database only if you name one. With no database the page is exactly as it
    was before this feature (verified against the previous version). A copy of `positions.yaml` (with cost basis)
    is saved to the database only when it changes; treat `research.db` as private.

30. **Calendar page rules.** A held name's card leads with its decision test (the gate) or, if none is written, a
    prompt to write one. Flags: GTC price vs target mismatch, fractional shares that cannot carry a GTC, ledger date
    vs FMP date (FMP's `confirmed` field is not proof), passed gates with no recorded outcome, price missing. The
    "recently reported" table applies the 10% surprise rule. Ledger gates that are not earnings appear as events.

31. **Tier 1 is mechanical and logs everything.** No Claude call. Near misses (80% or more of a threshold) are
    logged in `tier1_runs` and listed by `--near-misses`. A move only counts as single-day if measured that way
    (Finviz's own day change is read directly; plain closes more than 4 days apart are not compared). Earnings
    surprises come from the calendar's latest numbers for each print. Each event escalates once (unique key), so
    re-running never duplicates. Funnel B: a NEW candidate with a stored dossier needs a dislocation signal AND a
    conviction signal, at most 5 per run, and is not re-escalated within 30 days unless it shows new evidence.
    Escalations wait in a queue (`open` / `done` / `dismissed`) for a Tier 2 look.

32. **Daily prices come from Finviz and only ever as closes.** `--quotes` stamps the right trading date: after 4 pm
    New York time it is today; before 9:30 am or on a weekend it is the previous session; while the market is open
    it refuses (the price would be intraday). US holidays are not modelled. Tier 1 only sees a move on a day
    `--quotes` ran, so it needs a daily run. Canadian names have no daily price source yet.

33. **FMP is used for the earnings calendar only.** Quotes and history are opt-in (`--fmp-quotes`,
    `--fmp-history`) because the plan refuses most symbols; `--fmp-check` diagnoses this. When FMP refuses, US
    tickers are tried first and only US refusals count toward giving up.

34. **Holding cards use the stored Finviz close** (at most 5 days old) when there is no live FMP quote, then the
    ledger price. A live quote takes precedence.

35. **Diagram conventions.** Teal = Python code, amber = files you edit by hand, gray = files the code creates,
    plain outlined box = outside service, dashed outline or arrow = planned / not built, numbered badges = order in
    one cycle. Do not change a diagram's layout without saying so. The diagrams are currently out of date (they
    predate Tier 1, the dossier, the quotes mode and the calendar's database features); the handoff file tells the
    next assistant to redraw them first.

36. **Build phases.** 0 prep (deferred by you) - 1 database - 2 scanner saves runs - 3 research log and tagging - 4
    dossier fetch - 5 calendar reads the database - 6 Tier 1 - 7 analysis script with the Claude API (needs
    `framework.md`, an API key, credits and a spend limit) - 8 run it as a routine (scheduling, logs, backups).
    Phases 1-6 are done. Claude recommends Phase 8 before 7.

37. **Rules for the future Tier 2 (not built).** Verdicts use the ledger's vocabulary (watch / held / disqualified /
    parked) plus a numeric fit score; every hard date or figure must carry a source URL or be rejected; no
    binary-catalyst predictions (item, standing non-goal); it never edits `positions.yaml` or places orders; token
    and search caps apply and cost is logged; you decide. It is a separate script, in line with item 15.

38. **Company names in `positions.yaml` and `research_log.yaml` for tickers the ledger did not name (the Canadian
    ones and several others) were filled in from Claude's general knowledge.** Verify them.

39. **Testing approach.** The assistant's sandbox cannot reach FMP, Finviz or the Anthropic API, so network code is
    tested with mocks and fixtures (including your real PSN page) and then verified by you on the first real run.
    A first real run of new network code doubles as its probe: it is built to save the page and describe any
    surprise instead of failing silently.

40. **2026-09-20: Resolves item 19. `target_upside_counts_alone` is now `false`.** A consensus-target gap can
    support and rank a Funnel B candidate but cannot qualify it alone (OLED-style escalations stop; a candidate
    now needs an insider buy or an analyst upgrade as its conviction signal). This follows the recommendation
    in item 19 and was applied by Claude when you said this should not be a manual step. It was not argued on
    the merits by you, so treat it as provisional: to reverse it, set the flag back to `true` in
    `tier1_rules.yaml` and add a new entry here. The rules file version goes from 2 to 3 so the audit log
    (`tier1_runs`) can tell runs made under the old and new settings apart.

41. **2026-09-20: Phase 8 is a Python orchestrator, not shell scripts.** `run_pipeline.py` (daily, weekly, backup, status,
    selfcheck) runs the existing programs as separate subprocesses, so item 15 stands. launchd user agents start it:
    daily Mon-Fri 16:30 New York time, a retry Tue-Sat 08:15 (Finviz still shows the previous close before the open),
    weekly Sunday 09:00. `install_schedule.py` installs and removes it. A step that fails, hangs or stores nothing never
    stops the steps after it. Exit code 0 = OK, 1 = warnings, 2 = a failure.

42. **2026-09-20: Success is judged from the database, not the exit code.** The programs exit 0 even when they store
    nothing (the first `--quotes` run did). So the runner checks that the tracked US names have the expected close
    (FAIL under 90%), that a scan saved a NEW run, that the calendar page was rewritten, and that the backup passes
    `PRAGMA integrity_check`. Failures, new Tier 1 escalations and missed runs raise one macOS notification; every run
    writes `logs/*.log` and `logs/status.json`; `python3 run_pipeline.py status` shows it all. A missed daily price
    cannot be filled in later (Finviz shows only the latest close), which is why the morning retry exists.

43. **2026-09-20: Operating conditions.** Weekly backups use SQLite's backup API into `backups/db/` (newest 8 kept).
    The FMP key is read from a private `.env` (mode 600) because launchd jobs have no shell environment. The Mac must
    not sleep (`sudo pmset -a sleep 0`) and you must be logged in (these are user agents). Scheduled jobs on macOS
    cannot read Documents, Desktop or Downloads without extra permission, so the project folder should live elsewhere;
    the installer's self-check tests this through launchd itself.

44. **2026-09-26: The project is named Sentinel; every script renamed under a `sentinel_` prefix.** Reason:
    generic names like `db.py` and `tier1.py` were becoming hard to track across a growing file set and risked
    colliding with other Python projects on import. Old name -> new name, one-for-one, no logic changed beyond
    the cross-references each rename required (imports, the orchestrator's `SCRIPTS` dict, the installer's
    `REQUIRED_FILES` list and its launchd `ProgramArguments`, every docstring and help line naming another
    file). Old->new: `db.py`->`sentinel_db.py`, `schema.sql`->`sentinel_schema.sql`,
    `finviz_quote.py`->`sentinel_finviz.py`, `scan_finviz_candidates.py`->`sentinel_scan.py`,
    `generate_earnings_calendar.py`->`sentinel_calendar.py`, `tier1.py`->`sentinel_tier1.py`,
    `tier1_rules.yaml`->`sentinel_tier1_rules.yaml`, `run_pipeline.py`->`sentinel_pipeline.py`,
    `install_schedule.py`->`sentinel_schedule.py`, `probe_quote_page.py`->`sentinel_probe.py`. Test files
    renamed to match (`test_sentinel_*.py`). **Not renamed:** `positions.yaml`, `research_log.yaml`,
    `research.db`, `.env`, `DECISIONS.md`, the ledger and framework `.md` files, and
    `generate_earnings_calendar_v1.py` (a frozen historical test fixture, not an active script). Entries above
    this one use the old names; this entry is the mapping to read them by.

45. **2026-09-26: Project folder moved, from `/Users/fernandomartinez/Documents/python_projects/first_project` to `/Users/fernandomartinez/personal_projects/sentinel`.** Was under `~/Documents`, which macOS restricts for scheduled jobs and which iCloud's "Desktop & Documents" sync (if enabled) can silently corrupt a SQLite database mid-write (Decision 22's warning, never fully closed out). Done by
    `relocate_to_sentinel.py`: research.db, positions.yaml, research_log.yaml, .env, logs/, backups/, and
    DECISIONS.md itself were copied over as-is (never overwriting anything already at the destination); the
    schedule was uninstalled from the old location and reinstalled from the new one. The old folder was left
    untouched, nothing deleted -- delete it yourself once `sentinel_pipeline.py status` looks right from the
    new location.

46. **2026-09-26: Log reconciliation -- three decisions restored, number collision explained.** Three
    decisions made in earlier chats were only ever written to a working copy of this file, never to this
    one. When `sentinel_rename` and `relocate_to_sentinel.py` appended here, the file ended at 43, so they
    took numbers 44 and 45. As a result, PROJECT_HANDOFF.md and the diagrams (`orchestration_v1.svg`,
    `system_overview_v3.svg`) use different numbers from this file. Mapping, handoff/diagram number ->
    where it lives now: "Decision 44" (publishing) -> 46a below; "Decision 45" (iPhone notifications) ->
    46b; "Decision 46" (framework ready) -> 46c; "Decision 47" (rename) -> entry 44 of this file.
    Items 1-12 live in the older PROJECT_HANDOFF.md, not in the current handoff package.
    (a) **Publishing: built, off.** `sentinel_pipeline.py` can publish the `--share` calendar page to a
    web folder or, since 2026-09-21, commit and push it to a git remote for GitHub Pages. A privacy check
    refuses cost basis, GTC orders and notes. Nothing is published until `publish-dir` is run once.
    Standing recommendation: the shareable page only. FMP's terms for republishing earnings dates were
    never checked.
    (b) **iPhone notifications: designed, not built, deferred by you on 2026-09-26.** Two options:
    ntfy (push to the phone on FAIL/WARN or a new escalation, mirroring the macOS alert) and
    healthchecks.io (a dead-man's switch that alerts when an expected run never checks in, e.g. the
    Mac is off). No choice made.
    (c) **Framework: `Investment_Strategy_Framework.md`, revised 2026-09-25, is the `framework.md`
    that items 17, 36 and 37 require for Phase 7.** Open conflict: the handoff replaced item 37's
    "numeric fit score" with a written verdict, but framework section 1 (revised the same day) now
    requires the four scores to be recorded. Claude's proposal: Tier 2 outputs both, the verdict in
    ledger vocabulary plus the four sub-scores as proposals you confirm. Not yet decided by you.

47. **2026-09-26: First manual review of the Tier 1 queue (escalations 1-4, all Funnel B from the
    2026-09-20 scan).** AMRZ -> watch (Sleeve 1, gate: Q3 print 2026-10-27). COO -> watch (Sleeve 1B
    candidate, needs a dated corporate action from the Jana activist campaign). BMI -> dismissed
    (chronic multi-quarter decline, framework 1A check 2; re-add after two straight quarters of
    year-over-year sales growth). OTF -> dismissed (a BDC: the screen's margin, P/FCF and debt filters
    are not meaningful for it, and the framework has no rules for credit vehicles). AMRZ and COO added
    to `positions.yaml`. Findings, PROPOSED and not built: (1) Tier 1 should count distinct insiders,
    not transactions -- AMRZ's "13 buys" were almost all one buyer, the CEO; (2) exclude BDCs and
    other credit vehicles from Funnel B; (3) Tier 1 has no chronic-decline check, which is correctly
    left to Tier 2 (BMI shows why it is required). These four are the first calibration set for
    Phase 7. Also confirmed: "tracked dossiers: 0 page(s) stored" on 2026-09-26 was the 7-day
    snapshot reuse (item 28), not a failure; the status line should say "reused N" (proposed).

48. **2026-09-26: Framework sync; Tier 2 deferred.** `Investment_Strategy_Framework.md` updated (the
    previous version, if present, backed up as `Investment_Strategy_Framework_backup_2026-09-25.md`).
    Brings the framework in line with changes the ledger had already made and with Sentinel running.
    Decided by you: (1) the index rule is a presumption, not an exclusion, and covers the top-15 QQQ
    names AND every S&P 500 constituent, because you hold both index funds; accepted side effect: most
    Large-cap screen hits need a named, dateable catalyst before they are scored. (2) The +20% exit
    floor binds new entries and new targets; existing GTC orders below it (ATRL, EFN, ALB, MELI, DUOL,
    plus ASML's target) are re-checked at each position's next earnings. (3) Tier 2 (Phase 7) is
    DEFERRED: Tier 1 produced 4 escalations in its first week, few enough to review by hand in a Claude
    chat; revisit when the queue regularly outgrows one session. Its output format (verdict and/or
    scores) stays undecided until then. This supersedes item 36's "Phase 7 is next". Also written in:
    count distinct insiders, not transactions; BDCs and credit vehicles out of scope; the screen
    description now matches the Aug 22 verified filters, with `sentinel_scan.py` as the authority
    (not yet cross-checked against it).

49. **2026-09-26/27: Tier 2 built and calibrated (reverses item 48's deferral).** `sentinel_tier2.py` reviews Tier 1
    escalations with Claude (claude-sonnet-5, Anthropic API, web search, streamed), writes reviews to `reviews/`
    and the `tier2_reviews` table (schema migration 7). Advice only: never closes alerts, never edits files, never
    trades. Output: verdict plus the four scores. Spending rails: 5 names per run, 10 searches per name, $15/month
    budget, prepaid credits with auto-reload OFF as the hard cap. Real cost so far: about $0.50 per name ($2.54 total
    including one lost timed-out call, which led to switching to streaming). Calibration PASSED 4/4 on 2026-09-27
    (AMRZ watch, COO watch, BMI dismiss, OTF dismiss), BUT the answers were visible to it at the time (framework
    section 10 and positions.yaml), so it is weak evidence: for the first 2-3 weeks every live review is also checked
    by hand in a Claude chat. Fixed since: section 10 no longer holds the answers, and calibrations no longer see
    positions.yaml. These four names are now framework precedents, so any future calibration needs NEW names.
    Correction: item 47's claim that AMRZ's insider buying was "almost all the CEO" was WRONG; SEC filings show at
    least seven executives buying in Aug-Sep 2026. Framework updated: that example corrected; trivial purchases
    excluded from insider counts; section 1A check 3 clarified so a securities class action alone does not
    disqualify a name. Known, unrelated: one Tier 1 test (K7 re-escalation) was already failing before this work.

50. **2026-09-27: The weekly run moves to Saturday 09:30 ET and now includes Tier 2; every run sends a
    summary notification.** Reason: reviews should be ready on the weekend, so orders can be placed on Sunday
    before Monday's open (use limit orders: weekend orders fill at the open, which can gap). Weekly job:
    scan + dossiers -> tracked dossiers -> Tier 1 -> Tier 2 -> backup (was Sunday 09:00, without Tier 1/Tier 2).
    Tier 2 never runs in the daily job, because every review costs money; weekday alerts wait for Saturday.
    Every run sends ONE macOS notification (tickers and verdicts only, never money); the 08:15 retry stays
    silent unless something failed or is new, so silence on a weekday means the run did not happen. Tier 2
    success is judged from the tier2_reviews table, not its exit code. The installer and selfcheck now also
    require sentinel_tier2.py, the framework file, the anthropic package and ANTHROPIC_API_KEY.
    Notifications are Mac-only; iPhone (ntfy) still undecided. Framework sections 6, 6A and 10 updated.

51. **2026-09-27: iPhone notifications via ntfy (resolves the ntfy half of item 46b).** Every run's one-line
    summary also goes to a private ntfy.sh topic the iPhone app subscribes to (the topic name, stored in .env,
    works like a password: long and random, made by `python3 sentinel_pipeline.py phone`). High priority for
    failures and new alerts, normal for the daily all-clear; tickers and verdicts only, never money. A phone
    that cannot be reached never breaks a run. `phone --new` replaces the topic; `phone --off` stops it.
    healthchecks.io (a dead-man's switch for the Mac being off) was NOT added: the daily message already
    makes silence meaningful. Revisit if missing messages go unnoticed.

52. **2026-10-04: Earnings data moves from FMP to Alpha Vantage; secrets masked everywhere.** From Oct 1 FMP
    answered "402 Payment Required": its earnings calendar is now a paid feature. Every weekday's calendar step
    FAILED, and the error text carried the FMP key (in the request URL) into notifications sent to ntfy.sh.
    Now: (1) the calendar gets upcoming earnings from Alpha Vantage's free EARNINGS_CALENDAR (one request a day,
    all US companies, 3 months ahead) and, for tracked US names that reported in the last 5 days without a result
    yet, actual vs estimated EPS from EARNINGS (at most 6 per run, 13 s apart). About 3-8 requests a day against
    a free limit of about 25. Revenue surprises are no longer available, so Tier 1's 10% rule works on EPS only.
    (2) If Alpha Vantage fails or the daily limit is reached, the page is made from the dates the last run
    stored and the pipeline reports WARN, not FAIL. (3) The pipeline masks secrets before anything is logged,
    stored in status.json or notified: key=value pairs in web addresses, Anthropic keys, and the literal value
    of every key or topic in .env. (4) FMP is optional (only the --fmp-* extras); the calendar's required key
    is ALPHAVANTAGE_API_KEY, saved with `python3 sentinel_pipeline.py av-key`, checked with
    `python3 sentinel_calendar.py --av-check`. Known small loss: past S&P 500 reports drop off the page once
    their date passes (Alpha Vantage's calendar only looks forward); tracked names keep theirs.

53. **2026-10-10: The schedule was off Oct 2-10 without anyone noticing; fixes so it cannot happen silently.**
    Cause: to stop the Oct 3 Saturday run, the schedule was uninstalled (one of two options Claude offered),
    and the Alpha Vantage install steps (item 52) never said to reinstall it; `sentinel_schedule.py --selfcheck`
    only tests, it does not reinstall. No runs Oct 3-9: no prices, alerts or notifications. The code was not at
    fault (a daily job run in a bare, launchd-like environment worked). Fixes: (1) `status` now starts with
    "Schedule: ON" or "Schedule: OFF ... NOTHING runs automatically" (checked with launchctl) and reports weekdays
    missed since the last daily run. (2) `python3 sentinel_pipeline.py skip weekly` (or `skip daily`) skips only
    the next run of that job, sends a "skipped as you asked" notification, and clears itself; `skip --off` cancels.
    Use this instead of uninstalling. (3) `--uninstall` now warns that nothing runs until reinstalled. (4) Secrets
    left in old status.json entries are masked on the next write. (5) Calendar wording "FMP has" became "the
    earnings source has". Rule for future instructions: any step that turns the schedule off must be paired with
    the step that turns it back on.

54. **2026-10-18: Finviz redesigned its screener; prices and the Saturday screen failed Oct 17, fixed Oct 18.**
    From Oct 17 08:15 the screener pages (used for daily prices and the Saturday screen) came back with no
    <table>: the results are now a `<div role="grid">` with header and cell roles. pandas fell back to a parser
    that is not installed and the whole step crashed with a misleading "install html5lib" error, so the
    Oct 17 daily prices and the Saturday screen stored nothing (Tier 2 that day only reviewed names already
    open). Not a block: the saved page held every price. Fixes: (1) `find_result_table` reads the new grid
    first (header labels become the same column names as before, cell text unchanged, ticker from the cell's
    `data-ticker`, so the doubled-letter fix is not applied there, which would have turned AAL into AL), and
    still reads the old table. (2) A page with no table returns nothing instead of crashing, and is saved to
    probe_out/ with a PROBLEM line. (3) The screen stops if Finviz ignores the page offset (it would otherwise
    fetch the same page 10 times). Verified on the Mac Oct 18: 34/34 prices, screen 18 candidates x 55 columns.
    The real Oct 17 page is kept as QUOTES_grid_page1.html for the tests. Same day: BMI and OTF added to
    research_log.yaml as disqualified (BMI dismissed twice by Tier 2; OTF is a BDC, out of scope), so they stop
    being re-reviewed.

55. **2026-10-18: Tier 2 moved from the API to the Claude Pro subscription (the investor's decision).**
    Claude recommended staying on the API (Pro limits are shared with chat; an unattended run can hit them;
    login expiry). The investor chose the subscription to stop spending credits. How: `claude -p` (Claude Code
    non-interactive mode) authenticated with the documented long-lived token from `claude setup-token`
    (CLAUDE_CODE_OAUTH_TOKEN, valid one year, stored in .env by `python3 sentinel_tier2.py --save-token`).
    Same rules, framework, message, verdicts, calibration and <result> block as the API path; only WebSearch is
    allowed, no prompts, no saved session, no MCP servers, an empty working folder and a private config folder
    (.claude_tier2/). Every API credential is removed from that process's environment, because Claude Code
    uses an API key over the subscription when both are present. Reviews are stored at $0 (the review file shows
    what the API would have cost). If the plan's usage limit is hit, the run stops and the remaining names stay
    open for the next run (not recorded as failed). Switch with `--use-api` / `--use-subscription`;
    `--sub-check` proves it works. The API key and code remain as the fallback. Renew the token before
    Oct 2027 (`claude setup-token`, then `--save-token`). Pending: recalibrate once on the subscription.

56. **2026-10-18: First calibration on the subscription; COO answer changed; reviews get their own tab in the tracker.**
    (1) The subscription calibration matched on AMRZ, BMI and OTF and differed on COO (Tier 2 dismiss 11/20 vs the
    investor's Sep 26 watch 12/20). Same facts both times; the split was the section 1A(b) rule. Tier 2 counted the
    Sep 10 cut as the fourth guidance cut in two years (the BSX/ZTS repeated-cut precedent); the investor had weighed
    JANA's activist letter and three directors' buying more heavily. Claude judged Tier 2's reading more faithful to the
    framework as written, and the investor accepted it: COO's answer is now dismiss, and COO goes into
    research_log.yaml as disqualified with Tier 2's re-add condition (two clean quarters, or a concrete JANA outcome).
    Rule kept: never re-run a calibration hoping it flips. (2) The "0 searches" on subscription reviews was a counting
    bug, not missing research (each review cited 4-8 sources); searches are now counted from Claude Code's WebSearch
    calls (stream-json output), and the duplicated Sources list in the review file was removed. (3) The tracker
    (earnings_calendar.html) now has two tabs: Calendar | Weekly reviews. The second is tier2_reviews.html, written by
    sentinel_reviews_page.py from research.db (no network): one section per week, newest open, a summary table, then a
    card per name with verdict, score bars, gate and date, re-add condition, the 1A checks, sources, the full review
    rendered, whether the alert is still open and the exact command to close it; calibration runs kept apart. Rebuilt
    by the weekly job after Tier 2 and by the daily job after Tier 1. The shareable page has no reviews tab, and the
    reviews page is local only (it quotes the investor's gates). The markdown files in reviews/ are still written,
    as the record. Note: CRWV is on the watch list (Sleeve 2), not held, so its at_risk verdict needs no order.

57. **2026-10-18: Sentinel moves to the scheduled-pipeline blueprint; one PUBLIC GitHub repository; full data published.**
    The investor supplied a blueprint (scheduled AI pipeline on a home Mac: git as the audit trail, a static site on
    GitHub Pages fed by JSON, GitHub Actions as a second validation gate, a deterministic checker of the AI's claims,
    a coverage check). Adopted: git, Actions as second gate, static index.html + JSON, checker (prices, earnings
    dates, index membership in Tier 2 reviews; flags only, never changes a verdict), coverage check (90% prices, all
    5 Finviz views, 3+ searches per review; quiet note). Not adopted: separate ntfy topics, standard-library-only
    rewrite, the whole dataset as JSON (SQLite stays the source of truth; the site gets an exported subset).
    Repository: `fjmartinez0/sentinel`, public, one repo for code, framework, decisions, positions.yaml,
    research_log.yaml, reviews/ and (stage 2) the site; site at https://fjmartinez0.github.io/sentinel/.
    **Privacy rule changed by the investor's explicit choice:** "there is nothing confidential here", so the site and
    the repo publish everything, including holdings, share counts, cost basis, accounts, gates and resting orders
    (Claude noted that git history is permanent and public). This replaces the "tickers and verdicts only" rule of
    44/46a/52 for the repo and the site; notifications keep that rule. **Never published, enforced in code:** `.env`
    (keys and tokens), research.db, logs, backups, `.claude_tier2/`. `sentinel_validate.py --secrets` refuses any file
    holding an .env value, an Anthropic or GitHub token, or a forbidden file; it runs as a git pre-commit hook
    (`.githooks/pre-commit`, `git config core.hooksPath .githooks`) and, from stage 2, in GitHub Actions.
    Current site design kept (not the blueprint's). Stages: 1 git + repo (this entry), 2 site + Actions + pipeline
    publish step, 3 checker + coverage (+ one recalibration, because Tier 2's result gains three fact fields),
    then the scoreboard tab. The old OFF publishing feature will be removed in stage 2.

58. **2026-10-18: Stage 2 of 57 built: the public site, GitHub Actions as the second gate, publishing after every run.**
    `site/index.html` is one static page (the current design, both tabs: Calendar | Weekly reviews) that loads
    `site/data/calendar.json`, `reviews.json` and `meta.json`. The calendar (`--site`) and the reviews page (`--site`)
    write their JSON with the same rendering code as the local pages (HTML fragments built and escaped in Python), so
    the site looks identical; the public version drops the "Local use only" banner. The JSON files carry no run
    timestamp, so git shows a change only when the data changed; `meta.json` holds the run time and job (proof of life
    on the page). New pipeline step "site" (daily and weekly, after the reviews page): `sentinel_publish.py` stamps
    meta.json, runs `sentinel_validate.py --site`, commits ONLY `site/data/` and `reviews/` (never files the investor
    edits; refuses if the investor has other files staged, is on another branch or mid-merge), and pushes; a failed
    push is a WARN and goes up with the next run. GitHub Actions (`.github/workflows/pages.yml`) on every push: secret
    scan, site check, stamps `last_data_change` (excluding meta.json), deploys `site/` to Pages. ntfy notifications
    carry a Click link to the site (address worked out from the git remote). The secret scan now only treats .env
    names containing KEY/TOKEN/TOPIC/SECRET/PASS/AUTH as secrets (NTFY_SERVER or CLAUDE_BIN are settings). Diagrams
    redrawn and committed under `diagrams/`. Still pending in this plan: retire the local HTML pages and the old OFF
    publish feature once the site is confirmed (2b), then stage 3 (checker + coverage). Scan test now reads the
    as_of dates from the YAML files instead of hard-coding them.

59. **2026-10-24: Prices failed all week (Oct 19-23): Finviz added short labels to its column headers.**
    From Oct 19 every header in the screener grid carries a long and a short label ("Change %" + "Chg %"), so the
    header text read "Change %Chg %" and the quotes step found no "Price"/"Change %" columns: 0 prices stored for five
    trading days (newest close Oct 16), FAIL notifications twice a day; Tier 1 could not see any move that week, and
    the missed closes cannot be refilled. The Saturday screen still "worked" (it needs only Ticker) but stored mangled
    column names for run of Oct 24. Fix: `header_label()` reads aria-label, then the long-label span, then the text.
    The PROBLEM message now lists the columns it did find. The real Oct 24 page is a test fixture
    (`QUOTES_grid_page_oct24.html`). Lesson: a FAIL repeated over several days needs action the same day; consider a
    louder escalation when the same step fails three runs in a row (pending).

60. **2026-10-24: Daily news digest for the holdings, as a Holdings tab on the site.**
    The investor asked for a daily scan of news about the companies held, with a summary and the sentiment per stock.
    Tier 2 is not that (it only reviews flagged names, weekly). Claude pushed back once: daily headline sentiment is
    noisy and framework 6B says judge the gate, not the headline, so the digest leads with "does today's news touch
    the gate?" and shows sentiment as a label. Decisions: holdings only (11 US names), Canadian names skipped, and
    display only (never raises a Tier 1 alert). `sentinel_news.py` runs in the weekday 16:30 job (step "news", after
    the calendar); the 08:15 retry only does names still missing for that trading day. It reads each held name's
    Finviz page (reusing one fetched in the last 6 hours), keeps only headlines not used in the last 3 weeks (a first
    digest looks back 3 days), and makes ONE Claude Code call for all names with news (subscription, no web search,
    $0); names with no new headlines are stored as 'none' without Claude. Code validates the answer (known tickers,
    sentiment positive/neutral/negative, gate_relevant only if literally true); anything unusable is retried by the
    next run, never guessed. New table `news_digest` (migration 8, one row per name per day, never overwritten).
    `--site` writes `site/data/news.json` (last 60 days); the site's new **Holdings** tab shows each holding with
    today's chip, a 30-weekday colored strip, and on click the gate plus a day-by-day timeline (sentiment, reason,
    summary, headlines, Finviz link). The notification adds "News: TICKER sentiment (gate)" only for negative or
    gate-relevant days. Finviz's news parser now understands the "Today 09:45AM" label (the current day's headlines
    were dropped before). Diagrams: 13 tables, schema v8, the news step.

61. **2026-10-24: The news digest gets more sources: Alpha Vantage's news feed and a capped Claude web search.**
    Finviz alone gives a short list from a few wires and broke twice in October. Options offered: (A) Claude web
    search, (B) Alpha Vantage NEWS_SENTIMENT, (C) SEC EDGAR filings, (D) Google News feeds (advised against).
    Claude recommended B + C and warned that daily web searching costs Pro allowance; the investor chose A + B, with A
    limited to "list the headlines, then focus on the top 2-3 from more reliable sources". Built: each evening the
    candidates come from Finviz and Alpha Vantage (one request per holding, articles with relevance >= 0.3, with
    links; ~11 requests a day on top of the calendar's 3-8, under the free ~25), duplicates merged (the copy with a
    link wins). ONE Claude call for all holdings, WebSearch allowed but capped by the prompt (at most one search per
    holding, 11 in all) and by 16 agent turns; it picks the TOP 2-3 items per stock, preferring company releases,
    SEC, Reuters, Bloomberg, WSJ, FT, AP, CNBC, and bases the summary and sentiment only on those. Sentiment may now
    be "none" (no relevant news), which is never gate-relevant. Code keeps at most 3 top items, only http(s) links,
    and marks reliable sources by domain; the other candidates are stored as "considered". If Finviz or Alpha
    Vantage fails (blocked, daily limit), the run carries on with the rest and says so. The Holdings tab shows the
    top items as links with a "Reliable source" mark and the other headlines folded away. Every holding now goes to
    Claude daily (a quiet name may still be searched). `--check-sources` makes one Alpha Vantage news request to prove
    the free key includes news (Claude could not confirm this from the Alpha Vantage documentation page). News step
    time limit raised to 35 minutes.

62. **2026-10-24: Alpha Vantage news is a paid endpoint; replaced by Finnhub company news and SEC filings.**
    `--check-sources` on the Mac showed NEWS_SENTIMENT answers "This is a premium endpoint" for the free key, so
    source B of decision 61 is dropped (it would have wasted a request and logged a note every evening). The
    investor chose both replacements Claude offered: (1) **SEC EDGAR filings** (free, no key; the SEC requires a
    contact e-mail in each request's User-Agent, saved once with `--sec-contact` in .env and never published): the
    company's own 8-K, 6-K, 10-Q, 10-K, 20-F, 40-F filed since the previous digest, 8-K item numbers translated
    into words (e.g. 2.02 results of operations, 5.02 executive change, 4.02 earlier financials no longer reliable),
    with a link to the document; the SEC's ticker list is cached for 30 days in `cache/` (git-ignored). Filings
    reach Claude marked [OFFICIAL FILING] and normally rank in the top items; the Holdings tab marks them
    "Official filing". (2) **Finnhub company news** (free account and key, saved with `--finnhub-key` hidden prompt;
    the key travels only as a request parameter and never appears in errors): articles with links from many outlets,
    20 newest per holding, one request per holding paced for the free 60/minute. Without a Finnhub key it is skipped
    with a note. Claude could not open Finnhub's documentation to confirm company news is free; `--check-sources`
    now tests Finnhub (1 request) and the SEC (2 requests). Each source that fails is skipped for the rest of that
    run and named in the run's output; the capped web search (decision 61) is unchanged.

63. **2026-10-31: Exit targets rewritten (framework §1B): median analyst target, reset at every report, no longer measured from cost.**
    A holdings review on Oct 31 found the exit targets set in August no longer meant anything. The median held
    position needed +37% to reach its exit. ASML's target ($1,999.96) was its all-time high (Jun 30, 2026) copied to
    the cent; UBER's ($105) sat above its all-time high ($100.10). Two causes: almost every target was the mean
    analyst target on the day of entry, which §8 already calls structurally optimistic, and the Sep 25 floor
    (cost + 20%) tied each exit to the purchase price, so ALB needed +70% because it was bought at $131. Targets
    were also never revisited. The investor asked for the rule to change from now on. New §1B:
    (1) +20% becomes an entry hurdle, checked once; after entry, cost plays no part in the target.
    (2) Target = the lower of (a) the MEDIAN current 12-month analyst target (at least 5 analysts, dated within 90
    days, post-report where possible, individually listed) and (b) an optional own valuation (forward EPS or EBITDA
    x a stated multiple). Without (b), the target is (a) x 0.90. Recorded as `target`, `target_basis` (one line of
    arithmetic plus source and count) and `target_date` in positions.yaml; `stretch` retired (left empty).
    (3) Never a target: past price levels (all-time high, 52-week high, previous peak), the mean, one analyst, or a
    number picked between two others.
    (4) A target above the all-time high needs a one-sentence reason in `target_basis`.
    (5) Reset at every checkpoint (§6B step 3, after one full session), up or down, never on price alone.
    (6) Distance check after each reset: at or below the price means exit; more than 50% above means "distant",
    so re-score and hold on the thesis gate alone; distant twice in a row with the gate not passed brings the
    dead-money review forward.
    (7) Resting order = target rounded down, whole shares; fractional positions get a price alert.
    (8) Every held name carries a measurable thesis gate, rewritten before each report.
    §4's exit line now points to §1B and states that selling below the target "to take the gain" is not a
    recognised exit (context: the three exits since August, QTWO $69, ATRL C$89 and META $770, all filled below their
    written targets, while every position down 15% or more was held). Transition: placed orders stay until each
    name's next report; ASML, LBRT and SPGI (already reported) are reset when a current target list is pulled,
    the other seven after their Nov 3-4 reports. Code: none needed; Sentinel passes unknown positions.yaml keys
    through, and an empty `stretch` is simply not shown. Tier 2 reads §1B but does not set exits and its output
    format is unchanged, so no recalibration. Claude's caution, recorded: do not lower targets merely because prices
    fell; a new target must come from (a) or (b), never from today's price.

64. **2026-10-31: Targets set for the three names that have reported; holdings refreshed; Holdings tab gets a summary and closed positions.**
    (1) **Investor overrides, allowed by a new §1B line** (a target may be set LOWER than the rule's number, never
    higher, written "Override:" in `target_basis`): SPGI **$480** on 2 shares (the rule gave ~$500: the lower of a
    Street average of ~$523 from 23 analysts after the Oct 27 report and an own valuation of ~25.7x FY27 EPS ~$19.6;
    the investor judged $500 too high). LBRT **$20** on 17 shares: "exit as soon as possible without losing money"
    (cost $19.17; the rule gave $23.40 = Street $26 x 0.90). Claude pushed back once on LBRT: a break-even target
    anchors on cost, which decision 63 removes from the target, and an order 16.6% above the $17.15 price is not
    "as soon as possible" (selling at market would be). The investor kept $20. The real exit trigger stays the dated
    gate: exit at market, whatever the price, if the first 500 MW energy services agreement is not signed by Dec 31,
    2026 (management's own target) or if new shares are issued. ASML **$1,950** adopted from Claude's own valuation
    (~32x FY27 EPS ~$61; Street average ~$2,314), no resting order possible (fractional): price alert and manual
    sell. Investor's view: hold ASML. Gate: the late-January report must guide 2027 sales growth >= 20% with gross
    margin >= 56%.
    (2) **positions.yaml refreshed (as_of 2026-10-31)** from Wealthsimple: shares and costs (SPGI 2.0023 at $411.76,
    LBRT 17.059 at $19.17, NYT 8.0224, HLNE 5.0342, ALB 4.0131, EFN.TO 4.7682), Oct 30 closes, next earnings from the
    companies' own releases (HLNE and DUOL Nov 3; NYT, UBER, ALB, MELI and EFN Nov 4), a measurable gate for all 10
    holdings, and target_basis / target_date on each (the seven not yet reset carry "Pre-rule (Aug)" plus a
    provisional number and are reset after their reports). QTWO (sold Oct 28 at $69, +$24.00), ATRL.TO (Oct 29 at
    C$89.01, +C$8.12) and META (Sep 24 at $770, +$195.00) move to a new `closed:` list, with the ledger's older exits
    (EQB.TO, OLLI, MDT, CLS.TO; profit only where shares are known). Not verified: the August resting orders on the
    other names, whose share counts have changed (listed under needs_confirmation).
    (3) **Holdings tab:** a Positions table at the top (every holding, Canadian included: cost, newest stored close
    or the positions.yaml price, value, change, exit target with % to go and order size, next earnings, with
    "in N days" for the coming week; totals per currency, never mixed) and a Closed positions table at the bottom
    (exit date, cost, exit price, profit, return, realized total per currency). Built by `sentinel_news.py` into
    news.json (schema 2, key `portfolio`) on every daily run; `--site-only` rebuilds it with no network. The site
    check refuses a malformed portfolio. Tests: news 38 -> 50; test_sentinel_calendar.py now reads a frozen fixture
    (test_fixture_positions_2026-10-25.yaml) instead of the live positions.yaml, so editing holdings never breaks
    the tests.

65. **2026-10-31: Holdings tab order: News first, then Holdings, then Closed positions (collapsed).**
    After installing decision 64 (commit 628dcb8), the investor asked for the news to stay at the top of the tab,
    the summary table (now headed "Holdings") to follow, and the closed positions to come last, hidden until clicked.
    Closed positions is a collapsed panel whose header line shows the number of sales and the realized profit per
    currency ("click to expand"); clicking opens the table. Page change only (site/index.html); news.json is
    unchanged. Tests: news 50 -> 51 (order of the three sections; the panel starts closed).

66. **2026-11-06: Three exits after earnings week, targets reset, orders found unreliable, exit review started.**
    (1) **Sales (Wealthsimple fills).** DUOL: the August GTC at $155 x 2 filled Nov 4, 9:05 am (24-hour session,
    after the Q3 beat; positions.yaml had recorded it as $170), +$21.00. It was not a decision-63 exit but agrees
    with one: the provisional target (~$114) was below the price and the gate had passed. SPGI: the August GTC at
    $483 x 2 filled Nov 5, 10:23 am (the $480 order recorded Oct 31 was not the live one), plus 0.0023 sh at $481.07,
    +$142.65 (+17.3%). EFN.TO: **gate failed** (Q3 originations -2% YoY; management cut 2026 originations below the
    guidance range and sees 2027 revenue growth slowing to low single digits), sold at market Nov 5: 0.7682 sh at
    C$20.20 and 4 sh at C$20.18, -C$35.28 (-26.8%); the C$30 GTC was cancelled. Claude had flagged the cost anchor
    beforehand ("it will feel like selling at the bottom"); the investor sold on the gate. All three moved to
    `closed:`.
    (2) **Orders are not what the file says.** Two of three fills came from orders that differed from
    positions.yaml. Every recorded GTC on the seven remaining names is marked UNVERIFIED (needs_confirmation) until
    the investor lists the live orders from Wealthsimple. Lesson: an order is a decision in force; the file must
    copy the broker, not the intention.
    (3) **Targets (decision 63) after the reports.** UBER **$85.50** by the rule (median $95 of 8 post-report
    targets x 0.90; from aggregators, to confirm by screenshot). Provisional, clearly labelled, until the rule's
    data exists: NYT ~$73.80 (5 in-window targets, none post-report), MELI ~$1,800 (3 post-report targets, under
    the minimum of 5), ALB ~$120 (pre-report targets, dates unclear), HLNE ~$114 (stale average). NYT: Claude's
    Nov 4 note that NYT might be a rule-based exit used the average; on the median the target sits ~12% above the
    price, so the rule says hold. Next gates written for all seven (NYT, ALB, HLNE, UBER, MELI: their Q4 reports;
    MELI's now includes operating margin >= 6%, UBER's Mobility growth >= 15%, both added after the Nov 4 reaction
    showed the old gates missed what the market priced).
    (4) **LBRT -34% in a week** ($17.15 -> $11.35: oil fell on US-Iran detente hopes before the midterms, then the
    Nov 5 AI/chip selloff; CFO sold at $16.74 Nov 2, CAO bought at $15 Nov 3). The $20 override is now 76% above the
    price, "distant" under 1B: re-score, hold on the gate (Dec 31 ESA, or any share issuance = exit at market).
    Claude's view, recorded: the break-even target (decision 64) is now irrelevant as an exit; the live risk is an
    equity raise at a depressed price, which the gate already covers. No trade on a price move.
    (5) **Concentration.** After the sales MELI is ~40% of the picks (value ~$1,530 of ~$3,820). Framework 3 caps
    new money, not drift, so nothing forces a trade; the investor is to decide whether to trim before the Q4 report.
    Cash from the sales (SPGI ~US$967 in the RRSP, DUOL US$310 and EFN C$96 in the TFSA) has no candidate yet;
    the default is the S&P 500 fund / QQQ (the benchmark) until a name clears the checklist.
    (6) **Exit review (new `post_exit` field on closed positions).** Price at a later check vs exit price, not
    market-adjusted: META -20%, CLS.TO ~-34%, QTWO -5%, SPGI -2% (exit looks right); DUOL +1% (neutral); OLLI +18%
    and MDT +19% (money left: both early exits without a thesis break, a stop-limit and a "take the gain"); EFN,
    ATRL.TO, EQB.TO pending (no reliable quote). Pattern worth keeping, with n=8 and hindsight caveats: exits taken
    at or near a target or on valuation held up; exits taken early for no thesis reason did not. That supports
    decision 63's line that selling below target to take a gain is not an exit. Next: store QQQ's level at each exit
    so the review becomes market-adjusted (scoreboard item).

67. **2026-11-09: Watch-list cleanup from the Tier 2 reviews; PSN full review; OLLI and MDT fills.**
    (1) **Cleanup.** The Sep 26 - Oct 31 Tier 2 reviews (names never owned) were checked against current news. Out
    of `watch` into research_log.yaml, each with a re-add condition: AMRZ **passed** (its own gate fired Oct 28: a
    second 2026 EBITDA guidance cut, $3.1-3.2B to $2.95-3.05B; Tier 2 had not re-reviewed it), SOFI
    **disqualified** (framework 1A#3: Muddy Waters' allegations about the reported numbers remain unrebutted in
    detail; a strong Q3 does not cure that), RDDT **passed** (traffic gate failed two quarters running; S&P 500
    member), CRWV **passed** (two of three leverage legs fired Oct 14). Screen names logged so they are not
    re-researched: XYL passed (three 2026 guidance cuts), MRP parked (unresolved Hunterbrook report; 9/20), SBSW
    dormant (no dated catalyst). BMI was already disqualified. Watch list 20 -> 16. Not done here and flagged: COO
    is on `watch` but research_log marks it disqualified (Oct 18), and positions.yaml wins, so it still tags WATCH;
    most remaining watch names are 6+ weeks stale (framework 6C auto-park not yet applied).
    (2) **PSN (Parsons), full review, Claude's proposal.** Q3 (Oct 28) met the stated gate: guidance narrowed and
    held (not a third cut), record backlog $9.4B (+6%) and funded backlog $6.8B, record adjusted EBITDA margin
    10.2%, book-to-bill 1.1x, operating cash flow $269M. Weak spots: organic revenue -1% (Federal Solutions -3%,
    +3% excluding the confidential contract); the stock still fell after the print (~$50.7 Oct 27 to ~$45 by early
    Nov; no company-specific cause found for the further drop). 1A(a) insiders: four distinct open-market buyers,
    zero sellers in 6 months (CEO Carey Smith 12,500 sh at ~$50 in May; directors Holdsworth and George Ball, Ball
    ~30,000 sh ~$1.46M), discretionary, not 10b5-1. 1A(b): -49% from the ~$88-89 high vs government-services peers
    roughly -22% (BAH) to +10% (SAIC) over a year, so the decline is company-specific: the July 29 cut ($118M
    charges, a terminated fixed-price contract, divestitures; stock -35% that day) after an FAA-modernization loss.
    One clean quarter after a cut pattern. 1A(c): no short-seller report; plaintiff-firm "investigations" over the
    July guidance only (class actions alone do not disqualify, framework Sep 27). CFO Matt Ofilos resigned
    (effective Nov 6) "to pursue another opportunity"; interim CFO George Ball was CFO 2008-2022 and is a recent
    buyer. Index: neither S&P 500 nor top-15 QQQ. Rule target ~$55 (lower of median $62.50 x 0.90 = $56.25 from 6
    post-report targets, and ~16x FY27 adjusted EPS ~$3.43 = ~$54.90). Entry hurdle +20% -> buy only at or below
    **$45.80**. Score 3-3-4-4 = 14/20 (asymmetry ~1:1 to the $36 52-week low; catalyst = the Feb 2027 report and
    2027 guide; proof = book-to-bill, backlog, organic growth; exit = written gate). Claude's recommendation: a
    small Sleeve 1 starter is defensible only at or below $45.80, sized within the 8% new-money cap (~9 shares,
    ~$405), in the RRSP (US name; PSN pays no dividend, so placement is neutral on tax); otherwise wait for the
    Feb report. The investor decides; nothing bought yet.
    (3) **Closed positions corrected from Wealthsimple:** OLLI 10 sh bought $70 (Jul 29), sold $78 (Aug 12),
    +$80.00; MDT 2 sh bought $74 (Jun 1), sold $81.03 (Jun 8, not $81.01), +$14.06. Realized USD now +$476.70 over
    six exits, none missing. MDT (7 days) and OLLI (14 days) are the shortest holds in the log and the two largest
    post-exit misses (+19% and +18%).
    **Addendum (same day).** Correction: PSN closed at **$48.90** on Nov 6 (investor's screenshot), not the ~$45
    Claude used from aggregator quotes. At $48.90 the ~$55 rule target is ~12% away, short of the +20% entry
    hurdle ($45.80): no entry. The investor also spotted the pattern behind the chart: the stock fell after 4 of the
    last 5 reports (Nov 2025, Feb 2026, Jul 2026 -35%, Oct 2026 ~-5% despite a beat) and drifted back up in between;
    each report revealed a new negative (contract losses, the confidential contract rolling off, the July fixed-price
    charges, negative organic growth). Rule added for PSN: no resting buy order across a report (it would fill
    exactly on a bad print); re-decide one full session after the Q4 report (~Feb 2027).
    **Tier 1 data bug found:** the earnings-surprise trigger is comparing last year's same-quarter EPS with this
    quarter's estimate (ALB "-0.19 vs 2.56" = Q3 2025 vs Q3 2026; UBER "3.11 vs 0.94"; MELI "8.32 vs 9.41"; the
    same error Tier 2 caught for SOFI, QTWO and ASML). Most of the 16-item Tier 2 queue are false alerts or
    duplicates. To diagnose on the Mac with the real Alpha Vantage answer before changing code.

68. **2026-11-09: Tier 2 queue reviewed by hand instead of waiting for Saturday.** The 16-item queue held 7 false
    or duplicate alerts (DUOL x2 sold; ALB, UBER, MELI triggered by the year-ago-EPS bug and already reviewed; APP
    and IREN duplicates). The seven real names, reviewed against current news: **HUBS passed** (gate barely met in
    Q3, broken by guidance: Q4 adds below 5,000, net new ARR to decline, 12% exit growth, three downgrades Nov 5);
    **APP removed** (S&P 500 member, index presumption; the AI-fix gate leg passed with a strong Q3, the insider leg
    did not); **IREN parked** (~$6B of FY27 financing still open, ARR target slipped to Jan-Feb 2027); **CRCL passed**
    (no gate, insider selling only, end-period USDC flat year over year); **GPOR dormant** (6C, diligence never
    finished); **LKQ passed** (guidance cut then withdrawn, CEO replaced). **SPXC added to Watch** as the only new
    candidate: growing 20% (11.8% organic) but HVAC margin -140 bp, weak free cash flow, EBITDA guide trimmed, stock
    ~-43% from its high, insider selling not yet classified; gate set on the Q4 report. Watch list 16 -> 12. The
    Tier 1 alerts still need marking on the Mac (`sentinel_tier1.py --mark ID dismissed`), since only the database
    closes them.

69. **2026-11-09: Tier 1 earnings-surprise bug fixed at the source; test leftovers removed.** The investor's
    Alpha Vantage check showed the source is right today (ALB Q3 2026: 2.58 vs 2.56). Every false alert carried the
    same quarter's EPS from a year earlier (ALB -0.19, UBER 3.11, MELI 8.32, APP 2.45, ASML 6.41): right after a
    report Alpha Vantage briefly shows the year-ago figure in the new row, and Sentinel stored the first value and
    never re-asked. Fix (`sentinel_calendar.fetch_av_actual`): a new-quarter EPS that equals the same quarter a year
    earlier AND is 10%+ away from the estimate is treated as not yet published, so the next run (inside the 5-day
    window) asks again; a genuinely flat year near the estimate is still stored. 3 new checks (alphavantage 26 ->
    29). Not repaired: the wrong figures already stored for the Nov 3-5 prints stay on the calendar's "recently
    reported" list until they age out (~Dec 5); all their alerts were closed by hand (32 alerts: 16 done, 16
    dismissed). Also: `live_test.html` and `share_test.html`, written by test_sentinel_live_paths.py, were
    committed by accident in d04c856 (holdings data that is already public, no keys); removed, added to
    .gitignore, and the test now deletes them.

70. **2026-12-12: Credential audit; secret gate tightened.** Reported: real Anthropic credentials committed in
    ad1c14b (`test_sentinel_tier2.py`, `backups/...`, `test_sentinel_pipeline.py`). Checked every tracked file in
    all 98 commits and the Oct 31 handoff zip: no Anthropic string of key length (30+ characters after the
    prefix) has ever been committed; the test values are placeholders (`...-faketoken`, `...-abc`, `...-zzz`,
    `...-SHOULDNOTPASS`). `backups/` has been in .gitignore since ad1c14b and was never tracked. `.env` was never
    committed (`git log --all -- .env` is empty). The investor revokes both credentials anyway (a free rotation).
    One real weakness found and fixed: the gate skipped any match containing "test", "abc", "fake" etc., so a
    genuine ~100-character key containing one of those by chance would have passed. Now any `sk-ant-` match of 60+
    characters is refused whatever it contains (a run of one repeated character stays allowed for tests).
    validate 13 -> 16 checks, including one that scans every tracked file of the live repository.
    Credentials: Tier 2 (`TIER2_BACKEND=subscription`) and the news digest use only CLAUDE_CODE_OAUTH_TOKEN;
    `subscription_env()` removes ANTHROPIC_API_KEY before every `claude -p`, so nothing Sentinel runs is billed to
    the API. ANTHROPIC_API_KEY is used only by the API backend (`--use-api`), which nothing selects
    automatically; it is dropped from .env. After revoking, a new token is needed (`claude setup-token`, then
    `sentinel_tier2.py --save-token`); the renewal date moves to Dec 2027.
