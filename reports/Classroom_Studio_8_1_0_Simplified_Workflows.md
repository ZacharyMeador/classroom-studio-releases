# Classroom Studio 8.1.0 — simplified workflows

Date: November 30, 2026. Regular installed-app update; not a preview.

## Approved scope

| # | Simplification | Implemented behavior |
|---|---|---|
| 1 | Direct Canvas scores | Select several assignments, choose **Import scores**, review once, apply to the local Gradebook. No assessment or standards setup required, including New Quiz totals. |
| 2 | One Add / import entry | Available in the workspace header, Assignments and Gradebook. Choose Canvas, supported files, question library, or manual work. File headers distinguish gradebooks, Canvas reports and supported assessment evidence. |
| 3 | Shared class context | Class and grading term stay visible. Canvas follows the linked course, retains section linkage and remembers the selected module per course. |
| 4 | One import review | Scores show exceptions first with All changes available. Canvas CSV review includes question changes and student matching in the same dialog. |
| 5 | Assignment details | One Assignments list opens Scores, Questions, Standards and Analysis tabs. Existing detailed scoring, curves, publication, charts and export remain reachable. |
| 6 | Class defaults | New assessments inherit the saved class standards edition. Teachers can choose another edition or custom framework; imports fall back to General when no default exists. |
| 7 | Standards review | Unresolved mappings appear first. Select several questions and apply validated standard/skill codes together. Full question lists, edition override and existing AI/manual review remain available. |
| 8 | Roster home | Courses → Roster opens the shared roster with Canvas access, file/paste import and manual editing. Student records link back here. Alphabetical additions and identity review remain. |
| 9 | Column actions | Existing column menu retains curves and all column operations; Assignment details now opens the shared view. Main import entry replaces repetitive file controls in the simpler toolbar. |
| 10 | Question library | Selecting a bank previews it automatically. Clear actions lead to randomized-question planning, Create Canvas draft and Transfer status; pending transfers recheck status. |
| 11 | Appearance | Existing theme, palette, background and sizing controls share one page with live preview, navigation, startup, visible workspaces and interface options. |
| 12 | Relevant controls | Connected credentials collapse behind Edit connection. AI provider fields appear only where applicable; existing AP-specific fields remain conditional. |
| 13 | Actionable Today | Attendance opens click-through mode, passes follow the selected class, follow-ups and pending imports open directly. Both Guided home and overview work with the new scope. |
| 14 | Reports versus local data | Report a bug focuses on capture/review/send; optional delivery setup is collapsed. Settings → Local data & backups owns cleanup and reset, retaining warnings and confirmation. |
| Extra | Focus Today on one class | **Focus on** selects a local class or **All classes**. Counts and attention lists scope attendance, missing work, active passes, follow-ups and pending imports together. |

## Data safeguards

- One batch of Canvas scores applies in one database transaction. Changed class linkage, grading term, local grades or collected data invalidate a stale review.
- Canvas assignment IDs and student IDs drive matching. Re-import updates existing columns and preserves local edits/curves; ambiguous IDs stop the import. Students outside the linked roster are explicitly excluded in review.
- Existing grading policy is unchanged: Canvas missing=true imports zero, excused imports EX. Pending/uncollected values are distinguished from confirmed missing work; a new incomplete column stays excluded from totals until enabled. Enabled Gradebook blanks retain the existing zero policy.
- Randomized question identity, numbering, calculations and QTI validation are unchanged. Bulk standards editing changes mappings only.
- No classroom blueprint editing or geometry logic changed. No database schema change.
- No in-app downgrade. Older installers remain on GitHub; automatic newer-version updates remain enabled. Appearance/navigation choices do not install old versions.
- Report checks use coded diagnostics. No student records, credentials or real question content are included in the verification fixtures or this report.

## Verification

Local Python 3.12 verification: **431 unit/integration tests passed**, including strict SQLite connection cleanup. Static error checks and compilation passed. The real Tk smoke completed with no callback errors, covering light/dark themes, 100/125/150% scaling, the new flows and existing close/cleanup behavior. Native Windows source, installer and packaged-app verification will run before publication; its results and asset digests are appended when complete.

Checks cover batch atomicity, local-curve preservation, unchanged duplicate imports, pending/excused/missing distinctions, stale grading term/context rejection, unresolved mapping validation, class-scoped Today data, module selection memory, multi-selection retention, Guided home scope changes, combined CSV review, appearance/data routes, close-button failures, light/dark scaling, Classic navigation and unchanged blueprints.

## Boundaries

This release does not remove Canvas permissions or change what the district exposes through its APIs. Question-level New Quiz analysis may still need the supported reports when the API cannot supply it. Randomized QTI bank configuration and district-specific conversion still require the existing Canvas finishing steps. AI recommendations remain reviewable suggestions. Fictional-service tests do not certify a live teacher account or every district configuration.
