# Classroom Studio 8.1.0 — simplified workflows

Date: November 30, 2026. Planned regular installed-app update.

**Release status: source saved; installer not published.** GitHub Actions artifact storage is full. Final Windows validation and asset publication remain pending. Existing released versions are unchanged.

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

- **431 unit/integration tests passed** locally (Python 3.12), on GitHub Ubuntu (Python 3.13), and on GitHub Windows (Python 3.13), including strict SQLite connection cleanup.
- Static error checks and compilation passed. The dependency audit checked 41 packages and found no known vulnerabilities.
- The full Studio interface smoke passed locally on Python 3.12 and 3.13 and on the Windows source build. No callback errors. It covers light/dark themes, 100/125/150% scaling, the new flows, no downgrade controls, close-button failures and unchanged blueprints.
- Randomized imports, district evidence, missing-grade repair and grade-column/curve regressions passed separately on Python 3.13 with no callback errors. Evidence is under [verification_8_1_0](verification_8_1_0/).
- The first combined legacy smoke still expected the old standards workflow and button label; those fixtures are corrected, and inherited standards are now explicitly checked. A local combined stress run subsequently hit a native Tk crash. The individual remaining workflows passed, but a clean final native run is still required; this is not a passed full installer qualification.
- The initial Windows run built the executables and installer. Its superseded run was cancelled during native verification after artifact storage was confirmed full, to avoid spending additional build allowance. GitHub also rejected diagnostic artifact upload. No installer from that run was published.

### Resume publication

Once artifact storage is available, dispatch **Tests and dependency audit** and **Build Windows app** from the current `main` branch. Do not rerun the superseded initial commit. Complete native install/reinstall/uninstall, in-place upgrade and packaged Studio checks, verify the signed manifest against the installer, then upload assets and publish the saved `v8.1.0` release draft. The final fixture/evidence commit skips automatic CI deliberately while uploads are blocked. No build artifacts or historical releases were deleted.

Checks cover batch atomicity, local-curve preservation, unchanged duplicate imports, pending/excused/missing distinctions, stale grading term/context rejection, unresolved mapping validation, class-scoped Today data, module selection memory, multi-selection retention, Guided home scope changes, combined CSV review, appearance/data routes, close-button failures, light/dark scaling, Classic navigation and unchanged blueprints.

## Boundaries

This release does not remove Canvas permissions or change what the district exposes through its APIs. Question-level New Quiz analysis may still need the supported reports when the API cannot supply it. Randomized QTI bank configuration and district-specific conversion still require the existing Canvas finishing steps. AI recommendations remain reviewable suggestions. Fictional-service tests do not certify a live teacher account or every district configuration.
