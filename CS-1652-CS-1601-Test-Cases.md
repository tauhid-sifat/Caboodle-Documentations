# Story-Based Test Cases — CS-1652 (Brand | Pipeline) & CS-1601 (Broker | Pipeline)
Source: live Jira 2026-11-25 (atlassian-work2, caboodleservices.atlassian.net). Both In Progress, Highest, assignee Bijoy.
Related: CS-1952 (notes leak), CS-1953 (Done vs Archive), CS-1599/BD2, CS-1600/BD3.

Legend: `B` = Brand single view, `R` = Broker Personal/Brands. AC references live description.

## Entry & Workspaces
- TC-ENTRY-B (CS-1652 AC1): Brand user opens Pipeline → single view, sidebar Projects + task list, no Personal/Brands split.
- TC-ENTRY-R1 (CS-1601 AC1): Broker opens Pipeline from Dashboard Tasks quick-action tile → view titled Pipeline.
- TC-ENTRY-R2: Dashboard timeline Task item links to Pipeline.
- TC-WS-R (CS-1601 AC2-3): Broker switches Personal ↔ Brands. Personal subtitle “My tasks — Personal workspace…”. Brands lists brands with counts. Click brand opens its pipeline; projects created there stay in that brand.
- TC-WS-B: Brand has single view, replaces old CRM deal-stage Pipeline (no deal stages/retailer/banner).

## KPI Filters (both AC: Due soon 7d, Overdue, High, In progress; select narrows, reselect clears; Brands counts filtered)
- TC-FILT-DUE-B/R: Due soon shows only due in 7 days, excludes No deadline/overdue/far future.
- TC-FILT-OVER-B/R: Overdue shows only past due.
- TC-FILT-HIGH-B/R: High shows only High.
- TC-FILT-PROG-B/R: In progress shows In Progress + Blocked.
- TC-FILT-CLEAR: Reselect clears. Brands counts narrow with filter.
- TC-FILT-SINGLE: Filters work in single-project view (not just All tasks).

## Projects Sidebar
- TC-SB-HEADER: Header “Projects”, subtitle “Projects organize your tasks”.
- TC-SB-SEARCH: Search matches project names + task titles + notes; matching tasks under “Tasks” group.
- TC-SB-ALL: All tasks lists every task grouped by project.
- TC-SB-TREE: Parents with one-level Subs (Jira sub-tasks like), collapse/expand.
- TC-SB-ROW: Row shows colour dot, name, “X open · Y done”, total, share icon.
- TC-SB-NEW: New Project opens Create modal.

## Create Project / Sub-Project
- TC-CR-REQ: Name required (`Enter a project name.`), Description optional, Parent default “No parent — top-level project”.
- TC-CR-SUB: Select parent → creates Sub-Project, appears indented, selected on save.
- TC-CR-NEST-REJECT: Second-level nesting (sub under sub) rejected – sub menu has no New sub-project.
- TC-CR-SELECT: On save project appears + selected.

## Main Panel
- TC-MAIN-TITLE: Shows selected project title + description.
- TC-MAIN-TOGGLE: List/Calendar/Archive toggle.
- TC-MAIN-BTNS: Notes + Add Task present; disabled when All tasks selected.

## List View
- TC-LIST-NOTES: Collapsible Project Notes banner (notes or “no notes yet”; Edit opens modal).
- TC-LIST-QUICK: Quick-add bar: title placeholder “Quick add task — press Enter”, due date, priority Low/Med/High default Medium, Add. Empty title blocked.
- TC-LIST-SORT: Open tasks sorted by due date.
- TC-LIST-DONE: Collapsible Done (n) Show/Hide.
- TC-LIST-EMPTY: “No tasks yet — type above and press Enter to add your first task”.

## Task Fields & Actions
- TC-TASK-ROW: Row shows checkbox, title, assignee avatar+name, due date, priority dot+label, status dropdown, attachment count, chevron for inline notes.
- TC-TASK-DUE-STATES: Overdue · date (red), Due today (amber), Due tomorrow, Deadline date, No deadline.
- TC-TASK-CHECK: Checkbox toggles To Do ↔ Done.
- TC-TASK-STATUS-INLINE: Status dropdown updates inline (values from Admin, defaults To Do/In Progress/Blocked/Done).
- TC-TASK-OPEN: Click row opens Edit Task modal.
- TC-TASK-EDIT: Edit modal fields Title required, Status, Priority Low/Med/High, Assignee, Due Date, Notes, Attachments multiple (name+size, content not uploaded).

## Calendar
- TC-CAL-GRID: Month grid, tasks on due dates, chips coloured by priority, styled when done.
- TC-CAL-HIDEDONE: Hide done toggle.
- TC-CAL-NAV: Prev/Today/Next.
- TC-CAL-DRAG-DAY: Drag task to another day updates due date.
- TC-CAL-DRAG-NODATE: Drag to No Due Date (n) clears due date.
- TC-CAL-CLICK: Click chip opens Edit Task modal.

## Archive
- TC-ARCH-LIST: Lists completed tasks grouped by project.
- TC-ARCH-EMPTY: “Nothing archived — completed tasks land here.”

## Project Notes
- TC-NOTES-MODAL: Notes button opens modal, save persists.
- TC-NOTES-BANNER: Banner shows notes in List view.

## Sharing
- TC-SHARE-BTN: Header Share + row share icon. Modal title “Share [project]” / “Share All tasks”.
- TC-SHARE-LINK: Invite link + role (Can edit/View only) + Copy link. Expiry shown.
- TC-SHARE-INVITE: Invite person by name/email + role; only brand workers, limited by access.
- TC-SHARE-PEOPLE: People list shows role select + Remove.
- TC-SHARE-ACCESS: Shared person sees all tasks inside Project/Sub-Project.

## Assignment & Status Config
- TC-ASSIGN-VIS: Task assigned to user appears in assignee Pipeline.
- TC-STATUS-CONF: Status values from Admin, defaults To Do/In Progress/Blocked/Done.

## Out of Scope / Regression
- TC-OOS-CRM-B: No deal stages, no brand/retailer association config.
- TC-OOS-CRM-R: Only lightweight task/project, no CRM deals/banners/retailers.
- TC-OOS-DEL: Delete not in wireframe (UI has Delete – document deviation, do not test delete as AC).
- TC-REG-OLD-B: Former CRM deal-stage Pipeline no longer shown.

## Broker-specific (CS-1601 only)
- TC-BR-TILE: Tasks tile navigates to Pipeline.
- TC-BR-ROLLUP: Brands counts reflect assigned brands, filtered by KPI.
- TC-BR-CREATE-STAYS: Project created in brand stays in brand (visible in Brand view + Broker Brands view).

Total: 52 cases. Execute on staging Brand Zucchini + Broker Personal/Brands as heather@caboodleservices.com.
