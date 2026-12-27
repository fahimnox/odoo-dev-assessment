# After Stage 15 - the manual check, the dashboard fix and the candidate's questions

- **Dates:** 2026-12-23 to 2026-12-27
- **Tool / model:** Claude Code, Opus 5.5 (`claude-opus-5-5`), with the effort level set to max for this session
- **Working directory:** the assessment kit root (`<kit-root>`) and `<kit-root>/solution`
- **Output in this repository:** the dashboard scroll fix and its records (review finding RF-16), the cron time-limit finding (RF-17) in the README and the documents, and this log.
- **Output outside it:**
  - a manual test guide and a study sheet for the candidate, in the kit's private `private_study/` folder (never committed);
  - two notes in the agent's local memory folder.

**Continues** [post_publication_init.md](post_publication_init.md), from the same session. That log recorded Exchange 3 as a summary only; this one reproduces it in full and keeps the numbering.

**Transcription method:** see [README.md](README.md). The user turns, the assistant's displayed text blocks and the one question dialog, with the user's typed answer, are copied verbatim from the CLI's local session transcript, in order, by a script.

**Redactions:** absolute local paths are replaced with `<kit-root>`, `<home>` or `<scratchpad>`.

**Not reproduced:**
- The CLI compacted this long session five times; its summaries are system text.
- The two skills the agent loaded in Exchange 11 (guidance on PDFs and on visual design) are instructions, not prompts.
- The private guide and study sheet are not part of this repository; the replies point to them under `<kit-root>\private_study\`.
- Exchange 15 is summarized only, because this log was assembled and committed during it.

**Times:** the replies give the candidate's local time (UTC+2) unless they say UTC.

**Headings:** some replies have their own headings, such as "## 1. ...". They are kept as written, so they appear at the same level as the exchange headings.

---

## Exchange 3 (continued)

### User

```text
okay and push and also run the project and tell me steps to test manually what we done in the assessment
```

### Summary of the work (written by the agent)

- Completed [post_publication_init.md](post_publication_init.md) with the last reply of its Exchange 2, scanned the new commit for absolute paths, credentials and email addresses, and pushed both log commits (`6ec6456..1391a8a`). The remote branch and tags were then compared with the local ones.
- Started the development stack (port 8071). The server started without errors, but the development database's Enterprise trial had expired on 2026-12-16, so its web client shows only the expiry notice. Nothing was changed to get around it.
- Stopped it and started the Stage 11 acceptance copy (port 8073) instead. It runs the submitted addon code and holds the demo state of `docs/demo_script.md`.
- Checks on that copy:
  - `tb_preview_smoke_check.py`: 20 of 20 PASS;
  - a read-only browser probe of the Partner Monitor, whose dashboard numbers matched the demo script.
- Read the menus, views, settings and test plan item TP-G-05, then wrote the candidate's manual test steps as a private note, `private_study/manual_test_steps.md`. No repository file changed after the push.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> You approved the push, so I'll do it in order: complete the log with my last reply, push, start the environment, and then work out the manual test steps from the project's own demo and test documents. First, I'll extend the log template so the script fills in Exchange 2's remaining messages and final response, and your approval as Exchange 3.

> The scan is clean: two files only, no absolute paths, no credential words, no email addresses. I'll commit and push, and remove the temporary scan file I created in `/tmp`.

> The push succeeded (`6ec6456..1391a8a`). I'll confirm the remote branch and tags match the local refs.

> The server is up: the login page at http://127.0.0.1:8071 answers HTTP 200. I'll check the server log for errors and look at the browser-check helpers, so I can capture what the UI shows after login.

> The server started cleanly: 92 modules loaded in 52 s, with no ERROR or CRITICAL line. I'll read how the existing browser check logs in, then reuse that to capture a screenshot after login.

> The web client didn't appear within 240 s. I'll read the server's request log to see where the page stopped.

> The acceptance copy is up: http://127.0.0.1:8073 answers HTTP 200. I'll check whether its overdue job has contacted Odoo yet and which date it received.

> While that runs, I'll read the dashboard part of `ui_smoke_check.py`, so my Partner Monitor probe uses the same selectors.

> I'll list both addons' menus and actions, so every menu path in the steps comes from the XML.

> The single-line pattern missed the menus whose attributes span several lines. I'll search again with context.

> Next, the Partner Monitor settings and the manager buttons, so the access steps name the right controls.

> README section 10 says your own manual check of the final screens is still pending (test plan TP-G-05) and should follow the demo script. I'll read what TP-G-05 expects, so the steps can close it.

> `private_study/` sits outside the repository, and it has no checklist yet. I'll write one there.

Final response:

I pushed the log commits, but I couldn't run the dev database: its Enterprise trial has expired. I started the prepared acceptance copy instead, checked it, and wrote the manual test steps below.

**Push:** both commits are on GitHub. `origin/main` is now `1391a8a`, and the `submission-v1` and `submission-rc1` tags are unchanged.

**What's running**
- **Dev copy (`azk_ee24`, port 8071):** it starts without errors, but its trial expired on 2026-12-16. After login, the screen shows "This database has expired. Register your subscription or buy a subscription." over the whole page, and no app can be opened. Using it again needs the employer's subscription code, entered through "Register your subscription". I stopped it, since it was blocked and memory is low.
- **Acceptance copy, now running at http://127.0.0.1:8073 (admin / admin):** this is the Stage 11 copy that `docs/demo_script.md` uses as Option A, with the same addon code as the submission. It had never contacted Odoo before today. When it started, Odoo's own weekly update job set its trial to end on 2027-01-23. Nothing was edited.

**Checks I ran on it**
- `tb_preview_smoke_check.py`: 20 of 20 PASS. Bank shows 1,200.00, then 1,000.00 with drafts; the PDF and XLSX match the engine for all 8 option sets.
- A read-only browser probe of the Partner Monitor: every dashboard number matches the demo script.

**Manual test steps** (on port 8073; keep Pause Website Downloads ticked the whole time)

Partner Monitor:
1. **Dashboard:** open the Partner Monitor app. It opens on Dashboard with "Website data (2)" selected, four charts, and the banner "Sync waiting: website downloads are paused".
2. **Demo data:** click "Demo data (47)". Expect the blue demo banner and "47 active partners in 12 countries". Top 5: Epsilon 8, Zeta 7, Eta 6, Alpha 5, Iota 5. Bottom 5: Beta 1, Gamma 1, Nu 1, Mu 2, Kappa 3.
3. **Shared filters:** click Gold, then 2025. All four charts and both tables change together to "9 active partners in 6 countries". Top 5: Epsilon 3, Zeta 2, Alpha 1, Gamma 1, Iota 1. A note says the two groups share countries.
4. **Drill-down:** click "Demo Country Epsilon" in the Top 5 table. A list of its 3 Gold partners from 2025 opens.
5. **Live partner:** go to Partners, use the "Website Data" filter, and open BDR GROUP SLU. The Status History tab has 1 "initial" row; the References tab has 17 references.
6. **Runs:** go to Sync > Runs. Runs 1 and 2 are Done. Runs 3 and 4 are Running, waiting because downloads are paused.
7. **Failure note:** open Run 1. The chatter says "ended as Partial: 3 units done, 1 failed, 0 pending, 5 errors logged" (a simulated outage), then shows the manager's Retry and Done. The Errors tab has 5 rows.
8. **Duplicate guard:** click "Sync Now" in Runs. Expect "A sync is already queued." No new run is created and no request is sent.
9. **Settings:** open Configuration > Settings and only look: Pause Website Downloads is ticked, and the Failure Recipient is Acceptance PM Manager.

Dynamic Trial Balance:
1. **Company:** in the company switcher (top right), make "AZK Trial Balance Demo (EGP)" the current company.
2. **Wizard:** go to Accounting > Reporting > Audit Reports > Dynamic Trial Balance. A dialog opens with the period, options and filters, and the buttons Preview, PDF and XLSX.
3. **Date check:** set Date From after Date To and click Preview. Expect "Date From must be on or before Date To."
4. **Posted only:** set 01/01/2026 to 01/31/2026, tick Skip Zero Balance, and click Preview. Row 101401 Bank shows 1,000.00 at the start, then 500.00 debit and 300.00 credit, and ends at 1,200.00.
5. **Drafts:** open the "Posted Entries" button and tick Draft Entries. Bank now ends at 1,000.00.
6. **Search:** type "bank" in the search box. Only Bank remains.
7. **Hierarchy:** open the "Trial Balance" menu and choose Hierarchy and Subtotals. Group rows from 1 Assets down to 10140 Bank Accounts appear above Bank. Click 10140 to fold Bank away, and click again to show it.
8. **Currencies:** untick Draft Entries, then choose Show Amount Currency. Account 101000 gets one row each for EGP, EUR and USD (EUR 50.00, USD 60.00).
9. **Exports:** click PDF, then use the gear menu > Download Excel. Both show the same rows and options.
10. **No results:** under "Accounts: All", type 8. Expect "No journal items match these options..."

**Access rights (optional):** set a password for the acceptance users first. Go to Settings > Users, open the user, and use the gear menu > Change Password. Then log in to check:
- a Reader sees no Work Items, Errors or Sync Now;
- the manager sees Run 2's note in the Discuss inbox;
- "Acceptance No Rights" sees neither app.

The same list, with checkboxes and every expected number, is in `<kit-root>\private_study\manual_test_steps.md`.

**Two differences from `docs/demo_script.md`**
- **Going back from Epsilon's list:** the dashboard returns to its default view (Website data, no filters). The script's "Go back. Clear filters." has nothing left to clear.
- **Run 4 is new:** the validation job created it today when the copy started. It waits safely, like Run 3.

To stop the copy afterwards, run this in Git Bash: `cd <kit-root>/runtime/acceptance/stage11_3b92f98 && COMPOSE_PROJECT_NAME=azk-stage11-acc scripts/dev.sh stop`.

When you're done, send me your PASS or FAIL notes. I'll record them in README section 10 as your own manual check, which completes T-19, and fix that line in the demo script.

---

## Exchange 4

### User

```text
run the project again to login
```

### Summary of the work (written by the agent)

- The host had restarted on 2026-12-23, which stopped the containers, so the agent started the acceptance copy again.
- The agent's status loop asked for the login page every few seconds with 5-second timeouts, on a server that was still loading. The abandoned requests kept running, passed Odoo's 120 s limit, and Odoo reloaded itself at 10:08 UTC (see the mistakes table in [README.md](README.md)).
- The agent stopped its loop, then loaded the login page, `/odoo` and the asset bundles one request at a time.
- It saved a note on this in its local memory folder, outside this repository. No repository file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> The containers are up. Next, I'll wait until the login page responds and check the server log for errors:

> The login page hasn't answered within 3 minutes, so I'll read the server log directly while the wait loop keeps running:

> Odoo 18 does restart itself here. When threads stay over the limit for 60 seconds, it dumps their stack traces and reloads the server. I'll check whether that has happened and what the dump shows:

> The log shows no login and no `/odoo` request yet. Werkzeug logs a request only when it finishes, though, so I'll ask PostgreSQL whether any web request is open right now:

> Only 6,835 static entries; the cold pass took 14 seconds. I'll repeat it to see how fast the cache is now, and look up the route the dashboard uses for its lazily loaded graph code:

> The Trial Balance PDF uses `account_reports.assets_pdf_export`. I'll warm the four remaining bundles one at a time, together with the files each one lists:

> The memory note is saved. One last single request confirms the login page answers quickly now:

Final response:

The project is running again at http://127.0.0.1:8073/web/login (admin / admin). If your login tab has been open a while, refresh it once, then log in. Pages should now open in about a second.

**Why it was down:** your PC restarted on 2026-12-23 at 16:07, which stopped both containers. They don't come back on their own, so I started the same acceptance copy again.

**The first start was slow, and my status check made it worse:**
- I checked the login page every few seconds, giving up on each try after 5 seconds. Odoo kept working on every abandoned try, and each one scanned Odoo's asset files over the slow Windows folder share.
- After 12 of these piled up, they passed Odoo's 120-second limit and Odoo restarted itself at 10:08. It came back on its own, and no data was affected.
- After that I loaded the pages one at a time:
  - the main page after login took 32 seconds;
  - the bundles for the dashboard charts and the PDF styles took 3 to 7 seconds each.
- Odoo keeps those results until its next restart. To load them, I logged in once as admin from the command line, then logged out.

**Unchanged since 2026-12-23:**
- Pause Website Downloads is still ticked, so no requests go to the Odoo website.
- The trial still runs until 2027-01-23.
- The same four sync runs exist, with Runs 3 and 4 waiting. The steps in `<kit-root>\private_study\manual_test_steps.md` still apply as written.
- The log has no errors.

**After a later start or reboot:** the login page can take up to about 2 minutes to appear, and the first page after login about 30 seconds more. Wait instead of reloading, because several loads at once are what pushed the server over its limit.

To stop it, run this in Git Bash: `cd <kit-root>/runtime/acceptance/stage11_3b92f98 && COMPOSE_PROJECT_NAME=azk-stage11-acc scripts/dev.sh stop`

I also saved this as a memory note so later sessions don't repeat the polling mistake.

---

## Exchange 5

### User

```text
"<kit-root>\Screenshot 2026-12-26 123011.png" why the up and down in not shown or working for the page i make it 100% only not bigger so i think there are boxes or sections not shown and i cannot navigate up and down
```

### Summary of the work (written by the agent)

- **Cause:** the dashboard's client action rendered `Layout` without the `o_action` wrapper that makes an action's content scroll in Odoo 18.0. So a normal window cut off its four charts.
- **Check:** added `check_dashboard_scrolls()` to `scripts/ui_smoke_check.py` and ran it on the acceptance copy through a read-only probe. It failed before the fix (at 1500x900 and 1920x830) and passed after it.
- **Fix:** changed `static/src/dashboard/dashboard.xml`, applied the same change to the acceptance copy's file (its original kept as a backup), and restarted that copy.
- **Records:** updated [review_findings.md](../review_findings.md) (RF-16), [test_results.md](../test_results.md), the requirements matrix, the test plan and [STATE.md](../STATE.md).
- **Commit:** the 7 files, as `02a3e18`, local only.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> The dashboard renders its page through Odoo's standard `Layout` component, with no wrapper of its own. Next I'll check the Odoo 18 rules that make an action's content scroll:

> Before writing the fix, two checks: does `dashboard.js` assume anything about the template's root element, and what does `dev.sh restart` restart?

> Now the read-only probe for the running copy. It reuses that exact function, and adds a second run at about your window size, 1920x830 at 100% zoom:

> Next I'll run the probe on the running copy before any fix. The scroll checks should fail, which reproduces your bug:

> Next I'll check the edited template: it must parse, stay ASCII and keep LF line endings. Then I'll back up the running copy's original file and apply the identical fix there:

> Now the four record updates:

> Before committing, I'll check the change. Only the intended files should have changed, the added lines must be ASCII with LF endings, and they must not contain personal paths, emails or credentials:

> The check is clean: 7 files, no CR bytes, and nothing sensitive in the added lines. Next I'll commit locally only (no push), staging the 7 files by name:

> Committed locally as `02a3e18`; `main` is one commit ahead of GitHub. One correction to the memory note from earlier: today's second warm-up showed `/odoo` can take 82 seconds, not only 32.

Final response:

The dashboard was cut off because of a bug in our dashboard's code, not your zoom. I fixed it, and the fixed version is already running at port 8073. **Press F5 once on the dashboard** so your browser loads the new page code; a scrollbar will then appear and you can scroll down to the four charts.

**Why it happened:**
- Odoo's web client hides anything that doesn't fit in the window. A page only scrolls if it sits inside a container with the class `o_action`.
- Our dashboard template left that container out. The page is about 1,370 px tall, so it was cut at the bottom of the window with no scrollbar, and all four charts were below the cut.
- The bug has been there since Stage 06, so the submitted version has it too. Our automated browser check never saw it because it uses a 2,300 px tall window, where everything fits.

**What I did:**
- **Fix:** I wrapped the page in that container in `addons/azk_odoo_partner_monitor/static/src/dashboard/dashboard.xml`, the same way Odoo's own report page does it.
- **Regression check:** `check_dashboard_scrolls()` in `scripts/ui_smoke_check.py` opens the dashboard in a 1500x900 window, scrolls to the end, and requires every chart to be fully visible.
- **Tested on your running copy, before and after:**
  - before the fix it failed: the page didn't scroll at all, and the last chart ended at 1,366 px in a 900 px window;
  - after the fix it passed at 1500x900 and at your screen size (1920x830): the page scrolls about 500 px and every chart fits;
  - there were no JavaScript errors. I also looked at the screenshots: all four charts display at full size.
- **Running copy:** it now runs the fixed file. I backed up the original file and restarted the server.
- **Records:** I logged the bug as finding RF-16 and updated the test results and project status. Everything is committed locally as `02a3e18` and not pushed.

If you push, the tag `submission-v1` keeps pointing at the code you submitted, but the assessor will see a new fix commit on `main`. Before pushing, I would add this session's prompts and replies to the AI log, as with the `/init` record, so the code change has its record.

Should I add this session to the AI log, then push both commits to the GitHub repository's main branch?

---

## Exchange 6

### User

```text
okay now i will ask you some questions to know more about the assessment solution we done and also i don't want you to be summarizable in the answers because the delivery is tomorow
first Q: i opened parnter moniter module i saw to look like cron jobs 
open is manual and one activation 
tell me what are those and also the number of partners are increasing so much every refresh what is the limit
```

### Summary of the work (written by the agent)

- Checked the running copy first. Pause Website Downloads had been unticked in Settings at 12:37 local time, so Run 3 was reading the live partner directory.
- Asked the user in a dialog whether to pause it. The answer asked for explanations instead, so the crawl was left running.
- Read the code behind the answer (sync runs and their triggers, the four crons, the worker's batches, the server's time limit), the crawl's state in the database and the server log. No file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> Before answering, I'll check what is actually happening on your running copy. If the partner count goes up on every refresh, the worker must be downloading from the Odoo website. That should only happen if Pause Website Downloads was unticked:

Question dialog (header "Live crawl"):

> Pause Website Downloads was unticked at 12:37 your time, so Run 3 resumed a FULL crawl of the real Odoo partner directory. So far 756 of about 4,576 partners (170 countries), one request to odoo.com every 3 s, roughly 4-6 more hours, and the local server restarts itself every few minutes while it runs. What should I do with the crawl on your test copy (port 8073)?
>
> - Pause it now (Recommended): I tick Pause Website Downloads again. The crawl stops after the current page, the partners already downloaded stay, and Run 3 waits so it can resume later. The server stops restarting itself.
> - Let it run: The crawl continues to about 4,576 partners over several hours, with the server restarting every few minutes. You can tick the pause yourself later in Partner Monitor > Configuration > Settings.

### User (answer typed in the question dialog)

```text
i think it finished now but i want to know also why the local server restarts itself evey few seconds and i don't understand the crawl on the test copy you mentioned
```

### Assistant (displayed messages, verbatim, continued)

Intermediate messages, in order:

> You think the crawl has finished, so first I'll check its actual state. Then I'll read the code behind each part of your question, so the explanation is exact rather than from memory:

Final response:

Not quite finished. The first half of the sync is done: the partner list is complete, which is why the number stopped growing at **4,574**. The second half is still running: it opens each partner's own page, and about 4,500 pages remain. At today's pace (75 pages in the last 10 minutes) that is roughly 10 more hours, and the server keeps restarting itself every 4 to 5 minutes until then. Below, each of your questions in full.

## 1. "Manual" and "Validation" are sync runs, not cron jobs

You saw these in **Partner Monitor > Sync > Runs**. The second label is "Validation", not "activation".
- **A run** is one record of a sync session (`azk_odoo_partner_monitor.sync.run`, in `models/sync_run.py`). It groups the small jobs it queued (called work items) and the errors they hit.
- **Django comparison:** think of a database-backed task queue. The run is the "job" row, the work items are its "task" rows, and a worker picks tasks with `select_for_update(skip_locked=True)`. Ours does exactly that in SQL: `FOR NO KEY UPDATE SKIP LOCKED` in `models/worker.py:280`.

**The Trigger column** has three possible values (`models/sync_run.py:32`):
- **Manual:** created by the **Sync Now** button, which only managers have. It queues a full sync of the whole directory.
- **Daily discovery:** created by the daily scheduled job at 02:00. It is also a full sync.
- **Validation:** created by the two 6-hourly validation jobs. It re-reads only what was flagged as suspicious:
  - a country whose partner count didn't match what we read;
  - a partner whose reference count didn't match;
  - partner pages last read more than 7 days ago, at most 200 per call.

**The State column** has four values (`models/sync_run.py:36`). "Open" is **Running**:
- **Running:** work is queued or in progress.
- **Done:** every unit succeeded.
- **Partial:** some units failed for good.
- **Failed:** the run couldn't do its work.

**Your four runs:**
- **Run 1 (Manual, Done):** the small live test of Stage 11 on 2026-11-16. It read Andorra, simulated outages, and recovered when the manager pressed Retry.
- **Run 2 (Validation, Done):** a validation pass on the same day.
- **Run 3 (Manual, Running):** queued on 2026-11-16 and kept waiting on purpose by the pause setting. When you unticked the pause, it started. This is the crawl.
- **Run 4 (Validation, now Done):** created on 2026-12-23 to re-read 2 partner pages. It finished today as soon as downloads were allowed.

Your **Sync Now** click at 12:37:19 did not create a new run. `_queue_full_sync()` (`models/sync_run.py:87`) refuses while a country-list unit is still queued, and it answered "A sync is already queued." That rule is what stops the button and the daily job from ever starting two full syncs at once.

## 2. The real scheduled jobs

There are four, in `data/ir_cron.xml`. You can see them in Settings > Technical > Scheduled Actions (developer mode). All four run as the superuser. **Only the worker downloads pages**; the other three only queue work and wake the worker.
- **Partner Monitor: Daily Discovery:** once a day at 02:00 server time (UTC). It creates a "Daily discovery" run with its first unit.
- **Partner Monitor: Sync Worker:** every 10 minutes. It is also woken at once whenever work is queued (`_trigger_worker()`). It processes the queue.
- **Partner Monitor: Country Validation:** every 6 hours. It re-reads flagged countries.
- **Partner Monitor: Reference Validation:** every 6 hours. It re-reads flagged partners and pages older than 7 days.

## 3. What "the crawl" means

A **crawl** means reading the entire public Odoo partner directory page by page, the way a search engine's crawler does. A full sync is a crawl. It uses three kinds of units (`models/work_item.py:12`), always in this order:
1. **Country list** (1 unit): reads the directory's country list. Today that was 170 countries, each with the number of partners the site claims (stored as `total_partner_count`). It then queues one country unit per country.
2. **Country partners** (1 unit per country): reads every listing page of the country, 20 partner cards per page and at most 60 pages. For each partner it:
   - creates or updates the record (name, Gold/Silver/Ready);
   - writes a Status History row, "initial" for a new partner or a change for an existing one;
   - queues the partner's own page.
   Partners that disappeared are archived, but only after a complete, validated list. A failed download never counts as "the country is empty".
3. **Partner details** (1 unit per partner): reads the partner's own page and stores its client references.

**Today's result so far:**
- 170 countries;
- 4,574 partners, against the site's own total of 4,576;
- 4,572 "initial" history rows;
- 2,563 client references;
- 75 partner pages read, about 4,500 to go.

## 4. Why the number grew on every refresh, and the limit

While the country pages were read, from about 12:40 to 13:30 your time, each listing page added up to 20 partners, at one request every 3 seconds. That made about 100 new partners per minute.

**The limit is the size of the directory itself.** The module has no cap on the number of partners, because its job is to mirror the whole directory. Today the site lists 4,576. The biggest countries match what we stored: United States 280, Egypt 226, Saudi Arabia 194, Argentina 190, Mexico 177.

The limits the code does enforce are on **speed and safety**, not on count. They are in `services/http_client.py:66`, `models/worker.py:36` and `models/common.py:25`.

**Per request:**
- at least 3 seconds between requests;
- 5 seconds to connect, 20 seconds to read, 30 seconds for the whole download, 3 MB per page at most;
- 3 tries on server errors (HTTP 502, 503 and 504), waiting 2 and then 4 seconds;
- at most 5 redirects, each checked against our URL rules. URLs that the site's `robots.txt` forbids are never fetched.

**On a rate limit:** if the site answers "too many requests", all downloads pause for 10 minutes by default, or up to 24 hours.

**Per batch:**
- at most 20 units;
- no new unit after 60 seconds;
- both values can be changed as system parameters.

**Per unit:** 5 tries in all. The second try comes 15 minutes after the first failure, then each wait doubles, never more than 24 hours. After that the unit is marked failed, the run ends Partial, and the failure note is posted.

**Today:** 6 errors so far. One is an HTTP 404 (a partner page that no longer exists) and five are connection timeouts. All 6 are waiting for their retry, and **no unit has failed for good**.

## 5. Why the server restarts itself

First, one restart was mine: at 12:38 your time I restarted the server to load the scroll fix. Every later one is Odoo's own watchdog. The log shows one about every 4.5 minutes, for example at 13:12, 13:16, 13:21, 13:25, 13:30 and 13:35 your time, not every few seconds. Each one leaves your browser without a server for about 30 to 60 seconds, which is the "connection lost" message you saw.

**The exact mechanism, from Odoo 18's code:**
1. **One process, default limits.** This local server runs Odoo as a single process with threads. Its command is only `odoo --http-port=8073 --database=azk_ee24 --db-filter=^azk_ee24$`, with no `--workers` and no time settings. So the defaults apply: `limit_time_real` = 120 seconds, and the separate scheduler limit is unset, so the scheduler also gets 120 seconds.
2. **One timer for many batches.** The scheduler thread starts a single timer before it runs all due jobs (`odoo/service/server.py:474-480`).
3. **Up to 10 batches in a row.** Inside, `_run_job()` calls our worker up to 10 times back to back while it reports work left (`ir_cron.py:421-449`). Each call is one batch of up to 60 seconds plus its last unit. Today's log shows 60 to 84 seconds per batch.
4. **The watchdog fires.** By the second batch the timer passes 120 seconds. The watchdog (`server.py:412-427`) decides the thread is stuck, writes "Dumping stacktrace ... before reloading", and restarts the whole server, which drops every browser.
5. **The cycle repeats.** After the restart, the worker job is still due, runs again, and about 4 minutes later the same thing happens.

**Nothing is lost.** The scheduler saves the work after every batch, and a restart only undoes the batch in progress. Those units become pending again and are redone. This is the crash safety documented in `models/worker.py:1-17` and proven by the restart check (12 of 12). That is why the crawl keeps advancing.

**Why we never saw this before:** every earlier live check read only 7 or 8 pages. `docs/resilience.md` even says a full sync was never run from this machine, on purpose. The docs assumed the 120-second limit applies per batch. Today's first full sync shows that in this single-process mode it covers the whole series of batches. That is a new finding.

**How it could be fixed (not done):**
- **(a) Configuration:** start Odoo with `--limit-time-real-cron=1200`, which gives the scheduler 20 minutes. Note that `0` would not work in this mode, because the code only uses the scheduler limit when it is above 0 (`server.py:420-422`).
- **(b) Code:** run only one batch per scheduler pass and wake the job again for the next one.
- In multi-process mode (`--workers`, the usual production setup), the scheduler runs in its own process, so the web server should stay up. That mode was never tested in this project.

## 6. "The test copy"

Two copies of the project exist on this PC:
- **The development copy** (port 8071): the database where everything was built and tested. Its Enterprise trial expired on 2026-12-16, so it is blocked.
- **The acceptance copy** (port 8073): this is the one you are using. In Stage 11, to prove the project installs from a clean checkout:
  - the code was exported with `git archive`;
  - it was installed into new, empty databases with their own storage;
  - it was then prepared with the demo state of `docs/demo_script.md`.
  That is what I called the "test copy". The pause was ticked there on purpose, so that the waiting Run 3 could never start a full crawl.

## 7. What this means for tomorrow

- **Good news:** this was the module's first real full sync, and the logic worked end to end. The dashboard's "Website data" now shows real Top 5 and Bottom 5 countries.
- **Changed:** the demo script's numbers no longer hold, since it expects 2 website partners and Runs 3 and 4 waiting. My manual test steps file has the same problem.
- **Cost while Run 3 runs:** about 10 more hours, a server restart every 4 to 5 minutes, and a request to odoo.com every 3 seconds.

If you like, I can also record the restart finding in the review findings, with both fix options, so you can mention it in the interview.

Should I tick Pause Website Downloads again on the port-8073 copy now? The 4,574 partners stay, Run 3 waits so it can resume later, and the restarts stop.

---

## Exchange 7

### User

```text
who made the db this big size i mean the number of partners and is this a assessment task  to make this big ?
```

### Summary of the work (written by the agent)

- Read the server log (when the pause was unticked and Sync Now was clicked), Exercise 1 in the assessment PDF, decision D-64 and the database's size. Read-only; no file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> I'll answer from the evidence: the server log for who changed what, and the assessment PDF for what the task asks. First, the exact wording of Exercise 1:

> The PDF's own wording settles the second question. Before answering, I'll check the project's recorded decision about never running the full crawl (D-64), and the exact start time of today's crawl:

> Both answers are now backed by evidence. One more fact to show whether this is actually big for the database:

Final response:

Nobody set out to make it this big. The module's own full sync filled it, because Pause Website Downloads was turned off in Settings at 12:37 your time. And no, the assessment doesn't ask you to collect all ~4,500 partners on your PC. It asks for a module that can do that when it runs daily.

## Who made it this big

The worker's Run 3 read the entire public directory. The server log shows the order of events, in your time:
- **12:12, 12:22 and 12:32:** the worker's regular 10-minute calls logged "no request is sent: website downloads are paused".
- **12:36:37:** the Settings page was opened in the web interface.
- **12:37:04:** Settings was saved with the box unticked. Odoo deleted the pause setting from the database, which is what it does when a checkbox like this is unticked.
- **12:37:19:** Sync Now was clicked. It created nothing and answered "A sync is already queued."
- **12:42:37:** the worker's next regular call found downloads allowed and started Run 3. Run 3 had been queued since 2026-11-16 and kept waiting on purpose.
- **By about 13:30:** it had read the country list and every country's listing pages, giving **4,574 partners**.

Before 12:42 this copy had only 2 website partners, the tiny live sample from Stage 11, plus 47 demo partners.

None of my tools did this:
- My two browser checks only open the dashboard.
- The warm-up only loads pages, logs in and logs out.
- Nothing I ran opens Settings or clicks Sync Now.
- My server restart at 12:38 did not start the crawl. It began at the worker's normal 10-minute call.

The Settings save and the Sync Now click were made by someone clicking in the web interface, most likely while going through the test steps.

## Is this an assessment task?

**Collecting the whole directory is the module's job.** Exercise 1 in the PDF says:
- the module "will scrape partner data from the official Odoo Partners page, store this information, track historical changes, and provide analytical views and dashboards for reporting";
- "The scraping process must be triggered by a daily cron job";
- the country model stores `total_partner_count`, "the total number of partners listed for this country during the last scrape. Used for validation";
- part 3.1 compares "the number of partners found for a country against its total_partner_count";
- the dashboard needs the "Top 5 countries by partner count" and the Bottom 5.

All of that only makes sense with complete data. When the daily job runs as specified, the database holds every listed partner. **The website decides the size, not our code.** The module is a mirror, and today Odoo lists 4,576 partners.

**Running it in full yourself is not part of the task.** What you deliver is the module: code, tests, docs and AI logs. The PDF says nothing about running a full scrape during the assessment. The project decided not to, in decision D-64 (Stage 10):
- Downloads are on by default, "as the daily job requires".
- Pause Website Downloads stays ticked on the development database "so that a server restart never starts a full crawl nobody asked for".
- Live checks run only on the disposable test database.

The reasons: a full sync is about 4,900 requests to odoo.com over several hours, and the tests must not depend on a live website. The proof was gathered without one:
- The automated tests use seven saved copies of real pages from the site and never touch the internet.
- The live behaviour was checked with small samples: in Stage 10 the country list, Andorra and one partner page; in Stage 11 seven requests in all.
- The dashboard demo uses 47 synthetic partners labelled "Demo".

Today's run is therefore a bonus: the module's **first real full sync**. It read 4,574 of 4,576 partners, and no unit has failed for good: 6 errors are recorded and waiting for retry, as designed. It also uncovered the self-restart problem from my last answer.

## Is the database actually big?

No. 4,574 partners is small for PostgreSQL:
- partners table: 2.1 MB;
- references: 0.6 MB;
- status history: 0.9 MB;
- work items: 1.5 MB;
- the whole database: 60 MB, mostly Odoo itself and the accounting data.

The README also records that the dashboard ran 21 database queries with 1,150 partners. The problem today is not the size. It is the length of the run (about 4,500 partner pages still to read) and the server restarts that come with it.

## How this helps you tomorrow

- **The real data makes a good demo.** The dashboard's "Website data" now shows the real Top 5: United States 280, Egypt 226, Saudi Arabia 194, Argentina 190, Mexico 177.
- **If they ask whether you ran a full sync,** an honest answer is:
  - "Not during development, on purpose (D-64). The tests use saved pages and small live samples."
  - "The first full sync ran on 2026-12-26, on the acceptance copy, when the pause was turned off. It read 4,574 of 4,576 partners with no unit failed for good."
  - "It also showed that a single-process Odoo server restarts itself during long syncs, because its 120-second limit covers all the back-to-back batches. The fix is a longer scheduler time limit, or one batch per scheduler pass."

Run 3 is still reading partner pages, and the server keeps restarting every 4 to 5 minutes, which will interrupt your testing.

Should I tick Pause Website Downloads again on the port-8073 copy now? The 4,574 partners stay, Run 3 waits so it can resume later, and the restarts stop.

---

## Exchange 8

### User

```text
what is the odoo partner page our script takes from 
be summarized
```

### Summary of the work (written by the agent)

- Answered from the URL rules in `services/urls.py`. Read-only; no file changed.

### Assistant (displayed messages, verbatim)

Final response:

It reads the public Odoo partner directory, "Find a partner", on **www.odoo.com**. It uses three kinds of pages (`services/urls.py`), always over https and only on that site:

1. **The country list:** https://www.odoo.com/partners?country_all=1, which lists every country with its partner count.
2. **Each country's listing:** https://www.odoo.com/partners/country/NAME-ID, then `/page/2`, `/page/3` and so on, with 20 partners per page.
3. **Each partner's own page:** https://www.odoo.com/partners/NAME-ID, for example https://www.odoo.com/partners/501-enterprise-12531762. This gives the partner's status, client references and project sizes.

The site's `robots.txt` forbids web addresses with `country_id`, `grade_id` or `page` in the query string, so those are never fetched.

Run 3 is still reading partner pages, and the server keeps restarting every few minutes.

Should I tick Pause Website Downloads again on the port-8073 copy?

---

## Exchange 9

### User

```text
why the references are not shown http://127.0.0.1:8073/odoo/action-169/azk_odoo_partner_monitor.partner/azk_odoo_partner_monitor.partner/3739
when i click on references
```

### Summary of the work (written by the agent)

- Read partner 3739 (Aurora Solutions), its listing card and its queued unit in the database, and how the References button works.
- Found that Pause Website Downloads had been ticked again at 14:10 local time. Read-only; no file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> That URL points to partner record 3739. I'll check what the database holds for it: its references, and whether its own page has been read yet:

> Partner 3739 has no references in the database because its own page has not been downloaded yet. I'll check how the References button works and when downloads stopped:

Final response:

Aurora Solutions has no client references on odoo.com, so its empty References tab is correct and not a bug.

**Why the tab is empty**
- **The site's own count is 0.** The partner's card on the Pakistan listing page says "0 References". The module saved that number, and the form's "References Listed" field shows 0.
- **The partner's own page hasn't been read yet either.** That page carries the actual list of references. It is number 2,468 of the 4,137 pages still waiting.
- **Reading the page won't add any.** 491 partners have a card that says 0 References. Of those, 39 have already had their page read, and none of them has a single reference.

**Downloads are paused again.** Someone logged in as admin ticked Pause Website Downloads in Settings and saved at 14:10 your time. The last page was read at 14:09, so 435 of the 4,572 partner pages were read in total.
- Nothing more is downloaded until the box is unticked again.
- The server restarts have stopped. The last one was at 14:05, and the worker's calls since then take 0.1 seconds.

**To see the tab with data,** open a partner whose page was read:
- ADHOC (Argentina) has 561 references, the same number its card shows: http://127.0.0.1:8073/odoo/action-162/75
- Dynapps NV (Belgium) has 399 and Somko BV (Belgium) has 288.
- You can also go to Partner Monitor > Partners, search for the name, open the partner and click the References tab.

**Worth knowing for the interview:** the card's count is the number the module expects. This is the reference check of part 3.1 in the PDF. After a partner's page is read, the module compares that number with the active references it stored. If they differ, it ticks "To Reprocess References", and the Reference Validation job reads the page again later.

---

## Exchange 10

### User

```text
i want to know something i saw the models of the solution in models folder okay 
bu iwant to know where are the functions that runs on each reload or cron job ...etc
```

### Summary of the work (written by the agent)

- Mapped every place where Odoo calls the code of both addons (crons, install, server start, page loads, clicks and saves), with file and line pointers. Read-only; no file changed.
- One claim of this answer was corrected in Exchange 11.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> I'll map every entry point in both addons. That means what Odoo calls by itself (crons, install, server start, page loads) and what a user's click calls. First the Partner Monitor's wiring:

> The Partner Monitor has no install hooks: its four crons are plain XML records. Next, the methods behind them and everything else Odoo calls automatically:

> Now the dashboard's load path, the Settings model, and the Trial Balance addon:

> I have the full map. One last check: where the Scheduled Actions menu sits in Odoo 18, so you can find the crons in the UI:

Final response:

In Odoo, your code never runs by itself. The framework calls it at a few fixed moments: a cron, a server start, an install or upgrade, a page load, a click, and a save. Here is each moment and the exact functions it runs. The paths are under `solution/addons/`.

## 1. Cron jobs (only the Partner Monitor has them)

All four are defined in `azk_odoo_partner_monitor/data/ir_cron.xml`. Each record's `code` field names the method to call, and all four run as the superuser. The Trial Balance has no crons.

- **Daily Discovery**, every day at 02:00 UTC (04:00 your time): `_cron_daily_discovery` at `azk_odoo_partner_monitor/models/worker.py:112`. It only queues work, through `_queue_full_sync("daily")` (`azk_odoo_partner_monitor/models/sync_run.py:87`), then wakes the worker with `_trigger_worker()` (`azk_odoo_partner_monitor/models/work_item.py:132`).
- **Sync Worker**, every 10 minutes and whenever work is queued: `_cron_process_queue` at `azk_odoo_partner_monitor/models/worker.py:123`. This is the only code that downloads anything. Its call chain:

```
_cron_process_queue        worker.py:123
  _process_queue           worker.py:226   loop: up to 20 units or 60 s
    _claim_next            worker.py:280   locks one unit (SKIP LOCKED)
    _run_unit              worker.py:310   savepoint, picks the unit's method
      _unit_country_list       worker.py:353
      _unit_country_partners   worker.py:366
      _unit_partner_details    worker.py:384
        services/reader.py     download and parse (plain Python)
        models/ingest.py       save: _ingest_country_list :28,
                               _ingest_country_listing :60,
                               _ingest_partner_page :188
    _record_unit_failure   worker.py:330   on an error
  _finalize_finished       sync_run.py:138  closes runs; _notify_failure :204
```

- **Country Validation**, every 6 hours: `_cron_validate_countries` at `azk_odoo_partner_monitor/models/worker.py:142`, which calls `_queue_validation` (`azk_odoo_partner_monitor/models/worker.py:187`).
- **Reference Validation**, every 6 hours: `_cron_validate_references` at `azk_odoo_partner_monitor/models/worker.py:164`, which also calls `_queue_validation`.
- **Where to see them:** in developer mode, go to Settings > Technical > Automation > Scheduled Actions and search "Partner Monitor". The "Run Manually" button runs a job at once.
- **In Django terms:** these are Celery beat entries. The work items are a task table in the database, and the Sync Worker is the Celery worker.

## 2. Every server start or reload

Odoo loads every model. At the end it calls each model's `_register_hook()` (`odoo/modules/loading.py:606` in the pinned Odoo source). In Django terms, that is `AppConfig.ready()`.
- **Ours:** only `azk_dynamic_trial_balance/models/demo_data.py:105`. Normally it does nothing. If the install left a flag, it creates the demo company once with `_create_demo_data` (`azk_dynamic_trial_balance/models/demo_data.py:53`).
- **The Partner Monitor runs nothing at start.** After a restart, the scheduler runs any cron that is due within about a minute. That is why the worker carried on after each of today's reloads.

## 3. Install or upgrade only

This is Apps > Install or Upgrade, or `scripts/dev.sh update`.
- **The data files listed in the manifest load:**
  - for the Partner Monitor (`azk_odoo_partner_monitor/__manifest__.py:14`): security, settings defaults, crons, views and menus;
  - for the Trial Balance (`azk_dynamic_trial_balance/__manifest__.py:17`): the report record, the PDF templates and the wizard view.
- **The `init()` methods** create partial unique indexes: `azk_odoo_partner_monitor/models/reference.py:46`, `azk_odoo_partner_monitor/models/status_history.py:47` and `azk_odoo_partner_monitor/models/work_item.py:77`. Odoo calls them from `init_models` (`odoo/modules/registry.py:602`). In Django terms, a migration with `RunSQL`.
- **Demo data,** only at install and only when demo data is on: `demo/partner_monitor_demo.xml`, and `demo/trial_balance_demo.xml`, which calls `_create_demo_data`.
- Neither addon has a `post_init_hook`.

## 4. Every page load or refresh in the browser

- **The dashboard:**
  - `onWillStart` (`azk_odoo_partner_monitor/static/src/dashboard/dashboard.js:39`) calls `load()` (line 42).
  - `load()` calls `get_dashboard_data` on the server (`azk_odoo_partner_monitor/models/dashboard.py:36`).
  - Every filter change calls `load()` again (lines 63 to 78).
  - The four charts are standard graph views, so Odoo's own code reloads them.
- **Lists and forms:** Odoo reads the records with its own code. Ours runs only through computed fields:
  - **Not stored, recomputed on every read:** the country's partner count (`azk_odoo_partner_monitor/models/country.py:51`) and a run's counters (`azk_odoo_partner_monitor/models/sync_run.py:57`).
  - **Stored, recomputed only when their inputs change:**
    - Project Size (`azk_odoo_partner_monitor/models/partner.py:91`);
    - Year First Seen (`azk_odoo_partner_monitor/models/partner.py:97`);
    - Active References (`azk_odoo_partner_monitor/models/partner.py:117`);
    - Retries Exhausted (`azk_odoo_partner_monitor/models/country.py:81` and `azk_odoo_partner_monitor/models/partner.py:143`).
  - In Django terms, a non-stored compute is a `@property`, and a stored one is a denormalized column that `save()` keeps up to date.
- **The Trial Balance report,** on open, filter change or refresh. Odoo's `account.report` calls our handler in `azk_dynamic_trial_balance/models/trial_balance_report_handler.py`:
  - `_custom_options_initializer` (line 61) checks the options with `normalize_options` (`azk_dynamic_trial_balance/models/report_options.py:135`);
  - `_dynamic_lines_generator` (line 191) calls `engine.compute()` once (`azk_dynamic_trial_balance/models/trial_balance_engine.py:48`);
  - `_custom_line_postprocessor` (line 293) makes exports follow the search bar;
  - `_get_custom_display_config` (line 45) names our filter bar (`azk_dynamic_trial_balance/static/src/components/trial_balance/filters.js:20`) and our PDF templates.

## 5. A user's click

- **Partner Monitor:**
  - **Sync Now:** `action_sync_now` (`azk_odoo_partner_monitor/models/sync_run.py:109`). The button is in `azk_odoo_partner_monitor/views/sync_views.xml:13` and on the dashboard (`dashboard.js:177`).
  - **Mark for Re-scrape:** `azk_odoo_partner_monitor/models/country.py:170` and `azk_odoo_partner_monitor/models/partner.py:395`.
  - **Retry:** `action_retry` (`azk_odoo_partner_monitor/models/work_item.py:166`).
  - **Saving Settings:** Odoo's standard `execute` writes the two settings defined in `azk_odoo_partner_monitor/models/res_config_settings.py`: the user to notify (line 13) and the pause (line 21). Today's save at 14:10 went through this path.
- **Trial Balance wizard** (`azk_dynamic_trial_balance/models/trial_balance_wizard.py`):
  - **Preview:** `action_preview` (line 242).
  - **PDF:** `action_export_pdf` (line 265).
  - **XLSX:** `action_export_xlsx` (line 268).
  - Both exports go through `_export` into Odoo's `export_file`, which calls the same handler again.
  - The XLSX layout is drawn by `_write_dynamic_trial_balance_sheet` (`azk_dynamic_trial_balance/models/account_report.py:46`), called from `_inject_report_into_xlsx_sheet` (line 31 of the same file).
- **In Django terms:** a button in XML with `type="object"` calls the Python method by name, like a view function.

## 6. Every save (guards)

- **`write` overrides:**
  - `azk_odoo_partner_monitor/models/country.py:112` and `azk_odoo_partner_monitor/models/partner.py:207`: a record's website ID never changes;
  - `azk_odoo_partner_monitor/models/status_history.py:81`: history rows can never be edited.
- **`@api.constrains` checks:** `azk_odoo_partner_monitor/models/partner.py:198`, `azk_odoo_partner_monitor/models/status_history.py:55` and line 63, and the wizard's checks at `azk_dynamic_trial_balance/models/trial_balance_wizard.py:138` to line 158.
- **The wizard's onchanges** (lines 169 to 182) run in the form while you edit, before any save.
- **In Django terms:** `Model.clean()` and a `save()` override.

**The `services/` folder** is plain Python, with no Odoo:
- `http_client.py` downloads pages;
- `parsers.py` reads the HTML;
- `reader.py` walks through the pages;
- `urls.py` holds the URL rules.

Only the worker's three unit methods call it, so it runs only inside the Sync Worker cron.

---

## Exchange 11

### User

```text
i want you to make a pdf or html good styled sheet with this answer i think i will need to re-read it many times to reserve the flow in the jobs running
```

### Summary of the work (written by the agent)

- Turned the answer of Exchange 10 into a private study sheet, `private_study/code_entry_points.html`, and an 8-page PDF printed from it with the local Chrome.
- Checked each number against the code again, viewed every printed page as an image, and corrected the layout.
- Corrected the claim of Exchange 10 about `services/` (see the mistakes table). No repository file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> I'll put the answer into a styled HTML page and a PDF made from it, both in your private `private_study/` folder, which stays out of git. I'm loading the PDF guidance first:

> The numbers check out. Two more details to confirm before writing: which HTTP errors the client retries, and that all four crons run as the superuser:

> Every number is confirmed. Before writing, I'm reading what the three buttons do, so the sheet describes them exactly:

> I have every fact the sheet needs, all checked against the code. Writing the page now: one colored line per moment, and each function a stop on it with its file and line:

> Now I'll print it to PDF with the local Chrome, then render each page as an image to check the layout:

> Nine pages, which is more than planned: the figure was pushed onto page 2. I'll look at the pages to see what to tighten:

> Pages 3 to 5 read well. One glitch: the numbered circle at the top of page 4 is clipped by the page edge. Checking the last four pages:

> Re-rendering to check that the figure now fits on page 1:

> Page 1 now holds the title, the color key and the full diagram, and the circle at the top of page 3 is no longer clipped. The PDF is down to 8 pages. Checking the remaining page breaks:

> The claim was wrong. `partner.py` imports `is_canonical_partner_url` from `services/urls.py`. I'll find where it runs and correct the sheet:

Final response:

I've made the sheet as both a PDF and an HTML page. It's in your private notes folder, outside git:

- PDF, 8 A4 pages: `<kit-root>\private_study\code_entry_points.pdf`
- HTML, opens in any browser: `<kit-root>\private_study\code_entry_points.html`

I checked every page as an image after printing, and they lay out cleanly. Each of the six moments has its own color, and every function sits on a colored line as a stop, with its file and line number under it.

**What's in it:**
- **Page 1, the map:** a diagram of the whole job flow. It shows the four things that queue work, the work-items queue, and the Sync Worker taking units one at a time. Then it shows what gets saved, the dashboard reading it, and the re-read flags looping back to the validation crons.
- **Cron jobs:** the four crons as a timetable, then one full sync in 10 numbered steps, from the 02:00 cron to telling the scheduler how the batch went. It also covers the validation loop and the numbers to remember (20 units or 60 s, 10 batches, 3 s between requests, 5 tries, and so on).
- **Moments 2 to 6:** server start, install or upgrade, page load, a click and a save. Each one lists the exact functions with their pointers and ends with a "In Django terms" box.
- **Last page:** today's finding about why the server kept reloading itself, with the two possible fixes.

In the HTML, the six colored boxes at the top link to their sections.

**One correction to my previous answer.** I said the `services/` folder runs only inside the Sync Worker cron. That was wrong. The partner URL check, `_check_partner_url` (`partner.py:198`), calls `is_canonical_partner_url` from `services/urls.py` every time a partner's URL is saved. The sheet has the corrected version.

The line numbers match `main` as of today, so they could shift if the code changes later.

---

## Exchange 12

### User

```text
okay now if there anything you want to show me in monitor before going to trial
also give me the manual testing guide again you can put it in pdf
```

### Summary of the work (written by the agent)

- Checked the guide of 2026-12-23 against the running copy, whose data the crawl had changed: runs, units, errors, settings and crons in the database, and two read-only browser probes (no JavaScript error).
- Wrote the updated guide as a private note, `private_study/manual_test_steps.html`, and its 9-page PDF, with a new part on the crawl's data.
- Corrected one wrong statement of the old guide (see the mistakes table) and marked the old guide as replaced.
- Saved a note on the candidate's preference for styled study sheets in the agent's local memory folder. No repository file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> I'll start by checking three things: the guide I wrote earlier, whether the test server is still up, and whether the scroll fix is in the copy you're testing.

> Next, the current state of the runs, queue, errors, settings and crons, read straight from the database:

> A Vietnamese partner name broke Windows' cp1252 console encoding. The `-I` flag also ignores `PYTHONIOENCODING`, so I'll switch stdout to UTF-8 inside the script and cut the long Work Items listing:

> Rendering the PDF with headless Chrome, then turning each page into an image to check the layout:

> Ten A4 pages. Page 1's text may end on the Part 1 heading, which would leave the heading stranded at the bottom of the page. Checking the images:

> Short steps should still stay whole. I'll mark them with `keep`: all Trial Balance and access steps, plus Partner Monitor steps 2, 4, 9, 11, 13, 14 and 16.

> Nine pages now, and fuller ones. Page 6 ends at 55% only because the Trial Balance part starts on a new page. Viewing the pages where steps now continue across a break:

> All 32 result blocks now hold just the two boxes. Re-rendering:

> Nine pages, URL intact. Checking page 4, where the stray line was, and the three Trial Balance and access pages I haven't seen yet:

> The inbox has grown: it now holds 4 unread Partner Monitor notes, not just Run 2's. I'll correct access step 2:

> Final render, then a check of the last page:

> The final PDF is 9 pages. Last, I'll mark the old Markdown guide as replaced, so its outdated numbers can't mislead you later:

> Both files are done and checked. One more thing: you've now asked twice for explanations as styled sheets, so I'll note that preference for future sessions.

Final response:

Your crawl left real data in the Partner Monitor. Before you move to the Trial Balance, I'd show you seven things that prove assessment rules better than the demo data. None of them changes data, and they're now steps 10 to 16 of the guide.

**What I'd show you in the Partner Monitor**
- **One failed page doesn't stop the job (1.1).** Go to Sync > Runs > Run 3 > Errors tab. You'll see 6 errors: one HTTP 404 (Elepe Servicios) and five connection timeouts. The worker kept reading partner pages after them until you paused at 14:10.
- **Retries.** Go to Sync > Work Items and search "Ingenio". Its unit shows Attempts 1 and Next Attempt 13:49:08. The wait starts at 15 minutes and doubles each time. After 5 failed tries the unit fails, Run 3 ends as Partial, and the Failure Recipient gets a chatter note.
- **The card's count versus the partner's own page (3.1).**
  - Ingenio Solutions shows References Listed 29 but no references, because its page hasn't been read yet.
  - ADHOC shows 561 of 561, Matched.
  - Aurora Solutions (3739) is the same case as Ingenio, except its card says 0.
- **New references are recorded with their date (1.3).** BDR GROUP SLU went from 17 to 18 references; the new one, REVOLTMEDIA S.L., was added 12/26/2026. Process Control Technology Andorra went from 3 to 4.
- **Countries that disappear get archived (3.2).** Go to Countries > Filters > Archived. Chad, Montenegro and Solomon Islands were on the site's list in November but not today's, so Run 3 archived them at 12:42.
- **No duplicate work.** Your Mark for Re-scrape click on Aurora Solutions at 14:30 set its flag. The validation job at 15:42 queued nothing for it, because Run 3 already has its page waiting.
- **Status changes and removed references** only exist in the demo data so far (Demo Partner Cobalt, Demo Partner Aurora). Website partners have only been seen once.

**The guide (9 pages)**
- PDF: `<kit-root>\private_study\manual_test_steps.pdf`
- HTML: `<kit-root>\private_study\manual_test_steps.html`. Same content, and the boxes at the top link to each part.

It has 9 Partner Monitor steps, the 7 new ones, 12 Trial Balance steps and 4 optional access checks. Each step lists the exact values to expect and has PASS/FAIL boxes.

I checked every Partner Monitor value today on port 8073, with two read-only browser runs and database queries, and looked at every printed page. The Trial Balance steps are the ones that passed on 12/23 (20 of 20); nothing in that addon has changed since. The 8073 copy runs the same addon code as your repository, plus the scroll fix, so this test covers what you're submitting.

**What changed from the 12/23 version**
- Step 1: the dashboard now shows 4,574 website partners in 167 countries.
- Step 5: BDR GROUP SLU has 18 references, not 17.
- Step 6: Run 4 is now Done.
- Step 7: I wrote that Run 1's work items were all done. That was wrong: it also has 169 cancelled ones.
- Step 8: Sync Now now creates Run 5, and only the second click shows "A sync is already queued". It's a new run because Run 3's country list is no longer waiting.
- Access check 2: the manager's inbox now has 4 notes, not 1.

The old Markdown guide now says at the top that the PDF replaces it.

**Before tomorrow**
- If the server is still running at 04:00 tonight, the daily job adds a waiting Run 5 (Daily discovery). That's expected.
- Keep Pause Website Downloads ticked.

**Two open decisions**
- **The scroll fix isn't on GitHub.** RF-16 (commit 02a3e18) is only on this machine, so the published dashboard still doesn't scroll.
- **The self-reload problem isn't documented.** A fresh install starts with downloads not paused. An assessor who leaves Odoo running overnight gets the 02:00 UTC crawl. With Odoo's default settings, their server then reloads itself every few minutes during it.
  - README section 12 also still says a full sync has never run from this machine.
  - I recommend documenting it there, with the `limit_time_real_cron` setting as the fix, and not changing code the day before delivery.

Do you want me to add the self-reload problem to README section 12, add this session to the AI log, and push those together with commit 02a3e18 to the GitHub repository's main branch?

---

## Exchange 13

### User

```text
okay let's now recap fast about the trial task give me a summary
```

### Summary of the work (written by the agent)

- Read Exercise 2 in the assessment PDF, the wizard's fields and view, and the test counts. Read-only; no file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> I'll pull the exact Exercise 2 wording from the assessment, so the recap matches what the assessor will check:

Final response:

Here's the Trial Balance recap.

**What the assessment asks (Exercise 2, pages 6 to 8)**
- A wizard (a TransientModel) with these options:
  - Posted entries always on, and Include Unposted Entries (drafts, never cancelled).
  - Hierarchy and Subtotals, plus Hierarchy Only Parents with Account Level Up To 1 to 5.
  - Accounts (code prefixes), plus Journal and Analytic Account (one each; empty means all).
  - Skip Zero Balance and Show Amount Currency.
- For each account: Initial Balance, Movement and End Balance, each with Debit, Credit and Balance.
- Three buttons:
  - **Preview:** on screen, filterable and searchable like Odoo's own reports.
  - **PDF:** company name and date range in the header.
  - **XLSX:** keeps the hierarchy and formats the columns.
- Demo data with posted and draft entries, several currencies, analytic accounts and a deep chart of accounts.
- A README section explaining the manual and automated testing.

**How we built it: one calculation, three outputs**

In Django terms, the wizard is a form and `normalize_options` is its `clean()`. The engine is a service function that returns a dict, and Preview, PDF and XLSX are three templates rendering that same dict.
- **Wizard:** `models/trial_balance_wizard.py`. Its buttons `action_preview` (:242), `action_export_pdf` (:265) and `action_export_xlsx` (:268) all use one report.
- **Validation:** `models/report_options.py`, in `normalize_options` (:135) and `check_combination` (:84). It runs in the wizard and again on every later request.
- **Report:** our own `account.report` record, `dynamic_trial_balance_report`, with a custom handler in `models/trial_balance_report_handler.py`. Its `_dynamic_lines_generator` (:191) calls the engine once.
- **Engine:** `models/trial_balance_engine.py`, `compute()` (:48).
  - It runs three `_read_group` queries on journal items: the period's movement, the opening balance, and earlier years' income and expense.
  - They run as the user, so record rules apply everywhere, exports included. There's no raw SQL and no `sudo()`.
- **Outputs:**
  - The Preview is Odoo Enterprise's report screen with our filter bar.
  - The PDF uses our three templates.
  - The XLSX uses our own sheet writer (`models/account_report.py`).
  - All three render the same lines, so their numbers can't disagree, and nothing is stored.

**The accounting rules (checked against Odoo's own Trial Balance)**
- **Opening balance:** balance-sheet accounts include all history before Date From. Income and expense accounts start at the fiscal year's start, and earlier years' results show on "Current Year Earnings".
- **End Balance** = Initial Balance + Movement. Initial and End show the net side; Movement shows gross debits and credits.
- **Analytic filter:** a journal item counts at its full amount when its distribution includes the chosen account. That's Odoo's own rule.
- **Amount currency:** one row per account and currency. Different currencies are never added together.
- **Golden example:** Bank in January 2026 ends at 1,000 + 500 - 300 = 1,200 with posted entries only, and at 1,000 with drafts.

**Tests**
- 114 automated tests in 12 files. All 261 tests for both addons passed on a fresh database in Stage 11. They include hand-calculated numbers and a comparison with Odoo's own Trial Balance.
- Odoo's 8 built-in Trial Balance tests pass on our pinned Enterprise version.
- A browser check of the real Preview, PDF and XLSX passed 20 of 20 on 12/23.
- Your manual check (T-19) is Part 3 of the guide.

**Decisions to be ready to defend**
- **Enterprise dependency (`account_reports`):** the team lead confirmed Enterprise, and reusing its report engine gives the "same look and feel" the assessment asks for.
- **No mockup:** the mockup the assessment mentions was never supplied. Our interpretations are in `docs/assumptions.md`.
- **One journal, one analytic account:** they take one value each because the assessment says Many2one.

**A gap in the test guide:** it has no step for Hierarchy Only Parents or Account Level Up To. Both are built and covered by automated tests (the rules in `report_options.py:84`, the engine's `_hierarchy` at :375). In the wizard they only appear after you tick Hierarchy and Subtotals, so they're easy to miss in a demo. I can add a step to the guide, with the expected values checked on port 8073.

Also still open from my last message: pushing the dashboard scroll fix (RF-16), the AI log and the README note to GitHub.

---

## Exchange 14

### User

```text
last q: how the moniter handle errors and fails as the assessment wants ?
```

### Summary of the work (written by the agent)

- Read the code behind the answer: the worker's failure handling, the work item's retries, and the run's final state and note. Read-only; no file changed.

### Assistant (displayed messages, verbatim)

Intermediate messages, in order:

> I'll answer from the code itself. Reading the parts that handle a failing unit, end a run and send the note:

Final response:

The assessment asks for three things in section 1.1. Here is how the Partner Monitor does each one.

**1. One failed page must not stop the job**
- **Small units:** the work is split into small units stored as rows: the country list, one country's pages, one partner's page. Each unit runs in its own savepoint (`_run_unit`, `worker.py:310`). Any error, from the network or the HTML parser, rolls back only that unit, and the batch moves on to the next one.
- **The failed unit gets another try.** `_mark_failed_attempt` (`work_item.py:147`) counts the try and schedules the next one 15 minutes later, then 30, 60 and 120. After 5 tries it becomes Failed. It stays visible, and a manager can click Retry.
- **The HTTP client retries first.** Before that, `services/http_client.py` retries timeouts, dropped connections, cut-off pages and HTTP 502, 503 or 504 up to 3 times, 2 s and then 4 s apart.
- **A crash loses at most one batch.** The scheduler saves after each batch, so a crash or restart loses only the batch in progress, and its units are picked up again. Your crawl yesterday was a real test: the server reloaded about every 4.5 minutes and no data was lost.
- **An error never deletes data.** A failed page is never treated as "empty", so nothing is archived or removed because of an error. Removals need a complete, checked listing.

**2. Log all errors**
- Every failed try creates an error record (`_record_unit_failure`, `worker.py:330`). It holds the run, unit, country or partner, URL, error type, message, a shortened trace and the time.
- You see them in Sync > Errors and in the Errors tab of each run and unit. The unit also keeps its Last Error.
- Each failure also writes a warning line in the Odoo server log, for example "try 1 of 5, next try at ...".

**3. A chatter message to a configurable user when a run fails or partly fails**
- **The run's result:** when a run has no units left to do, `_finalize` (`sync_run.py:148`) sets it to one of:
  - Done, if no unit failed;
  - Failed, if no unit succeeded;
  - Partial, if some succeeded and some failed.
- **The note:** for Failed or Partial, `_notify_failure` (`sync_run.py:204`) posts one internal note on the run's chatter, addressed to the recipient. It arrives in their Discuss inbox, or by email if their preference says so. It lists the counts, each failed unit with its error, and how to retry. A second note is never sent.
- **The recipient:** set in Settings > Partner Monitor > Failure Recipient.
  - It defaults to the administrator, because the install runs as the superuser and can't know who clicked Install.
  - An archived or non-internal recipient falls back to the administrator, with a warning in the log.
- **Beyond what's asked:** when downloads are paused or the site limits our requests, units are not marked failed. The run shows "waiting" and the recipient gets one "is waiting" note.

**Proof on your 8073 copy**
- **Run 1:** a simulated outage on one partner page gave 5 tries and 5 errors, ended Partial, and posted the note. The manager clicked Retry and the run ended Done.
- **Run 2:** "ended as Failed: 0 units done, 1 failed" is in the Acceptance PM Manager's inbox.
- **Run 3:** 6 real errors yesterday, one HTTP 404 and five timeouts. The worker still read 435 partner pages, and the 6 units are waiting for their second try.

In Django terms, it works like a Celery task with `autoretry_for` and `retry_backoff`. The difference is that the queue is a database table, so it survives restarts.

For the interview: errors are isolated per unit, recorded per try, retried with growing delays, and reported once per run.

Since today is delivery day, one thing is still open: the scroll fix (commit 02a3e18) isn't on GitHub yet, nor are the AI log and the README note. Do you want me to push them?

---

## Exchange 15

### User

```text
yes push
```

### Summary of the work (written by the agent)

- Checked the self-reload problem before writing it down:
  - the pinned Odoo source (`odoo/service/server.py`, `odoo/tools/config.py`, `ir_cron.py`);
  - the acceptance copy's server log, with 18 reloads during the crawl;
  - its cron records, where no failure was counted.
- Documented it as review finding RF-17, which corrects RF-12: README section 12, [review_findings.md](../review_findings.md), [resilience.md](../resilience.md) section 13, [architecture.md](../architecture.md) section 5.6 and [STATE.md](../STATE.md). No code or setup file changed.
- Assembled this log, added it to the index and the mistakes table of [README.md](README.md), committed, and pushed the three new commits of `main` to `origin`.
- The assistant's messages of this exchange are not reproduced: they were still being written when this log was committed.
