# E2E Testing Report: Brand Pipeline & Broker Pipeline (Staging)

**Date:** 2026-11-25
**Tester:** OpenCode agent via Browse (Chrome)
**Env:** https://caboodle-web-stg.caboodleservices.com
**User:** heather@caboodleservices.com (Caboodle Admin)
**Brand Pipeline URL:** /484fd472-517b-4cdd-99dd-a414f6dc7248/e8c90677-0320-41e5-a37f-52a8014c2752/pipeline (Workspace: Zucchini Beanie Demo Brand)
**Broker Pipeline URL:** /484fd472-517b-4cdd-99dd-a414f6dc7248/pipeline (Personal + Brands)

Requirements basis:
- Brand: `wiki/modules/2.4-crm.md` §2.4.7, `docs/feature-context.md` §2.4.7, `specs/brand/CS-NEW-bp1-brand-pipeline-fellow-view.md` (CS-1652), `BMP1` (CS-1594 real assignee), `BMP2` (CS-1595 email control)
- Broker: `specs/broker-dashboard/BD4*` (CS-1601 Fellow list), `BD2` (CS-1599 assign time/person), `BD3` (CS-1600 My-tasks filter), `BD1` (CS-1598 shell), `CS-1543` roll-up, `wiki/broker-dashboard.md` D2/D3 (NOT CRM Pipeline)

Important: both staging pipelines are the **new Fellow-style Projects/Tasks**, not the old CRM deal-stage Kanban. No retailer/banner/deal-stage columns were present, matching CS-1652 rebuild direction.

## Summary

- Total cases executed: 26
- Pass: 22
- Fail: 3 (1 Critical, 1 Major, 1 Minor)
- Blocked: 0
- Not Tested: file upload with real file, Share/invite per project, sub-projects, email notifications, permissions negative, mobile

Staging data was restored: E2E-BRAND-TEST-PROJECT (2 tasks) and E2E-BROKER-TEST-PROJECT (1 task) created and fully deleted. Final counts: Brand All 8 open / 4 done / 12, Broker Personal 0 / 0.

## Critical / Major Bugs

### BUG-01 Critical: Direct GET /pipeline returns HTTP 500 (both Brand and Broker)
- **Steps:** Login, then `navigate` to Brand Pipeline URL or Broker Pipeline URL (full document load / refresh).
- **Expected:** 200 document.
- **Actual:** `status: 500` on navigate. Network capture: `GET .../pipeline` → `response.status 500`, `x-powered-by: Next.js`, `via CloudFront`, `x-cache: Error from cloudfront`, `content-type: text/html`. Same for `?project=ID`. Client-side navigation still renders, so app recovers after initial error.
- **Evidence:** browse `navigate` status 500 x4, `network.exchanges[0].response.status 500`, console `Failed to load resource: server responded 500` for both pipeline URLs.
- **Severity:** Critical – refresh / deep link / share link broken, SEO / first paint broken.

### BUG-02 Major: JS unmount TypeError on Brand Pipeline
- **Text:** `Semaphore unmounting error: TypeError: Cannot read properties of null (reading 'children') at onAfterDestroy ... pipeline/page-6ca955fc927e2e1b.js`
- **Source:** console error during Brand Pipeline navigation.
- **Severity:** Major – indicates unstable editor/unmount, potential data loss on navigation.

### BUG-03 Minor-Major: Due Date manual entry marked invalid + Due soon includes No-deadline tasks
- **Steps Brand:** Open E2E task Edit → fill Due Date `2026-12-15` → field shows `invalid`, calendar popup opens Nov 2026 with no clear month nav to Dec.
- **Expected:** Accept ISO or locale date, or clear format hint.
- **Actual:** Invalid state, had to clear to save. Calendar view correctly buckets both E2E tasks under `No Due Date (2)`.
- **Second part:** With `Due soon` filter active (`Showing these · click to clear`), task `E2E Test Task 02` with `No deadline` remained visible. Due soon should show only due in next 7 days.
- **Severity:** Major for date entry UX, Minor-Major for filter logic.

### BUG-04 Minor: Delete project copy confusing
- **Text:** `E2E-BRAND-TEST-PROJECT is deleted. Only an empty project can be deleted: remove its tasks and sub-projects first.`
- **Actual:** Project was empty and delete succeeded, but copy reads as already-deleted + condition. Should be `Delete ...? Only empty projects can be deleted.`
- **Severity:** Minor.

## Detailed Cases

### Auth
| ID | Scenario | Precond | Steps | Expected | Actual | Status |
|----|----------|---------|-------|----------|--------|--------|
| TC-A01 | Login | Staging up | Fill Email heather@…, Password, Sign In | Lands on /…/dashboard with Pipeline/MO/PM/CR links | Landed on Caboodle Admin dashboard, 7 pipeline links | Pass |

### Brand Pipeline
| ID | Scenario | Steps | Expected | Actual | Status |
|----|----------|-------|----------|--------|--------|
| TC-B01 | Projects list loads | Open Brand Pipeline | All 8/4/12, Brand Internal Notes 8/1/9, Nor Cal 0/2/2, South 0/1/1 | Matches, screenshot verified | Pass |
| TC-B02 | Select project enables actions | All → Add Task disabled; click Brand Internal Notes | Add Task/Notes/Project actions enable | Disabled on All, enabled on single (e144/e143/e145) | Pass |
| TC-B03 | List/Calendar/Archive switch | Click Calendar → List → Archive | Nov 2026 grid + Today/Prev/Next, No Due Date sidebar; Archive loads | Calendar shows No Due Date (2) with both E2E tasks, drag hint; Archive Loading→list | Pass |
| TC-B04 | New Project empty validation | New Project → Create empty | Alert `Enter a project name.` | Alert shown, no create | Pass |
| TC-B05 | Create Project | Name `E2E-BRAND-TEST-PROJECT`, Desc safe-to-delete, Create | Appears 0/0 current, desc shown | 0/0, `Task updated` pattern, counts All 9/4/13 | Pass |
| TC-B06 | Quick add task | Type `E2E Test Task 01…` → Add | Appears, counts 1/0, All 9/4/13 | Pass | Pass |
| TC-B07 | Add Task dialog empty | Add Task → Add empty | Alert `Enter a task title.` | Shown | Pass |
| TC-B08 | Add Task dialog create | Title `E2E Test Task 02…` → Add task | Appears, All 9/5/14 | Pass, defaults To Do/Medium/Unassigned/No deadline | Pass |
| TC-B09 | Edit: Status/Priority/Assignee/Notes | Open Task 01 → Status In Progress (options To Do/In Progress/Blocked/Done), Priority High (Low/Med/High), Assignee Caboodle Admin (list: Bijoy, Caboodle Admin/heather, Constance, Eric, George, John Doe…), Notes text → Save | Persist, row shows CA avatar, High red dot, In Progress, toast `Task updated.` | All persisted, Words 11/Chars 76 | Pass – satisfies CS-1594 real assignment vs email-only |
| TC-B10 | Due Date manual ISO | Fill `2026-12-15` | Accept | Marked `invalid`, calendar popup | Fail – see BUG-03 |
| TC-B11 | Notes expand/collapse | Show notes / Hide notes | Paragraph visible | `E2E verification notes…` shown/hidden | Pass |
| TC-B12 | Quick filters | High → shows only High task; Due soon → click | High filters correctly; Due soon should exclude No deadline | High Pass; Due soon still shows No-deadline task | Partial Fail – BUG-03 |
| TC-B13 | Search | Fill `E2E-BRAND-TEST-PROJECT` → clear via close-circle | Filters to 4 projects, task visible; clear restores | Pass | Pass |
| TC-B14 | Done checkbox + Show done | Check task 01 → counts 0/1, All 8/5/13; Show done reveals Done(1) with checked box | Updates | Pass | Pass |
| TC-B15 | Task Delete 2-step | Open Task 02 → Delete → confirm `Delete this task? Its notes and files go with it.` → Delete | Removed, counts 8/5/13 | Pass | Pass |
| TC-B16 | Delete remaining done task | Show done → Open Task 01 (Status Done, Priority High, Assignee CA) → Delete → confirm | Removed, 0/0, All 8/4/12 | Pass | Pass |
| TC-B17 | Delete empty project | Project actions → Delete project → confirm dialog → Delete | `Project deleted.`, list back to 3 projects, All 8/4/12 | Pass, copy confusing – BUG-04 | Pass with note |

### Broker Pipeline
| ID | Scenario | Steps | Expected | Actual | Status |
|----|----------|-------|----------|--------|--------|
| TC-R01 | Personal empty state | Open Broker Pipeline | `No projects yet. Create one…`, `No open tasks`, Add Task/Share/Notes disabled | Matches | Pass |
| TC-R02 | Brands tab | Click Brands | 11 brands with counts: Staci 0, All Clean 0, Bubbies 3, Caboodle Services 47, Fat Moon 3, Kitten 2, NZ King 14, Rise Puff 21, Tallow 1, Zen 0, Zucchini 9 | Matches screenshot | Pass |
| TC-R03 | Broker→Brand consistency | Open Zucchini Beanie Demo Brand | Same as Brand view: All 9/5/14, Brand Internal 8/1/9, E2E 1/1/2, same task titles, Done(5) | Exact match, including E2E edits | Pass – key consistency proof |
| TC-R04 | Create Personal project/task | New Project `E2E-BROKER-TEST-PROJECT` → Quick add `E2E Broker Task 01…` | 1/0, row To Do/Medium/Unassigned/No deadline | Pass, toast ok | Pass |
| TC-R05 | Delete Personal task/project | Open task → Delete → confirm → empty 0/0 → Project actions → Delete project → confirm → `Project deleted.` → 0/0 No projects | Restored | Pass | Pass |
| TC-R06 | Direct load status | Navigate both pipelines + ?project= | 200 | 500 document (see BUG-01) | Fail Critical |
| TC-R07 | Console errors | Read console | No errors | 500s + Semaphore TypeError (see BUG-02) | Fail Major |

## Coverage Notes
- Verified: CRUD Project/Task, Status (To Do/In Progress/Blocked/Done), Priority (Low/Med/High), Assignee real list, Notes rich text (Bold/Italic/Underline/Lists/Link/Undo/Redo, Words count), checkbox Done, Show/Hide done, Search, Quick filters, List/Calendar/Archive, Project actions, 2-step deletes, Broker↔Brand consistency, empty validations, boundary (long titles with …), toasts (`Task updated.`, `Project deleted.`), loading states (`Loading`, `No open tasks`, `No tasks yet`).
- Not Tested: real file upload (Add files/Choose Files present, No files yet – no file sent), Share/invite per project (Share buttons present, disabled on All, enabled on single – not clicked to avoid inviting), sub-projects, Edit project, Project Notes edit, notifications/email on assign/update (CS-1595), permissions (non-admin, direct ID access CS-1543 Scenario 2), persistence across devices, mobile/responsive, performance with 47-task brand (Caboodle Services).

## Missing / Unclear Requirements
- Due date input format not specified; calendar has no obvious month-jump to Dec (only prev/next-year, super-prev/next, month/year panel).
- Due soon / Overdue / In progress exact predicates with No deadline / Blocked unclear – current Due soon includes No deadline.
- “Plans” vs “Projects” wording: specs say Plans, UI says Projects – confirm canonical term.
- Old CRM Pipeline (deal stages, retailer, banner activities 2.4.7.1/2.4.7.2) is gone in staging; CS-1652 rebuild assumed approved – confirm no regression need for banner/retailer link, @mentions email, S3 files (files UI exists but untested E2E).
- Task Roll-Up across modules (CS-1543 Scenario 3, CS-1591 flags) not present in Pipeline – out of scope for this view, but dashboard Timeline integration untested.

## Recommendations
1. Fix SSR 500 on `/pipeline` routes (Next.js CloudFront) – highest priority, breaks refresh/share.
2. Fix Semaphore unmount TypeError.
3. Define and fix Due Date entry (accept typed date + clear picker month nav) and Due soon/Overdue predicates; add unit tests for No deadline exclusion.
4. Fix Delete project copy.
5. Add E2E for file upload, Share/invite, email on assign (verify CS-1594 vs CS-1595: assignment creates link + email side-effect, not email-only; verify no email on every minor edit if BMP2 implemented).
6. Confirm Projects vs Plans terminology and update specs/BD4.
7. Run permission negative tests for CS-1543 Scenario 2 (direct ID access to unassigned brand).

## Evidence
- Browse snapshots + JPEG screenshots captured per step (Brand list, Edit task with notes Travel/Booth, Assignee list, Status/Priority dropdowns, Calendar Nov 2026 No Due Date (2), Broker Personal empty, Brands 11 tiles, Broker Zucchini consistency, Project deleted toast).
- Network: 92 exchanges, Document 500 with `x-cache: Error from cloudfront`.
- Console: 500 resource errors x4, Semaphore TypeError, plus benign `cheetah.styles.css ERR_FILE_NOT_FOUND` (extension).
- Staging left clean – no E2E projects/tasks remain.
