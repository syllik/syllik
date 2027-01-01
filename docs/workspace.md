# Workspace

## Canonical root

The canonical local root is `~/Desktop/WORK`.

## Projects

The list of projects is in
[`projects/index.md`](https://github.com/syllik/ai-workflow/blob/master/projects/index.md)
of `syllik/ai-workflow`, generated from `workspace.yaml`. Archived repositories are in [repositories.md](repositories.md).

## Structure rules

- The workspace uses purpose-first top-level categories: `profile`, `personal`,
  `products`, `tools`, `infrastructure`, `workflows` and `guides`.
- Every leaf directory is an independent Git repository with its own `.git`,
  history, branches, remotes, visibility and workflow.
- A leaf directory name matches its GitHub repository name.
- The repositories are not combined into a monorepo and no Git submodules are
  used.
- Repositories outside the approved mapping are excluded from this workspace
  documentation and are not moved or mutated by this structure.

## Retired runner

The former `tools/ai/codex-local-runner` checkout and local runtime were removed
on 2026-10-10. Its private original repository is archived. The public
[source archive](https://github.com/syllik/codex-local-runner-archive) preserves unfinished work and
[reuse lessons](https://github.com/syllik/codex-local-runner-archive/blob/master/docs/DDF-LESSONS.md)
for Deep Dark Factory; it is not an active workspace execution target.
`codex-local-runner-control` was already deleted on 2026-09-06. Before reusing
archived code, resolve its
[documented dependency vulnerabilities](https://github.com/syllik/codex-local-runner-archive/blob/master/docs/DEPENDENCY-AUDIT.md).

## Adding a project safely

Add a new project only after an explicit user decision. Create or move one
independent repository into a purpose-first leaf directory, verify its
canonical `origin`, branch and clean status, then, for a public
project, add its record to `workspace.yaml` in `syllik/ai-workflow`. Do not merge Git histories,
create a monorepo or add a submodule.
