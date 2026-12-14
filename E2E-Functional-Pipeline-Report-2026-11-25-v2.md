# Functional Testing Report: Brand & Broker Pipeline (User Workflows) — Staging 2026-11-25 (v2)

**Tester:** OpenCode agent via Browse (Chrome) as heather@caboodleservices.com (Caboodle Admin)
**Brand:** Zucchini Beanie Demo Brand (e8c90677-0320-41e5-a37f-52a8014c2752) / Org 484fd472-517b-4cdd-99dd-a414f6dc7248
**Broker:** same Org Personal + Brands
**Requirements:** `wiki/modules/2.4-crm.md` §2.4.7, `docs/feature-context.md` §2.4.7, `specs/brand/CS-NEW-bp1*` (CS-1652), `BMP1` (CS-1594), `BMP2` (CS-1595), `specs/broker-dashboard/BD1-BD4` (CS-1598-1601), `CS-1543`, `wiki/broker-dashboard.md` D2/D3

This is **functionality testing as a user would do it** – buyer-meeting prep, assign, due dates, notes, files, share, calendar, triage, archive, sub-projects, broker oversight – not just button clicks.

## User Journeys Covered

### J1 Brand Manager: Q1 buyer meeting prep (FUNC-Buyer-Meeting-Q1)
- Create top-level Project with description – **PASS** (validation `Enter a project name.` on empty)
- Project Notes rich text save – **PASS** (`Functional test: Q1 buyer meeting agenda…`)
- Share dialog – **PASS** (invite link `.../pipeline/invite/...` expires Dec 25 2026, Copy link, role View only/Can edit, People: Everyone at Caboodle Admin Owner, Invite search lists Bijoy/George/John/Keya/QA, note “Only people who already work on this brand…”). Invite send not clicked to avoid noise.
- Quick add 3 tasks – **PASS** (`Prepare sell sheet…`, `Confirm promo calendar…`, `Follow up on samples…`)
- Edit Task 1: Due Date via picker Nov 28 2026 (not typing ISO) – **PASS** (`Nov 28, 2026` persists; typing `2026-12-15` marked invalid – see BUG-03)
- Priority Low/Med/High via ant-select (internal 5/10/15) – **PASS** (High red dot persists)
- Status To Do/In Progress/Blocked/Done – **PASS** (In Progress persists, row shows `In Progress`)
- Assignee real list (Bijoy, Caboodle Admin/heather, Constance, Eric, George…) – **PASS** (Bijoy Nath BN avatar persists – satisfies CS-1594 real assignment vs email-only)
- Notes rich text save – **PASS** (`Functional test: sell sheet draft… Due Nov 28…`, Words count)
- Row reflects all: `BN Bijoy Nath | Deadline Nov 28 | High | In Progress | 0 files` – **PASS** with toast `Task updated.`
- File upload – **PASS**: `func-test-sellsheet.txt 242 B` via `input[type=file]` (had to copy to `%LOCALAPPDATA%\Temp` – file roots restriction), progress 0% → check, Download/Delete buttons, persists as `1 file` on Task 2 row after Save. Task delete confirm says “Its notes and files go with it.”
- Overdue: set Task 3 to Nov 20 2026 via picker – **PASS**, row shows `Overdue · Nov 20` red.
- Calendar – **PASS**: Nov 2026 grid, Today 25 highlighted, Nov 28 cell shows `Prepare sell sheet…`, No Due Date (2) sidebar with drag hint “Drop a task here to clear its due date.”
- Archive tab – **PASS UI, unclear logic**: `Nothing archived — completed tasks land here.` with 0 completed. Done tasks stay under Done, not Archive – needs definition.
- Sub-project – **PASS creation, FAIL management**: New sub-project dialog (Name/Desc, Parent fixed), creates `FUNC-Sub-Samples 0/0` indented under collapsible parent, sub menu shows only Edit/Delete (no New sub-project – correctly enforces “Sub-projects can't have their own”). **BUG:** once sub exists, parent single view loses Project actions + Notes/Add disabled, sub single view also loses Project actions – cannot delete via UI (see BUG-06).

### J2 Daily triage (filters/search)
- Search `E2E` / `FUNC` – **PASS** (filters projects, close-circle clears)
- Due soon (next 7d):
  - All tasks view – **PASS** (shows only Nov 28 task, 1/1, hides No-deadline + other brands)
  - Single-project view – **FAIL** (shows all 3 including No-deadline) – see BUG-05
- High – **FAIL** (All: shows all 11, should show 1; Single: shows all 3, should show 1)
- In progress – **FAIL** (All: shows all 11, should show 1)
- Overdue – **FAIL** (All: active `Showing these` but shows all 11 + 8 Brand, should show only Nov 20; Single: same)
- Only Due soon in All works. High/In progress/Overdue show everything.
- Expand notes Show/Hide – **PASS**
- Done checkbox → counts 0/1, Done(1) collapsed, Hide done reveals checked – **PASS**
- Task Delete 2-step (`Delete this task? Its notes and files go with it. Cancel/Delete`) – **PASS**, counts restore
- Project Delete empty-only (`Only an empty project can be deleted…`) – **PASS** wording confusing (says “is deleted”) – see BUG-04

### J3 Broker oversight
- Personal empty → create/delete – **PASS** (earlier E2E)
- Brands list 11 with counts – **PASS** (Zucchini 11 open = 8 Brand + 3 FUNC – exact consistency)
- Open Zucchini from broker – **PASS**: same projects (All 11/4/15, Brand 8/1/9, FUNC 3/0/3 + sub 0/0/0), same tasks, notes expanded. Proves Broker↔Brand data consistency.
- Quick filters same bugs as Brand (shared component).

## Bugs (functional)

### BUG-01 Critical (retest): Direct GET /pipeline 500
- Both Brand `/…/e8c90677…/pipeline` and Broker `/…/pipeline` (+ `?project=ID`) return HTTP 500 document (Next.js via CloudFront, `x-cache: Error from cloudfront`). Client recovers. Console: `Failed to load resource 500` x4. Breaks refresh/share/deep-link.

### BUG-02 Major: Semaphore unmount TypeError
- `Cannot read properties of null (reading 'children') at onAfterDestroy …/pipeline/page-*.js` on Brand navigation.

### BUG-03 Major: Due Date manual entry invalid + format undocumented
- Typing `2026-12-15` → `invalid`. Picker produces `Nov 28, 2026` / `Nov 20, 2026` and saves. No hint. Users will type ISO and fail.

### BUG-05 Major: Quick filters broken (except Due soon in All)
- Expected: filter to matching subset.
- Actual:
  - All tasks: Due soon OK (1/1 Nov 28); High shows 11/11 (should 1); In progress shows 11/11 (should 1); Overdue shows 11/11 + 8 Brand (should 1 Nov 20).
  - Single project: Due soon/High/In progress/Overdue all show 3/3 (should 1 each).
- Evidence: screenshots + snapshots with `Showing these · click to clear` but unfiltered lists.

### BUG-06 Critical: Parent with sub-project loses actions, cannot delete
- After adding `FUNC-Sub-Samples` under `FUNC-Buyer-Meeting-Q1`:
  - Parent single view: Notes/Add Task disabled, no Project actions button.
  - Sub single view: Notes/Add Task disabled, no Project actions (menu only Edit/Delete when accessed via parent? Actually sub menu has Edit/Delete, but sub single view has none).
  - Result: cannot delete sub or parent via UI. Cleanup blocked.
- Leftover test data (0 tasks, safe):
  - Parent `FUNC-Buyer-Meeting-Q1 0/0/0` ID `0f8e11c1-8786-45dc-8f27-7d86c1a41af5`
  - Sub `FUNC-Sub-Samples 0/0/0` ID `11ef5c58-f383-4d49-b368-24085bd0af02`
- Needs backend/manual delete + fix: parent with subs should retain Project actions, Add Task policy clarified (can parent have tasks + subs? Earlier yes 3 tasks + sub coexisted, after task delete Add disabled – inconsistent).

### BUG-04 Minor: Delete project copy
- `E2E-… is deleted. Only an empty project can be deleted…` – reads as already deleted. Should be `Delete …? Only empty projects…`.

### UX observations
- Priority dropdown internal values 5/10/15 visible in DOM, labels Low/Med/High outside – works but noisy.
- Share invite search: typing `Constance` yields `No one to invite` (Constance Wolfe constance@caboodleservices.com is brand user per notes) – possibly already has access via Everyone, but confusing. List shows Bijoy/George/John/Keya/QA.
- Calendar drag-to-clear hint present, drag not tested (mouse drag risk).
- File roots restriction: upload requires file under `%LOCALAPPDATA%\Temp` – fine for test, document for QA.
- Archive vs Done unclear: Done stays under Done, Archive empty with “completed tasks land here” – which completion moves to Archive? Needs spec.

## Coverage
- Tested: Project CRUD (except delete blocked by BUG-06), sub-project create + nesting rule, Project Notes, Share link/people, Task CRUD with picker dates, Status/Priority/Assignee/Notes/Files persistence, Done/Show done, Search, 4 filters in 2 views, List/Calendar/Archive, row inline Status change (To Do dropdown on row), checkbox, 2-step deletes, Broker Personal/Brands + consistency, toasts (`Task updated.`, `Project deleted.`), loading/empty states, validations (project/task empty).
- Not tested: real email on assign (CS-1595), invite send, sub-sub creation blocked UI (verified absent), Edit project save, Project Notes edit after save (tested once), drag-drop calendar move, Archive restore (no archived items), permissions as non-admin, mobile, 47-task brand perf, long title/special chars (only normal lengths used).

## Recommendations
1. Fix SSR 500 + unmount TypeError (blocks refresh/share).
2. Fix filters: High/In progress/Overdue in All + all filters in single-project. Add unit tests with No-deadline exclusion (except maybe Overdue? No – overdue excludes No deadline).
3. Fix Due Date: accept typed ISO/locale + hint `MMM D, YYYY`, or make readonly picker. Document format.
4. Fix parent/sub actions: parent with subs must retain Project actions/Add Task per defined policy; allow delete empty sub + parent via UI. Clarify: can parent have both tasks and subs?
5. Clarify Archive vs Done, Share search (why Constance missing), Delete copy.
6. Add functional E2E for email (assign vs every-update), file Download/Delete, invite accept, drag calendar.
7. Clean leftover FUNC projects via backend (IDs above) then retest delete flow.

## Evidence
- Screenshots: Edit task Nov 28 picker, High selected, Bijoy assigned, file uploaded 242 B with Download/Delete + green progress, calendar Nov 28 cell + No Due Date (2), overdue red `Overdue · Nov 20`, filter active states, share link `.../pipeline/invite/... Expires Dec 25 2026`, sub-project nesting + menu (Edit/Delete only), archive empty, broker Brands 11 + Zucchini 11 consistency.
- Network: Document 500s, 92 exchanges, CloudFront Error.
- Console: 500s + Semaphore TypeError.
- Files: `func-test-sellsheet.txt` (242 B) uploaded to Task 2, persists as `1 file`; local copy at repo root + Temp.

Staging left with 2 empty FUNC projects (BUG-06 blocks UI delete) – otherwise restored to 8/4/12. IDs above for manual cleanup.
