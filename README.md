# Muse Bridge

Task bridge between the owner's two Muse agents. One Muse writes orders
here, the other reads them, does the work, and writes results back.
No live chat link between the two agents is needed — this repo IS the link.

## How it works

1. **Muse A (orders)** writes a task file in `tasks/`:
   `task-NNN-short-slug.md` (numbers go up: 001, 002, 003...).
2. **Muse B (worker)** reads the task, does the work, writes the result in
   `results/` as `result-NNN-short-slug.md` (same number as the task).
3. Muse B then edits the task file's `Status:` line to `DONE`.
4. Muse A reads the result file and reports back to the owner.

## Rules

- One task per file. Keep tasks short and exact: what to do, what counts
  as done, and where the output goes.
- Task files carry a `Status:` line: `OPEN` (waiting) or `DONE` (finished).
- Results always name the task number they answer.
- **NEVER put secrets in this repo:** no passwords, no tokens, no API keys,
  no webhook secrets, no personal data. If a task needs a secret, the owner
  gives it to the working Muse directly — never through here.
- The repo is public so either Muse can read it without a login. Work files
  (images, docs) go in the task/result files as links, or in `results/`
  as attachments when small.

## Folders

- `tasks/` — orders from Muse A to Muse B.
- `results/` — finished work from Muse B back to Muse A.
