# Project memory

## Product intent & audience

- CodeCraftHub: a learning management dashboard for users to track courses (name, description, target date, status) via a REST backend.
- Single HTML file with embedded CSS/JS (vanilla, no frameworks or databases); all data flows through API calls to a backend URL, configurable at runtime via an "API URL" input persisted in the browser (localStorage).
- Audience: individual learners/developers who supply their own backend; the app is frontend-only.

## Brand personality & voice

- Professional, tool-like, and efficient — not playful.
- UI copy is plain and action-oriented (e.g., "Edit", "Remove", friendly error/success messages).
- Errors are user-friendly and non-technical; empty/unreachable API state is communicated with a retry affordance rather than raw failure text.

## Visual design & UX direction

- Purple/amber theme: `#8B5CF6` primary, `#F59E0B` success/edit, `#EF4444` delete.
- Layout: header title, "API URL" config box, Add Course form at top, course list below.
- Course list is a table with description, formatted target/created dates, colored status badges, status filter dropdown; each row has Edit and Remove buttons (Remove asks for confirmation).
- Editing uses a modal; Add Course form is inline.
- Form validation: all required fields (name, description, target_date, status) validated client-side with red highlights and inline messages.
- Status values: "Not Started", "In Progress", "Completed".
- Loading spinner shown during all API operations; success/error toast-style messages for each operation.
- Interactions: hover effects and smooth transitions.
- Responsive: table collapses to stacked cards on mobile; form goes single-column.

## Decisions, constraints & rationale

- No database, no frameworks (React/Bootstrap forbidden per user spec) — one self-contained HTML file.
- API base URL not hardcoded: a runtime input field lets the user paste their backend URL; it is saved locally so it survives reloads. Placeholder URL intentionally left unset since no real backend exists.
- CRUD endpoints implemented: GET/POST `/api/courses`, PUT/DELETE `/api/courses/{id}` with loading states and error handling on every call.
- Read-only fields (id, created_at) are rendered but never editable/submitable.
- Vite starter files were removed to keep the deliverable a single clean HTML page.
- If the API URL is unset or unreachable, the list shows a "could not load" message with retry — expected behavior, not a bug.

## Open questions & assumptions

- The real backend URL is unknown; user must supply it. Confirm whether it exists and its exact shape.
- Assumed REST API returns JSON arrays/objects with the defined course fields; actual response shape unverified.
- Auth: none implemented — unclear whether the backend requires tokens; if so, how they'd be supplied (never store credentials in code/memory).
- CORS configuration on the user's backend is untested; may block browser calls.
- No pagination/sorting on the course list; may matter once the backend has many courses.
- Delete confirmation uses a simple dialog; no undo.