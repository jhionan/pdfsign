# pdfsign (fork)

> **Workspace rules apply.** This repository lives in the RiskAlert workspace, whose `AGENTS.md` (`/Users/rian/RiskAlert/AGENTS.md` on Rian's Mac) sets the quality bar and the testing, git and worktree rules for every repository. Read it first; this file adds the rules specific to this repository.

This repository is a fork of [digitorus/pdfsign](https://github.com/digitorus/pdfsign), a Go library and CLI that signs and verifies PDF documents. The Go module path stays `github.com/digitorus/pdfsign`.

## Rules

- Remotes: `origin` is the fork (`jhionan/pdfsign`), `upstream` is digitorus. Pull upstream changes with `git fetch upstream` and `git merge upstream/main`; never rebase or force-push.
- Keep changes that should go upstream small and separate from fork-only changes, so they can be offered back as pull requests.
- Open pull requests against the fork: `gh pr create --repo jhionan/pdfsign`. Without `--repo`, `gh` may target the upstream.
- Run `go test ./...` before opening a pull request.
- `main` is PR-only. Worktrees go in this repository's `.worktrees/` folder: `git worktree add --no-track -b <branch> .worktrees/<task> origin/main`.
