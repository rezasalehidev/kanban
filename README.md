# Kanban Board

A mobile-first, responsive **Kanban board** written in [Salam](https://salamlang.ir), using Salam's reactive Page Layout DSL and the built-in `shadcn` design system. The app compiles to a static single-page web app.

Plan work across three columns, filter it by keyword or priority, and track sprint progress on a dedicated analytics page.

## Highlights

- **Three-column workflow:** Move tasks between `To Do`, `In Progress` and `Done`.
- **Mobile-first layout:** On small screens, column tabs let you view all columns or focus on one.
- **Task composer with validation:** Create tasks with a title, a tag and a priority (`Low`, `Medium`, `High`). Titles under 2 characters are rejected with an inline error. An empty tag falls back to `General` and an unknown priority falls back to `medium`.
- **Live search and filters:** Filter instantly by keyword (title or tag, case-insensitive) and by priority.
- **Sprint progress:** A completion bar shows done tasks as a share of all tasks.
- **Analytics page (`/analytics`):** Total tasks, tasks in progress, completion percentage and a High / Medium / Low priority breakdown.
- **Light / dark theme:** A theme toggle lives in the header.
- **Client-side routing:** History-mode SPA with a custom 404 page.

## Project structure

```
main.salam                  App shell: header + router outlet
salam.toml                  Package config (SPA, history router, shadcn design)
stores/
  board.salam               State, Task model, move/add/delete, filters, analytics
components/
  app_header.salam          Title, navigation, theme toggle
  task_composer.salam       "Add task" form with validation
  board_filters.salam       Search box, priority filter, column tabs
  kanban_column.salam       A single column and its tasks
  task_card.salam           A task with move and delete actions
  analytics_cards.salam     Status and priority stats
pages/
  index.salam               Sprint board (route: /)
  analytics.salam           Sprint analytics (route: /analytics)
  _404.salam                Not-found page
tests/
  board_test.salam          Unit tests for the store logic
```

## Data model

```
Task {
  id        int
  title     str                          // at least 2 characters after trimming
  tag       str                          // defaults to "General"
  priority  "low" | "medium" | "high"
  status    "todo" | "doing" | "done"
}
```

All board logic lives in `stores/board.salam`, separate from the UI. Components only read state and call store functions such as `AddTask`, `MoveTask`, `DeleteTask` and `CompletionPercent`. `MoveTask` rejects any status outside the three valid columns.

## Getting started

You need the [Salam](https://salamlang.ir) toolchain (`>= 0.7.6`).

```bash
# Run the unit tests
salam test

# Start a local dev server
salam serve

# Build the static web bundle (index.html / index.css / index.js)
salam build --platform=web
```

## Testing

`tests/board_test.salam` covers the store logic:

- Seeding the sample board and adding a task
- Rejecting titles that are too short
- Moving tasks between columns, completion percentage, and rejecting invalid columns
- Priority and keyword filtering, deleting tasks, and deleting a missing id

## Deployment

`salam build --platform=web` produces a static bundle. Because the router uses history mode, the server must send every unknown path to `index.html`. The build writes an Apache `.htaccess` that does this. For other servers (nginx, Netlify, Vercel and so on), add the equivalent SPA fallback rule.

The generated `index.html`, `index.css`, `index.js` and `.htaccess` are build outputs and are git-ignored. Run the build to regenerate them.

## Tech

- **Language:** Salam
- **UI:** Salam Page Layout DSL, `shadcn` design system
- **Target:** Web (static SPA)
