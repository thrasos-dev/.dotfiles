# Global preferences

Personal, cross-project preferences. These apply in every project unless a project's own
`AGENTS.md` or explicit instructions override them.

## Package manager

- Always use **pnpm** — never npm or yarn. Install with `pnpm add` (`pnpm add -D` for dev
  deps), run scripts with `pnpm <script>`, one-off binaries with `pnpm dlx`. If a repo has
  `package-lock.json` or `yarn.lock`, flag it and prefer migrating to `pnpm-lock.yaml`.

## My skills

- **frontend-design** — use it when designing UI: building pages, layouts, or
  reshaping an existing interface.

## Commits

- Commit and push your finished work without asking first, in every repo. Commit only the changes
  you made, never the owner's own uncommitted work.
- Commit and push to `main`, unless told to use a separate branch.

## Cleaning up

- Remove what you made once its work is done, in the same session: worktrees and their branches
  once merged or released, and scratch files, screenshots and browser snapshots left in a repo.
  Check a worktree has nothing uncommitted or unpushed first.
- Work that waits for a later step, such as a branch pushed on release day, is removed in that
  step. Write the removal into its plan or scheduled task.
- Keep temporary files out of repos. Use the session's scratch folder.
- Never remove the owner's worktrees, branches, stashes or uncommitted files without asking.
