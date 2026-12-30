<!-- PROJECT-CONTEXT:START -->
<!-- discovery-metadata: cs=0 xaml=18 deps=5 -->
# Hotel Reporter

Read README.md and .claude/rules/project-context.md before edits. Native VB/XAML, four REFramework states and one Object sentinel for the entire daily report. Do not consume or update source QueueItems.

Default Data/Config.json and Data/Config.Team.json now target team2_hb4hrz / DefaultTenant, ReservationQueue, API folder team2rtu@gmail.com's workspace (browser label My Workspace), Credential asset LeaveHR_SMTP, recipient team2rtu@gmail.com, EmailDeliveryMode Smtp. The Robot has been switched to this team account. The user explicitly authorized connection, credential update, end-to-end run and sending. Any subsequent successful Main run sends another message; do not rerun SMTP merely to repeat verification.

Never put passwords in source, Config, logs or ZIP. Do not reset queues, modify Dispatcher/Performer, change tenant security settings, publish or push without authorization. The original personal Preview configuration is preserved as Data/Config.Personal.example.json and requires the personal Robot connection if used.

GetTodaysQueueItems uses native Get Queue Items with Filter Builder final-status exclusions and PropsImportedIntoFilterBuilder=True. CreationTime filters are rejected by the tenant. Native Orchestrator HTTP Request reads Id/CreationTime for each page; filter exact UTC day bounds locally. Effective page size is Math.Min(configured size,20) to respect the OData node-count limit. No security setting was weakened. Missing metadata and page limits fault visibly.

Use UiPath RPA skill, native activities and VB expressions. Preserve IdRefs, validate touched files, build and verify meaningful outputs. No automatic resend after ambiguous SMTP results. Keep six .variations scenarios and tests. Current source: 18 XAML files, no C# workflows, five dependencies.

Verified: build, original 48 native assertions, historical live selection (26 records/28 pages/7 rows), today's zero results across 3 pages, complete native team run, asset retrieval, SMTP and actual inbox receipt with identical attachment. All 56 queue statuses unchanged. Verification/Team-EndToEnd-Summary.json is authoritative. Current queue data is old and incomplete; a fresh completed performer run is needed for final assignment results, not for proving Reporter execution.
<!-- PROJECT-CONTEXT:END -->
