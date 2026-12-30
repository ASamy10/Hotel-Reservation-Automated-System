# Hotel Reservation Reporter

Maya Elbeltagy's native VB/XAML Reporter for the Sprint 03 Hotel Reservation project. It uses four REFramework states, small invoked workflows, Config JSON and an Orchestrator Credential asset. Dispatcher and Performer remain separate projects.

**Verified end to end on the team Robot on 30 December 2026:** queue read, date selection, live pagination, Excel output, credential retrieval, SMTP delivery, inbox receipt and exact attachment integrity. No queue item status or tenant security setting was changed.

## Run

Open `project.json` in UiPath Studio and run **Main.xaml** with `in_ConfigFile` blank. The default `Data\Config.json` now uses the team environment and sends a real email on each successful run.

| Setting | Verified value |
|---|---|
| Robot account | team2rtu@gmail.com |
| Organization / tenant | team2_hb4hrz / DefaultTenant |
| Queue | ReservationQueue |
| Folder API path | team2rtu@gmail.com's workspace |
| Browser folder label | My Workspace |
| Credential asset | LeaveHR_SMTP |
| Recipient | team2rtu@gmail.com |
| Delivery | Smtp, Gmail / 587 / STARTTLS |
| Reporting day | Today in Egypt Standard Time |
| Output | Output\TeamReport |

The Robot has been switched from Maya's personal account to the team account. An Edge or CLI login alone does not establish that connection; `Verification\Robot-Team-Connection.json` confirms **CredentialSource=Robot** and the team identity. The verified app password is stored in the existing team Credential asset, never in Config, XAML, Git or the ZIP.

`Data\Config.Team.json` holds the same team settings. `Data\Config.Personal.example.json` preserves the earlier personal Preview configuration and requires connecting back to the personal tenant before use. `Data\Config.Team.example.json` is the older generic Shared / TeamGmail handover example; it is not the current team environment.

## Verified results and current data

- **Today's full native run:** zero requests created on 30 December 2026. A header-only workbook and a zero-results summary were sent successfully to the team inbox. The received attachment matches the saved workbook byte for byte.
- **Historical live preview for 28 December:** 26 eligible final records read across 28 two-item pages, deduplicated to seven rows: two Successful, three Abandoned, two Deleted. This was previewed only.
- **Original isolated rule suite:** six data-driven scenarios, 48 passing native assertions, including the fictional four-Successful / three-Failed example. Sample data is never presented as real team results.
- **Failure handling:** output write failure, invalid delivery configuration and missing request identifiers faulted the job as expected.
- **Read-only guarantee:** all 56 source queue records retained their original status after verification.

The current queue contains older records from 27–28 December: two New, three Abandoned, two Successful and 49 Deleted history records. This is not a fresh completed performer run of the assignment example. The Reporter works; a final submission with new reservation results requires the team to complete its intended dispatcher/performer run first, then run Main again. Do not hardcode the brief's expected counts or reset the queue merely to make a screenshot match.

## Flow and workflows

1. **Initialization:** load Settings and Constants, validate the source and paths.
2. **Get Transaction Data:** return one Object sentinel representing the entire daily report. The second call returns Nothing.
3. **Process Transaction:** resolve the day; read all final queue records; select the reporting window; build and save the workbook; deliver one summary.
4. **End Process:** finish successfully or fault with the original exception. There is no automatic resend after an ambiguous SMTP outcome.

| Workflow | Responsibility |
|---|---|
| `GetReportWindow` | Resolve inclusive UTC start and exclusive next-day start from the configured Cairo date. |
| `GetTodaysQueueItems` | Read-only Get Queue Items with Filter Builder status rules, pagination, creation metadata and exact UTC date selection. |
| `ReadSampleQueueItems` | Fictional local JSON adapter for isolated tests; never creates Orchestrator items. |
| `BuildDailyReport` | One final Request / Status / Reason row per request, plus counts from that same table. |
| `WriteDailyReport` | Write a temporary workbook and replace the report only after successful saving. No Excel desktop requirement. |
| `SendReportEmail` | Preview or send one message to ReporterMail with the closed workbook attached. Retrieve the SecureString credential only in its consuming scope. |
| `SaveEmailCopy` | Save an openable EML with the workbook and dispose the attachment stream in Finally. |

### Date filtering and server compatibility

The team's server rejects CreationTime in OData filters. The Reporter therefore uses **Get Queue Items + Filter Builder** to exclude New, InProgress and Retried, then uses the native **Orchestrator HTTP Request** activity to read only Id and CreationTime for each page. Authentication and folder headers come from the connected Robot. UTC day bounds are applied locally; no API security setting is disabled.

`PropsImportedIntoFilterBuilder=True` prevents empty legacy filter properties from replacing the authored rules. Effective page size is capped at 20 so the metadata query remains below the server's OData node-count limit. The historical live test proved both the date selection and multiple-page traversal. Missing metadata or the configured MaxQueuePages limit faults the job instead of emailing incomplete results.

### Report rules

- Scope is **creation during the configured calendar day**, across all performers. Blank ReportDate means today in ReportTimeZone; a fixed date uses `yyyy-MM-dd`.
- Exclude New, InProgress and Retried. Preserve other final statuses, including Successful, Failed, Abandoned and Deleted.
- Request comes from trimmed QueueItem.Reference, falling back to SpecificContent[`Request ID`]. Missing both fails visibly.
- Defensively deduplicate terminal records by Request, preferring highest RetryNo and then highest queue item Id.
- Successful rows have blank Reason. Other outcomes use ProcessingException.Reason, then Details, then an explicit missing-reason message.
- Dispatcher-rejected requests never added to the queue are outside this data source.
- Run after all performers finish, without concurrent updates or queue deletion during paging.

## Output and email evidence

`Output\TeamReport` contains:

| File | Meaning |
|---|---|
| DailyReport.xlsx | Actual daily workbook, sheet DailyReport, columns Request / Status / Reason. |
| ReporterEmail.eml | Local copy promoted after successful SMTP submission. |
| Received-ReporterEmail.eml | Actual inbox message fetched read-only during verification. |
| Reporter.txt | Native execution log exported for the verified team run. |

A pending EML means delivery is unconfirmed; check the sending account before rerunning. A successful rerun sends another summary. Outputs are replaced on subsequent runs, so preserve final submission evidence first.

Historical previews are in `Output\TeamHistoricalValidation`; the empty-day preview is in `Output\TeamTodayPreview`. Fictional sample outputs remain under `Tests\Output`. Preview files explicitly say NOT SENT. The earlier one-off SMTP test is retained separately under `Verification\SMTP-Test`.

## Tests and handover

Keep hidden `.variations` files when copying the project. `Tests\ReporterRules_TestCase.xaml` is registered with six Given / When / Then variations; run its parent in Test Explorer to execute all rows. Test data arguments are strings to avoid Excel import type conflicts.

Use Main's optional argument for previews:

- `Tests\Config.Normal.json`: fictional seven-request example.
- `Tests\Config.TeamTodayPreview.json`: team date 30 December, no sending.
- `Tests\Config.TeamHistorical.json`: team date 28 December, two-item pages, no sending.

For a normal live run, leave the argument blank. Change ReportDate or preview settings deliberately; never send fictional test results as a production summary.

`Verification\Team-EndToEnd-Summary.json` is the current authoritative result. It accompanies the full native run, build, Robot identity, received-email proof and unchanged-queue snapshot. Earlier logs document the original personal test phase and intermediate failures; they are not current blockers.

**GitHub source checkout:** generated `Output`, `Tests\Output`, runtime caches and raw `Verification` logs/messages are intentionally ignored. They are created locally when running the project and are included in the separate handover ZIP where applicable. See `Validation-Results.md` for the verification summary committed with the source. Preserve the hidden `.variations` folder: its test data is required after cloning.

To transfer, copy the entire project or extract `Hotel_Reporter_MayaElbeltagy.zip`, restore packages and connect the receiving Robot to the same team tenant and folder. Credential assets remain in Orchestrator and are not copied with files. No project was published or pushed to GitHub as part of this verification.

Packages: Excel 3.8.1, System 26.12.0, Mail 2.13.11, Testing 26.10.0, UIAutomation 26.10.11. Modern Windows / VisualBasic. Validation and build passed. Non-blocking analyzer warnings remain for imported test argument naming, pure helper logging and the template's missing Automation Hub URL.
