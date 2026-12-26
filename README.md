# ClassView Testing — fictional data only

This repository is a separate staging environment. Never import real pupil data or production backups. Live releases are approved separately.

# ClassView 3.25.0 — deployment

## Install
Before updating, export a backup from your currently installed version and confirm you can locate it. Replace the six application files in your existing GitHub Pages repository, keeping the same URL and browser storage. Do not upload any pupil data, backup or photo sheet to GitHub. Reload online; Settings should show 3.24.0. Do not clear browser data to refresh.

Use the separate 3.8 fictional import pack for testing. A fresh install has no learner data; the standard blank classroom template has 32 seat positions.

## Rooms and seating
Rooms are independent of classes. Create a classroom before creating a class, choose a template and adjust dimensions and front. Default split-block template: 4 rows x 8 seats, two blocks of 4 with a central aisle, 32 total. Other template options: rows, pairs, groups, horseshoe, exam and blank. Room editor uses the actual geometry; the teaching view visually centers square pupil cards within existing desk bounds. For old layouts with narrow/short desks, these cards may be smaller; use zoom or edit the room layout.

Rooms can be renamed, duplicated or deleted if unused (at least one room is retained so the old class wizard and backups remain compatible). Editing a shared room does not change a class's room assignment. Assign a room using the room picker in teaching mode or during class setup. Saved seating variants require the original room and unchanged layout.

## Teaching
Tap a present, in-class pupil to add a participation tick. Use the pupil details icon for a panel with lesson actions, strategies and details. Multiple flag icons include abbreviations; MED is added to the flag categories. Medical records remain in Bromcom; MED is only a flag. Edit strategies individually (existing notes are kept as newline-separated text).

Warning 1 = warning; warning 2 = marked for removal. The app does not notify Bromcom or automatically remove a pupil. Warnings can be corrected. Pupils marked absent, out of class or removed are excluded from selection. Use Out of class to see active visits across classes. Toilet thresholds default to green below 3 minutes, amber 3–5 minutes, red over 5 minutes, with adjustable global/individual thresholds and a visible optional red alert on the toolbar. Elapsed time is calculated from stored timestamps, not a background process. There are no OS notifications. A red indicator is a prompt to check whereabouts, not a conclusion of truancy. Other movement reasons: Medical, Pastoral, Office, Other.

End lesson asks for confirmation and saves participation, attendance, behaviour and movement events. Open visits are stored as NOT RETURNED, including elapsed time to the end of the lesson; no false return is recorded. Live status resets. The current class's ongoing events survive app reopening once saved. Undo action addresses the most recent live event; finished movements can be voided from history. Voided warning/movement events remain visible with a correction marker and are excluded from summaries.

## Insights
Choose a class, filter by pupil and date range. Reports include participation, absence, warnings, removals, movement, toilet duration, visits over threshold, and visits not returned. Export a CSV or copy a factual summary. Historical 3.8 lessons have no retrospective warning or movement data. Existing history is not deleted. Reports are supplementary records; Bromcom is the official record. No staff/parent communication is sent by the app.

Home includes search, sorting, favourites and an in-progress indication. Class pupils panel includes pupil search and saved seating plans. Focus mode hides secondary tools; no long-press gestures or audio/OS notifications are introduced in this version.

## Storage and safeguards
IndexedDB seating-vault version 1, AES-GCM sealed record and old backup formats retained; new fields are additive. Privacy mode hides pupil names/photos/flags, behaviour and movement indicators, and prevents access to individual reporting panels. Device mode stores the key with ciphertext and is not independent protection from malicious app code or access to an unlocked browser. No external services, tracking, automatic sync or pupil data upload added. Manual school OneDrive backups only. Real pupil data (especially behaviour, movement and medical flags) requires Trust approval and independent security review. Test on fictional data until then.

## Testing status
JavaScript syntax and fictional mocked-DOM model checks passed for fresh empty data, independent room opening, 32-seat geometry, warning/removal/undo, exclusion from questioning, timer boundaries, active movement persistence, return, lesson archive, previous core seating/attendance/history/CSV parsing, encryption and restored backup compatibility. Physical iPad rendering, Apple Pencil gestures, imports, clipboard, offline service worker, actual IndexedDB migration and browser reload behaviours need device acceptance tests. No real pupil data accessed and no GitHub changes published.

## 3.9.1 iPad layout and alert fixes
- Fit all now fills both available width and height in teaching mode. The independent room editor keeps the original room aspect ratio. Fit width and manual zoom remain available.
- Square teaching cards expand within safe neighbor/room/furniture bounds without changing stored desk positions. Dense or irregular rooms may still need zoom. The card uses a compact bounded layout; if there are too many flags, the remaining flags are represented by a +N indicator and remain visible in the pupil panel. Very small cards prioritize the name instead of the photo.
- Pupil action buttons have textual labels and muted colors: green participation/return, amber W1, red W2, distinct movement colors.
- Overdue toilet visits trigger an in-app banner across classes, with Acknowledge or Mark returned. Acknowledgement is stored on the visit; it does not stop the timer. In-app visual alerts only, no sound or background OS notifications.
- Model regression tests and a geometric non-overlap check at 1140 x 600 CSS pixels passed for all 32 split-block seats (106–107 px each). An overdue test verifies acknowledgement suppresses the banner while the pupil remains out. Actual iPad visual layout, text fitting and touch input remain to be checked.

## 3.9.2 tidy interface and complete backups
Routine labels now say Pupil name, Pupil photo and Local workspace. The test-release and school data approval notice remain in Settings and storage security warnings. No real pupil data should be used before school approval and security review.

Settings > Appearance & classroom defaults saves preferred Fit all/Fit width, open classes in focus mode, startup privacy and snap preference. These preferences are part of the same encrypted local database and exported backup. The focus preference applies when opening a class and privacy preference when reopening the app. Manual zoom, current focus/privacy toggles, room/editor selection and row-move mode are temporary. All earlier editable flags, timer thresholds, favourites, classrooms and seating plans remain persistently saved.

Back up now presents two explicit formats: standard readable JSON or optional separately passphrase-encrypted JSON. One complete, timestamped file contains all app data, photos, settings, current lesson records and rooms. Save to the approved school OneDrive folder via the file picker. Confirm only once saved. A standard backup must stay in approved school storage. Restore replaces the current workspace, not merges it; your local storage authentication mode and key are not exported or changed by restoration. No GitHub, OneDrive auto-sync or additional external services.

The model tests additionally verified appearance preferences restored from an AES-GCM snapshot along with room names, and the backup choice panel opens. Actual file picker, iPad rendering, local browser storage and OneDrive restore must be acceptance-tested on the device using fictional records.

## 3.9.3 reset workspace
Settings > Reset workspace presents two deliberate destructive operations:
- Start new academic year: remove all class-linked pupil data, photos, strategies, seating variants, current and historical lesson records. Keep room layouts/furniture, custom flag categories and icons, timer thresholds and appearance defaults.
- Reset entire workspace: clear all user-created classes and rooms/preferences; retain one empty default standard classroom template. Both operations preserve the current local authentication mode and encryption key, previously exported backups and deployment files.

The reset screen offers a complete backup first. Acknowledgement plus typed confirmation (NEW YEAR or RESET) is required. Save the previous academic year's backup to approved school storage and follow school retention rules. Reset writes a replacement sealed record atomically before updating the in-memory workspace. The model tests covered successful year and full resets, the unchanged key, and a simulated failed write preserving old data. Physical iPad testing of IndexedDB and restore is still required with fictional pupils.

## 3.9.4 pupil navigation and popup controls
The Lesson, Strategies and Details tabs use the same header and remain available in the pupil details editor and strategy editor. Save changes stays in Details; unsaved form or strategy changes prompt before switching tabs or closing. The class setup editor retains its original wizard workflow.

Popups now have a persistent top Close button, with the contents scrolling inside the dialog rather than hiding the close control at the bottom of a long panel. Class setup and confirmation messages also have explicit close controls. Closing a confirmation cancels that action. Closing is blocked only during a pending workspace reset/storage operation.

Mocked-DOM regression tests confirmed all three pupil tabs in Details, cancellation of a tab change with unsaved edits, successful tab navigation after confirmation, explicit dialog closure, and the existing reset/storage/seating tests. Actual touch scrolling and popup dismissal must still be checked on iPad.

## 3.9.5 popup dismissal
Unified opening and dismissal for all panels, with an explicit hidden state and safe handling of stale edit guards. Close cancels confirmations, and unsaved pupil edits still require confirmation. No storage format changes.

## 3.10.0 flags and cover PDFs
All pupil flags remain in the card. Dense cards reduce portrait size and scroll their flag region if space is genuinely insufficient; tap flags to open teaching strategies. Cover PDF is accessible from class cards and the normal teaching toolbar (exit focus first). Select photo, flag and strategy inclusion. All PDF creation is local and works offline; exported PDFs are unencrypted. Each landscape A4 page carries the ClassView logo, generated date/time, page number and confidentiality notice. Names, photos (if selected), and flags where space permits are on the map; full flags and strategies (if selected) are on seat-numbered two-column reference pages. The reference pages include all pupils, flags and teaching strategies selected, with seat numbers and unseated pupils. No storage schema changes.

## 3.10.1 refreshed cover document
Modern, print-friendly ClassView-branded layout with rounded seat cards, consistent typography, actual portraits, coloured flag tags and a compact confidentiality footer. Reference pages omit pupils with no selected information unless unseated or the name could not fit on the plan. All selected flags and strategies remain on the reference pages; very dense seats may refer to the reference pages for flags. Generated locally, without changes to storage.

## 3.10.2 uniform cover cards and separate export choices
Fixed portrait, name and flag areas on ordinary seating cards; unusually long names may use a smaller size or refer to the pupil information page. Reference cards match seating cards. Choose Without strategies or With strategies directly in the export panel. Flags and photos remain separate controls. Without strategies never prints strategy notes; flag references remain available if flags are selected.

## 3.10.3 consistent PDF font
Inter is embedded in the app for offline PDF creation. Pupil names use regular weight, not heavy bold. The font is loaded before generating a PDF; other scripts use available fallback glyphs if necessary. No changes to the app interface or storage.

## Inter font licence
Copyright 2020 The Inter Project Authors (https://github.com/rsms/inter)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.

## 3.11.0 individual lesson rewards
End lesson opens a lesson summary and optional individual draw. Default thresholds: 2 ticks for praise (50% chance); 3+ ticks for praise (50%), bonus (25%) or no reward (25%). Settings allow custom names, thresholds and probabilities. Absent pupils are excluded. Privacy mode prevents individual reveal. Results can be revealed individually or together; pending rolls are saved locally and reused on reopening. Saving rewards closes the lesson and records each draw outcome with ticks in history and CSV, not actual MIS issuance. New academic year retains reward settings; full reset restores defaults. Cover PDF no longer includes the seat-reference explanatory footer sentence.

## 3.12.0 follow-ups
Pupil Lesson panel has Add follow-up. Categories: positive home contact, pastoral/friendship, behaviour, learning/support, safeguarding administration, other. Routine reminders support a short optional next-action note; pastoral and safeguarding have no free-text field. Safeguarding reminders require confirmation of immediate action/reporting and are not CPOMS records. Outstanding and completed reminders are available across classes in Follow-ups, with filters and mark done/reopen/delete. The end-lesson summary links to class follow-ups. Data stays in existing local storage and workspace backups, and is excluded from cover PDFs and lesson history CSV. Pupil/class deletion and workspace resets remove associated reminders. Privacy mode blocks details and hides the count.

## 3.13.0 follow-up notes and seating pair reasons
Pastoral and safeguarding follow-ups now have optional free-text notes (500 characters). Safeguarding still requires immediate action/reporting confirmation; the app is not the safeguarding case record. Notes are kept on the follow-up list, not cover PDFs or history exports. Keep apart now has a pupil-by-pupil editor with a reason selection. Pairings are visible from either pupil, existing restrictions remain effective, and reasons appear in the private Strategies panel. Pairing records are removed when a pupil is deleted and follow the existing backup/reset behaviour.

## 3.14.0 pupil picker and no cold call
Select pupil opens a prominent pupil card with a Record answer button, teaching strategies, select another and close without tick. A record action adds one tick and returns to the seating plan. No cold call is a distinct pupil preference, shown as an NC icon/label in teaching mode and hidden in privacy mode. Set it manually on new pupils, edit details, review as a class, or select it in class list/strategy CSV and Word photo sheet import previews. Some common phrases are suggested from text during CSV import, but all options remain editable; review the full class manually. No cold call pupils are excluded from random questions only, not manual ticks or rewards.

## 3.14.1 cover export reliability
Embedded font load is optional and times out safely; the PDF falls back to a native sans-serif face. Photos decode one at a time and each page is compressed immediately, then its canvas is released. If a canvas or JPEG encoder fails, the export retries at lower resolution. Unavailable photos fall back to initials; unavailable logo uses the grid mark. Safe error codes distinguish canvas (01), JPEG (02), PDF assembly (03) and other (04). The app still generates the PDF locally and retains the same data and storage key.

## 3.15.0 teaching and management separation
Teaching toolbar retains attendance, selection, manual swaps, movement, undo and end lesson. Class cards lead to Manage class, which groups pupil setup, classroom/seating setup, imports, history and cover exports. Normal teaching header includes Find pupil and Manage class; these are hidden in focus mode. Classroom assignment, regeneration and clearing are management actions. Pupil Strategies and the random selection popup now have a derived ClassView strategies section for no cold call, front row, locked seat, keep-apart reasons and keep-together names. The imported/manual strategies remain editable; derived strategies update whenever settings change. The with-strategies cover PDF also includes no-cold-call, front-row and locked-seat guidance; no named seating restrictions or reasons are exported.

## 3.16.0 classroom interaction and setup
Tap an occupied seat in teaching mode to open pupil actions. The first action is Record answer, which records exactly one tick and closes the panel; Close or tapping the backdrop dismisses without recording a tick. Privacy mode opens an anonymous seat-only participation panel. Attendance and swap modes retain their original tap actions. Pupil detail and strategy saves close the panel after local save succeeds, and unsaved edits are still guarded. Keep-apart restrictions support a shared optional reference note, visible from either pupil, alongside the categorical reason. Notes are intentionally omitted from cover PDF system strategies. Use brief references instead of copying sensitive correspondence. Class setup progresses through 12 single-topic screens; subject, year, colour and classroom use choices; custom subject/year are supported. Skip optional sections or save and exit, then use Manage class. Completing a lesson returns Home and clears live status; opening a class for teaching starts a fresh lesson. No change to encryption/storage keys or backup envelope.

## 3.17.0 temporary and permanent seat swaps
In Swap seats, tap two occupied seats or an occupied and empty seat. Choose Just this lesson, Permanent change or Cancel. Lesson-only seating survives reopening and is restored when the lesson is finished; Restore normal seating in the swap toolbar reverts it early. Undo restores both the temporary arrangement and the permanent baseline. Permanent swaps on seats not affected by existing temporary moves remain available. If a chosen seat has a temporary move, restore usual seats before making a permanent change there. Regeneration, room reassignment, placing previously unseated pupils, replacing class lists, and layout edits in rooms with temporary changes require normal seating to be restored first. Saved plans and cover PDFs use usual seating. Existing backups remain readable. Do not downgrade while a temporary seating plan is active.

## 3.18.0 guided pupil review and behaviour reasons
Class setup now shows one pupil at a time at Seating requirements. Review name/photo, imported strategies, flags and current generated strategies; confirm front-row/no-cold-call/locked-seat options and named keep-apart/together preferences. Swipe the photo/name area or use Previous/Next; edits are committed on navigation, including Save & exit. A front-row wording hint is only a suggestion, not an automatic seating rule. The final pupil advances to Arrange seating. Generate seating uses a constrained, bounded search and automatically opens a visual preview on success. If no valid plan is found, an error explains the problem without advancing or changing the existing plan. Finish without generating and manual arrangement are still available.
Settings are grouped by teaching and behaviour, pupils and classroom, privacy and security, backup and restore, and workspace. Warning and removal reasons can be edited; the teacher selects the category (or Not specified) and can add a factual note before saving. Reasons/notes are stored in lesson history and CSV export, not cover PDFs. Existing records retain their original reason even if a reason is renamed. A year reset keeps the reason list; full reset restores defaults. No change to storage keys or backup envelope. Test with the previous fictional import pack. Actual iPad gestures and layout require device testing.

## 3.18.1 Settings spacing
Settings uses independently stacked columns on landscape iPads and a single-column layout on smaller screens. Group headings have deliberate margins, rows are more compact, and buttons remain at least 44 CSS pixels high. No changes to data or storage.

## 3.18.2 Removal visibility
A removed pupil remains in their usual seat, with a prominent red REMOVED banner, red outline, muted photo, and name. Removed count is shown in the teaching summary, and the card remains tappable for review/undo. Privacy mode does not reveal behaviour markers or removal counts. End lesson clears the live removal indicator but retains the history.

## 3.18.3 Restorative conversations
Settings > Teaching & behaviour > Restorative conversations is opt-in (off by default). When enabled, a W2 removal creates one restorative conversation reminder, linked to the pupil and removal event, in Follow-ups. No extra reminder is created for W1 or for an already removed pupil. Turning the setting off affects future removals only. Pending automated reminders are cancelled if the associated removal is undone or voided, while completed conversations are retained and show that the source was corrected. Manual restorative conversation reminders can be added independently. The setting is stored with the existing workspace, retained by academic-year reset, and cleared by full reset. No behaviour notes are duplicated into the reminder or exported to cover PDFs.

## 3.18.4 Warning recording reminder
Settings > Teaching & behaviour > Warning recording reminder. Off by default; enable and edit the question. When enabled, recording W1 requires selecting Yes or Not yet before saving. Not yet still records the warning. The original question and response appear in lesson history and the history CSV; they are not used for cover PDFs. No prompt is added for W2. Setting is kept by academic-year reset, and removed by full reset.

## 3.18.5 Optional W2 strategy reminder
Settings > Teaching & behaviour > Strategy reminder before removal (off by default). When enabled and the pupil has recorded strategies, W2 displays teaching strategies and existing ClassView strategies before saving. The initial W1 workflow is unchanged. Tried / Not yet / Not applicable is an entirely optional response, and recording a removal never depends on it. No strategies or sensitive note text are copied into behaviour history; only the optional response is stored and exported in history CSV. The setting persists across academic-year reset and is cleared by full reset. No change to storage keys or backup envelope.

## 3.19.0 Behaviour dashboard
Open Insights > class Behaviour dashboard, or Manage class > Records and exports. Filter class/pupil and lesson period; see W1/W2 totals and attended pupil-lesson rates, trends, and pupil before/after comparisons. Context is recorded prospectively at lesson start and monitored during ordinary actions/render and at end. It records a seat label and fingerprints of seating/adjacent peers and strategy version, not copied strategy text. Lessons with changed context mid-lesson or missing context are not used in before/after comparisons. Up to five attended lessons on each side of the latest stable change are compared; other changing context and small samples are flagged. Older records count in totals but cannot be used retrospectively to assign seating/strategy context. Observed differences do not establish causation. Existing local storage/backup envelope unchanged.

## 3.24.0 Group insights and dark appearance
Behaviour dashboard includes SEND (SEN/EHCP/SEND), non-SEND, PP, non-PP, individual configured or historically observed flags and no-flags groups. Membership is captured alongside new lesson contexts, with mid-lesson changes and older unknown membership excluded from group rates. Groups overlap. Small attended samples are marked. Appearance in Settings > Pupils & classroom > Teaching view & room defaults offers Light, Dark and Match iPad appearance. Saved locally and in the existing backup preferences. Pupil photos are not inverted and cover PDFs remain print-oriented.

## 3.20.0 Class reward wheel and secret student
One weighted wheel spin per lesson, with the current praise/bonus thresholds and chance settings. The selected reward applies to all present pupils meeting its threshold. No subsequent spin in the same lesson. Old archived individual reward records remain unchanged; an unrecorded legacy individual draw is superseded if a new wheel is spun. The secret student is manually selected after attendance, from present pupils who are not out of class or removed. The identity is hidden until explicitly opened by the teacher, with a manual met/not met/not assessed decision and separately configurable individual reward. Both features remain local and are archived in lesson history.

## 3.21.0 Flexible reward wheel and personalisation
Edit up to 24 segments (names, threshold, chance, colour, no-reward option). The chances must sum to 100%; equal split distributes whole-percent shares. Zero-percent segments are retained but not spun. Legacy reward settings and pending wheel spins remain readable; historical events keep their original labels. Profile name, school/department and greeting are optional, stored locally and in full backups. Academic year reset retains preferences; full reset clears them. Removed test-build wording from the UI, retained pupil data approval and security reminders.

## 3.22.0 Restorative practice
Optional structured Prepare / Understand / Reflect / Reinforce / Support / Reset prompts, teacher-recorded status and observations, expectations, support and follow-up. Linked removal uses active W1 and W2 from the same lesson. Optional reviews count attended lessons started after the recorded conversation. Communication drafts use local templates, no AI/API or external pupil data processing; recipient name and email draft are not saved. Teacher reviews, opens mail client or copies, and marks contacted manually. Pupil tab, follow-ups, history and behaviour dashboard expose records while privacy mode blocks access. Academic-year reset retains prompt preferences only.

## 3.24.0
Single-panel restorative workflow, optional discussion and action chips, supportive editable email drafts, Outlook and default mail handoffs plus copy. Outlook app launch must be checked on iPad.

## 3.24.0
Separate autosaving restorative notes, support bank, tracked interventions, default review after three attended subsequent lessons. Reviews appear in Follow-ups and end-of-lesson notices.

## 3.24.1
Icon-led support menu and concrete classroom strategy labels; refreshed student-facing prompts. Existing pupil records are unchanged.

## 3.25.0
Full-screen restorative, support, review and email screens. Shorter default support bank, simplified seating preferences and visible Monitoring and Action required sections. Existing customised banks and records retained.

## 3.25.1
Restorative support includes a full classroom map editor with multiple draft moves, undo, reset, and one save. Regular and lesson-only changes remain distinct; records and emails describe the intervention in plain language rather than seat numbers. Existing seat-number labels are translated on display, not overwritten. Expanded flag symbol choices retain existing assignments. Optional AI email drafting uses a generic placeholder-only prompt and merges selected pupil details locally; no AI service is connected and no pupil data is sent by ClassView. Review all drafts before sending.

## 3.26.0
Replaced the experimental placeholder-based AI handoff with an improved, entirely local restorative email drafter. Recipient-specific closing wording, independent tone and length controls, formatted action summaries, explicit warning and removal facts, and review deduplication. Extra warning notes, individual conversation notes, further actions, support personalisation and review comments are opt-in. Recipient details and manual draft edits are not saved. Outlook, Mail and Copy remain available. Existing mail tone preferences migrate with no change to the storage schema. No external AI service or network access added.

## 3.28.0
Class planning overview is accessible from Home (current class) and Manage class. It groups existing matching written strategies and actual seating/questioning preferences, offers editable suggested planning categories, shows overlapping pupil flag counts, recent attendance-aware recorded answer counts, recent warnings/removals and linked intervention reviews. Next-lesson reminders can apply to the whole class or an optional pupil; outstanding reminders appear before deliberately starting a new lesson, remain until explicitly completed/deleted, and do not interrupt resuming a lesson. Completed reminders can be reopened. All planning fields are included in the existing encrypted local storage and complete backup; orphaned pupil reminders and obsolete category assignments are removed on save. Privacy mode blocks individual planning information. No network connection, AI or new service is required.

## 3.28.0 — security hardening (19 December 2026)
- Pupil information import template is now headers only; no real class data is included. CSV values are quoted and formula-like prefixes (including whitespace/control and full-width variants) are neutralized. CSV interpretation still depends on the spreadsheet client; do not re-save dangerous formulas or bypass Excel warnings.
- CSV file limit 2 MB; 1,001 rows including header, 100 columns and 20,000 characters per cell. Individual photo inputs are limited to 15 MB, decoded locally, resized to at most 512 pixels on the longest edge, and re-encoded as JPEG to omit original EXIF metadata. Word photo imports use the same conversion. Unsupported images are skipped or rejected; original imported photos already in the workspace are not modified.
- Backup restore limits files to 100 MB and validates bounded nesting, core types, unique within-class pupil IDs, room geometry, room references, supported photo data URLs, history and settings structures. Legacy dangling seat/peer references are normalized on restore. Valid 3.27 backups retain existing data and encryption format; unusually large or malformed backups may require assistance. Validation is not a comprehensive independent security guarantee.
- Restore writes the validated encrypted replacement in a transaction before applying it to the workspace. Failed writes leave the previous workspace in memory. The existing IndexedDB store and AES-GCM/PBKDF2 format remain unchanged; each write adds a revision marker. Concurrent 3.28 app contexts using stale revisions cannot overwrite the current record, including erase operations. Close all older instances before updating; older app versions do not implement this check. After a conflict, export an emergency backup of unsaved changes and reopen rather than attempting to overwrite.
- Script CSP permits only hashes of the two bundled scripts; static HTML click handlers have been moved to the hashed application script. No external code, analytics, AI, or network connection destination introduced. CSP cannot protect against a compromised release that changes its own policy.
- Cover export starts without photos, flags, or strategies; sensitive options require confirmation. History CSV, report copy and mail handoff show destination reminders/confirmations. Outlook remains the recommended route; default Mail and Copy are retained on request. Encrypted backup is now the recommended option; standard readable JSON remains available. The app cannot determine the selected OneDrive folder, Microsoft account, clipboard/iCloud configuration, or printer.
- Pupil removal explicitly retains lesson history. Pupil details also offers authorised clearing of individual history, follow-ups and reminders. Aggregate results and other records may still reference the pupil; backups and official records are not affected. This is not a right-to-erasure workflow. Trust retention policies govern any deletion.
- Device mode remains available and retains the same key storage; optional passphrase mode provides independent locking. No mandatory new passphrase. No change to existing GitHub Pages origin; compromised same-origin code, browser/device access, and unauthorized cloud destinations remain residual risks.
- All prior mocked-DOM fictional regression scenarios and targeted security tests passed: AES-GCM wrong-key/tamper rejection, blank template, spreadsheet cell prefix handling, invalid records/duplicate IDs/invalid photos, CSV bounds, restore failure/success, and simulated revision conflict and guarded erase. CSP hashes statically verified. Actual iPad Safari, IndexedDB concurrency, offline updates, Word/photo decode, real Excel import/export and OS/account controls remain acceptance tests. No real pupil data used, no GitHub deployment made.

### Upgrade and acceptance
1. In the current version, export a complete backup to the approved school OneDrive location. Keep that file until a new backup has been successfully restored with fictional data. Close all ClassView tabs and Home Screen instances.
2. Replace all six deployment files together. Reopen online so the new app shell loads, check Settings version 3.28.0, then confirm offline opening. Do not clear browser/site data.
3. With fictional records, verify blank template; CSV/Word/individual photos; existing classes, rooms, history and settings; privacy; cover export; backup and restore; email choices; two-window conflict handling. Use separate throwaway fictional workspaces for destructive reset and history-clear tests.
4. Obtain Trust approval of the actual device, storage, hosting, GitHub release controls, retention, and safeguarding workflow before live pupil data. This release does not certify GDPR compliance or guarantee Microsoft-only storage.

## 3.28.1 — Share sheet exports (testing only)
- Complete backups, cover PDFs and lesson-history CSVs now prepare locally first. Select **Share / save file** to open the native share sheet, then select your approved school OneDrive account/folder (or approved printer for cover). ClassView cannot verify the destination. Blank CSV templates remain ordinary downloads because they contain no pupil records.
- JSON backups use the same format; when the browser refuses JSON file sharing but supports plain text, the identical backup payload can be shared as a .txt file. The restore picker accepts .json and .txt.
- No sensitive export automatically downloads. **Download instead…** is an explicit fallback, with a warning about the device's normal download folder, including personal iCloud. Never continue to an unapproved location. If neither route is suitable, stop and contact Trust IT.
- After sharing, verify the file in the school OneDrive folder before selecting **Confirm saved to school OneDrive**. A cancelled share is not recorded as a confirmed backup. If app locking closes the panel during sharing, the exported file may be saved without confirmation; check OneDrive directly. No promise of automatic upload or sync.
- Regression and targeted simulated-share tests passed (unchanged file contents, JSON-to-text fallback, cancellation, no automatic download, manual confirmation, privacy and unsupported-share handling). Actual Safari/iPadOS share target availability, Files and OneDrive accounts, printing, and file recovery must be checked with fictional records. Live application unchanged.

## 3.29.1 — compact backup and export controls (testing only)
- The main backup panel now shows approved destination, last confirmed backup and one primary Save backup action for standard backups. The standard (readable) format is the initial preference, consistent with the requested school OneDrive workflow; it is only suitable with Trust approval. Encrypted backup preparation and explicit user passphrase remain available under Advanced options. Preference is saved with the workspace and kept for an academic-year reset.
- The standard backup payload is prepared locally upon opening the panel; pressing Save backup opens the native share sheet directly, if supported. Confirmation is hidden until the share sheet succeeds or a user explicitly requests a download; confirm only after verifying the file in the school Microsoft account. Cancellation does not count as a backup.
- Cover PDFs and history exports use a matching compact share panel. Explicit download fallback is moved under Advanced options (expanded if native sharing is unsupported). The fallback warning is unchanged. No automatic sensitive-file downloads.
- The "School OneDrive" label describes the approved destination, not a verified file provider or linked account. iPadOS requires the OneDrive integration in Files; ClassView cannot override OS or school restrictions.
- Existing mocked-DOM regression and security tests and new compact-export tests passed using fictional records: direct share, preference persistence, encrypted backup contents, standard backup validation, no unsolicited download, post-share confirmation. Real iPad appearance and share destinations need acceptance testing. Live deployment unchanged.

### 3.29.1 testing
- Local line-style pupil flag symbols, PP flag, no-cold-call symbol, searchable symbol picker, optional colour and badge preview. Existing custom glyphs remain available.
- No changes to network access or backup format. Use the separate fictional restore file only in the testing workspace.

### 3.29.1 testing
- Smaller live toolbar with local line icons and compact Undo.
- Lesson pupil panel now shows only Lesson actions and Strategies. Movement reasons are a separate selection; the timer and return action remain available.
- Details, editing and individual timer settings are available from class management. Restorative conversations remain available in follow-ups and administrative pupil support. Automatic removal follow-ups are unchanged.
- Large random-pupil panel with answer action, read-only strategies and pick again.
- No backup, storage, privacy or network policy changes. Verified with the original fictional ten-class restore and simulated regression tests; visual Safari/iPad testing remains necessary.

### 3.29.1 testing
- Plain X with a 44px accessible hit target.
- Out-of-class back navigation separated from movement reason buttons.
- No changes to stored data or lesson workflows.

### 3.29.1 testing — configurable school procedures
- Settings > School procedures: choose each procedure, enable it, set display name and reminder-only, HTTPS website, supported app deep link or Apple Shortcut name. Register reminders are enabled by default; SI, IR, Missing and Support card are opt-in. No school-specific destinations are included.
- W2 offers configured IR workflow; serious incident is a distinct immediate removal, not synthetic warnings. Both use the existing automatic restorative preference.
- Missing (previously in school) and late arrival are explicit attendance choices. Local attendance is not the official register; late/correction reminders can create follow-up tasks. Missing pupils are not silently cleared by Mark all present.
- Support-card movements have neutral elapsed timing. No automatic external submission or pupil-data parameters. Launching a link does not confirm completion.
- Previous backup format and offline policy remain unchanged; annual reset keeps procedure configuration, full reset removes it. Use only approved generic links/shortcuts. Actual app deep-link/Shortcut launch behaviour depends on the iPad and needs manual testing.

### 3.29.1 testing
Separate immediate-removal reasons, clear manual confirmation of external school procedures (opening is not submission), clipboard follow-up icon, Insights spacing and native Pencil/Scribble-friendly text fields. Test with fictional data only. No pupil data added to external links.


## 3.30.0 testing — optional AI email assistant
Fictional data only. Install the accompanying CF Worker 0.2.0 (replace code, retain AI binding and existing LAB_ACCESS_CODE secret). The existing lab remains available. In a restorative conversation, open Draft email, choose recipient/tone/length and optional notes, then use Improve wording with AI. Enter the existing access code once per app session. Disconnect clears it, as does locking/reloading. The standard draft works offline and on failure.
The external request contains only three allowlisted generic values (recipient role, tone, length); no pupil names, warning reasons, notes, class, identifiers, actual email, or school-specific details. A generic wording frame is validated at Worker and browser, then merged with the existing locally generated factual paragraphs, greeting and sign-off. Check every draft manually; AI cannot summarise the contents of private notes or establish the facts. No automatic email sending. The CSP now permits a single exact HTTPS Worker endpoint; no other fetch destinations. The Worker accepts the testing GitHub Pages origin (origin is shared by its repositories, not path-specific), requires the existing access code and rejects other input fields. This is not a guarantee against malicious changes to deployed code. Cloudflare sees network metadata, access authentication and generic selections. No new storage or backup fields.
Do not install this testing release on a live pupil-data workspace. School approval and a further security review would be required before enabling external AI in a live release.

## 3.30.1 testing — AI diagnostics
Worker 0.2.1 normalises harmless line spacing around the exact [FACTS] token, still rejects extra or missing tokens, markup and links, and allows more generation tokens. ClassView reports a specific controlled error for network, authentication, rate limit, invalid frame, inference or configuration; keeps local draft unchanged on failure. No new data fields, connections or security exceptions.

## 3.30.2 testing — AI button feedback
Every tap provides visible feedback, prompts for missing code, and reports local preparation, connection or merge failure. Existing manual edits require a second deliberate tap rather than a nested popup. No Worker or security changes.

## 3.30.3 testing — follow-up scrolling and automatic AI drafting
Follow-up reviews and conversations opened from Follow-ups use a full-screen non-modal work surface; background content is inert until closed and list scroll position is restored. The action confirmation dialog stays separate. Connect to AI once per session; subsequent drafts automatically use the validated generic frame, cached in memory per recipient/tone/length. Manual edits are protected and standard email remains usable on failure. No Worker or external data changes.

## 3.38.0 combined testing release — read this first

This is a fictional-data testing release, not approval for live pupil records.

1. Back up the current ClassView test workspace. Upload the six files from the root of this ZIP (index.html, icon-192.png, icon-512.png, manifest.webmanifest, sw.js and README.md) to the existing classview-testing/classview repository, replacing their namesakes.
2. No Cloudflare update is required if Worker 0.3.2 is already deployed. Keep the existing binding and LAB_ACCESS_CODE secret.
3. In ClassView, open Settings > Communication & AI > Edit. Enter your existing Cloudflare access key (not a provider API token), test connection, customise names/greetings/sign-off/client, and save. It remains saved across reloads on that browser origin. Disconnect or full workspace reset/erase clears it. It is stored in browser localStorage, not encrypted independently and not included in workspace backup. Compromised client code could read it: revoke/rotate the key if needed. Other communication preferences are in the ordinary workspace backup.
4. Test with fictional data only. AI suggestions are opt-in per request; only fixed feature and topic enums are sent. There is no transmission of actual lesson topics, class statistics, free-text notes, warning reasons, names, photos, medical or safeguarding data in these AI requests. Email facts are merged on-device; all output is advisory and must be reviewed. Suggestions are generic, not personalised analysis. The Worker does not automatically send emails or change pupil records.
5. The Follow-ups inbox now uses a full-width list and separate full-screen detail pages. Other panels retain their existing handling. Existing lesson planning, behaviour data, or pupil record logic is preserved. AI suggestions remain accessible in whole-class Behaviour, restorative conversation opening and support review. The AI planning assistant has been removed. Positive home contact has a local-first email composer.
6. Verify 3.37.0 appears in Settings after reloading. Existing backups remain compatible. The app is designed to work offline without AI.

Validation: existing automated model/DOM-stub regression suite passed (seating, teaching, review, history, import, reset, encryption, revision checks, backup/restore, privacy, exports); targeted simulated tests passed for key persistence/exclusion, communication prefs, automatic drafting and caching, positive emails, manual edits, dock lifecycle, generic advice request validation and mocked Worker routes including CORS/rejection. CSP hashes and archive verified. These are logic-level simulations, not a real iPad/Safari test; the local browser executable was unavailable. No live Cloudflare requests were made using your credentials. Please verify scrolling with touch and Apple Pencil and the actual Worker response before relying on this release. No changes were published.

## 3.34.1 connection test feedback
The Test connection button immediately displays a spinner and Testing…; on success it shows a green ✓ Connected button that can be pressed to retest; on failure it shows Retry connection and an explanatory message. Changing the key or disconnecting resets the button and cancels stale tests. No Cloudflare Worker update is required if 0.3.0 has already been deployed.

## 3.34.2 — follow-ups and advice reliability
No split screen. Follow-ups are a full-width list with direct actions; details use an independent full-screen work surface and one scroll area. Deploy the included Cloudflare Worker 0.3.1 (retain the existing AI binding and LAB_ACCESS_CODE secret) for the new advice connection check and improved prompts. The test distinguishes email connectivity from advice endpoint availability; it does not guarantee inference success. AI advisory controls provide clearly labelled built-in suggestions if the external request fails. No pupil data, free-text notes, warning statistics, names or dates are sent to the advice endpoint. Only fixed topic identifiers.

## 3.35.0 — restorative flow
Teacher preparation (incident, strategies, recent recorded behaviour and private notes), a student-facing conversation with per-question notes and support actions, then outcome and optional staff/parent contact. Progress and notes persist locally. Preparation notes are never included in email drafts or sent to AI. Drafting a staff email creates an outstanding contact; only explicitly marking contacted completes it. Existing review periods, follow-ups and records are retained. The pending contact decision is included in Action required until finished.

## 3.35.1 — refinement
Positive contact is composed locally without a generic AI wrapper; teacher reviews free-text notes and signs off using existing preferences. Restorative conversation is more compact, with full warning terminology, larger notes area, optional prompts, and collapsible support/strategies. AI advice accepts an additional manually-selected allowlisted focus; no pupil-specific information is sent. Whole-class warning comparison is calculated locally. Deploy Worker 0.3.2 to enable the focus choices.

## 3.35.2 — remove AI lesson planning assistant
Removed AI planning UI, settings toggle and client request options. Non-AI planning, pupil strategies, reminders, behaviour reflection, restorative prompts, emails and stored data are unchanged. Existing Cloudflare Worker 0.3.2 remains compatible; no Worker deployment is required. Upload the six root files only.

## 3.35.3 — usability
Follow-up full-screen surfaces lock and restore background scroll. Restorative controls occupy a fixed footer separate from scrolling notes. Seat warning and removal indicators are compact colour-coded icons with full labels available in pupil actions. Positive email has a warmer local template and optional extra factual detail that is not transmitted to AI or automatically saved. Local planning lists outstanding non-safeguarding classroom follow-ups, with no notes copied. Existing AI tools and storage remain unchanged; no Cloudflare update.

## 3.35.4 — Independent work
One lesson toolbar toggle. Suggested highlights from matching local pupil strategies; teacher can set priority, check-in or no highlight via pupil records and setup. Amber priority, blue check-in, green checked. Pupil actions show matching strategies and optional check-in with undo. Check-ins are temporary for the current view, not written to history or used to affect rewards. Absent, removed and away pupils are excluded; privacy mode clears the view. Planning overview and before-lesson interstitial removed; existing reminders retained and accessible in Manage class where present. No AI or Cloudflare changes.

## 3.35.5 — Focus teaching
Focus mode maximises classroom space with auto-fit, a compact room/attendance summary, privacy and exit controls, a tiny fictional-data marker, and five primary teaching controls. Attendance mode retains its register actions and return-to-teaching control. Routine status is hidden but storage errors and toilet alerts stay visible. Exit restores normal zoom and controls; choosing arrange/room leaves focus. Independent work is unchanged and active check-in totals appear in the summary. No changes to pupil data, storage format or AI.

## 3.35.6 — Class launcher
Home has a greeting, date, searchable year-ordered class cards, a conditional outstanding follow-up reminder, and class menus. Room cards show layout previews and action menus. Sidebar collapse is saved with workspace preferences; focus remains sidebar-free. Concise labels retain confidentiality and safety notices. Email drafts are local first; optional generic AI wording is manually requested and no pupil details are sent. Existing data format remains compatible.

## 3.35.7 — Motion polish
Sidebar track width transitions in 230ms with fixed icons and stable card column counts. Labels fade rather than reflow; the disclosure arrow reverses. Page and panel openings, class setup and restorative question changes use short optional opacity transitions, while card menus ease in. Closing dialogs, teaching actions, data and privacy state changes are immediate. Reduced Motion disables decorative motion. No storage or AI changes.

## 3.35.8 — Positive home contact
Achievement notes are multiline, up to 1000 characters, saved with the follow-up and editable in the draft. Positive AI automatically generates a positive-specific placeholder-only email frame when connected and enabled, with manual retry and offline local draft. Only recipient role, tone, length and the fixed purpose positive are transmitted. Pupil/subject names, achievement notes and signature are inserted locally. Deploy Cloudflare Worker 0.3.3 for positive email AI; 0.3.2 continues to support existing restorative/insights tools and local positive email.

## 3.35.9 — Confirmation and parent email polish
A brief bottom-centred animated confirmation appears after successfully adding a follow-up. Parent drafts use the pupil’s first name, including in the subject and occurrences of the pupil’s full name in selected notes; saved records remain unchanged. Supportive parent drafts have a warmer greeting and closing. The compatible Worker 0.3.4 improves generic phrasing without changing the request schema; 0.3.3 remains supported.

## 3.35.10 — Subject-aware email phrasing
Email context uses the actual subject, including custom subjects, with a natural class fallback and tutor-time wording. Positive draft praise uses present tense while recorded achievements remain untouched. Compatible Worker 0.3.5 uses explicit tense and subject-neutral placeholder guidance; no subject or pupil data is sent.

## 3.35.11 — Secret student rotation and positive contact
Fair assessed-turn rotation per class (legacy history contributes); unavailable pupils remain eligible when back, no repeat while an unassessed pupil is waiting. Optional unrestricted random mode. Records and rotation included in the existing backup. Manage class → Secret student history; reset advances round without deleting records. Optional positive email queues at lesson finish only after met expectations, note and reward snapshot kept locally. No automatic sending. Every positive contact fetches its own generic AI frame, cached only per task/options in memory; no new API payload fields. Age-specific encouragement is inserted locally, GCSE preparation only for common academic subjects in Years 10–11. Worker 0.3.6 increases positive wording variety, 0.3.5 remains compatible.

## 3.35.12 — Per-class Secret Student settings
Manage class → Secret student settings. Enable/disable the teaching button and override the global home contact setting per class. Existing classes are enabled by default and inherit global email preferences. Changes apply to future draws; an existing selection can be completed using its original options. Disabling preserves all history and fair rotation. Absent/missing, removed or currently out-of-class pupils are ineligible; an unassessed pupil retains their turn. Cloudflare Worker 0.3.6 unchanged.

## 3.35.13 — Bromcom parent contact
Settings → Communication & AI → Parent / carer contact → Bromcom merge fields. Use the school HTTPS address (optional). Import Admission number in the class list, or edit it in pupil details. Staff route is unchanged. Individual parent drafts use [StudentForename] and a configurable greeting; copy subject and body separately. Follow-ups → Prepare positive home contact CSV: select and review each positive contact, optionally request AI wording (only generic options sent), then share/save the confidential CSV into approved school storage. CSV has Admission Number and Message columns; use a shared subject in Bromcom, insert the recipient greeting using Bromcom’s native fields, then select Message as a temporary dynamic field and test merging multiline content on fictional recipients before any live use. Do not send if fields display literally. No follow-up is completed automatically. Cloudflare 0.3.6 remains unchanged.

## 3.36.0 — Release candidate, testing only
Compact teaching header, grouped settings, searchable follow-up inbox and resumable Clear inbox sessions. Complete only after actual external contact/action; restorative and support outcomes use existing workflows. Admission fields and existing communication preferences are preserved; new defaults use RecipientTitle and RecipientSurname. AI Worker 0.3.6 unchanged. No live pupil data until school approval and security review.

## 3.36.1 — Design refinement (testing only)
System-native typography with medium headings, normal-weight row labels, restrained cards and line icons. Teaching chrome remains compact; class options use grouped lists. Settings now uses Teaching, Workspace, Personalisation and About groups with submenus for Behaviour, Rewards, Restorative conversations and Privacy & security. Follow-ups has a title-line Clear inbox action, segmented tabs, always-visible search, discrete filter controls, and task-first rows. Bulk parent contact remains in Filters and Clear inbox. No storage, AI, backup, pupil data or lesson workflow change. Real iPad visual acceptance still required. Cloudflare Worker 0.3.6 unchanged.

## 3.37.0 — Navigation and review workflow (testing only)
Settings uses non-modal nested administration pages with labeled Back, alongside the sidebar. Binary controls in Settings use switches; the direct switches autosave, and mixed forms retain their existing Save actions. Class management routes back to the originating launcher and room editor returns to its origin. Support review opens directly from the inbox, using a single scroll surface, concise before/during recorded metrics, expandable evidence and optional reflection, observations, explicit next-step choice and fixed Save. Existing outcomes and formal provision rules retained. Local photo headers use validated existing photo data with initials fallback and privacy guard. No changes to AI Worker 0.3.6, backup or storage formats. Test with fictional data only.

## 3.38.0 — Teaching workflow and proactive advice (testing only)
One Manage class route from teaching, explicit Return to lesson, restores viewport and independent check-in session for the original lesson. Restorative preparation, questions and outcomes have a clearer two-column hierarchy, one primary action, and local practical support suggestions responsive to notes. Automatic generic advice requests use fixed feature/choice/focus enums only, cache and throttle requests; built-in guidance is immediately available. No notes, names, records or derived note categories sent. No Worker update needed. Existing safeguards and storage formats unchanged.

## 3.39.0 — Google Drive manual sync pilot
Fictional data only. Add the Worker origin to your Google OAuth Web client, deploy Worker 0.3.7, then Settings > Google Drive sync. Same school Google account and strong sync-only passphrase on both devices; the token expires and is held in memory. Encrypted immutable snapshots are uploaded directly to Drive with drive.file scope. No auto merge, deletion or automatic sync. Export your own backup before loading. Concurrent divergent snapshots stop sync. Sync size limit 45 MiB plaintext; snapshot limit 500. Drive approval and real-device tests required before any real data.

## 3.39.1 — Automatic Google Drive sync (testing only)
After a successful manual save/load, connect to Google in Settings > Google Drive sync, enter the same passphrase and choose Start automatic sync. Session only: no persisted token or sync passphrase. A local preference displays the reconnect indicator after reopening. Uploads are debounced and periodically checked while on dashboard screens, never during active lessons or open dialogs; remote updates are only applied from an idle Home page with an unchanged local baseline. A dirty local workspace and remote change, lost ancestry, or divergent snapshots stop auto sync. Manual backup/restore remains separate. Reset and restore disconnect sync. Offline and expiry preserve local records. Existing encrypted Drive snapshots and Worker 0.3.7 are compatible. No real pupil data until approval and review.

## 3.39.2 — Manual Drive transfer and design polish
Automatic sync is paused in this testing release; no token renewal or background transfers. Settings → Google Drive sync provides visible Save to Google Drive and Load from Google Drive actions, a connection indicator, and a session-only passphrase. Sidebar shows Drive connection status, not a guarantee that changes are synced. Reconnect after reopening or expiry. Manual snapshot engine, Drive permissions, existing encrypted files, app data and backup format unchanged. Simplified restorative preparation (incident, recent behaviour, current strategies and private notes); support additions confined to question 5. Existing Worker 0.3.7 requires no change. Use fictional data only.

## 3.40.0 — Home, Insights and workflow refinements
Favourites are pinned without duplicate Home cards; class ordering and selected subject icon are preserved in workspace backup. Insights summarises recorded first warnings and removals per 100 attended pupil-lessons by date range, with class summaries and existing detailed analysis/history. Comparisons require at least 20 attended pupil-lessons per period; trends are descriptive. Restorative teacher prep and prompts use linked warning context locally. Suggested support is restricted to the configured support catalogue; no warning reasons, derived categories or notes sent to AI. Email starts with recipient and draft; options collapsed, automatic generic wording uses existing preferences and worker. Clickable restorative stages return to preparation or conversation without losing notes; staff follow-up requires a saved outcome. Start again controls preserve existing class, notes and support; reset draft confirms manual edits. Motion options respect system preferences. Manual-only Google Drive and existing storage/backup schema unchanged except optional preferences. Worker 0.3.7 unchanged. Fictional data only.

## 3.40.1 — Clean Insights and restorative workflow
One overall behaviour trend, class rows, three class metrics and focused drilldowns. Trend labels compare both first-warning and removal rates per 100 attended pupil-lessons; comparisons require at least two attended lessons and 20 attended pupil-lessons in each period. Local preparation uses linked incident reasons, earlier attended lesson history and current recorded strategies. Contact workflow presents recipient choices and keeps outstanding actions until explicitly marked contacted. Restorative email has one preferred route, optional alternate sending modes and optional note selection. AI still receives generic wording requests only; no pupil information or case-specific context transmitted. Storage, backups, manual Drive and worker unchanged. Fictional data only.

## 3.40.2 — Compact Manage class and back navigation
Grouped class organisation, seating, settings, records and import/export rows. Direct Delete class from Manage class or class-card menu shares a guarded confirmation; active lessons must end first. Shared classrooms and previous backups are retained. Return links from class-specific insights and follow-ups. Back controls use single-line labels with accessible full text. No storage, backup or Cloudflare changes. Fictional data only.

## 3.41.0 — In-lesson support requests
Previous departures, configurable support teams, local Outlook drafts, explicit sent and response confirmation, waiting times and reminders while app is open, unresolved requests carried into Follow-ups. Optional AI uses Worker 0.3.8 and only fixed enums; fallback local draft. Test with fictional data only.

## 3.41.1 — Selection-led settings
Grouped storage and app access, dedicated mode/passphrase screens, backup format selection, two-step acknowledged reset, steppers for bounded settings including timers and reward chances. Room menu contrast improved in light and dark appearance. Existing storage and backups remain compatible. Cloudflare Worker unchanged.

## 3.42.0 — Custom support requests
Quick reasons, icons and routing, saved recipients and pastoral groups, optional House and Tutor group CSV columns, configurable communication and history. Cloudflare Worker 0.3.9 adds strict scenario codes and natural wording; arbitrary notes never leave the device. Older Worker falls back to local drafting. Explicit sent, response and departure confirmation retained. Test fictional data only.

## 3.42.1 — Support request wording and pastoral routing
Select Pastoral then a specific configured team; matching team is suggested but must be selected explicitly. Notes move before the request question; common shorthand is expanded on-device without inventing facts. Cloudflare Worker 0.3.9 unchanged. No pupil details or notes are sent to AI.

## 3.42.2 — Support request presentation
Email subjects default to pupil initials and tutor group (class name if unavailable), e.g. RL 7T1 - Request for support. Tutor group is editable in pupil details. Distinct primary action, separated navigation and AI status, explicit confirm after opening mail, clearer draft fields. Existing generic subject preference retained. Worker 0.3.9 unchanged.

## 3.42.3 — Edit an unsent support request
Back from a prepared email returns to the request form with recipient, reason and notes selected. Updating changes the same request; manual email edits need confirmation before replacement. After opening a mail app, an explicit not-sent confirmation is required before editing. Confirmed requests remain unchanged. Includes 3.42.2 subject and button improvements.

## 3.43.0 — Teaching and workflow consolidation
Single class options control (including management), compact teaching toolbar with lesson tools, revised pupil cards, understated empty seats, compact focus mode, shared confirmation panels and answer receipt with exact-event undo. Note-specific support wording is composed locally; unknown notes remain intact and are never transmitted. Generic AI requests retain their existing fixed scenario contract. Backup format and storage identifiers unchanged. No Cloudflare update required.

## 3.44.0 — Focus and support requests
Configurable focus controls, compact dock, participation feedback on seats, distinct permission/decline outcomes with local notes. More forgiving local support wording; no pupil notes sent to AI. Storage format unchanged.

## 3.44.1 — Teaching and inbox refinement
Icon-only teaching header, compact floating dock, revised inbox with scheduled reviews and awaiting response split. Fictional-only free-text AI drafting is explicitly session opt-in and requires a class named Fictional; do not use real data. The new Worker is required for that optional test. Existing backup identifiers remain unchanged.

## 3.44.2
Higher contrast independent-work seats, full-width single-line dock, fictional-only AI consent inside support requests, explicit draft status and natural local fallback. Existing Worker 0.3.11 remains compatible.

## 3.44.3
Configurable pupil return reminders with per-departure thresholds and repeat snooze, stored locally alongside the movement record. No behaviour action is created. Reminders run when ClassView is open and a lesson is active. Worker 0.3.12 remains compatible.

## 3.44.4
Combine receiving permission and recording a pupil departure in one action. A separate permission-only action keeps pupils in class until they actually leave.

## 3.44.5
Focus mode retains the normal teaching toolbar, with a compact header and short geometry-based room animation respecting motion preferences. Older focus-button preference values are retained for backup compatibility but no longer hide tools.

## 3.45.0 — Dedicated room editing and Insights redesign (testing only)

- Room editor has its own room-only controls. Grid and snapping are independent: the visible minor grid is 2% of room width/height, with stronger 10% divisions. Edge/centre alignment guides appear during a drag; when snapping is on, furniture or seats can also align precisely to nearby objects. Row movement retains relative spacing. Rotate selected furniture by 90 degrees, resize with the existing handles, and use existing room undo/redo. Room layouts are not migrated or auto-snapped.
- Insights has Overview, Participation, Behaviour and Seating impact, with class and reporting-period filters. The heatmap uses matching historical seat context only; dashed seats lack comparable data. Participation coverage excludes pupils marked absent. Group rates use recorded historical flags, not present-day flags. Groups with fewer than five attended pupil-lessons show no rate. Seating changes are first observed changes in stable historical context, not a retrospective edit log; comparisons require equal lesson counts and minimum comparable data. They do not establish causality.
- Pupil insights opens a read-only right-hand panel with Summary, History and Seating, including strategies, movements, attendance, rewards and follow-ups where applicable. Existing History and restorative/support records remain accessible.
- Settings → Teaching → Rewards: switch Reward wheel and Secret student on or off independently for the workspace. Existing per-class Secret student preferences and historical events remain intact. A pending wheel draw or existing secret student is still available to resolve during that lesson. New optional preferences default to enabled, so legacy backups retain behaviour.
- No storage key, encryption, backup or AI Worker changes. Existing 3.44.5 focus transition and bottom teaching dock are retained. Worker 0.3.12 remains compatible.
- Test with fictional data only. JavaScript parsing and synthetic calculation/navigation checks passed; live browser and real iPad/Apple Pencil acceptance tests are still required.

## 3.45.1 — Startup security hash fix (testing only)

Recomputed the Content Security Policy SHA-256 for the main inline script. In 3.45.0 the prior hash prevented browsers from executing the app, including the encrypted-storage unlock handler. The restrictive policy is unchanged, and the service-worker cache version is bumped. No storage identifiers, encryption keys or workspace data are changed. Upload the replacement files to the same existing testing site; do not clear Safari website data. Both inline scripts' hashes were independently checked against the packaged HTML.

## 3.45.2 — Compact room editor (testing only)

- Dedicated top toolbar: undo/redo, independent grid and snap switches, and More. The actual local-save status and testing notice remain visible in the header shelf.
- Bottom toolbar: add seat, add row of four, furniture, templates and fit room. The plan receives the remaining screen space.
- Selecting an item reveals contextual size, duplicate and delete controls; furniture also has rename and 90° rotate. Furniture size supports explicit position, dimensions and rotation. Tap blank room space or Deselect to hide the contextual strip. Newly added seats/rows/furniture select automatically.
- More: rename classroom, choose front wall, new room, switch classroom, row movement, fit width and zoom. Active row movement is indicated in the top toolbar. All existing editor capabilities remain available; changing a template or deleting a seat retains the existing confirmation.
- No data migration, storage, AI Worker or classroom geometry changes. Existing grid and snap behavior is retained. JavaScript syntax, synthetic room UI/action tests, previous Insights checks and packaged script security hash verification passed. Real iPad layout and touch/Apple Pencil acceptance remain to be tested.

## 3.45.3 — Release-style interface and pre-live review

This visually unbranded preview is **not authority to process real pupil data**. The title, Home Screen name, sidebar, unlock screen and teaching/focus header now use ClassView branding without the testing badge. The existing staging URL, vault identifiers, backup format, Google Drive snapshot metadata and AI Worker 0.3.12 contract are unchanged. App deployment is separate from approval to process real records.

### Changes
- Teaching-card sizing now measures the actual whiteboard edge and leaves a responsive 9–16 CSS-pixel clearance where geometry permits. All four board orientations are supported; saved desks, furniture and room layouts are not moved. An extremely crowded custom layout may still need physical adjustment; check the iPad in both focus and normal modes.
- Encrypted backup is the default when no format has previously been selected; an explicit Standard choice remains unchanged.
- Removal of a pupil clears their seat references from saved seating variants and secret-student rotation. Historical lessons and previously exported files are not silently destroyed.
- New academic year retains reward module and room grid preferences. A reset, local erase or manual restore clears the local Drive sync baseline and auto-sync preference; it does not delete remote snapshots. Review the remote copy before attempting to reconnect. A reset still requires the original confirmation flow.
- The fictional-only free-text email drafting experiment and local email composition are intentionally retained. The optional experiment sends the additional note text to the existing Cloudflare Worker when explicitly enabled; ordinary local drafts and fixed-scenario generic AI requests are separate. Do not use the fictional mode with real pupil information. The current access key remains stored locally as before, not in backups; the AI connection workflow has not otherwise been changed. Disconnect clears in-memory caches. A separate live endpoint should reject all arbitrary text if the school has not approved its use.

### Before processing real information
- Obtain Trust/school DPO and IT approval, including the lawful basis, DPIA as appropriate, retention schedule, approved device and storage. SEND, medical, pastoral and behaviour information may be especially sensitive. Keep official records in approved school systems.
- Review device versus passphrase access. Device access does not independently protect the local vault because its decryption key is saved beside the ciphertext. Test passphrase access and auto-lock, protected backups, rollback and restoration on the actual iPad. Use school-approved encrypted backup storage, not an unapproved personal account. Never upload pupil data or backups to the code repository.
- Decide how the real deployment will isolate fictional-only AI from actual pupil workflows. The current Worker 0.3.12 accepts arbitrary fictional note text, and class naming and consent cannot guarantee de-identification. Review Cloudflare data processing, logs, retention, access-key rotation/storage, restricted origins and rate limits. Keep this workflow fictional-only unless independently approved; deploy a separate fixed-schema live endpoint otherwise. Do not paste pupil details into AI or personal email services.
- Verify privacy mode, projector display, pupil deletion/history retention, lesson recovery after closing Safari, out-of-class timers, email review before opening the school mail client, and classroom layout on iPad with touch/Apple Pencil. Confirm encrypted backup restore on a separate test installation before deleting fictional records. Avoid clearing Safari site storage.
- Review GitHub account/repository access, 2FA, production deployment protection, dependency/service-worker updates and the impact of malicious replacement code. Client-side encryption is not protection from malicious JS executing on the same origin after unlock.
- Syntax, synthetic room and Insights tests, four-orientation clearance checks, reset/backup-preference checks and WebCrypto round-trip/wrong-password/tamper checks passed locally. Actual Safari, real device and deployed Cloudflare acceptance are still outstanding.

## 3.45.4 — Biometric compatibility check

Settings → Storage & app access → Biometric compatibility check. This is an isolated compatibility experiment, not an additional unlock method for the real ClassView workspace.

1. Create sample passkey using the iPad prompt. This creates a credential labelled ClassView biometric sample (fictional).
2. Encrypt sample. Authenticate again; the WebAuthn PRF extension must return a 32-byte secret. The app uses HKDF to derive a non-extractable AES-GCM key and encrypt a fixed invented string. The credential identifier, random salt, origin/RP, IV and ciphertext are the only persisted sample metadata. No PRF output, derived key, pupil data or ClassView vault is stored by this experiment.
3. Close and reopen ClassView (use the same address and same browser/Home Screen web app), then return to the panel and Unlock sample. A successful decrypt demonstrates the same credential can recover the encryption key on this platform. A passkey prompt alone does not establish PRF support. Touch ID or the iPad passcode may be used by the platform; the browser does not disclose which.
4. Clear sample removes only the isolated sample's local storage entry. It does not delete the credential from Apple Passwords. Remove the sample credential manually if desired.

No change to app access mode, workspace data, backups, storage format or Cloudflare Worker. The compatibility check does not implement a full production WebAuthn authentication ceremony or a recovery wrapper for the real vault. Before production migration, independently review the design, test repeated unlock/recovery, failure and cancellation, and verify a recoverable encrypted backup. Real iPad testing must establish compatibility before any pupil-vault migration.

## 3.45.5 — Optional biometric vault unlock (staging acceptance)

The compatibility sample remains available, and Device access / Passphrase protection remain unchanged unless you deliberately change access. The new Biometric unlock option in Settings → Storage & app access creates a **separate ClassView workspace passkey** (not the test sample). Authenticate using the platform's Touch ID or iPad passcode. The browser cannot distinguish between these methods. A credential provider may sync the passkey; no pupil records are included in the credential.

### Try safely with fictional data
1. End active lessons. Export a fresh standalone **encrypted** backup and save it in approved school OneDrive. Confirm the file is there. Keep the backup passphrase safe.
2. Open Settings → Storage & app access → Biometric unlock. Select that encrypted backup, enter its backup passphrase, and Verify backup. The app decrypts and validates the selected file locally and compares it with the current workspace (ignoring the class selection and backup timestamp). The file is not restored or transmitted. If the workspace has changed, make a fresh backup.
3. Create the workspace passkey, enter and repeat a strong recovery passphrase (minimum 14 characters), then Protect workspace key. Verify passkey & enable requires another successful passkey authentication. Save the recovery passphrase securely before completing. If a step fails or is cancelled before the atomic commit, the existing access mode and workspace remain intact. Abandoned passkeys may remain in Passwords; do not delete the active vault passkey.
4. Lock app (or close and reopen ClassView) and use the passkey button. Test the recovery passphrase separately. Test a quick switch to another app, then another switch of more than five minutes. The foreground teaching session does not automatically lock merely because the teacher hasn't tapped; use Lock app when leaving the device unattended. The background grace is checked when the app resumes because iPadOS may suspend timers; the workspace is obscured while backgrounded. Test the actual device and Home Screen/Safari environment.
5. Test normal saves, lesson completion, encrypted backup export and restore in biometric mode. Restore/reset/sync preserves the current access method; erasing local storage removes local access metadata, but does not delete a passkey from Passwords or remote backups.

### Design and limitations
- A new random 256-bit AES-GCM workspace key encrypts the existing snapshot. Its raw bytes are transiently held in memory for wrapping only. A WebAuthn PRF-derived HKDF AES-GCM key (distinct domain from the sample) wraps one copy. A PBKDF2-SHA256 600,000-iteration passphrase-derived AES-GCM key wraps the other. Site/credential metadata, independent nonces and vault salt bind each wrapper. Recovery wrapper and the passkey wrapper are verified before replacement; a second passkey authentication recovers the actual key, and the sealed workspace is decrypted and checked before the existing revision is atomically replaced. Only wrapped keys and ciphertext are persisted in biometric mode.
- All existing workspace save, reset and restore paths preserve the biometric envelope; exported encrypted backups retain the independent backup format and backup passphrase. Before downgrading to a build that predates biometric mode, first switch back to Device access or Passphrase protection or use a separately exported verified backup on a different installation. Do not clear Safari data to refresh. A deployment at a new origin needs its own passkey and a restored encrypted backup, not a copied browser vault.
- This is a local encrypted vault, not a server-side authentication service. Neither the lock nor encryption protects against malicious code served by the same origin after successful unlock. Replacing the old device-key record is not guaranteed forensic erasure of browser storage remnants. If both credential and recovery passphrase are lost, use a verified independent encrypted backup in a separate installation; do not erase the original without recovery. No data, credential secret or recovery passphrase is sent to a ClassView server or Cloudflare.
- Synthetic WebAuthn responses and actual WebCrypto operations passed for setup, backup comparison, passkey/recovery unlock, wrong secret and failed commit, and background grace. Existing room and Insights checks passed. The previous sample succeeded on the user's device, but this new migration and actual lock/unlock must be tested on their iPad. No claim of independent security audit or approval to process real pupil data.

## 3.46.0 — Release candidate: guided setup and simplified biometrics

### Setup and app access
- New workspaces open a five-stage Home setup guide: profile, app access, Google Drive/backup, classroom layout, and first class. Each stage can be skipped or completed later using Settings → Setup guide. Existing workspaces are not automatically enrolled. The guide uses the existing settings, room editor and class wizard; it does not automatically import pupils, connect accounts or change access. Use invented records until school approval.
- Biometric setup now shows two simple stages: choose and confirm a recovery passphrase, then enable Touch ID (or the iPad passcode). Safari can require separate taps for passkey creation and confirmation; the internal key checks still verify the recovery wrapper and confirm the passkey-derived key in a separate authentication before the atomic workspace rewrite. A Drive connection and a backup file are no longer requirements. An independently encrypted backup is still strongly recommended before changing app access. Existing device-access/passphrase/biometric vaults are not migrated automatically. End active lessons before setting up biometrics.
- Biometric access uses the same 3.45.5 format, locally wrapped keys and five-minute background grace. Unlock is independent of Drive. The recovery passphrase remains available at the gate; if both unlock methods fail, preserve the original storage and use a separately encrypted backup on another approved installation. Lock ClassView is available in the lesson Tools menu while protected access is enabled.
- Storage & app access now puts access modes and backup tasks first. Technical compatibility diagnostics, file format and local erase are in Advanced storage settings.

### Backups
- Google Drive remains a separate manual encrypted snapshot workflow, not part of biometric enrolment. The Drive panel has Verify backup, snapshot date and last verification; the read-only check opens the latest encrypted snapshot and compares it with the current workspace. Match status is explicitly a result at check time. After a successful upload, ClassView attempts a read-back check; if this fails the confirmed upload remains recorded as saved, not verified. If the remote snapshot is older/different, verification indicates that rather than overwriting local data. Drive credentials, scope, endpoint, snapshot metadata and sync lineage format are unchanged. Automatic sync remains paused as in the previous version. The receipt is informational local metadata and is cleared with reset/restore/erase sync lineage. Use only a school-approved account.
- Standalone exported encrypted backups have a separate, read-only Verify backup file action. It accepts readable but different-version backups and reports that distinction; it does not restore data. Manual file export supports approved school storage (Google Drive or OneDrive).

### Acceptance requirements
- Synthetic tests passed for the new setup wizard without backup/Drive, credential and recovery unwrap, wrong key and transaction failure, background grace, file and Drive read-only verification, confirmed upload/read-back failure handling, onboarding navigation/skip, whiteboard clearance, default seats and attendance-aware Insights. Confirmed the existing save/restore/reset and sync write paths preserve biometric metadata. Verified JavaScript syntax and packaged CSP hashes.
- Real iPad Safari/Home Screen tests remain necessary: fresh-install onboarding, passkey setup and recovery, close/reopen, background grace, privacy mode, save and restore, offline/online reload, Google Drive save/verification using the approved account, room and lesson actions. No independent production security or DPO approval is claimed. Avoid downgrading while biometric protection is active; change access first or restore an independent backup on a different installation.

## 3.46.1 — Quick lock and ClassView unlock screen

- App access in biometric/passphrase modes has one-tap Lock ClassView controls in the dashboard sidebar (including icon mode when collapsed) and the teaching header, including focus mode. Existing Tools and Settings lock actions remain available. Device access has no meaningful independent lock, so shortcuts stay hidden in that mode. The room editor retains its contextual toolbar. Manual shortcuts avoid discarding an open dialog. The lock shields the workspace immediately, waits for pending storage writes and reloads only when saving succeeds. A failed save restores the interface so the teacher can export a backup without losing unsaved data.
- Full-screen blue-grey unlock surface with existing ClassView app icon, centred branded card, loading, locked and unavailable states, one clear primary unlock action, and a secondary recovery option. The recovery passphrase field is only displayed when requested in biometric mode. Uses system dark appearance while locked rather than reading encrypted preferences before authentication. No pupil information is displayed on the gate.
- No change to vault encryption, passkey/PRF, password recovery, background grace, backups, onboarding or AI Worker. Synthetic gate/lock state, save-error, biometric setup/recovery, backup/Drive and onboarding checks passed. Exact final script CSP hashes verified. Visual/layout and real iPad lock/unlock still require acceptance tests.

## 3.46.2 — Create class layout correction

- Create class is a viewport-contained, explicitly centred native modal without an opening transform animation. The heading and Close control stay in the top bar; step content scrolls independently of the bottom navigation. The navigation no longer uses a sticky element inside the scrollable form. Smaller viewport adjustments and consistent spacing are applied to the class creation form and empty class card, including portrait/landscape and short-height layouts.
- The original 12 steps, pupil review, imports, class creation, save/exit and seating generation behaviour are preserved. This is a layout-only patch; no changes to pupil data format, Touch ID, Google Drive, or the Worker.
- Validate on the iPad in both Safari and its installed Home Screen app; check class creation with the on-screen keyboard and long pupil-review steps. Exact final CSP hashes and JavaScript syntax are checked during packaging. The build is still for fictional-data acceptance testing.
